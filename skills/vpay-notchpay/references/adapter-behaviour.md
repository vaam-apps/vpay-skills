# How the Notch Pay adapter behaves, and why

Part of the `vpay-notchpay` skill: read [SKILL.md](../SKILL.md) first.

## How the adapter behaves, and why

- **`Push`, XAF only; the channel is per charge since 2026-10-23.** The
  adapter serves two payment-method types (`Capabilities::method_types`:
  `mtn_wallet`, `orange_wallet`) and sends `cm.mtn` or `cm.orange` from
  `ChargeRef::method_type` (`method_type_channel`, `channel_for`; RFC-0012
  step 8). A charge confirmed by the rail code `notchpay` carries no type and
  keeps `settings.channel`, which boot still holds to exactly `cm.mobile`:
  `cm.mtn` or `cm.orange` configured for a whole deployment would fail every
  payer on the other network. ~~"`cm.mtn` and `cm.orange` wait for ADR-0029
  D6"~~ was true until 2026-10-23. **Stub-proven in vpay**: the stub's `process`
  mapping admits the three channels, and `confirm_rails.rs` reads the channel
  off its journal. ~~No sandbox payment has used `cm.mtn` or `cm.orange`.~~
  Since 2026-10-23 the probe has: every MTN and Orange outcome number read on
  them what it reads on `cm.mobile`, and a number from the other network is a
  `422` on `errors.phone`, which the adapter maps to `invalid_payer` since
  2026-10-23 (above; it was `provider_error`).
  vpay itself has sent neither. Notch
  Pay is the first rail the router can choose **for either network**: with
  equal weights it wins `orange_wallet` over `orange_money` on the tie-break
  (`notchpay` < `orange_money`), and loses `mtn_wallet` to `mtn_momo`. That
  is `provisional-1`'s tie-break, not a decision about Notch Pay, and the
  maintainer kept it on 2026-10-23 (RFC-0008 § R8); an operator changes it
  with `routing.weights` (`vpay-ops`).
