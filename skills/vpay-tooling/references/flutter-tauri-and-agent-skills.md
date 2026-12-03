# Flutter, Tauri, .agents/skills/, and a dead MSISDN convention

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first.

## Flutter, Tauri, `.agents/skills/`, and a dead MSISDN convention

Four facts with no home above, kept short here on purpose — depth is in
[references/recipes.md](recipes.md).

- **Six `*flutter*` recipes** (`install-flutter`, `analyze-flutter`,
  `test-flutter`, `test-flutter-web`, `test-flutter-e2e`,
  `test-flutter-emulator`) build and test `vpay_checkout_flutter`
  (`vpay-sdks` owns what the package does). All six share one
  `_flutter-preflight` and **none is in `just ci`** (D-M3) — every count
  quoted for this package is a human running the recipe by hand.
  `flutter-toolchain.toml` pins Flutter 3.47.2 / Dart 3.13.2, unenforced
  (see the Lockstep table above).
- **Four `*-tauri-*` recipes** (`test-tauri-rust`, `clippy-tauri-rust`,
  `test-tauri-js`, `check-tauri-mobile`) build and test
  `tauri-plugin-vpay-checkout`, the Tauri v2 payer plugin — **new 2026-09-22,
  merged as `999a23f9` ([#238](https://github.com/vaam-apps/vpay/pull/238))**,
  so they are absent from any `master` checkout older than that merge. (This
  bullet was written while #238 was still unmerged and said so; the caveat
  came off 2026-09-22, when it merged. The stamp above stays at `67c90ea5`:
  only this bullet was re-verified against the merge, not the whole page.)
  All four share one
  `_tauri-preflight`, and all four pass `--manifest-path` rather than `-p`
  because the crate is its **own Cargo workspace** (ADR-0023 T2) — the root's
  `cargo clippy --workspace`, `cargo nextest run --workspace` and `cargo deny`
  cannot see it at all. **None of the three Rust ones is in `just ci` or
  `just verify`** (T7: the CI image has no `libwebkit2gtk-4.1-dev`, no Android
  SDK/NDK and no Xcode), and the justfile's gate tally is unchanged by them
  (seventeen as of 2026-10-27; eighteen since vpay#397 added a gate that has
  nothing to do with them). The package's **TypeScript** half is gated regardless:
  `pnpm-workspace.yaml` names `sdks/tauri/*`, so `lint-web`, `test-web` and
  `fmt-check-web` reach it with no recipe change. `vpay-sdks` owns what the
  plugin does; `check-tauri-mobile` needs
  `rustup target add aarch64-linux-android aarch64-apple-ios` and proves
  nothing about the Kotlin or the Swift.
- **`.prettierignore`'s `.agents/skills/` entry** excludes vpay's own
  vendored agent skills (installed by issue #188 from
  `cratestack/cratestack-skills`, hash-pinned in vpay's `skills-lock.json`)
  — a different, unrelated `skills/` from this repository. Reformatting a
  vendored copy would change the bytes the lock file hashes; do not "fix" a
  lint complaint under that path.
- **A hex-suffixed MSISDN no longer steers WireMock** (2026-09-17, #191):
  server-side phone validation (#186) rejects it before the mock rail is
  ever asked. `worker_e2e`/`worker_kill9` and `examples/shop`'s demo table
  now use real, `phonenumber`-valid Cameroon numbers matching
  `2376[579]\d{7}`. `examples/merchant-demo` followed on 2026-11-17
  (vaam-apps/vpay#399, verified at `44b19d69`): its three MTN outcomes are
  `237670000900`/`101`/`102`.
