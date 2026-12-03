# The four invariants, and where each is (or is not) enforced

Part of the `vpay-payments` skill: read [SKILL.md](../SKILL.md) first. It continues [ledger.md](ledger.md).

## The four invariants, and where each is (or is not) enforced

`docs/flows/ledger.md` names four.

| #   | Invariant                                                                   | Status as of 2026-09-23 (unchanged since 2026-09-16)                                                  |
| --- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 1   | per transaction: `SUM(debit) = SUM(credit)`, **per currency**               | **Enforced on every write** — `Transaction::validate()`, called by `post_in_tx` before any statement  |
| 2   | per merchant: `balance(merchant_payable) = Σ captures − Σ fees − Σ refunds` | **Computable since 2026-09-15, asserted by nothing** — `Ledger::merchant_payable_balance` is the read |
| 3   | `amount_refunded` equals the sum of succeeded refunds for that intent       | **Asserted by nothing**                                                                               |
| 4   | every succeeded charge has exactly one capture transaction                  | **Asserted by nothing** — `apply_succeeded`'s CAS is what makes it hold, not a check                  |

> ~~The flow doc says they are "asserted nightly".~~ The flow doc has said
> "intended to be … none of them is" since 2026-09-16 (see the top of this
> page). **There is no nightly assertion.** Nothing schedules an invariant check on any of 2, 3 or 4; that
> sentence describes the intent. ~~Invariant 1 is the only one that exists.~~
> **Corrected 2026-09-16:** invariant 1 is now _enforced on a live write path_
> rather than only tested, and invariant 2 stopped being uncomputable — but
> **no runner asserts any of 2–4**, and writing one is work, not a doc change.

### Invariant 1 became per-currency on 2026-09-15, and it was wrong before

