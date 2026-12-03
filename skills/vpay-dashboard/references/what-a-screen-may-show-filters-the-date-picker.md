# Filters, the date picker and the tables

Part of the `vpay-dashboard` skill: read [SKILL.md](../SKILL.md) first. It continues [what-a-screen-may-show.md](what-a-screen-may-show.md).

## Filters, the date picker and the tables

**Filters are chips that are links (since 2026-10-21).** `FilterChips`
(`src/components/filter-chips.tsx`) renders a single-choice filter as a
`<nav aria-label=…>` of M3 filter chips, each a `next/link` to the filtered
URL, the selected one `aria-current="true"`. The URL stays the only filter
state: a chip works before hydration and a middle click opens the filtered
list in a new tab. Every payments href drops the cursor (`paymentsHref`). The
selected chip and the unselected one are two literal branches, because
`verify-ui` refuses a computed `className`; the selected one is
`primary-container`, the one hue in the theme that is never a status.
~~`ProcedureListScreen` passes the URL's value to the procedure unchanged, so
a value vpay does not know is a `400` naming the field; the procedure lists
take their filters from `src/dash/list-screens.ts`.~~ _(Both deleted
2026-10-27. The `400` naming an unknown filter value is vpay's, and a restored
list should still render it as a refusal, not as an empty list.)_

**The date filter** (`payments-filters.tsx`, since vaam-apps/vpay#258,
2026-09-25) is `DateRangePicker`'s compound parts inside a `FormField`
labelled "Created between". The label's `htmlFor` is the trigger's `id`
(`payments-filter-created`) and the trigger has no `aria-label`, so tests find
it with `getByRole("button", { name: "Created between" })`. A pick is staged:
it reaches the filter only on **Save**, and Cancel, Escape or a press outside
discards it. A start saved alone sends `created_from` only. The trigger is
`w-[calc(25ch+16px+3.5rem)]` (it was `23ch` until 2026-10-21, before the
self-hosted JetBrains Mono): the `16px` and `3.5rem` are kept apart on
purpose, because the rem chrome grows with the browser's default font size
and the 14px value does not. Keep `font-mono` on it, since that sets the font
`ch` is measured in. `max-w-full` caps it at the row. Don't add
`overflow-x-auto` to the filter row. The `FiltersWithRange` (1280×800) and
`FiltersWithRangePhone` (375×812) stories measure it in a real browser.

**`ProcedureTable`** (`src/components/procedure-table.tsx`) is the app's own
shell for the four procedure lists, which differ only in their columns. A
row's id is `IdDisplay`. Its `secondary` flag hides a column below `sm`
through `Table`'s own `hideBelow` prop (`@vaam-apps/ui` 0.5.0); before that it
was two literal branches, because `verify-ui` refuses a computed `className`.
`Table` already wraps itself in `w-full overflow-x-auto`; the flag exists
because an operator who does not know to swipe reads the first two columns as
the whole answer.

**Skeletons survive; the routes that showed them do not.** `ListSkeleton`,
`PaymentsSkeleton` and `PaymentSkeleton` are still in `src/components/`, and
the `PaymentsLoading`, `PaymentsLoadingPhone`, `PaymentLoading` and
`PaymentLoadingPhone` stories still compare their claimed boxes with the real
screen's within 1px at 1280 and 375px and at a 20px root. Text that wraps and
values that decide where a row wraps are invisible copies of the real thing.
An unselected chip's placeholder keeps its transparent border: without it the
`PaymentsLoading` stories fail by 2px a chip. So **a change to a component's
header, description, filter row or panel changes its skeleton in the same
commit.** No skeleton renders an `<h2>`, and the payment's renders no
`data-testid="detail-id"`. ~~Every route under `app/(dash)` has a
`loading.tsx`; `OverviewSkeleton`; `screens.test.tsx` fails if a loading
branch renders `RouteSkeleton`.~~ _(All deleted 2026-10-27.)_

## The shell, the rail and the account block (deleted 2026-10-27)

Kept, struck, because these were the sections an agent most often acted on:

- ~~**The top app bar** (since 2026-10-21): `AppShell` renders a sticky bar
  with the mark, the merchant as a `Badge`, the theme shortcut and, from 640
  to 1279px, `SignedInBar` with Sign out.~~
