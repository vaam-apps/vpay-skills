# Surfaces: one image, two tiers (ADR-0022, 2026-09-16)

Part of the `vpay-ops` skill: read [SKILL.md](../SKILL.md) first. It continues [deployment.md](deployment.md).

## Surfaces: one image, two tiers (ADR-0022, 2026-09-16)

`deployment.surfaces` in the YAML selects which surfaces a process mounts.
**Absent means every surface**, so a deployment that predates this key upgrades
unchanged; an empty list or an unknown value is a boot refusal (exit 78).

| Surface      | Mounts                                                                                                                                                             |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `business`   | `/v1`, `/v1/browser`, `/provider`, and `/v1/oauth/token`; since 2026-10-27 also `/svc/v1` (when `dashboard:` is set)                                               |
| `management` | `/dash/v1` and its `$procs` transport (when `dashboard:` is set); ~~and the `staff` sign-in routes~~ — back since 2026-10-30 where `human_login` is served (below) |

**Changed 2026-10-27 (vaam-apps/vpay#383, ADR-0036).** The staff sign-in
routes are deleted, so the management surface is `/dash/v1` and nothing else.
`/svc/v1`, where a registered service (vaam) pairs and revokes console keys,
is on the **business** surface, because vaam dials the `-server` Service
(`http://vpay:8080`); a `surfaces: [management]` process answers `404` there.
Neither nest is mounted without a `dashboard:` block. With
`networkPolicy.enabled`, the calling service goes in
`networkPolicy.serviceIngress.peers` (a guard refuses a peer that selects
everything), and no HTTPRoute or Ingress publishes `/svc/v1`. The chart
values `dashboard.clientId`, `dashboard.redirectUri` and `dashboard.scope` are
gone. vpay's own `EnabledSurfaces` doc comment in `vpay-config` still says
"`/dash/v1` and the `staff` sign-in routes" at `f885170c`; the code wins.

**Corrected 2026-10-30 (vaam-apps/vpay#390, #391, #394).** The paragraph above
was true from vpay#383 to vpay#390. Where `auth.methods` serves `human_login`
(permitted, and both `staff_auth` and `dashboard_client` in the overlay), the
management surface mounts the staff sign-in routes again
(`/dash/v1/staff/*`, `/dash/v1/oauth/*`, SSO's three when `staff_auth.sso` is
written), `/dash/v1` also mounts with `dashboard_client` alone, and a
management pod that serves the method mounts `/v1/oauth/jwks.json` and the
discovery document again (its session validator reads them). So the
`EnabledSurfaces` doc comment is right again on such a deployment. The chart
values `dashboard.clientId`, `dashboard.redirectUri` and `dashboard.scope` are
**back** (vpay#394, VPA-5c), with a fourth, `dashboard.ssoIssuer`; each renders
into the dashboard Deployment's env (`VPAY_DASHBOARD_CLIENT_ID`,
`_REDIRECT_URI`, `_SCOPE`, `_SSO_ISSUER`) **only when set**, so a release that
sets none renders the same Deployment as before. They must equal the overlay's
`dashboard_client` (the redirect URI byte for byte) and `staff_auth.sso.issuer`;
Helm cannot check that, and a mismatch shows as "Signed in, but not
authorised" on `/`, not as a render error. `NOTES.txt` prints the SSO callback
to register (`<dashboard.publicOrigin>/api/auth/sso/callback`).
`networkPolicy.idpEgress` is restored (vpay#391) for an identity provider that
`railsEgress` does not reach (private address, in-cluster, another port, or
`railsEgress` off); a public IdP on 443 needs nothing. vaam's
`[keypair, hmac_webhooks]` overlay serves none of this. Source: vpay
`deploy/helm/vpay/values.yaml` (`dashboard:`, `networkPolicy.idpEgress`) and
`templates/NOTES.txt`.

A
third value, `mcp` (vaam-apps/vpay#377, 2026-10-27), mounts `POST /mcp/v1`. It
is **not** in `EnabledSurfaces::ALL`, so an absent key never mounts it, and
**nothing in the chart sets it**: no `-mcp` Deployment, values key, Ingress
or NetworkPolicy rule exists (ADR-0033 step 6, not built). Since 2026-10-27 a
process naming `mcp` also refuses to boot unless `auth.methods` permits
`machine_tokens` (`McpNeedsMachineTokens`).

~~`/v1/oauth` is **split rather than assigned**: `/token` is business-only
because it is the _merchant_ private-key-JWT grant, while `jwks.json` and the
discovery document serve on both, so the management tier does not depend on the
business tier being up to validate a staff token. Do not "simplify" this by
mounting the whole nest on either surface — ADR-0017's staff grant terminates
at `/dash/v1/oauth/token`, **not** at `/v1/oauth/token`, and the two are
different grants.~~ **Corrected 2026-10-27:** there is no staff token and no
staff grant any more, so **a `surfaces: [management]` pod serves no part of
the OP** _(2026-10-30: unless it serves `human_login`, vpay#390, in which case
it mounts `jwks.json` and the discovery document, and still no `/token`)_: `/v1/oauth/token`, `jwks.json` and the discovery document are all
`404` there (`the_token_endpoint_is_business_only` in `vpay-api`'s `lib.rs`).
The discovery pair is mounted on the business surface and on an MCP-only pod,
whose merchant MCP validator fetches the JWKS over loopback; since 2026-10-27
only where something reads it. `/token` mints the merchant credential, stays
business-only, and since 2026-10-27 exists only where `machine_tokens` is
permitted (ADR-0037). Do not mount it on the
management tier.

The surface still cannot be inferred from `merchant_clients`:
~~`validate_dashboard_binding` requires the dashboard client's `merchant_id`~~
since 2026-10-27 `dashboard.merchant_id` must name an entry in that list
(`ConfigError::DashboardUnknownMerchant`), so a management-only process still
needs it populated.

### The ceiling that binds before CPU does

`vpay_db::pool::MAX_CONNECTIONS` is a **compile-time `10` per process**, not a
chart value. Under an HPA that is the binding constraint, and the
`connection-budget` guard enforces it:

```text
(server.autoscaling.maxReplicas + management.replicaCount + worker.replicaCount) × 10
  ≤ database.maxConnections − database.reservedConnections
```

A business tier scaling to 8 with management at 2 and worker at 1 wants 110
connections against Postgres' default budget of 100 — it exhausts connections
**before** it reaches any CPU target, and the symptom is `acquire_timeout` on
whichever path asks next. `database.maxConnections` is required once
autoscaling is on; there is deliberately no default, because guessing 100 on
behalf of a managed instance is how this becomes an incident.

The `10` is duplicated into the chart on purpose — a Helm template cannot read
a Rust constant — and both sides name each other. **If you change one, change
both.**

## The three Secrets you must create first

| Value                                            | Default name                                       | Shape                                                                                             | If wrong                            |
| ------------------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `database.existingSecret` / `.existingSecretKey` | `vpay-database` / `url`                            | one key holding a full `postgres://` URL                                                          | both Deployments fail to start      |
| `signingKey.existingSecret` / `.key`             | `vpay-oauth-signing-key` / `oauth-signing-key.pem` | PEM RSA private key (PKCS#8 or PKCS#1)                                                            | the server Deployment exits **78**  |
| `rails.existingSecret`                           | `vpay-rails`                                       | one key per `${VAR}` in the deployed image's config — **read it at upgrade time, the list grows** | exit **78** on **both** Deployments |

Use **`--from-env-file`, not `--from-literal`**: "a credential on a command line
is in your shell history and in `ps` output."

The signing key is mounted on the **server Deployment only**. Both _flag_
spellings of handing it to the worker are refused; `VPAY_OAUTH_SIGNING_KEY_FILE`
in the environment is ignored rather than refused, deliberately — "a shared env
block must not `CrashLoopBackOff` a worker". **So the guarantee is the volume
list in `deployment-worker.yaml`, not the flag check.**

`signingKey.defaultMode` is **`0440`, not `0400`** — with `fsGroup` set, a
Secret volume is owned by `root:<fsGroup>` and these pods run as UID 65532, so
`0400` is unreadable by the only process in the image, which exits 78 naming a
file it can see and cannot open. _Reasoned from Kubernetes' documented ownership
rule; not observed, because no pod has run._

The rail Secret is projected with `envFrom.secretRef`, so `kubectl describe pod`
shows the variable **names** and never the values.

## Postgres is deliberately outside the chart

Step-6 decision (9). `DATABASE_URL` comes from `database.existingSecret` and
from nowhere else. CloudNativePG is the documented in-cluster alternative. This
is also what makes ADR-0013 necessary in its current shape: it can state backup
obligations it cannot enforce, "because the machinery that would meet them
belongs to whoever operates the database."

## The two configuration facts that will bite you

**1. The overlay is mounted with `subPath`, and it must be.** Mounting a
ConfigMap _at_ `/config` replaces the baked directory and the process exits 78
complaining about a file it can no longer see. The consequence: the mounted file
does **not** update when the ConfigMap changes — which is fine, ADR-0003 has no
hot reload — and the chart puts a `checksum/config-overlay` annotation on both
pod templates so an overlay edit becomes a rolling restart rather than a silent
no-op.

**2. A missing or wrong-named overlay is not an error to the process.**
`Config::load_with_env` merges the overlay only `if overlay_path.is_file()`, so
a deployment that typos `config.profile` **boots happily on the image's baked
sandbox configuration — placeholder merchant keys, WireMock rail hosts — and
says nothing.** The `overlay-empty` guard catches an empty ConfigMap; **nothing
can catch a profile typo**, and there is no shell in the image to check from
inside. Compare the rendered mount path against `VPAY_PROFILE` before you
install.

**The OP's issuer comes from the overlay**, as `deployment.public_base_url`.
There is no environment variable for it.

## Rotation and rollback

Signing-key rotation is **restart-based**: `TokenManager` holds one key for the
life of the process. Update the Secret, then
`kubectl rollout restart deploy/<release>-server`.

**Rolling back to a retired `kid` crash-loops with exit 78**
(`DbError::SigningKeyRetired`), not 69. **Roll forward, never back.**

Runbooks: `docs/runbooks/deploy-and-rollback.md`,
`docs/runbooks/rotate-signing-key.md`, `docs/runbooks/rotate-rail-credentials.md`,
`docs/runbooks/release.md`. None of their `kubectl` or `helm` commands has been
run against a cluster.

## Routing

**Two Ingress objects for `/v1` and `/v1/oauth/token`** because ingress-nginx
applies `limit-rps` per Ingress _object_, and a token request costs an RSA
verification plus a database write — "the expensive unauthenticated surface".
nginx enforces the limit **per controller replica**, so the effective global
limit is roughly `limitRps × replicas`; an exact one needs Gateway API's
`BackendTrafficPolicy` and a rate-limit service, i.e. a second component to
operate.

**`/provider` is a fourth object and is on by default** — "a rail callback is
not optional for any deployment that takes money". Before 2026-09-11 no shape of
this chart routed it, and a deployment that enabled the chart's routing and
nothing else answered **every MTN and Orange callback with the controller's
404**: vpay never received the request, wrote no log line, and settlement
degraded to the poll ladder **while every object reported healthy**. Its rate
limit is tighter than `/v1`'s (10 vs 20) because `/provider` takes no bearer
token and `provider_callback.rs`'s own header says of the route that "nothing
else here is a rate limit: there is none". Its body cap is `16k`, matching the
handler's `CALLBACK_BODY_LIMIT_BYTES`.

Turning it off is **opt-out with a sentence**: `enabled: false` needs one line
in `servedElsewhere` naming what serves the prefix instead. Legitimate case:
~~MTN allows an IP-allowlisted callback host of its own~~ a callback host of
the deployment's own, reached through `providers[].callback_url`.
**Corrected 2026-10-22 (vaam-apps/vpay#326):** vpay's chart, `vpay-config`
and `docs/reference/rails.md` no longer give MTN's allowlist as the reason.
**Qualified 2026-10-20 (RFC-0013 § 11, item 5):**
no MTN page the RFC's research read says MTN requires or allows an
IP-allowlisted host for callbacks. The sentence rests on a comment in
`vpay-config/src/config.rs` ("MTN requires one"); MTN's best-practices page
lists IP whitelisting for Disbursements and other products, not for
RequestToPay, and its callback page names no allowlist. What MTN does document
is that the callback host must be on the domain registered with the API user.
Treat the allowlist as an unverified reason for a separate host.

**Gateway API** (`route.enabled: true`) renders `HTTPRoute`s instead of
`Ingress`es, for a cluster running a Gateway rather than ingress-nginx. It is an
**alternative**, not a migration — enabling one does not disable the other, and
a cluster that turns on both gets two controllers answering for the same
hostname. One object, three rules. Rendering is gated on
`.Capabilities.APIVersions.Has`, and `helm-check` asserts that gate in both
directions.

`route.rateLimitedBy` is a free-text assertion the guard refuses only when
**empty**: "it cannot tell a true sentence from a false one, and neither can
CI." The `ExtensionRef` spelling is no better off — "the chart renders the
reference and never looks for the object it names, so a typo'd `Middleware` name
is an unmetered token endpoint that renders, validates and reports healthy."
