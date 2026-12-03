# The Customer routes

Part of the `vpay-customers` skill: read [SKILL.md](../SKILL.md) first.

## The routes

| Method   | Path                 | Notes                                                                                 |
| -------- | -------------------- | ------------------------------------------------------------------------------------- |
| `POST`   | `/v1/customers`      | `name`, `email`, `phone`, `address[…]`, `metadata[…]`                                 |
| `GET`    | `/v1/customers/{id}` | answers an erased customer too, with `deleted: true`                                  |
| `POST`   | `/v1/customers/{id}` | the update. **There is no `PATCH`** — unlike `/v1/invoices/{id}`                      |
| `GET`    | `/v1/customers`      | `limit`, `starting_after`, `ending_before`; erased rows **are** listed; **no filter** |
| `DELETE` | `/v1/customers/{id}` | `{"id":…,"object":"customer","deleted":true}`, or a `404`                             |

**Listing a customer's payments is a filter on the _other_ lists, not a
route here.** Since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251), `customer=cus_…` filters `GET /v1/payment_intents`,
`GET /v1/checkout/sessions` and `GET /v1/refunds` (and `GET /v1/invoices`
always did), inside the same `WHERE` as `merchant_id`, so a foreign or unknown
`cus_…` is an empty page and never a `404`. An erased customer keeps its
`cus_…` and the filter still finds everything that names it. **`GET
/v1/customers` stays unfiltered** (ADR-0024 D4): a filter _by_ an id the
merchant holds is not a search _for_ a payer. Rules: `vpay-merchant-api`.

~~One consequence: a session-named customer on a customer-less intent is
invisible to the intent and refund filters (ADR-0024 open question 3).~~
**Corrected 2026-09-29:** that is true **only of rows written before
2026-09-23.** ADR-0025 (vaam-apps/vpay#253) answered question 3: a session
created with `customer=X` on a customer-less intent now writes `X` onto the
intent in the same transaction, so all three filters agree for every session
created from that day. Older rows were deliberately **not backfilled** (a
backfill would have to guess between sessions naming different payers), so for
them the sessions filter still finds the payment and the intent and refund
filters do not. Erasure is a separate matter and does reach them (above).

Update has three states per field: absent leaves it, a value sets it, the
empty string (`name=`) clears it. `metadata` has **two** — merged key-wise, a
key sent empty is removed, and the fifty-key bound is on the **result**, not
the request. Every query is merchant-scoped in SQL; another merchant's `cus_…`
is byte-identically the same `404` as an id that never existed.

**`DELETE` requires an `Idempotency-Key`** — but so do `DELETE
/v1/invoices/{id}` and `DELETE /v1/invoice_items/{id}`; all three go through
`PostRequest::read` → `IdempotencyKey::from_request_parts`, which refuses a
missing header. (The refusal's own sentence says "required on every POST to
/v1", which is stale prose in `vpay_api::idempotency::missing`.) What **is**
unique to this resource is that its three write routes pass
`ResponseSubject::Customer { id }` to `vpay_db::Idempotency::store` where every
other route passes `Verbatim` — see [references/erasure.md](erasure.md).
_(Qualified 2026-09-23: since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251) a third variant, `ResponseSubject::OutOfBandInvoice { customer_id }`,
covers the out-of-band `pay` and a `POST /v1/invoices/{id}` on an invoice paid
out of band — the same issue-#111 race on a body carrying a reference. The
customer routes are no longer the only non-`Verbatim` callers.)_
