# `sdks/tauri/tauri-plugin-vpay-checkout`

_Verified against vpay `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Arrived with [vpay#238](https://github.com/vaam-apps/vpay/pull/238), merged
2026-09-22 as `999a23f9` — nothing described below exists on a `master`
checkout older than that.

A **payer** surface, like `@vaam-apps/vpay-stripe-js` and
`sdks/flutter/vpay_checkout_flutter` — not a third merchant SDK. It
authenticates a payer's _device_ with a publishable key and a
per-session / per-intent `client_secret`, speaks the same `/v1/browser`
routes, and shares no capability row with the merchant tables. It has its own
single-column table in `docs/sdks/parity.md`.

Two artefacts from one directory: the Rust crate `tauri-plugin-vpay-checkout`
(`publish = false`) and the npm package `@vaam-apps/vpay-tauri-checkout`
(publish-ready, published by nothing). ~~Both `0.4.0` as of 2026-09-22.~~
**Corrected 2026-09-23: both are `0.4.1`**, and have been since
[vpay#240](https://github.com/vaam-apps/vpay/pull/240) (`078fa3d`). #238's
branch forked at `7134ecb`, before release-please's 0.4.0 → 0.4.1 bump
([#236](https://github.com/vaam-apps/vpay/pull/236)) landed on `master`, so
the branch was internally consistent with itself and wrong about the tree it
merged into — the merge was clean and the version was stale. This page
faithfully mirrored the branch. **Both are `0.5.0` since 2026-09-23**, when
the `v0.5.0` release ([vpay#239](https://github.com/vaam-apps/vpay/pull/239),
`d98fdaf`) moved them with every other annotated line — on `b747e5d5`
`cargo xtask verify-versions` prints `24 version references all say 0.5.0`.
The plugin has no version of its own: it moves with every vpay release.

Design: `docs/plans/2026-09-22-tauri-plugin.md` (T1–T7). Contract the parallel
lanes built against: `docs/plans/2026-09-22-tauri-plugin-brief.md`. Decisions:
ADR-0023, **Proposed — needs maintainer acceptance**, so do not read T1–T7 as
settled house rules the way D1–D9 are. Process:
`docs/flows/tauri-checkout.md`. Area page: `docs/status/mobile-tauri-plugin.md`.
Evidence: `docs/status/verification/2026-09-22-tauri-plugin.md`.

**It inherits ADR-0021's D1–D9 unchanged** and re-argues none of them. Where
this page says "D1", "D4" or "D6" it means that ADR's rule.
`references/flutter-plugin.md` is the fuller document on those; where the two
agree, that page has the reasoning.

## The shape — one state machine, four hosts

```text
 guest-js/  @vaam-apps/vpay-tauri-checkout   ← every decision lives here (T1)
   VpayCheckout.start(sessionUrl)
     parse → pre-flight → show → one event → poll → one of five kinds
        │
        ├── tauriHost()  invoke("plugin:vpay-checkout|show", {…, onEvent: Channel})
        │     └── the Rust crate → Android (Kotlin) │ iOS (Swift) │ desktop (`open`)
        └── webHost()    window.open popup, outside Tauri entirely
