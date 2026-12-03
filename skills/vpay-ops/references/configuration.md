# Configuration: the CLI layer, the YAML, and what refuses to boot

_Verified against vpay `10f42747` (2026-10-30) for the `human_login` row of "`auth:`" and the refusals list under it; against `3bcf0763` (2026-10-28, after vpay#384 and #386) for the rest of "`auth:`", the `cose_keys` row and the first signing-key paragraph; against `f885170c` (2026-10-27) for the second signing-key paragraph under "The signing key is a file"; against `87166eaf` (2026-10-09) for step 7 of "The boot sequence", and against `a33aac61` (2026-09-29) for "The ten environment variables"; the Notch Pay sentences under `callbacks.register` were read against `82a68f4e` (2026-10-23) plus the pull request that adds the 2026-10-23 Notch Pay sandbox verification page, restamped with its merge, and its default per rail against `9499f09d` plus the pull request that adds `docs/status/verification/2026-10-23-notchpay-defaults-and-wrong-network.md`, restamped with its merge; those sentences were re-read against `4df5e0d2` (2026-10-24), the merge of vaam-apps/vpay#364, for what Notch Pay's first delivered webhooks changed; the routing block's last sentence was re-read against `08fb2566` (2026-10-24, vaam-apps/vpay#365); the rest of this page was last read at `d3a8810b` (2026-09-16). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

ADR-0003. Flow doc `docs/flows/configuration.md`; crate reference
`docs/reference/vpay-config.md`.

## The CLI / env layer

Both serving modes parse one `clap` CLI (`vpay_config::cli`) where every option
auto-resolves from an environment variable, **with an explicit flag beating its
env var**. The modes share one `CommonArgs` via `#[command(flatten)]`, "so they
cannot drift on a flag's name, env var, or default."

| Flag                                      | Env var                       | Default        |
| ----------------------------------------- | ----------------------------- | -------------- |
| `--bind` _(serve only)_                   | `VPAY_BIND`                   | `0.0.0.0:8080` |
| `--database-url`                          | `DATABASE_URL`                | none           |
| `--profile`                               | `VPAY_PROFILE`                | `sandbox`      |
| `--config`                                | `VPAY_CONFIG`                 | none           |
| `--observability-bind`                    | `VPAY_OBSERVABILITY_BIND`     | `0.0.0.0:9090` |
| `--oauth-signing-key-file` _(serve only)_ | `VPAY_OAUTH_SIGNING_KEY_FILE` | none           |
| `--log-filter`                            | `RUST_LOG`                    | `info`         |
| `--log-format` (`json`\|`text`)           | `VPAY_LOG_FORMAT`             | `json`         |
| `--shutdown-grace-seconds`                | `VPAY_SHUTDOWN_GRACE_SECONDS` | `25`           |
| `--worker-concurrency` _(worker only)_    | `VPAY_WORKER_CONCURRENCY`     | `4`            |

`--version` reports the workspace version. **Run `--help` on the binary** if
this table and the binary ever disagree — the flow doc says so of itself.

**There is no env var for the issuer.** It is `deployment.public_base_url` in
the YAML (`vpay_api::op::issuer_for` → `{public_base_url}/v1/oauth`).
`--public-base-url` was accepted, parsed and read by nothing, and was **removed**
2026-09-03 rather than wired. Passing the flag now fails at parse time;
**setting `VPAY_PUBLIC_BASE_URL` does not fail and does nothing** — clap reads
an env var only for a flag it declares.

### The signing key is a file, deliberately

`--oauth-signing-key-file` names the RS256 private key (PKCS#8 PEM) the merchant
OP signs access tokens with: `/v1` and `/mcp/v1` tokens, where `auth.methods`
permits `machine_tokens` (below). _(From vaam-apps/vpay#380 on 2026-10-26 until
vpay#384 on 2026-10-27 they were for `/mcp/v1` only, and this sentence said so.)_

**Two more key files since 2026-10-26 (vpay#380):** `--envelope-signing-key-file`
and `--envelope-signing-key-next-file` (`VPAY_ENVELOPE_SIGNING_KEY_FILE`,
`..._NEXT_FILE`). Each holds a 32-byte Ed25519 seed, unpadded base64url, and
they are vpay's `current` and `next` response keys for the signed `/v1`
transport (and, since #383, for `/dash/v1` and `/svc/v1`). They are serve-only.
`serve` exits 78 if either file is missing or malformed, or if the two are
identical. `cargo xtask gen-envelope-key --out <dir> --name <stem>` writes a
throwaway pair; compose uses `just gen-envelope-keys`. The Helm chart reads
them from a Secret (`envelopeKeys.existingSecret`). Rotation order, which is
not optional: vpay `docs/flows/signed-transport.md` § Rotation. It is **serve-only**: the worker issues no
tokens, "so mounting the Secret into it would widen its blast radius for no
capability", and `the_worker_is_not_handed_the_signing_key` pins that.

It is a **file, never an env value**, "because that is how a Kubernetes Secret
reaches a pod". Generate one offline:

```bash
cargo xtask gen-signing-key --out ./secrets   # writes oauth-signing-key.pem
```

The _path_ is deliberately visible in `Debug` output
(`the_signing_key_path_stays_visible_in_debug_output`) — "a path is not a
secret, and 'which file did it try' is the first thing an operator needs" —
while the file's contents never enter the CLI types at all. Nothing prints,
logs or stores the private key.

`--shutdown-grace-seconds` is honoured by `serve` only: it races the in-flight
drain against a clock of that length via `serve_with_bounded_drain` and exits
non-zero if the clock wins. The worker accepts and logs it and does nothing with
it. **Neither mode's handling of the _timeout_ case is covered by a test.**

## The boot sequence, cheapest hard failure first

1. Install SIGINT/SIGTERM handlers and the rustls crypto provider.
2. Load and validate the YAML. Missing or invalid → **78**, before any network
   round trip.
   2b. Link the adapters this binary was built with and **join the YAML's rails
   against them** (`adapters_by_code` + `vpay_api::v1::boot::boot_seeds`). A
   configured rail with no linked adapter is
   `ConfigError::ProviderWithoutAdapter` → **78**, still before any network
   round trip.
3. Load the RS256 signing key and derive the issuer from
   `deployment.public_base_url`, "so the key stamps the same `iss` the OP
   advertises". A missing flag, a missing file, a non-RSA file, or a key under
   2048 bits each → **78**, **before the database connection** — which is why
   all three are covered by subprocess tests that need no Docker. "A server that
   cannot sign can mint no merchant token; it would bind a port, answer
   `/healthz` with a cheerful 200, and refuse every real request."
4. Connect to Postgres and run migrations. Unreachable → **69**.
5. Reconcile `currencies` and `providers` (`vpay_db::ConfigReconcile::reconcile`,
   one transaction, advisory-locked). Fatal.
6. Announce the key as active in `oauth_signing_keys`
   (`ensure_active_signing_key`, advisory-locked). Fatal: "a process whose key
   is not published mints tokens nothing can verify."
7. ~~Sweep expired client-assertion `jti`s and expired `idempotency_keys` once —
   both non-fatal boot-time stopgaps, "because there is no worker job loop to
   schedule either properly". The worker sweeps nothing.~~ **Corrected
   2026-10-09: there is no step 7.** Both boot sweeps were removed in Step 4
   (2026-09-03) and the worker's hourly `sweep_expired` job runs them (the `jti`
   delete keeps a spent row five minutes past `exp`, ADR-0028; see
   `vpay-reconciler`). `vpay-server` sweeps nothing at boot, `vpay-server worker`
   sweeps on its schedule, and a failing sweep is a failed job, not a refusal to
   boot. The numbering below is kept so that a citation of a later step by number
   still resolves. vpay's own `docs/flows/configuration.md` still lists the boot
   sweep as step 7 at `87166eaf`; trust the code.
8. Bind the listener, **then** build the token validator — it needs the port
   actually bound (`--bind 127.0.0.1:0` is a real configuration) and validates
   over loopback against this process's own `/v1/oauth/jwks.json`.
9. Serve.

**Configuration is the authority; the tables are the mirror.** A rail present in
the seed is upserted; a rail **absent** from it is set `enabled = false` rather
than deleted, "because a rail that has ever taken money must stay nameable
forever."

Capabilities come from the **adapter** (`flow`, `supports_refunds`,
`supports_partial_refunds`, `delivers_callbacks`, `requires_ip_allowlist`); the
`enabled` flag comes from the YAML. `providers.display_name` is **derived** from
the code (`mtn_momo` → `Mtn Momo`) rather than configured, because the port has
no `display_name()` — "a placeholder that is honest about being one".

## `ProviderHost`

See [configuration-providerhost.md](configuration-providerhost.md).

## Rules that refuse to boot

See [configuration-providerhost.md](configuration-providerhost.md).

## `auth:` — which ways in a deployment permits (since 2026-10-27)

See [configuration-auth-which-ways-in.md](configuration-auth-which-ways-in.md).

## `privacy:` and the `account_holders:read` scope (issue #56, vpay#404, 2026-11-17)

See [configuration-auth-which-ways-in.md](configuration-auth-which-ways-in.md).

## `routing:` — static weights for the router (since 2026-10-23)

See [configuration-auth-which-ways-in.md](configuration-auth-which-ways-in.md).

## The ten environment variables

See [configuration-auth-which-ways-in.md](configuration-auth-which-ways-in.md).

## The checkout page reads its own two files, and they are not these

See [configuration-auth-which-ways-in.md](configuration-auth-which-ways-in.md).

## Config changes and in-flight payments

See [configuration-auth-which-ways-in.md](configuration-auth-which-ways-in.md).
