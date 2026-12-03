# Two schemas, one of them authoritative

Part of the `vpay-data-layer` skill: read [SKILL.md](../SKILL.md) first.

## Two schemas, one of them authoritative

**`backends/migrations/*.sql` is the schema.** 48 files as of 2026-09-16 —
this page said **44** until `0045`–`0048` landed the same day (RFC-0003,
vpay#178); `0045` adds `ledger_entries.merchant_id`, `0046` widens the ledger
id, and `0047`–`0048` are comment-only corrections to `refunds`. **49 since
vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251)**:
`0049_manual-payments.sql` adds `invoices.paid_out_of_band` and the
`manual_payments` table — see below. Counted
off the directory, which is the only authority (`cargo xtask
verify-migrations` printed 49 on `b747e5d5`): they are applied in filename
order by `sqlx::migrate!("../../migrations")` from
`vpay_db::migrations::Migrations::run_migrations`, which every mode of the one
`vpay-server` binary — `serve`, `worker`, `staff add` — calls at boot through
`vpay_api::boot::open_migrated_database`, and every container-backed suite
runs. _(This said "which both binaries call" until 2026-09-23; there has been
one binary since 2026-09-07, issue #77. `open_migrated_database`'s doc
comment was fixed by vaam-apps/vpay#255 on 2026-09-24; other doc comments and
comments in shipped files still say "both binaries" as of `a33aac61` —
`vpay-db`'s `config_reconcile.rs`, `lock_keys.rs` and `repository.rs`, and
`0032`'s SQL comment, which is shipped and may not be edited. I found no
"both binaries" in `backends/migrations/README.md`, which this page named
alongside them until 2026-09-29.)_

`schemas/vpay.cstack` is a **second, partial** description of the same
database. It compiles into `vpay-db` on every build, so a syntax or type
error there is a build failure. But:

