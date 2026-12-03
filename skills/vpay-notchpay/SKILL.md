---
name: vpay-notchpay
description: "The Notch Pay adapter (`vpay-adapter-notchpay`, rail `notchpay`, 2026-10-20) — a push rail for MTN MoMo and Orange Money through one aggregator account, admitted under ADR-0031 because its status read takes the key Notch Pay calls PUBLIC. Covers the production risk that admission accepts and the boot warning that states it, the six conditions an agent must not weaken, what Notch Pay's real sandbox answered on 2026-10-21 (step 1, through the probe) and what vpay itself did against it the same day (step 5: three test-mode payments through the adapter, sandbox only, one short `amounts.total` refused as `Malformed`, which since 2026-10-23 is `NeedsReconciliation` and escalates the charge to `unresolved` on the first read), then the MTN timeout, MTN canceled and Orange success numbers through vpay on 2026-10-22 (runbook B3b, all as mapped), the per-charge channel (`cm.mtn`/`cm.orange` from the payer's method type, 2026-10-23, stub-proven in vpay), what the probe measured on Notch Pay's side on 2026-10-23 (every MTN and Orange outcome number on `cm.mtn`/`cm.orange` as on `cm.mobile`, a wrong-network number refused with a `422` on `errors.phone`, which the adapter maps to `invalid_payer` since that day, a never-processed payment still `pending` after an hour, and an API-created webhook endpoint that delivered nothing, and why vpay therefore registers nothing on a Notch Pay account unless `callbacks.register` says so, since 2026-10-23), the first webhooks Notch Pay delivered (2026-10-24: four, to a capture endpoint registered in its dashboard, signed over the raw body and verified offline by `verify_callback`, none yet to a running vpay; the adapter reads the event name from `event`, then `type`, since the fix those deliveries forced), why payments are addressed by Notch Pay's `trx.…` reference kept in `ref_extra` (fixed in vaam-apps/vpay#304, and met by Notch Pay's sandbox in step 5), the fail-closed `409` and its residual crash window, the 404 rule, the amount and `amounts.total` check on every success, the livemode key rule (`test.` or `test_`, corrected 2026-10-20), and why `refund` is a declared `NotImplemented` token. Load before changing `backends/crates/vpay-adapter-notchpay`, `backends/crates/vpay-notchpay`, its WireMock mappings or its config."
---

# Notch Pay — the aggregator push rail

