# CrateStack in vpay: the private module, the traps, and the drift

_Verified against vpay `a33aac61` (2026-09-29); the staff-model rows and the
note under the statement table were re-read against vpay `f885170c`
(2026-10-27), and the 2026-10-30 corrections against `10f42747` (2026-10-30). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

`vpay-db` compiles `schemas/vpay.cstack` with CrateStack's
`include_server_schema!` macro
(`cratestack = { package = "cratestack-pg", version = "=0.16.0", features = ["postgres", "envelope", "cose", "mcp"] }`;
`mcp` since 2026-10-27 for the merchant MCP endpoint, vaam-apps/vpay#377; the rest
since 2026-10-26, vaam-apps/vpay#376; ~~`=0.15.0`~~ from 2026-09-29,
vaam-apps/vpay#259; ~~`=0.12.0`~~ before that. Each was a version bump, not a
feature: `schemas/vpay.cstack` needed no edit either time. 0.16.0 turns on
`envelope` and `cose` and links `cratestack-cose`'s Ed25519 stack into
`vpay-server`, **and nothing calls it**: there is no `EnvelopeLayer`, no
`CoseSigner` and no signed transport. In v0.15.0 only `vpay-config`, which parses and
thumbprints registered keys, and `vpay_api::merchant_keys`, the resolver, use
`cratestack-cose`. No request path reaches either. See `vpay-merchant-api`.)

**Claims on this page that name `0.12.0` are measurements of 0.12.0.** vpay
re-measured only some of them at 0.15.0 (below), and every one it did not is
marked **unverified at 0.15.0** where it appears. vpay's own docs, doc comments
and `schemas/vpay.cstack` still say `0.12.0` in dozens of places, as dated
history; that is not a stale pin. The pin is in `Cargo.toml`, `justfile` and
`vpay-db/Cargo.toml`.

**`backends/migrations/*.sql` remains the authoritative schema.** Nothing
generates DDL from the `.cstack` file and it drives no migration. What the
file buys is a second, machine-checked description of the same database and
a query layer for the parts of it that fit.

## What actually runs through it, as of 2026-09-23 (re-confirmed 2026-09-29)

Twenty `model` declarations (nineteen from 2026-09-13, when `Credential`
arrived, until step A added `ManualPayment` on 2026-09-23). **Fourteen** carry
production statements — thirty-six chains, counted on vpay `b747e5d5` as every
generated builder chain in `backends/crates/vpay-db/src/*.rs` outside
`#[cfg(test)]` that ends in one `run(..)` or `run_in_tx(..)`. **Re-checked on
vpay `a33aac61` (2026-09-29):** the twenty `model`s and the per-file counts of
`.run(` / `.run_in_tx(` before the first `#[cfg(test)]` are identical to
`b747e5d5` (the 0.15.0 bump and ADR-0025 to ADR-0027 added no generated
statement — `claim_intent_customer` and the erasure statements are raw
`sqlx`):

