# Docker and the compose stacks

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [recipes.md](recipes.md).

## Docker and the compose stacks

The three compose files **layer**. `demo_compose` is
`-f compose.yml -f compose.e2e.yml -f compose.demo.yml`.

### `compose.yml` — the base (`just up` / `just down`)

| Service           | Image                     | Host port |
| ----------------- | ------------------------- | --------- |
| `postgres`        | `postgres:16-alpine`      | `5432`    |
| `wiremock-mtn`    | `wiremock/wiremock:3.9.2` | `8081`    |
| `wiremock-orange` | `wiremock/wiremock:3.9.2` | `8082`    |

Credentials are `vpay`/`vpay`/`vpay`. The WireMock stubs mount
`backends/tests/conformance/wiremock/{mtn,orange}` read-only.

**The stub rail is a separate process, on purpose** (ADR-0006). WireMock is a
_host_ the app reaches over HTTP through configuration — the same mechanism as
production. Nothing in the application knows it is talking to a stub, and
`verify-no-mocks` keeps it that way. Do not "simplify" this into an in-process
mock adapter.

Their healthcheck is `curl /__admin/health` rather than a TCP probe, because a
TCP probe cannot distinguish "the JVM bound the port" from "the stub tree has
loaded".

### `compose.e2e.yml` — the full stack

Adds, on top of the base:

| Service            | Host port | Note                                             |
| ------------------ | --------- | ------------------------------------------------ |
| `vpay-server`      | `8080`    | `backends/Dockerfile`                            |
| `vpay-worker`      | —         | same image, `command: ["worker"]`                |
| `wiremock-webhook` | `8083`    | the receiver; `/__admin/requests` is the journal |
| `dashboard`        | `3000`    | `frontends/Dockerfile`                           |
| `vpay-checkout`    | `3080`    | vpay's own payer page                            |
| `vpay-shop`        | `3001`    | `examples/shop`                                  |

It also mounts `deploy/dev/postgres-init/10-shop-database.sql` into
`/docker-entrypoint-initdb.d`. **Postgres runs init scripts exactly once, on an
empty data directory** — so a `pgdata` volume from before this file existed has
no `shop` database and `vpay-shop` dies in `zen migrate deploy`. The fix is
`docker compose ... down -v` (which is what `just demo-down` runs).

`vpay-server` carries **no healthcheck** and cannot: its runtime image is `FROM
scratch` (ADR-0004) — no shell, no curl, and the only executable in it is
`/vpay-server`. See [ci.md](ci.md) for how readiness is observed instead.

### `compose.demo.yml` — one registered merchant

Layers on the e2e stack and changes exactly two things per service: the profile
(`VPAY_PROFILE: demo`) and one read-only bind mount of the generated
`application-demo.yml` into `/config/`. It binds everything to `127.0.0.1` and
parameterises every port; `postgres` and `wiremock-mtn` get `ports: !reset []`
and are not exposed at all.

Ports (`just --evaluate`, all overridable):

| Variable              | Default                                                |
| --------------------- | ------------------------------------------------------ |
| `demo_port`           | 8080                                                   |
| `demo_receiver_port`  | 8083                                                   |
| `demo_orange_port`    | 8082                                                   |
| `demo_checkout_port`  | 3080                                                   |
| `demo_shop_port`      | 3001                                                   |
| `demo_dashboard_port` | 3000                                                   |
| `demo_fixture_port`   | 4180 (and 4181 for the frame fixture) — host-side only |

`demo_project` is `vpay-demo`. `demo_services` is the nine-service set;
`compat_services` is the six-service set without the web apps.

### Three demo-stack traps

**A missing overlay is not an error.** `Config::load_with_env` merges the
profile overlay only `if overlay_path.is_file()`, so a stack brought up with
`VPAY_PROFILE: demo` and no `application-demo.yml` boots happily on the base
file alone — with a placeholder modulus as the entire merchant registry, an
`invalid_client` at the first token request, and no hint as to why. That is
what makes `just gen-demo-keys` load-bearing rather than convenient, and why
`just demo` runs it first.

**The overlay replaces `merchant_clients` wholesale.** figment deep-merges maps
but a _list_ in an overlay replaces the base list entirely, so while the demo
stack is up the base file's `acme-cameroon` is gone. That is correct — nobody
holds its private key — but it means you cannot authenticate as it against a
demo stack. Everything the overlay does not mention (`providers`,
`currencies`, `deployment.public_base_url`) still comes from the base file.
_(This list also named `dashboard_client` until 2026-10-30. The base file has
written none since vpay#383, and since vpay#394 the generated overlay writes
its own, with `staff_auth`.)_

