# The dashboard app today, and the demo stack

Part of the `vpay-dashboard` skill: read [SKILL.md](../SKILL.md) first.

## The app today

The sign-in half is [references/human-login.md](human-login.md).
The presentational components and the pure logic under them survive with
their tests and Storybook stories, because a read page will render them again
(from the app's `README.md`):

| Area                  | Where                                                                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Payments table/detail | `src/components/payments-table.tsx`, `payment-detail.tsx`, `payments-filters.tsx`, `payments-pager.tsx`                                      |
| Procedure lists       | `src/components/procedure-list-view.tsx`, `procedure-table.tsx`, `procedure-pager.tsx`, over `src/dash/procedure-resources.ts`               |
| Query and paging      | `src/payments-query.ts` (cursors, filters, the URLs), `src/dash/procedure-paging.ts`                                                         |
| Words and colour      | `src/format.ts`, `src/payment-status.ts`, `src/status-systems.ts`, from `@vpay/tokens`                                                       |
| Failure shape         | `src/server/api.ts` (`ApiFailure`, the request id, the object types, and the sign-in calls again), `read-failure.tsx`, `src/dash/failure.ts` |
| ~~The notice~~        | ~~`console-unavailable.tsx`~~ deleted 2026-10-30; `PairedKeyOnly` in `src/components/login-notices.tsx`, on `/login` only                    |

`app/healthz/route.ts` survives. It takes no dependency and probes nothing.
Probing `/dash/v1` from it would take the dashboard pod's readiness down with
every `vpay-server` rollout. Do not "improve" it into a deep health check.

**Deleted on 2026-10-27, not hidden**: `app/login/**`, `app/api/**` (the SSO
routes and the BFF), `app/signed-out`, `app/(dash)/**` (every page, screen and
`loading.tsx`), `middleware.ts`, everything under `src/server` but `api.ts`,
the sign-in, TOTP, password, SSO, enrolment, signed-in-bar and app-shell
components, `src/dash`'s providers, readers, `resources.ts` and the
generated-client caller, `src/config`, and `qrcode`. The list is
`docs/status/frontend.md`'s. **Corrected 2026-10-30:** restored by #392/#393,
adapted: `app/login/**`, `app/signed-out`, `app/api/auth/sso/{start,callback}`,
`src/server`'s `cookies`, `csrf`, `pkce`, `oauth`, `gate`, `session`, `actions`,
`enrolment`, `signed-out`, `sso`, `src/config`, the sign-in, TOTP, password,
enrolment, SSO and signed-in-bar components, and `qrcode@1.5.4`. **Still
deleted**: `app/(dash)/**`, `app/api/dash/` (the BFF), `middleware.ts`, the
app shell, `src/dash`'s providers, readers and `resources.ts`, and the
generated-client caller. The honest-absence rules the surviving
components obey (the Methods column, the masked payer, status colour,
skeleton geometry, the a11y gate) are in
[references/what-a-screen-may-show.md](what-a-screen-may-show.md).
**Read it before touching a component or restoring a screen.**

## The demo stack

~~Since 2026-10-27, `just demo-staff` creates `ada@example.test` with **no
credential** and writes the `stf_…` id to `demo_staff_id_file`.~~ **Corrected
2026-10-30 (vpay#394, VPA-5c):** the generated demo overlay serves
`human_login`, so `just demo-staff` keeps the one-time password in
`.e2e/vpay-demo/staff-password.txt` and fails if `staff add` printed an id
instead (a stale overlay). Sign in on **`http://localhost:3000`**, not another
host name: the cookies are `__Host-` and `Secure`. There is no SSO button: no
provider. To read `/dash/v1` by hand you still need a key: read the member's
`stf_…` id from `staff_members`, run `vpay-server staff pair-key`, and use a
client that signs (`docs/runbooks/demo/dashboard-sign-in.md` has the lines).
`demo_dashboard_merchant` (default `shop-merchant-tenant`) picks the tenant
and must move on both `demo-up` and `demo-staff`; `demo_dashboard_port`
(default `3000`) moves the port, and the overlay's `redirect_uri` with it
(~~"no longer tied to a registered `redirect_uri`"~~, true 2026-10-27 to
2026-10-30).
