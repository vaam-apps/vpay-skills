# The divergences an integration actually hits

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first. It continues [stripe-compat.md](stripe-compat.md).

## The divergences an integration actually hits

- **No API keys.** `apiKey`, `stripeAccount` and Connect mean nothing.
  `Stripe-Version`, `Stripe-Account`, `Stripe-Context` and `X-Stripe-Client-*`
  are **accepted and ignored** — a `Stripe-Account` is deliberately _not_ a
  `400`, because a documented "Connect is not a thing here" is a better
  diagnostic than a refusal.
- **No dated API version.** vpay advertises none and echoes none, so
  `obj.lastResponse.apiVersion` is `undefined` and pinning `apiVersion` has no
  effect.
- **`payment_method_types` is required and non-empty**, and each entry must
  name a rail this deployment has enabled. A copied
  `automatic_payment_methods: { enabled: true }` is silently dropped and the
  request is then refused for the missing required field, naming it.
- **`confirm: true` on create is refused**, with `param: "confirm"` and a
  message naming `POST /v1/payment_intents/{id}/confirm`. It used to be dropped
  silently, which left a merchant believing they had charged someone.
  `confirm: false` is accepted, because it asks for what the endpoint does.
- **`payment_method_data.type` is a rail code** — `mtn_momo`, with the
  instrument under a key of the same name
  (`payment_method_data[mtn_momo][msisdn]`) — **or, since 2026-10-23, a
  payment-method type** (`mtn_wallet`, `orange_wallet`), which vpay routes to
  a rail, with the instrument under the type's key and an optional
  `payment_method_options[<type>][rail]` pin. Stripe's own
  `payment_method_options` is a per-type options hash, so the shape is
  Stripe's; the `rail` key is vpay's. TypeScript users need a cast for both:
  stripe-node's generated types know Stripe's methods, not vpay's rails or
  types. No Stripe-compat case exercises a method type yet.
- **The fields that decide _where_ or _when_ money moves are refused, not
  ignored**, with a `400` naming the field in `error.param`: `capture_method`
  with any value but `automatic`, `application_fee_amount`, `transfer_data`,
  `on_behalf_of`. Both POST bodies carry the same refusal set. Ignoring any of
  them would settle a merchant's money at a time, or to an account, they did
  not ask for and could not see in the response.
- **Everything else Stripe sends that vpay does not implement is accepted and
  ignored** — the default, not the exception. Neither `CreateParams` nor
  `ConfirmParams` has `deny_unknown_fields`, because a `400` per field a Stripe
  SDK adds of its own accord would make vpay unusable from the SDKs this work
  exists to support. `setup_future_usage`, `confirmation_method`,
  `receipt_email`, `statement_descriptor`, `expand` and `metadata` all leave
  the payment as requested (`metadata` is stored; the rest dropped). The line
  between the two halves is whether the absence is visible in the response.
- ~~`customer` … dropped.~~ **Corrected 2026-09-23: `customer` on
  `paymentIntents.create` has been accepted and _stored_ since 2026-09-06**
  (migration `0034`, vpay `0fc5dcf`): it resolves through
  `vpay_api::v1::customers::resolve_for_attachment`, stamps the customer's
  retention clock, and renders back as the intent's `customer`. So it is
  neither ignored nor harmless to copy: a `cus_…` that is not this merchant's
  is a `400` naming `customer` (never a `404` — the uniform answer keeps it
  from being an oracle), where Stripe would take a Stripe customer id. This
  page listed it among the dropped fields because vpay's own
  `docs/flows/stripe-sdk-compat.md` still did, as of `b747e5d5`; ~~the code is
  right and the flow doc is stale~~ **vaam-apps/vpay#255 (2026-09-24) fixed the
  flow doc** ("`metadata` and `customer` are stored; the rest are dropped"), so
  the two now agree at `a33aac61`.
- **`client_secret` is on `create` and `retrieve` only.** Absent from
  `confirm`, `cancel`, `list` and every webhook body. `amount_received`,
  `capture_method` and `confirmation_method` are genuinely absent although
  stripe-node's types declare them present — a type-level lie with no runtime
  effect, since `StripeResource._makeRequest` casts and never validates.