- ~~**Floating chrome** (since 2026-09-25): below 1280px `SideNav`'s toolbar
  ends in a **More** control opening a modal sheet; the account block
  (`SignedInBar`, a "Theme" caption, `ThemeSwitcher`) is `accountSlot`, mounted
  up to three times, so tests scope to `main` or to the dialog.~~
- ~~**Navigation is a gate**: `DASH_RESOURCES` in `src/dash/resources.ts` is
  the one declaration, and the rail's hrefs are exactly the registry's list
  routes.~~

_(2026-10-30: `signed-in-bar.tsx` is back, rendered by the account page
(`src/components/account-page.tsx`); the top app bar, the rail and the
registry are not.)_

**Deleted 2026-10-27** with `app/(dash)/layout.tsx`, `app-shell.tsx`,
`signed-in-bar.tsx`, `src/dash/resources.ts` and their tests. What survives:
`src/client-navigation.ts` and its test, the guard that decides which plain
`<a>` clicks inside the rail become `router.push` (modified clicks, middle
clicks, `target`, `download` and other origins go to the browser). Nothing
calls it, because there is no rail. A restored rail that renders `SideNav`'s
plain `<a href>` without it is back to a full document load per click, which
#318 measured at about 1.0 to 1.2 s apiece on 2026-10-21.

## What this app cannot do (as of 2026-10-27)

_(This section said "As of vpay `73c3a7cf`" until 2026-10-27, when every
entry in it became a subset of the first.)_

- ~~**Anything at all.** It renders one notice and calls nothing. It cannot
  sign anyone in, list a payment or show a count until VP-6b.~~ **Corrected
  2026-10-30:** it signs a person in where `human_login` is served, and shows
  who they are. **It still cannot list a payment or show a count anywhere**,
  and cannot sign with a key until VP-6b.
- **Anything to a payment, even after VP-6b.** `/dash/v1` refuses every write
  method in the layer, before the router matches: no re-poll, no replay, no
  refund, no annotation, and therefore **no `audit_log`, because there is
  nothing yet to audit**. ADR-0008 gates writes behind that log. If you are
  asked to add a write, that is the conversation, not a route.
- **Any other slice.** Webhook configuration and retries, balances, settings
  and rail health are not built.
- **A list of charges parked in `requires_review`** (issue #96, vpay#403, 2026-11-17,
  recorded as not built in
  `docs/flows/dashboard/status-built-and-not-built.md`). There is nothing to add
  the state to: `/dash/v1` has no charges list and no procedure searches
  charges; `GET /dash/v1/payment_intents` and `searchPaymentIntents` filter by
  **intent** status, and a parked charge's intent is `canceled` like every other
  cancelled intent. `PAYMENT_STATUS_SYSTEM` is intent statuses; the payment
  detail prints `charge.state` as text, so `requires_review` shows only to
  someone who already has the intent id. The regenerated `@vpay/dash-client`
  knows the label (`ChargeStateValues`) and nothing renders it through a pill.
  Building it is a new read with a tenant filter **through the intent**,
  because `charges` has no `merchant_id`. Until then the runbook's SQL
  (`docs/runbooks/charges-requires-review.md`) is the listing. Do not add the
  label to `PAYMENT_STATUS_SYSTEM` — it is not an intent status.
