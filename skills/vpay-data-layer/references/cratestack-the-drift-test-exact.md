# The drift test — exact, not a floor

Part of the `vpay-data-layer` skill: read [SKILL.md](../SKILL.md) first. It continues [cratestack.md](cratestack.md).

## The drift test — exact, not a floor

`the_cstack_schema_drifts_from_the_migrations_by_a_measured_amount` in
`backends/tests/integration/tests/postgres_smoke.rs` runs
`cratestack migrate baseline --strict` against a real, fully migrated vpay
Postgres. `--strict` inverts the exit condition (fail non-zero, no writes, if
any drift is found), which is what makes an adoption tool usable as a
measurement. vpay is **not** adopting anything.

It asserts `exit code == 1` — a zero exit would mean schema and migrations
agree, the one outcome it must not silently accept — and then three
`assert_eq!`s, exact and not floors:

| constant                      | value (2026-09-16) | what it pins                                    |
| ----------------------------- | ------------------ | ----------------------------------------------- |
| `EXPECTED_DRIFT_CHANGES`      | **190**            | total pending changes                           |
| `EXPECTED_DRIFTED_RELATIONS`  | **25**             | tables/views the drift is spread over           |
| `EXPECTED_UNMAPPABLE_COLUMNS` | (pinned)           | live columns cratestack **declines to compare** |

**Moved since that column, 2026-09-23:** 190 → 192 → **194** on 2026-09-15
(migrations `0045`, `0046`; `master` before step A), then 194 → 199 → **201**
over **26** relations since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251), with `EXPECTED_UNMAPPABLE_COLUMNS` at **19**, unmoved. The step A
+7 is five `manual_payments` lines (four hand-named single-column CHECKs and
the permanent `method` type line), one `records_an_out_of_band_payment` CHECK
line, and one undeclarable `invoices_payment_record_key` index line; the
composite foreign key costs nothing, because 0.12.0 introspects none
(**unverified at 0.15.0** — see below). It was
derived from the shape first while the host's Docker was down and then
measured — the order this test is built to force. `docs/status/cratestack.md`
has the derivation.

