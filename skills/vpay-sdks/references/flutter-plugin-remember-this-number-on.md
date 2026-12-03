# "Remember this number on this device" — page memory (2026-09-17/18)

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first. It continues [flutter-plugin.md](flutter-plugin.md).

## "Remember this number on this device" — page memory (2026-09-17/18)

`remember_msisdn.dart` is the hosted page's `src/lib/memory.ts` ported to
`shared_preferences` rather than IndexedDB, and the two rules that matter are
the **same**: a 90-day TTL **enforced on read** (`rememberedMsisdnTtl`, the
web's `MEMORY_MAX_AGE_MS`), and a write at **exactly one deliberate moment** —
the payer ticks the box and submits an entry screen. Visiting, choosing a rail
or reading an outcome stores nothing. No PIN, ever. The shared-phone warning
is inside `CheckboxListTile`'s own merged semantics label, not a tooltip.

`VpayRememberedMsisdn` is the class `SheetController` talks to. Two of its
predicates are **not** interchangeable and picking the wrong one is the defect
issue #194 was half made of: `hasRecord()` is true for an expired record too
(the "Forget" button still shows, because an expired record is still something
to forget); `hasActiveRecord()` is the **non-expired** half and is what seeds
`rememberChecked`, because an expired record is nothing the box can truthfully
say the device still remembers. The web agrees by construction —
`parseMemoryRecord` returns `null` for an expired record, so its box is
unticked for one too.

**The read was broken until 2026-09-17 (issue #194, PR #197)** — field empty
and box unticked after a cold relaunch, while "Forget" still rendered. Two
independent defects, neither in the store: the prefill was gated on a screen
transition while `defaultMsisdn` arrives **asynchronously** (so the value
always landed after the one chance to use it), and `rememberChecked` was only
ever set by the payer's own tap. Now the prefill runs on **every** controller
change, guarded by `_msisdnManuallyEdited`, empty text and a
`CheckoutCollectMsisdn` state — a payer editing a prefilled number is never
overridden — and the box seeds **once per sheet** from `hasActiveRecord()`.

**An unticked submit now CLEARS the record** (`submitMsisdn` calls `forget()`),
matching `checkout-client.tsx`'s `rememberOnSubmit -> pageMemory.clear()`.
Without it a payer who unticks and pays still got the number back on the next
relaunch — the very read-back #194 is about. `forgetRemembered` also unticks
the box, matching the web's `onForget -> setRemember(false)`.

> **The ordering bug the review found, and the reason to read this before
> touching `_loadRememberedMsisdn`.** That clear is guarded by
> `_rememberSeeded` so it cannot run before the async seed lands. As first
> written the flag was set **before** awaiting `hasActiveRecord()`, so the
> window it exists to close was open for the whole length of the read: a
> submit inside it saw `_rememberSeeded == true` with `rememberChecked` still
> `false`, took the unticked branch, and **destroyed a record the payer had
> never unticked.** The test that was meant to pin this gated the _first_ of
> the three reads and so proved a window that was never the dangerous one.
> Set the flag **after** the value it announces;
> `_SeedGatedRememberedMsisdnStore` gates the seed's own read and fails on the
> old ordering with `Expected: not null / Actual: <null>`.

### Three named divergences from the web — none of them accidental

1. **No "Last used" badge on the rail picker.** The web marks the remembered
   rail (`screens.tsx`, `data-testid="last-used"`). The sheet's picker is a
   plain `OutlinedButton` per rail. The string exists in **both** locales
   (`i18n.dart`, `memory.last_used`) and **nothing in `lib/` reads it** — so
   this is a gap, not a decision. (Not auto-selecting the remembered rail
   **is** a decision, and matches the web: `lastRail` is "a hint, never a
   preselection".)
2. **No `normalizeCameroonMsisdn` re-validation on read.** The web's
   `parseMemoryRecord` runs `isStoredMsisdn` — `normalizeCameroonMsisdn(v) === v`
   — before a stored number reaches the form. The Flutter read path only
   JSON-decodes and checks the TTL and rail; `normalizeCameroonMsisdn` is
   called at **submit** time only.
3. **`startRedirect` neither writes nor clears**, so the box on a redirect
   rail's entry screen **seeds and reads but persists nothing** — it is
   display-only. The web's `onStartRedirect` is not: it calls
   `rememberOnSubmit(null, rail)`, which writes a rail-only record or clears
   one. #197 made the redirect screen offer the box and the "Forget"
   affordance; it did not give that screen a write.

**And one open defect, left visible rather than claimed closed (2026-09-17).**
`chooseRail` calls `_setState` — and so `notifyListeners()` — **before**
`_loadRememberedMsisdn`, so the widget rebuilds once while `defaultMsisdn`
still holds the previous rail's number. The field is never actively cleared on
a rail switch, so a payer who clears it on rail A, goes back and picks rail B
is prefilled with **rail A's** number. No test covers it and none can today:
rails come from `CheckoutSession.rails` and no fixture or deployment offers two
`push` rails at once (`orange_money` is `redirect` and renders no field).
Reachable in principle — `rails.dart` branches on `RailFlow`, never on a rail
code, so a second push rail needs no client change.

## Theming — Material 3, and the one contract that was reversed

`VpayCheckoutTheme` (`lib/src/sheet/checkout_theme.dart`, exported from the
package root alongside `kVpayCheckoutSheetCornerRadius`) is the only way a
host app changes how the sheet looks. Pass it to `showVpayCheckoutSheet`,
`showVpayCheckoutSheetRoute` or `VpayCheckoutSheet`. Every field has a
default that produces the stock M3 sheet, so `const VpayCheckoutTheme()` and
passing nothing are the same thing.

**The reversal, because a skill that misses it teaches the old rule.** Until
2026-09-17 this package deliberately had _no_ theming surface: the sheet
"inherits `ThemeData`, never a fixed vpay palette", and
`CheckoutPageBranding.primaryColor` was parsed out of
`/.well-known/vpay-checkout` and pointedly **not** rendered. The maintainer
reversed that in vpay#198. What survived the reversal is the part worth
keeping straight: **the sheet still has no palette of its own** — there is no
vpay colour anywhere in it, and every colour it draws is a `ColorScheme`
role. What changed is only _whose_ colour wins.

`resolve(base, {deploymentBrandColor})` decides that, highest first:

| #   | Input                            | Becomes                                                         |
| --- | -------------------------------- | --------------------------------------------------------------- |
| 1   | `colorScheme`                    | used verbatim                                                   |
| 2   | `seedColor`                      | `ColorScheme.fromSeed`                                          |
| 3   | the deployment's `primary_color` | `ColorScheme.fromSeed`, unless `useDeploymentBrandColor: false` |
| 4   | nothing                          | `base.colorScheme` — the host app's, untouched                  |

A host that passes no theme and deploys no brand colour gets exactly the
appearance it had before. The ordering is the point: the deployment's colour
is the _operator's_ brand, and it loses to anything the app developer says
explicitly, because the app developer is the one looking at the screen.
`brightness` defaults to the host's, which is what lets a seeded sheet
respect a dark host without the caller re-deriving it.

The rest of the surface, with its defaults:

| Field                 | Default                               | What it is                                                                                                                                                                                                                                                   |
| --------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sheetCornerRadius`   | `kVpayCheckoutSheetCornerRadius` = 28 | the modal's top corners. 28 and not Material's default because a _system browser sheet_ replaces this one on a redirect rail, and both iOS and Android draw those much rounder — a squarer vpay sheet handing over to a rounder system one reads as a glitch |
| `surfaceCornerRadius` | 16                                    | the amount card, notice and outcome blocks, rail tiles                                                                                                                                                                                                       |
| `fieldCornerRadius`   | 12                                    | the MSISDN field                                                                                                                                                                                                                                             |
| `buttonCornerRadius`  | 16                                    | squarer than M3's stadium on purpose, so the primary action reads as a button beside the rounded tiles                                                                                                                                                       |
| `minimumTapTarget`    | `Size.fromHeight(52)`                 | above both floors (Material 48dp, Apple 44pt) rather than at either — a payer uses this once, one-handed, anxious about money                                                                                                                                |
| `contentPadding`      | `fromLTRB(20, 12, 20, 24)`            | around the scrolling content                                                                                                                                                                                                                                 |
| `filledFields`        | `true`                                | M3-filled MSISDN field; `false` gives outlined, for a host whose every other field is outlined                                                                                                                                                               |
| `textTheme`           | `null`                                | keeps the host's typography — the sheet addresses type through M3 _roles_, never hardcoded sizes                                                                                                                                                             |

`showVpayCheckoutSheet` also still takes `borderRadius`, and it **wins over**
`theme.sheetCornerRadius`: a caller passing it is naming the exact geometry.

**What `resolve` actually installs, and why it is not just colours.**
`useMaterial3` is never set — it has defaulted to `true` since Flutter 3.16
and this package floors at `>=3.47.0`, so setting it would be noise. What the
class supplies is the component theming M3 wants and Flutter does not default
for you: a filled `InputDecorationTheme` with a real shape (without it the
MSISDN field falls back to M2's underline on a host with no theme), the four
button themes carrying `minimumTapTarget` as `minimumSize`, and
`cardTheme.elevation: 0` so a card inside an already-raised bottom sheet does
not read as two stacked elevations.

**A trap this cost a session.** Every private helper in `checkout_sheet.dart`
takes its `BuildContext` from a `Builder` _under_ the installed `Theme`, never
from `State.context`. `State.context` sits **above** that `Theme`, so a helper
reading `Theme.of(this.context)` silently gets the host's scheme and ignores
the seeded one — the sheet is themed in the widget tree and unthemed on
screen. Harmless while the override only carried button sizes; a real bug the
moment it carried a `ColorScheme`.

## i18n — French default, 74 keys, both locales complete

`lib/src/sheet/i18n.dart` carries 74 keys against the page's 75 —
`frontends/apps/checkout/src/i18n/{en,fr}.ts`. The single divergence is
deliberate and asserted by name in `test/sheet/i18n_test.dart`: the page's
`outcome.back_to` / `outcome.back_to_unnamed` collapse into one
`outcome.done`, because a native sheet drawn over the merchant's own app
never took the payer anywhere to come back from. (It was 72/72 until
2026-09-17, when `state.resume_redirect_*` added three to each side.) `VpayLocale.fallback` is
`fr` — defaulting to English would be a regression, because French is
Cameroon's and Orange's language. A rail's `label_key` resolves through the
catalogue; an unknown rail falls back to the deployment's own configured
`display_name`, then its raw code.

## A real defect this lane's own gate caught — not a unit test (2026-09-17)

Every confirm the sheet sent was refused by the real server:
`payment_method_data[type]` never arrived, because `BrowserClient`'s form
encoder percent-encoded the bracket syntax's own structural characters
(`payment_method_data%5Btype%5D`), and `vpay-api`'s form parser
(`backends/crates/vpay-api/src/form.rs`) splits a raw key on the **literal**
`[` before decoding anything. Every assertion in
`test/browser_client_test.dart` had passed regardless, because they read the
request back through `Uri.splitQueryString`, which decodes the whole key
before an assertion ever sees it — green tests, broken product, found only
because the hand-driven walk actually tried to pay. Fixed
(`BrowserClient._bracketKey`); the test now asserts the **literal wire
bytes**, and reverting the fix is confirmed to fail it.

**A related, non-SDK finding from the same walk**: `examples/shop`'s
previously advertised MTN demo number `237600000000` is not a valid
Cameroon mobile number under the server-side `phonenumber` validation the
sheet's confirm now goes through (#186) — `curl` reproduces the same `400`
independent of this SDK. `237671234567` (a real MTN prefix) confirms
cleanly. See "WireMock steering MSISDNs" in `vpay-tooling`'s recipes
reference for the parallel, already-fixed problem in vpay's own chaos-test
fixtures.
