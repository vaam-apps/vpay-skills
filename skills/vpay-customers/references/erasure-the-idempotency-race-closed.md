# The idempotency race, closed 2026-09-12 (issue #111)

Part of the `vpay-customers` skill: read [SKILL.md](../SKILL.md) first. It continues [erasure.md](erasure.md).

## The idempotency race, closed 2026-09-12 (issue #111)

A `POST /v1/customers/{id}` that committed, lost the race to a `DELETE`, and
only then stored its response wrote the pre-erasure payer back into
`idempotency_keys.response_body`, where replaying the key re-read it for up to
24 hours.

The fix is a **shaped exception, not a smarter store**.
`vpay_db::Idempotency::store` takes a `StoredResponse` whose `subject` is
either `ResponseSubject::Verbatim` — every route but `/v1/customers`, one
statement, unchanged — or `ResponseSubject::Customer { id }`, which the three
customer write routes pass. The customer arm wraps the write in a transaction
that reads the payer's row `FOR SHARE` first and redacts the body it just
stored if that payer is gone. Every erasure takes `FOR UPDATE` on that row
first, so the two serialise; a hard-deleted customer leaves no row, so
**absence reads as erased**.

Three things it deliberately is not: it does not inspect the body (the id comes
from the route); it does not define what a redacted customer body is (it calls
`vpay_db::customers`' `redact_stored_responses_in_tx`, the same statement the
erasure runs, so `cargo xtask`'s SQL-interpolation audit still counts one site
and the two sides cannot drift); and it does not touch the response the racing
request is _answered_ with.

The decisive mutation: make `store` treat `ResponseSubject::Customer` as
`Verbatim` and both
`an_update_that_loses_the_race_to_an_erasure_stores_no_payer_identifier`
rounds fail with the payer's name in the stored body.

**If you add a fourth customer write route, it must pass
`ResponseSubject::Customer`.** Nothing greps for that.

**A third variant since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251): `ResponseSubject::OutOfBandInvoice { customer_id }`.** The
out-of-band `pay` and a `POST /v1/invoices/{id}` on an invoice paid out of band
pass it, because their stored body carries `out_of_band_payment.reference`.
Same mechanism, keyed on the invoice's customer; it runs the same
redaction statement the erasure runs.
`a_stored_invoice_response_written_after_an_erasure_is_redacted_as_it_lands`
drives the late-write branch. **A new invoice write whose response can carry a
reference must pass it too** — nothing greps for that either.

The paying transaction's lock order is what makes the _refusal_ of a new
reference on an erased payer's invoice race-free: `FOR SHARE` on the customer
first, where every erasure takes `FOR UPDATE` first; the settlement, `void`,
`attach_intent` and the other invoice writes take no customer lock at all.

## What is NOT closed, and is a maintainer's decision

**vpay cannot erase the merchant's own copy, and there is deliberately no
second event type for it.** The merchant received the payer's details in
`customer.created` and in every `customer.updated`, over signed bodies to
endpoints they configured. `customer.deleted` is emitted in the erasure's
transaction on both branches and carries the `cus_…` and the instant, which is
the whole signal a merchant needs. A `customer.redacted` type was considered
and **declined** (2026-09-11, again 2026-09-12): it carries nothing
`customer.deleted` does not, a Stripe-shaped handler has no branch for it, and
it would read as an enforcement vpay cannot perform.

What is missing is a **contract** — whether a merchant is obliged to act, and
within what window. Four options with their costs are written out in
`docs/flows/customers/privacy-and-erasure.md` § "The decision, written out —
NOT TAKEN". **It is not taken, nothing in the repository assumes any of them,
and an agent must not pick one.** Note option D's specific failure mode: a
green "erased" tick in a dashboard that nothing checked is exactly the defect
`AGENTS.md`'s second rule names.

Also open by choice rather than by gap: **an erased customer is still listed by
`GET /v1/customers`** (filtering would make `has_more` describe a different set
from the rows, and would make the list deny a `cus_…` the retrieve answers),
and there is **no `email` filter on the list** — a filter on a payer identifier
turns the list into a lookup. ADR-0024 D4 reaffirmed that on 2026-09-23 while
adding `customer=` to the intent, session and refund lists (step A): a filter
by the merchant's own `cus_…` is not this gap closed.