~~**`just demo-staff` creates a member and no credential** (since 2026-10-27,
vaam-apps/vpay#383). It runs `vpay-server staff add` in a one-shot container
and writes the member's `stf_…` id to the demo's id file. The member can read
`/dash/v1` only once a console key is attached with `vpay-server staff pair-key
--staff <id>` or through vaam's pairing, and the demo dashboard application
cannot sign in at all until VP-6b. A second run hits the unique email index
and, if the id file is still there, says so and exits 0.~~ ~~It captured a
one-time password into `.e2e/vpay-demo/staff-password.txt`, and
`dashboard.cy.ts` signed in as this account.~~ That was until 2026-10-27.

**Corrected 2026-10-30 (vaam-apps/vpay#394, VPA-5c): `just demo-staff` writes a
one-time password again.** The generated demo overlay serves `human_login`, so
`vpay-server staff add` creates the member **and** a `must_change` password
credential and prints the password once; the recipe writes it to
`demo_staff_password_file` (`.e2e/<demo_project>/staff-password.txt`, mode
0600, git-ignored) and no `staff-id.txt` any more. **If `staff add` prints an
`stf_…` id instead, the recipe fails** on purpose: the overlay predates VPA-5c
and does not serve `human_login`; `just demo-down`, delete
`.e2e/application-demo.yml`, `just gen-demo-keys`, start again. A second run
hits `staff_members_email_key` and exits 0 only if the password file is still
there; any other failure is a `FAIL`, because the password cannot be
recovered. `dashboard-human-login.cy.ts` signs in as this account. A paired
console key (`vpay-server staff pair-key`) is still the other way in.

### The demo recipes

| Recipe                                                | Does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `just demo`                                           | `demo-up` + `demo-walk`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `just demo-up`                                        | `gen-demo-keys`, then `up -d --build --wait`, then polls `/healthz` for 120 s                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `just demo-walk`                                      | `cargo run -q -p merchant-demo` against the running stack, then prints every useful URL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `just demo-status`                                    | `docker compose ... ps` plus every `vpay`-named container on the machine                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `just demo-down`                                      | `down -v` — containers **and volumes**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `just demo-shop` / `demo-checkout` / `demo-dashboard` | echo the URL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `just gen-demo-keys`                                  | `cargo xtask gen-signing-key` for `demo-merchant` and `shop-merchant`, extracts the public JWKs, writes the overlay. Idempotent. **Since 2026-10-30 (vpay#394)** the overlay sets `auth.methods: [keypair, hmac_webhooks, human_login]` and writes `dashboard_client` and `staff_auth`, whose pepper and TOTP key are generated per checkout into `.e2e/staff-auth.env` (mode 0600, git-ignored, `env_file` of `compose.e2e.yml`); the overlay and that file regenerate together, because a password hashed under one pepper never verifies under another. **Since vpay#404 (2026-11-17)** `demo-merchant` is registered with `account_holders:read` beside `payments:write`, and an existing overlay lacking it is **regenerated** (`demo_scopes_present`) — so the first `demo-up` after that change mints new demo keys |
| `just gen-e2e-signing-key`                            | `openssl genpkey` RSA 3072 PKCS#8 → `.e2e/oauth-signing-key.pem`. Idempotent                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

When `/healthz` does not answer, `demo-up` dumps `ps` and the last 80 log
lines, and reminds you that **exit 78 in that log means a config or CLI
prerequisite is missing**.

## Environment files

`.env.example` → `.env`. Every `${VAR}` placeholder in `config/application.yml`
must resolve: **an unresolved placeholder is exit 78 at boot, never an empty
string.**

Required: `VPAY_CONFIG` (neither long-running mode starts without a validated
config file), `VPAY_BIND`, `VPAY_OBSERVABILITY_BIND` (the `/livez` + `/metrics`
listener — **never the same port as `VPAY_BIND`**, because `/metrics` must not
be reachable from whatever fronts 8080), `VPAY_OAUTH_SIGNING_KEY_FILE` (RS256
PKCS#8 PEM), the five rail credentials (`MTN_SUBSCRIPTION_KEY`, `MTN_API_USER`,
`MTN_API_KEY`, `ORANGE_CLIENT_ID`, `ORANGE_CLIENT_SECRET`, plus
`ORANGE_MERCHANT_KEY`), and `MERCHANT_WEBHOOK_SECRET`.

Two extra rules apply to `MERCHANT_WEBHOOK_SECRET` under `livemode: true`,
because whoever holds it can forge a `payment_intent.succeeded` the merchant's
handler will believe: it must stay a `${VAR}` and never a literal
(`ConfigError::LiteralSecret`, checked against the file's **text** before
placeholders resolve), and it must be at least 32 bytes
(`ConfigError::WeakWebhookSecret`, checked against the **resolved** value — so
a correctly written `${VAR}` holding `a` is still a refusal to boot).

The CLI is **one binary** since issue #77 (2026-09-07): no subcommand serves
the API, `worker` runs the job loop, `staff add` creates a dashboard account,
and — since 2026-10-22 (RFC-0013) — `callbacks ensure [--check]` runs one
callback-registration pass in the foreground and prints one line per rail,
`{rail} {register} {state} {detail}`, exiting non-zero when a rail is
`missing`, `locked` or `failed`. It needs `--database-url` (the pass takes an
advisory lock) and writes to the provider unless `--check` or the rail's
`callbacks.register` says otherwise. Unset, that setting is the adapter's
default, which is `off` on `notchpay` since 2026-10-23: there the command
prints `notchpay off off -`, asks nothing and exits `0`.
Anything you read describing `vpay-worker-bin` as a separate binary is stale.

`.env.live.example` → `.env.live` (git-ignored) is for the `live` profile test
against MTN's real sandbox: the three MTN values, ~~`VPAY_STAFF_PEPPER` and
`VPAY_STAFF_TOTP_KEY` (both base64url),~~ _(removed from the file by vpay#383 on
2026-10-27 and not put back by VPA-3–5c as of `10f42747`)_ and the **public** JWK halves
`LIVE_MERCHANT_JWK_KID` / `LIVE_MERCHANT_JWK_N`. Source it with
`set -a; . ./.env.live; set +a`. Walkthrough:
`docs/runbooks/live-sandbox-test.md`.
