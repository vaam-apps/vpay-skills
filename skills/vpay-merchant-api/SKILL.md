---
name: vpay-merchant-api
description: The vpay HTTP surface — the /v1 merchant API and its route tables, the two ways it authenticates (a COSE_Sign1 message under a registered Ed25519 key, and, where the deployment's auth.methods permits machine_tokens, a bearer token; never an API key), the merchant MCP endpoint at /mcp/v1, the mandatory Idempotency-Key, the Stripe-shaped error envelope, and the routes declared in the wire contract but mounted nowhere. Load this before adding, changing, removing or calling any HTTP route or MCP tool, before touching authentication or scopes, and before writing anything that returns an error to a merchant.
---

# The vpay HTTP surface

> **Verified against vpay `f885170c` (2026-10-27); the authentication, OP, scopes
> and MCP-auth sections re-read at `3bcf0763` (2026-10-28, after vpay#384 and
> #386); the nest table's `/dash/v1` row and the `human_login` sentences at
> `10f42747` (2026-10-30, after vpay#390–#394).** The 2026-11-17 `account_holders:read`
> and MCP-credential passages were re-read at `c3358352` (vpay#404 on `master`). Version-sensitive claims below
> carry the date they became true — a feature in vpay's `master` may be absent
> from the tree you are editing. On an older or newer vpay, trust the
> repository over this page. See [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md).

One router function, `vpay_api::router` in
`backends/crates/vpay-api/src/lib.rs`, mounts these nests:

| Nest          | Who calls it                 | Authenticated by                                                                                                                                                                                                   |
| ------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/v1`         | a merchant's server          | a **COSE_Sign1 message** under the merchant's registered Ed25519 key (`EnvelopeLayer`, since 2026-10-26), **or** a bearer token (`aud = vpay:v1`) where `auth.methods` permits `machine_tokens` (since 2026-10-27) |
| `/v1/oauth`   | a merchant's token client    | the request body _is_ the credential; mounted only where `machine_tokens` is permitted (`404` otherwise, since 2026-10-27); mints `/v1` and `/mcp/v1` tokens                                                       |
| `/mcp/v1`     | a merchant's **agent** (MCP) | a bearer token from `/v1/oauth` whose audience is the MCP resource (since 2026-10-27, opt-in surface `mcp`, which needs `machine_tokens`)                                                                          |
| `/v1/browser` | a payer's browser            | publishable key + a `client_secret`                                                                                                                                                                                |
| `/provider`   | a payment rail               | **nothing at all** — by design                                                                                                                                                                                     |
| `/dash/v1`    | the staff console            | a COSE_Sign1 message under a paired console key (since 2026-10-27, vpay#383), **or** a staff-session bearer where `auth.methods` serves `human_login` (since 2026-10-30, vpay#390); both on one request is `400`   |
| `/svc/v1`     | a service (vaam)             | a COSE_Sign1 message under a `service_clients` key (since 2026-10-27, vpay#383)                                                                                                                                    |

_(Until 2026-10-27 this table had five rows and said `/v1` was authenticated by
a bearer token (`require_merchant_token`) and `/dash/v1` by a staff session.
vaam-apps/vpay#380 replaced the first and #383 the second; neither mechanism
exists any more. `/mcp/v1` and `/svc/v1` are new. **Corrected 2026-10-30:**
both came back as options beside the signature — the `/v1` bearer with
`machine_tokens` (vpay#384) and the `/dash/v1` staff session with `human_login`
(vpay#390) — on deployments that permit them.)_

`/livez` and `/metrics` are on a **different port** (`vpay_api::observability`)
and deliberately not on this router. `/healthz` is, and answers bare text
rather than an error envelope. ~~It is the one response in the crate that is
not an error envelope.~~ _(Corrected 2026-09-23: there are others —
`/v1/oauth/token`'s RFC 6749 body, and axum's `405` and tower-http's `413`;
see [references/errors.md](references/errors.md).)_

`/dash/v1` and `/svc/v1` belong to the `vpay-dashboard` skill; the table here
lists them for completeness.

**Which nests a process mounts depends on `deployment.surfaces`**, since
2026-09-16 (ADR-0022, vpay#183; the ADR's status is still _Proposed_). This
page did not say so until 2026-09-23. `business` mounts `/v1`, `/v1/browser`,
`/provider` and `POST /v1/oauth/token`. `management` mounts `/dash/v1` and the
staff routes. Either surface mounts `/v1/oauth`'s discovery and JWKS, and
`/healthz` is always mounted. An absent key means both surfaces
(`EnabledSurfaces::ALL`), and an empty list is a boot error. **A third value,
`mcp`, exists since 2026-10-27 (vaam-apps/vpay#377, ADR-0033) and is opt-in
only:** it is not in `EnabledSurfaces::ALL`, so an absent key never mounts
`/mcp/v1`, and nothing in the Helm chart or compose sets it (ADR-0033 step 6 is
not built). A pod serving it needs `surfaces: [business, mcp]` or `[mcp]`. A nest the
process does not mount gets the outer honest `404`, not a refusal. So a
`404 unknown_route` from a pod can mean "wrong tier" as well as "no such
route".

## Routes are rows in a table, not calls to `.route()`

`V1_ROUTES` (`vpay_api::v1`), `BROWSER_ROUTES` (`vpay_api::browser`) and
`DASH_ROUTES` (`vpay_api::dash`) are `const` slices, and each of those routers
is **folded from its table**. The table is the router's source, not
documentation of it — so **adding a route means adding a row** with its
`path`, its `methods` and its `mount` closure.

~~…and `STAFF_ROUTES` (`vpay_api::staff`) are `const` slices, and each router
is folded from its table.~~ **Corrected 2026-09-23:** `STAFF_ROUTES` is a
`(path, methods)` list with **no** mount closure, kept **beside**
`staff::routes()`, which builds its eight `.route(…)` calls inline. It was
the same at `d3a8810b`. Its own test checks only that it has eight entries.
So a staff route added to `routes()` and not to the table mounts without
complaint and escapes the boundary walk that reads the table. Add it in both
places.

`methods` is carried beside the handler because axum 0.8 cannot enumerate a
built `Router`. Two tests walk the tables rather than a hand-kept copy:
`every_registered_v1_path_answers_401_without_a_token`
(`backends/tests/integration/tests/payment_intents.rs`) asserts every
`V1_ROUTES` entry sits behind the token boundary, and
`every_browser_route_is_reachable_without_a_merchant_token`
(`browser_checkout.rs`) asserts the opposite for `BROWSER_ROUTES` and pins its
length. Putting a payer route in `V1_ROUTES` breaks the first; that is the
point.

Full table for all four surfaces, plus the middleware order and why it is
load-bearing: [references/routes.md](references/routes.md).

## Authentication: a signed message, a bearer token where the deployment permits one, never an API key

See [references/authentication.md](references/authentication.md).

## Scopes, and why refusals are 403

See [references/scopes.md](references/scopes.md).

## Errors: derive, never decide

A handler returns `Result<_, ApiError>` and uses `?`. It never picks a status
and never writes a merchant-facing sentence: the status is
`category().http_status()` and the `type` is `category().stripe_type()`
(ADR-0011). The one envelope renderer is `pub(crate)`, so a handler in another
crate cannot build one. `stripe-should-retry` is derived from
`Classify::retry()`, **not** from the status.

Mapping, the four deliberate code overrides, and the two `/v1` answers that are
not `ApiError`: [references/errors.md](references/errors.md).

## Idempotency is mandatory — a divergence from Stripe

Every `POST` under `/v1` **requires** an `Idempotency-Key`; a missing one is a
`400` naming `idempotency_key`, not a generated fallback. A key the server
invented would differ on every attempt, so a timed-out create would take the
payment twice. Every `DELETE` needs one too — on `/v1/customers/{id}`,
`/v1/invoices/{id}` and `/v1/invoice_items/{id}` (this named only the first
until 2026-09-23).

Do not hand-roll the claim/finish dance — reuse `PostRequest` from
`vpay_api::v1::payment_intents` (`pub(crate)`), which every `/v1` write already
goes through. Pick its `ResponseSubject` deliberately: a body that can name
the payer must not be stored `Verbatim`, or an erasure leaves a copy behind
for 24 hours (issue #111). [references/idempotency.md](references/idempotency.md).

**On `POST /v1/refunds` the claim is the _only_ thing standing between a
merchant's retry and a second payout.** Unlike a charge, which
`one_charge_per_intent` makes unrepeatable, nothing in the schema forbids two
refunds of one intent — two partial refunds are a legitimate thing a merchant
does. Do not weaken or bypass the claim on that route.

## The merchant MCP endpoint, `/mcp/v1` (since 2026-10-27)

See [references/mcp.md](references/mcp.md).

## `customer` on the lists — a filter, never a lookup

See [references/customer-filter.md](references/customer-filter.md).

## Body limits

64 KiB on `/v1` and `/dash/v1` (`V1_BODY_LIMIT_BYTES`), 16 KiB on `/provider`
(`CALLBACK_BODY_LIMIT_BYTES`). Both are mounted **outside** the auth check, so
an anonymous caller cannot make the process buffer before the 401, and both are
`RequestBodyLimitLayer` rather than axum's `DefaultBodyLimit` so the bound
applies whether or not an extractor reads the body.

## Declared in the contract, mounted nowhere

There is **no OpenAPI or Swagger file in this repository.** The wire contract
is `docs/flows/merchant-auth/resource-contract.md`, `docs/api/README.md` and
the two SDKs.

| Declared               | Where                        | Reality (2026-09-23)                                                                                                                                                                                                          |
| ---------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /v1/balance`      | resource-contract; both SDKs | **Unmounted.** A ledger read path exists since 2026-09-16 (`vpay_db::Ledger::merchant_payable_balance`) and **nothing routes it**; the nest's fallback answers the honest `404` rather than a body vpay would have to invent. |
| `GET /v1/events?type=` | `docs/api/README.md`         | Route served, **filter silently ignored** — `ListParams` in `vpay_api::v1::events` has no `type` field, so a filtered call gets an unfiltered page rather than a `400`.                                                       |

~~`POST /v1/refunds` is unmounted, and mounting it would mount a route that
can only ever answer `501`.~~ **Corrected 2026-09-16 (RFC-0003 § 2): the
refund resource is mounted for five methods across three paths** —
`POST`/`GET /v1/refunds`, `GET`/`POST /v1/refunds/{id}`,
`POST /v1/refunds/{id}/cancel`, pinned by
`the_refund_resource_is_mounted_for_exactly_five_methods`. The create writes a
real row, reserves the amount and emits `charge.refunded`; it does **not**
answer `501`, and it does **not** mean money came back — see
[references/objects.md](references/objects.md) § Refund and the `vpay-payments`
skill before writing anything that implies it did.

**The operational consequence, because it will cost you a day otherwise:**
there is **no refund poll ladder** (RFC-0003 open question 8), so a refund the
rail accepts stays `pending` indefinitely. Only a _refusal_ moves a refund, to
`failed`; `succeeded` is written by `Settlement::apply_refund_succeeded` alone
and **nothing a merchant can cause reaches it.** An integration that creates a refund and
waits for `succeeded` waits forever. `charge.refund.updated` does **not**
rescue it: that event is emitted on a failure, on a metadata `update` and on a
`cancel` — three places, all in `vpay_api::v1::refunds` — and **never on a
settlement**, because nothing settles. And no rail in this repository has
ever returned money to anyone: on Orange the create fails outright
(`NotImplemented("orange_money::refund")`), and on MTN it reaches the
Disbursements `transfer`, which has never been called outside WireMock.

Both SDKs can call `GET /v1/balance`, and it gets the honest envelope.

## Where this repository's docs are wrong

Code wins in all five below (this said "all four" over a list of five until
2026-09-23; three of the five carry a strike-through as of 2026-09-29, because
vpay fixed them). Fix the doc in the same commit if you touch the area.

- ~~`docs/api/README.md` § "Served today" says **"thirty-one methods across
  twenty paths"**~~ and ~~`docs/flows/merchant-auth/resource-contract.md` says
  "**All four** refund routes are served"~~. **Corrected 2026-09-23:** both
  were fixed in vpay on 2026-09-16 (vpay#182, `d3a8810b`). This page went on
  listing them as wrong through its `0799a8d2` stamp. The README now says
  **thirty-seven methods across twenty-three paths**, re-counted from
  `V1_ROUTES`, and that still matches on 2026-09-23. The resource contract
  now says **five methods across three paths**.
- ~~`docs/flows/merchant-auth/resource-contract.md`'s `DELETE /v1/customers/{id}`
  row calls it "the only `DELETE` on this API".~~ **Corrected 2026-09-29:**
  vpay fixed that row on 2026-09-24 (vaam-apps/vpay#255), striking the claim
  and writing "one of three". `V1_ROUTES` has mounted `DELETE` on
  `/v1/invoices/{id}` and `/v1/invoice_items/{id}` since 2026-09-07, and all
  three carry an `Idempotency-Key` on a verb with no body.
- `vpay_api::browser`'s module header opens "the **two** routes a payer's
  browser may call", and `browser_checkout.rs`'s header repeats it. There are
  **five**; the assertion further down that same test file says 5 and is right.
- `docs/flows/merchant-auth/resource-contract.md`'s resource table omits
  `/v1/checkout/sessions`, `/v1/invoices` and `/v1/invoice_items`. All three
  are served. The Checkout Session omission is deliberate: the page says so
  and points at `hosted-checkout.md`. ~~The invoice omission is not mentioned
  at all.~~ **Corrected 2026-09-29:** since vaam-apps/vpay#255 (2026-09-24)
  the page names it — "Nor does it list the invoice routes", fifteen of
  `V1_ROUTES`' 37 method-and-path pairs — and points at `invoices.md` §
  "The surface". The table still omits them, now on purpose.
- The same table calls `Idempotency-Key` "caller-supplied, else a UUIDv4
  generated per call". The **server requires it**; the UUID is the SDKs'
  client-side behaviour, not a server fallback.

## Before you finish

A `/v1` route change is not done until the SDKs agree: `cargo xtask
verify-sdk-parity` refuses an SDK capability with no row in
`docs/sdks/parity.md`, and a row naming no capability. Since 2026-10-27 it is
also not done until `docs/api/mcp-parity.md` has a row for it
(`cargo xtask verify-mcp-parity`), and since 2026-10-26 until `vpay-wire`'s
operation table has it, because a route with no operation cannot be signed. Then
`docs/status/backend.md`, then the flow page.

Wire objects, fields, id prefixes and validation bounds:
[references/objects.md](references/objects.md).

- [references/objects-refund-refundobject.md](references/objects-refund-refundobject.md) — continues `references/objects.md`: Refund — RefundObject.

- [references/routes-v1browser-the-payers-browser.md](references/routes-v1browser-the-payers-browser.md) — continues `references/routes.md`: /v1/browser — the payer's browser.
- [references/routes-middleware-and-why-the.md](references/routes-middleware-and-why-the.md) — continues `references/routes.md`: Middleware, and why the order is load-bearing.