- **The `audit_events` journal** (vpay#404, 2026-11-17). The generated
  client has an `auditEvents` model with no create/update/delete (`@@internal`)
  and, with no `@@allow` arm, its reads answer no rows. The operator query
  surface RFC-0002 D8 asks for is not built anywhere — not here, not on a
  route.
- **Contrast checking in the unit suite.** jsdom computes no paint.
  `src/a11y.test.tsx` runs axe-core's **structural** rules over the root
  layout around ~~the notice~~ a page, over every sign-in screen (since
  2026-10-30) and over the payments list and filters, the
  payment detail (with and without a charge) and the pager. Colour is answered only by
  `pnpm --filter @vpay/dashboard test-storybook`, in a real Chromium.
- **Show a refund's events on the payment timeline.** Read from the code on
  2026-09-23 and untested: refund events are keyed on the `re_…` id, and the
  detail read fetches events for the intent and the charge only (`SKILL.md`).

## Testing notes

`vitest.config.ts` sets `globals: false`, so Testing Library does **not**
register its own cleanup; `vitest.setup.ts` calls `afterEach(cleanup)`
explicitly. Without it every render in a file accumulates in one
`document.body` and `getByRole` finds the previous test's copy of a control.

`src/a11y-gate.test.ts` is the twin of the checkout's. It pins both
suppression lists (`SUPPRESSED_STORIES`, `SUPPRESSED_RULES`) as **empty**
(still true at `f885170c`): no story may disable an axe rule or carry a
`parameters` override, so a story's viewport or theme goes in story-level
`globals`, and a reviewed exception has to be written into the test's two
lists. The history of the one suppression it once carried (`landmark-unique`,
for vaam-apps/ui#16, a `SideNav` defect fixed in `@vaam-apps/ui` 0.4.0) is in
this page's git history; the `Shell*` stories that proved the fix were deleted
with the shell on 2026-10-27.

The dashboard's Storybook has **20 stories as of vpay `f885170c`**
(2026-10-27), 3 of them `light`, all over surviving components (payments
table, filters, chips, pagers, detail, skeletons, a read failure, the timeline
gap). It had 36 at `73c3a7cf`. **Corrected 2026-10-30:** `grep '^export
const'` over `dashboard-screens.stories.tsx` at `10f42747` finds **39**, ten
named `…Light`; the new ones are the sign-in, SSO, notice, password-change,
enrolment, account and mint-refused screens (#392, #393). Counted, not run. The stories are bound to the same
`src/testing/fixtures.ts` `a11y.test.tsx` renders, so a component cannot gain
a story without a test already covering it.

## The decisive mutations

Each was applied to the tree, the suite run, and the mutation reverted, when
the row was written. None has been re-run for this restamp.

| Mutation                                                               | Fails                                                                                                                    |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| A `page.*` under `app/` beyond the pinned list (since 2026-10-27)      | `src/layout.test.tsx` (named "the app has the pages the sign-in needs, and no others" since 2026-10-30; not re-run here) |
| `pageCursors` reads `has_more` the same way in both directions         | `src/payments-query.test.ts`, twice                                                                                      |
| `inAppNavigationTarget` drops its origin or modifier-key guards (#318) | `src/client-navigation.test.ts`                                                                                          |

Struck 2026-10-27, because the code and the test are both deleted. A restored
equivalent needs a new mutation and a new row. _(2026-10-30: `cookies.test.ts`
and `oauth.test.ts` exist again with the restored sign-in, vpay#392; the two
mutations were not re-applied for this page, so their rows stay struck. The
BFF, `middleware`, `AppShell` and `readOverview` rows stay struck because
their code is still deleted.)_

| Mutation                                                                         | Failed                                           |
| -------------------------------------------------------------------------------- | ------------------------------------------------ |
| ~~`COOKIE_ATTRIBUTES.httpOnly` → `false`~~                                       | ~~`src/server/cookies.test.ts`~~                 |
| ~~Exchange a _fresh_ PKCE verifier rather than the one the challenge came from~~ | ~~`src/server/oauth.test.ts`~~                   |
| ~~A nav entry for a page nobody wrote~~                                          | ~~`src/layout.test.tsx`, twice~~                 |
| ~~The BFF reads the session cookie **after** the upstream read~~                 | ~~`src/server/bff.test.ts`, twice~~              |
| ~~`apiIsSameOrigin` drops its `originIsAllowed` call~~                           | ~~`src/server/bff.test.ts`, twice~~              |
| ~~The BFF serves the parsed upstream document instead of the named fields~~      | ~~`src/server/bff.test.ts`~~                     |
| ~~`middleware` returns `NextResponse.next()` unconditionally~~                   | ~~`middleware.test.ts`, three times~~            |
| ~~`apiIsSameOrigin` drops its `Sec-Fetch-Site` comparison~~                      | ~~`dashboard.cy.ts`'s frame case, in a browser~~ |
| ~~`AppShell` loses the rail's `onClick` (#318)~~                                 | ~~`src/components/app-shell.test.tsx`~~          |
| ~~`readOverview`'s failure branch becomes `{ ok: true, value: 0 }` (#318)~~      | ~~`src/dash/overview.test.ts`~~                  |

The last row's rule outlives its test: **a refused count stays refused, drawn
as a dash, never a `0`**, and nothing is summed or estimated. A restored
Overview must keep both, and needs a new test that fails when either breaks.
