# auth: — which ways in a deployment permits (since 2026-10-27)

Part of the `vpay-ops` skill: read [SKILL.md](../SKILL.md) first. It continues [configuration.md](configuration.md).

## `auth:` — which ways in a deployment permits (since 2026-10-27)

_vaam-apps/vpay#384 and #386, ADR-0037. Source: vpay
`docs/reference/vpay-config.md` § "`auth:`"; code
`backends/crates/vpay-config/src/auth.rs`._

```yaml
auth:
  methods: [keypair, machine_tokens, hmac_webhooks, human_login]
```

**Absent means all four**, and that is what `config/application.yml` and the
chart ship: the key is commented out in the base file on purpose, and it is not
a chart value. It is YAML in the overlay. vaam's overlay is
`methods: [keypair, hmac_webhooks]`. Every method gates blocks, and **a block
for a method that is off is a boot refusal, not dormant config**:

| Method           | Gates                                                                            |
| ---------------- | -------------------------------------------------------------------------------- |
| `keypair`        | `merchant_clients[].cose_keys`, `dashboard`, `service_clients`                   |
| `machine_tokens` | `jwks`, `grant_types`, `allowed_audiences`; `/v1/oauth/token`; the `mcp` surface |
| `hmac_webhooks`  | `merchant_clients[].webhooks` (any entry, until sealed webhooks, VP-8)           |
| `human_login`    | `staff_auth` + `dashboard_client`, **both or neither** (since 2026-10-30)        |

