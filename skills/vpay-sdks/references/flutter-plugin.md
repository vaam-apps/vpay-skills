# `sdks/flutter/vpay_checkout_flutter`

_Verified against vpay `a33aac61` (2026-09-29) for § "What is still not done"; the rest of this page was last read at `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

A **payer** surface, like `@vaam-apps/vpay-stripe-js` — not a third merchant
SDK. It authenticates a payer's _device_ with a publishable key and a
per-session / per-intent `client_secret`, speaks the same `/v1/browser` routes,
and shares no capability row with the merchant tables. It has its own
single-column table in `docs/sdks/parity.md`.

Design: `docs/plans/2026-09-13-flutter-plugin.md` (D1–D9). Decisions:
ADR-0021. Process: `docs/flows/mobile-checkout.md`. `publish_to: none`.

## Three architectures — know which one you are reading about

This package has been rebuilt twice since it shipped. A sentence written for
an earlier build reads as current and is not — check which of these three it
describes before you trust it:

1. **A `WebView`/`WKWebView`** (original design, through 2026-09-15) —
   rendered vpay's hosted checkout page inside the merchant app's own
   process.
2. **The payer's own browser, with a selectable `inApp`/`externalBrowser`
   mode** (2026-09-14, D8) — **cutover 2026-09-16 (D5, revised)**: the mode
   toggle and the `WebView` are both **deleted outright**, not deprecated. A
   partial Custom Tab on Android, `SFSafariViewController` on iOS,
   `NSWorkspace` on macOS, `window.open` on web — the only surface, because a
   `WebView` puts `evaluateJavascript`, the cookie store and a navigation
   delegate inside a process the merchant controls, where a compromised app
   could read a payer's PAN and OTP undetectably.
3. **A native Flutter sheet, `VpayCheckoutSheet`** (#189 lane 2,
   2026-09-17 — **current**). The browser from step 2 does not go away —
   **it stops being the checkout and becomes only the `redirect`-rail
   handler.** MTN's push form and Orange's ready-to-redirect prompt now
   render as Flutter widgets, driven by the session's own server-sent
   `rails` array (#186). This is what the rest of this page describes.
   **Narrowed again on 2026-09-18 (#195, PR #200):** what that browser is
   handed is vpay's own `/c/{cs_id}/redirect` page on the checkout origin,
   never the rail's URL — see "The browser leg is a controlled surface"
   below.

There is no `mode` argument left anywhere in this package. If you see one,
you are reading about architecture 1 or 2.

## What it does now, in order

1. **Pre-flight.** `SheetController` reads the session
   (`GET /v1/browser/checkout/sessions/{cs_id}`), buys the intent's own
   `client_secret`, and gets back `rails` — each rail's `code`, `flow`
   (`push` or `redirect`), `label_key`, an optional `display_name`, and its
   typed fields. **No SDK release is needed for a new rail's fields, flow or
   validation** — only its label falls back to the raw code until the
   catalogue is updated. An unrecognised field type (`"card"` included)
   decodes to `RailFieldKindUnknown` and is never rendered — see "Cards are
   out of scope" below.
2. **Render.** `VpayCheckoutSheet` — reachable through `showVpayCheckoutSheet`
   (a large-detent, draggable `showModalBottomSheet`) or
   `showVpayCheckoutSheetRoute` (a full route) — walks the 14-screen state
   machine ported from `machine.ts`, skipping `select_rail` straight to the
   single rail's entry screen when only one rail is supported. Theming is
   **Material 3 through `VpayCheckoutTheme`** since 2026-09-17 — this said
   "nothing here reads a `VpayCheckoutTheme`" until then. See "Theming" below.
3. **Confirm.** For a `push` rail, `BrowserClient.confirmPaymentIntent`
   (new in this lane) POSTs form-encoded, bracket-nested
   `payment_method_data[type]` / `payment_method_data[<rail>][msisdn]` —
   directly, no rail code branched on in the code that builds the request.
4. **Poll.** `SheetController` polls with lane 1's jittered ladder
   (`poll_jitter.dart`, `[0.75, 1.25] × interval`, now actually wired into a
   controller for the first time) until the intent stops moving. The
   terminal rule is the ported `client.ts:673-679` rule: `succeeded`,
   `canceled`, or `requires_payment_method` **with a `last_payment_error`
   present**. A bare `requires_payment_method` is not terminal — it means
   "never confirmed," not "failed."
5. **Redirect rails hand off, they don't take over — and what they hand off
   is a vpay page, not the rail.** A `flow: "redirect"` rail (Orange) records
   `CheckoutRedirecting` **before** the platform host is ever shown, then
   opens the **same** `VpayCheckoutPlatform` browser host architecture 2
   built. When that resolves (`stopUrlReached` or a dismissal), control
   returns to the sheet's confirming/waiting state; a redirect confirm that
   answers with no `next_action` polls directly, without ever opening a
   window. **Since 2026-09-18 (issue #195, PR #200)** the URL handed to that
   browser is `{checkout_base}/c/{cs_id}/redirect?key=…#{client_secret}`,
   built by `SheetController.redirectLegUrlFor` — **never the rail's own
   URL.** See "The browser leg is a controlled surface" below.
