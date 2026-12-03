# /v1/browser — the payer's browser

Part of the `vpay-merchant-api` skill: read [SKILL.md](../SKILL.md) first. It continues [routes.md](routes.md).

## `/v1/browser` — the payer's browser

Source: `BROWSER_ROUTES` in `backends/crates/vpay-api/src/browser/mod.rs`.
**Five routes, four of them `GET`.** Pinned at exactly five by
`every_browser_route_is_reachable_without_a_merchant_token`.

| Method | Path                                        | Credential presented                      |
| ------ | ------------------------------------------- | ----------------------------------------- |
| GET    | `/v1/browser/payment_intents/{id}`          | publishable key + intent `client_secret`  |
| POST   | `/v1/browser/payment_intents/{id}/confirm`  | publishable key + intent `client_secret`  |
| GET    | `/v1/browser/checkout/sessions/{id}`        | publishable key + session `client_secret` |
| GET    | `/v1/browser/checkout/sessions/{id}/return` | publishable key + session `return_token`  |
| GET    | `/v1/browser/checkout/origins`              | publishable key alone                     |

The credential ladder is the design (`browser::checkout_sessions`' module
docs). The session secret rides in a **URL fragment**, which never leaves the
browser, so it may expand the intent _with_ its own `client_secret`. The
`return_token` rides in a **query string** — it must, because a fragment does
not survive a rail's redirect — so it gets strictly less: enough to render an
outcome, not enough to confirm. The two are **sibling path patterns read by two
different handlers**, which is what makes "a `return_token` cannot reach the
intent's `client_secret`" a routing fact rather than a review promise.

**Every refusal is the same 404.** `browser::authenticate` has four ways to
fail and answers all of them byte-identically. That is the entire
confidentiality property of an unauthenticated surface: a distinct answer for
"unknown publishable key" enumerates a deployment's merchants, one for "wrong
secret" separates existence from authorisation. `/checkout/origins` answers
`200 {"origins": []}` for an unknown key for the same reason.

**No rate limiting here, deliberately.** What stands between a guesser and an
intent is 160 bits of `client_secret`, the uniform 404, and one-charge-per-intent
— not a counter. A per-process limiter across N replicas is a limit of N times
what it claims.

**This is the only nest with CORS.** `CorsLayer` with `allow_origin(Any)`,
credentials off, `GET`/`POST`/`OPTIONS`, and `allow_headers([CONTENT_TYPE])`
only — notably **not** `Idempotency-Key` or `Authorization`, because allowing
either invites a browser to send one.
`cors_is_mounted_on_the_browser_nest_and_on_no_other` fails if a second nest
gets one. The merchant `/v1` nest gets none: nothing legitimate calls it from a
browser, and a permissive header there would invite a merchant to put a bearer
token in a page.

## `/provider` — rail callbacks

Source: `vpay_api::provider_callback`. One route.

| Method | Path                        |
| ------ | --------------------------- |
| POST   | `/provider/{code}/callback` |

