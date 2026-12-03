# The recipe inventory

_Verified against vpay `67c90ea5` (2026-09-20), except § Helm, re-read against `87166eaf` (2026-10-09), and the `expected_suites` census, the Cypress spec list, the demo-stack traps, the `gen-demo-keys` row and the `.env.live` paragraph, re-read against `10f42747` (2026-10-30), and the `expected_suites` census against `fef91ebc` (2026-11-28). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

`justfile` is 4 704 lines, two-thirds of them comment (2026-09-16).
`just --list` is the index,
`just --show <recipe>` is the authority, `just --evaluate` prints every
variable (ports, pinned versions, expected counts). Recipe bodies win over
their own comments — see the skill's authority rule.

Counts and versions below were re-measured 2026-09-16.

## Setup

| Recipe              | Does                                                                                                           | Needs                                                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `just install`      | `install-rust` then `install-node`                                                                             | network                                                                                                             |
| `just install-rust` | `rustup show`; `cargo install cargo-nextest --locked \|\| true`; `cargo install cargo-deny --locked \|\| true` | network. The `\|\| true` means a **failed install is silent** — check the tools are actually there                  |
| `just install-node` | `corepack enable`; `pnpm install`                                                                              | network. `.npmrc` sets `engine-strict=true`, so Node below `engines.node` fails here rather than mysteriously later |

`.npmrc` also sets `node-linker=isolated` and `shamefully-hoist=false`:
undeclared imports fail loudly rather than working by accident through
hoisting. That is why a package that forgets a dependency breaks in this
workspace and not in a hoisted one.

## Build