~~`human_login` — nothing in this release; naming it is refused, VPA-3 restores
it.~~ **Corrected 2026-10-30 (vaam-apps/vpay#390, VPA-3; #391, VPA-4).** The
two blocks are accepted again, and `human_login` is **served** — staff
password, TOTP, session and authorization-code sign-in on `/dash/v1` beside
the console key, plus SSO when `staff_auth.sso` is written — only where the
method is permitted **and** both blocks are written
(`AuthMethods::human_login_served`). Absent `auth.methods` permits it, so a
default file that writes neither block boots and serves no sign-in. Naming
`human_login` without both blocks, or writing one block under the default, is
`AuthMethodNotConfigured`; either block (or `staff_auth.sso`) with the method
left out of an explicit list is `AuthMethodDisabled`, naming the block.
`staff_auth` written without `password_pepper` or `totp_encryption_key` is
`StaffAuthSecretMissing` in every mode (livemode wants both as `${VAR}`,
`LiteralSecret`), and `dashboard.merchant_id` must equal
`dashboard_client.merchant_id` when both are written
(`DashboardTenantMismatch`). Where it is served, `vpay-server staff add` also
writes a `must_change` password and prints it once. vaam's
`[keypair, hmac_webhooks]` serves none of it. Source: vpay
`docs/reference/vpay-config.md` § "`staff_auth:` and `dashboard_client:`".

Every refusal exits `78` with its own `ConfigError`: `NoAuthMethods` (an empty
list, or `methods:` with every item commented out, which is a null and not the
absent key), `UnknownAuthMethod`, `DuplicateAuthMethod`,
~~`AuthMethodUnavailable` (`human_login` named)~~ (deleted by vpay#390 on
2026-10-30; naming `human_login` is legal again), `NoWayIn` (neither `keypair` nor
`machine_tokens`), `McpNeedsMachineTokens`, `AuthMethodNotConfigured`,
`AuthMethodDisabled`, `MerchantGrantTypesMissing`, `MerchantOauthWithoutJwks`,
`MerchantNoCredential` (a registration with neither `cose_keys` nor `jwks`),
`NearMissKey` (a top-level `auth_methods:`, `authentication:`, a bare
`methods:`, or `Auth:` in another case) and `MisplacedAuthKey` (an `auth` key
below the top level, at any depth, except inside `providers[*].settings` and
`credentials`). The last two exist because `Config` ignores unknown top-level
keys, and a dropped `auth:` would silently permit all four.

Boot logs one `info` line, `authentication methods`, with `permitted`, `served`
and `explicit`. `GET /.well-known/vpay-auth` answers the served list,
unauthenticated, on every process.

## `privacy:` and the `account_holders:read` scope (issue #56, vpay#404, 2026-11-17)

_Re-read at `c3358352` (vpay `master` after #404). Every value below is
**PROVISIONAL pending RFC-0002 D3/D5/D6** and says so in the shipped YAML._

```yaml
privacy:
  lookup_audit_salt: "${VPAY_LOOKUP_AUDIT_SALT}" # keys the audit_events HMAC
  lookup_rate_limit:
    attempts: 10 # per credential, per window
    window_seconds: 60
```

- **The keys are `attempts` and `window_seconds`**, both at least 1 —
  `vpay_config::RateLimitPolicy`, the type the staff sign-in limits use too.
  _(`docs/flows/configuration.md` spelled it `max_attempts` on the pull-request
  branch; vpay#404 corrected it before merge.)_
- **Boot refusals (exit `78`):** a `lookup_audit_salt` with no
  `lookup_rate_limit` is `ConfigError::MissingPrivacyLookupRateLimit`; under
  `livemode` an empty salt, or a `lookup_rate_limit` with no salt, is
  `MissingPrivacyLookupAuditSalt`; and under `livemode` the salt is a secret, so
  a literal is refused like any other.
- **No `privacy:` block boots** — and then every account-holder lookup, and
  every refund that names a `destination`, answers `500` ("privacy controls
  not configured") at request time. An upgraded deployment that adds nothing
  loses both.
- **`merchant_clients[].scopes` needs `account_holders:read`** for any client
  that calls `GET /v1/account_holders` or creates a refund with a
  `destination` (every MTN and Orange refund). No payment scope implies it, and
  it is enforced from the first request after deploy, with no migration window
  — **a breaking change for every merchant registration without it**.
  `config/application.yml`, `application-live.yml` and
  `application-notchpay-sandbox.yml` register it, and carry the `privacy:`
  block above; `application-sandbox.yml` has neither and inherits both from the
  base. `just gen-demo-keys` (which now regenerates a demo overlay lacking it)
  writes it too. See the `vpay-customers` skill.
- **Rotating `lookup_audit_salt` breaks correlation** with every earlier
  `audit_events` row; key custody and rotation are RFC-0002 D3, undecided.

## `routing:` — static weights for the router (since 2026-10-23)

Optional. With no block, every rail weighs `100` for each payment-method type
it serves, and ties go to the lower rail code — so out of the box
`mtn_wallet` routes to `mtn_momo` and `orange_wallet` to `notchpay` when both
rails are configured. That is a tie-break, not a choice; set weights if it is
not the one you want:

```yaml
routing:
  weights:
    - rail: notchpay
      method_type: mtn_wallet # optional; omitted = every type the rail serves
      weight: 300 # 0 ..= 1000; highest total wins
```

The most specific entry wins (rail and type, then rail, then `100`). `0`
ranks a rail last, it does not disable it; `enabled: false` does. **The
weight is the only score component today, and the formula
(`provisional-1`) is provisional**. The maintainer chose on 2026-10-23
(RFC-0008 § R8.1): the estimated fee as the next score component; the
completion rate reported per rail and type, for you to read and set this
block by hand, never scored ("Go with (a)"). Neither is built. Health is not a component (R8.3: it reports only), and the
block stays the operator's until RFC-0009 (R8.2). Refusals, all exit `78`: `UnknownRoutingRail`,
`UnknownMethodType` (reserved `card`/`bank_transfer` say so),
`RoutingWeightTooLarge`, `DuplicateRoutingWeight` (all in `validate_all`),
and at boot step 4 `RoutingWeightOnAnUnservedType` (e.g. `orange_money` with
`mtn_wallet`) and `RailServesNoMethodType` (a linking mistake, not YAML).
Every routed charge's decision, with each rail's score breakdown or exclusion
reason, is in `routing_decisions` (`SELECT * FROM routing_decisions WHERE
charge_id = …`); it is on no `/v1` object. Its outcome is, since 2026-10-24:
the intent's `payment_method_details` names the charge's type and rail.

## The ten environment variables

~~The seven environment variables~~ — **corrected 2026-09-29: ten, as of vpay
`a33aac61`.** vpay's `docs/flows/configuration.md` made the same correction on
2026-09-20 ("Seven … Corrected 2026-09-20: 10") and has gated it since by
`cargo xtask verify-doc-counts` (marker `count:env-vars config/application.yml`).
The three that were missing here are the Disbursements credentials that arrived
with the refund path on 2026-09-16.

```bash
grep -o '${[A-Z_]*}' config/application.yml | sort -u
```

As of 2026-09-29 that prints eleven lines; one is the literal `${VAR}` that the
file's own `#` comments use as an example (comments never reach the resolver),
so the real set is ten: `MERCHANT_WEBHOOK_SECRET`, `MTN_API_KEY`,
`MTN_API_USER`, `MTN_DISBURSEMENT_API_KEY`, `MTN_DISBURSEMENT_API_USER`,
`MTN_DISBURSEMENT_SUBSCRIPTION_KEY`, `MTN_SUBSCRIPTION_KEY`, `ORANGE_CLIENT_ID`,
`ORANGE_CLIENT_SECRET`, `ORANGE_MERCHANT_KEY`. **The list grows as features land**
— re-derive it for the image you are deploying rather than copying this one.

All ten are needed by **both** modes, including `serve`, which never delivers
a webhook but loads and validates the same document. They are set on both
services in `compose.e2e.yml` (which `compose.demo.yml` layers on) and listed in
`.env.example`.

## The checkout page reads its own two files, and they are not these

`frontends/apps/checkout` reads a `branding.yaml` and a `config.yaml` (examples
in `config/checkout/`), by TypeScript in a different process. Nothing in
`vpay-config` reads them. ~~As of 2026-09-16 **no container has been started with
the Helm chart supplying them, because the chart cannot yet.**~~

_Corrected 2026-11-30 (vaam-apps/vpay#432, `checkout.branding` / `checkout.config`):
this said the chart could not supply them, true until then._ The chart now
writes both into one ConfigMap, `<release>-checkout`, mounted at
`/etc/vpay/checkout` (the page's default paths). What an agent gets wrong here:

- **`checkout.config` is the file's `checkout:` section, not the whole file.**
  The chart adds the `checkout:` key; writing it yourself nests it twice and
  the page ignores the section.
- **The schema is closed.** A key the page reads but the chart's
  `values.schema.json` does not name fails at render. A new `branding.yaml` key
  in `frontends/apps/checkout/src/config/settings.ts` needs the schema entry in
  the same PR, or no Kubernetes operator can set it.
- **`allowed_methods` names payment-method types** (`mtn_wallet`), can only
  narrow, and `[]` is refused by the schema. The page itself would ignore an
  empty list with a WARN and keep every rail on offer, so the schema stops it
  looking like a restriction.
- **Both empty renders nothing**, so the page logs "no file … using defaults"
  exactly as before. An edit rolls the pod through `checksum/checkout-files`;
  the page reads the files once, at start.
- **Proven as of 2026-11-30 by `just helm-check` and one kind-cluster install on
  an authoring machine**, not by any CI cluster run.

## Config changes and in-flight payments

There is no hot reload (ADR-0003), by design. A config change is a deploy. See
`docs/flows/configuration.md` § "Config changes and in-flight payments" before
changing a rail's host or currency on a deployment with live charges.
