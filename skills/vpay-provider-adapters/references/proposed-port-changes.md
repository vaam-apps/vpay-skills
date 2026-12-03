# Proposed port changes that do not exist

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first.

## Proposed port changes that do not exist (2026-09-23)

~~Four Draft RFCs~~ **Ten RFCs as of 2026-10-20** — the four merged by
vaam-apps/vpay#244 as `7997536b` (`docs/rfc/0004`, `0006`, `0007`, `0008`),
and 0009 to 0014 added from 2026-10-16 to 2026-10-20 (0014 is the last
paragraph of this section) — would change this port or add to it. (This
sentence said "Four" until 2026-10-20, although the list below had grown to
seven by 2026-10-17, and "Nine" for part of 2026-10-20.) **None of it is built beyond what each
bullet says, and the capability list above is complete as of 2026-10-20.** Do
not write an adapter against any of the following, and do not treat a Draft
section as a decision:

> **Rewritten 2026-10-20 for the Notch Pay adapter.** RFC-0012 and RFC-0013
> were first read on vpay's `claude/happy-hopper-r3h6rz` branch, merged the
> same day as `b8be107` (vaam-apps/vpay#285), and re-read at `b8be107`, whose
> tree is identical to that branch's last commit; both RFCs had changed only in
> formatting. The RFC-0012 bullet and the client-crate section below were then
> rewritten from vaam-apps/vpay#295 (read at `bf96e50`), which builds the
> adapter and merged to `master` as `357c825` the same day. On a tree older
> than that, the client is linked by nothing and RFC-0012 is gated. This
> page's stamp is not moved: moving it means re-verifying the whole page
> (VERSIONING.md).

> **Qualified 2026-09-23.** Since vaam-apps/vpay step A (RFC-0004 §§ 5–6,
> merged in vaam-apps/vpay#251), RFC-0004 is Draft **except** § 5's `customer` list filters
> and § 6's manual payments, accepted through ADR-0024 and built. **Neither
> touches this port**: no capability, no adapter method, no `ProviderFlow`.
> Everything below — § 7 included — is still Draft. One name collides: step
> A's `out_of_band[method]=bank_transfer` is a **label a merchant sends** when
> recording an invoice paid outside vpay. It is not a rail, reaches no
> adapter, and is not RFC-0007's `bank_transfer`, whose shape below is still
> an open question.

> **Qualified 2026-10-17, and again on 2026-10-23.** RFC-0004 § 7 and
> RFC-0008 are **accepted** through ADR-0029 (vaam-apps/vpay#275). On
> 2026-10-23 **one** of their identifiers was built:
> `Capabilities::method_types` (§ "Method types" below), with D12's two
> wallet spellings and D13's `collapse`, both confirmed by the maintainer
> that day. **The rest below still does not exist**, and an adapter written
> against it is written against a design, as RFC-0010 and RFC-0011 are.
> ADR-0029 D2 says each capability lands with its first consumer; do not add
> one to the port ahead of the adapter that declares it. D8 and D9 (fee
> ascending) are **reopened**: the maintainer asked for "a score of each
> payment solution for each checkout", and RFC-0008's 2026-10-23 revision
> proposes one. D14–D17 (`card`'s presentation, `routing.requires`, fee
> schedules on the provider account) are still proposed.

- **RFC-0004 § 7 — one adapter per provider.** Every card or bank PSP that
  meets four hard rules gets its own adapter. The rules: vpay never holds the
  money; no card number reaches `vpay-server`; a secret-authenticated status
  query; a stub-able contract. Refunds, off-session charging and bank
  transfer become capabilities. It would add `supports_off_session`,
  `charge_stored`, `method_types`, `amount_limits` and
  `ProviderFlow::Instructions`. _Accepted 2026-10-17 (ADR-0029)._ **Only
  `method_types` exists, since 2026-10-23**; the other four do not.
- **RFC-0006 — card processing without a PSP.** A separately deployed card
  vault (`vpay-vault`), never linked into `vpay-server`, which appears to the
  core as one more rail (`vpay_vault`). It would also add
  `ProviderFlow::Embedded`, later.
- **RFC-0007 — bank transfers reconciled from statements.** It leaves open
  whether `bank_transfer` is an adapter whose `query_status` answers
  `Unsupported`, or a new kind of settlement source.
- **RFC-0008 — routing.** It separates the method type (`mtn_wallet`) from
  the rail (`notchpay`). _Accepted 2026-10-17 (ADR-0029, less its § 7 on
  health); **revised 2026-10-23** to a score per checkout, and **partly
  built** the same day_ (§ "Method types" below): `payment_method_types`
  accepts `mtn_wallet` and `orange_wallet` beside rail codes, and the router
  is `vpay_core::routing::route`. ~~"Today `payment_method_types` holds rail
  codes … no router exists."~~ That was true until 2026-10-23.

- **RFC-0009 — provider accounts per merchant** (added 2026-10-16, not
  part of vaam-apps/vpay#244; **revised 2026-10-22** in vaam-apps/vpay#336).
  It has two phases:
  - **Phase A** is for projects of one company: `deployment.legal_entity`, a
    `legal_entity` on each merchant, a boot refusal for a second company, and
    `charges.provider_account_id`, recorded as `default`. No trait change.
    **Built 2026-11-27** (vaam-apps/vpay#422, #423).
  - **Phase B** is for other companies, on Stripe Connect's shape, the
    maintainer's preference:
    - `acct_…` accounts in the database;
    - the operator's platform client honouring `Stripe-Account`;
    - a separate onboarding application (`frontends/apps/onboarding`, with
      `/onboard/v1` and account links);
    - per-account callbacks at
      `/provider/{code}/{provider_account_id}/callback`;
    - sealed rail secrets;
    - the original § 2 two-level merge, where a key at both levels refuses
      to boot;
    - **application fees**, the one place the trait would change: the
      submit request would carry the fee, and only rails that can split a
      payment may take it. They conflict with ADR-0029 D1 rule 1 as
      written, and need an amending ADR and counsel first.

  **None of it exists**: see the section above for what the tree does today.
  `Stripe-Account` is still accepted and ignored for every client, and
  `application_fee_amount`, `transfer_data` and `on_behalf_of` are still
  refused with a `400`. _(This bullet described only the 2026-10-16 proposal
  — `provider_accounts` in YAML, "No trait method changes" — until
  2026-10-22.)_

- **RFC-0010 — a Stripe adapter** (added 2026-10-17). `vpay-adapter-stripe`,
  rail code `stripe`, Stripe's hosted Checkout as one more `Redirect` rail:
  `POST /v1/checkout/sessions` with the charge reference as the
  `Idempotency-Key`, `GET /v1/checkout/sessions/{id}?expand[]=payment_intent`
  as the authoritative read, `POST /v1/refunds` by `payment_intent`. It
  would be the **first `RefundDestination::Origin` rail**. The two core
  changes the RFC names **landed on 2026-10-17 as its delivery step 1**:
  `refund_at_rail` puts the charge's `provider_txn_id` into the refund
  `ChargeRef`'s `ref_extra` under `REFUND_PROVIDER_TXN_ID_KEY`, and the
  conformance premise guard was relaxed with its three debts paid — the
  refund-destination section above has both. Steps 2–7 are unbuilt. Its
  callback URL is registered with Stripe, never sent per request,
  so `the_submit_tells_the_rail_where_to_call_back` cannot hold on it as
  written. **No crate, no mapping, no stub exists**, and nothing has called
  Stripe from this repository.
- **RFC-0011 — a PayPal adapter** (added 2026-10-17). `vpay-adapter-paypal`,
  rail code `paypal`, Orders v2 as one more `Redirect` rail:
  `POST /v2/checkout/orders` with `payment_source.paypal` and the charge
  reference as `PayPal-Request-Id`, the `payer-action` link as the redirect,
  `GET /v2/checkout/orders/{id}` as the read, refunds on the capture id. Its
  one design decision: **PayPal's wallet is not captured on approval**
  (`ORDER_COMPLETE_ON_PAYMENT_APPROVAL` is documented for alternative
  payment methods only), so the RFC puts the
  `POST /v2/checkout/orders/{id}/capture` call **inside `query_status`**
  when the order is `APPROVED`, idempotent on a derived request id, rather
  than adding a `complete` method to the port. It times out an unapproved
  order locally (PayPal's status enum has no expired value) from PayPal's
  documented three-hour validity. It proposes two small core changes of its
  own — the hosted checkout's return page pulling the poll forward, and
  `sandbox` as a livemode stub marker — and shares RFC-0010's two. **No
  crate, no mapping, no stub exists**, and nothing has called PayPal from
  this repository.
- **RFC-0012 — a Notch Pay adapter** (added 2026-10-20; Draft, **admitted
  under ADR-0031 (rule 3 amended) and built the same day**, in
  vaam-apps/vpay#295, `357c825`). Notch Pay fails ADR-0029 D1's third rule
  **as ADR-0029 wrote it**: `GET /payments/{reference}` accepts the key
  Notch Pay calls public. The maintainer first chose to ask Notch Pay in
  writing (way A) and emailed them. With no answer the same day, they wrote
  "Let's do a full implementation and warn the developer about the risks in
  prod. They never answered to me too". **ADR-0031** then amended rule 3 for
  every provider, on six conditions (way B, taken openly). The adapter,
  `vpay-adapter-notchpay`, is a `Push` rail on `cm.mobile` (and, since
  2026-10-23, `cm.mtn` / `cm.orange` per charge), the first
  shipping `Origin` rail, with refunds as the declared token
  `notchpay::refund`. **It has called Notch Pay's sandbox, and nothing
  else**: RFC-0012's step 5 ran on 2026-10-21 (three test-mode payments
  through the adapter, from the maintainer's MacBook: one `succeeded`, one
  `failed`, one short `amounts.total` refused as `Malformed` and never a
  success; since 2026-10-23 that refusal is `NeedsReconciliation`, which
  escalates the charge to `unresolved` at once), after step 1's probe the same day. No production, no live key,
  no webhook received by vpay, no refund. _(This said "no webhook received"
  until 2026-10-24, when the sandbox delivered four to a capture endpoint
  registered in its dashboard, and the adapter's `verify_callback` verified
  them offline; none has reached a running vpay.)_ Load the `vpay-notchpay` skill before
  touching it. Write "admitted under ADR-0031",
  **never** "rule 3 passes", and do not weaken any of ADR-0031's conditions:
  `X-Grant` on every call, boot refusing a missing private key, the
  documented exposure, the boot warning, the amount check, the open question.
- **RFC-0013 — vpay registers its own callback endpoints. Steps 2–4 built
  2026-10-22, for Notch Pay** (vaam-apps/vpay#340, merged as `8504536f`).
  Read `docs/rfc/0013-vpay-registers-its-own-callbacks.md` § "As built"
  before touching it. What exists: the port's `CallbackUrlMode`,
  `callback_url_mode`, `callbacks_are_coherent` and
  `ensure_callback_endpoint` (above); `JobKind::EnsureCallbacks`, the sixth
  singleton, dedupe key `ensure:callbacks`, migration `0051`, hourly and
  five minutes after a `Transport` or database failure, **never `Err`**; the
  lock `vpay_db::lock_keys::CALLBACK_REGISTRATION` (`vpaycbk`,
  `pg_try_advisory_xact_lock`, one transaction per rail);
  `providers[].callbacks.register` (`ensure` | `check` | `off`, refused on a
  `PerRequest` rail as `ConfigError::CallbacksOnPerRequestRail`; unset, the
  adapter's `default_callback_registration`, which is `ensure` everywhere but
  `notchpay`, `off` since 2026-10-23 — it said "`ensure` default" until then);
  `vpay-server callbacks ensure [--check]`; the counter
  `vpay_callback_endpoint_checks_total{provider,state}`, which the chart's
  `VpayCallbackEndpointUnconfirmed` alerts on (2026-10-23,
  `docs/runbooks/callback-endpoints.md`). A new `Registered` rail is covered
  by it with no rule change, because the rule groups `by (provider)`. The marker is
  `vpay:{deployment.name}:{rail}:default`. **Never run against a real Notch
  Pay account** (delivery step 5); Stripe and PayPal have no adapter. On
  2026-10-23 the Notch Pay probe made the same `POST /webhooks` call with a
  public URL: the sandbox listed it with `"url": null`, delivered nothing in
  21 minutes, and answered `404` to `GET`, `PUT` and `DELETE` by id. So on
  that evidence an endpoint `ensure_callbacks` creates on Notch Pay receives
  nothing, for a reason still unknown, and `present` or `created` means
  "listed", not "delivering" (the `vpay-notchpay` skill). One registered by
  hand in the dashboard does deliver: four signed webhooks to a capture
  endpoint on 2026-10-24, none yet to a running vpay. _(This said the
  sandbox "stored `"url": null`" until 2026-10-24: the listing shows `null`
  for the dashboard endpoint too.)_ **So since 2026-10-23 an unset `register`
  asks a Notch Pay account nothing** (above); `ensure` must be written. Where
  it differs from the RFC: `Drifted` and `retirable` are new; Notch Pay's
  endpoint is recognised by a URL tag in its description, because Notch Pay
  answers `"url": null`; nothing is ever retired or repaired on Notch Pay
  (no working `DELETE`, no `PUT`), which since 2026-10-23 is the maintainer's
  decision rather than a gap ("an operator's task only, not code"); a
  counter, not a gauge.
  _(The original entry, "added 2026-10-20; Draft, nothing in it is built", is
  kept below as written.)_
- ~~**RFC-0013 — vpay registers its own callback endpoints** (added 2026-10-20;
  Draft, **nothing in it is built**).~~ On a rail whose callback URL is
  registered with the provider account instead of sent on each request —
  Stripe, PayPal and Notch Pay; only Notch Pay has an adapter, and only on a
  vpay branch (2026-10-20) — vpay would make
  sure one endpoint it created exists at the effective callback URL, in a
  worker singleton job (proposed kind `ensure_callbacks`, hourly) and a
  proposed command `vpay-server callbacks ensure`, **never on the boot path**,
  and would never modify or delete an endpoint it did not create.
  `mtn_momo` and `orange_money` take the URL per request (`X-Callback-Url`,
  `notif_url`) and would be asked nothing. It proposes two port additions,
  **`Capabilities::callback_url_mode`** (`PerRequest` | `Registered`) and
  **`ProviderAdapter::ensure_callback_endpoint`** (defaulting to
  `Unsupported`), and a `providers[].callbacks.register` setting. **None of
  those names exists** — no `callback_url_mode`, `CallbackUrlMode`,
  `ensure_callback_endpoint` or `EnsureCallbacks` appears under `backends/` as
  of 2026-10-20. The RFC ties the port shape to the first adapter that
  registers an endpoint (its delivery step 2, which also needs a pull request
  against `vpay-skills`); until then do not add either to the port. The
  maintainer's decision of 2026-10-20 is the premise — "never miss a
  webhook" — and the design, the schedule and the open questions (seven as of
  2026-10-20) are still Draft. One of them is a rail that can register its URL
  only in a dashboard, as Flutterwave's documentation reads: it would declare
  `Registered` and leave `ensure_callback_endpoint` at `Unsupported`, and
  whether that needs a third mode is open (question 7).
  **Until it lands, registering a webhook with Stripe, PayPal or Notch Pay is a
  manual step for the merchant or operator** (RFC-0010 § 9, RFC-0011 § 9,
  RFC-0012 § 9) — _no longer true of Notch Pay from 2026-10-22_; on MTN a production callback host is a domain registered on
  MTN's portal with the API user, and the RFC finds nothing there for vpay to
  register at startup.
  Registration would change how soon a hint arrives, not what a hint can do:
  callbacks stay hints, and the poll ladder settles a charge whose callback
  never came (RFC-0013 § "What a missed callback costs").

Continued in [notchpay-client-fapshi-and-rfc-0014.md](notchpay-client-fapshi-and-rfc-0014.md).
