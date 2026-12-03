# Notes on ADRs 0025 to 0029

Part of the `vpay-conventions` skill: read [SKILL.md](../SKILL.md) first. It continues [adr-index.md](adr-index.md).

### Notes on 0025–0028 (0025–0027 added 2026-09-29 against vpay `a33aac61`; the 0026 bullet corrected and 0028 added 2026-10-09 against `87166eaf`)

- **0025** — the write is a compare-and-swap on `customer_id IS NULL`
  (`claim_intent_customer`, in the session insert's own transaction), so a second
  session naming another customer is the existing `400` naming `customer`, and of
  two concurrent creates exactly one wins. It answers ADR-0024's open question 3
  **without editing ADR-0024**, which still reads "Still open" because ADRs are
  immutable. **No backfill**: rows from before 2026-09-23 stay inconsistent across
  the three `customer=` filters, because a backfill would have to guess between
  sessions that named different payers. It left open whether erasure should go
  through `checkout_sessions.customer_id`; ADR-0027 answers that.
- **0026** — the rule ("the database's clock must be the one clock for anything
  the database compares") is the maintainer's decision. **D1–D8** are how the
  implementing agent applied it, and the ADR said the boundaries — which instants
  are scheduling and which are facts (D6), and what was left out (D8) — "need the
  maintainer's confirmation in review". ~~The status line on vpay `master` at
  `a33aac61` still reads "Accepted in part"; a vpay PR confirming it was in flight
  when this page was written, so do not describe D1–D8 as maintainer-decided until
  `master` says so.~~ **Corrected 2026-10-09:** the status line now reads
  `Accepted (2026-10-08)`. The maintainer confirmed D1–D8 on 2026-10-08, after
  vaam-apps/vpay#256 merged, and the text of D1–D8 is unchanged. The edit reached
  `master` with vaam-apps/vpay#271 and touched the Status block only; the ADR is
  otherwise as it was, so "immutable" survives. Two findings from the review that
  preceded the confirmation are recorded in ADR-0028 rather than in ADR-0026: D8's
  `jti` item is concluded there, and **D6's list of comparisons omits the checkout
  confirm gate**. Applied: `enqueue_in_tx`, `record_attempt` and
  `live_charges_stale_since` take a `Duration` and SQL computes `now() ± $d`;
  `oldest_runnable_run_at` became `oldest_runnable_age`. Facts
  (`checkout_sessions.created_at`/`expires_at`, `customers.last_used_at`, the `t=`
  in a webhook signature) keep the application's clock. Two same-class columns were
  named and left out (D8): `oauth_signing_keys.expires_at` and
  `oauth_client_assertion_jtis.expires_at`. _(Since 2026-10-09 the second is
  concluded by ADR-0028 and takes a `Duration` too. `oauth_signing_keys.expires_at`
  is untouched and still open.)_
- **0027** — the guard is the intent's own customer being `NULL` or the erased one;
  an old intent whose sessions named two payers is redacted by either payer's
  erasure; a session create takes `FOR SHARE` on its customer **before** the
  intent (the old order deadlocked with erasure, `40P01`) and refuses a just-erased
  customer with `409`; erasure writes nothing onto the intent.
- **0028** — the defect: `authkestra-op` 0.7.1's `verify_client_assertion` leaves
  `jsonwebtoken`'s default **60 s leeway** (vpay cannot set it; the dependency was
  pinned `=0.7.1`, and is `=0.13.1` since 2026-10-26 with the leeway unchanged), and the comparison is on whole seconds, so an assertion is
  accepted for up to **61 s after its `exp`**. The hourly `sweep_expired` used to
  delete `oauth_client_assertion_jtis` rows at `expires_at < now()`, with
  `expires_at` the client's raw `exp`. A sweep landing inside those 61 s deleted the
  `jti` of an assertion the API still accepted, and a captured, **already-spent**
  assertion could be replayed once for a second merchant access token. The window
  is `max(0, 61 s + db_clock_offset − api_clock_offset)` after `exp`; about 1.7 % per
  assertion at zero skew; nothing was logged. The fix:
  `ClientAssertions::delete_expired_client_assertion_jtis` takes
  `retain_after_exp: Duration` and the statement is
  `expires_at < now() - ($1::BIGINT * INTERVAL '1 microsecond')`, on the database's
  clock (ADR-0026 D1's shape). The worker passes
  `vpay_worker::CLIENT_ASSERTION_JTI_RETENTION`, 5 minutes: 60 s leeway, 1 s
  truncation and about 239 s of skew budget. `expires_at` stays the client's raw
  `exp` (a fact, D6) and `record_jti` and the migrations are unchanged. Two tests in
  `backends/tests/integration/tests/merchant_token_flow.rs` pin it from both sides,
  and **an assertion older than the horizon is refused by the validator, so a
  leeway bump past 5 minutes fails CI** and the constant must grow first. **Not
  covered:** a database clock more than about four minutes ahead of an API
  replica's, which nothing checks. Migration `0011`'s header comment still says no
  cleanup job exists; it is checksummed and stays stale. See `vpay-merchant-api` and
  `vpay-reconciler`.

### Note on 0029 (added 2026-10-17, against the vaam-apps/vpay#275 branch)

- **0029** — accepts a decision, not a capability. On the day it was written
  the port had none of the identifiers it names, there was no `pm_…` object
  and no `routing_decisions` table, and `payment_method_types` held rail
  codes — so an adapter written against it is written against a design, as
  RFC-0010 (Stripe) and RFC-0011 (PayPal) are. Each capability "lands with
  its first consumer, never ahead of one" (D2); do not add one to the port
  without the adapter that declares it and the conformance case that proves
  it. **D12–D17 are proposed**: read the Status line on `master` before
  describing `card`/`collapse`/`routing.requires` as the maintainer's
  decision. _(2026-10-23: D12's two wallet spellings and D13's `collapse` are
  confirmed, D8 and D9 reopened; ADR-0029's Status says so with the quotes.
  Later that day RFC-0008's R8 was answered, which settles D9 (score, then
  rail code), D8 in substance (the fee is a score component, not the sort
  key) and RFC-0008's clarification of D11 (no measured quantity moves
  traffic: health by R8.3, the completion rate by "Go with (a)"; D11's own
  "one charge per intent" is unchanged).
  `card`'s spelling and D14–D17 are still proposed. The table's "Nothing it
  decides is built" stopped being true that day: D6, D7 and D10 are.)_
  _(2026-10-24: **D10 amended by the maintainer**, "Both" and then "Go with
  A": the decision's outcome, the charge's type and rail, is on the `/v1`
  intent as `payment_method_details`; the `routing_decisions` record is still
  on no `/v1` object. ADR-0029's Status and D10 carry it.)_ RFC-0004 §§ 1–4 and 8–13, RFC-0006 and RFC-0007 stay Draft.
  _(Added 2026-10-20.)_ D1's third rule says _secret_-authenticated rather than
  _authenticated_ because of Notch Pay, whose status read takes a public key;
  RFC-0012 was gated by it, waiting on Notch Pay's written answer (the
  maintainer's decision of 2026-10-20). **Superseded the same day by ADR-0031**
  (vaam-apps/vpay#295, merged as `357c825`), which amends that rule for
  every provider after Notch Pay did not answer.
