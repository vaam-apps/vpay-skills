# Gates, 2026-09-17 (docs/status/verification/2026-09-17-flutter-native-sheet.md)

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first. It continues [flutter-plugin.md](flutter-plugin.md).

## Gates, 2026-09-17 (`docs/status/verification/2026-09-17-flutter-native-sheet.md`)

| Gate                                  | Exit                                                                                                                                                                                             |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `flutter test`                        | 0 — **258 passed / 0 skipped** (82 through architecture 2, 200 after lane 1)                                                                                                                     |
| `dart analyze --fatal-infos .`        | 0                                                                                                                                                                                                |
| `dart format --set-exit-if-changed .` | 0 — 57 files, 0 changed                                                                                                                                                                          |
| `cargo xtask verify-sdk-parity`       | 0 — 661 proving tests, 37 dated gaps, 39 rows                                                                                                                                                    |
| `just test-flutter-e2e`               | 0 — 3 passed, against a real, rebuilt `vpay-demo` stack                                                                                                                                          |
| `just test-flutter-emulator`          | 0 — **two** suites (`checkout_dismiss_test.dart`, `checkout_external_browser_test.dart`) — the third, the old in-app-`WebView` suite, was deleted with the `WebView` in architecture 2's cutover |

`just ci` was **not** run for this lane, per its own brief — none of the six
`*flutter*` recipes is in it (D-M3). See `vpay-tooling`'s recipes reference
for what each recipe proves and needs.

**`flutter test`'s count after the two follow-ups, and why there is no single
number.** Each branch measured **its own tree**, so these are not a series:
#197 (`2026-09-17-flutter-remember-msisdn-read.md`) reports **305 / 0** on its
base and **306 / 0** after the review pass added the seed-window case, on
Flutter 3.48.0-1.0.pre / Dart 3.14 rather than the pin; #200
(`2026-09-17-redirect-leg-review.md`) reports **302 / 0** on its base, 297
before. A throwaway merge of the two, which **no branch carries**, is **314
passed / 0 failed** once the nine `sessionPageUrl:` arguments are added. Quote
the branch, not a total.

## Driven by hand, Android only, 2026-09-17

Three cold MTN launches to `paid` in `examples/shop`'s own database (via a
real signed webhook, never a value the app computed itself), one Orange
redirect hand-off and back through the same browser host architecture 2
built, and one deliberate mid-payment dismissal that stayed on the sheet's
waiting screen (D4) and later reached the rail's own real terminal state
(`failed`, `payer_timeout`) rather than a fabricated `canceled` at the
moment of dismissal. Full detail, screenshots and transaction ids:
`docs/status/verification/2026-09-17-flutter-native-sheet.md`.

## What is still not done, honestly

