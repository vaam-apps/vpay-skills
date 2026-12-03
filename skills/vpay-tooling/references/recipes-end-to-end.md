# End to end

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [recipes.md](recipes.md).

## End to end

| Recipe                       | Does                                                                                                                                                                         | Needs                                                |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `just test-e2e`              | tears the stack down, `up -d --build --wait`, polls `/healthz` for 120 s, runs the specs, tears down                                                                         | Docker, network, two image builds                    |
| `just e2e-specs`             | the Cypress half only, against a stack that is **already up**                                                                                                                | a running demo stack                                 |
| `just stripe-compat`         | brings up `compat_services` only, runs the stripe-node conformance suite                                                                                                     | Docker                                               |
| `just sdk-live`              | brings up `compat_services`, runs the Rust `live_invoices` suite **and** `pnpm --filter @vaam-apps/vpay-sdk test:live`; **leaves the stack up**                              | Docker                                               |
| `just test-flutter-e2e`      | drives the plugin's own `BrowserClient`/`SheetController` against a real stack, real signed `/v1` calls (`private_key_jwt` until 2026-10-26, vpay#380), real `cs_…` sessions | `curl docker jq node pnpm`, and `just demo-up` first |
| `just test-flutter-emulator` | drives the real native sheet's confirm UI on an Android emulator                                                                                                             | `adb`, an AVD named `vpay_e2e_avd`, a running stack  |