> **Everything that names the 2026-10-24 dashboard deliveries** (the
> description, step 5's "no webhook received" in "Read this before you
> believe anything else", the "Still open" list, step 1's "Not measured"
> line, the webhook, stall and endpoint bullets under "What the 2026-10-23
> probe showed", the section "What the 2026-10-24 dashboard deliveries
> showed", "How it runs", "Callbacks" under "How the adapter behaves", the
> webhook-registration bullet, "The Hash Key", `callbacks.register` and the
> "Not built" list) was read against vpay `4df5e0d2` (2026-10-24), the merge
> of vaam-apps/vpay#364.
> **The webhook signature check** ("Callbacks" under "How the adapter
> behaves", "The Hash Key" below, and its entry in "Not built") was verified
> against vpay `master` at `82a68f4e` plus the RFC-0014 branch
> `claude/happy-hopper-r3h6rz-webhook-signatures` (2026-10-23).
> **Verified against vpay `5b4c583` (2026-10-21)**, the merge of
> vaam-apps/vpay#304, for "Read this before you believe
> anything else", condition 5 and "How the adapter behaves", and against vpay
> `e28292d` (2026-10-21), the merge of
> vaam-apps/vpay#310, for what step 5 showed in that first section
> and for the Part B expectations under "How it runs". What runbook B3b
> showed, the "Still open" list after it, B3b's Part B bullet and the
> `providers.md` paragraph were verified against vpay `e8e70ef`
> (2026-10-22), the merge of vaam-apps/vpay#338. The webhook-registration
> bullet under "How the adapter behaves", the `callbacks.register` paragraph
> and the "Not built" list were verified against vpay `8504536f`
> (2026-10-22), the merge of vaam-apps/vpay#340 (RFC-0013 steps 2–4). The rest was
> verified against vpay `357c825` (2026-10-20), the merge of
> vaam-apps/vpay#295, which added everything below. It was read on the pull
> request's branch at `bf96e50`; the adapter, its config rules and its stub
> are unchanged between that commit and `357c825`; what came between is
> RFC-0014 (merged from `master`) and links to it. The first three
> paragraphs of "Read this before you believe anything else on this page"
> were re-read against `d14cbe9` (vaam-apps/vpay#302, the probe's
> `--ca-bundle`). Everything that names the 2026-10-23 probe session (its
> section "What the 2026-10-23 probe showed", the "Still open" list, the
> channel, `409` and webhook-registration bullets, `callbacks.register` and
> the "Not built" list) was read against vpay's `master` at `82a68f4e` plus
> the pull request that adds the probe's `two-step`, `channels` and
> `webhook-*` phases and
> `docs/status/verification/2026-10-23-notchpay-sandbox-two-step-and-channels.md`,
> and is restamped with that pull request's merge. The two decisions the
> maintainer took on that evidence the same day (the wrong-network bullet,
> the codes in "How the adapter behaves", the webhook-registration bullet
> and `callbacks.register`) were read against vpay's `master` at `9499f09d` plus the pull request that adds `docs/status/verification/2026-10-23-notchpay-defaults-and-wrong-network.md`, restamped with its merge. On an older tree,
> `backends/crates/vpay-adapter-notchpay` does not exist. See
> [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md).

`backends/crates/vpay-adapter-notchpay/` — `lib.rs`, `mapping.rs`,
`tests.rs`. **No `wire.rs` and no `token.rs`**: the wire is the separate
client crate `backends/crates/vpay-notchpay`, and Notch Pay uses static keys.

## Read this before you believe anything else on this page

**The adapter has called Notch Pay's sandbox, and nothing else.** On
2026-10-21 (RFC-0012's step 5) vpay itself, server, worker and Postgres,
took three test-mode payments through the `notchpay` adapter against Notch
Pay's real sandbox. It ran on the maintainer's MacBook, in a Claude Code
desktop session and not a cloud one, and only after the maintainer approved
the calls in that session's own chat. It is **sandbox only**: no production,
no live key, no webhook received by vpay, no refund (`notchpay::refund` is
still a token). _(This said "no webhook received" until 2026-10-24, when
Notch Pay's sandbox delivered four to a capture endpoint registered in its
dashboard; none has reached a running vpay. Below.)_ Its record is `docs/status/verification/2026-10-21-notchpay-step5.md`
(vaam-apps/vpay#310). **Step 1 ran the same day, before it**
(vaam-apps/vpay#303,
`docs/status/verification/2026-10-21-notchpay-sandbox-run.md`): Notch Pay's
real sandbox answered RFC-0012 § 10's sandbox items, through `sandbox_probe`
from a cloud session, on the maintainer's approval in that session. **A
third probe session ran on 2026-10-23**, again from a cloud session and on
the maintainer's approval in its chat; vpay made no call in it (§ "What the
2026-10-23 probe showed", below).

**What step 5 showed** (`deployment.livemode` stayed `false`; amounts 210,
220 and 230 XAF; outcomes arrived on the worker's second read, about 15 s
after create):

- **`+237670000000` (210 XAF) succeeded.** Charge and intent `succeeded`;
  `provider_txn_id` is the `trx.test_…` (the answer carries no `id`, so the
  adapter records `reference`); one balanced ledger capture of 210 XAF; event
  `payment_intent.succeeded`.
- **`+237670000002` (220 XAF) failed.** Charge `failed`, `failure_code`
  `provider_error`, intent back to `requires_payment_method`, event
  `payment_intent.payment_failed`.
- **`+237670000001` (230 XAF, "insufficient funds") never succeeded**; see
  the `complete` bullet below.
- **#304's addressing worked against the real rail.** After submit every
  charge's `provider_ref_extra` held `notchpay_reference` `trx.test_…`, and
  every read by it was answered.
- **Runbook B3b ran the other three numbers through vpay on 2026-10-22**
  (vaam-apps/vpay#338,
  `docs/status/verification/2026-10-22-notchpay-b3b.md`). It used the same
  stack and the same approval rule, with 240, 250 and 260 XAF.
  - `+237670000003` (MTN timeout) read `expired`: charge `failed`,
    `failure_code` `payer_timeout`.
  - `+237670000004` (MTN canceled by user) read `canceled`: charge `failed`,
    `payer_declined`.
  - Both intents went back to `requires_payment_method`, each with
    `payment_intent.payment_failed`.
  - **`+237690000000` (Orange success) `succeeded`**, with a balanced 260 XAF
    capture. An Orange payer on `cm.mobile` settles through the same read as
    MTN's.

  All three were terminal on the worker's second read, 11 to 12 s after
  create, after 3 submits and 6 reads, and nothing differed from
  `mapping.rs`. So the sandbox's "timeout" number does not wait out a payer.
  What a real unanswered prompt reads, and when, a test number cannot show.

- **Still open after step 5 and B3b:**
  - webhooks **through vpay**: none has reached a running vpay. Notch Pay's
    side is measured since 2026-10-24: an endpoint registered in its
    dashboard received four signed webhooks, signed over the raw body
    (RFC-0012 § 10 item 7, answered), where one created through the API on
    2026-10-23 got nothing. Still unmeasured: `payment.processing` (item 17),
    retries, and whether the unsigned `verification.test` ping needs a `2xx`.
    _(This said "items 7 and 17: none was received, and on 2026-10-23 an
    endpoint created through the API with a public URL stored `url: null`
    and got nothing" until 2026-10-24.)_;
  - production, and a live key's prefix (item 8);
  - refunds (the sandbox answered `403` to the probe's `POST /refunds` on
    2026-10-22; not re-measured on 2026-10-23, below);
  - Orange's failure path **through vpay**. ~~Notch Pay documents no Orange
    failure number~~: the testing page gives the five suffixes "for each
    operator" (corrected 2026-10-23), and the probe ran Orange's four on
    `cm.orange` that day;
  - the two-step split and `cm.mtn`/`cm.orange` sent by vpay itself: only
    the probe has sent them (2026-10-23);
  - a real short collection reaching `unresolved`, which since 2026-10-23
    happens on its first read and is proven against WireMock only (below);
  - the `amounts.total` value Notch Pay returned for `…000001`, which step
    5 did not capture.

  _(This list was headed "Still open after step 5" and named "Orange, timeout
  and canceled through vpay (step 1's probe ran them; step 5 did not; runbook
  B3b is written for them)" until 2026-10-22, when B3b ran them.)_

What step 1 (the probe, 2026-10-21) showed is in [references/step-1.md](references/step-1.md).

What the probe and vpay showed on 2026-10-21, 2026-10-23 and 2026-10-24, and the probe's `--ca-bundle`, are in [references/sandbox-evidence.md](references/sandbox-evidence.md).

## The admission, and the risk it accepts

See [references/admission.md](references/admission.md).

## How the adapter behaves, and why

See [references/adapter-behaviour.md](references/adapter-behaviour.md).

## Configuration, and the trap in it

See [references/configuration.md](references/configuration.md).

## Not built, and staying that way until its condition holds

Refunds as a call (RFC-0012 § 10 item 6; the sandbox answered `403` to
`POST /refunds` on 2026-10-22, so nothing about replay is known). Model B / Sync / `X-Sync` (§ 10
item 9; not offered). `cm.mtn` / `cm.orange` sent by vpay to the real sandbox (built
against the stub on 2026-10-23; the probe measured Notch Pay's side the same
day). A webhook Notch Pay sent, checked through a running vpay's route (the
check was built on 2026-10-23, and on 2026-10-24 it verified four real
deliveries offline, which answered RFC-0012 § 10 item 7; this item said "The
signature check against a webhook Notch Pay really sent" until then). _(Until 2026-10-23 this list named "Webhook signature
verification (needs a port change; RFC-0014 … a draft)". This list ended
"Retiring or repairing a webhook endpoint (no working `DELETE`, no `PUT` in
the client)" until 2026-10-23. The maintainer decided that day that retiring
one is "an operator's task only, not code": vpay logs each superseded or
duplicate endpoint by id at `warn`, and an operator deletes it in Notch Pay's
dashboard. It is no longer a gap, so do not build a `DELETE` path for it.
Before that the item was "Registering the webhook (RFC-0013)", until
2026-10-22.)_
Cards and Notch Pay's hosted Collect page (out of scope). The epic,
vaam-apps/vpay#291, stays open.

## Where to go next

- `docs/flows/adapter-notchpay.md`: the rail page, its Production risks and
  its To-confirm list.
- `docs/adr/0031-a-status-read-authenticated-by-a-server-side-key.md` and
  `docs/rfc/0012-notchpay-adapter.md`.
- `docs/security/threat-models/notchpay.md`.
- `docs/reference/vpay-notchpay.md`: the client crate, which says what Notch
  Pay answered and never what it means.
- `vpay-provider-adapters` skill: the port (`accepted_exposure` is its tenth
  method), the conformance suite, and the provider matrix.