- **iOS and macOS were not touched by this lane** — Android only, on the
  maintainer's own `emulator-5554`, so **the native sheet has never run on
  iOS**. ~~They remain compiled by nobody (no `xcodebuild` on this
  repository's Linux host); reviewed by reading only.~~ **Corrected
  2026-09-23, iOS only:** the iOS host was built and driven on an iOS
  Simulator (iPhone 17 Pro, iOS 26.5) on 2026-09-16, for architecture 2's
  browser cutover — the day before this lane — and vpay's
  `docs/status/mobile-flutter-plugin.md` records that since 2026-09-20.
  **macOS is still compiled by nobody.** The gap-ledger line in
  `docs/sdks/parity.md` still said both are, as of `b747e5d5`; ~~the Flutter
  table's own row is the corrected one~~ **the ledger row was struck and
  narrowed to macOS on 2026-09-24 (vaam-apps/vpay#255), verified at `a33aac61`,
  so the two now agree.**
- **The redirect hand-off's stop-URL matching is still unverified on every
  platform** — the same deep-link signal architecture 2's cutover
  documented. Every Orange walk in this lane also ended in `dismissed`,
  never `stopUrlReached`; D4's poll is what made that correct anyway. **Since
  2026-09-18 the leg can no longer reach a stop URL at all** — see the D2
  consequence above.
- **The redirect leg has never been driven end to end** (2026-09-18) — not on
  a device, not against `just demo-up`. Every number behind #200 is unit- or
  component-level, and whether `SFSafariViewController` and Chrome Custom Tabs
  carry the `sessionStorage` marker across the rail's cross-origin redirect is
  reasoned about and asserted in jsdom, **never measured**. It fails to the
  duplicate screen, never to a wrong outcome.
- **The "remember Orange Money" checkbox writes nothing** — see above. #197
  gave that screen the box's _state_ and the "Forget" affordance; it did not
  give it a write.
- **No "Last used" badge on the rail picker** (2026-09-17) — the string is in
  both locales and nothing reads it.
- ~~**No real rail, anywhere.** WireMock behind every walk in this lane, as
  everywhere else in this repository.~~ **Corrected 2026-10-20:** every walk
  in this Flutter lane used WireMock. Separately, Valantine Suh (@Valsuh45), who ran the tests, confirms firsthand **over seven successful payments against MTN's real sandbox** in
  the testing recorded on 2026-09-15; that evidence does not prove a real-MTN
  checkout through this plugin.
- **No CI gate runs any of the six `*flutter*` recipes** (D-M3, unchanged).
  Every count on this page is a human running the recipe by hand.
- **The example's `pubspec.lock` follows the plugin's version on release
  (2026-10-21, vaam-apps/vpay#309).** It records the plugin, a path
  dependency, at the plugin's version. It sat at `0.1.1` while the plugin went
  to `0.9.1`, so every local `flutter test` rewrote it into an unrelated
  change. `release-please.yml` now rewrites that one line on the release
  branch, beside `Cargo.lock`. A **hand** version bump still has to run
  `flutter pub get` in `example/` and commit the lockfile, because no gate
  reads it. _(Until 2026-10-21, vpay listed it as deliberately not bumped.)_
  _(Observed 2026-10-22: `v0.10.0`, `v0.10.1` and `v0.10.2` (vpay #307, #321,
  #324) each carried a `chore: sync the lockfiles with the release version`
  commit that moved this line with `pubspec.yaml`, with no hand edit. The
  step succeeded on every release-please run that opened or updated a
  release PR. vpay's infrastructure status row is ✅ on it.)_
- **The Android/web window proof from architecture 2 is retired, not
  current**, for the one suite it depended on: `checkout_window_test.dart`
  and its debug-only JS-injection hook (`VpayCheckoutActivityTestHarness.kt`)
  were deleted in the 2026-09-16 browser cutover along with the `WebView`
  they drove. No suite in this repository drives a full MTN push through
  vpay's real hosted checkout page end to end on Android any more — the
  native sheet replaces what that suite proved, on a different code path.
- **D8's "tier 1"** (Android App Links / iOS 17.4+ Associated Domains, so
  the redirect hand-off's browser can close itself) is still not built —
  needs a merchant-hosted `assetlinks.json`/`apple-app-site-association`
  deployment this repository cannot provide.

## More

- `docs/flows/mobile-checkout.md` — the process, current as of 2026-09-17.
- ADR-0021 — every decision, including the 2026-09-17 addition recording
  what has no native analogue and reaffirming cards are out of scope.
- `docs/status/mobile-flutter-plugin.md` and
  `docs/status/verification/2026-09-17-flutter-native-sheet.md` — the area
  page and this lane's dated verification evidence.
- `docs/status/verification/2026-09-17-flutter-remember-msisdn-read.md` (#194
  / PR #197) and
  `docs/status/verification/2026-09-17-redirect-leg-review.md` (#195 / PR
  #200) — the two follow-ups above, each with its own mutation runs and its
  own "what this does not prove".
- `vpay-checkout`'s `SKILL.md` — the `/c/{id}/redirect` page and the return
  page it suppresses, from the web side.
- `vpay-tooling`'s recipes reference — the six `*flutter*` recipes, what
  each needs, and the `.agents/skills/` prettierignore rule (a different,
  unrelated vendored-skills directory inside vpay itself).
