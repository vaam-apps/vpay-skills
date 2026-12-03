# ProviderHost

Part of the `vpay-ops` skill: read [SKILL.md](../SKILL.md) first. It continues [configuration.md](configuration.md).

## `ProviderHost`

`backends/crates/vpay-config/src/config.rs`. The resolved per-rail
configuration: `host` (`url` + `label`), `currency`, `settings`, `credentials`,
`enabled`, optional `callback_url`, and — since 2026-10-22 (RFC-0013) —
optional `callbacks: { register: ensure | check | off }`, whose `register`
is itself optional since 2026-10-23, and which since 2026-10-23 (RFC-0014)
also takes `verify: on | off`.

**It hand-writes its own `Debug`, which redacts `credentials` and prints
`settings` in full.** A derived `Debug` would format a rail secret into any log
line that printed a `Config`. The redaction is tested, including that the
`[redacted]` marker itself is not dropped.

**This is why Orange's `merchant_key` stays under `credentials`.** It is not a
bearer secret — it travels in the request body — but it is per-merchant
material, and "moving it [to `settings`] would only make it log-visible"
(Step 3's decision 4). The rule to take from it: **`settings` is what you are
willing to see in a log; `credentials` is everything else.**

**`enabled` absent means enabled** (`a_provider_with_no_enabled_line_is_enabled`).
`enabled: false` keeps the rail's host and credentials loaded — so charges
already on it stay observable — while `reconcile` writes `enabled = false` into
`providers`, and a disabled rail cannot be named on a new intent or a confirm.

**`effective_callback_url`** derives `{public_base_url}/provider/{code}/callback`
unless `providers[].callback_url` overrides it. The **effective** value — not
just the override — is put through `validate_host`, so a livemode deployment
cannot hand a live rail a plaintext or stub callback host.

**`callbacks.register`** says what the worker's `ensure_callbacks` job and
`vpay-server callbacks ensure` may do about the rail's callback endpoint at
the provider: `ensure` lists and creates vpay's when it is missing, `check`
lists and never creates, `off` never asks. **Unset — absent block, or `{}` —
it is the rail's own default, which its adapter declares**
(`ProviderAdapter::default_callback_registration`): `ensure`, except
**`notchpay`, which is `off` since 2026-10-23** (the maintainer's "Default to
`off` for Notch Pay"); the worker at start, and `vpay-server callbacks
ensure`, log one `info` line for a rail an unset `register` leaves `off`. _(Until then an absent block meant `ensure` on every
rail.)_ It applies
only to an **enabled** rail whose adapter declares
`CallbackUrlMode::Registered` — `notchpay` today. On a `PerRequest` rail
(`mtn_momo`, `orange_money`) the block is refused at boot,
`ConfigError::CallbacksOnPerRequestRail` → **78**, whatever it says. A
misspelt key inside it is refused (`deny_unknown_fields`), never silently
ignored. `config/application-notchpay-sandbox.yml` sets `check`, so a
worker started against the real sandbox never creates an endpoint by
itself. **On Notch Pay, `ensure` may buy nothing (2026-10-23):** the
sandbox delivered nothing in 21 minutes to an endpoint created through the
same `POST /webhooks` call, with a public URL, for a reason still unknown;
`GET`, `PUT` and `DELETE` by id answered `404`, so it can be removed only in
Notch Pay's dashboard. That is why the default became `off`. An operator who
wants Notch Pay's callbacks registers vpay's URL in the dashboard and leaves
`register` unset; that route delivers (four signed webhooks to a capture
endpoint registered there on 2026-10-24, none yet to a running vpay), and
the endpoint's Hash Key is the signing secret below. _(This said the sandbox
"stored `"url": null`" for the API-created endpoint, and called the
dashboard route "unmeasured too", until 2026-10-24: the listing shows `null`
for a dashboard endpoint that delivers too.)_ Set `check`
instead to have `VpayCallbackEndpointUnconfirmed` watch it, and then the
endpoint must carry vpay's description (`docs/runbooks/callback-endpoints.md`).
Charges settle by polling either way.

**Callback signing secrets** (2026-10-23, RFC-0014). A rail whose adapter
declares `CallbackCheck::Signature` (`notchpay` only) checks every callback
against `credentials.callback_signing_secret`, plus
`credentials.callback_signing_secret_previous` while a rotation is in flight.
Two names the **port** fixes, so boot needs no rail's vocabulary. A rail
credential like any other: a `${VAR}` in livemode (Notch Pay's is
`${NOTCHPAY_HASH_KEY}`, the endpoint's Hash Key from its dashboard), redacted
by `Debug`, never printed. **`callbacks.verify` is an acknowledgement, not a
switch**: a configured secret is checked whatever it says. Boot step 4
(`boot_seeds`) refuses, each **78** and naming the setting, never a value:

| condition                                                                  | error                                   |
| -------------------------------------------------------------------------- | --------------------------------------- |
| an adapter's `callback_check` without `delivers_callbacks`                 | `IncoherentCallbackCheck`               |
| livemode, a `Signature` rail, no secret, and no `callbacks.verify: off`    | `CallbackSigningSecretMissing`          |
| a signing secret (either name) or `verify: off` on a rail that checks none | `CallbackSigningSettingUnread`          |
| `verify: off` beside a configured secret                                   | `CallbackVerifyOffWithSecret`           |
| `callback_signing_secret_previous` without a non-blank current secret      | `CallbackSigningPreviousWithoutCurrent` |
| a non-blank secret (either name) with surrounding whitespace               | `CallbackSigningSecretWhitespace`       |

Outside livemode, no secret boots and `vpay-server serve` logs a `WARN`; with
`verify: off` it warns at every boot in either mode. A blank value is no
secret. The last two rows are the 2026-10-23 security review's, in both
modes: a value created from a file that ends in a newline is refused rather
than keying the HMAC on it (write the Secret with `--from-literal` or
`printf %s`), and a previous secret alone is a rotation whose new key is
missing. **Rotating:** put the new value in `callback_signing_secret` and the
old one in `_previous`, roll, update the provider's dashboard; `serve` warns
at every boot while `_previous` is set. Remove it once
`vpay_provider_callbacks_total{verdict="verified_previous"}` stops
increasing: until then whoever holds the old secret can still pull this
rail's polls forward. A stale secret shows as
`vpay_provider_callbacks_total{verdict="invalid"}` with no `verified`, and
costs callback latency, never money: the poll ladder still settles every
charge.

**`to_provider_config(&Deployment)`** is "the only place a
`vpay_provider::ProviderConfig` is built from configuration, so the server and
the worker cannot disagree about a rail's callback URL or currency." The two
timeouts are constants, not YAML knobs: "no deployment has asked for a different
budget and **a knob nobody sets is a knob nobody has tested**."

## Rules that refuse to boot

| Rule                                                                                                                                                  | Why                                                                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Every merchant's rail host appears in that rail's allowlist                                                                                           | the host allowlist, checked before the FK                                                                                                                                                                                            |
| Every referenced provider exists and is enabled                                                                                                       | a typo fails at boot, not at first payment                                                                                                                                                                                           |
| Every merchant registration carries a unique `merchant_id`                                                                                            | the `/v1` tenancy boundary has no foreign key behind it                                                                                                                                                                              |
| Currency exponent matches the canonical table                                                                                                         | **a 100× amount bug is otherwise silent**                                                                                                                                                                                            |
| `livemode` ⇒ every host is `https://`                                                                                                                 |                                                                                                                                                                                                                                      |
| **`livemode` ⇒ no host labelled `wiremock`/`stub`/`mock`/`localhost`**                                                                                | see below                                                                                                                                                                                                                            |
| `livemode` ⇒ secrets come from `${}`, not literals                                                                                                    | stops a real key reaching git                                                                                                                                                                                                        |
| `checkout.public_base_url` is a well-formed origin, `https://` under livemode                                                                         | every payer link vpay mints is built on it                                                                                                                                                                                           |
| every `checkout_origins` entry is an `https://` origin, no path, no duplicate, **spelled canonically**                                                | it becomes `frame-ancestors`; a non-canonical spelling is dropped **silently** by the browser                                                                                                                                        |
| `checkout_origins` without a `checkout.public_base_url`                                                                                               | there is no page for those origins to frame                                                                                                                                                                                          |
| `merchant_clients[].display_name` non-blank, ≤ 80 chars                                                                                               | it is painted into a heading on a phone-sized page                                                                                                                                                                                   |
| `merchant_clients[].cose_keys`: each an Ed25519 public key (unpadded base64url), label 1–64 chars; no thumbprint twice in the file (since 2026-10-26) | `MalformedCoseKey` / `DuplicateCoseKey`. Every signed `/v1` request is verified against them since 2026-10-26 (`vpay-merchant-api`); _until 2026-10-27 this cell said no request reads them, which stopped being true with vpay#380_ |

### The livemode stub-host rule is the load-bearing one

The flow doc calls it "**the most valuable rule here**", and the reason is the
architecture:

> It is what makes "the code cannot tell a stub from a real rail" safe to live
> with.

ADR-0006 requires that a stub rail be a WireMock **host in configuration**,
reached over HTTP exactly as a real rail is — so by construction no code path
distinguishes them. The only thing standing between a livemode deployment and a
stub is this boot rule. Do not weaken it, and do not add a code-side check
instead: the code-side check is the thing ADR-0006 exists to prevent.

### `REQUIRED_RAIL_KEYS`

Refuses to boot a rail missing a key its adapter cannot work without. **A
present-but-empty value counts as missing.** MTN:
`settings.target_environment`, `settings.api_user`,
`credentials.subscription_key`, `credentials.api_key`. Orange:
`credentials.merchant_key`, `credentials.client_id`,
`credentials.client_secret`.

**Notch Pay, since 2026-10-20** (vaam-apps/vpay#295, on
`master` since `357c825`): `settings.channel`, `credentials.public_key`,
`credentials.private_key`. The row also refuses a `channel` other than
`cm.mobile`, a currency other than `XAF`, and a key whose test-key marker
(`test.` or `test_`; real sandbox keys carry `test.`) disagrees with
`deployment.livemode` _(corrected 2026-10-20: this said "`test_` marker"
alone, which the maintainer's real test keys do not carry)_ (`RailKeyLivemodeMismatch`, which names
the key and never prints it). **In livemode it also refuses the rail unless
`settings.accept_public_key_exposure` is `true`**
(`PublicKeyExposureNotAcknowledged`, ADR-0031 condition 4); a sandbox may
omit it. Those are four new **columns** of the same table, not a second
table. Every boot of a deployment configuring it also logs a `WARN` about the
public key's exposure (ADR-0031), acknowledged or not. The block ships
**commented out** in `config/application.yml`, because uncommenting it makes
`NOTCHPAY_PUBLIC_KEY` and `NOTCHPAY_PRIVATE_KEY` mandatory for every
deployment, and, since 2026-10-23, `NOTCHPAY_HASH_KEY` too, which the block
writes as `credentials.callback_signing_secret` (RFC-0014; the Helm values
comment says "three keys"). **`cm.mobile` is now only the channel of a charge confirmed by the
rail code `notchpay`** (2026-10-23): a charge routed from `mtn_wallet` or
`orange_wallet` is sent `cm.mtn` or `cm.orange` per charge, so the setting
stays `cm.mobile`.

This is a provider-code match outside an adapter crate — which ADR-0002 forbids
— and it is a deliberate, recorded interim (ADR-0012) carrying a comment saying
so. It moves behind the port the day `ProviderAdapter` grows a
`required_settings()` hook. **It is the only sanctioned one; do not add a
second.**

### `deployment.legal_entity` and `merchant_clients[].legal_entity` (RFC-0009 Phase A1)

Until Phase B adds per-account rail credentials, all `merchant_clients` on one
deployment share the deployment's rail-level accounts. (Phase **A2**, since
2026-11-27, records that shared account as `default` in
`charges.provider_account_id`; Phase A1, which this section documents, creates
no such column. See `vpay-payments`.) To prevent accidental aggregation across
separate companies:

- **Two or more distinct `merchant_id`s**: `deployment.legal_entity` (`{ id, name? }`)
  is required (`ConfigError::MerchantsWithoutLegalEntity`), and every
  `merchant_clients[].legal_entity` must be present and equal `deployment.legal_entity.id`
  (`ConfigError::MerchantOfAnotherLegalEntity`).
- **One `merchant_id`**: both `legal_entity` fields are optional so existing
  single-merchant deployments boot unchanged (explicit mismatches and
  whitespace-only values are still refused).
