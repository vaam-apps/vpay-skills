# Lockstep bumps

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first.

## Lockstep bumps

Change one of these and the other must move in the **same commit**.

| If you change                                                                                               | You must also change                                                                                                                                                                                       | Enforced by                                 |
| ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `rust-toolchain.toml` `channel`                                                                             | `backends/Dockerfile`'s `FROM rust:<version>-alpine…`                                                                                                                                                      | `verify-toolchain`                          |
| `justfile`'s `cratestack_version`                                                                           | `Cargo.toml`'s `cratestack = { package = "cratestack-pg", version = "=…" }`                                                                                                                                | nothing — read `CLAUDE.md`, then check both |
| `.nvmrc`                                                                                                    | `package.json` `engines.node` (`.npmrc` sets `engine-strict=true`)                                                                                                                                         | `pnpm install --frozen-lockfile` exits 1    |
| add or drop a **test binary**                                                                               | `expected_suites` in `justfile`                                                                                                                                                                            | `verify-ignored`                            |
| add a **migration**                                                                                         | run `just migrations-manifest`                                                                                                                                                                             | `verify-migrations`                         |
| add a migration that **creates a column**                                                                   | an element copy for it in `schemas/privacy-inventory.yaml` (2026-09-18)                                                                                                                                    | `verify-privacy-inventory`                  |
| add a **row/wire/port type holding a payer identifier, rail failure text, rendered API body or credential** | a hand-written redacting `Debug` (composing `vpay_core::privacy`'s `Secret`/`SafeUrl`) **and** a `debug_protections` entry naming its elements (2026-10-09, #273, RFC-0002 PR 3); never `#[derive(Debug)]` | `verify-privacy-inventory`                  |
| add an **internal Cargo dependency pin**                                                                    | an `# x-release-please-version` comment on that line, **and** its file in `release-please-config.json`'s `extra-files` as `{"type": "generic", "path": …}` (2026-09-17)                                    | `verify-versions`                           |
| add a **helm guard**                                                                                        | its name in `helm-check`'s `expected_guards`, its values file in `deploy/helm/vpay/ci/guards/`, and the `fail` in `templates/_validate.tpl`                                                                | `helm-check`                                |
| add a `NotImplemented` token                                                                                | its declaration in `docs/status.md`                                                                                                                                                                        | `verify-status`                             |
| add an SDK method                                                                                           | its row in `docs/sdks/parity.md`                                                                                                                                                                           | `verify-sdk-parity`                         |
| `flutter-toolchain.toml`'s pin                                                                              | nothing — no `verify-*` gate reads it, unlike `rust-toolchain.toml`'s `verify-toolchain`. Its `channel` field is `[user-branch]`, not a clean channel pin, by the file's own admission                     | nothing                                     |

A `cratestack_version` bump (the lockstep row above) is more than the two pins:
also `vpay-db`'s `cratestack-codec-json`, both `install-cratestack-cli` steps in
`ci.yml` (pinned to the tag's commit), and the twelve `cratestack-*` entries in
`Cargo.lock` (`cargo update -p cratestack-pg --precise <version>`), plus,
since 2026-10-26, the two direct workspace pins `cratestack-cose` and
`cratestack-core` (VP-2). It is `0.16.0` since 2026-10-26 (vaam-apps/vpay#376),
with `features = ["postgres", "envelope", "cose", "mcp"]` (`envelope` and `cose`
from #376, `mcp` from #377 for the merchant MCP endpoint); it was `0.15.0` from
2026-09-29 (vaam-apps/vpay#259), and `0.12.0` before that. _(This said `0.15.0`
until 2026-10-27.)_

`verify-toolchain` exists because the drift was measured: with `channel` moved
to 1.98.0 and the Dockerfile left on 1.95.0, the whole of `just ci` was green.
CI reads the channel out of `rust-toolchain.toml` with an **anchored `sed`** in
five jobs, so reformatting that line breaks CI.
