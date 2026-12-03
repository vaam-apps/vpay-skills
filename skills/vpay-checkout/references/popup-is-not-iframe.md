# Popup is not iframe

Part of the `vpay-checkout` skill: read [SKILL.md](../SKILL.md) first.

## Popup is not iframe

A merchant may `window.open(session.url)` instead of framing. That broke the
protocol silently once: **inside a popup `window.parent === window`**, so
`createFrameChannel` returned `null` and vpay said nothing at all to the
merchant's page when the payment finished. The channel now takes a `peer`,
`parent` or `opener`.

|                      | Framed `/e/{id}` | Popup `/c/{id}`               | Top-level `/c/{id}` |
| -------------------- | ---------------- | ----------------------------- | ------------------- |
| Peer                 | `window.parent`  | `window.opener`               | none                |
| An unresolvable peer | **refused**      | renders, no channel           | normal              |
| `vpay:resize`        | yes              | **no** — a popup sizes itself | n/a                 |
| `vpay:redirect`      | yes              | **no**                        | n/a                 |
| `vpay:complete`      | yes              | yes                           | n/a                 |

Three deliberate departures, each a decision and not an omission:

- **No `vpay:redirect` to an opener.** A popup _is_ a top-level browsing
  context and may navigate itself. Asking the opener to navigate would send
  **the merchant's own page** to Orange Money out from under the payer, losing
  the page they expect to come back to.
- **`vpay:complete` is posted at most once per page.** Two moments can reach it
  — the outcome first appearing, and the payer pressing the button. A second
  copy fires a merchant's `onComplete` twice, and a merchant who treats that as
  a cue to create an order creates two.
- **An unresolvable opener is not a refusal.** A hosted page is complete on its
  own; it loses only the ability to _tell_ the opener. The embedded case still
  refuses, because a framed page with no parent has no way to finish at all.

`'*'` appears **nowhere** as a `postMessage` target, and the parent posts
nothing into the frame at all — the child learns its framer's origin from the
CSP vpay served it, not from a message. The strongest form of "never
`postMessage(…, '*')`" is "never `postMessage`".

### Who listens on the opener's side (since 2026-11-17, issue #65, vpay#402)

**Until 2026-11-17 nobody did.** `@vaam-apps/vpay-stripe-js`'s
`openCheckoutPopup` accepted `vpay:complete` only from the merchant's own
origin, so this page's message was posted and dropped, and a popup completed
only when the merchant's `success_url` page called `notifyCheckoutOpener`.
Now the SDK has **two channels**:

- **Primary — this page's own `vpay:complete`**, accepted only from the origin
  of `loadStripe`'s `checkoutBaseUrl` and only from the window the SDK opened.
  Without `checkoutBaseUrl` the primary channel is off.
- **Fallback — the merchant's `success_url` → `notifyCheckoutOpener`**, pinned
  to `completionOrigin` (the merchant's origin by default) as before. It is not
  redundant: when this page cannot pin its opener it opens no channel and, once
  the payer is done, navigates the popup to `success_url`, the only thing left
  that can tell the opener.
- **Deduplicated per checkout session id on the opening window**, so
  `onComplete` fires once whichever arrives first; a message naming a
  _different_ session is not deduplicated against. **One exception:** this page
  also reports `status: "open"` when the payer goes back to the merchant before
  paying. A claim made with status `open` lasts only until the next
  `openCheckoutPopup` on that window, so a reopened session can still complete;
  every other status stays claimed for the life of the opener page.

Both messages are `{type, session, status}` — `CompleteMessage` in
`src/lib/frame.ts` already carried the session id, so **this app did not
change**. The change is in `sdks/stripe-js/src/popup.ts`.

**The merchant's `Referrer-Policy` decides whether the primary channel exists.**
This page pins its opener by matching `document.referrer` against the
registered `checkout_origins`, and refuses rather than guesses on an empty one.
A merchant page served with `no-referrer` (or `same-origin`, which strips a
cross-origin referrer just as completely) gets **no** primary message, and
nothing errors — the popup completes later through the fallback, so the loss is
silent. The requirement is stated in `sdks/stripe-js/README.md` and
`examples/shop` serves `Referrer-Policy: strict-origin-when-cross-origin` on
every route from `next.config.ts` (pinned by `src/referrer-policy.test.ts`). Do
not "harden" the shop to `no-referrer`.

**Proven against stub windows only.** `sdks/stripe-js/src/popup.test.ts` is
**41** cases (27 before #65), every window a stub; no test opens a real popup.
_(On the pull-request branch `docs/flows/browser-checkout.md` and the SDK
README said 39, written before the "reopened `open` session" fix added two;
both say 41 on `master`.)_ **Not changed:** the Tauri plugin's web
host and the Flutter plugin's web platform still ignore this page's message
and complete on the fallback only.

The **return** page resolves its opener by a different rule and has to:
a payer arriving there came from the _rail_, so `document.referrer` names
Orange, not the merchant. It uses `soleOrigin` — exactly one registered
`checkout_origins` entry is the target; with none or with several, **there is
no channel**. And ~~the return page always reports the outcome~~ — **since
2026-09-18 (#195/#200) it is conditional**; see the next section.
