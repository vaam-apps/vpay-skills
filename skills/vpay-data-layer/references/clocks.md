# Which clock writes an instant Postgres will compare

Part of the `vpay-data-layer` skill: read [SKILL.md](../SKILL.md) first.

## Which clock writes an instant Postgres will compare (ADR-0026, 2026-09-23)

_Added 2026-09-29, verified against vpay `a33aac61`; the reference page is `docs/reference/vpay-db/jobs.md` § "One clock: the database's"._ **A repository method that
writes an instant which Postgres will later compare with its own `now()` takes
a `std::time::Duration`, and the statement computes `now() + $delay`. It never
takes an `OffsetDateTime`.** Applied as of `a33aac61`:

| Method                                                                   | Was (until 2026-09-23)                                                           | Is                                                                                                                |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `TxRepositories::enqueue_in_tx(kind, dedupe_key, payload, delay)`        | `run_at: OffsetDateTime`                                                         | `delay: Duration` → `run_at = now() + delay`; `Duration::ZERO` is "due now"                                       |
| `WebhookDeliveries::record_attempt(…, retry_after: Option<Duration>, …)` | `next_attempt_at: Option<OffsetDateTime>`                                        | `now() + retry_after` in the statement that stamps `sent_at`; `None` writes `NULL`                                |
| `Settlement::live_charges_stale_since(stale_after: Duration, limit)`     | `cutoff: OffsetDateTime`                                                         | `updated_at < now() - $stale_after` (`charges.updated_at` is written by `now()`)                                  |
| `Jobs::oldest_runnable_age() -> Option<time::Duration>`                  | `oldest_runnable_run_at() -> Option<OffsetDateTime>` (renamed, not just retyped) | `now() - min(run_at)` subtracted in SQL; sign unchanged, so the gauge still goes negative on a healthy idle queue |

Why it is a signature rule and not a habit: a method with no instant in its
signature cannot be handed the wrong clock, and the compiler is the reviewer.
The alternative — read `SELECT now()` first and pass it — keeps an instant
parameter and costs a round trip. The rest you will trip on:

- **Unsigned on purpose (D3).** `Duration` cannot be negative, so nothing in
  production can enqueue an already-overdue job. A test that needs rows at
  chosen points around the database's clock inserts through the shipping
  enqueue at `ZERO` and then writes `run_at` directly from `SELECT now()`: that
  is a fixture's privilege, not an API.
- **`now()`, not `clock_timestamp()` (D4)**: `now()` is the transaction's start,
  so a job enqueued late in a long fan-out transaction is due from the start —
  only ever earlier than the commit that makes it visible, so it cannot delay
  work; and it makes `run_at` equal the row's `created_at` plus the delay
  exactly.
- **Facts keep the application's clock (D6–D8).** `checkout_sessions.created_at`
  and `expires_at`, `customers.last_used_at` and `anonymized_at`, the invoice
  lifecycle stamps, `due_date`, the `t=` in a webhook signature and every
  `events` body are instants vpay _observed_ and handed to a merchant, a payer
  or a rail. The sweeps over them (`due_for_expiry(now, …)`, `expire_due(now, …)`,
  `Customers::idle_since(horizon, …)`) still take an instant, because both sides
  of each comparison are the application's clock. **Do not move one side alone.**
  The residual is stated by the ADR: such comparisons can still span two
  application hosts. Two more same-class columns were named and left out (D8):
  `oauth_signing_keys.expires_at` and `oauth_client_assertion_jtis.expires_at`.
  _(Updated 2026-10-09, verified against vpay `87166eaf`: the second is concluded.
  ADR-0028, vaam-apps/vpay#271, made `ClientAssertions::delete_expired_client_assertion_jtis`
  take `retain_after_exp: Duration`, with the statement
  `expires_at < now() - ($1::BIGINT * INTERVAL '1 microsecond')` on the database's
  clock, and the worker passes `vpay_worker::CLIENT_ASSERTION_JTI_RETENTION`,
  5 minutes. The column still stores the client's raw `exp`, a fact under D6; the
  horizon is policy, applied once, at deletion. `record_jti` and the migrations did
  not change, and `sql_audit`'s `EXPECTED_ASSERT_SITES` did not move. Why 5 minutes:
  `vpay-merchant-api`. `oauth_signing_keys.expires_at` is untouched and still
  open.)_
- ~~**ADR-0026's status is "Accepted in part"** on vpay `master` at `a33aac61`:
  the rule is the maintainer's, D1–D8 are the implementing agent's and are marked
  as needing confirmation.~~ **Corrected 2026-10-09:** the status is
  `Accepted (2026-10-08)`. The maintainer confirmed D1–D8 on 2026-10-08 and the text
  of D1–D8 is unchanged; the Status block is the only edit, and it reached `master`
  with vaam-apps/vpay#271. D6's list of comparisons against a fact omits one site,
  the checkout confirm gate (`SessionGate::admit_confirm` in
  `backends/crates/vpay-api/src/v1/return_trip.rs`), which compares the
  application's clock with `checkout_sessions.expires_at`: it is on the right side of
  D6's rule, nothing about it changes, and ADR-0028 § "Related findings" records the
  omission in the list, not in the code. See `vpay-conventions` → `adr-index.md`.
- **Tests read "now" off the database too (#254, `d08dafd`).** Fixtures that
  stamp a job and then claim it use `support::db_now(pool)` (integration) or a
  private `db_now` in `vpay-db/tests/repositories.rs`, both `SELECT now()`.
  A host clock in a fixture that `Jobs::claim` then judges is the flake #254
  removed; see `vpay-troubleshooting`.
- **What the tests cannot show:** nothing can set a testcontainer's clock apart
  from the host's, so no test runs a _skewed_ host. The guarantee rests on the
  signatures. `a_job_is_due_at_the_databases_now_plus_its_delay_and_a_zero_delay_claims_at_once`
  proves `run_at - created_at` equals the delay to the microsecond.
