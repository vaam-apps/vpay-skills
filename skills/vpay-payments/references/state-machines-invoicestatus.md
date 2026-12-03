# InvoiceStatus

Part of the `vpay-payments` skill: read [SKILL.md](../SKILL.md) first. It continues [state-machines.md](state-machines.md).

## `InvoiceStatus`

```text
draft ──finalize──> open ──> paid | void | uncollectible
  └── DELETE, which removes it entirely
```

_(Corrected 2026-09-23: this diagram was copied from `vpay_core::InvoiceStatus`'s
doc comment and drew a `draft ──void──> void` edge. That edge does not exist.
`void_in_tx`'s `WHERE` names `'open'` alone, `number_is_assigned_at_finalize`
would refuse a numberless voided row, and a draft is deleted instead. The
SKILL page and `vpay-invoices` already said so. ~~The doc comment in
`state.rs` is still wrong at `b747e5d5`.~~ **Corrected 2026-09-29:** vaam-apps/vpay#255
(2026-09-24) fixed it — the diagram's second line is now
`└────DELETE────> (gone: a draft is removed, never voided)` with a note saying the
old line drew an edge that never existed — and `void_in_tx`'s first doc line now
reads "Voids an `open` invoice". Both verified at `a33aac61`.)_

| Value           | Meaning                                                                                                                                                                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `draft`         | being edited; lines mutable, no number, cannot be paid                                                                                                                                                                                   |
| `open`          | issued; has a number, lines frozen, waiting to be paid                                                                                                                                                                                   |
| `paid`          | terminal; only reachable with `amount_remaining = 0`. Two writers since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251): the settlement, and the out-of-band `pay`, which moves no money and posts no ledger entry |
| `void`          | cancelled by the merchant. Terminal. **Keeps its number** — a number that vanished is a hole an accountant reads as a destroyed document                                                                                                 |
| `uncollectible` | written off: still owed, never expected. Terminal                                                                                                                                                                                        |

An invoice is a _document_; an intent is an _attempt to move money_. They share
not one state, which is why overloading `IntentStatus` here would put "somebody
wrote this off" in the same type as "the rail is thinking about it".

**No `can_transition_to` method, deliberately** — see the SKILL page. Each
transition is its own `POST` with its own preconditions, its own event and its
own refusal, rather than a `PATCH` with a `status` field: a `status=void`
parameter would make "which transitions exist" something a merchant discovers
by trying.

`amount_refunded` on an invoice is **gross** and does not reopen a `paid`
invoice (D5, migration `0042`): a fully refunded invoice stays `paid` with
`amount_remaining` at `0`. **Its stored value is `0` in every deployment**, and
the reason changed on 2026-09-16: it used to be that nothing created a refund;
now a merchant can, but the single statement that writes this column runs only
inside the settlement that moves a refund to `succeeded`, and nothing settles a
`pending` refund.

## `ProviderFlow`

Two values, `push` and `redirect`, and the core branches on **this value**,
never on a provider code (ADR-0002). `flow.status_after_confirm()` is the only
place the fork is written.

`if provider == "mtn_momo"` outside `backends/crates/vpay-adapter-*` is a
defect, and **nothing greps for it** — it is caught by review or not at all.

## `FailureCode` — a closed vocabulary owned by the core

Eleven codes. Every adapter maps its rail's error strings into this list;
merchants integrate against it once and **it does not grow when a rail is
added**.

| Code                       | Payer can act | Merchant can act |
| -------------------------- | ------------- | ---------------- |
| `insufficient_funds`       | ✅            |                  |
| `payer_timeout`            | ✅            |                  |
| `payer_declined`           | ✅            |                  |
| `payer_limit_reached`      | ✅            |                  |
| `invalid_payer`            |               |                  |
| `payer_account_blocked`    |               |                  |
| `invalid_payee`            |               | ✅               |
| `payee_account_blocked`    |               | ✅               |
| `provider_account_blocked` |               |                  |
| `provider_unavailable`     |               |                  |
| `provider_error`           |               |                  |

`payer_actionable` means "the payer could plausibly succeed on a **fresh**
PaymentIntent" — never on the same one. The two predicates are **never true at
once**, and a code that is neither is the _operator's_:
`provider_account_blocked` means your own partner account is blocked, and it
pages.

`provider_error` is the unmapped case and always arrives with the raw reason
attached. **A rising rate of it means an adapter's mapping table has drifted
behind the rail — alert on it, do not tolerate it.**

`LastPaymentErrorObject.code` on the wire is a `String`, not this enum: the
vocabulary is enforced where it is _written_, not on the read path, so a code
this build cannot name never turns a merchant's `GET` into a `500`.

## Where the state lives, versus where it is enforced

| Invariant                                        | Enforced by                                                                                                  |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| legal intent transition                          | `next_status` **and** a compare-and-swap `UPDATE ... WHERE status = …`                                       |
| one charge per intent                            | `CREATE UNIQUE INDEX one_charge_per_intent` (migration `0004`)                                               |
| one invoice per intent                           | the same device, migration `0036`                                                                            |
| `paid` implies nothing remaining                 | `paid_means_nothing_remaining` CHECK (migration `0036`)                                                      |
| no over-refund                                   | `no_over_refund` CHECK (migration `0003`) — reachable from `POST /v1/refunds` since 2026-09-16               |
| a refund the rail already has is not cancellable | `NOT EXISTS (… provider_requests … 'refund')` in the cancel statement (2026-09-16)                           |
| a ledger transaction balances, per currency      | `vpay_ledger::Transaction::validate()`, called by `vpay_db::ledger::post_in_tx` before any statement         |
| a `merchant_id` iff `merchant_payable`           | `ledger_entries_merchant_id_iff_merchant_payable` CHECK (migration `0045`) **and** `AccountKind`'s sum type  |
| non-negative amounts                             | four CHECKs on `payment_intents`, plus `Money::new`                                                          |
| `supports_partial_refunds ⇒ supports_refunds`    | `Capabilities::is_coherent` in Rust **and** `partial_refunds_imply_refunds` CHECK (migration `0002`)         |
| event type is in the vocabulary                  | `type_is_a_documented_event` CHECK (migration `0039`)                                                        |
| a `paid` invoice names how it was paid           | `paid_names_how` and `paid_out_of_band_means_paid` CHECKs (migration `0049`, 2026-09-23)                     |
| an out-of-band payment is never refunded         | `paid_out_of_band_is_never_refunded` CHECK (`0049`) **and** `AND NOT paid_out_of_band` in the refund counter |

The pattern: a rule that a concurrent writer could violate lives in the
**statement or the index**, and a Rust guard beside it is at best a nicer error
message and at worst the thing a future writer calls instead of taking the
lock.

## A note on `schemas/vpay.cstack`

It transcribes `IntentStatus`, `ChargeState`, `RefundStatus`, `InvoiceStatus`,
`ProviderFlow` and `FailureCode` variant-for-variant in their snake_case wire
form, and it **compiles into `vpay-db`** — a mismatch is a build failure, not a
gate failure. But `model PaymentIntent`, `model Charge` and `model Refund` are
type-checked **sketches that nothing queries**; the money tables are read
through hand-written sqlx. `backends/migrations/*.sql` is the authoritative
schema, and the drift between the two is _measured_, not closed
(`docs/status/cratestack.md`).
