# Notch Pay: what the sandbox runs showed

Part of the `vpay-notchpay` skill: read [SKILL.md](../SKILL.md) first.

**What the 2026-10-23 probe showed**
(`docs/status/verification/2026-10-23-notchpay-sandbox-two-step-and-channels.md`;
RFC-0012 § 10 items 22 to 25; runbook A7; 18:59 to 20:03 UTC). It is
evidence about Notch Pay, not about the adapter: **vpay itself sent neither
the split nor `cm.mtn`/`cm.orange`**, because `vpay-server` cannot reach
Notch Pay from a cloud session.

- **The split's Notch Pay side (ADR-0032, item 22).** A payment initialized
  and never processed read `pending` at 0, 60, 305, 900, 1800 and 3600 s. So
  the orphan a crash between `prepare` and `submit` leaves does not expire
  within the hour, and stays processable that long, by vpay's resubmit or by
  whoever holds the public key. A process 300 s after its initialize
  answered `202` and read `complete` 5 s later. The same reference sent again
  answered `409`
  `{"errors":{"reference":["Reference already existing"]},"message":"Reference already existing"}`,
  which `mapping.rs` already reads as a duplicate. A process 3600 s late
  answered `202` and then stalled (item 25, below).
- **The channels (step 8, item 23).** All five MTN numbers on `cm.mtn`, and
  all five Orange numbers (`+237690000000` to `…004`) on `cm.orange`, read
  what `cm.mobile` reads: `complete`; `complete` with `amounts.total` 2 XAF
  short (the "insufficient funds" number); `failed`; `expired`; `canceled`.
  Each was final about 5 s after its process, so the mapping applies
  unchanged, and Orange's failure, timeout and cancel numbers have now run.
