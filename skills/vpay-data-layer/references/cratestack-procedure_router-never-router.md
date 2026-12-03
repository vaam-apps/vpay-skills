# procedure_router, never router()

Part of the `vpay-data-layer` skill: read [SKILL.md](../SKILL.md) first. It continues [cratestack.md](cratestack.md).

## `procedure_router`, never `router()`

The dashboard's read surface mounts `cratestack_schema::axum::procedure_router`.

The generated `router()` **merges `model_router(...)`** — the CRUD CrateStack
generates for every model, creates, updates and deletes included, whether or
not anything routes it. `procedure_router` is the same generated function with
that merge removed. **"Reads only" is expressed by calling a different
generated function rather than by trusting a route table**, and
`no_generated_model_route_is_mounted_only_the_one_procedure_is` probes each
model's paths to prove none matches.

~~**Gap, measured on vpay `b747e5d5` (2026-09-23): the probe covers nineteen of
the twenty models.** Its `MODEL_TABLES: [&str; 19]` has no `manual_payments`.~~
**Closed 2026-09-24 by vaam-apps/vpay#255, which this page's re-verification
prompted.** At `a33aac61` it is `MODEL_TABLES: [(&str, &str); 20]` of
`(model, table)`, and **before any request is sent** the model column is sorted
and compared with `cratestack_schema::MODELS` — the macro's own list of every
`model` in the schema — so a model added and not listed (or listed and no longer
declared) fails the test in both directions. Each of the twenty is probed on two
paths and four methods (160 requests; the count is arithmetic from the loop
bounds, no sabotage run watched it). **What is still hand-written is the table
column:** a wrong table beside a right model would probe the wrong path
(vpay lists `models::<NAME>_MODEL.table_name` as the stricter source it did not
use). **If you add a model, add its `(model, table)` pair in the same commit.**

`dashboard_procedure_router` never calls `crate::persistence::system_context`
— the only place in the crate that can produce a context for which
`is_system()` is true. `resolvers: ()` because the schema declares no
`@computed` field.

**Known-stale prose** (still so at `a33aac61`: `schema.rs` L25 and L362). That
test's name, its inline comment ("the one real
procedure"), and `schema.rs`'s header ("the bodies of this schema's
`procedure` declarations — one today") all say **one**. The schema declares
**five**: `searchPaymentIntents`, `searchRefunds`, `searchWebhookDeliveries`,
`searchCustomers`, `searchCheckoutSessions`, with five body modules under
`src/schema/`. **The code wins.** If you touch that file, fix the sentences.

## Traps that no gate catches

### 1. The table name is derived from the model name — and there is no `@@map`

0.12.0 derived it with
`cratestack_core::route_naming::pluralize(to_snake_case(model))`.
**Unverified at 0.15.0 by source:** vpay's docs name the function only as of
0.12.0. What vpay measured is narrower: the `vpay-db` and Postgres-only integration
suites were run against a throwaway local Postgres 16 after the bump (the
WireMock-dependent suites could not run in that session and rely on CI), and
the relation-joined reads passed unchanged, so no model those suites touch
changed table; and `schema.rs`'s probe still states
`pluralize(to_snake_case(model))` as the rule at `a33aac61`. Treat the rule as
holding and a container-backed test as the proof, as below.

> **`model Staff` reads and writes a table called `staffs`.**

The first draft of migration `0035` created `staff`. Every query answered
`relation "staffs" does not exist`, and **no gate said anything** — not
`cargo build`, not `just check-schema`, not clippy, not any of the `just
verify` gates — until a container-backed test ran.

The model is `StaffMember` and the table is `staff_members`. The Rust trait
is still `vpay_db::Staff`, because it is a trait about staff and not about a
table.

**If you add a model, run a container-backed test against it before you
believe the name.**

### 2. A `procedure` name that collides with a generated method is a compile error

`procedure listPaymentIntents` collides with the generated `list`:

```text
Error: procedure `listPaymentIntents` collides with the generated ...
```

and fails as `error[E0428]`. That is why all five are named `search*`, not
`list*` — a naming convention with a compiler behind it, not a preference.
(`validate/procedure_handler_collisions.rs` upstream.)

### 3. A `procedure` body is hand-written, and that is the point

