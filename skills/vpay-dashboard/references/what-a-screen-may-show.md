# What a dashboard screen may and may not show

_Verified against vpay `f885170c` (2026-10-27), the merge of
vaam-apps/vpay#383, for which files and tests still exist; the measurements
below were not re-run, and each keeps the date it was made. **Re-read against
vpay `10f42747` (2026-10-30)** for the passages marked **Corrected
2026-10-30** (what the app renders, the theme control, the imported
components, the story count, the page-list mutation); the rules themselves did
not change. Version-sensitive claims carry the date they became true — see
[VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

> **Since 2026-10-27 no screen renders any data.** #383 deleted every page,
> the shell, the navigation and the loading routes. ~~`frontends/apps/dashboard`
> renders `ConsoleUnavailable` for every path (`SKILL.md`).~~ **Corrected
> 2026-10-30 (vpay#392):** it renders the sign-in screens and an account page
> where vpay serves `human_login`, and `PairedKeyOnly` on `/login` where it does
> not; still no screen renders a payment, a refund or a count. The
> **presentational components survive with their tests and stories**, because
> VP-6b will render them again. The rules below are the rules those
> components already obey and any restored screen must keep. Where a rule was
> about a deleted module, it is struck and dated.

vpay's cardinal rule (nothing may look more finished than it is) has a
specific shape on an operator console, because the failure mode is not a lie in
prose: it is a **populated-looking row**. Every rule below is a case where the
honest answer is an absence, and where a plausible substitute was available and
refused. The notice page is the same rule applied to the whole app: no form
that cannot work and no page that cannot load. _(Since 2026-10-30 that is
`/login`'s three notices, `PairedKeyOnly`, `NotConfigured` and
`SignInUnreachable` in `src/components/login-notices.tsx`: three causes, three
components, and none renders a field. A discovery read that failed is never
shown as "paired key only".)_

## The two named absences

**No "Rail" column on the list.** `GET /dash/v1/payment_intents` returns no
charge, so the only rail-shaped value in that response is
`payment_method_types`, the rails an intent _may_ be confirmed against. The
column (`src/components/payments-table.tsx`) is therefore headed **Methods**.
A "Rail" heading over it would be wrong for every intent that offers two and
was taken by one, and wrong **invisibly**. The detail component has a real
`Rail`, from `charge.provider_code`.

**The masked payer is an em dash, and it is a real `null`.**
~~`charges.payer_ref_masked` is never written by anything (the module doc of
`vpay_api::dash::payment_intents`)~~ — _pending in vpay#406 (issue #79
item 4, 2026-11-17): the confirm path writes it (`+237••••67` on push rails,
`NULL` on `orange_money`), migration `0062` backfills it and a CHECK ties it to
`payer_ref`, and `/dash/v1`'s detail now carries it (asserted: the mask
arrives, the number does not). **The app still renders nothing from
`/dash/v1` until VP-6b**, so no page shows it yet._ `payment-detail.tsx`
renders it **from the column** and never derives it. The only other value that could produce a
mask is the payer's unmasked phone number, and reading that into a staff
surface to make a row look populated is the trade this refuses. The row
exists rather than being omitted so the value appears the day the column is
written. `payment-detail.test.tsx` pins both directions. ~~`dashboard.cy.ts`
walks the list until it finds a payment that **has** a charge before
asserting it.~~ _(Deleted 2026-10-27 with the spec; it is case 9 of the ten
`docs/status/frontend.md` says VP-6b must restore.)_

The **list** has no payer column at all, which is the stronger form of the
same point: there is no field there to be null.

## The general rules these are instances of