6. **Answer.** One of `VpayCheckoutSucceeded`, `VpayCheckoutFailed`,
   `VpayCheckoutCanceled`, `VpayCheckoutPending`, or `VpayCheckoutUnresolved`
   — unchanged from architecture 2. A sheet dismissed **before any confirm**
   resolves `Unresolved`, never a synthesised `Canceled`; a sheet dismissed
   **mid-payment** (after confirm, intent still moving) polls first (D4) and
   resolves `Pending`, never `Canceled`.

## The design decisions the tests actually pin

- **D1 — the outcome is never read off a URL.** Still true, now proven at
  two layers: `resolveAfterStopUrlReached` takes no URL argument at all (the
  signature itself is the proof, architecture 2), and the sheet's own poll
  is what resolves a push confirm — nothing in `sheet_controller.dart`
  short-circuits on a confirm response.
- **D4 — a dismissal polls before it reports.** `mid-payment (after
confirm, still moving) resolves Pending — never canceled`, `before any
confirm, resolves Unresolved — never canceled`.
- **D2 — stop-URL matching is scheme + host + port + path**, used now only
  by the redirect hand-off (step 5 above). Query and fragment are ignored.
- **D3 — no JavaScript bridge, no native peer added to any page.** Extended,
  not just restated, by architecture 2: the checkout page itself now runs in
  a separate browser process this plugin's code cannot reach at all.
- **D6 — the `client_secret` and the session URL stay out of every error,
  diagnostic and `toString`**, including the generated channel types.
  `SheetController` reads a `client_secret` directly (never a whole session
  URL) the same way `CheckoutController.preflight` already does.
- **A bad or expired link is the uniform 404**, mapped to the same typed
  error the six causes `browser::authenticate` does not distinguish between.

## The browser leg is a controlled surface (#195, PR #200, 2026-09-18)

**The sheet never hands a redirect rail's own URL to the browser.** It opens
`{checkout_base}/c/{cs_id}/redirect?key=…#{session client_secret}`, built by
`SheetController.redirectLegUrlFor`. That vpay page reads the session, reads
the **intent** for the rail's URL, marks the tab as a sheet's redirect leg, and
navigates. `CheckoutRedirectRequired` still carries the rail's URL — that is
what the state means — but `_handOffToBrowser` is not given it, so a crafted
link to a payment origin can never become an open redirect.

> **`SheetController.sessionPageUrlFrom(sessionUrl)` is the only supported
> source of the checkout origin**, and it is `public` rather than
> `@visibleForTesting` for exactly that reason: "the alternative every caller
> reaches for first (`client.baseUrl`) is the wrong origin". `BrowserClient.
baseUrl` is `deployment.public_base_url` — the **API**, which mounts no
> `/c/` route at any prefix (`:8080` in `compose.demo.yml`, against the
> checkout app's `:3080`). The leg shipped built on it, green, because the
> Dart test passed one string as both origins and asserted a URL equally true
> of the right origin and the wrong one. `sessionPageUrlFrom` takes everything
> before the first `?` or `#` of the **server-minted** session URL (`vpay-db`'s
> `hosted_url`), so a deployment path prefix survives it.

Two details that look like sloppiness and are not: the `client_secret` goes
into the fragment **raw**, because `parsePageCredentials` calls
`decodeURIComponent` and percent-encoding would double-decode; and the base is
stripped of trailing slashes only, because `//redirect` is a path segment the
app does not route.