| model                        | statements | what                                                                                    |
| ---------------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `DisabledClient`             | 3          | `find_unique`, `upsert`, `delete_many().where_(..)`                                     |
| `Currency`                   | 2          | `find_unique(..).for_update()` then `upsert(..)`, both `run_in_tx` on boot step 4       |
| `Provider`                   | 1          | `upsert(..).run_in_tx` — migration `0033` is what made it possible                      |
| `Event`                      | 1          | the outbox: `update_many(..)` on the fan-out transaction                                |
| `WebhookDelivery`            | 1          | the outbox: `upsert(..).do_nothing()` on the same transaction                           |
| `Customer`                   | 2          | `touch_last_used`'s `update_many`, the hard delete's `delete_many`                      |
| `CheckoutSession`            | 4          | four reads (`find_many`/`find_unique`), no generated write                              |
| `Invoice`                    | 1          | `mark_uncollectible`'s guarded `update_many`                                            |
| `InvoiceItem`                | 1          | `items_for_invoice`, a `find_many`                                                      |
| `ManualPayment`              | 1          | `manual_payment_for_invoice`, a `find_many` (step A, 2026-09-23)                        |
| `StaffMember`                | 5          | every `staff_members` statement                                                         |
| ~~`StaffSession`~~           | ~~7~~      | ~~every `staff_sessions` statement~~ deleted 2026-10-27 (vaam-apps/vpay#383)            |
| ~~`OauthAuthorizationCode`~~ | ~~3~~      | ~~every `oauth_authorization_codes` statement~~ deleted 2026-10-27 (vaam-apps/vpay#383) |
| `Credential`                 | 4          | every `credentials` statement (2026-09-13)                                              |

**Corrected 2026-10-30 (vaam-apps/vpay#388, VPA-2).** The two struck models
are declared again, with `model StaffSsoAttempt`, and their tables are back
(migration `0058`). Per file, before the first `#[cfg(test)]`, at
`10f42747`: `staff_sessions.rs` **7** `.run(`, `authorization_codes.rs` **3**,
`staff_sso_attempts.rs` **4**, `console_keys.rs` **5**, `credentials.rs` **5**
and `staff.rs` **7** (one of `staff.rs`'s seven is the `Credential` create in
the `staff add` transaction, so attribute by accessor, not by file). Those are
`.run(`/`.run_in_tx(` counts, not the chain recount the method asks for. The
model total is **twenty-three** (`MODEL_TABLES`).

**Changed 2026-10-27 and not re-counted here.** vaam-apps/vpay#383 deleted
`model StaffSession` and `model OauthAuthorizationCode` with the staff
sign-in, and migration `0056` dropped their tables. It added `model ConsoleKey`
(`console_keys`), whose repository, `vpay_db::ConsoleKeys`, runs generated
chains (`create`, two `find_many`, one of them on a `starts_with` prefix,
and the revoke's `update_many`), and it rewrote `staff.rs` and `credentials.rs`, so the `StaffMember`
and `Credential` figures above may have moved too. vaam-apps/vpay#380 added
`model EnvelopeNonce` the same day. The model total is still twenty. The table
above is the 2026-09-23 count with the two deleted rows struck: recount by the
method above before quoting any number from it. `schemas/vpay.cstack`'s
header box still lists `StaffSession 7` and `OauthAuthorizationCode 3` at
`f885170c`, so it is stale too. _(2026-10-30: those two figures happen to be
right again after vpay#388; the box's "FOURTEEN OF TWENTY" and its
thirty-six-statement list are not — it names neither `ConsoleKey` nor
`StaffSsoAttempt` at `10f42747`.)_

~~Nineteen `model` declarations, **five** of which carry real queries~~ —
**corrected 2026-09-23.** The five-row table was the figure in
`schemas/vpay.cstack`'s own header box, which said "FIVE" on `b747e5d5`, and it
was wrong from 2026-09-06 (`Customer`) and 2026-09-07 (the rest). vpay's
`docs/status/infrastructure.md` corrected it to twelve of seventeen on
2026-09-10 (issue #87). ~~`docs/reference/vpay-db/cratestack-what-runs-through-it.md`
still carries that 2026-09-10 registry ("thirty-two statements, twelve
tables"), with no `Credential` or `ManualPayment` row.~~ **Corrected
2026-09-29:** both were fixed by vaam-apps/vpay#255 (2026-09-24). The schema's
header box now says "FOURTEEN OF TWENTY MODELS ARE QUERIED" with the same
36-statement per-model list as the table above, and the registry page opens with
a dated banner saying its 2026-09-10 table is a snapshot and giving today's
figures (**36 statements over fourteen tables**, and what moved since). The
page's body is still the 2026-09-10 registry, kept as written. **Recount by the
method above before you quote any of these numbers.**

~~Four whole tables have **every** repository statement on the generated layer,
with no raw `sqlx` in their modules: `staff_members` (5), `staff_sessions`
(7), `oauth_authorization_codes` (3) and `credentials` (4).~~ **Two of those
four tables were dropped on 2026-10-27** (`0056`, vaam-apps/vpay#383):
`staff_sessions` and `oauth_authorization_codes`. Whether `staff_members` and
`credentials` are still generated-only after #383 rewrote their modules was
not re-checked for this note. **Corrected 2026-10-30:** both tables are back
(`0058`, vaam-apps/vpay#388), and at `10f42747` none of `staff.rs`,
`staff_sessions.rs`, `authorization_codes.rs`, `staff_sso_attempts.rs` or
`credentials.rs` calls `sqlx::query*` before its first `#[cfg(test)]` — all
five tables are generated-only, as is `console_keys`'s repository bar its
transaction type. ~~Three … (7),
(6), (3), sixteen of the thirty-two statements~~ _(this said three tables and
7/6/3 — the 2026-09-10 registry's counts; re-measured 2026-09-23.)_

That is a property of migrations `0035` (the staff three) and `0044`
(`credentials`) rather than of ambition. Everything that keeps other tables on
raw `sqlx` was designed out of those four before they were created: no `jsonb`, no `bytea`, no native enum, no `DEFAULT` on
any column a writer names, no `seq` cursor.

**The other six are a design sketch** — `PaymentIntent`, `Charge`,
`Refund`, `LedgerTransaction`, `LedgerEntry`, `RateLimitWindow` (the last
declared since 2026-09-10; `rate_limits.rs` is raw `sqlx`). `model PaymentIntent`,
`model Charge` and `model Refund` in particular carry **no `@@allow` arm at
all**, so every generated read on them answers zero rows — and that is
pinned in that direction on purpose by
`the_three_money_models_answer_no_rows_to_every_action`. The usual hazard is
an `@@allow` going missing; here it is the reverse. An arm added to one of
those three would be a standing permission over `payment_intents`, `charges`
and `refunds` with no caller asking for it, and nothing else in `just ci`
would say a word.

## Why `mod schema` is private, and what keeps it that way

`include_server_schema!` expands to `pub mod cratestack_schema { … }` **at
its invocation site**. The invocation therefore lives in a private
`mod schema;` in `lib.rs` — never `pub mod` — and nothing below it is
re-exported, ever.

At the crate root the same expansion would publish
`vpay_db::cratestack_schema::*` — every model struct, every query delegate
and a whole generated `pub mod axum` — to every consumer of `vpay-db`, **a
wholesale reversal of ADR-0016 standard 5 in a diff that looks like one
line**.

`cargo xtask verify-repositories` has three signals. The first two read
declarations and `impl` headers:

1. a declaration whose body carries a `DB_HANDLE_TYPES` field — `PgPool`,
   `Transaction`, **`Cratestack`**, **`SqlxRuntime`**. The last two were
   added 2026-09-06 and neither contains the word `PgPool`: a
   `struct CsChargeStore { cs: Cratestack }` would have been invisible.
   Matching is on identifier boundaries, which keeps `Cratestack` out of
   `CratestackError` and `CratestackContext`.
2. a type on the right of `impl <Trait> for <T>` where `<Trait>` is a `pub`
   trait `vpay-db` declares.

The third is **textual, and that is not laziness**:

> The module the macro creates **does not exist in any source file**, so the
> two signals above cannot see it, and neither can `cargo doc`'s intra-doc
> link resolution or any lint. `pub use schema::cratestack_schema;` would
> hand `vpay_db::cratestack_schema::Charge` to every consumer, **and this
> gate said `ok` for it until this check landed** — with both original
> signals in place, `pub mod schema;` _and_ `pub use
schema::cratestack_schema;` both printed `ok`.

So the gate also greps for `include_server_schema!` and refuses the module
being made `pub` or named in a `pub use`.

`verify-repositories` strips comments (unlike `verify-no-mocks`), because
`PgRepositories` is a real type with a real reason to be discussed and an
intra-doc link is documentation, not a reach.

## The schema produces a TypeScript client too (since 2026-10-26)

_Since vaam-apps/vpay#371._ `just gen-dash-client` runs
`cratestack generate-typescript` over `schemas/vpay.cstack` into
`frontends/packages/dash-client` (`@vpay/dash-client`), with
`schemas/typescript-client/package.json.j2` overriding that one template so
the package is consumed as TypeScript source (the stock template builds
`dist/` with its own `typescript ^7`). `just check-schema` fails if the
committed tree drifts — and **any** schema edit, a comment included, drifts
it, because `src/runtime.ts` embeds the schema's SHA-256. So an edit to this
file is two commands now: the edit, and `just gen-dash-client`.

The dashboard uses only the client's **procedures**. The generated model
classes target routes nothing mounts (below), and the generator's `--refine`
manifest is deliberately not generated for the same reason; the
`@cratestack/refine` manifest is hand-written over the procedures.

## `procedure_router`, never `router()`

See [cratestack-procedure_router-never-router.md](cratestack-procedure_router-never-router.md).

## Traps that no gate catches

See [cratestack-procedure_router-never-router.md](cratestack-procedure_router-never-router.md).

## The version lockstep

See [cratestack-procedure_router-never-router.md](cratestack-procedure_router-never-router.md).

## The drift test — exact, not a floor

See [cratestack-the-drift-test-exact.md](cratestack-the-drift-test-exact.md).

## What 0.15.0 changed that vpay can see (2026-09-29)

See [cratestack-the-drift-test-exact.md](cratestack-the-drift-test-exact.md).

## The reference pages

See [cratestack-the-drift-test-exact.md](cratestack-the-drift-test-exact.md).