| Situation                       | The honest shape                                                                                                                                                                                                                                              |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A column nothing writes         | Render it from the column, show `ABSENT` (`—`, `src/format.ts`), never derive a substitute                                                                                                                                                                    |
| A read that failed              | Hand the refusal to the screen as an `ApiResult` failure (`src/server/api.ts`, `read-failure.tsx`, `src/dash/failure.ts`), never an empty page: an empty list and a refused read look identical on screen unless the screen is told which it got              |
| A status this build cannot name | Render it as **text**, not as a coloured pill: "a green badge on an unfamiliar value is a claim"                                                                                                                                                              |
| A value the wire cannot parse   | Return it verbatim rather than replacing it (`formatIsoInstant`)                                                                                                                                                                                              |
| No `total` from the API         | No page count, no page numbers. Two cursors and nothing else                                                                                                                                                                                                  |
| A field too large for a list    | Omit it and say so. The refunds list did not show `failure_raw` (up to 2 000 characters of a rail's own prose, belonging to a detail read that does not exist)                                                                                                |
| A page nobody can feed          | No page. `src/layout.test.tsx` pins the `page.*` list under `app/`: ~~the notice's alone (2026-10-27)~~ the four sign-in and account pages since 2026-10-30. ~~A slice nobody built: no nav entry.~~ The nav is deleted; the first read page changes the test |

## Status colour has exactly one source

`src/payment-status.ts`'s `PAYMENT_STATUS_SYSTEM` is a `defineStatusSystem`
table and is **the one place** a `PaymentIntent` status is drawn. Its `label`
field reads `@vpay/tokens`'s `statusLabel`, so the operator-facing copy has
one source. `PaymentStatusPill` is `createStatusPill(PAYMENT_STATUS_SYSTEM)`
and takes its tone from that table, never from a local map, so a status cannot
read one colour in the list and another on the detail page.

`statusTone` was **deleted** on 2026-09-12. Do not reintroduce a per-screen
tone map; `verify-ui`'s check 7a-ii refuses a raw status-colour token written
in an app.

**Three more status systems since 2026-10-21 (vaam-apps/vpay#318), still in
`src/status-systems.ts` at `f885170c`:** `REFUND_STATUS_SYSTEM`,
`DELIVERY_STATE_SYSTEM` and `CHECKOUT_STATUS_SYSTEM` (and `RefundStatusPill`,
`DeliveryStatePill`, `CheckoutStatusPill`). The words come from
`@vpay/tokens` (`refundStatusLabel`, `deliveryStateLabel`,
`checkoutStatusLabel`), and each vocabulary is copied from its table's
`CHECK` constraint. So a refund's `succeeded` reads "Refunded" and a
delivery's `pending` reads "Attempt owed". Only a failed refund and an
exhausted delivery are `attention: "loud"`. A value outside the list is still
**text**: `asRefundStatus` and its siblings answer `null`. Add a state to the
`CHECK` constraint and to its token list together, or the new state renders as
plain text.

## The theme

`data-theme` is `dark` on `<html>` and `src/layout.test.tsx` pins it, reading
the registered names (`dark`, `light`) off `@vaam-apps/ui`'s own `theme.css`.
`app/layout.tsx` runs the package's `themeInitScript` as the **first child of
`<body>`** and renders nothing in `<head>`. **Do not move it back into
`<head>`, and do not add a React-rendered child there**: on 2026-10-21 that
broke hydration under Cypress (React #418) and `dashboard.cy.ts` went 17 of
18 red on `master` at `0706cd5` (fixed by vaam-apps/vpay#323).
`suppressHydrationWarning` covers an element's attributes, not its children.
The same file self-hosts Roboto Flex and JetBrains Mono
(`@fontsource-variable/*`).

Whether an unregistered `data-theme` still renders dark on `@vaam-apps/ui`
0.5.0 was **not re-measured** (it did on 0.4.0, measured 2026-09-25 in
headless Chromium). `layout.test.tsx`'s header still says a `data-theme`
naming neither theme "compiles no styling at all", which was measured false on
0.4.0. Pin `dark` and do not rely on the fallback. ~~As of 2026-10-27 no
rendered component offers a theme control: `src/components/theme-toggle.tsx`
survives, and nothing renders it.~~ **Corrected 2026-10-30 (vpay#392):**
`CenteredShell` (the one shell of the login pages, the account page and
`not-found`) renders `ThemeToggle` in the corner, so a person can pick the
light theme before signing in.

## Which components come from `@vaam-apps/ui` (`^0.5.0`)

**Corrected 2026-10-30:** at `10f42747` the same read finds the list below
**plus `Input` and `MoreDetailDrawer`** (the sign-in forms and the bottom
sheets, vpay#392), and the types `IsoDateRange` and `StatusSystem`.

**Imported by the app as of vpay `f885170c` (2026-10-27)**, read off every
`import … from "@vaam-apps/ui"` under `frontends/apps/dashboard/` outside
stories and tests: `Table` and its parts
(`TableHeader`/`TableBody`/`TableRow`/`TableHead`/`TableCell`), `FormField`,
`Button`, `Badge`, `Card`/`CardHeader`/`CardBody`, `InlineBanner`,
`InlineEmptyState`, `Code`, `IdDisplay`, `CopyButton`, `ScreenStack`,
`Skeleton`, `StatTile`, `DetailList`/`DetailRow`, `InstrumentPanel`,
`DateRangePicker` and its parts, `useTheme`, `themeInitScript`,
`createStatusPill`/`defineStatusSystem`.

~~… `Input`, `Separator`, `SideNav`, `ThemeSwitcher` …~~ **Gone 2026-10-27**
with the sign-in forms and the shell: none of the four is imported now
(`SideNav` and `ThemeSwitcher` survive only in comments). _(`Input` is back
since 2026-10-30; the other three are still not imported.)_ The list was right
at `73c3a7cf` (2026-10-21). Earlier lists, from `f68fda09` and `b747e5d5`,
were corrected on this page before and are in its git history.

`InlineBanner` renders **no `role`** where the old `Alert` defaulted to
`role="alert"`, so every site that needs one wraps it and names the role
(~~`ConsoleUnavailable`~~ `PairedKeyOnly` and `NotConfigured`, since
2026-10-30, wrap theirs in `role="status"`).

## Filters, the date picker and the tables

See [what-a-screen-may-show-filters-the-date-picker.md](what-a-screen-may-show-filters-the-date-picker.md).

## The shell, the rail and the account block (deleted 2026-10-27)

See [what-a-screen-may-show-filters-the-date-picker.md](what-a-screen-may-show-filters-the-date-picker.md).

## What this app cannot do (as of 2026-10-27)

See [what-a-screen-may-show-filters-the-date-picker.md](what-a-screen-may-show-filters-the-date-picker.md).

## Testing notes

See [what-a-screen-may-show-filters-the-date-picker.md](what-a-screen-may-show-filters-the-date-picker.md).

## The decisive mutations

See [what-a-screen-may-show-filters-the-date-picker.md](what-a-screen-may-show-filters-the-date-picker.md).
