# Erasure — the eight tables, the marker CHECK, and the closed race

_Verified against vpay `87166eaf` (2026-10-09) for § "Which payments an erasure reaches", and against `a33aac61` (2026-09-29) for § "Every copy"; the rest of this page was last read at `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

`vpay_db::customers::erase_in_tx` is the whole of it. Migration
`0041_customers-address-and-anonymisation.sql` is the schema half. The flow
page is `docs/flows/customers/privacy-and-erasure.md`.

## The branch, and the race the database catches

Inside one transaction, under the caller's `SELECT … FOR UPDATE` on the
customer row:

```sql
SELECT NOT (UNREFERENCED) FROM customers WHERE id = $1
```

`UNREFERENCED` is three `NOT EXISTS` clauses — `payment_intents`,
`checkout_sessions`, `invoices` — and
`the_sweep_guard_names_every_table_that_can_reference_a_customer` pins the set
at three. The third was added on 2026-09-07 when invoices landed; without it
the erasure takes the hard-delete branch, the `NO ACTION` foreign key raises
`23503`, the whole transaction rolls back, and the payer is left un-erased with
the merchant told nothing.

The row lock does **not** stop a concurrent `POST /v1/payment_intents` taking a
share lock and inserting a reference, so the branch can be wrong by one race in
exactly one direction — and the `23503` rolls it back, leaving a live customer
and a retry that takes the other branch. The opposite race cannot happen:
history is never removed.

Foreign keys are `NO ACTION` and **stay that way**. `ON DELETE SET NULL` was
the alternative and is worse: vpay never detaches a payment from the payer it
was taken from, because that is the record a dispute is settled with.

## "Every copy" is eight tables

~~"Every copy" is six tables.~~ **Corrected 2026-09-23: eight, as of vpay
`b747e5d5`** — `customers` plus seven others. The six were right on
2026-09-16; `payment_intents` joined on 2026-09-19
([vpay#211](https://github.com/vaam-apps/vpay/pull/211), written 2026-09-18)
and `manual_payments` on 2026-09-23 (step A, vpay#251, migration `0049`).
Count tables by reading `redact_stored_copies` and
`redact_out_of_band_references` in `vpay-db/src/customers.rs`, not by trusting
a doc comment. ~~`erase_in_tx`'s own list still says "six more statements" and
names neither 2026-09-19 addition.~~ **Corrected 2026-09-29:** vpay corrected
that doc comment on 2026-09-23 (ADR-0027's change) — it now says **thirteen
more statements, fifteen in all**, counted on 2026-09-23, and lists both
2026-09-19 additions (items 7 and 8) and step A's `manual_payments` (item 9,
five statements). That is the count as of vpay `a33aac61`, and it is still the
comment's, not the code's: recount when you add a statement.

An erasure that only rewrites `customers` is the characteristic defect here.
`erase_in_tx` writes all of these **in the transaction that erases the row**:

| Table                                                  | What was in it                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `customers`                                            | the eleven identifier columns                                                                                                                                                                                                                                                                           |
| `events.data`                                          | **every** `customer.*` body ever written stores the whole rendered object, and nothing prunes `events`                                                                                                                                                                                                  |
| `charges.payer_ref` / `payer_ref_masked`               | the payer's MSISDN as the rail was given it — reachable from a customer only _through_ an intent (`PAYERS_INTENTS`, below). Since migration `0062` (vpay#406, pending) the mask must be `NULL` or derived from `payer_ref`, so erasure's `NULL` is now also what the CHECK requires beside `[redacted]` |
| `charges.failure_raw` / `refunds.failure_raw`          | the rail's own words, verbatim: a decline may quote the subscriber's number back                                                                                                                                                                                                                        |
| `idempotency_keys.response_body`                       | the exact JSON a `POST /v1/customers` answered, kept 24 hours to replay                                                                                                                                                                                                                                 |
| `webhook_deliveries.payload_sha256`                    | cleared — see below; this one protects a delivery, not the payer                                                                                                                                                                                                                                        |
| `webhook_deliveries.response_excerpt`                  | the merchant endpoint's reply, un-parsed, up to 512 chars — a receiver that echoes its payload has put the payer in it. Since 2026-09-19 (#211)                                                                                                                                                         |
| `payment_intents.last_payment_error_code` / `_message` | the intent's own decline text; vpay-authored today, NULLed as a **pair** (the `lpe_paired` CHECK) as defence in depth. Since 2026-09-19 (#211)                                                                                                                                                          |
| `manual_payments.reference` (step A)                   | the merchant's out-of-band payment reference; also its copies in `invoice.*` bodies, their live deliveries' digests and excerpts, and stored invoice responses                                                                                                                                          |

The last row exists since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251; migration `0049`), written by `redact_out_of_band_references` in the
erasure's transaction. It is the first copy in this table that the
**merchant** typed rather than vpay derived, and it is still `subject: payer`:
a reference exists to say how the payer paid. The whole-database scan now
seeds a paid-out-of-band invoice whose reference names the payer and expects
`manual_payments.reference` among the places it finds the literal before the
erasure. _(This paragraph said the table was "as verified on 2026-09-16 plus
that row" and left out the two #211 statements. **Corrected 2026-09-23:** both
are rows above, and the table is re-verified whole against vpay `b747e5d5`.)_

`response_excerpt` is marked `[redacted]` (a `NULL` stays `NULL`) on **every**
delivery of this payer's `customer.*` events, terminal ones included — unlike
`payload_sha256`, it is a copy of what the merchant _said_, not forensics of
what vpay _sent_. The intent's pair is NULLed rather than marked because the
code column's closed-vocabulary CHECK (`0037`) refuses a text marker.

`provider_requests` needs no statement, and that is a property of its schema
(`0016`: a status code and an attempt number, no bodies) rather than an
oversight. Its `error_kind` holds only vpay's own operator labels and is
**not** redacted; whether to reclassify it is recorded in
`docs/flows/customers/privacy-and-erasure.md` as a decision a maintainer has
yet to take. `staff_members.email` is out of reach by construction — a staff
subject, issue #145. `refunds.reason` is left alone — it is the merchant's free text
about their own refund, the same kind of thing `metadata` is.

Two of these were found only because a test caught them, not because anyone
enumerated them. `charges.failure_raw` and `refunds.failure_raw` were added on
2026-09-11 **after they survived an erasure in a test**. The marker replaces
the whole string rather than the number inside it: a redaction that had to
recognise every spelling a rail might use fails silently on the first one it
has not seen. `failure_code` beside it survives, so _why_ a payment failed is
still answerable.

The stored `customer.*` bodies carry the payer's position nested inside
`data.object.address`; the redaction replaces the whole `address` key with the
redacted object rather than walking into it, so no nested component can survive.

The event for this erasure is inserted **before** the redaction statements, so
the redaction covers it too. The invariant is "no `events` row holds this
payer's identifiers", not "none except the newest".

## Which payments an erasure reaches: `PAYERS_INTENTS` (ADR-0027, 2026-09-23)

See [erasure-which-payments-an-erasure.md](erasure-which-payments-an-erasure.md).

## Why `webhook_deliveries.payload_sha256` is cleared

See [erasure-which-payments-an-erasure.md](erasure-which-payments-an-erasure.md).

## The marker CHECK, and the `IS NOT DISTINCT FROM` trap

See [erasure-which-payments-an-erasure.md](erasure-which-payments-an-erasure.md).

## The evidence, and the one limit it has

See [erasure-which-payments-an-erasure.md](erasure-which-payments-an-erasure.md).

## The idempotency race, closed 2026-09-12 (issue #111)

See [erasure-the-idempotency-race-closed.md](erasure-the-idempotency-race-closed.md).

## What is NOT closed, and is a maintainer's decision

See [erasure-the-idempotency-race-closed.md](erasure-the-idempotency-race-closed.md).
