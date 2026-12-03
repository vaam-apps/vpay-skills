# Configuration

Part of the `vpay-dashboard` skill: read [SKILL.md](../SKILL.md) first. It continues [console-keys.md](console-keys.md).

## Configuration

```yaml
dashboard:
  merchant_id: acme-cameroon-tenant # must be a merchant_clients entry

service_clients:
  - client_id: vaam
    capabilities: [console_pairing] # a closed set; today only this
    cose_keys:
      - public_key: 11qYAYKxCrfVS_7TyWQHOg7hcvPapiMlrwIaaPcHURo # Ed25519, unpadded base64url
        label: vaam-2026-10
```

- **No `dashboard:` means no console**: `/dash/v1`, its procedure transport
  and `/svc/v1` are all the honest `404`, and every `vpay-server` mode still
  boots (owner ruling R4). The base `config/application.yml` carries neither
  block. **Corrected 2026-10-30 (vpay#390):** unless `human_login` is served,
  which mounts `/dash/v1` on its own (tenant `dashboard_client.merchant_id`);
  `/svc/v1` still needs `dashboard:`, since there is nothing to pair into.
- **A capability is a field of this file and nothing else.** No route,
  database row or environment variable can grant one, so granting
  `console_pairing` is a reviewed configuration change, like adding a
  merchant. `SVC_ROUTES` names the capability each route needs, the scope
  step (`vpay_api::envelope::service`) enforces that row, and the handler
  demands a `PairingAuthority`, a type only that step can construct. A new
  `/svc/v1` route without a capability row fails the scope step's own check.
- A service is switched off with the merchants' kill switch,
  `disabled_clients`, effective on its next request
  (`a_disabled_service_is_refused_on_its_next_request`).
- `/svc/v1` is on the **business** surface (`deployment.surfaces` containing
  `business`), not the management tier that serves `/dash/v1`: vaam dials the
  one in-cluster origin it already knows, the `-server` Service (ADR-0036
  decision 11). A `surfaces: [management]` process answers `404` on
  `/svc/v1`. With `networkPolicy.enabled`, list the caller in
  `networkPolicy.serviceIngress.peers`. No HTTPRoute or Ingress publishes
  `/svc/v1`.

### Upgrading a configuration from before `f885170c`

**Corrected 2026-10-30 (vpay#390):** what follows is true only of a release cut
**between VP-6a and VPA-3**. From VPA-3 on, `staff_auth` and `dashboard_client`
are accepted again as `human_login`'s two blocks: write both to serve the
sign-in, or neither. `RetiredKey`, `RETIRED_KEYS` and `reject_retired_keys` are
deleted (review round, 2026-10-30). The refusals now are
`AuthMethodNotConfigured` (half a sign-in) and `AuthMethodDisabled` (a block
the explicit `auth.methods` does not permit, as on vaam). The paragraph below
is kept as written.

~~**`dashboard_client` and `staff_auth` are refused at boot, even as a null.**~~
`dashboard_client: ~` is refused exactly as a populated block is: naming the
key is the refusal. The process exits `78` with `ConfigError::RetiredKey`,
whose message says what to delete and what to add instead
(`RETIRED_KEYS`, `reject_retired_keys` in `vpay-config/src/config.rs`). It is
a hard cutover by design. **Do not soften it into a warning or a silently
ignored key**: a key the binary dropped without a word would leave an operator
believing a sign-in exists that does not.

_Docs↔code disagreement, 2026-10-27: `docs/reference/vpay-config.md` says a
file carrying either key "fails to load (`deny_unknown_fields`)". The code's
own comment says `Config` does **not** set `deny_unknown_fields`, which is why
`reject_retired_keys` exists. The code wins._ _(Moot since 2026-10-30: both
the sentence and the function are gone, and `vpay-config.md` now documents the
two keys as `human_login`'s.)_

The rest of the checklist is `docs/flows/dashboard-auth.md` § "Upgrading from
before VP-6a": ~~retire the password pepper, the TOTP key and the SSO client
secret, which nothing reads now; the Helm values `dashboard.clientId`,
`dashboard.redirectUri` and `dashboard.scope` are gone.~~ **Corrected
2026-10-30:** that page now says **keep the pepper and the TOTP key and do not
rotate them** (the only way a stored hash or sealed seed verifies again); the
SSO client secret is `staff_auth.sso`'s again (VPA-4); and the three Helm
values are back with `dashboard.ssoIssuer` (VPA-5c, vpay#394). **The migration
signs everyone out**: `0056` drops `oauth_authorization_codes`,
`staff_sessions` and `staff_sso_attempts` and deletes the `password` and
`totp` rows of `credentials`. The `oidc` link rows stay. `0056` is an applied
migration from the day it merged: do not edit it. **`0058` exists since
2026-10-29 (vpay#388, VPA-2):** it recreates the three tables, empty, and drops
`credentials_password_and_totp_are_retired`, but **restores no credential**.
Keeping passwords takes an export before 0056 and an import after 0058:
`docs/runbooks/deploy-and-rollback.md` § "Keeping staff passwords across 0056
and 0058".

## Where each piece lives

| Piece                                       | Where                                                                                       |
| ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| the table and its 30-day `CHECK`            | `backends/migrations/0056_console-keys.sql`; the prefix index in `0057_…`                   |
| the repository                              | `vpay_db::ConsoleKeys` (`backends/crates/vpay-db/src/console_keys.rs`)                      |
| parsing a key, the proof, pairing, revoking | `vpay_api::console_keys` (`backends/crates/vpay-api/src/console_keys.rs`)                   |
| the key resolver and the tenancy step       | `vpay_api::envelope::console`                                                               |
| `/svc/v1` and the capability check          | `vpay_api::svc` (`SVC_ROUTES`, `PairingAuthority`), `vpay_api::envelope::service`           |
| the operations and their digests            | `backends/crates/vpay-wire`                                                                 |
| the break-glass                             | `vpay-server staff pair-key` / `staff revoke-key` (`backends/apps/vpay-server/src/main.rs`) |

## What this replaced, and what this skill said about it before

Until vaam-apps/vpay#383 merged (2026-10-27), this skill had two reference
pages here, `staff-auth.md` and `sso.md`. **Both were deleted with the code
they described.** What they said, so an agent on an older tree, or reading an
old document, recognises it. **Corrected 2026-10-30:** the code came back
behind `human_login` (vpay#388, #390, #391) and its page is
[human-login.md](human-login.md). Each item below is marked with what is true
at `10f42747`:

- ~~Staff sign in to `/dash/v1` with a password (argon2id, a deployment pepper)
  and an RFC 6238 TOTP code, get a server-side session (30 minutes idle, 12
  hours absolute) and, through the authorization-code grant with PKCE, a
  900-second RS256 bearer token the dashboard re-mints at 80 % of its TTL
  (ADR-0017).~~ **Deleted 2026-10-27:** no password, TOTP code, session,
  authorization code or bearer token exists on `/dash/v1`. The eight routes
  under `/dash/v1/staff/*` and `/dash/v1/oauth/*` are gone. **Restored
  2026-10-30 where `human_login` is served**, with the same bounds, PKCE and
  no refresh token; still absent on vaam.
- ~~Sign-in is rate-limited per email and per source address in Postgres
  (`rate_limit_windows`, `staff_auth.rate_limits`, `staff_auth.trusted_proxies`),
  and every refusal is one `401`.~~ **Deleted 2026-10-27:** the limiter's
  callers went with the sign-in. ~~**`rate_limit_windows` and
  `vpay_db::RateLimits` remain as unused scaffolding with no caller.**~~
  **Restored 2026-10-30:** the sign-in limiter spends from
  `rate_limit_windows` again where `human_login` is served
  (`vpay_api::staff::rate_limit`). That is still not an invitation to wire it
  to `/svc/v1`: a pairing is a signed call from a registered service, and
  rate limiting it is listed as not built.
- ~~Staff can sign in through an OpenID Connect provider (Keycloak) under
  `staff_auth.sso`, with password + TOTP kept as the break-glass (ADR-0030).~~
  **Deleted 2026-10-27 (owner ruling Q1: phone pairing only):** the broker, the
  `staff_sso_attempts` table, `vpay_api::staff::sso`, and
  `staff_sso.rs`/`staff_sso_keycloak.rs` are gone. The break-glass is now
  `staff pair-key`. **Restored 2026-10-30 (VPA-4, vpay#391)** as part of
  `human_login`, all of it, plus `networkPolicy.idpEgress`. Q1 ("phone pairing
  only") is vaam's choice now, not every deployment's (ADR-0037 decision 8).
- ~~`vpay-server staff add` prints a one-time password and the first sign-in
  forces a change.~~ **Changed 2026-10-27:** it creates a member and **no
  credential** and prints the `stf_…` id alone on stdout. **Changed again
  2026-10-30:** where `human_login` is served it prints a one-time password
  (`must_change`) alone on stdout; elsewhere the id, as above.
- `staff_members.last_sign_in_at` still exists and is ~~**never written**
  (2026-10-27)~~ written again by a password or SSO sign-in since 2026-10-30
  (`record_sign_in`), and never by a key. Do not read it as "last seen".

~~The four `staff_sign_in.rs` cases that needed `127.0.0.2`–`127.0.0.35` (and so
`just loopback-aliases` on macOS) were deleted with that file, and vpay's
`CLAUDE.md` dropped its paragraph about them in the same change.~~ **Corrected
2026-10-30:** `staff_sign_in.rs` is back (vpay#390) and binds `127.0.0.2`–`.4`,
`.20` and `.30`+ again, so those cases fail on macOS without aliases. **The
recipe did not come back**: at `10f42747` the justfile has no
`loopback-aliases`, while `support/mod.rs`'s error message still tells you to
run it. Use `sudo ifconfig lo0 alias 127.0.0.N up` per address.