| Recipe                 | Does                                                                                                                                                                                                                                                                                                                                                       | Needs                                          |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `just build`           | `build-rust` + `build-web`                                                                                                                                                                                                                                                                                                                                 |                                                |
| `just build-rust`      | `cargo build --workspace`                                                                                                                                                                                                                                                                                                                                  |                                                |
| `just build-web`       | `pnpm -r build`                                                                                                                                                                                                                                                                                                                                            | `node_modules`                                 |
| `just build-dist`      | `cargo build --profile dist --target x86_64-unknown-linux-musl -p vpay-server`                                                                                                                                                                                                                                                                             | `rustup target add x86_64-unknown-linux-musl`  |
| `just build-storybook` | builds both apps' Storybooks, greps the built stylesheet asserting `--color-base-100` is **defined**, not merely referenced, then (since 2026-10-23, vaam-apps/vpay#355) runs each app's `src/a11y-gate.test.ts` against that artefact with `VPAY_STORYBOOK_BUILT=1`, and (since vaam-apps/vpay#349) reads its JSON report and **fails if any case skips** | `node_modules`                                 |
| `just release-dry-run` | builds the three release images for the **host arch only** (`vpay-server`, `vpay-dashboard`, `vpay-checkout`) with `--push=false`, packages (does not push or sign) the Helm chart, then `just helm-check`                                                                                                                                                 | docker + buildx + helm + kubeconform + network |

The `build-storybook` grep is not tidiness. PR #135 produced a build that
referenced `--color-base-100` 22 times and defined it 0 — the `@vaam-apps/ui`
theme had been dropped from the bundle, so every story rendered on the
browser's default white and every colour-contrast verdict was about a ground no
user ever sees.

**The grep cannot follow a `var()`, which is why the recipe also runs the
test (2026-10-23, vaam-apps/vpay#355; strengthened by vaam-apps/vpay#349).**
Since `@vaam-apps/ui` 0.5.0 the
token is `--color-base-100:var(--md-sys-color-surface)`. A sheet that keeps
that mapping and loses the role behind it prints "defined 3x" and passes the
grep, while `a11y-gate.test.ts`'s built-stylesheet case fails it (measured,
both apps). The case resolves the chain to the colour the package's own
`theme.css` resolves to, in `dark` and `light` (#349; #355's first version
followed one `var()` as text and could not tell the themes apart).
`VPAY_STORYBOOK_BUILT=1` (#355) makes a missing build fail the case, and the
recipe reads Vitest's JSON report (#349) because Vitest exits 0 on any other
skip. One run per app, inside the loop. Before 2026-10-23 the
case ran in CI only inside `pnpm -r test`, before any build, so it always
skipped there. And from 0.5.0 (2026-10-21) until then it demanded a hex
value, so it failed after every correct local build.

`.cargo/config.toml` sets `-C target-feature=+crt-static` for **both** musl
triples, x86_64 and aarch64, spelled out rather than collapsed into a `cfg()`
so a grep for the triple finds the flag that applies to it (ADR-0014).

## Test

| Recipe                      | Does                                                                                                                                                                                                                                                                                                               | Needs                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| `just test`                 | `test-rust` + `test-doc` + `test-web`                                                                                                                                                                                                                                                                              |                                                     |
| `just test-rust`            | `cargo nextest run --workspace`                                                                                                                                                                                                                                                                                    | **Docker**                                          |
| ~~`just loopback-aliases`~~ | **deleted 2026-10-27** (vpay#383) with `staff_sign_in.rs`, the only suite that sent from `127.0.0.x` aliases. _2026-10-30: the suite is back (vpay#390) and binds those aliases again; the recipe is **not**, though the helper's error still names it. On macOS, `sudo ifconfig lo0 alias <addr> up` per address_ | —                                                   |
| `just test-rust-all`        | `cargo nextest run --workspace --run-ignored all` — "expect failures; this is for seeing what is NOT covered, not for CI"                                                                                                                                                                                          | Docker                                              |
| `just test-doc`             | `cargo test --doc --workspace`                                                                                                                                                                                                                                                                                     |                                                     |
| `just test-web`             | `pnpm -r test`                                                                                                                                                                                                                                                                                                     | `node_modules`                                      |
| `just verify-ignored`       | `cargo nextest list` + `jq`, three assertions                                                                                                                                                                                                                                                                      | `jq`                                                |
| `just test-storybook`       | clears three Vite caches, then both apps' `vitest run --config vitest.storybook.config.ts`                                                                                                                                                                                                                         | Playwright Chromium (≈115 MB, network on first run) |
| `just playwright-browser`   | `playwright install chromium` (no `--with-deps`; it needs root and CI's image already has the libraries)                                                                                                                                                                                                           | network                                             |

**Docker is required for the Rust suite**, not optional.
`vpay-tests-integration`, `vpay-tests-conformance`, `vpay-db`, `vpay-server`
and `vpay-testkit` all start real `postgres:16-alpine` and
`wiremock/wiremock` testcontainers — one per test, with `Drop`-based cleanup.
You never need to provide a Postgres yourself.

**`just test-doc` is a second runner, not a flag.** `cargo nextest` runs no
doctests at all, so from the first commit until 2026-09-03 nothing in this
repository ever compiled one. Both `just ci` and CI's `rust` job run it as its
own step. When you report test results here, report the doctest count
separately — `CLAUDE.md` calls a result without one "half an answer".

**`#[ignore]` is effectively banned.** `expected_ignored` is `0` and
`verify-ignored` enforces it. The sanctioned way to write a test that needs a
running stack is a **Cargo feature**, not `#[ignore]`:
`sdks/rust/tests/live_invoices.rs` declares `required-features =
["live-stack"]`, so `cargo nextest list --workspace` neither builds nor lists
it, and `just sdk-live` turns the feature on. `sdks/stripe-compat` is the same
shape on the TypeScript side — it declares a `compat` script and no `test`
script, so `pnpm -r test` skips it.

**The census `verify-ignored` enforces** (variables in `justfile`, read with
`just --evaluate`): `expected_suites` = **63 test binaries at vpay `fef91ebc`
(2026-11-28)** (`justfile` line 3269; ~~58 at `10f42747` (2026-10-30)~~). It was 48 when this sentence was first written, 51 on `master` at
`b8be107`, 52 with the Notch Pay adapter (2026-10-20), and 53 at `d14cbe9`, where
the Notch Pay sandbox probe's unit tests became one. On 2026-10-26 and
2026-10-27 it moved four times:

- 54 → 55 with `vpay-wire` (VP-2);
- 55 → 56 with the signed `/v1` (VP-3/5/7);
- 56 → 54 when VP-6a deleted the staff sign-in suites (#383);
- 54 → 55 with `mcp_merchant.rs` (#377).

**Corrected 2026-10-30:** two more moves since, both restoring what VP-6a
deleted:

- 55 → 56 with `staff_sign_in.rs` (VPA-3, vpay#390, 2026-10-29). CI's `rust`
  job caught it, not the PR's local run: `verify-ignored` is in `just ci` and
  not in `just verify`'s eighteen;
- 56 → 58 with `staff_sso.rs` and `staff_sso_keycloak.rs` (VPA-4, vpay#391,
  2026-10-30; the second boots a real Keycloak container).

**Corrected 2026-11-28:** 58 → 63 by `fef91ebc`. The last four are
`vpay-telemetry`'s binaries (`vpay-telemetry`, `::dashboards`, `::export` and
`::hang`; vpay#429, which raised the variable from 59 to 63).

The `justfile` comment above the variable carries each move. `expected_ignored` =
0, `min_tests` = 1080 (a floor, deliberately set under the measured count —
1772 as of the last measurement — so it is not a number people bump
reflexively). On failure the recipe prints the binary listing, which is how "a
binary was added" and "a binary vanished" are told apart. **Adding a test
binary means bumping `expected_suites` in the same commit.**

Subsets: `cargo nextest run -p <crate>`, `cargo nextest run -E 'test(name)'`,
`just test-sdk-rust` (`-p vpay-sdk`), `pnpm --filter <pkg> test`.

## Verify, lint and format

| Recipe                | Does                                                                                                                                                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `just verify`         | the eighteen gates (2026-11-17, vpay#397; seventeen until 2026-11-17, sixteen until 2026-10-27, fifteen until 2026-10-26, fourteen until 2026-09-18, twelve until 2026-09-17) + the `verify-docs` report — see [gates.md](gates.md) |
| `just lint`           | `fmt-check` `clippy` `lint-web`                                                                                                                                                                                                     |
| `just fmt`            | `cargo fmt --all`; `pnpm exec prettier --write .`                                                                                                                                                                                   |
| `just fmt-check`      | `fmt-check-rust` + `fmt-check-web`                                                                                                                                                                                                  |
| `just fmt-check-rust` | `cargo fmt --all -- --check`                                                                                                                                                                                                        |
| `just fmt-check-web`  | `pnpm exec prettier --check .`                                                                                                                                                                                                      |
| `just clippy`         | `cargo clippy --workspace --all-targets -- -D warnings`                                                                                                                                                                             |
| `just lint-web`       | depends on `build-sdk-node`; `pnpm -r typecheck` then `pnpm -r lint`                                                                                                                                                                |
| `just deny`           | `cargo deny check`                                                                                                                                                                                                                  |
| `just audit-web`      | two `pnpm audit` runs, `--prod` first then the whole workspace                                                                                                                                                                      |

Two recipes joined that list in 2026-09-17/18 and each is runnable on its own,
offline, in seconds — reach for them directly rather than the whole of
`just verify`:

| Recipe                           | Does                                                                                                                                                                                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `just verify-versions`           | `cargo xtask verify-versions` — the 13th gate (2026-09-17, #201)                                                                                                                                                                                       |
| `just verify-privacy-inventory`  | `cargo xtask verify-privacy-inventory` — the 14th gate (2026-09-18, #187), needs no Postgres; since 2026-10-09 (#273) also enforces the `debug_protections` hand-written-`Debug` boundary in both directions                                           |
| `just verify-security-inventory` | `cargo xtask verify-security-inventory` — the 16th gate (2026-10-26, issue #150, ADR-0034), needs no Postgres or network; checks the security inventory's paths, both directions of the table set, closed config-key set, cited tests and gap trackers |
| `just verify-doc-counts`         | `cargo xtask verify-doc-counts` — the 15th gate (2026-09-20, #233); checks every `<!-- count:KIND ARG… -->`-marked number against what the tree measures, including its own gate tally                                                                 |

**`fmt-check-web` walks the working tree, not the index.** An untracked scratch
`.ts`, `.md` or `.json` left lying about fails it. `.gitignore` it or delete it
— do not reach for `--write` on a tree you have not looked at. Because it is
step 2 of `just ci`, this is how `just ci` fails in its first seconds.

`.prettierrc.json` writes out every prettier default explicitly so an upgrade
cannot silently reformat the repository, with one exception:
`embeddedLanguageFormatting: "off"`, which must stay off. With the default
`"auto"`, prettier rewrites the **contents** of fenced code blocks, and this
repository's markdown is largely pasted transcripts — measured 2026-09-10, it
rewrote 40 fences in 22 files, pretty-printing a one-line log line into ten
lines the server does not emit.

`lint-web` depends on `build-sdk-node` because the typecheck does:
`sdks/stripe-compat` imports `@vaam-apps/vpay-sdk/stripe`, whose types resolve
through `dist/`, and `dist/` is gitignored. Without the build you get
`TS2307: Cannot find module` — a missing artefact reported as a broken import.

`clippy.toml` denies `unwrap`/`expect`/`panic`/`dbg` in production code and
exempts tests. **If clippy complains about `expect` in a test, you are outside
a `#[cfg(test)]` module.**

## Web and dev servers

`just dev-dashboard` → `pnpm --filter @vpay/dashboard dev` on `:3000`.

Direct package scripts, for the rest: checkout `next dev -p 3001`, checkout
Storybook `:6006`, dashboard Storybook `:6007`, `examples/shop` `next dev -p
3000`.

Neither app's `.storybook/**` is type-checked by anything in `just ci`. That is
measured, not assumed: `tsc --listFiles` lists 76 files for the checkout and
1713 for the dashboard, and **0** of either under `.storybook/` — TypeScript's
include-glob expansion skips dot-directories. Both `eslint.config.js` name
`.storybook/**` in `outsideTsconfig`, so those files get syntax and style rules
with no program behind them, by design. `just build-storybook` and `just
test-storybook` are what fail when the config breaks.

## End to end

See [recipes-end-to-end.md](recipes-end-to-end.md).

## Docs

See [recipes-end-to-end.md](recipes-end-to-end.md).

## Database and migrations

See [recipes-end-to-end.md](recipes-end-to-end.md).

## Docker and the compose stacks

See [recipes-docker-and-the-compose.md](recipes-docker-and-the-compose.md).

## Environment files

See [recipes-docker-and-the-compose.md](recipes-docker-and-the-compose.md).

## Helm

See [recipes-helm.md](recipes-helm.md).

## SDK

See [recipes-helm.md](recipes-helm.md).
