# customer on the lists: a filter, never a lookup

Part of the `vpay-merchant-api` skill: read [SKILL.md](../SKILL.md) first.

## `customer` on the lists — a filter, never a lookup

Since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251; ADR-0024
D1–D4, D12), `GET /v1/payment_intents`, `GET /v1/checkout/sessions` and
`GET /v1/refunds` take `customer=cus_…`. `GET /v1/invoices` always did. On an
older server the parameter is **silently ignored and the whole list comes
back** — no vpay release up to and including `v0.5.0` has it (as of
2026-09-23, and still the latest tag on 2026-09-29: `a33aac61` is `v0.5.0-12`), so a client must not treat an unfiltered page as "this customer's
rows".

- **It is in the same `WHERE` as `merchant_id`, and that is the whole
  security property.** Another merchant's real `cus_…`, an id that never
  existed, and one of yours with no rows are the same `200` empty page. A
  `404` or any different answer for a foreign id would be an existence oracle
  over another tenant's payers. Checked for **shape only**.
- **A malformed value is one `400` naming `customer`**, from one helper,
  `vpay_api::v1::customers::filter_param`, which `GET /v1/invoices` now calls
  too. Do not write a second validator.
- **Cursors page inside the filtered set**, as `GET /v1/invoices?customer=`
  does: a cursor naming a row outside the filter pages from that row's
  position in the merchant's whole list.
- **Each list compares a different column**: intents their own
  `customer_id`; sessions their **own** `customer_id` (D12); refunds, which
  have no customer column, their intent's, inside the join the tenant
  predicate already makes.
- ~~**So one payment can be in one list and not the others.** A session
  created with `customer=X` on an intent with no customer stores `X` on the
  session only: its payment is listed by `GET /v1/checkout/sessions?customer=X`
  and **not** by the intent or refund filters. Whether a session's customer
  should be written onto such an intent is ADR-0024's **open question 3** —
  do not "fix" it by changing checkout-session creation.~~ **Corrected
  2026-09-29 (vpay `a33aac61`):** this was true until
  [ADR-0025](https://github.com/vaam-apps/vpay/blob/a33aac61029c5e2d81e77217cd9ea23d43f946ac/docs/adr/0025-session-customer-onto-intent.md)
  (vaam-apps/vpay#253, merged 2026-09-23), which answered question 3. The
  maintainer chose to write the customer through, so the sentence "do not fix
  it" is now backwards: **the fix is built, and it is not yours to undo.**
  - **Since 2026-09-23 a session created with `customer=X` on a customer-less
    intent writes `X` onto the intent**, in the same transaction as the session
    insert (`vpay_db::checkout_sessions::claim_intent_customer`, a
    compare-and-swap on `customer_id IS NULL`). Its payment is then listed by
    all three filters. Do not remove the write to make a test pass, and do not
    add a backfill (below).
  - **A later session on that intent naming another customer is the `400`
    naming `customer`** — the refusal `prepare_create` always gave a session
    that contradicted its intent. Of two concurrent creates naming two
    customers for one customer-less intent, exactly one wins. The loser gets
    that same `400` (via `DbError::IntentCustomerConflict`, one shared
    `customer_contradiction` function, byte for byte) or, if it read the intent
    after the winner committed, the one-open-session `409` that check has
    always answered first.
  - **A create naming a customer erased in the meantime is a `409`**
    (`DbError::CustomerErased`, the same bytes as the pre-check's — ADR-0027).
    The create takes `FOR SHARE` on the customer **before** it touches the
    intent; the order was the reverse until ADR-0027, and the two orders
    deadlocked with `40P01` against an erasure (a `503`). Keep the customer
    first.
  - **Idempotency, because it differs by path.** The race loser's `400` comes
    from `create`, after the key is claimed, so it is **stored** under the
    key; the pre-check's identical `400` **releases** the key. Neither retry
    can succeed, because an intent's customer is never rewritten once set.
  - **Rows from before 2026-09-23 were not backfilled and are still
    inconsistent.** A historical session may name a customer its intent does
    not (an intent can even carry sessions naming two payers), so its payment
    is listed by `GET /v1/checkout/sessions?customer=X` and **not** by the
    intent or refund filters. A backfill would have to guess between payers;
    ADR-0025 § "No backfill" refused to. A merchant who needs a historical
    payment by customer lists the sessions and follows each `payment_intent`.
    (Erasure does reach those payments since ADR-0027 — see `vpay-customers`.)
- **`GET /v1/customers` stays unfiltered**, deliberately (D4): a filter on a
  payer identifier turns a list into a lookup. `customer` filters _by_ an id
  the merchant already holds.
- **`GET /dash/v1/payment_intents` refuses `customer` with a `400`**; before
  step A it silently ignored it and answered every customer's intents. See
  `vpay-dashboard`.

No route was added: 23 paths, 37 methods, as on 2026-09-16. The out-of-band
`pay` is new parameters on an existing route (`paid_out_of_band=true`,
`out_of_band[…]`) — see the `vpay-invoices` skill.
