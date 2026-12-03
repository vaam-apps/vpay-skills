# Every mounted route, and the middleware around them

_Verified against vpay `10f42747` (2026-10-30) for the surface table's `management` and discovery rows and the 2026-10-30 note under § `/dash/v1`; against `3bcf0763` (2026-10-28, after vpay#384) for the rest of the surface table and § `/v1/oauth`; against `f885170c` (2026-10-27) for § `/mcp/v1`, § `/dash/v1` and § Middleware; against `a33aac61` (2026-09-29) for § `/provider` and the step A table; the rest of this page was last read at `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Assembled in `vpay_api::router` (`backends/crates/vpay-api/src/lib.rs`).
Counts and contents verified against the code on **2026-09-23** (this said
2026-09-16; no count moved in between).

**Not every process mounts every nest.** This has been true since 2026-09-16
(ADR-0022, vpay#183, status _Proposed_), and this page did not say so until
2026-09-23. `vpay_api::router` reads `RouterDeps::surfaces`, which is
resolved from `deployment.surfaces` by
`vpay_config::Deployment::enabled_surfaces`:

| Surface                                    | Mounts                                                                                                                                                                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `business`                                 | `/v1`, `/v1/browser`, `/provider`, `/svc/v1` (since 2026-10-27, vpay#383), and `POST /v1/oauth/token` only where `auth.methods` permits `machine_tokens` (since 2026-10-27, vpay#384)                                                                                                   |
| `management`                               | `/dash/v1` (the reads and `$procs`), when `dashboard:` is configured **or `human_login` is served** (`dashboard_client` alone mounts it, since 2026-10-30, vpay#390); with `human_login` served, also the eleven `STAFF_ROUTES` (`/dash/v1/staff/*`, `/dash/v1/oauth/*`, vpay#390/#391) |
| `mcp`                                      | `POST /mcp/v1` and its RFC 9728 metadata (since 2026-10-27, vpay#377); **never in `ALL`**                                                                                                                                                                                               |
| business (with `machine_tokens`) and `mcp` | `/v1/oauth/.well-known/openid-configuration`, `/v1/oauth/jwks.json`: mounted where something reads them (since 2026-10-27; "any" until then) — and on a `management` pod that serves `human_login` (since 2026-10-30, vpay#390)                                                         |
| always                                     | `/healthz`, and `GET /.well-known/vpay-auth` (`{"methods": [...]}`, unauthenticated, since 2026-10-27, ADR-0037)                                                                                                                                                                        |

An absent `surfaces:` key means `business` and `management`
(`EnabledSurfaces::ALL`), which is every pre-ADR-0022 deployment; `mcp` is
mounted only when named. _(This table said `management` mounted "the staff
routes" until 2026-10-27; vpay#383 deleted them. **Corrected 2026-10-30:**
vpay#390 (VPA-3) mounts them again, only where `human_login` is served.)_ An empty list is `ConfigError::NoSurfacesConfigured`
at boot. `/token` is business-only because a management pod serving it would
mint merchant credentials on the staff tier. A nest that is not mounted
answers the outer `404 unknown_route`.

Nest order in the source is `/v1/oauth`, `/v1/browser`, `/v1`, `/provider`,
then the two conditional `/dash/v1` mounts. axum's path table is
order-independent for distinct prefixes — `/v1/browser` and `/v1/browser/{*rest}`
match more specifically than `/v1/{*rest}` — so the ordering is a reading
convenience, not a correctness device. What _is_ a correctness device is that
**every nest carries its own `.fallback(crate::not_found)`**: without one, axum
flattens the nest into the outer path table and an unmatched `/v1/oauth/…`
matches the _authenticated_ `/v1` wildcard, answering `401` to a caller whose
whole reason for being there is that it has no token yet.
`the_oauth_nest_answers_its_own_404` fails with `left: 401, right: 404` if the
fallback is deleted.

## `/v1` — merchant API

Source: `V1_ROUTES` in `backends/crates/vpay-api/src/v1/mod.rs`.
**23 paths, 37 methods as of 2026-09-16, re-counted unchanged on
2026-09-23** — ~~21 paths, 33 methods~~, which
this page said until the refund routes landed (RFC-0003 § 2, vpay#178). Both
figures are counted off `V1_ROUTES`' own `methods:` field, which is the
router's source rather than a description of it.

| Method(s)                | Path                                   | Handler                                             |
| ------------------------ | -------------------------------------- | --------------------------------------------------- |
| POST, GET                | `/v1/payment_intents`                  | `payment_intents::{create, list}`                   |
| GET                      | `/v1/payment_intents/{id}`             | `payment_intents::retrieve`                         |
| POST                     | `/v1/payment_intents/{id}/confirm`     | `payment_intents::confirm`                          |
| POST                     | `/v1/payment_intents/{id}/cancel`      | `payment_intents::cancel`                           |
| GET                      | `/v1/events`                           | `events::list`                                      |
| GET                      | `/v1/events/{id}`                      | `events::retrieve`                                  |
| GET                      | `/v1/account_holders`                  | `account_holders::retrieve`                         |
| POST, GET                | `/v1/checkout/sessions`                | `checkout_sessions::{create, list}`                 |
| GET                      | `/v1/checkout/sessions/{id}`           | `checkout_sessions::retrieve`                       |
| POST                     | `/v1/checkout/sessions/{id}/expire`    | `checkout_sessions::expire`                         |
| POST, GET                | `/v1/refunds`                          | `refunds::{create, list}`                           |
| GET, POST                | `/v1/refunds/{id}`                     | `refunds::{retrieve, update}`                       |
| POST                     | `/v1/refunds/{id}/cancel`              | `refunds::cancel`                                   |
| POST, GET                | `/v1/customers`                        | `customers::{create, list}`                         |
| GET, POST, DELETE        | `/v1/customers/{id}`                   | `customers::{retrieve, update, delete}`             |
| POST, GET                | `/v1/invoices`                         | `invoices::{create, list}`                          |
| GET, POST, PATCH, DELETE | `/v1/invoices/{id}`                    | `invoices::{retrieve, update, update, delete}`      |
| POST                     | `/v1/invoices/{id}/finalize`           | `invoices::finalize`                                |
| POST                     | `/v1/invoices/{id}/void`               | `invoices::void`                                    |
| POST                     | `/v1/invoices/{id}/mark_uncollectible` | `invoices::mark_uncollectible`                      |
| POST                     | `/v1/invoices/{id}/pay`                | `invoices::pay`                                     |
| POST                     | `/v1/invoice_items`                    | `invoice_items::create`                             |
| GET, POST, PATCH, DELETE | `/v1/invoice_items/{id}`               | `invoice_items::{retrieve, update, update, delete}` |

**Scopes (2026-11-17, vpay#404, re-read at `c3358352`).**
Each row now declares its scope policy beside its methods. Every row takes
`payments:read` or `payments:write` for `GET`/`HEAD` and `payments:write`
otherwise — **except `GET /v1/account_holders`, which takes
`account_holders:read` and nothing else** (no payment scope implies it), with
`HEAD` held to the same policy. `POST /v1/refunds` keeps `payments:write` but
additionally requires `account_holders:read` when the body names a
`destination`, checked in the handler. No path or method was added.

**Since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251 on
2026-09-23), no row is added** — only parameters, on rows that exist:

| Route                          | Takes                                                                                                                  | Since                   |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| `GET /v1/payment_intents`      | `limit`, `starting_after`, `ending_before`, **`customer`** (the intent's own)                                          | `customer`: 2026-09-23  |
| `GET /v1/checkout/sessions`    | cursor, `payment_intent`, **`customer`** (the **session's** own, ADR-0024 D12; see ADR-0025 below)                     | `customer`: 2026-09-23  |
| `GET /v1/refunds`              | cursor, `payment_intent`, **`customer`** (through the refund's intent)                                                 | `customer`: 2026-09-23  |
| `GET /v1/invoices`             | cursor, `customer`, `status`                                                                                           | 2026-09-07              |
| `GET /v1/customers`            | cursor only — **no filter, deliberately** (ADR-0024 D4)                                                                | —                       |
| `POST /v1/invoices/{id}/pay`   | `success_url`, `cancel_url`; **or** `paid_out_of_band=true` + `out_of_band[method\|reference\|received_at]` and no URL | out of band: 2026-09-23 |
| `GET /dash/v1/payment_intents` | `status`, `created_gte`, `created_lte`; **`customer` is a `400`**                                                      | refusal: 2026-09-23     |

Before step A, `customer` on the first three and on `/dash/v1` was **silently
ignored** — the answer was the unfiltered list. The oracle rule, the one
shared `400` and the D12 consequence are in the SKILL page.

~~The D12 consequence was that a session naming a customer on a customer-less
intent was listed by the sessions filter and not by the other two.~~
**Corrected 2026-09-29:** that stopped being true for sessions created from
2026-09-23 (ADR-0025, vaam-apps/vpay#253): `POST /v1/checkout/sessions` now
writes the session's customer onto a customer-less intent in the same
transaction, so all three lists agree. It is still true of **older rows**,
which were not backfilled. A `POST /v1/checkout/sessions` that names a
customer therefore has two refusals it did not have as a distinct code path
before: the `400` naming `customer` when a concurrent session won the intent
for another customer, and a `409` when the customer was erased between the
pre-check and the insert (ADR-0027). The SKILL page's `customer` section has
both and the idempotency consequence.

Things about this table that are decisions rather than accidents:

- **`POST` is Stripe's update.** Stripe's API has no `PATCH`, so a merchant's
  existing client sends `POST`. `PATCH` is mounted **beside it on the same
  handler function** on the two `{id}` paths that have it — they cannot answer
  differently because they are one function.
- **`/checkout/sessions`, not `/checkout_sessions`.** Stripe's own spelling,
  and the object's `object` field is `checkout.session` for the same reason.
- **`expire` is a `POST`, not a `DELETE`** — expiring is a transition that
  returns the object, exactly as `cancel` is for an intent. Nothing is removed.
  It also **emits no event**: you asked for it. The hourly sweep's expiry does
  emit `checkout.session.expired`.
- **`/account_holders` is plural with no `/{id}`.** A mobile-money number is
  not an id vpay mints and nothing is stored to address later; the collection
  is what is searched, via query parameters.
- **There is no collection `GET` on `/v1/invoice_items`.** An invoice's lines
  are read from the invoice (`invoice.lines`, expanded on every render).
- ~~**`GET /v1/refunds/{id}` with no `POST /v1/refunds`** is deliberate and
  unusual — issue #45 decided a refund needs an authoritative read even though
  nothing can create one.~~ **Corrected 2026-09-16:** all five refund methods
  are mounted (RFC-0003 § 2). `POST /v1/refunds` is no longer a `404`, and a
  merchant request can now reach the `no_over_refund` CHECK. The read-only
  period ran from 2026-09-05 (issue #45) to 2026-09-16.
  **What did not change:** nothing settles a refund. There is no refund poll
  ladder (RFC-0003 open question 8), so every refund these routes create stays
  `pending` — and **no rail in this repository has ever returned money to
  anyone.** Mounting a route is not a rail call; do not read these five rows as
  a payout path.

## `/v1/oauth` — the merchant OP, where `machine_tokens` is permitted

**Since 2026-10-27 (ADR-0037, vpay#384) `POST /v1/oauth/token` is mounted iff
`auth.methods` permits `machine_tokens`** (an honest `404` otherwise), and `/v1`
reads the `vpay:v1` tokens it mints again. It is the only token source for the
MCP endpoint below. _(From 2026-10-26 until #384 this section was headed "now
only for `/mcp/v1`" and said nothing on `/v1` read what it mints; vpay#380 had
made `/v1` signed-only.)_ It stays until VP-4, and VP-4 has no replacement for `/mcp/v1` yet
(ADR-0033, "Left to the maintainer" item 4). Since vpay#377,
`op::token::apply_resource_indicator` maps RFC 8707 `resource` onto the
audience: one `resource` with no `audience` _is_ the audience, and two targets
or a disagreeing pair is `invalid_target`. Before that the OP silently dropped
`resource`.

Built inline in `router`, not from a table. Unauthenticated by necessity: the
credential _is_ the request body (RFC 7523 §2.2), so requiring a bearer token
here would be circular.

| Method | Path                                         |
| ------ | -------------------------------------------- |
| POST   | `/v1/oauth/token`                            |
| GET    | `/v1/oauth/.well-known/openid-configuration` |
| GET    | `/v1/oauth/jwks.json`                        |

`POST /v1/oauth/token` renders **RFC 6749 §5.2's error body**
(`{"error":…,"error_description":…}`), _not_ the Stripe envelope — every OAuth
client in existence parses that shape. It is the one place in the crate where
an error is not an `ApiError`, other than `/healthz`.

`/v1/oauth` is **not configurable**: a deployment that moved it would silently
break every merchant who took the SDK default. There is **no rate limit** on
`/token`; ADR-0009 leaves it to ingress, and nothing in this repository
verifies that ingress actually limits it.

## `/mcp/v1` — the merchant MCP endpoint (since 2026-10-27)

Mounted only when `deployment.surfaces` names `mcp` (vpay#377, ADR-0033 step 3).
`Repositories::merchant_mcp_router` in `vpay-db` builds it around CrateStack's
generated tool table and `StreamableHttpServer`, and `vpay_api::mcp::merchant_router`
supplies the authenticator and the `MerchantOperations` port. `vpay_api::router`
merges it in after `with_state`, through `RouterDeps::merchant_mcp`.

| Method | Path                                           | Notes                                                                  |
| ------ | ---------------------------------------------- | ---------------------------------------------------------------------- |
| POST   | `/mcp/v1`                                      | JSON-RPC `tools/list` and `tools/call`; bearer token, Origin allowlist |
| GET    | `/.well-known/oauth-protected-resource/mcp/v1` | RFC 9728 metadata; names `{public_base_url}/v1/oauth`                  |

The nine tools and what each does: `vpay-merchant-api` § "The merchant MCP
endpoint". The tool-per-route map, and the 28 routes with no tool, is vpay
`docs/api/mcp-parity.md`, which `cargo xtask verify-mcp-parity` holds to
`V1_ROUTES` in both directions.

## `/v1/browser` — the payer's browser

See [routes-v1browser-the-payers-browser.md](routes-v1browser-the-payers-browser.md).

## `/provider` — rail callbacks

See [routes-v1browser-the-payers-browser.md](routes-v1browser-the-payers-browser.md).

## `/dash/v1` — the dashboard (owned by `vpay-dashboard`)

See [routes-v1browser-the-payers-browser.md](routes-v1browser-the-payers-browser.md).

## Middleware, and why the order is load-bearing

See [routes-middleware-and-why-the.md](routes-middleware-and-why-the.md).
