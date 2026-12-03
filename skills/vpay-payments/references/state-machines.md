# The state machines

_§ `requires_review` was re-read at `c3358352` (2026-11-17, vpay#403 on `master`). Verified against vpay `9499f09d` (2026-10-23) for § `ChargeState`, and `a33aac61` (2026-09-29) for § `InvoiceStatus`; the rest of this page was last read at `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Every enum below is in `backends/crates/vpay-core/src/state.rs` except
`FailureCode`, which is `failure.rs`. Verified **2026-09-23** (it said
2026-09-16; no enum changed in between).

Each enum carries the same three things, and the pattern is worth copying if
you add one: `ALL` (so an exhaustive test can be written once over the list
rather than twice over the table), `as_wire_str` with the labels **written out**
beside the `serde` rename, and `from_wire` that reads `as_wire_str` back rather
than repeating the table — so the two directions cannot disagree.

The wire labels are written out on purpose. They are simultaneously the
`serde` form, a Postgres CHECK's vocabulary, `schemas/vpay.cstack`'s enum and
both SDKs' enum. Nothing ties those four together automatically, so the literal
strings are kept visible where a reviewer will see a mismatch.

## `IntentStatus` — the merchant-facing one

| Value                     | Meaning                                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| `requires_payment_method` | created, not yet confirmed. `INITIAL`. The only status from which `confirm` and `cancel` are legal |
| `requires_action`         | redirect rails only; carries `next_action.redirect_to_url`                                         |
| `processing`              | the rail has the charge; the reconciler owns what happens next                                     |
| `succeeded`               | the money moved                                                                                    |
| `canceled`                | cancelled **before any rail saw it**                                                               |

**There is no `failed`.** A rail-reported failure returns the intent to
`requires_payment_method` and sets `last_payment_error`. `canceled` is not a
failure state.

### `next_status`

```text
                      Create   Confirm(Push)  Confirm(Redirect)  Cancel
requires_payment_method  –      processing     requires_action    canceled
requires_action          –      –              –                  –
processing               –      –              –                  –
succeeded                –      –              –                  –
canceled                 –      –              –                  –
```

`–` is `None`, which means **"that request is not legal from that status"** —
it does **not** mean the intent is stuck. _(Corrected 2026-09-23: the
settlement also lands straight on `requires_action` and on
`requires_payment_method`, per `SETTLEABLE_STATUSES` in
`vpay_db::payment_intents`, not only on `processing`.)_ `processing → succeeded` is a real
edge; it is just not a _merchant verb_, so it is not in this table.

Two `None`s that surprise people:

- `requires_payment_method + Create` is `None`, because `Create` has no source
  status at all. A new intent is born at `INITIAL`.
- `requires_action + Confirm(Redirect)` is `None`. **Once a rail has the
  request it cannot be recalled, and there is no second confirm** — one charge
  per intent, forever.

`Cancel` is legal only from `requires_payment_method`. Cancelling a
`processing` intent is a `409`, not a rail call.

## `ChargeState` — operator-facing, internal, never on the wire

| Value        | Meaning                                                                                                                                                           | Still polled? |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| `submitting` | the row exists; the rail has not been asked yet                                                                                                                   | yes           |
| `submitted`  | submitted, no answer yet                                                                                                                                          | yes           |
| `pending`    | the rail acknowledged and is working on it                                                                                                                        | yes           |
| `unresolved` | past the 24 h horizon with no terminal answer, or at once on a rail answer only a person can act on (`NeedsReconciliation`, since vaam-apps/vpay#313, 2026-10-23) | **yes**       |
| `succeeded`  | the rail says the money moved                                                                                                                                     | no            |
| `failed`     | the rail refused                                                                                                                                                  | no            |

`ChargeState::is_live()` is the reconciler's predicate and
`is_terminal()` its complement.

### `requires_review` — the seventh state (issue #96, vpay#403, 2026-11-17)

**A rail-accepted payment on a `canceled` intent.** A cancel and a confirm can
interleave so that the confirm's charge commits onto an intent the cancel has
already moved to `canceled` (since migration `0054` the charge insert waits on
the cancel's row lock, then commits). When the rail then reports that charge
paid, `Settlement::apply_succeeded`'s intent guard matches nothing. **Until
issue #96 the whole settlement rolled back** with `DbError::WriteMatchedNoRow`:
the charge stayed live, the rail's `provider_txn_id` was discarded, the poll
job retried until it dead-lettered, and a page was the only record that money
had moved.

Now the settlement **parks** the charge, in the same transaction, and commits:

- the charge becomes `requires_review` (`park_for_review` in
  `vpay_db::settlement`) and keeps `amount`, `provider_reference_id` and
  `provider_txn_id`. It is **terminal and not live** — absent from
  `LIVE_CHARGE_STATES` and from `charges_live_idx` — so the poll ladder never
  touches it again and a second delivery of the rail's answer answers
  `Ok(None)`: no second parking, no second alert;
- **the intent stays `canceled`** with `amount_received = 0`, and the
  merchant's one terminal event is still `payment_intent.canceled`. **No event,
  no session or invoice flip, no ledger posting, no refund** — the #96
  decision is "no automatic refund";
- after the commit, `vpay_charge_transitions_total{to="requires_review"}` is
  counted once and an `ERROR` `alert = true` line names the charge id; the
  chart's `VpayChargeRequiresReview` (critical) reads the counter, and
  `docs/runbooks/charges-requires-review.md` is its runbook;
- `settle` answers `None` for the state (the 28-pair table, 24 before), and
  `contradiction` treats it as "recorded as paid", so a later **decline**
  against a parked charge is flagged as a money-bearing contradiction.

**What is NOT built, and an agent must not describe as built:** no operator
action moves a charge out of `requires_review` — neither a refund through the
rail nor "mark reconciled" exists; no dashboard list can find parked charges
(`/dash/v1` lists intents by **intent** status, and a parked charge's intent is
`canceled` like any other); no merchant event says money arrived. Until those
exist, the runbook's SQL is the listing. **And the sibling case is an open
hole:** a rail **decline** on a canceled intent (`apply_failed`) still rolls
back with `WriteMatchedNoRow`, pages, and is `Retry::Never` — pinned by a test
on purpose, so changing it is deliberate. A live charge on a `succeeded` intent
is still a broken invariant and still rolls back.

The label lands in four places at once, and nothing ties them together: the
`charges_state_enum_check` CHECK (migration `0059_charges-requires-review.sql`;
`postgres_smoke.rs` writes the label once to prove the CHECK takes it),
`vpay_core::ChargeState`, `schemas/vpay.cstack`'s `enum ChargeState`, and the
regenerated `@vpay/dash-client`'s `ChargeStateValues`. `ChargeState` is still never on the merchant wire.

**`unresolved` is escalated, not abandoned.** It is still polled — once an hour
(`vpay_worker::UNRESOLVED_POLL_INTERVAL`), with an alert raised for a human.
"Polled" is literal: each hourly run asks the rail again, and a terminal answer
settles the charge exactly as it would have on the first rung. A charge nobody
asks about is one whose late success is lost. Never make `unresolved` terminal.

There is **no `ChargeObject`** in `vpay_api::model`. A charge is internal;
merchants see the intent.

## The crash-safety ordering rule

`docs/flows/crash-safety.md`, and it is the invariant the whole confirm path is
built around:

> **Never let a payer act on a transaction you cannot name.**

- **Push (MTN):** the prompt reaches the payer's handset, so the payer can act
  _before_ we learn whether submission succeeded. The reference must be durable
  **before** submitting. That is what `submitting` is for.
- **Redirect (Orange):** the payer cannot act until we hand them a URL, so the
  rail's token must be durable **before** redirecting.

`vpay_worker::recovery` (`RecoveryPolicy`, `SubmitAttempt`, `recovery_step`) is
what decides whether an interrupted submit may be retried. A rail timeout on a
push rail after the payer may already have acted must **not** be retried
blindly — that is why `Classify::retry` can be overridden per leaf rather than
derived from the category alone.

## `RefundStatus`

| Value       | Meaning                                   |
| ----------- | ----------------------------------------- |
| `pending`   | submitted to the rail; money not back yet |
| `succeeded` | the rail returned the funds               |
| `failed`    | the rail refused. **Terminal**            |
| `canceled`  | withdrawn before the rail acted           |

Deliberately not `IntentStatus`, and deliberately carrying a `failed` the
intent has none of: a refused refund _is_ failed and stays that way, whereas a
declined charge falls back to `requires_payment_method` so another rail can be
tried. **Refunds do not change their intent's status at all**, so sharing one
type would invite exactly the assignment the flow doc forbids.

~~`canceled` is in the vocabulary because migration `0017` put it there, not
because anything reaches it, and nothing writes a refund at all.~~
**Corrected 2026-09-16 (RFC-0003 §§ 2-3).** A merchant creates refunds now,
and the reachability of each value is uneven in a way worth spelling out:

| Value       | Reached by                                                                                           |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| `pending`   | `POST /v1/refunds` — and **nothing moves a refund out of it except a refusal**, the row below        |
| `failed`    | the rail declining, or a `Config`/`NotImplemented` on the way to it (`fail_with_event`)              |
| `canceled`  | `POST /v1/refunds/{id}/cancel`, which **refuses every refund whose transfer was already instructed** |
| `succeeded` | `Settlement::apply_refund_succeeded` only — **reached by nothing a merchant can cause**              |

Read those four rows together: a refund the rail **accepted**, and a refund
whose outcome is **unknown** (`Transport`/`Malformed` — the handler returns
`201` with the pending row and logs that nothing will move it), both stay
`pending` indefinitely. Only a refusal moves a refund, and it moves it to
`failed`. "Nothing settles a pending refund" is the exact claim; "every refund
stays pending" is the loose one, and it is wrong about Orange, where a refund
create fails on `NotImplemented("orange_money::refund")`.

**There is still no transition function for this enum, and none should be
invented.** Every move is a compare-and-swap in the statement — the cancel
carries `AND status = 'pending'` plus
`NOT EXISTS (… provider_requests … 'refund')`, and a Rust guard beside it is
the thing a future writer calls _instead of_ taking the lock. That `NOT EXISTS`
closed a measured double-payout hole on 2026-09-16 (a cancel released the
reservation `no_over_refund` is computed from, and the same money was refunded
twice); since nothing settles refunds, it means **no refund a merchant creates
is cancellable** — the attempt row is written before the rail call, so by the
time they hold the `re_…` there is one.

`succeeded` is the one to be careful with. An `Ok` from `ProviderAdapter::refund`
is the rail **accepting an instruction**, not money moving — `Refunded` has no
status field and the port has no refund status read (RFC-0003 open question 8)
— so writing `succeeded` on one would tell a merchant something no response
said. `pending` is what the handler writes, deliberately.

The over-refund guard is in the database, not in Rust:
`no_over_refund CHECK (amount_refunded + amount_refund_pending <= amount)` on
`payment_intents` (migration `0003`), plus `fee_non_negative` on `refunds`
(migration `0031`). It is **reachable from a merchant request since
2026-09-16**: `Refunds::create` reserves the amount in the transaction that
writes the row, so the CHECK is what answers `409 over_refund`.

## `InvoiceStatus`

See [state-machines-invoicestatus.md](state-machines-invoicestatus.md).

## `ProviderFlow`

See [state-machines-invoicestatus.md](state-machines-invoicestatus.md).

## `FailureCode` — a closed vocabulary owned by the core

See [state-machines-invoicestatus.md](state-machines-invoicestatus.md).

## Where the state lives, versus where it is enforced

See [state-machines-invoicestatus.md](state-machines-invoicestatus.md).

## A note on `schemas/vpay.cstack`

See [state-machines-invoicestatus.md](state-machines-invoicestatus.md).