- **`next_action` is only ever `redirect_to_url`**, and only on a redirect
  rail. A push rail leaves it `null`.
- **Currencies are XAF and EUR**, integer minor units.
- **There is no `failed` status.** A refused charge returns the intent to
  `requires_payment_method` with `last_payment_error` set.
- **`405` and `413` carry neither the envelope nor the header.** `405` is
  axum's own with an empty body; `413` is tower-http's, `text/plain`. Neither
  passes through `ApiError::into_response`. The consequence is worse than a
  missing header and is **measured, not inferred**
  (`sdks/stripe-compat/src/errors.compat.test.ts`): stripe-node meets a
  non-JSON body by discarding everything it knows and throwing
  `StripeAPIError: Invalid JSON received from the Stripe API` with `statusCode`
  and `headers` both `undefined`. **A merchant cannot tell a 405 from a 413
  from a proxy's HTML 502** — the only thing that survives is `err.requestId`.
  A `method_not_allowed` renderer and an envelope for the body limit would fix
  both; neither exists.
- **`search` and `/v1/balance`** are not routed and answer the honest
  `404 unknown_route`. ~~`POST /v1/refunds` is in that list.~~ **Corrected
  2026-09-16:** RFC-0003 § 2 mounted it along with `POST /v1/refunds/{id}`,
  `GET /v1/refunds` and `POST /v1/refunds/{id}/cancel`; `GET /v1/refunds/{id}`
  has been routed since 2026-09-05 (issue #45). All five answer Stripe-shaped
  bodies, but **nothing in `sdks/stripe-compat` drives any of them through
  stripe-node's `refunds` resource** — that package has no refund case at all
  as of 2026-09-16 — so `stripe.refunds.create()` and
  `stripe.refunds.retrieve()` working is **untested rather than known**,
  exactly as `stripe.events.list()` is.

- **Two Stripe spellings started to mean something** since vaam-apps/vpay
  step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251): `customer` on
  `paymentIntents.list`, `checkout.sessions.list` and `refunds.list` now
  filters (it was ignored, answering the whole list), and
  `invoices.pay(id, { paid_out_of_band: true })` records the invoice paid out
  of band — ADR-0024 D5 chose Stripe's spelling so that exactly this call
  works. **Neither is driven through stripe-node** by `sdks/stripe-compat` as
  of 2026-09-23, which has no invoice or list-filter case, so both are
  untested rather than known from that side. _(Narrowed 2026-11-17, issue #91:
  the invoice half now is — see § Invoices below. The `customer` list filter
  still has no stripe-node case.)_

### Invoices: `stripe.invoices` works, `stripe.invoiceItems` cannot (2026-11-17, issue #91)

`sdks/stripe-compat/src/invoices.compat.test.ts`, **six cases, every one
asserting response bodies**, drives `stripe.invoices` through the nine routes
it can reach: `create`, `retrieve`, `update` (key-wise `metadata` merge),
`del` (`{"object": "invoice", "deleted": true}`, then a `404`), `list` with
`autoPagingToArray`, `finalizeInvoice`, `voidInvoice` (after the `409` naming
the live intent, once it is cancelled), `markUncollectible`, and `pay` —
cast-free with Stripe's own `paid_out_of_band: true`, and with **one cast**
(`payInvoiceHosted` in `src/client.ts`) for the hosted
`success_url`/`cancel_url` that Stripe's `InvoicePayParams` lacks.

- **`stripe.invoiceItems` reaches none of vpay's line routes.** stripe-node
  addresses `/v1/invoiceitems`; vpay mounts `/v1/invoice_items`. The sealing
  client refuses the unknown operation **unsent** (`404`,
  `unknown_operation`), and a case pins that. The suite adds lines through the
  same client's `rawRequest`. A merchant porting Stripe code must do the same,
  or use `@vaam-apps/vpay-sdk`'s `invoiceItems`.
- **`stripe.invoices.listLineItems`** (`/v1/invoices/{id}/lines`) is not
  mounted either.
