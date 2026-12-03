# 2. verify-status

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [gates.md](gates.md).

## 2. `verify-status`

**Refuses:** a `ProviderError::NotImplemented("…")` token in shipping code that
is not declared in `docs/status.md`; a token declared there that shipping code
no longer carries; and — **the third direction, since 2026-09-16** — a token
whose prefix names a rail this workspace ships an adapter for, carried by any
file outside that rail's crate.

**It reports ONE token as of 2026-09-16** (`orange_money::refund`) — down from
eight on 2026-09-03 and from two partway through 2026-09-15, when
`mtn_momo::refund` was retired by a real Disbursements `transfer` call. The
list has moved in **both** directions, which is the distinction it exists to
keep visible: `orange_money::refund` left on 2026-09-03 and came back on
2026-09-15 meaning something different (not "Orange has no refund API" but
"vpay has not written Orange's transfer").

**Implements:** `cargo xtask verify-status`, `verify_status` /
`declared_tokens` / `scan_not_implemented` in `.xtask/src/main.rs`.

**How you trip it:** leaving a `NotImplemented` without adding the bullet; or
retiring one and forgetting to remove the bullet; or copy-pasting a `refund`
body between adapters and shipping `NotImplemented("mtn_momo::refund")` inside
`vpay-adapter-orange-money`.

**Why the third direction exists, measured.** The first two directions compare
_sets of strings_ and neither knows which file a token came from, so one
adapter answering another rail's token is invisible to both as long as the two
sets still match. Measured on 2026-09-15: with Orange's token replaced by
MTN's, the gate first failed with _"`docs/status.md` declares
`orange_money::refund` and no shipping code carries it"_ — a message that
invites exactly the wrong repair. Delete that bullet as invited and
`verify-status` printed **"ok — 1 unimplemented item(s)"**, with a whole rail's
gap gone from the status page and an adapter blaming MTN for it.
`a_rail_without_the_refund_capability_answers_unsupported` also catches that
mutation and was written for it, but it needs Docker, covers only `refund` on
the two configured rails, and is not what `AGENTS.md` points at. This check
covers every token on every rail and runs in `just verify`.

**What it deliberately does not constrain:** only prefixes that _are_ a
shipping rail code. A token named `worker::poll` or `ledger::post` is
unconstrained — the repository has no convention about where such a token may
live, and inventing one in a gate would be a rule about characters rather than
about a rail.

**The subtlety worth knowing:** since 2026-09-05 the scanner **lexes** rather
than greps. A token mentioned in a `//`, `///`, `//!` or `/* */` comment, in a
`#[doc = "…"]` attribute, or inside a string, raw-string or char literal is
prose and counts for nothing in either direction. Before that, a trailing
comment carrying the token forced a phantom bullet into `docs/status.md` — and
the cheapest way to clear one was to delete the honest sentence from the
adapter's doc comment that explained the gap. If you are writing about a token
in prose, you no longer have to contort around this.

`.github/workflows/docs.yml` runs this gate alone on any PR touching `docs/**`,
`README.md`, `AGENTS.md` or `CLAUDE.md`.

## 3. `verify-errors`

**Refuses:** a `pub` error type in `backends/crates` that does not implement
`vpay_core::error::Classify`; `anyhow` outside `backends/apps` (ADR-0011).

**Implements:** `cargo xtask verify-errors`, `verify_errors` in
`.xtask/src/main.rs`.

**How you trip it:** adding an error enum to a library crate and not
classifying it; reaching for `anyhow` in a crate under `backends/crates`. A
composite error should `#[from]` its leaves and **delegate** classification
rather than re-deciding it.

## 4. `verify-sdk-parity`

**Refuses:** in `docs/sdks/parity.md`, a claimed capability naming a test that
does not exist in that SDK's sources; a gap without a date and an owner; and —
both directions — a `<resource>.<method>` either SDK declares with no row, or a
row whose method no longer exists.

**Implements:** `cargo xtask verify-sdk-parity`.

**How you trip it:** adding a method to `sdks/nodejs` or `sdks/rust` and not
adding the row. The gate reads the SDK sources, so it finds the method before
you remember the matrix exists.

## 5. `verify-links`

**Refuses:** a relative link in any tracked `*.md` that does not resolve to a
path `git ls-files` knows about.

**Implements:** `cargo xtask verify-links`.

**How you trip it:** linking to a file you created and never `git add`ed. It
resolves on your machine and nowhere else — which is exactly why the gate uses
the index rather than a directory walk.

**What it does not check,** so nobody reads a green run as more than it is:
`#anchor` fragments (agreeing with GitHub's heading-slug algorithm is a guess,
and a wrong guess fails correct documents), `http(s)` URLs, and `mailto:`.
Fenced code blocks, inline code spans and HTML comments are masked out first.

## 6. `verify-npm-scope`

**Refuses:** a publishable package under `sdks/` that is not named
`@vaam-apps/vpay-*`, or does not declare `publishConfig.access: "public"`, name
this repository, carry a license, and ship a `files` allowlist with an entry
point under `dist/`. A **private** package that declares any `publishConfig` at
all. Any retired `@vpay/*` package name outside `docs/plans`, `docs/adr`,
`docs/status.md` and `docs/status/`.

**Implements:** `cargo xtask verify-npm-scope`.

