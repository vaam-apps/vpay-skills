# Merchant authentication

Part of the `vpay-merchant-api` skill: read [SKILL.md](../SKILL.md) first.

## Authentication: a signed message, a bearer token where the deployment permits one, never an API key

**Since 2026-10-26 (vaam-apps/vpay#380, VP-3/VP-5/VP-7, ADR-0035), every `/v1`
request is a COSE_Sign1 message** signed by an Ed25519 key registered in
`merchant_clients[].cose_keys`, and every answer is a COSE_Sign1 message signed
by one of vpay's two response keys (`VPAY_ENVELOPE_SIGNING_KEY_FILE`,
`..._NEXT_FILE`), which every client pins. It is cratestack's `EnvelopeLayer`,
mounted on the `/v1` router before it is nested, in mode `Required`. The
signature binds the audience (`deployment.public_base_url`), method, route
template, path parameters, canonical query, the operation's contract digest
(`vpay-wire`'s table of 37), the payload type and the `Idempotency-Key`. A GET
has a body: the message. Mechanism, key rotation and the replay cache
(`envelope_nonces`, migration `0055`): vpay `docs/flows/signed-transport.md`.

- ~~**There is no bearer token on `/v1` at all.** `Authorization` is not read;
  a token of any audience is the same coarse `401` as no signature.~~
  **Corrected 2026-10-27:** that holds only where `auth.methods` leaves out
  `machine_tokens` (vaam's `[keypair]`), and even there `Authorization` is now
  read: on a signed request it is the `400` in the `auth.methods` section below. Without a token, `curl`
  cannot make a request — `sdks/nodejs/scripts/vpay-call.mjs` makes one signed
  call from a shell.
- **For a signed request, every refusal before the handler is one coarse,
  unsigned `401`, identical bytes for every cause** (unknown key, disabled client, bad signature, wrong
  audience, a clock more than 300 s off, a replay). It is no longer the Stripe
  envelope: it is `{"code": "UNAUTHORIZED", …}`. Errors **after** the layer
  (validation, `403`, `404`, `409`) are still the Stripe-shaped envelope,
  sealed. Diagnose a `401` from the table in `signed-transport.md` § "What a
  refusal looks like", because the response will not tell you.
- The SDKs map an unsigned answer to `Error::Unsigned` /
  `VpayUnsignedResponseError` and one that fails the pinned keys to
  `Error::Unverified` / `VpayUnverifiedResponseError` (see `vpay-sdks`).

_(Until 2026-10-27 this section said `/v1` takes `Authorization: Bearer
<access_token>` minted at `/v1/oauth/token` by `client_credentials` +
`private_key_jwt` (ADR-0010). That stopped being true on 2026-10-26. The OP
still exists — see "The OP" below. It became true again on 2026-10-27, as a
deployment option, by ADR-0037.)_

**Do not reach for an API key.** `backends/migrations/0008_create-merchant-api-keys.sql`
was dropped by `0009_drop-merchant-api-keys.sql`: API keys are a deliberately
deleted design, not a missing feature. Publishable keys (`pk_test_…`) exist,
authorise nothing, and are not secrets — they name a tenant on `/v1/browser`.

The layer is mounted **in front of the whole nest, never per-handler**, and
`vpay_api::envelope::scope` (the step after it) turns the verified signer into
the merchant, its tenant and its YAML scopes. That is what makes it impossible
to add a `/v1` handler without authentication; the failure mode of a
per-handler check is a handler that simply has none. The scope step only sees
the method, which is why scopes are per-method. _(`require_merchant_token`,
which this paragraph named until 2026-10-27, was deleted by vpay#380.)_

It puts a `MerchantScope` on the request (`MerchantScope::for_signed`).
**`MerchantScope` has a private field and no public constructor** — a handler
cannot invent a tenant to query by. Its `pub(crate)` constructors are named for
their callers (`for_signed`, `for_payer`, `for_dashboard`, and `for_mcp` for an
MCP tool call). There is no
`merchants` table and so no foreign key that would catch an unscoped query, so
that type is the whole tenancy boundary. Repository methods on this path take a
`merchant_id` and have no unscoped variant.

### `auth.methods` decides whether a token is a second way in (since 2026-10-27)

_vaam-apps/vpay#384 and #386, ADR-0037, which **supersedes ADR-0035 in part**.
Source: vpay `docs/reference/vpay-config.md` § "`auth:`",
`docs/flows/signed-transport.md` § "Both ways, when the deployment permits it",
and the doc comment of `vpay_api::envelope::scope`._

`auth.methods` in the YAML lists `keypair`, `machine_tokens`, `hmac_webhooks`
and `human_login`. **Absent means all four**, so a file written before the key
existed permits a bearer token beside a signature. vaam sets `[keypair]` plus
`hmac_webhooks` (until sealed webhooks, VP-8), so on vaam the rest of this page's
"signed only" statements hold unchanged.

| `keypair` | `machine_tokens`  | `/v1` envelope | `/v1/oauth/token` | An unsigned `/v1` request                         |
| --------- | ----------------- | -------------- | ----------------- | ------------------------------------------------- |
| yes       | no                | `Required`     | `404`             | the layer's coarse `401`                          |
| yes       | yes (the default) | `Optional`     | mounted           | validated as a bearer token                       |
| no        | yes               | `Off`          | mounted           | validated as a bearer token; a COSE body is `415` |

- **One caller, one credential.** A signed request that also carries
  `Authorization` is a sealed `400` on **every** deployment, `[keypair]`
  included. Before ADR-0037 the header was ignored on a signed request.
- **A signature that fails to verify is the `401`, never downgraded** to the
  token path.
- **A token caller** is validated for audience `vpay:v1` and this deployment's
  issuer, its `client_id` resolves to a tenant through the YAML, and it gets
  plain, unsealed JSON with no contract lock (no `426`). Its refusals are the
  Stripe-shaped ones from before VP-3: `401` `missing_bearer_token`, `401`
  `invalid_token` (also for a client in `disabled_clients`, even with a token
  minted before the switch), `503` when the JWKS cannot be read, and `403`
  `forbidden` for a token naming no registered client or lacking the scope.
- **Idempotency does not see the credential.** A retry that switches between a
  signature and a token deduplicates on `(merchant_id, Idempotency-Key)`.
- **The SDKs still only seal.** Their token modes are VPA-6, not built.
- `GET /.well-known/vpay-auth` answers `{"methods": [...]}` unauthenticated:
  what the deployment permits and serves. ~~(`human_login` is permitted by the
  default and served by nothing in this release; VPA-3 restores staff sign-in).~~
  **Corrected 2026-10-30:** VPA-3 landed (vpay#390): `human_login` is listed
  where it is permitted **and** both `staff_auth` and `dashboard_client` are
  written, and then staff password, TOTP, session and authorization-code
  sign-in (and, with `staff_auth.sso`, SSO, vpay#391) are served on `/dash/v1`
  beside the console key. A default deployment without those two blocks still
  serves none of it; vaam's does not permit it. `vpay-dashboard` owns it.
- Every boot refusal the key adds (`NoWayIn`, `McpNeedsMachineTokens`,
  `MerchantNoCredential`, `AuthMethodDisabled`, `NearMissKey`,
  `MisplacedAuthKey` and the rest) is in `vpay-ops`'s configuration reference.

### Merchant Ed25519 keys: what `cose_keys` is (since 2026-10-26)

_vaam-apps/vpay#379 (VP-2), shipped in v0.15.0. Source: vpay
`docs/status/backend.md`, "Merchant Ed25519 keys are registered…", and
`docs/flows/merchant-auth.md` § Status._

- **`merchant_clients[].cose_keys`** takes a merchant's Ed25519 **public**
  keys: unpadded base64url, 43 characters, with an optional `label` of 1–64
  characters. Boot refuses an entry that does not decode to a valid Ed25519
  point (`ConfigError::MalformedCoseKey`), and a thumbprint registered twice,
  across merchants or within one (`ConfigError::DuplicateCoseKey`). **An empty
  list is legal**, and `config/application.yml` leaves it empty.
- **`vpay_api::merchant_keys`** builds a `MerchantKeyRegistry` and a
  `MerchantKeyResolver`, cratestack-cose's `CoseVerifierResolver` for Ed25519.
  It maps a key to its merchant, tenant and YAML scopes. A `disabled_clients`
  row resolves to nothing, and a failed kill-switch lookup is a `500`, never a
  key and never a miss.
- **`vpay-wire`** (`backends/crates/vpay-wire`) holds `V1_OPERATIONS` and
  `V1_CONTRACTS`, one digest per `/v1` `(method, path)`. The digest is the
  operation's identity, not its body's shape: adding a field to a form body
  does not move it. `vpay_api::v1::contracts` tests the table against
  `V1_ROUTES` in both directions.

~~**None of it is on a request path.** `/v1` still takes the bearer token
above, and `jwks` is still required. … **Do not tell a merchant to sign
requests with these keys, and do not describe the signed transport as built.**
That is VP-3 onward, and none of it is in v0.15.0. ADR-0010 is not
superseded.~~ **Corrected 2026-10-27:** that was true of v0.15.0 (VP-2,
vaam-apps/vpay#379) and stopped being true one PR later. Since vpay#380
(2026-10-26) the resolver above is what the `EnvelopeLayer` verifies every
`/v1` request against, the server signing keys and `envelope_nonces` exist,
and both SDKs sign. ~~**An empty `cose_keys` now means the merchant cannot call
`/v1` at all.** `jwks` is still required in a registration and still read, but
only by the OP (below), until VP-4.~~ **Corrected 2026-10-27 (ADR-0037):** an
empty `cose_keys` means the merchant cannot **sign**. It can still call `/v1`
with a token if it has a `jwks` and the deployment permits `machine_tokens`.
Every registration needs one of the two (`MerchantNoCredential`). `jwks` is no
longer required on its own: with `grant_types` and `allowed_audiences` it is the
OAuth half, required together only for a merchant that has a `jwks` while
`machine_tokens` is permitted, and refused outright when it is not.

### The OP: `/v1` tokens where permitted, the only source of `/mcp/v1` tokens, and two limitations nobody has decided

**The OP is `/v1/oauth/token`, `client_credentials` + `private_key_jwt`
(ADR-0010).** Since ADR-0037 (2026-10-27) it is mounted on the business surface
**iff `auth.methods` permits `machine_tokens`** (otherwise an honest `404`), and
`/v1` reads the `vpay:v1` tokens it mints again. It is the only way to get a
token for the MCP endpoint, which is why `mcp` refuses to boot without
`machine_tokens` (`McpNeedsMachineTokens`). _(From 2026-10-26 until vpay#384 on
2026-10-27 this section said it applied to `/mcp/v1` tokens only and that
nothing on `/v1` read what it mints. That was true for that one day.)_
**VP-4 plans to retire it, and nothing replaces it for `/mcp/v1` yet** —
ADR-0033's "Left to the maintainer" item 4. Do not delete the OP, or its
`jwks` and `oauth_client_assertion_jtis`, without that decision.

_Added 2026-09-29, from `docs/flows/merchant-auth/verification-and-limits.md`;
nothing here was re-run. "`/v1` route" below was history from 2026-10-26 and is
true again for a token caller since 2026-10-27._

- **Failures and where they surface**: a wrong private key, an unregistered
  `kid` or a mistyped `client_id` is `401`/`400` `invalid_client` from the token
  endpoint (the SDK returns an authentication error and does not retry); a
  merchant in `disabled_clients` is refused at the token endpoint or on a `/v1`
  route with `401` (one re-auth attempt, then the error); an assertion `exp`
  more than 300 s out is refused by the OP (the SDKs refuse to be configured
  that way); **clock skew beyond 60 s** is `invalid_client`, and the message
  names the failed check only as far as the OP does; a token endpoint at a
  different path than the SDK default is a `404` `unknown_route` envelope, fixed
  by the SDK's `issuer`/`token_endpoint` setting; and a rolling deploy can answer
  `invalid_client` from one replica and success from another (ADR-0010's
  window), left to the merchant's retry policy.
- **The `jti` replay namespace is global, not per merchant.**
  `oauth_client_assertion_jtis.jti` is the primary key on its own, and
  `authkestra_op`'s `record_jti` is given no `client_id` to scope by. A merchant
  whose library used a counter or a timestamp as `jti` could collide with, and
  deliberately pre-spend, another merchant's values. **Onboarding requirement
  until that changes: `jti` MUST be a UUID v4** (both vpay SDKs do this).
  Scoping the key to `(client_id, jti)` needs a migration and an upstream seam
  or a per-client store; that decision is the maintainer's and is open.
  (Checked at `a33aac61`: the primary key is still `jti` alone.)
- **A spent `jti` is kept five minutes past its `exp`, because the validator
  accepts the assertion for 61 s after it** (ADR-0028, vaam-apps/vpay#271,
  2026-10-09). Single use is only as good as the row: `authkestra-op` (`=0.13.1` since 2026-10-26, unchanged here from 0.7.1) leaves
  `jsonwebtoken`'s 60 s leeway at its default, on a whole-second `now`, so an
  assertion verifies until `exp + 61 s`. The worker's hourly sweep used to delete
  rows at `expires_at < now()`, and a sweep landing in those 61 s let a captured,
  already-spent assertion be replayed **once** for a second access token (about
  1.7 % per assertion at zero clock skew, silent). Now the sweep deletes
  `expires_at < now() - retain_after_exp`, computed by Postgres, and the worker
  passes `vpay_worker::CLIENT_ASSERTION_JTI_RETENTION` (5 minutes: 60 s + 1 s +
  about 239 s of skew budget). `expires_at` still stores the client's raw `exp`.
  Two things an agent will trip on: **a test refuses an assertion older than the
  horizon** (`an_assertion_older_than_the_sweep_horizon_is_refused_by_the_validator`),
  so bumping `authkestra-op` or `jsonwebtoken` past a wider leeway fails CI until the
  constant grows; and **what is not covered** is a database clock more than about
  four minutes ahead of an API replica's, which nothing checks. Nothing a merchant
  sends or receives changed. Mechanism and the sweep itself: `vpay-reconciler`.
  _(Until 2026-10-09 the doc comment on vpay's `delete_expired_client_assertion_jtis`
  said an assertion past its `exp` "is refused by `verify_client_assertion` before
  any store is consulted" and that the worker's job loop "does not exist yet". Both
  were wrong, the second since 2026-09-03.)_
- **No rate limit in front of `/v1/oauth/token` or `/v1`.** A known `client_id`
  (they are public) costs one `disabled_clients` `SELECT` per token request
  before any signature check, and ADR-0009 leaves `/token` rate limiting to the
  ingress. Confirm the ingress does it before relying on that; nothing in the
  repository enforces it. (The _dashboard's_ staff sign-in does have a limiter —
  that is `vpay-dashboard`. _2026-10-30: it exists only where `human_login` is
  served; it was deleted with the sign-in on 2026-10-27 and restored by vpay#390,
  `vpay-api/src/staff/rate_limit.rs`._)
- **Verifying a webhook** (the same page): `Vpay-Signature: t=<unix>,v1=<hex>`,
  several `v1=` allowed during a secret rotation, HMAC-SHA256 over the literal
  bytes `"<t>.<raw body>"`, constant-time compare, a 300 s default tolerance,
  and parse the body only afterwards. The verifier does **not** dedupe by
  `event.id`. `vpay-webhooks` is the owner of the scheme.
