# The ledger

_Verified against vpay `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Read the status lines before anything else. **This page said the opposite
until 2026-09-16** and the correction is the whole of what changed.

> ~~Nothing in vpay writes a ledger posting. No code path in any shipping
> binary inserts, updates or reads a row in `ledger_transactions` or
> `ledger_entries`.~~ **Corrected 2026-09-16 (RFC-0003 § 4): the ledger has
> its first writer.** `backends/crates/vpay-db/src/ledger.rs` exists. One
> write, `post_in_tx`, and one read, `Ledger::merchant_payable_balance`.

> **Still true, and it is what an agent must not fabricate:** nothing
> schedules the **nightly assertion** of invariants 2–4. ~~`docs/flows/ledger.md`
> says they are "asserted nightly".~~ _(Corrected 2026-09-23: vpay#178 fixed
> that doc on 2026-09-16, the day this page was stamped. Its heading now reads
> "intended to be asserted nightly — **none of them is**".)_ They are not
> asserted at all. And **no rail has ever returned money to anyone**, so the
> refund posting below has never run outside a test.

`post_in_tx` is `pub(crate)` and has **no entry on any public trait**, so what
a consumer of `vpay-db` can name is the business operation —
`Settlement::apply_succeeded`, `Settlement::apply_refund_succeeded` — and
never the raw double entry. There is deliberately **no pooled variant**: a
`post` that opened its own transaction would make "the ledger agrees with the
charge" a property of whoever remembered to call it in the right place.

_That rule was briefly broken and is worth knowing about: between the two
halves of RFC-0003 § 4 the function was reachable through a `pub`
`TxRepositories::post_ledger_transaction_in_tx`, which let any caller holding a
`PendingTransaction` post an arbitrary balanced transaction against an
arbitrary `charge_id` under an id of its choosing, with no settlement anywhere
near it — while that trait's own doc claimed the opposite. The method is
gone. **Do not reintroduce a public posting entry point.**_

## The two call sites, and which one actually runs

| Posting     | Written by                           | `Transaction` builder                        | Reached in a shipping binary?                          |
| ----------- | ------------------------------------ | -------------------------------------------- | ------------------------------------------------------ |
| **CAPTURE** | `Settlement::apply_succeeded`        | `Transaction::capture(merchant, gross, fee)` | **yes** — `vpay_worker`'s settle path calls it         |
| **REFUND**  | `Settlement::apply_refund_succeeded` | `Transaction::refund(merchant, amount)`      | **no** — nothing settles a refund, so nothing calls it |

Those two, and nothing else, which is what makes every sentence about "the
caller's transaction" checkable by reading one file. The refund half is real,
tested against Postgres, and **unreachable**: `POST /v1/refunds` creates a
`pending` refund and there is no refund poll ladder to move it (RFC-0003 open
question 8). Do not write a page, a status row or a demo that implies a refund
posting has ever been made.

`Transaction::validate()` — which had existed, been tested, and been called by
nothing that moves money since the crate was written — is called by
`post_in_tx` **before its first statement**, returning `DbError::Ledger` rather
than panicking: an unbalanced transaction reaching it is a vpay bug, and
ADR-0007's answer to a vpay bug is an error the caller must handle. The
caller's transaction is untouched when it fires, so the settlement that raised
it rolls back whole.

## The model

`backends/crates/vpay-ledger/src/lib.rs`, and it is small — four types and one
method.

```rust
enum Direction   { Debit, Credit }
enum AccountKind {
    MerchantPayable { merchant_id: String },   // the payload is new, 2026-09-15
    PayerClearing,
    PlatformFeeRevenue,
}
struct Entry       { account: AccountKind, direction: Direction, amount: Money }
struct Transaction { entries: Vec<Entry> }
```

**The convention, and it is the thing to get right:**

> `balance(account) = SUM(credit) − SUM(debit)`

`merchant_payable` is **credit-normal** — a positive balance is money the
merchant received, and a debit _decreases_ it. Get this backwards and every
posting in the tables below inverts.

The chart of accounts is **not merchant-configurable**: it is part of the
settlement model, not of a deployment. Three accounts, and the enum is closed.

- `MerchantPayable { merchant_id }` — money owed to **one** merchant.
- `PayerClearing` — money received from payers, not yet allocated. vpay's own,
  **pooled across every tenant**, so it carries no merchant.
- `PlatformFeeRevenue` — vpay's own fee income. Pooled for the same reason.

**The merchant is a variant payload, not a field on `Entry`, and the
difference is the whole point.** A field would admit a `payer_clearing`
posting carrying a merchant (meaningless) and a `merchant_payable` posting
carrying none (the gap that made invariant 2 uncomputable, reintroduced). The
sum type makes exactly one of three variants tenant-scoped, which is what
`ledger_entries_merchant_id_iff_merchant_payable` mirrors in SQL (migration
`0045`). Use `AccountKind::merchant_payable("acme")` rather than the struct
literal; `merchant_id()` answers `Some`/`None`. **`AccountKind` is no longer
`Copy`**, unlike `Direction` — the id is an owned `String`.

`Entry::amount` is a `vpay_core::Money`, so a posting cannot be negative: the
_direction_ carries the sign, never the amount. That is the double-entry
discipline, and it is why `Money::new` refusing negatives is load-bearing here
rather than merely tidy.

## The postings

Both are built by a constructor on `Transaction`, and neither takes free-form
entries — `capture(merchant_id, gross, fee)` and `refund(merchant_id, amount)`.
The capture posting **is written in a shipping binary**; the refund posting has
never run outside a test.

**Capture of 5 000 XAF, no fee:**

| Account            | Direction | Amount |
| ------------------ | --------- | ------ |
| `payer_clearing`   | debit     | 5000   |
| `merchant_payable` | credit    | 5000   |

A `fee` of `None` **and** a fee of zero both produce the two-leg form: a
zero-amount leg would post a row that moves no money and would make the number
of entries depend on whether a merchant is on a zero-rate plan. A fee above the
gross is `LedgerError::Money` — vpay never posts a capture that leaves the
merchant owing money.

**Capture of 5 000 XAF with a 100 XAF platform fee:**

| Account                | Direction | Amount |
| ---------------------- | --------- | ------ |
| `payer_clearing`       | debit     | 5000   |
| `merchant_payable`     | credit    | 4900   |
| `platform_fee_revenue` | credit    | 100    |

**Refund of 2 000 XAF** (the platform fee is _not_ refunded — Stripe's default)

| Account            | Direction | Amount |
| ------------------ | --------- | ------ |
| `merchant_payable` | debit     | 2000   |
| `payer_clearing`   | credit    | 2000   |

**Two legs, never three**, and `Transaction::refund` has **no `fee`
parameter** for a caller to be tempted by — see "The refund fee reports and
posts nothing" below.

## How a posting relates to a charge and an intent

`ledger_transactions.charge_id TEXT NOT NULL REFERENCES charges (id)`.

So a ledger transaction hangs off a **charge**, not off an intent and not off a
refund. That follows from one-charge-per-intent: the charge is the thing a rail
acted on, and invariant 4 ("every succeeded charge has exactly one capture
transaction") is stated in those terms.

Two consequences of the schema as written, both **resolved on 2026-09-15 in
ways worth knowing about**:

- ~~A refund posting has no column to hang off; if you build it you are also
  adding a `refund_id` column.~~ **Corrected 2026-09-16: no column was added.**
  `post_refund` looks the charge up **inside the transaction**, from the intent
  the refund belongs to, rather than reading `refunds.charge_id` — that column
  is nullable (migration `0017`) and is filled by whoever created the refund,
  and an attribution that depends on a writer having remembered is not an
  attribution. For a `succeeded` intent the lookup always finds a row (one
  charge per intent, forever), so `None` is a broken invariant and becomes
  `DbError::WriteMatchedNoRow`.
- ~~`vpay_core::ids` has no ledger prefix — you would be choosing one.~~
  **Corrected 2026-09-16:** `ids::ledger_transaction_id()` mints `lt_…`, and
  migration `0046` added an `id_length` CHECK (1–64) on **both** tables — the
  two halves of the gap migration `0045`'s header left open. Each entry's id is
  its transaction's id with the leg's index appended, which is injective
  because the index is decimal and decimal contains no `_`
  (`the_entry_id_derivation_is_injective`).

  **A minted id does not make `ledger_transactions_pkey` a guard of invariant 4.** A random id cannot be. What stops a charge growing a second capture
  transaction is `apply_succeeded`'s compare-and-swap on the charge still being
  live, which stops the settlement running twice at all. A second, independent
  guard needs a schema change, and that is a maintainer's decision.

`ledger_entries` carries `currency_code TEXT NOT NULL REFERENCES currencies
(code)` and `CONSTRAINT amount_non_negative CHECK (amount >= 0)`. A transaction
does not carry a currency; each leg does, which is why invariant 1 is stated
"per currency".

## The four invariants, and where each is (or is not) enforced

See [ledger-the-four-invariants-and.md](ledger-the-four-invariants-and.md).

## The refund fee reports and posts nothing, and that is a decision

See [ledger-the-four-invariants-and.md](ledger-the-four-invariants-and.md).

## The over-refund guard (not one of the four)

See [ledger-the-four-invariants-and.md](ledger-the-four-invariants-and.md).

## Landmine: the ledger enums are still native Postgres enums

See [ledger-the-four-invariants-and.md](ledger-the-four-invariants-and.md).

## If you are asked to work on the ledger

See [ledger-if-you-are-asked.md](ledger-if-you-are-asked.md).