**D2 consequence, and it is a real narrowing.** Stop-URL matching still runs,
but a suppressed return page renders **no "return to the merchant" button**, so
the browser leg can no longer reach one of `stopUrls` by itself. The sheet
therefore resolves a redirect rail on the **dismissal** signal alone — which
D4's poll makes correct regardless, and which is the same signal already called
unverified on every platform. Do not "fix" this by adding a button to the
suppressed screen; that re-creates the duplicate outcome #195 exists to close.

**`sessionPageUrl` is a required parameter of `SheetController`** (2026-09-18),
and every construction must pass it — `test/sheet/sheet_controller_test.dart`
names it 27 times on the merged tree. It is worth knowing why, because it will
happen again: merging #197 and #200 was conflict-free under `git` and the
result **did not compile**. #197 added nine `SheetController(...)`
constructions to that file, #200 made the parameter required, and no line of
either change touched a line of the other — so `git` had nothing to report and
`dart analyze` had nine `missing_required_argument` errors. **A clean merge of
two branches that each passed their own suite is not a compiling tree**, and
nothing in this repository's gates runs Flutter to tell you (D-M3). Run
`just analyze-flutter` after any merge that touches this package.

## Money never touches a float, and the terminal rule is not the obvious one

Two of the bar `frontends/apps/checkout` set that a port loses first if
nobody watches for it, both pinned by name:

- **Money.** `money_format.dart` is built on lane 1's `money.dart` digit
  surgery (ported from `money.ts:46-56`) — `amount / 100.0` is exactly the
  bug this exists to prevent, and the zero-decimal currency table (XAF, XOF,
  JPY, KRW, CLP, VND) is honoured. `a zero-decimal currency (XAF) never
gains a decimal point`, `never touches a float — digit surgery only,
reusing money.dart`.
- **The poll's terminal rule.** `intent_updated on confirming with a
non-terminal intent becomes waiting, carrying the rail` is the case that
  fails first if someone "simplifies" `hasStoppedMoving` back to checking
  only `status`.

## Cards are out of scope — structurally, not by convention

`RailFieldKind.fromJson` cannot represent a card field: an unrecognised
field type decodes to `RailFieldKindUnknown`, which `rails.dart`'s
`railChoices` already refuses to render (lane 1, D9). A native PAN field
would move the integration from PCI **SAQ-A to SAQ-D**; nothing added in
lane 2 changes that boundary, and nothing in the sheet's own code path can
represent a card field even by mistake.

## What has no native analogue, and is dropped by an ADR line, not silently

`frame.ts`/`origins.ts`/`csp.ts`/`entry.ts` — the hosted page's D4/D8
iframe-embedding refusal and the parent `postMessage` protocol — are **not**
ported. A Flutter widget tree has no iframe to be embedded in, no parent
frame to police an origin against, and no `postMessage` channel to gate.
Recorded in ADR-0021's 2026-09-17 addition, not an oversight: those files
still gate a real security property for the hosted page (a different threat
model — an arbitrary embedding site, not a merchant's own app process), and
the sheet's own boundary is D6 above plus D3's continued refusal of a
native-to-page bridge.

## "Remember this number on this device" — page memory (2026-09-17/18)

See [flutter-plugin-remember-this-number-on.md](flutter-plugin-remember-this-number-on.md).

## Theming — Material 3, and the one contract that was reversed

See [flutter-plugin-remember-this-number-on.md](flutter-plugin-remember-this-number-on.md).

## i18n — French default, 74 keys, both locales complete

See [flutter-plugin-remember-this-number-on.md](flutter-plugin-remember-this-number-on.md).

## A real defect this lane's own gate caught — not a unit test (2026-09-17)

See [flutter-plugin-remember-this-number-on.md](flutter-plugin-remember-this-number-on.md).

## Gates, 2026-09-17 (`docs/status/verification/2026-09-17-flutter-native-sheet.md`)

See [flutter-plugin-gates-2026-09-17.md](flutter-plugin-gates-2026-09-17.md).

## Driven by hand, Android only, 2026-09-17

See [flutter-plugin-gates-2026-09-17.md](flutter-plugin-gates-2026-09-17.md).

## What is still not done, honestly

See [flutter-plugin-gates-2026-09-17.md](flutter-plugin-gates-2026-09-17.md).

## More

See [flutter-plugin-gates-2026-09-17.md](flutter-plugin-gates-2026-09-17.md).