**How you trip it:** dropping `publishConfig.access` — the one line between
`npm publish` and a scoped package defaulting to `restricted`. That deletion
was measured to be caught by nothing else: not the lockfile, not
`pnpm -r typecheck`, not `lint-web`, not `test-web`. Also: writing `@vpay/foo`
in a doc outside the four allowlisted prefixes.

**What it does not check:** that `dist/` exists (gitignored — a gate needing a
build would fail on a clean checkout for a reason that is not its subject), and
the registry (that needs the network).

## 7. `check-schema`

**Refuses, in this order:**

1. the `cratestack` CLI not being on PATH. **It fails; it does not skip.** The
   message tells you to
   `cargo install cratestack-cli --locked --version <cratestack_version>`.
2. `schemas/vpay.cstack` declaring no `datasource` block — without one,
   cratestack treats it as client-only and stops applying every
   database-backed-model rule, while still printing `schema OK`.
3. fewer than `cratestack_min_declarations` (15, as of 2026-09-16) top-level
   `model`/`enum` declarations — an emptied or truncated file type-checks
   vacuously.

Then it runs `cratestack check --schema schemas/vpay.cstack`, and — since
2026-10-26 (vaam-apps/vpay#371) — a fourth refusal:

4. a committed `frontends/packages/dash-client` (`@vpay/dash-client`) that
   `cratestack generate-typescript --check` no longer reproduces: a modified
   file or a stale extra one. **Any** schema edit trips it, a comment
   included, because the generated `src/runtime.ts` embeds the schema file's
   SHA-256. The fix is `just gen-dash-client` and committing the result in the
   same change. The check runs against a copy without `node_modules/`:
   cratestack 0.15.0's (and 0.16.0's) drift walker follows pnpm's `decimal.js` symlink, `git
check-ignore` exits 128 on paths beyond it, and the CLI reads that as
   "nothing is ignored" — six false `unexpected:` lines on a clean tree.

**Implements:** shell in the `justfile`.

**How you trip it:** not having the CLI. A _version_ mismatch only WARNs and
the check still runs, against whatever grammar is on PATH.

**The connected trap:** `schemas/vpay.cstack` **is** wired into the build since
2026-09-06 — `vpay-db` has a private `mod schema` that compiles it, so a syntax
error is a `cargo build` failure, not just a gate failure. Adding a `model` is
not free: it must match the live table, and `postgres_smoke.rs`'s drift test
pins the exact gap. `CLAUDE.md` said the opposite ("not wired into the build,
do not try to make it compile") and was wrong in two stages.

## 8. `verify-serde`

**Refuses:** ADR-0016 standard 3 — a type deriving `Serialize`/`Deserialize`
under `backends/crates/*/src` that does not carry
`#[serde(rename_all = "snake_case")]`, does not rename every member itself, and
is not listed in the ADR's exemption table with a **non-blank** reason. Plus
the reverse: an exemption row naming a type that now complies or no longer
exists.

**Implements:** `cargo xtask verify-serde`, `verify_serde` in
`.xtask/src/main.rs`.

**How you trip it:** adding a wire type without `rename_all`; or fixing a type
and leaving its exemption row. Visibility is deliberately not part of the rule
— both adapters' wire modules are `pub(crate)`, and a wire does not care what
Rust thinks of a type's visibility.

**What it does not check:** whether a reason is a _good_ one. "models MTN's
camelCase Collections wire" and "too many to fix" are both non-empty strings.
The table exists to put the sentence where a reviewer sees it.

## 9. `verify-repositories`

**Refuses:** ADR-0016 standard 5 — anything outside `vpay-db` naming a concrete
repository implementation. The set of concrete implementations is **derived**
from `vpay-db`'s own source (a declaration holding a `PgPool`/`Transaction`
field, or a type on the right of `impl <a vpay-db trait> for …`), so a store
nobody has written yet is covered the day it is added.

**Implements:** `cargo xtask verify-repositories`, `verify_repositories` in
`.xtask/src/main.rs`.

**There is no exemption mechanism, deliberately:** there is no exception today,
and an escape hatch nobody needs is the one that gets used.

**How you trip it:** `pub use`ing a store type from `vpay-db`; making
`vpay-db`'s generated `mod schema` `pub` or re-exporting it. That module exists
in no source file — the macro creates it — so nothing else in the repository
would object.

This gate found a real one on the day it landed: `vpay-api` named
`vpay_db::SqlClientAssertionStore`, a concrete implementation that had been
`pub` since Step 6 and that no gate, lint or compiler error had objected to.

## 10. `verify-toolchain`

**Refuses:** `backends/Dockerfile`'s `FROM rust:<version>-alpine…` naming a
compiler that `rust-toolchain.toml`'s `channel` does not pin.

**Implements:** `cargo xtask verify-toolchain`, `verify_toolchain` in
`.xtask/src/main.rs`.

**How you trip it:** bumping `rust-toolchain.toml` alone. That `FROM` line is
the one place in the repository that names a compiler version and cannot read
the toolchain file, so it is the one place the pin can drift.

**Why it exists, measured rather than assumed:** during the 1.95.0 → 1.98.0
bump, with the toolchain file moved and the Dockerfile left behind, `just
verify` and `just fmt-check` both exited 0 and **the whole of `just ci` was
green**. The first symptom would have been a release binary built by a compiler
no local run and no CI job had ever used.

The Alpine base suffix is deliberately **not** checked — it moves on its own
evidence.