- **A charge is two port calls, with a commit between them** (since
  2026-10-23, ADR-0032; `submit` was both wire calls until then). The
  adapter declares `SubmitSteps::PrepareThenSubmit`. **`prepare`** is
  `POST /payments` (amount, `XAF`, `phone` as `+`-prefixed E.164, our UUID
  as `reference`, optional `description`, and nothing else of the payer's):
  it creates the payment, **prompts nobody**, and returns the `trx.…` from
  `transaction.reference` as `notchpay_reference`. The core commits it on
  the charge (`Charges::record_prepared`) and writes the `submit` row.
  **`submit`** is then `POST /payments/{notchpay_reference}` with `channel`
  (the charge's, above) and `data.phone`, which prompts the payer;
  `Submitted` carries the same key material. `submit` on a charge holding no `notchpay_reference` is
  `NeedsReconciliation` before any request; the core never sends one. The
  wire is the same two requests, bodies and order step 5 sent, except that
  the process body's `channel` now follows the charge's method type.
- **Since vaam-apps/vpay#304, payments are addressed by Notch Pay's
  reference** (`NOTCHPAY_REFERENCE`, `"notchpay_reference"` in `ref_extra`),
  because the sandbox answered `404` to ours (item 2). Do not "simplify" it
  back to our reference: every Notch Pay call would `404`. Every payment
  answer must name the charge's reference as `trxref`, or it is
  `Malformed`. A read of a charge with no `notchpay_reference` is
  `NeedsReconciliation` before any request, never `NotFound` (lost key
  material, as Orange's `pay_token`, which moved with it). It was `Config`
  until 2026-10-23, which dead-lettered the poll job.
- **`409`** (crash retry) is now `prepare`'s, and `PriorSubmits` decides it
  (2026-10-23, ADR-0032). **No `submit` row for the charge**
  (`PriorSubmits::None`): an earlier initialize lost its answer and nobody
  was prompted, so it is `Rejected { provider_unavailable }` — the charge
  fails through the declined path and the payer retries on a new charge.
  **A `submit` row exists** (`Some`): a one-call build's process may have
  prompted, so it stays `NeedsReconciliation` (`Malformed` until
  2026-10-23; the maintainer's decision of 2026-10-21, because Notch Pay
  cannot find a payment by our reference), and the worker escalates the
  charge to `unresolved` and never sends it again. A charge that holds
  `notchpay_reference` is never prepared again: `prepare` answers it back
  with no request, and the resubmit goes straight to `submit`, whose own
  repeat ("already processed") is read and reported `Submitted`.
  ~~**This leaves a crash window** … Do not claim it closed.~~
  **Corrected 2026-10-23:** the window after the prompt is closed on vpay's
  side, because the prompt is sent only once the `trx.…` is committed. A
  crash now leaves one of: nobody prompted and nothing held (the charge
  fails); nobody prompted and the reference held (the resubmit prompts by
  it); possibly prompted and the reference held (the read decides).
  Charges a one-call build left in flight — an unanswered `submit` row and
  no `trx.…` — stay with an operator. The orphan a lost initialize leaves
  expires on Notch Pay; until then the public key could process it, which
  is ADR-0031's accepted exposure, not a new one. **Not run against Notch
  Pay by vpay**: proven against WireMock and a real Postgres only. The probe
  measured Notch Pay's side on 2026-10-23: the `409` body above, and a
  never-processed payment still `pending` after an hour.
- **The conformance suite selects key material per rail** since #304
  (`submitted_key_material`, beside `documented_declines`), not by flow: a
  push rail is not necessarily addressed by our reference. The submit and
  duplicate cases assert that the key material round-trips, and
  ~~`notchpay_a_duplicate_it_cannot_resolve_fails_closed`~~ (until
  2026-10-23) `notchpay_a_duplicate_a_submit_may_have_prompted_for_fails_closed`
  and `notchpay_a_duplicate_no_submit_prompted_for_is_a_clean_decline` pin
  the `409` rule, one per `PriorSubmits`.
  The stub matches only `/payments/trx\.test_…`.
- **A `404` is `NotFound` only if the message is Notch Pay's "Payment not
  found".** Any other `404` is `Config`: a wrong base path, or an unknown
  Sync account. Reading those as "no such payment" would resubmit a live
  one.
- **Statuses** (RFC-0012 § 4): `pending`, `processing` and `incomplete` are
  `Pending`. `incomplete` is never a success. `complete`, `refunded` and
  `partialy-refunded` (Notch Pay's spelling) are `Succeeded`, with the
  amount and `amounts.total` check, recording `id` or, when absent (always,
  in the sandbox), `reference`. `failed` and `rejected` are
  `provider_error`. **`canceled` is `payer_declined` since #303**: the
  sandbox read it for the canceled-by-user number, the evidence RFC-0012 § 4
  named; the public key can cancel too, so it is evidence, not proof.
  `expired` and `abandoned` are `payer_timeout`. Anything else is
  `Malformed`. `PRODUCED_FAILURE_CODES` is six codes (five until
  2026-10-23); nothing maps to `insufficient_funds`, because the read names
  no reason. The fifth, `provider_unavailable`, comes from no status: it is
  `prepare`'s `409` with no `submit` row (ADR-0032), so the two-way gate
  adds it by hand, as it adds `provider_account_blocked`. The sixth,
  `invalid_payer`, comes from no status either: it is process's `422` on the
  payer's phone alone (above), added by hand the same way.
- **Callbacks**: the five `payment.*` events only, the name read from
  `event`, else `type` (`vpay_notchpay::wire::Event::name()`, since
  2026-10-24). Every payment webhook the sandbox delivered names itself
  under `event`; only the dashboard's unsigned `verification.test` ping uses
  `type`, and it is refused as `Malformed`, so the route answers it `400`
  (whether Notch Pay needs a `2xx` there is not known). The charge is
  `data.trxref` if it is one of our UUIDs, else `data.reference` (since
  #304, after the measured payment shape; the four delivered webhooks carry
  ours in `trxref` and Notch Pay's `trx.…` in `reference`), and `ref_extra`
  is empty. _(Corrected 2026-10-24, vaam-apps/vpay#364: `parse_callback`
  read `type` alone, so it refused all four real deliveries and the route
  would have answered each `400`; this bullet said "no webhook has been
  received to confirm the event's" shape. Proven by the client crate's
  `a_delivered_payment_webhook_is_named_under_event`,
  `the_registration_ping_is_named_under_type` and
  `event_wins_when_a_body_names_itself_both_ways`, and the adapter's
  `a_webhook_the_sandbox_delivered_names_our_charge` and
  `the_registration_ping_is_not_a_payment_event`, built from the delivered
  bodies; with `name()` reading `type` only, the adapter's test fails.)_
  **Since 2026-10-23 the signature is checked** (RFC-0014): `notchpay` declares `CallbackCheck::Signature`, and
  `verify_callback` accepts `x-notch-signature` only when it is the hex
  HMAC-SHA256 of the **raw body** under `credentials.callback_signing_secret`
  (`Verified`) or, during a rotation, `_previous` (`VerifiedPrevious`, counted
  as `verified_previous`), compared in constant time by
  `vpay_provider::callback::hmac_sha256_hex_matches`. No secret configured is
  `NoSecret` (today's pull-forward); a missing or wrong signature is
  `Invalid`, and the route moves nothing and answers the same `202`.
  **Verified offline against four real Notch Pay deliveries (2026-10-24);
  never through a running vpay.** The capture endpoint's recorded bodies and
  headers, handed to `verify_callback`, were all `Verified` under the real
  Hash Key and `Invalid` under the fixture secret. _(This said "Stub-proven;
  never verified against a real Notch Pay delivery" until 2026-10-24.)_
  **The signed bytes are the raw body** (RFC-0012 § 10 item 7, answered
  2026-10-24). Notch Pay's guide signs the raw body in PHP and Python and
  `JSON.stringify(req.body)` in Node; on all four deliveries the raw body's
  HMAC matched and a `JSON.stringify` of the parsed body did not, because
  Notch Pay escapes `/` as `\/` and that re-serialisation writes a bare
  `/`. **Do not "fix" the check to
  re-serialise the body**: that is the Node example's mistake, and it would
  refuse genuine webhooks. No timestamp is signed, so a replayed genuine
  webhook verifies (`a_replayed_genuine_webhook_still_verifies` pins it as a
  decision). Even `Verified` moves no money. **Where deliveries come from**:
  an endpoint registered by hand in Notch Pay's dashboard delivers
  (2026-10-24: a `payment.created` and a final event per payment, a few
  seconds after each step, from a PHP client, `x-notch-signature` as 64
  lower-case hex characters). One created through `POST /webhooks` on
  2026-10-23 delivered nothing in 21 minutes and answered `404` by id, for a
  reason still unknown; the listing showed it with `"url": null`, but it
  shows the dashboard endpoint that way too. A check through vpay needs the
  Hash Key **and** a dashboard endpoint at vpay's URL, which an unset
  `register` (`off` on this rail since 2026-10-23) leaves to the operator.
  **No webhook has reached a running vpay**, and retries are unmeasured;
  polling settles every charge without one. _(This said "No webhook has ever
  been delivered, so the signature's format, header, encoding and retries
  are unmeasured", that the endpoint was "stored with `"url": null`", and
  that a dashboard endpoint "is untested", until 2026-10-24.)_
- **Since 2026-10-23 vpay registers nothing on a Notch Pay account unless
  told to.** The adapter overrides `default_callback_registration` with
  `Off` (the maintainer's "Default to `off` for Notch Pay"), so with
  `providers[].callbacks.register` unset, or `callbacks: {}`, the pass never
  lists or creates, counts no sample (so `VpayCallbackEndpointUnconfirmed`
  cannot fire for the rail), and `vpay-server callbacks ensure` prints
  `notchpay off off -` and exits `0`; the worker logs one `info` line
  saying why at start, and so does the command.
  An explicit `ensure` or `check` is honoured, and runs what follows. Proven
  by `the_callback_registration_default_is_off`, the binary's
  `the_plan_reads_each_rails_setting_else_its_adapters_default` and
  `callback_registration.rs`'s
  `an_unset_register_leaves_a_notch_pay_account_alone` (no request reaches
  the stub's `/webhooks`; an explicit `ensure` then creates). **Do not
  "fix" a deployment's missing Notch Pay endpoint by deleting this
  override**; register vpay's URL in Notch Pay's dashboard instead, or
  write `register: ensure` knowing the sandbox evidence below.
- **The webhook endpoint can be registered by vpay** since 2026-10-22
  (RFC-0013, vaam-apps/vpay#340, merged as `8504536f`), with
  `register: ensure` since 2026-10-23: `notchpay` declares
  `CallbackUrlMode::Registered`, and `src/callbacks.rs` implements
  `ensure_callback_endpoint`, called by the worker's `ensure_callbacks` job
  (every worker start, hourly) and `vpay-server callbacks ensure [--check]`.
  It lists **every page** of `GET /webhooks`, recognises vpay's endpoint **by
  its description**, `vpay:{deployment.name}:notchpay:default
url:{16 hex of SHA-256(callback URL)}`, because Notch Pay answers
  `"url": null` for every endpoint, a dashboard one that delivers included
  (2026-10-24), and creates one with the five `payment.*` events when none
  is current and the setting is `ensure`. **It never modifies or deletes
  anything**: no `PUT` in the client, and `DELETE /webhooks/{id}` answered
  `404`. A superseded or duplicate endpoint is logged by id for an operator
  to delete in the dashboard. That is the design, not a gap: the maintainer
  decided on 2026-10-23 that retiring an endpoint is "an operator's task
  only, not code". A hand-registered endpoint at vpay's URL is
  **invisible** to it (no URL echoed), so a deployment that registered one by
  hand gets a second; each callback then arrives twice, which costs a second
  pull-forward. Proven against `mappings/webhooks.json` and a real Postgres
  (`callback_registration.rs`); **never against a real Notch Pay account**
  (RFC-0013 step 5, runbook B4, needs the maintainer's approval to call
  Notch Pay). **On the sandbox's evidence, an endpoint registered this way
  delivers nothing (2026-10-23):** the probe's, created by the same call
  with a public URL, got nothing in 21 minutes, and answered `404` to `GET`,
  `PUT` and `DELETE` by id, for a reason still unknown. vpay's
  `adapter-notchpay.md` tells an operator who wants callbacks to register
  vpay's URL in the dashboard, which is what an unset `register` now leaves
  them to do, and that route delivers: four signed webhooks reached a
  capture endpoint registered there on 2026-10-24, though none has reached a
  running vpay. _(Corrected 2026-10-24: this said the probe's endpoint
  "stored `url: null`", and that the hand-made endpoint "is unmeasured too".
  The listing shows `"url": null` for the dashboard endpoint that delivers
  as well.)_ Callbacks are hints, and the poll ladder settles every charge
  without one. _(This bullet said "The URL is
  registered with the account by hand. RFC-0013 is not built." until
  2026-10-22.)_
- **`refund` is `NotImplemented("notchpay::refund")`**, declared in
  `docs/status.md`. `supports_refunds` and `supports_partial_refunds` are
  `true` and `refund_destination` is `Origin`, because Notch Pay documents
  them. It is **the first shipping `Origin` rail**: the core refuses a
  `destination` with a `400` before the token. Do not answer `Unsupported`.
  That would be a claim about Notch Pay rather than vpay's gap.
- **The sandbox refuses `POST /refunds` (2026-10-22, through the probe, not
  the adapter).** `sandbox_probe refunds` made a 200 XAF payment that read
  `complete`, then sent `POST /refunds` four times. All four answered `403`
  `{"code":"403","status":"Forbidden"}`, with no message, and nothing was
  refunded. Two of the bodies were the guide's; two added an undocumented
  `reference`. A hand-made `GET /refunds` answered `200` with an empty list.
  `GET /payments/{trx}/refunds` answered `404` "Payment Not Found" for a
  payment that had just been read.
  - **So item 6 (replay safety) is still unmeasured.** Item 12 (an IP
    allowlist) is not answered either: the `403` fits it and fits refunds
    being disabled for the account just as well.
  - **Do not build refunds on this evidence**, and do not read the `403` as
    "Notch Pay has no refunds".
  - Evidence: `docs/status/verification/2026-10-22-notchpay-refunds.md`
    (vaam-apps/vpay#334). Runbook A6 reruns it.