`POST` only. MTN's documentation says its callback is a `POST` on one page
and a `PUT` on another, and a `PUT` here would get axum's bare `405`. That is
unobserved and recorded, not fixed: "To confirm with MTN" item 1 in
`docs/flows/adapter-mtn-momo.md` (added 2026-10-21, vaam-apps/vpay#319).
Mounting `PUT` waits on a real MTN callback, not on the documentation.

The path is not free: `vpay_config::ProviderHost::effective_callback_url`
derives `{public_base_url}/provider/{code}/callback`, and that is what both
adapters have been sending in `X-Callback-Url` / `notif_url` since Step 3.
`the_mounted_path_is_the_one_the_rails_are_told_to_call` is the join between
the two crates.

**Nothing authenticates this route.** Neither MTN nor Orange signs a callback
or sends a shared secret. **There is no signature verification to find on
those two, and adding a naive one would be inventing a scheme the rails do
not implement.** Since 2026-10-23 (RFC-0014) a rail that **does** sign has its
signature checked by its adapter's `verify_callback`, after the charge is
found: `notchpay`'s `x-notch-signature`, where its Hash Key is configured. A
refused callback moves nothing and is answered the same `202`; each verdict is
counted on `vpay_provider_callbacks_total`. The handler is written around all
of that: it never writes charge or intent state, verified or not.
~~The only thing it can do is bring an already-queued `poll_charge` job
forward~~ **Corrected 2026-09-23:** it runs two statements in one transaction.
`enqueue_in_tx` inserts a `poll_charge` job (`ON CONFLICT DO NOTHING` on
`poll:<charge>`, so a no-op when one exists; it takes a `Duration`, here
`ZERO`, and Postgres computes `now() + delay` — the application host's clock
until ADR-0026, 2026-09-23), and `pull_forward_in_tx` then
brings the job forward. A fresh job is written only when the charge has none,
for example after an operator deleted it or after it finished. The pull-forward
is skipped if the job is already due within `PULL_FORWARD_FLOOR` (10 s, the
poll ladder's fastest rung). The module's own header still says only "bring
an already-queued job forward". `provider_callback::callback`'s step list is
the accurate one. `CallbackRef::ref_extra` — Orange's
`notif_token` / `pay_token` — is **discarded**, because writing rail key
material from an unauthenticated request is the one thing this route must not
do.

| Case                                        | Answer                                                 |
| ------------------------------------------- | ------------------------------------------------------ |
| `code` names no adapter this process links  | `404`, byte-identical to the router's fallback         |
| body is not a notification this rail sends  | `400` (plus a `warn` carrying the adapter's reason)    |
| reference names no charge here              | `202`                                                  |
| reference names a charge, the check refuses | `202` (plus a `warn`; nothing moved, since 2026-10-23) |
| reference names a charge, the check admits  | `202`                                                  |

The last three are identical on purpose: ~~a non-2xx makes the rail retry forever,
and~~ a distinct answer would be an oracle for "does this charge exist".
**Corrected 2026-10-20 (RFC-0013 § 11, item 1):** this page said a non-2xx makes
the rail retry forever, which is what vpay's own module docs for
`provider_callback.rs` ("MTN and Orange both do"), `docs/flows/reconciler.md`
and `docs/reference/vpay-api/provider-callback.md` also say. MTN's
documentation says the opposite, twice: "There is no retry mechanism if the
partner system does not respond". No source read says either way for Orange.
So the retry half is **unestablished for both shipping rails**; RFC-0013
reads it as becoming true of the three rails that register their endpoint
(Stripe, PayPal, Notch Pay). Stripe and PayPal have no adapter;
Notch Pay's is on `master` since `357c825` (vaam-apps/vpay#295, 2026-10-20),
and its webhook URL is registered by hand (_by vpay itself since 2026-10-22,
RFC-0013 steps 2–4; see `vpay-notchpay`_). The oracle argument stands on its
own. Those three vpay texts are still uncorrected on `master` at `b8be107`
(2026-10-20, the merge of vaam-apps/vpay#285, which added RFC-0013);
RFC-0013's delivery step 0 corrects them. **Updated 2026-10-21:**
vaam-apps/vpay#319 is that step for this item; on a `master` that contains
it, all three carry a dated correction.

**There is no rate limit**, and the module says so plainly: a caller who knows
a live `provider_reference_id` can hold one charge at roughly one rail request
per worker claim. Bounded only by the 16 KiB body limit and the dedupe key.

## `/dash/v1` — the dashboard (owned by `vpay-dashboard`)

> **Superseded 2026-10-27 (vaam-apps/vpay#383).** Everything below about staff
> routes, `require_dashboard_token`, `dashboard_client` and `/dash/v1/oauth` is
> **history**: the staff routes are deleted, `/dash/v1` and `$procs` accept only
> COSE_Sign1 messages under a paired console key, and `/svc/v1` (business
> surface) pairs and revokes keys. Read `vpay-dashboard` for the current
> surface. Still true: the two `DASH_ROUTES` reads, the five `$procs` searches,
> and, since vpay#377, `only_dashboard_procedures`, which answers `404` for any
> other procedure name (the merchant MCP procedures are in the same schema).
>
> **Corrected 2026-10-30 (vaam-apps/vpay#390, VPA-3; #391, VPA-4).** The staff
> routes are back **where `auth.methods` serves `human_login`** (permitted, and
> both `staff_auth` and `dashboard_client` written) — not on vaam's
> `[keypair, hmac_webhooks]` deployment. `staff::STAFF_ROUTES` lists **eleven**
> as of `10f42747`: the eight in the table below plus `GET /dash/v1/staff/sso`,
> `POST /dash/v1/staff/sso/start` and `POST /dash/v1/staff/sso/callback`. They
> are merged in **outside** the envelope; where the method is not served none is
> mounted and every one is the honest `404`. `require_dashboard_token` is not
> back: a session bearer on `/dash/v1` is checked by
> `envelope::console::session_scope`, beside the console key, with the envelope
> in `Optional` mode. A request that is signed **and** carries a bearer is `400`;
> writes stay key-only. The paragraph and table below remain the pre-#383
> record; the current surface is `vpay-dashboard`'s, and vpay
> `docs/flows/dashboard-auth/human-login.md` § "When it is served".

Two `GET` reads from `DASH_ROUTES`, eight unauthenticated staff routes merged
in from `staff::routes()`, and the CrateStack procedure transport
`nest_service`d at the same prefix. The staff router is built inline.
`STAFF_ROUTES` is a separate `(path, methods)` list kept beside it for the
boundary walk, not its source. _(This said "merged in from `STAFF_ROUTES`"
until 2026-09-23.)_ The whole nest is **conditional** on the `management`
surface being enabled (since 2026-09-16, ADR-0022) **and** on the deployment
having both a `dashboard_validator` and a `dashboard` binding. A deployment
with no `dashboard_client` mounts nothing, and every `/dash/v1/…` path falls
through to the outer honest 404.

| Method | Path                                      | Notes                                                                                |
| ------ | ----------------------------------------- | ------------------------------------------------------------------------------------ |
| GET    | `/dash/v1/payment_intents`                | `DASH_ROUTES`, behind `require_dashboard_token`; refuses `customer` since 2026-09-23 |
| GET    | `/dash/v1/payment_intents/{id}`           | same                                                                                 |
| POST   | `/dash/v1/staff/login`                    | `staff::routes()`, outside the token layer                                           |
| POST   | `/dash/v1/staff/totp`                     | same                                                                                 |
| POST   | `/dash/v1/staff/password`                 | same                                                                                 |
| GET    | `/dash/v1/staff/session`                  | same                                                                                 |
| GET    | `/dash/v1/staff/session/stage`            | same                                                                                 |
| POST   | `/dash/v1/staff/logout`                   | same                                                                                 |
| GET    | `/dash/v1/oauth/authorize`                | same                                                                                 |
| POST   | `/dash/v1/oauth/token`                    | same                                                                                 |
| POST   | `/dash/v1/$procs/searchPaymentIntents`    | CrateStack transport                                                                 |
| POST   | `/dash/v1/$procs/searchRefunds`           | CrateStack transport                                                                 |
| POST   | `/dash/v1/$procs/searchWebhookDeliveries` | CrateStack transport                                                                 |
| POST   | `/dash/v1/$procs/searchCustomers`         | CrateStack transport                                                                 |
| POST   | `/dash/v1/$procs/searchCheckoutSessions`  | CrateStack transport                                                                 |

`/dash/v1` is **read-only structurally, not by promise**:
`require_dashboard_token` refuses any method that is not `GET`/`HEAD` with a
`403` _before_ the router matches, so a write mounted here would be a refused
request rather than an unlogged one (ADR-0008 wants an `audit_log` row per
dashboard write and none exists). The `$procs` transport is POST-only and
therefore uses a **separate** middleware,
`require_dashboard_procedure_token`.

> **Docs↔code disagreement (code wins).** `backends/crates/vpay-db/src/schema.rs`'s
> test is named `no_generated_model_route_is_mounted_only_the_one_procedure_is`
> and asserts "the one procedure this transport mounts"; `vpay_api::router`'s
> comment and `schema/search_payment_intents.rs`'s module docs say the same.
> That was true for Lane C. `procedure_router` mounts **every** procedure in
> the `ProcedureRegistry`, and `schemas/vpay.cstack` now declares **five**.
> Only `searchPaymentIntents` is exercised over HTTP by any test. And since
> 2026-09-23 the test's "no model route is mounted" half probes **19** of the
> schema's **20** models, because `manual_payments` (step A) is not in its
> `MODEL_TABLES`. See `vpay-dashboard`.