- **Run once, outside the compose job:** 6 of 6 passed against the branch's
  own `vpay-server` run natively over a Postgres container with the
  `just gen-demo-keys` overlay — no worker, rails or receiver, which no invoice
  case needs. CI's `e2e (compose)` job is the first place they run beside the
  other five files.

### Refunds: two divergences a Stripe-shaped client meets, and one it cannot

Neither divergence is Stripe's and both are deliberate.

- **`destination[<rail_code>][msisdn]` is required on `mtn_momo` and
  `orange_money`**, because a refund there is an outbound transfer and needs
  a payee (RFC-0003 § 1); `notchpay` refunds to the instrument that paid and
  refuses one. **Since issue #56's lookup controls (vpay#404, 2026-11-17)
  a refund that carries a `destination` also needs the credential to hold
  `account_holders:read`** — a `payments:write`-only credential is `403` once
  the request is otherwise valid (after the intent's `404`, the no-charge
  `409`, the `supports_refunds` `400` and the amount and `destination` `400`s
  in `vpay_api::v1::refunds::resolve_target`), before the account-holder
  lookup — on `orange_money` too, where no lookup is made, because the scope
  check precedes the capability branch. A deployment with no
  `privacy.lookup_audit_salt` answers it `500`. It also spends the lookup rate-limit
  budget and writes `audit_events` rows wherever the rail supports a lookup.
  See the `vpay-customers` skill. The key is the charge's rail code or, since 2026-10-24, the
  payment-method type the charge records (`destination[mtn_wallet]` for a
  routed `mtn_wallet` charge); another type is a `400`. Stripe has no such parameter, so a copied
  `stripe.refunds.create({ payment_intent })` is a `400` naming `destination`.
  The rail code is the **outer key** and must be the one the charge was
  confirmed on — the server reads that off the charge and refuses any other.
  The `msisdn` **must start with `+`**: `+237600000200` is a payee and the
  bare national `600000200` is a `400`, even though `GET /v1/account_holders`
  takes the bare form. Do not normalise it on the client; the rule is the
  server's and it may widen.
- **`POST /v1/refunds/{id}` takes `metadata` and nothing else**, which _is_
  Stripe's contract. vpay diverges on the refusal: Stripe answers an
  unaccepted parameter with `parameter_unknown`, vpay answers a `400` naming
  the parameter it will not take (`amount`, `reason`, `payment_intent` or
  `destination`) and says to cancel and re-create instead.

And the one no compatibility note can carry: **a `201` does not mean money
came back.** The refund is `pending`, no rail in this repository has ever
returned money, and nothing settles a `pending` refund (RFC-0003 open question
8). A `charge.refunded` arrives — first emission in this repository's history,
2026-09-16 — carrying `status: "pending"`, and no second event follows.

## Webhooks

`stripe.webhooks.constructEvent(rawBody, header, secret)` takes the header
**value**, not the request, and verifies
`t=<unix>,v1=<lowercase hex HMAC-SHA256 of "<t>.<raw body>">` with a 300 s
tolerance — byte-identical to vpay's `Vpay-Signature`. vpay's deliverer sends
`Vpay-Signature` **and** `Stripe-Signature` carrying the same string byte for
byte, so `req.headers["stripe-signature"]` works unedited. `Vpay-Signature`
stays the authoritative name in vpay's own documentation.

`sdks/stripe-compat/src/webhooks.compat.test.ts` is an **observation**, not an
argument from the scheme being identical: it makes a payment through the
official package, waits for the worker to settle it, pulls the delivery out of
the WireMock receiver's own request journal (`GET /__admin/requests` — what a
receiver _got_), and passes the recorded bytes and header straight to
`constructEvent`. **The bytes are never re-serialised**: the signature covers a
body, and parse-and-reprint is the commonest way a merchant breaks their own
verification. Both refusals are asserted too.

## There is no Rust twin

`async-stripe` builds its client around a headers/secret pair and has no
per-request async hook equivalent to stripe-node's `RequestAuthenticator`.
Reaching the same result means wrapping its transport in custom middleware,
which was scoped as a follow-up. Rust merchants use `sdks/rust`. Three ⛔ rows
in the gap ledger cover it.