`validate()` summed minor units across **every leg whatever its currency**
until then, so a posting mixing XAF and EUR could balance in the sum and in no
book, and committed. It now walks `Currency::ALL` and balances each
currency's book separately, reporting `LedgerError::Unbalanced { currency,
debits, credits }` for the first currency that differs.

Neither shipping call site can build a mixed-currency posting, so this is a
guard rather than a fix for a live defect — and the guard is the point:
`ledger_entries.currency_code` is per row, so nothing in the schema stops one.
`a_mixed_currency_posting_is_refused_and_writes_nothing` is the assertion.

Related, and on the same day: `post_refund` **refuses a refund whose
`currency_code` disagrees with its intent's** (`DbError::RefundCurrencyMismatch`,
`Category::Internal`). Both halves of the `Money` come off `refunds`, and by
the time the posting runs the settlement has already added `refund.amount` to
two figures denominated in the _intent's_ currency, neither of which looks at a
currency — **so when the codes differ there is no correct posting to make.**
The refusal aborts the settlement, rolling back the flip to `succeeded`, both
counters and the invoice, and leaving the refund `pending` for a human.

### Invariant 1 is deliberately not a database constraint, and will not become one

`SUM(debit) = SUM(credit)` is an **aggregate over every `ledger_entries` row
sharing a `transaction_id`**. A row-level SQL `CHECK` evaluates one row at a
time and cannot see its siblings, so no schema grammar — raw SQL included, not
just CrateStack's subset — can express it without a trigger.

Migration `0005` says in a comment why it does not fake one: application
enforcement already exists and is tested, and a hand-written deferred
constraint trigger would be new, unexercised logic duplicating that check in
SQL with no test proving it fires. **`post_in_tx` being the only writer is
what makes "application-enforced" true rather than aspirational** — which is
also why a public posting entry point may not come back. If you ever want the
database half too, add the trigger **with a test that proves it rejects an
unbalanced insert.**

`Transaction::validate()` also refuses fewer than two legs
(`LedgerError::TooFewEntries`) — a single-legged transaction cannot balance and
is not a double entry. Both failures are `Category::Internal`,
`Severity::Page`, `Retry::Never`, with codes `ledger_unbalanced` and
`ledger_degenerate`: no caller builds a ledger transaction from merchant input,
so an unbalanced one is this code's own invariant failing, which is the most
expensive kind of bug this system can have. The merchant is told nothing about
the ledger.

Tests: `a_capture_with_a_fee_balances`, `an_unbalanced_transaction_is_rejected`,
`a_single_legged_transaction_is_rejected`, plus the doctests on `validate`.

### Invariant 2 became computable on 2026-09-15 — and is still asserted by nothing

~~`AccountKind` has no per-merchant dimension, so "per merchant:
`balance(merchant_payable) = …`" is not answerable from this model, and
`ledger_entries` has no `merchant_id` column either.~~ **Corrected 2026-09-16.
Both halves landed together**, which is what migration `0005`'s own GAP comment
required — a column added without the Rust field would have been inventing
structure the code did not have:

- `AccountKind::MerchantPayable { merchant_id }` on the Rust side;
- `ledger_entries.merchant_id TEXT` (migration `0045`), with
  `ledger_entries_merchant_id_iff_merchant_payable` making the column present
  **exactly** on `merchant_payable` rows, a length CHECK, and a partial index
  on `(merchant_id, currency_code)`;
- `Ledger::merchant_payable_balance(merchant_id, currency_code)` as the read.

Three things about that read, because each is a trap:

- **It returns `i64`, not `Money`.** A merchant's payable balance is
  legitimately negative while a refund has outrun its capture, and `Money` is
  non-negative by construction.
- **A merchant with no postings answers `0`**, not an absence — the sum uses
  `COALESCE`, so "no rows" and "rows summing to zero" are deliberately the same
  answer.
- **It is not merchant-scoped in the tenancy sense.** `merchant_id` is _what is
  being asked about_, not a permission. A `/v1` handler that ever routes this
  must scope the caller to the merchant it passes, exactly as `vpay_db::refunds`
  does.

**Nothing asserts the invariant itself.** Being able to compute a balance is
not the same as checking it against `Σ captures − Σ fees − Σ refunds`, and no
job, cron or test does.

`GET /v1/balance` is still unmounted. ~~There is no ledger read path.~~ There
is one now; **nothing routes it**, and it answers one currency at a time, which
is a decision a handler would have to make.

## The refund fee reports and posts nothing, and that is a decision

Issue #46, decided 2026-09-05. `RefundObject::fee` is **reported to the
merchant and posted nowhere**: none of the three postings above gains an entry
and `platform_fee_revenue` is untouched.

The reason is that a posting rule has to answer _who pays_, and that answer is
not vpay's — it is a marketplace judgement about a specific order (the platform
eats it on a platform error, the merchant on theirs), and a rail's response does
not contain it. Writing a rule now would choose one answer for every
deployment. There is also a plainer reason: **no rail reports a refund fee to
this repository today**, so any rule would be written against a number that has
never existed and tested against a fixture.

`fee_borne_by` and `fee_settlement_ref` are deliberately **not** on the object
either: vpay reports what the movement cost; who eats it is the integrator's.

RFC-0003 § 4 left that decision standing on 2026-09-15, and made it
structural: **`Transaction::refund` has no `fee` parameter at all**, so a
caller cannot pass one by mistake.

**If you ever make the fee post, invariant 2 changes in the same commit.**
`Σ fees` is capture-time `platform_fee_revenue` today; a merchant-borne refund
fee adds a second kind of term and the invariant has to say which. A fee that
debits `merchant_payable` while invariant 2 still reads only capture fees is an
invariant that quietly stops holding — and there is now a real balance read
that would quietly stop agreeing with it.

There is also nothing to report yet: **`refunds.fee` is written by nothing**,
because only the settlement writes it and nothing settles a refund.

## The over-refund guard (not one of the four)

Two layers, and it is worth knowing which does what:

- **`no_over_refund CHECK (amount_refunded + amount_refund_pending <= amount)`**
  on `payment_intents` (migration `0003`). This guarantees, unconditionally and
  including under concurrency, that **no committed row can be over-refunded**:
  two `UPDATE`s racing to increment `amount_refund_pending` serialise on the row
  lock Postgres's MVCC already takes, and the second re-evaluates the CHECK
  against the first's committed value. Proven to fire by
  `over_refund_is_rejected_by_the_database` in
  `backends/tests/integration/tests/postgres_smoke.rs`.
- **`Money::checked_sub`** in Rust, which rejects an arithmetic result that
  would go negative (`refunding_more_than_captured_is_rejected`). Narrower and
  non-concurrent: it stops one refund larger than what remains, and says nothing
  about two racing each other.

**No `SELECT ... FOR UPDATE` exists anywhere in vpay for this**, and none is
needed: the row-lock-and-recheck behaviour is a property of the CHECK plus
MVCC, not of anything vpay wrote. ~~No application path can even reach the
constraint outside a test issuing raw SQL.~~ **Corrected 2026-09-16: it is
reachable from a merchant request now** — `POST /v1/refunds` reserves the
amount through `Refunds::create` in the same transaction that writes the row,
so the CHECK is what answers a `409 over_refund`.

**An out-of-band invoice payment posts nothing, by design** (vpay step A,
2026-09-23; ADR-0024 D8). No money crossed `payer_clearing`, and under
pass-through there is no account it arrived in. So a merchant whose invoices
were paid out of band has a `merchant_payable` balance that does not include
them. That is correct, and it is not a gap to close with a posting. Invariant
2's `Σ captures` counts only rail captures.

The refund sequence, as built: increment `amount_refund_pending` on creation;
on success, in one transaction, decrement pending, increment refunded, add to
`invoices.amount_refunded` and post the REFUND transaction; on failure or
cancel decrement pending only — **nothing was posted, so no reversal entry is
needed**, which is exactly why the reservation column exists rather than
posting optimistically and unwinding.

**Only the first step of that ever runs.** `Settlement::apply_refund_succeeded`
does all of the success step, ledger posting included, and is tested against
Postgres — but it is **reached by nothing a merchant can cause**, because
nothing moves a refund out of `pending` (RFC-0003 open question 8). So
`invoices.amount_refunded` is `0` in every deployment, and always has been.

## Landmine: the ledger enums are still native Postgres enums

Migration `0037` converted vpay's other native enums to `TEXT` + CHECK because
CrateStack's generated row decoders read an enum column with
`try_get::<String>()`, so **a native enum column fails to decode on every read
through that layer**. It deliberately left `account_kind` and `direction`
alone, because no CrateStack query touches the ledger tables.

So if you ever read `ledger_entries` through the CrateStack layer, it will fail
on every row, and the fix is a migration converting both types — not a change
to the query. `post_in_tx` is hand-written sqlx and casts explicitly
(`$3::account_kind`, `$4::direction`), so it is unaffected.

`schemas/vpay.cstack` does declare `model LedgerTransaction` and
`model LedgerEntry`; like `PaymentIntent`, `Charge` and `Refund`, they are
compiled, type-checked **sketches that nothing queries**. `LedgerEntry` gained
`merchant_id String?` on 2026-09-15 to mirror migration `0045`, and its GAP
note was replaced by the record of the gap closing — deliberately, because the
note's own condition was "a mirror of a Rust field, not a paper-over", and that
is the condition the variant payload met. The `iff` CHECK is **multi-column**,
so `cratestack migrate baseline` skips it in both directions; `postgres_smoke.rs`
is what proves it fires.