```

`defaultHost()` is `isTauri() ? tauriHost() : webHost()`, so the merchant's
code is the same three lines in a Tauri app and in a plain web build of the
same front end. **The hosts are deliberately stupid**: show this URL, and say
either that the payer left or that a deep link matched. None of them formats
money, knows a status word, or holds the URL longer than the window is open.

## The wire contract, and it is the whole of what a host may say

`show` takes **four flat camelCase arguments** — `url`, `stopUrls`,
`allowInsecureUrl`, `onEvent` — not one `request` object. That is a recorded
deviation from the brief with a reason: `tauri::ipc::Channel` implements
`CommandArg` and **not** `Deserialize`, so it cannot sit inside a deserialised
struct. The JS wire is exactly what the brief fixed; only the Rust signature
moved.

`dismiss` takes no arguments and closes the window if one is open.

The **one event**, delivered on the per-`show` `Channel` **exactly once**:

```jsonc
{ "outcome": "dismissed" | "stopUrlReached", "reachedUrl": "https://…" | null }
```

There is no `succeeded`, `canceled` or `failed` outcome anywhere on that wire,
because no window may decide what a payment did (D1). `reachedUrl` is
diagnostics; guest-JS reads nothing off it — `resolveAfterStopUrlReached` takes
no URL argument at all, and the signature is the proof.

A per-`show` `Channel` rather than `addPluginListener` is deliberate: a
plugin-wide event stream would make "exactly one event per show" something
guest-JS enforced by correlation instead of something the wire guarantees.

**Every host rejection becomes the fixed `platform_window_failed` error**, and
guest-JS never interpolates the thrown value — a host's message can quote the
URL, and the URL's fragment _is_ the session secret (D6). The native refusal
tokens are `already_open`, `invalid_url`, `insecure_url`, `invalid_arguments`,
`no_presenter` and `channel_send_failed`. Two of those are not in the brief
(`insecure_url`, `invalid_arguments`) and there is no `no_activity` branch on
Android, because Tauri always supplies the Activity.

## Per host, with the fact that will surprise you first

| Host                          | Window                                                                                   | Dismissal signal                    | `stopUrlReached`                                          |
| ----------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------------- |
| Android                       | partial Custom Tab **requested** (90 %, adjustable, close at START) — Chrome declined it | yes — the tab closing               | wired via an exported forwarding Activity; never observed |
| iOS                           | `SFSafariViewController`, `.pageSheet` + `.large()`                                      | yes — Done **and** swipe-away       | **unreachable** (T6)                                      |
| Desktop (macOS/Windows/Linux) | the default browser, `open::that_detached`                                               | **none at all** — `dismiss()` only  | not implemented                                           |
| Plain browser (no Tauri)      | `window.open` popup, address bar visible                                                 | yes — `closed`, polled every 500 ms | n/a — a cross-origin popup's location is unreadable       |

_(Corrected 2026-09-23: the Android row said "partial Custom Tab, 90 %
height" flat. The height is a request a browser may decline, and Chrome
declined it on 2026-09-22 — see the gap list below. vpay's
`docs/flows/tauri-checkout.md` table made the same correction the same day,
vpay#242.)_

- **Android** declares **no `<intent-filter>` of its own.** A hostless `https`
  filter would claim every https URL on the device (harmful on API 21–30,
  inert on 31+), so the merchant declares one for their own verified host
  against `dev.vpay.tauri.checkout.VpayCheckoutAppLinkActivity` with
  `tools:node="merge"` and serves an `assetlinks.json`. The manifest carries
  that snippet verbatim. `minSdk` 21. ~~`jvmTarget = 17` is flagged as a risk
  in `build.gradle.kts` — `tauri-android` itself compiles at 1.8.~~
  **Resolved 2026-09-22:** a real `tauri android build` succeeded with the
  plugin at JVM 17 while `:tauri-android` and the app compiled at 1.8, and
  the documented fallback was **not** applied. The comment stays; the risk
  did not materialise. One Kotlin deprecation warning remains, at
  `VpayCheckoutActivity.kt:349` (`getParcelableArrayListExtra`).
- **iOS** confines UIKit work to `DispatchQueue.main.async` rather than
  `@MainActor`, because Tauri dispatches commands from a background queue
  through the Objective-C runtime, which bypasses actor isolation rather than
  hopping for it. swift-tools 5.9, `.iOS(.v15)`. `allowInsecureUrl` is decoded
  and unused: D6's refusal happens in guest-JS before a host is called.
- **Desktop** is a state machine over a crate-private `BrowserOpener` seam.
  `open::that_detached` — the one shipping implementation — is covered by no
  test and has never executed.
- **The plain-browser host** accepts a `{type:"vpay:complete"}` message only
  when `event.origin` is the page's **own** origin **and** `event.source` is
  the exact popup it opened. Origin alone is not enough; the Flutter web suite
  found a same-origin window could spoof completion on 2026-09-15. `stopUrls`
  and `allowInsecureUrl` are documented as **inapplicable** here rather than
  silently ignored. _(2026-11-17: `@vaam-apps/vpay-stripe-js` began accepting
  vpay's own `vpay:complete` from the checkout origin as its primary channel,
  issue #65. **This host was not changed** — it still accepts only the
  merchant-origin message, i.e. stripe-js's fallback. Changing it is its own
  piece of work with its own T5-style source pin, not a copy of `popup.ts`.)_

## T1–T7, one line and one reason each

| #      | Decision                                                                                   | Because                                                                                                                                              |
| ------ | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **T1** | The state machine is guest-JS; Rust, Kotlin and Swift decide nothing                       | The request included **web**, and on the web there is no Rust — one implementation of D1/D4 on Node beats two, or a wasm build                       |
| **T2** | The crate carries its own empty `[workspace]` and belongs to no workspace                  | `tauri`'s graph (wry, tao, objc2, webkit2gtk) must not enter the root `Cargo.lock`, `cargo deny`, `verify-no-mocks` or `nextest run --workspace`     |
| **T3** | The two reads reuse `@vaam-apps/vpay-stripe-js` rather than a ported client                | One wire, one client: a divergence between two TypeScript clients on the same two routes is invisible until a payer hits it                          |
| **T4** | Desktop opens the default browser and has **no** dismissal signal                          | The Flutter macOS host shipped a focus-regained fake once and removed it on 2026-09-16; "the app regained focus" is not "the payer finished"         |
| **T5** | Outside Tauri the same package is the popup host, origin **and** source pinned             | "web" is a third host, not a second package — and origin alone let a same-origin window spoof completion                                             |
| **T6** | iOS cannot report `stopUrlReached`; the matching code stays, unreachable and labelled      | tauri-v2.11.6's Swift `Plugin` exposes no app-delegate hook, and Tauri's own `deep-link` plugin ships no `ios/`, handling iOS via `RunEvent::Opened` |
| **T7** | No Rust/Kotlin/Swift half is in `just ci` or `just verify`; the TypeScript half already is | The CI image has no `libwebkit2gtk-4.1-dev`, no Android SDK/NDK and no Xcode; adding them is a runner-image change — the maintainer's call           |

## Two traps inherited from the browser client (T3)

- **`CheckoutSession.client_secret` is typed `string` and the server never
  sends it back** (found by the Flutter e2e suite, 2026-09-14). The polling
  credential is `session.payment_intent.client_secret`. Touching
  `session.client_secret` compiles, typechecks, and fails every real
  pre-flight. `the polling credential is the intent's client_secret, never the
session's` is the case that pins it.
- **`loadStripe` accepts an `http://` base URL without complaint.** So
  `VpayCheckout`'s **constructor** refuses a non-`https` `baseUrl` before
  `loadStripe` is ever called, unless `allowInsecureBaseUrl: true` is passed
  by name (D6). It is forwarded to the host as `allowInsecureUrl` rather than
  re-derived from the scheme anywhere.

## Gate and tooling facts that will cost you time

See [tauri-plugin-gate-and-tooling-facts.md](tauri-plugin-gate-and-tooling-facts.md).

## The recipes, and what each actually proves

See [tauri-plugin-gate-and-tooling-facts.md](tauri-plugin-gate-and-tooling-facts.md).

## What has and has not been verified

See [tauri-plugin-gate-and-tooling-facts.md](tauri-plugin-gate-and-tooling-facts.md).

## The example app, the real builds, and the two runs (2026-09-22)

See [tauri-plugin-the-example-app-the.md](tauri-plugin-the-example-app-the.md).

## More

See [tauri-plugin-the-example-app-the.md](tauri-plugin-the-example-app-the.md).
