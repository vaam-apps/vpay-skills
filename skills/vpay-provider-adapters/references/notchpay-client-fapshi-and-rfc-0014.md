# The Notch Pay client, Fapshi, and RFC-0014

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first. It continues [proposed-port-changes.md](proposed-port-changes.md).

**`backends/crates/vpay-notchpay` is the Notch Pay client** (2026-10-20;
`docs/reference/vpay-notchpay.md`), an internal crate (`publish = false`)
transcribed from Notch Pay's OpenAPI specification 2.1.0. On `master` at
`b8be107` it was **linked by nothing**. Since `357c825` (vaam-apps/vpay#295),
`vpay-adapter-notchpay` sits on it and `vpay-server` links the
adapter. Since 2026-10-21 (RFC-0012's step 5) it has called Notch Pay's
sandbox, and only that. What carries over to any
change you make there:

- **Do not write a `wire.rs` for Notch Pay, and do not re-transcribe the
  specification.** This is the one rail whose wire is a crate boundary rather
  than a module (see `references/adding-a-rail.md` § 3). The adapter keeps
  `lib.rs` and `mapping.rs`. There is no `token.rs`, because Notch Pay
  authenticates with static keys in headers.
- **The client says what Notch Pay answered; the adapter decides what it
  means.** A call returns `Result<Answer<T>, ProviderError>`: `Answer::Success`
  or `Answer::Refused` (any other `4xx`, with Notch Pay's own words), and
  `ProviderError` only for `Transport` (`408`, `429`, `5xx`, no answer),
  `Malformed`, or `Config` at construction. What a `409` or a `422` means for a
  charge is `mapping.rs`'s call, not the client's. The crate defines no error
  type of its own, on purpose.
- **It sends both keys on every request.** That is ADR-0031's condition 1,
  and every conformance stub mapping requires `X-Grant`. Its
  `reqwest::Client` must not follow redirects (a followed one replays
  `X-Grant`); the clients in `vpay_provider::http` refuse them. **Since
  2026-10-20 it applies a per-request deadline**
  (`Client::with_request_timeout`), which the adapter sets from
  `ProviderConfig::request_timeout`.
- **What it deliberately omits**: refunds, cancel, webhook update and delete,
  transfers, and webhook signature verification, which is the adapter's
  `verify_callback` over `vpay_provider::callback`'s helper since 2026-10-23
  (RFC-0014): the client never sees a webhook.
- **Where Notch Pay's own pages disagree with its specification**, the client
  follows the specification, and RFC-0012 § 10 lists each disagreement for the
  first sandbox session. Treat every one of them as unverified.

A card PSP adapter is not blocked on engineering. The 2026-09-23 desk
evaluation (`docs/plans/2026-09-23-card-provider-evaluation.md`,
public documentation only) found **no provider shown to accept Visa and
Mastercard for a Cameroon merchant on a hosted page**. The providers' written
answers come first.

**Fapshi — a desk study, no adapter (2026-10-23).**
`docs/plans/2026-10-23-fapshi-evaluation.md` read Fapshi's documentation and
`openapi.json` only: no account, no key, no call. On paper it is a mobile-money
aggregator (MTN and Orange in Cameroon, XAF) that passes all four hard rules,
**rule 3 as ADR-0029 wrote it**: the status read takes `apiuser` and a secret
`apikey`, so it would need no ADR-0031 exception and no boot warning. The page
names four blockers before any code:

- a resent Direct Pay may prompt the payer twice (no idempotency key, and
  `externalId`'s uniqueness is undocumented), and only a lookup by an id of
  vpay's, `GET /transaction/{userId}`, could guard it, if that lookup is
  consistent;
- Direct Pay is off in live mode and approved case by case;
- there is no refund API;
- the terms name "Fapshi Inc" and no licence, regulator or partner bank.

There is no `vpay-fapshi` crate, no `fapshi` adapter code and no RFC. **Do not
start one** before the page's written questions are answered and the
maintainer asks for it; the page lists the order such work would follow.

**RFC-0014 — verifying rail callbacks: the port and Notch Pay's check are
built** (2026-10-23, against vpay `master` `82a68f4e` plus the branch
`claude/happy-hopper-r3h6rz-webhook-signatures`; stub-proven, and since
2026-10-24 verified offline against four real Notch Pay deliveries, signed
over the raw body; none has reached a running vpay, vaam-apps/vpay#364).
_(This said "stub-proven; never verified against a real Notch Pay delivery"
until 2026-10-24.)_ The maintainer answered "Yes, build RFC-0014"
on 2026-10-23, lifting RFC-0012's "hash key is evidence only" rule for it.

- **The port** (`vpay_provider::callback`, new): `CallbackRequest { headers,
body, received_at }` (a hand-written `Debug` that prints header names and
  the body's length, registered in `debug_protections`), `CallbackVerdict`
  (`Verified`, `VerifiedPrevious`, `Invalid(&'static str)`, `NotChecked`,
  `NoSecret`, `Unavailable(&'static str)`; `#[non_exhaustive]`; `Verified`,
  `VerifiedPrevious`, `NotChecked` and `NoSecret` admit the pull-forward,
  `Invalid` and `Unavailable` do not), and
  **`ProviderAdapter::verify_callback(request, charge, config)`**, the
  fourteenth method, defaulting to `NotChecked`. `parse_callback` is unchanged. `Measured`
  forwards it and counts nothing. **An adapter that declares a check and
  keeps that default fails closed**: the route answers `Unavailable` and
  logs `error`. _(2026-10-23 security review: this bullet said "only the
  first three admit the pull-forward", which named `Invalid` and missed
  `NoSecret`; `VerifiedPrevious` and the fail-closed rule are the review's.)_
- **`Capabilities::callback_check`** (`None` | `BodyToken` | `Signature`) says
  what **vpay's adapter** checks, not what the rail sends;
  `callback_check_is_coherent` (`!delivers_callbacks ⇒ None`) is a boot
  refusal (`IncoherentCallbackCheck`). A new rail literal must set it.
- **The secret is a credential under two port-fixed names**,
  `CALLBACK_SIGNING_SECRET` and `CALLBACK_SIGNING_SECRET_PREVIOUS`, read
  through `callback_signing_keys(config)` (each tagged
  `vpay_provider::SigningKey`, so a match under the previous one answers
  `VerifiedPrevious`): not RFC-0014 § 5's illustrative
  `callbacks.signing_secrets` list. Boot is generic over them (ADR-0002),
  and refuses a previous secret without a current one and a secret with
  surrounding whitespace.
- **One MAC comparison** for the workspace: `hmac_sha256_hex_matches`
  (`Mac::verify_slice`, constant time). Do not write an `==` on a MAC in an
  adapter; `the_comparison_is_the_constant_time_one` reads the source.
- **Who checks:** `notchpay` (`Signature`, `x-notch-signature`). `mtn_momo`
  and `orange_money` declare `None` and answer `NotChecked`. **Orange's
  `BodyToken` check is not built** (RFC-0014 open question 2: nobody has
  observed that the notification's `notif_token` equals the stored one), nor
  are Stripe's and PayPal's (no adapter).
- **What it keeps:** callbacks stay hints (a verdict only decides whether
  the poll is pulled forward), and every answer stays a byte-identical
  `202`. The conformance census `a_forged_callback_is_refused_by_a_rail_that_checks`
  branches on the capability, and `documented_callback_signature` is the
  per-rail data row a new signing rail must add.