**Re-measured at 0.15.0 on 2026-09-29 (vaam-apps/vpay#259):** the 0.15.0 CLI's
`migrate baseline --strict` reports **201 changes across 26 tables**, "the
constant it already asserted: the bump moved the count not at all", and
`EXPECTED_UNMAPPABLE_COLUMNS` is still `19` in the test. So the constants above
are the 0.15.0 ones too. **At 0.16.0 (2026-10-26, vaam-apps/vpay#376) the test
pins 212 changes across 28 tables/views and 20 unmappable columns**
(`EXPECTED_DRIFT_CHANGES`, `EXPECTED_DRIFTED_RELATIONS`,
`EXPECTED_UNMAPPABLE_COLUMNS` in `postgres_smoke.rs`). The bump itself moved
nothing: the 0.16.0 CLI reported those same pinned totals. The growth since
2026-09-29 came from schema and migration changes made in between, not from
either bump. That is a measurement of the _totals_. It does not
re-prove the 0.12.0 statements about _why_ those totals have the shape they have
(foreign keys not introspected; `jsonb`/`bytea`/`int2`/`int4` not read back).
A total that did not move is consistent with those statements and does not
establish them: if a later cratestack starts introspecting foreign keys, the
count moves by the number of `.cstack`-declared relations and this test is what
tells you.

Plus the **exact sorted set** of tables the live database has and the schema
does not.

Why all four:

- 85 changes in three relations and 85 over sixteen are different facts, and
  only one is true. The relation count moving and the change count moving
  mean **different things**.
- The table-set assertion exists because the count alone was proven
  insufficient: adding a `DisabledClient` model swapped one change for
  another ("table … is not declared" out, "column default value differs" in)
  and the total stayed at exactly 86. **A whole table entering the schema was
  invisible to the change count.** This assertion caught it.
- `EXPECTED_UNMAPPABLE_COLUMNS` is a **blind spot in the measurement
  itself**: those columns are excluded from the comparison, so the drift on
  them is unmeasured. Every one is a `jsonb`, a `bytea` or an `int2`/`int4`.
  `jsonb` and `bytea` do not round-trip at 0.12.0 (**unverified at 0.15.0**; the
  constant did not move across the bump), so it cannot reach zero by
  schema work alone. **If it grows, the report is comparing less than it was,
  and the change count can fall for a reason that has nothing to do with the
  schema improving.**

> **A commit that grows the schema and leaves these constants alone has
> changed the schema without measuring the change.** The test failing is the
> intended way to find that out.

Migration `0033` moved the count by **zero, and had to**: a column default
costs drift only when the two sides disagree, so dropping the five
`@default(...)` from the `.cstack` file _without_ that migration would have
made it 89.

The test prints the CLI version it ran under and **warns** (does not fail) on
a mismatch with the justfile pin — measured 2026-09-05, a shim printing
`cratestack 9.9.9-review-fake` ran the whole measurement and said nothing.
Whether that should fail instead is a maintainer's call, left open.

It also writes to an `--out-dir` **outside the checkout**, created empty
first, so "`--strict` wrote nothing" is an assertion about a directory that
exists rather than one that may never have been reached.

## What 0.15.0 changed that vpay can see (2026-09-29)

One behaviour change reaches vpay, and it **reverses a trap this page's earlier
versions did not list because vpay's docs had it as a known limitation**:

- **Policy reads run on the caller's transaction (cratestack #1117).** A write's
  update-policy re-check used to take its own connection from the pool
  (`row_passes_update_policy(runtime.pool(), …)`); it now reads on the
  connection the write runs on. The visible effect in vpay: a repeat
  `WebhookDeliveries::create_in_tx` for one `(event_id, endpoint_id)` **inside
  one still-open transaction** now answers `Ok(None)` — as a committed-row repeat
  always did, and as the raw `INSERT … ON CONFLICT DO NOTHING` it replaced did —
  ~~and `PersistenceError::Denied` (`"forbidden: update policy denied this
upsert"`) from 2026-09-06 until 0.15.0~~. `create_in_tx`'s at-least-once
  contract is unconditional again. The tripwire test is renamed
  `a_repeat_creation_inside_one_transaction_is_reported_missing_like_a_committed_one`
  and asserts the new answer (and the unchanged committed-row `None`). Nothing in
  vpay reached the old refusal: duplicate webhook endpoint ids are refused at
  boot and deduped, so no production behaviour moved. **If you read a claim
  elsewhere that a same-transaction repeat is `Denied`, it is a 0.12.0 claim.**
- **`.do_nothing()` holds one connection, not two.** The `MAX_CONNECTIONS / 2`
  ceiling on `--worker-concurrency` (the boot guard, its integration test and
  the chart's `"worker-concurrency-pool"` literal) was derived from two. It was
  **left alone on purpose**: it is now the conservative reading rather than a
  tight one, and loosening it is a behaviour change for its own PR (vpay's
  `pool.rs`). Do not "fix" the ceiling in passing.
- **No schema edit and no gate moved.** `cratestack check` accepts the schema
  unchanged (29 model/enum declarations as of 2026-09-29), `just check-schema`,
  `just verify` (fifteen gates), `just deny`, `just clippy` and `just test-doc`
  were run on 2026-09-29 (vpay's status page lists them as run and says
  every other gate is unchanged by the bump); the drift total did not move.

What was **not** run in the session that made the bump, and so rests on CI: every
suite that needs a WireMock or receiver container (`checkout_sessions`,
`refunds`, `webhooks`, `worker_recovery`, `confirm_rails`, `provider_callback`,
`browser_checkout`, `account_holders`, `worker_e2e`, most of `worker_kill9`),
`vpay-tests-conformance`, and `vpay-server`'s `cli` suite. The Postgres-only
suites ran against a throwaway local Postgres 16 under a temporary, uncommitted
patch to the container helpers. Source: vpay `docs/status/cratestack.md`,
"CrateStack 0.12.0 → 0.15.0 (2026-09-29)".

## The reference pages

`docs/reference/vpay-db/cratestack.md` plus four siblings
(`cratestack-what-runs-through-it.md`,
`cratestack-currencies-and-providers.md`, `cratestack-money-tables.md`,
`cratestack-procedure.md`). Moved out of a 3 330-line
`docs/reference/vpay-db.md` on 2026-09-11 and **deliberately left unedited**
— every dated measurement, struck-through claim and correction is there as
written, because "this said X until date Y and was wrong" is the only signal
a reader has about which sentences have been checked recently.

Its headline number, "thirty-two statements over twelve tables", was itself
corrected on 2026-09-10 (issue #87) from two contradictory figures written in
consecutive sentences on branches that did not see each other. Read the
running totals in that page as the history of what each change _said_, not as
arithmetic that adds up to today.