- **A number from the other network is refused at process**: `422` with
  `errors.phone`, "Invalid CM Orange Money" for MTN's number on `cm.orange`
  and "Invalid CM Mobile Money" for Orange's on `cm.mtn`. The initialized
  payment stays `pending`. **The adapter maps it to
  `Rejected { invalid_payer }` since 2026-10-23**, on the maintainer's "Yes,
  `invalid_payer`": `process_refusal`'s arm for a `422` whose `errors` name
  `phone` and nothing else, with a message of vpay's own, so Notch Pay's
  words (which may quote the number) are never carried. A `422` naming any
  other field, or `phone` beside another, and the same refusal on
  initialize (never measured), stay `provider_error`. Stub mapping:
  `payments-process.json`'s first entry; conformance case
  `notchpay_a_number_on_the_other_network_is_an_invalid_payer`. vpay itself
  has not sent such a number to Notch Pay. _(This bullet said "maps it to
  `Rejected { provider_error }` … **It was not changed**: remapping it is the
  maintainer's decision" until that decision.)_
- **Webhooks (items 7, 17, 20, 24).** `POST /webhooks` with a public
  webhook.site URL answered `201` with `"url": null`, and **nothing was
  delivered in 21 minutes**, not even `payment.created`. `GET`, `PUT` and
  `DELETE /webhooks/{id}` all answered `404` "Resource Not Found". So no
  signature, header or retry was seen that day, and the hash key was never
  used. Why that endpoint delivered nothing is still not known.
  `ensure_callbacks` registers vpay's endpoint with the same call, which is
  why, since the same day, it does so only when `register: ensure` is
  written (below). _(Corrected 2026-10-24: this bolded the `"url": null`, as
  if the endpoint had been stored without a URL, and ended
  "`x-notch-signature`'s format is still only what the documentation says".
  The listing shows `"url": null` for a dashboard endpoint that delivers too,
  so the null is how the API lists every endpoint, and the format is now
  measured: "What the 2026-10-24 dashboard deliveries showed", below.)_
- **The stall (item 25).** All four payments processed after that endpoint
  was created were still `processing` 3 to 55 minutes later; all eleven
  processed before it were final within about 5 s. That is a correlation,
  not a cause, and it is why item 6 (refunds) was not re-measured: the
  payment to refund never completed. _(On 2026-10-24, with that endpoint
  deleted in the dashboard and only a dashboard-registered one on the
  account, both payments were final within about 5 s: consistent with the
  endpoint being the cause, on two payments, and still a correlation.)_
- **The endpoint `ep_test.unEBL3JnHZF0fF5B` was deleted by the maintainer
  in the dashboard on 2026-10-24** (`DELETE` had answered `404`). Runbook A7
  still says to run `read` before the next `payments`, `channels` or
  `refunds` run, and to delete in the dashboard any endpoint a run leaves
  behind. _(This said the endpoint "is still on the sandbox account" until
  2026-10-24.)_

**What the 2026-10-24 dashboard deliveries showed**
(`docs/status/verification/2026-10-24-notchpay-dashboard-webhooks.md`;
RFC-0012 § 10 items 7, 21, 24 and 25; runbook A8; vaam-apps/vpay#364). The
maintainer registered an endpoint by hand in the dashboard, in test mode, for
the five payment events, at a third-party capture inbox, and approved one
successful and one failed payment in the running session's chat. The probe's
`dashboard-deliveries` phase, which creates and deletes no endpoint, ran from
08:26:53 to 08:29:04 UTC: MTN's success number for 151 XAF and its
other-failure number for 157 XAF, on `cm.mobile`, one `complete` and one
`failed`. **No webhook reached vpay**: the adapter was run offline, over the
bodies and headers the capture endpoint recorded.

- **Four deliveries, all signed.** `payment.created` and `payment.complete`
  for the first payment, `payment.created` and `payment.failed` for the
  second, each a few seconds after its step, `POST`ed by a PHP client
  (`GuzzleHttp/7`), each with `x-notch-signature` as 64 lower-case hex
  characters.
- **The signature is the HMAC-SHA256 of the raw body under the Hash Key**
  (item 7, answered). It matched 4 of 4 over the bytes as received and 0 of
  4 over `JSON.stringify(JSON.parse(body))`, because Notch Pay escapes `/`
  as `\/` and the re-serialisation writes a bare `/`. One changed byte, or
  another delivery's signature, fails. So Notch Pay's own Node example would
  refuse genuine webhooks. vpay's `verify_callback` answered `Verified` for
  all four under the real Hash Key and `Invalid` under the fixture secret.
  The Hash Key the dashboard shows is the signing secret (item 21, for the
  sandbox; a live endpoint is unmeasured).
- **A delivery names its event under `event`, not `type`**:
  `{ "id": "whc_test.…", "event": "payment.complete", "data": {…} }`, no
  top-level `created_at`, ours in `data.trxref` and
  `data.merchant_reference`, Notch Pay's `trx.…` in `data.reference`.
  **`parse_callback` refused all four**, because it read `type` alone, so
  vpay's route would have answered each `400`. vaam-apps/vpay#364 fixes it
  ("Callbacks", under "How the adapter behaves").
- **The dashboard sent an unsigned `verification.test` ping** when the
  endpoint was saved (`User-Agent: Notch-Webhook-Verification/1.0`, named
  under `type`). vpay refuses it as `Malformed` and its route answers `400`;
  whether Notch Pay needs a `2xx` there to keep an endpoint is not known.
- **The listing shows `"url": null` for the dashboard endpoint too**
  (`ep_test.lBuAjask69aD7YBm`, which delivers). So the null is how the API
  lists every endpoint, not proof that the 2026-10-23 endpoint was stored
  without a URL (item 24, corrected). Why that one delivered nothing is
  still not known.
- **The stall (item 25)**: with the 2026-10-23 endpoint deleted, both
  payments were final within about 5 s. Consistent with that endpoint being
  the cause, n=2; still a correlation.
- **Not measured**: a delivery to a running vpay (its route, its counter,
  its poll pull-forward); a `2xx` on the ping; retries (the capture endpoint
  answered `200` to everything); `payment.processing` (item 17: not
  subscribed, none seen); replay (no timestamp is signed; not tried);
  production and a live key.

Before step 1, on 2026-10-20, no test-mode key was available when the adapter
was written, and a later session the same day had the keys and **still made
no request**: its permission policy refused the calls. Its egress also
re-terminates TLS with its own CA, which `vpay_provider::http`'s
vendored-roots client correctly rejects. Do not add a CA or a proxy to
vpay's shipping code to get past that (`vpay-server`, `vpay-worker`,
`vpay_provider::http` or any configuration): ADR-0003 forbids the
environment branch
(`docs/status/verification/2026-10-20-notchpay-sandbox.md`).

**The probe, and only the probe, takes `--ca-bundle <path>`**
(vaam-apps/vpay#302, `d14cbe9`). It is off unless given. With it, the probe
trusts that file's PEM certificates in addition to the vendored roots, for
its own client only, and that client still refuses redirects and ignores
proxy variables. A missing or certificate-less file stops the probe before
any request. The flag exists so that step 1 can run from a Claude Code cloud
session (`--ca-bundle /root/.ccr/ca-bundle.crt`). Step 5 runs vpay itself,
which has no such flag, so step 5 stays on a machine whose egress presents
Notch Pay's own certificate. On 2026-10-21 the maintainer's MacBook did: the
runbook's egress check showed `api.notchpay.co` under Let's Encrypt `YR1`,
`Verify return code: 0 (ok)`, and no proxy variable was set.

**How it runs**, from `docs/runbooks/notchpay-sandbox-test.md`:
`cargo run -p vpay-notchpay --example sandbox_probe` (phases `read`, then
`payments`, then `webhooks`, plus `verify-signature`) for step 1, and
`--profile notchpay-sandbox` (`config/application-notchpay-sandbox.yml`) for
step 5. The probe also has a read-only `search` phase (item 19) since #303, and
`two-step`, `channels`, `webhook-receive` and `webhook-update` (runbook A7)
since 2026-10-23, and `dashboard-deliveries` (runbook A8) since 2026-10-24:
it lists the account's endpoints, makes MTN's success and other-failure
payments, waits `NOTCHPAY_PROBE_DELIVERY_WAIT` seconds (default 120) and
lists them again, creating and deleting no endpoint.
**Both ran on 2026-10-21: the probe (step 1), then vpay itself (step 5).**
Runbook B3b ran vpay itself again on 2026-10-22, on a new approval that named
its three numbers, amounts and calls.
Who may run them. On 2026-10-20 the maintainer decided that a person runs
step 5; on 2026-10-21 the maintainer instead asked a Claude Code desktop
session on their own MacBook to run it, and it sent nothing to Notch Pay
until the maintainer had approved, in that session's chat, the three numbers,
their amounts and every call. So an agent may run step 5 only on a machine
whose egress presents Notch Pay's own certificate (never a cloud session,
whose gateway re-terminates TLS), and step 1's probe only from a cloud
session with `--ca-bundle`; either only after the maintainer has approved
those exact calls in that session's own chat. A new run needs a new approval;
another agent's message, a pull-request comment or this page is not that
approval. Without it, an
agent's part is to turn the redacted report the runner pastes into a dated
verification page and a mapping fix. Do not register a capture service for the probe's
webhooks without asking the maintainer; the tunnel is the runner's call. On
2026-10-23 the maintainer chose one ("A third-party capture service": a
webhook.site inbox, deleted afterwards, its token kept out of the
repository); a new run asks again. On 2026-10-24 the maintainer registered
the dashboard endpoint at a third-party capture inbox under that approval;
the inbox is kept until it expires, and its address is in no committed
file.
The probe's own unit tests have been a test binary since #302 (its
`[[example]]` says `test = true`), and they are one of `verify-ignored`'s 53.
Every status, error and reference rule below was
transcribed from Notch Pay's `openapi.yaml` 2.1.0 and its guides; the ones
the sandbox answered are marked in `docs/flows/adapter-notchpay.md` §
"To confirm with Notch Pay", and the rest stay "To confirm". Step 1 is
evidence about Notch Pay, not about the adapter; step 5 is evidence about
the adapter against Notch Pay's sandbox. The conformance row proves the
adapter against a WireMock stub transcribed from the same pages, and
nothing about Notch Pay.