Cypress lives in `frontends/tests/e2e` (`@vpay/e2e`). ~~Three specs as of
2026-10-27: `checkout.cy.ts`, `shop-embedded.cy.ts`, `shop-hosted.cy.ts`
(`dashboard.cy.ts` went with the staff sign-in, vpay#383).~~ **Four as of
2026-10-30:** those three plus `dashboard-human-login.cy.ts` (vpay#394,
VPA-5c), which drives the password sign-in, TOTP enrolment, the forced
password change, the session cookie and sign-out against the compose stack.
It reads the password from the file `just demo-staff` writes (via
`VPAY_STAFF_PASSWORD_FILE`, Node-side, never in `Cypress.env`), so run
`just demo-staff` against the stack first. Staff SSO has no e2e case: the
stack has no identity provider. `dashboard.cy.ts` is not back. The `e2e` script runs **two passes** — `cypress run`, then
`VPAY_E2E_FRAMED=1 cypress run`. Interactive: `pnpm --filter @vpay/e2e open`.

The Cypress binary needs `pnpm exec cypress install` on a network that reaches
its CDN. `CYPRESS_INSTALL_BINARY=0` skips it, and the `justfile` re-exports the
variable, so a value you export locally propagates into every recipe.

**~~Flutter is not built on this branch~~ — corrected 2026-09-17: it is, and
has been since 2026-09-13's Lane A/B/C.** `sdks/flutter/vpay_checkout_flutter/`
exists; the package is `vpay_checkout_flutter`, the mobile **payer** surface
(`vpay-sdks`'s `references/flutter-plugin.md` has the architecture — it has
been rebuilt twice, most recently into a native Flutter sheet, #189).

Six `*flutter*` recipes, all gated by a shared `_flutter-preflight` that
refuses clearly (names the missing directory) if
`sdks/flutter/vpay_checkout_flutter/` does not exist or Flutter is not on
`PATH`, and **warns without failing** when the version on `PATH` differs
from `flutter-toolchain.toml`'s pin:

| Recipe                       | Proves                                                                                                                                                                                                                                                                                                                                                                                       | Needs                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `just install-flutter`       | `flutter pub get` for the plugin and its `example/` app                                                                                                                                                                                                                                                                                                                                      | Flutter on `PATH`, network                                                                                     |
| `just analyze-flutter`       | `dart analyze --fatal-infos` — this package's strictest setting, since it has no `verify-*` gate of its own                                                                                                                                                                                                                                                                                  | Flutter on `PATH`                                                                                              |
| `just test-flutter`          | Unit tests only (`flutter test`) — the state machines are pure by design (D1/D4), no emulator, no `adb`, no stack. **Stack-independent and must keep passing with nothing running** — 258 passed / 0 skipped, 2026-09-17                                                                                                                                                                     | Flutter on `PATH`                                                                                              |
| `just test-flutter-web`      | The **only** recipe that runs `test/web/` at all — `@TestOn('chrome')` keeps it out of a bare `flutter test` entirely (proven: `flutter test` reports the unit count with those files present, neither a pass nor a skip — not in the run). Drives `window.open`, the origin-**and**-`event.source`-pinned `vpay:complete` listener, and the popup `closed` poll in a **real** Google Chrome | `CHROME_EXECUTABLE`, or `google-chrome` on `PATH` — refuses loudly, never fakes a browser, if neither resolves |
| `just test-flutter-e2e`      | The plugin's own `BrowserClient`/`SheetController` against a **real, running** stack — no `MockClient` anywhere in the path. Curls `/healthz` on vpay and `examples/shop` first and refuses loudly (_"bring a stack up first: just demo-up"_) rather than failing three tools deep. Does not bring the stack up or tear it down                                                              | `curl docker jq node pnpm`, and `just demo-up` already running                                                 |
| `just test-flutter-emulator` | The real native sheet's confirm UI, driven on a real (not booted-by-this-recipe) Android emulator/device — selects by `VPAY_EMULATOR_SERIAL`, or the one attached device whose AVD is named `vpay_e2e_avd`, and refuses on zero or more than one. Calls `adb reverse` (not a `10.0.2.2` rewrite) because the checkout page's own client-side JS bakes in `localhost:8080`                    | `adb curl docker jq`, a running `vpay_e2e_avd` device, a running stack                                         |

**None of the six is in `just ci`** (D-M3, unchanged since 2026-09-13): no
CI job and no `vpay-ci` VM installs a Flutter SDK, so every count quoted for
this package anywhere in this repository is a human running the recipe by
hand. `flutter-toolchain.toml` pins Flutter `3.47.2` / Dart `3.13.2` the way
`rust-toolchain.toml` pins the Rust compiler — but its `channel` field reads
`[user-branch]`, which is **not** a clean channel pin (unlike
`rust-toolchain.toml`'s `channel = "1.98.0"`) and the file says so itself:
it is the version installed on the authoring host, not a value computed from
a `pubspec.yaml` constraint, and nothing enforces agreement between the two
the way `verify-toolchain` enforces the Rust pin.

### The four `*-tauri-*` recipes (2026-09-22, #238)

New with [vpay#238](https://github.com/vaam-apps/vpay/pull/238), merged
2026-09-22 as `999a23f9` — absent from any `master` checkout older than
that. They build and test `tauri-plugin-vpay-checkout`, the Tauri v2 payer
surface (`vpay-sdks`'s `references/tauri-plugin.md` has the architecture and
every caveat). Added here 2026-09-23, because this page was already cited as
the depth for them and did not mention Tauri at all.

All four share one `_tauri-preflight`, which refuses by name when
`sdks/tauri/tauri-plugin-vpay-checkout/` or its `Cargo.toml` is missing —
the same shape as `_flutter-preflight` above. All four drive cargo or pnpm
through `--manifest-path` / `--filter` rather than `-p`, because **the crate
is its own Cargo workspace** (ADR-0023 T2): `cargo clippy --workspace`,
`cargo nextest run --workspace` and `cargo deny` at the root cannot see it,
so these are the only commands in the repository that compile it.

| Recipe                    | Proves                                                                                                                                                       | In `just ci`?                     |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------- |
| `just test-tauri-rust`    | `cargo test --manifest-path …` — the unit suite **and** the `init()` doctest in `src/lib.rs` in one invocation (`cargo test`, not nextest, deliberately)     | **no** (T7)                       |
| `just clippy-tauri-rust`  | `cargo clippy --all-targets -- -D warnings` — the only thing in the repository that lints this crate                                                         | **no** (T7)                       |
| `just check-tauri-mobile` | `cargo check` for `aarch64-linux-android` and `aarch64-apple-ios` — that the `#[cfg(mobile)]` half still compiles. **Nothing about the Kotlin or the Swift** | **no** (T7)                       |
| `just test-tauri-js`      | `pnpm --filter @vaam-apps/vpay-tauri-checkout test` — scoping only, for a single-package iteration loop                                                      | not by name — `pnpm -r test` does |

**None of the three Rust ones is in `just ci` or `just verify`, and the
justfile says why in its own header (T7):** the `tauri` crate does not build
on Linux without `libwebkit2gtk-4.1-dev`, which the CI image does not carry,
and `check-tauri-mobile` needs an Android and an Apple target the image has
no toolchain for. Adding either is a runner-image change — the maintainer's
call, not a recipe's. So **every Rust count this repository quotes for this
crate is a human running a recipe by hand**, exactly as with Flutter above.
The justfile's gate tally is unchanged by them (seventeen as of 2026-10-27, eighteen since vpay#397 on 2026-11-17): none of these is a gate.

`rustup target add aarch64-linux-android aarch64-apple-ios` before
`check-tauri-mobile`. It sets no `IPHONEOS_DEPLOYMENT_TARGET` on purpose —
swift-rs defaults to iOS 13.0 and the Swift host needs 15.0, handled by an
`if #available(iOS 15.0, *)` guard in the source. A Swift availability
failure here is that guard regressing, not your environment.

The **TypeScript** half needs no recipe to be gated: `pnpm-workspace.yaml`
names `sdks/tauri/*`, so `just lint-web`, `just test-web` and
`just fmt-check-web` already reach `@vaam-apps/vpay-tauri-checkout`, and
CI's `web` job filter already names `**/*.ts`.

**What no recipe covers at all:** `examples/tauri-checkout/src-tauri/` — the
example app's Rust, and with it the only route in this repository that
compiles the plugin's Kotlin and Swift. It is in **0** justfile recipes, 0
workflow files and 0 xtasks (measured 2026-09-23). The example's TypeScript
does run, through `pnpm -r`, because `pnpm-workspace.yaml` globs
`examples/*`.

### WireMock steering MSISDNs — the hex convention is dead (2026-09-17, #191)

`worker_e2e`/`worker_kill9` (the chaos suites) used to steer WireMock's own
mock rail by hiding the scenario as **hex digits inside the MSISDN**
(`…0ce9` slow status, `…0cf9` slow submit, `…c15` SIGTERM) — a string that
was never a real phone number and, worse, used prefix `60`, not a real
Cameroon mobile prefix. Once server-side phone validation landed (#186), a
confirm carrying one of those numbers gets vpay's own `400` before the rail
is ever asked, which defeats the point of a steering number.

**Fixed 2026-09-17 (#191).** Steering MSISDNs are now real,
`phonenumber`-valid Cameroon mobile numbers matching `2376[579]\d{7}` — the
real prefix set — continuing the old numeric _suffix_ convention
(`237670000900/909/915/919` for the four chaos scenarios). `examples/shop`'s
own demo-number table moved the same way, onto real `67x` (MTN) / `69x`
(Orange) prefixes, keeping each number's old suffix (`101`, `102`, `103`,
`400`, `503`) so the table reads the same as before. **Both tests now assert
the new invariant** (`/^2376[579]\d{7}$/` for the shop table) rather than
merely matching new literals, so reverting either move fails its own suite,
not just a fixture comparison.

**`examples/merchant-demo` was left behind until 2026-11-17** (vaam-apps/vpay#399,
at `44b19d69`): it still sent the hex `237600000ce0`/`f01`/`f02`, so `just
demo-walk` failed on its first MTN confirm with a `400`. It now sends
`237670000900`/`101`/`102`, which the same mappings' `partyId` matchers already
accepted. Its account-holder step keeps the digits-only `237600000100` and
`237600000199` on purpose (the lookup canonicalises by stripping non-digits) and the
hex `237600000f01` to show the refusal.

Not touched, deliberately: the Rust fixtures under `confirm_rails.rs` and
`adapter_conformance.rs` that never pass through the validating API route
still use the old `2376000000xx` block — that redesign is recorded there as
deferred, not silently different from this fix.

## Docs

| Recipe                      | Does                                                                                                                     | Needs                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `just docs-check`           | `verify-status` + `verify-links` — the short loop while editing docs                                                     | nothing                                                            |
| `just docs-check-citations` | `cargo xtask verify-citations`                                                                                           | network + authenticated `gh`. **Fails**, never skips, without them |
| `just verify-doc-counts`    | `cargo xtask verify-doc-counts` — every `<!-- count:KIND ARG… -->`-marked number, checked against what the tree measures | nothing                                                            |
| `just verify-docs`          | `cargo xtask verify-docs` — a report, exits 0 always                                                                     |                                                                    |

## Database and migrations

There is **no** `just migrate`. `sqlx::migrate!` runs at server boot.

| Recipe                     | Does                                                                                               |
| -------------------------- | -------------------------------------------------------------------------------------------------- |
| `just verify-migrations`   | `cargo xtask verify-migrations`                                                                    |
| `just migrations-manifest` | **appends** SHA-256 lines for `backends/migrations/*.sql` to `backends/migrations/MANIFEST.sha256` |

`migrations-manifest` is append-only and refuses to rewrite an existing line
whose hash changed, or to drop a line whose file is gone. Adding a migration
means running it in the same commit. It runs on Linux and macOS alike since vaam-apps/vpay#252
(2026-09-23, `9184e42`); before that it failed on macOS (`find -printf`), and
`0049`'s line was appended by hand. Editing a shipped migration is the failure
mode — see [gates.md](gates.md#12-verify-migrations).