The macro emits the signature into a `ProcedureRegistry` trait **inside the
private expansion**; vpay writes the body in `src/schema/*.rs`. That is why a
procedure can read `payment_intents` when a generated delegate cannot. It is
also why every body module must be a **child of `mod schema`**, not a
sibling: the trait it implements is private there.

The trait requires exactly **one implementer per schema** (`Payments`, in
`search_payment_intents.rs`). Other body modules contribute a `pub(super)`
free function that `Payments` delegates to — not a second impl.

Tenancy predicates CrateStack's policy language cannot express (it cannot
name the caller's own tenant) live in the **procedure body's own `WHERE`**.

### 4. The grammar has no `@@check(expr)` at 0.12.0 — **unverified at 0.15.0**

vpay's measurement is a `grep -rn '@@check'` over `cratestack-parser` and
`cratestack-migrate` at 0.11.1 and 0.12.0 that found nothing. **vpay did not
repeat it at 0.15.0**: its #259 write-up records only that `cratestack check`
at 0.15.0 accepts `schemas/vpay.cstack` unchanged, and `schemas/vpay.cstack` and
`postgres_smoke.rs` still say "no `@@check(expr)` in the 0.12.0 grammar". Do not
tell anyone the grammar still lacks it, and do not tell them it gained it;
re-run the grep against the 0.15.0 sources before you build on either.

`@db_enforce` promotes only a _single field's_ `@range`/`@length`/`@iso4217`
validator to a CHECK. A cross-column constraint — such as
`supports_partial_refunds ⇒ supports_refunds` — cannot be expressed, and the
`.cstack` file carries a GAP note saying so. The real CHECK lives in
`backends/migrations/0002_create-providers.sql`.

## The version lockstep

Three pins that must move together, because they are one release:

| where                | what                                                                                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `justfile`           | `cratestack_version := "0.16.0"` — what CI installs and `just check-schema` compares against                                                              |
| root `Cargo.toml`    | `cratestack = { package = "cratestack-pg", version = "=0.16.0", … }`, and since 2026-10-26 `cratestack-cose` and `cratestack-core` at `=0.16.0` beside it |
| `vpay-db/Cargo.toml` | `cratestack-codec-json = { version = "=0.16.0" }`                                                                                                         |

_(All three read `0.12.0` until 2026-09-29, vaam-apps/vpay#259. The same bump
repointed both `install-cratestack-cli` steps in `.github/workflows/ci.yml` at
the commit the `v0.15.0` tag points to, `da143158…`, replacing a post-v0.12.0
commit chosen for the CLI-download retry fix; the 0.15.0 action still carries
that retry. `Cargo.lock` moved the twelve `cratestack-*` entries and nothing
else.)_ _(All three moved to `0.16.0` on 2026-10-26, vaam-apps/vpay#376. Both
`install-cratestack-cli` steps now point at `f90ddbfc…`, the commit the
lightweight `v0.16.0` tag names. `Cargo.lock` went from 523 packages to 543,
mostly `cratestack-cose`'s RustCrypto stack: `ed25519-dalek` and `p256` now
appear twice each, once at the older major that `authkestra` and
`jsonwebtoken` bring in.)_

The CLI and the library being the same version is why the two checks cannot
answer about different grammars. The twelve `cratestack-*` packages all
declare `rust-version = "1.98.0"` and are the sole maximum over the whole
graph — which is why the workspace's `rust-version` moved to 1.98 when they
entered it.

`just check-schema` is the seventh gate in `just verify`. It:

- **fails, never skips**, if the `cratestack` CLI is absent ("this is a
  failure, not a skip: nothing checked $schema in this run");
- **warns** on a version mismatch rather than failing, because CI installs
  the pin exactly and CI is the gate of record;
- asserts a `datasource` block exists — **without one, cratestack treats the
  file as client-only, stops applying every database-backed-model rule, and
  still prints `schema OK`**;
- asserts at least `cratestack_min_declarations` (15) model/enum
  declarations — an emptied file type-checks vacuously;
- then runs `cratestack check --schema schemas/vpay.cstack`.

`cargo build` is the second, independent check: the macro parses the file
with `cratestack-parser` and fails the build on anything the CLI would
reject, **and on some things it would not** (composite `@@id`, list-arity
scalars on a database-backed model).
