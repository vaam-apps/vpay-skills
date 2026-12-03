# The two invoice objects and the eight routes

Part of the `vpay-invoices` skill: read [SKILL.md](../SKILL.md) first.

## The two objects

**Invoice — `in_…`, twenty-one keys since vaam-apps/vpay step A (RFC-0004
§§ 5–6, merged in vaam-apps/vpay#251)**, held by
`the_invoice_object_is_the_documented_twenty_one_keys` in `vpay_api::model`.
~~Nineteen keys, held by `the_invoice_object_is_the_documented_nineteen_keys`~~
— this page said that until 2026-09-23, and it is still true of any `master`
older than that merge. Eighteen until `0042` added `amount_refunded`:

`id`, `object`, `customer`, `currency`, `status`, `number`, `amount_due`,
`amount_paid`, `amount_remaining`, `amount_refunded`, `paid_out_of_band`,
`out_of_band_payment`, `due_date`, `description`, `metadata`,
`payment_intent`, `hosted_invoice_url`, `lines`, `status_transitions`,
`created`, `livemode`.

`paid_out_of_band` is Stripe's bool; `out_of_band_payment` is vpay's own —
`null`, or four keys and no `object`: `{id: "mp_…", method, reference,
received_at}`. They agree by construction (true ⇔ a record). Both SDKs decode
them with a default, so a client of the new shape still reads an older
server.

The same test names the internals that must never reach the wire — `seq`,
`merchant_id`, `updated_at`, `currency_code` — because every key here is signed
into an `invoice.*` body and stored in `events` for ever.

- **`customer` is required**, unlike a payment intent's: an invoice is a bill
  _to somebody_, and `pay` would have no payer to bind an intent to.
- **`currency` is required on create.** Both SDKs had it optional, documented
  as "the server applies a default"; there is no such default, and no stub
  answering `201` could have caught it. The live suite did, first run
  (2026-09-08).
- **`due_date` is advisory. Nothing in vpay reads it**; there is no timer.
- `number` is `null` while a draft. `status_transitions` is `finalized_at`,
  `paid_at`, `voided_at`, `marked_uncollectible_at`.

**Line — `ii_…`, rendered as `"object": "line_item"`, eight keys:** `id`,
`object`, `description`, `quantity`, `unit_amount`, `amount`, `currency`,
`livemode`. Nothing else: no price, no product, no proration, no period. (There
is **no** key-count tripwire on this one, unlike the invoice.)

**The route says `invoice_items` and the object says `line_item`, deliberately.**
Stripe has two objects where vpay has one — an `invoiceitem` there is a pending
charge not yet attached to a document, and vpay has no pending-charge inbox
because that is a subscription feature — so the route keeps Stripe's spelling
and the object keeps Stripe's `lines` spelling.

**`amount` is never a parameter**: it is `quantity * unit_amount`, computed by
the statement and checked by `amount_is_the_product`. Nor is `currency`,
`merchant` or `livemode` — all three are copied off the parent in the same
statement.

## The eight routes

| Route                                  | Methods                          | Notes                                                                                                                                           |
| -------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `/v1/invoices`                         | `POST`, `GET`                    | list takes `customer`, `status`, standard cursor                                                                                                |
| `/v1/invoices/{id}`                    | `GET`, `POST`, `PATCH`, `DELETE` | `POST`/`PATCH` are **one handler**; both draft-only, as is `DELETE`                                                                             |
| `/v1/invoices/{id}/finalize`           | `POST`                           |                                                                                                                                                 |
| `/v1/invoices/{id}/void`               | `POST`                           | open only                                                                                                                                       |
| `/v1/invoices/{id}/mark_uncollectible` | `POST`                           |                                                                                                                                                 |
| `/v1/invoices/{id}/pay`                | `POST`                           | `success_url`, `cancel_url` — sent, or from `merchant_clients[].invoices`; **or**, since step A, `paid_out_of_band=true` and no URL — see below |
| `/v1/invoice_items`                    | `POST`                           | **no collection `GET`**                                                                                                                         |
| `/v1/invoice_items/{id}`               | `GET`, `POST`, `PATCH`, `DELETE` | writes are draft-parent-only                                                                                                                    |

`POST` and `PATCH` are `invoices::update` mounted twice, so the two cannot
answer differently. Stripe has no `PATCH` and the real `stripe` package sends
`POST`, so `POST` is the one that has to work; `PATCH` is there because a
partial update is what the verb means. (`/v1/customers/{id}` mounts no `PATCH`
at all — the two resources are deliberately inconsistent.) The three
transitions are separate `POST`s and not a `PATCH` with a `status`, so "which
transitions exist" is not something a merchant discovers by trying.

Another merchant's `in_…` is byte-identically the same `404` as an id that
never existed **on every route including the transitions**, which is what stops
a `409` naming a status being an existence oracle. All four writes take an
`Idempotency-Key`, `DELETE` included.