> **Compiled is not used — for six of its twenty models.** As of vpay
> `b747e5d5` (2026-09-23; re-confirmed identical at `a33aac61`, 2026-09-29),
> **fourteen** models carry production statements,
> thirty-six between them: `DisabledClient`, `Currency`, `Provider`, `Event`,
> `WebhookDelivery` (all since 2026-09-06), `Customer` (2026-09-06),
> `CheckoutSession`, `Invoice`, `InvoiceItem`, `StaffMember`, `StaffSession`,
> `OauthAuthorizationCode` (2026-09-07), `Credential` (2026-09-13) and
> `ManualPayment` (one read, 2026-09-23, step A). **Six carry none** —
> `PaymentIntent`, `Charge`, `Refund`, `LedgerTransaction`, `LedgerEntry`,
> `RateLimitWindow` — and those are the design sketch: type-checked by a
> compiler as well as by the CLI, read and written by no code, and several
> **do not match the live table at all**.
>
> **Changed 2026-10-27 and not re-counted here.** vaam-apps/vpay#383 deleted
> `model StaffSession` and `model OauthAuthorizationCode` (seven and three of
> the thirty-six statements) with the staff sign-in, and added
> `model ConsoleKey`, whose statements run through `vpay_db::ConsoleKeys`;
> vaam-apps/vpay#380 had added `model EnvelopeNonce` the same day. The model
> total is still twenty (`MODEL_TABLES` in `vpay-db`'s `schema.rs`). The
> fourteen above, and the `.cstack` file's own header box, which at
> `f885170c` still lists `StaffSession 7` and `OauthAuthorizationCode 3`, are
> stale: re-derive the count as below.
>
> **Corrected 2026-10-30 (vaam-apps/vpay#388, VPA-2, merged 2026-10-29).**
> Migration `0058` recreates the three sign-in tables and the models came back:
> `StaffSession`, `OauthAuthorizationCode` and `StaffSsoAttempt` are declared
> again, and **`MODEL_TABLES` lists twenty-three** (20 at `f885170c`). Their
> repositories (`StaffSessions`, `StaffSsoAttempts`, `AuthorizationCodes`)
> are generated-only and implemented only by `PgRepositories`; since vpay#390
> (and #391 for SSO attempts) the served `human_login` calls them. By a
> grep of accessor calls in non-test `vpay-db` code at `10f42747` — **not** the
> chain recount below — sixteen models are used and seven are not: the six
> above plus `EnvelopeNonce` (its repository is raw `sqlx`). The header box
> still says "FOURTEEN OF TWENTY MODELS ARE QUERIED" at `10f42747`, so it is
> stale in the other direction now.
>
> ~~Of its nineteen models … **five** carry real queries … Every other model is
> a design sketch.~~ **Corrected 2026-09-23.** "Five" had been wrong since
> 2026-09-06, when `Customer` joined the first five the same day — it was the
> figure in `schemas/vpay.cstack`'s own header box, which said it on
> `b747e5d5` and ~~still says it~~ says "FOURTEEN OF TWENTY MODELS ARE QUERIED"
> since vaam-apps/vpay#255 (2026-09-24); vpay's `docs/status/infrastructure.md`
> corrected it to "twelve of seventeen" on 2026-09-10 (issue #87), before
> `Credential` and `ManualPayment` arrived. **Re-derive it rather than trust
> any of these numbers**: count the `find_unique`/`find_many`/`create`/
> `upsert`/`update_many`/`delete_many` chains in
> `backends/crates/vpay-db/src/*.rs` outside `#[cfg(test)]` that end in one
> `run(..)` or `run_in_tx(..)`, attributed to the accessor's model. The five
> `procedure search*` bodies under `src/schema/` are hand-written SQL and do
> not count.

Nothing generates DDL from the `.cstack` file and it drives no migration. The
gap between the two is **counted, not closed** — ~~190 pending changes over 25
relations as of migration 0044~~, which this page said until 2026-09-23 and
which had been stale since 2026-09-15: `0045` and `0046` moved it to 192 and
then **194 over 25**, the value on `master` before step A. **201 over 26
relations since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251)**,
19 unmappable columns unmoved — `EXPECTED_DRIFT_CHANGES`,
`EXPECTED_DRIFTED_RELATIONS` and `EXPECTED_UNMAPPABLE_COLUMNS` in
`postgres_smoke.rs`, ~~measured at cratestack 0.12.0 and unchanged on vpay
`master` at `b747e5d5`~~ **re-measured at cratestack 0.15.0 on 2026-09-29 and
unmoved** (vaam-apps/vpay#259: the CLI reports 201 changes across 26 tables,
the constant the test already asserted). **209 over 28, with 20 unmappable
columns, since migration `0053` (2026-10-23)**, measured at 0.15.0; it went
through 206 over 27 with `0050` (`staff_sso_attempts`, 2026-10-20), which this
page did not record. **209 over 27, 20 unmappable, since migration `0056`
(2026-10-27, vaam-apps/vpay#383)**, which drops `staff_sessions`,
`oauth_authorization_codes` and `staff_sso_attempts` and creates
`console_keys`. The constant on `master` just before it was 214 over 29, a
step (through `0055`, `envelope_nonces`, vaam-apps/vpay#380) this page did not
record either. These are the test's constants at `f885170c`, read and not
re-measured. **221 over 30, 20 unmappable, since migration `0058`
(vaam-apps/vpay#388, measured 2026-10-28, merged 2026-10-29)**: the three
tables' 13 lines come back and `credentials_password_and_totp_are_retired`'s
one goes (209 + 13 − 1), read off the constants and their note at
`10f42747`, not re-measured here. _(2026-11-17, verified at `c3358352`: **232 over 31, 20 unmappable, since
migrations `0060`/`0061`** (vpay#404) for `audit_events` and
`window_expires_at`, and `AuditEvent` is the 24th `MODEL_TABLES` entry — an
`@@internal` create/update/delete model with no `@@allow` arm, so the generated
layer reads no rows and offers no writes; `vpay_db::audit_events` is
hand-written SQL. `0059` (vpay#403) moved nothing: a CHECK value and a `.cstack`
enum label (`ChargeState.requires_review`) the report does not count. `0062`
(vpay#406, pending) moves nothing either.)_ `0053`'s three lines are `charges.method_type`
undeclared, its CHECK `method_type_is_known`, and the undeclared table
`routing_decisions`, whose `considered` is the 20th unmappable column (`jsonb`).
**212 over 28 since migration `0054` (2026-10-24), measured.** The change was
written without Docker, so the number was predicted first; CI's
`postgres_smoke` run then reported exactly 212. The three new lines are
`payment_intents.charge_rail` and `charge_method_type` undeclared, and the
single-column CHECK `charge_method_type_is_known`. The two-column
`charge_method_type_needs_a_rail` and the foreign key are not introspected,
so the two-column CHECK goes in the test's multi-column list instead. Leaving
it out of that list is what failed CI's first measurement, not the count.
Read the constant on `master` before quoting the number.
See [references/cratestack.md](cratestack.md) — in particular for which
0.12.0 claims about _why_ the totals look like that are **unverified at 0.15.0**.