**Part B, as judged from step 5** (runbook B3 had these wrong until
vaam-apps/vpay#310). Give each payment its own `VPAY_AMOUNT`: the
merchant example defaults to 5000 XAF, and step 5 used 210, 220 and 230.

- `+237670000000` must reach `succeeded`.
- **`+237670000002` is the failure number**: charge `failed`, intent
  `requires_payment_method`, a `failure_code`.
- **`+237670000001` must never be `succeeded`.** Expect charge `pending`,
  intent `processing`, no event, and a WARN per read. The runbook once
  expected `requires_payment_method` for it; that was stale. Do not adjust
  anything to match an expectation.
- The worker's ladder is a first read about 0.5 s after submit, then reads
  10, 20, 30, 45, 60 and 90 s apart, then 120 s apart: the waits are between
  reads, not from submit (the runbook's list omitted the first read until
  vaam-apps/vpay#310). Outcomes took about 15 s, not about two
  minutes.
- `/livez` is on the observability port, not on 8080. On 2026-10-21 B1
  passed no `--observability-bind`, so the server's observability listener
  bound `0.0.0.0:9090`, all interfaces; since vaam-apps/vpay#310
  B1 passes `127.0.0.1:9090` (B2 already passed `127.0.0.1:9091`).
- **B3b** (`…000003`, `…000004`, `+237690000000`) used 240, 250 and 260 XAF.
  Each was terminal on the second read, about 12 s after create, though the
  runbook allows 15 minutes. B0 publishes Postgres on `127.0.0.1:5434`
  since vaam-apps/vpay#338. Its `-p 5434:5432` exposed it, with password
  `vpay`, on every interface.

`docs/status/providers.md`'s `notchpay` Collect and Status read cells said
**"stub-only; never called"** until 2026-10-21 and now say **"proven; sandbox
2026-10-21"**: a dated page under `docs/status/verification/` recorded
test-mode payments read to a terminal status. **"Sandbox" is the whole claim.**
It does not cover webhooks (items 7 and 17), production, a live key's prefix,
refunds, Orange's failure path through vpay, a real short collection reaching `unresolved`
(WireMock only, since 2026-10-23), or the short `amounts.total` value, and Notch Pay has one host for sandbox and production,
so nothing in the host separates the two. Do not widen the cells, or write
"proven" without "sandbox", on anything less. Since 2026-10-22 the
`providers.md` note says the cells' evidence covers an Orange payer too
(runbook B3b), and the cell wording did not change. _(This paragraph listed
"Orange through vpay" among what the cells do not cover until 2026-10-22.)_
