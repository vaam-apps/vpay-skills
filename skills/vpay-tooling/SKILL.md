---
name: vpay-tooling
description: How to build, test, lint and gate vpay — the just recipes that matter, the eighteen verify gates (seventeen until vpay#397, 2026-11-17) and how contributors trip each one, what just ci actually runs, the toolchain pins that must move in lockstep, the compose stacks and ports, and the CI workflows. Load this before running any command in vpay, before adding a test binary or a migration, before bumping a toolchain pin, and whenever a gate fails and the message is not self-explanatory.
---

# vpay tooling and gates

> **Verified against vpay `9580c2d8` (2026-11-17)** for the SDLC section (after
> vpay#405 merged), and at `c3358352` (2026-11-17, after vpay#397) for the gate
> count and the `verify-adr-numbers` row; the merchant-demo MSISDN sentence was
> re-read at `44b19d69` (2026-11-17), and the rest of this page was last verified
> against `f885170c` (2026-10-27). Version-sensitive claims below
> carry the date they became true — a feature in vpay's `master` may be absent
> from the tree you are editing. On an older or newer vpay, trust the
> repository over this page. See [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md).

`just` is the entry point for everything. `justfile` is ~4700 lines and about
two-thirds comment (2026-09-16) — the recipes are buried in prose. Do not read
it top to bottom; `just --list` counts them for you.

```bash
just --list                 # every recipe, with its last comment line
just --show ci              # one recipe, body and dependencies, authoritative
just --evaluate             # every variable: ports, versions, expected counts
```

## The authority rule — read this first

**The recipe body wins. Over its own comment, over `AGENTS.md`, over
`CLAUDE.md`, over `package.json` prose.** This repository documents itself
exhaustively and the prose drifts faster than anything else in it. Always
confirm with `just --show <recipe>` or `just --evaluate` before you act on a
sentence.

A live example, measured 2026-09-16 on `master`:

| The prose says                                                                   | The recipe does                                  |
| -------------------------------------------------------------------------------- | ------------------------------------------------ |
| the `expected_suites` comment block discusses 42 test binaries in several places | `just --evaluate` says `expected_suites := "48"` |

**Two more sat here until 2026-09-16 and have been fixed** — `audit-web`'s
comment and `AGENTS.md` said it was not in `just ci` and that `just ci` ran
offline, and `audit-web`'s comment and `package.json` said `--audit-level=high`.
Both had been wrong since 2026-09-11, when issue #103 changed the recipe and
nobody re-read the prose around it. They are named here rather than deleted
because they are what this rule was worth: reading the recipe found two false
statements about what CI runs, five days after the change that falsified them.

What is true now: `audit-web` **is** in `just ci`, it runs at
`--audit-level=moderate` so moderates fail, and **`just ci` therefore needs the
network.**

A stale comment is not a bug to fix in passing — these are separate branches'
comments that never got re-read. Treat them as a warning about the next one
you have not found yet.

The inverse habit is also house style here and worth copying: when you correct
a claim, say what it said before and date it. A silent correction tells a later
reader nothing about which sentences have been checked.

## `just ci` — the exact chain

`ci: fmt-check clippy verify test-rust test-doc verify-ignored lint-web
test-web audit-web deny`

In execution order:

1. `cargo fmt --all -- --check`
2. `pnpm exec prettier --check .`
3. `cargo clippy --workspace --all-targets -- -D warnings`
4. `just verify` — the eighteen gates plus the `verify-docs` report
5. `cargo nextest run --workspace`
6. `cargo test --doc --workspace` — a **second runner**; nextest runs no doctests
7. `just verify-ignored` — the suite census
8. `just lint-web` — `pnpm -r typecheck`, then `pnpm -r lint`
9. `pnpm -r test`
10. `just audit-web` — two `pnpm audit` runs, needs the network
11. `cargo deny check`

Step 2 is prettier over the **working tree, not the index**, so an untracked
scratch `.ts`/`.md`/`.json` fails `just ci` in its first seconds. So does a
tree where `pnpm install` has not been run.

`AGENTS.md` requires `just ci` to pass locally before review.

## `just verify` — the eighteen gates

**Eighteen since 2026-11-17** (`verify-adr-numbers`, vaam-apps/vpay#397, issue
#170; the gate's own docs date it 2026-11-16, the day it was written) —
seventeen from 2026-10-27 (`verify-mcp-parity`, vaam-apps/vpay#377,
ADR-0033 D8), sixteen from 2026-10-26 (`verify-security-inventory`, issue
#150, ADR-0034), fifteen from 2026-09-20 (`verify-doc-counts`, PR #233), fourteen
from 2026-09-18 (`verify-privacy-inventory`, PR #187), thirteen from 2026-09-17
(`verify-versions`, PR #201), twelve before that. Sixteen are `cargo xtask`
subcommands; `check-schema` and `verify-ui` are shell in the justfile. The
order is chronological by landing date on purpose, so that "check-schema is
the seventh gate" — which four other files say — stays true when a gate is
added.

| Gate                        | Refuses                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `verify-no-mocks`           | a test double reachable from a shipping binary through non-dev edges of the resolved cargo graph                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `verify-status`             | a `NotImplemented` token not declared in `docs/status.md`, **or** a declaration whose token is gone, **or** (since 2026-09-16) a `<rail>::…` token carried outside that rail's adapter crate — three directions                                                                                                                                                                                                                                                                                                            |
| `verify-errors`             | a `pub` error type in `backends/crates` not implementing `Classify`; `anyhow` outside `backends/apps` (ADR-0011)                                                                                                                                                                                                                                                                                                                                                                                                           |
| `verify-sdk-parity`         | a parity-matrix claim naming a test that does not exist, a gap without a date and owner, or a row/method mismatch in **either** direction (ADR-0015)                                                                                                                                                                                                                                                                                                                                                                       |
| `verify-links`              | a relative link in a tracked `*.md` that does not resolve to a **git-tracked** path                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `verify-npm-scope`          | a publishable SDK package misnamed, unpublishable, or a retired `@vpay/*` name outside the docs allowlist                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `check-schema`              | a missing `cratestack` CLI (**fails, never skips**), a schema with no `datasource`, fewer than 15 model/enum declarations, or (since 2026-10-26) a committed `@vpay/dash-client` that has drifted from the schema — any schema edit, comments included                                                                                                                                                                                                                                                                     |
| `verify-serde`              | a serialisable type under `backends/crates` without `rename_all`, and a **stale exemption row** (ADR-0016 §3)                                                                                                                                                                                                                                                                                                                                                                                                              |
| `verify-repositories`       | anything outside `vpay-db` naming a concrete repository implementation. No exemption mechanism (ADR-0016 §5)                                                                                                                                                                                                                                                                                                                                                                                                               |
| `verify-toolchain`          | `backends/Dockerfile`'s `FROM rust:` disagreeing with `rust-toolchain.toml`                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `verify-ui`                 | eleven numbered greps: palette colours, daisyUI-4 classes, `!important`, `cva` in an app, computed `className`, and more                                                                                                                                                                                                                                                                                                                                                                                                   |
| `verify-migrations`         | a `backends/migrations/*.sql` whose SHA-256 no longer matches `MANIFEST.sha256`                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `verify-versions`           | **13th, 2026-09-17 (#201)** — release-please-owned versions that disagree; an `extra-files` entry with no `x-release-please-version` line; an internal Cargo `version = "…"` pin without one                                                                                                                                                                                                                                                                                                                               |
| `verify-privacy-inventory`  | **14th, 2026-09-18 (#187, issue #144)** — a migrated column with no element in `schemas/privacy-inventory.yaml`, or an inventory copy naming no live column. Both directions. **Since 2026-10-09 (#273, which carried #268; RFC-0002 PR 3) also:** a `debug_protections`-registered type that derives `Debug`, or one no longer declared in its file, or an entry naming an element not in the inventory — the same both-directions rule for the hand-written redacting `Debug` boundary                                   |
| `verify-doc-counts`         | **15th, 2026-09-20 (#233)** — a `<!-- count:KIND ARG… -->`-marked number in a tracked `*.md` that no longer equals what the tree measures, an unknown `KIND`, or no marker found at all                                                                                                                                                                                                                                                                                                                                    |
| `verify-security-inventory` | **16th, 2026-10-26 (issue #150, ADR-0034)** — an unknown key in `schemas/security-inventory.yaml` (every struct has `deny_unknown_fields`); a service, crate, path or cited test that does not exist; a table that a migration does not create **or** a live table in no store; an invented secret `config_keys` path; a published manifest that is private or misnamed; a control with an unknown status; a `gap` control with no `related_gap`; a gap with no tracker or an issue number no document under `docs/` cites |
| `verify-mcp-parity`         | **17th, 2026-10-27 (vaam-apps/vpay#377, ADR-0033 D8)** — a mounted `/v1` route (`V1_ROUTES`) with no row in `docs/api/mcp-parity.md`, two rows for one route, a row naming an unmounted route or a tool `schemas/vpay.cstack` does not declare, a gap with no `YYYY-MM-DD` date or no reason, or a declared `@mcp(tool: …)` no row names. Both directions. It checks the map, **not** that a tool behaves like its route: `mcp_merchant.rs` does that                                                                      |
| `verify-adr-numbers`        | **18th, 2026-11-17 (vaam-apps/vpay#397, issue #170)** — a file in `docs/adr/` not named `NNNN-slug.md` (four digits, a hyphen, a lowercase alphanumeric-and-hyphen slug), two files sharing a leading number (it names every colliding file), or an empty `docs/adr/`. Gaps in the numbering are allowed. Also a step of its own in CI's `self-checks`                                                                                                                                                                     |

`verify-docs` runs last and is **not** a gate — it exits 0 whatever it finds.
That is deliberate: the cheapest way to pass a doc-ratio gate is to delete the
`# Errors` and `# Panics` sections.

Full detail, and how contributors trip each one, in
[references/gates.md](references/gates.md).

## The day-to-day loop

```bash
just fmt                 # cargo fmt --all + prettier --write .
just test-rust           # cargo nextest run --workspace       (needs Docker)
just test-doc            # cargo test --doc --workspace
just test-web            # pnpm -r test
just docs-check          # verify-status + verify-links, offline, seconds
just verify-ui           # the UI greps alone, no build
just ci                  # before you open anything
```

Subsets: `cargo nextest run -p <crate>`, `cargo nextest run -E 'test(name)'`,
`pnpm --filter <pkg> test`. Every recipe inventory detail is in
[references/recipes.md](references/recipes.md).

## What each thing needs

| Need                           | Which commands                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Docker**                     | `just test-rust` and anything running the workspace suite — `vpay-tests-integration`, `vpay-tests-conformance`, `vpay-db`, `vpay-server`, `vpay-testkit` all start real `postgres:16-alpine` / WireMock testcontainers. Also `just up`, `demo-*`, `test-e2e`, `stripe-compat`, `sdk-live`                                                                                                                                               |
| **Network**                    | `just audit-web` (so `just ci`), `docs-check-citations`, `helm-check` (kubeconform fetches schemas), `test-storybook` (≈115 MB Chromium, first run), image builds                                                                                                                                                                                                                                                                       |
| **`gh`, authenticated**        | `just docs-check-citations` only. It **fails** rather than skipping when `gh` is missing                                                                                                                                                                                                                                                                                                                                                |
| **A real Postgres you manage** | nothing. Tests bring their own container; `just up` brings up the dev one on `:5432`                                                                                                                                                                                                                                                                                                                                                    |
| **Extra binaries on PATH**     | `cratestack` (`check-schema`), `helm` + `kubeconform` (`helm-check`), `helm` + `promtool` (`test-alert-rules`), `jq` (`verify-ignored`), `openssl` (`gen-e2e-signing-key`), and since 2026-10-26 `wasm-bindgen` **0.2.128** plus the `wasm32-unknown-unknown` target: `lint-web` builds `sdks/nodejs`'s WebAssembly sealer first, and `scripts/build-wasm.sh` fails with `wasm-bindgen is not on PATH`, naming the `cargo install` line |

Gates outside `just verify` **and** outside `just ci`: `test-storybook`,
`helm-check`, `docs-check-citations`. CI runs all three on every PR, so a green
local run does not predict them. `test-alert-rules` (2026-10-23) is a fourth,
run by CI's `deploy (helm chart)` job beside `helm-check`, so only on a PR that
touches the chart, the justfile or the workflow. `audit-web` is outside `just verify` but
**inside `just ci`** (since 2026-09-11, issue #103) — which is why `just ci`
needs the network.

## Lockstep bumps

See [references/lockstep-bumps.md](references/lockstep-bumps.md).

## Flutter, Tauri, `.agents/skills/`, and a dead MSISDN convention

See [references/flutter-tauri-and-agent-skills.md](references/flutter-tauri-and-agent-skills.md).

## The SDLC policy pages — what is enforced and what is practice (issue #387, 2026-11-17)

_vpay#405 (the carry of #387), merged as `9580c2d8`._ Two flow pages,
`docs/flows/sdlc.md` (the ISO/IEC 27001 A.8.25 secure-SDLC control) and
`docs/flows/emergency-changes.md`, write the change-to-production path down as
policy. **They describe gates this page already covers, and they say plainly
which of their own controls nothing enforces**: no `CODEOWNERS`, no evidenced
branch protection, no review or retrospective record, a remediation SLA that is
**proposed and pending maintainer approval**, and an allowlist entry that turns
`audit-web` or `deny` green with no time limit. **Do not cite either page as
evidence that a control is enforced**, and do not describe the SLA as approved.
Their advisory lists match `master`'s files, but at `9580c2d8` the page says
`deny.toml` "accepts" five advisories when two of them (`chrono`,
`astral-tokio-tar`), and picomatch on the web side, are only **pending**
acceptance; a one-word fix ("ignores", saying which are accepted and which
pending) is pending in vpay#406. Trust `pnpm-workspace.yaml` and `deny.toml`. Details:
[references/sdlc.md](references/sdlc.md).

## Further reading

- [references/gates.md](references/gates.md) — the eighteen gates in depth,
  including every `verify-ui` check (its numbering is non-contiguous, so count
  the recipe's greps rather than trusting its header), the both-directions
  gates, and the `<!-- count:KIND ARG… -->` marker convention
  `verify-doc-counts` reads.
- [references/gates-2-verify-status.md](references/gates-2-verify-status.md) — continues `references/gates.md`: 2. verify-status.
- [references/gates-11-verify-ui.md](references/gates-11-verify-ui.md) — continues `references/gates.md`: 11. verify-ui.
- [references/gates-14-verify-privacy-inventory.md](references/gates-14-verify-privacy-inventory.md) — continues `references/gates.md`: 14. verify-privacy-inventory.
- [references/gates-15-verify-doc-counts.md](references/gates-15-verify-doc-counts.md) — continues `references/gates.md`: 15. verify-doc-counts.
- [references/gates-verify-citations-a-gate.md](references/gates-verify-citations-a-gate.md) — continues `references/gates.md`: verify-citations — a gate, but not one of the eighteen.
- [references/recipes.md](references/recipes.md) — the full recipe inventory,
  the compose layering and ports, the demo-stack traps, and the `.env` rules.
- [references/recipes-end-to-end.md](references/recipes-end-to-end.md) — continues `references/recipes.md`: End to end.
- [references/recipes-docker-and-the-compose.md](references/recipes-docker-and-the-compose.md) — continues `references/recipes.md`: Docker and the compose stacks.
- [references/recipes-helm.md](references/recipes-helm.md) — continues `references/recipes.md`: Helm.
- [references/ci.md](references/ci.md) — the three workflows, `changes` path
  gating, the readiness-poll lore, the `audit-web` retry loop, and the
  testcontainers serialisation in `.config/nextest.toml`.
- [references/ci-testcontainers-serialisation-confignextesttoml.md](references/ci-testcontainers-serialisation-confignextesttoml.md) — continues `references/ci.md`: Testcontainers serialisation — .config/nextest.toml.
- [references/sdlc.md](references/sdlc.md) — `docs/flows/sdlc.md` and
  `docs/flows/emergency-changes.md`: the policy, the advisory exception path,
  and which sentences are practice rather than a gate.
