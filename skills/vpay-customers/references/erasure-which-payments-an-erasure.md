# Which payments an erasure reaches: PAYERS_INTENTS (ADR-0027, 2026-09-23)

Part of the `vpay-customers` skill: read [SKILL.md](../SKILL.md) first. It continues [erasure.md](erasure.md).

## Which payments an erasure reaches: `PAYERS_INTENTS` (ADR-0027, 2026-09-23)

_Added 2026-09-29, verified against vpay `a33aac61`._ Three of the statements
above — `charges`, `refunds` and `payment_intents` — find a payment through
**one** private constant, `vpay_db::customers::PAYERS_INTENTS`, which every
one of them interpolates (it was `payment_intents.customer_id = X` spelled
three times until
[ADR-0027](https://github.com/vaam-apps/vpay/blob/a33aac61029c5e2d81e77217cd9ea23d43f946ac/docs/adr/0027-erasure-reaches-through-checkout-sessions.md)).
It covers two sets of intents:

1. intents whose own `customer_id` is the erased customer; and
2. **customer-less** intents that a `checkout_sessions` row naming the erased
   customer points at (`s.customer_id = $1 AND p.customer_id IS NULL`).

Why the second set exists: before ADR-0025 (2026-09-23) a session created with
`customer=X` on a customer-less intent stored `X` on the session row only, so
an erasure of `X` left that payment's `charges.payer_ref` in place. ADR-0025
stops new rows taking that shape and **backfills nothing**; ADR-0027 makes the
erasure reach the rows that already have it, through `DELETE /v1/customers/{id}`
and through the twelve-month sweep alike, in the same transaction.

**Do not change the shape of that constant casually.** The rules that came
with it, each pinned by a test in `backends/tests/integration/tests/customers.rs`:

- **The guard is the intent's own customer, and it must be NULL or X.** A
  session naming X on an intent that names Y does not make it X's payment; its
  charge carries Y's MSISDN, and X's erasure never redacts it
  (`an_erasure_through_a_session_never_reaches_an_intent_that_names_another_customer`).
  The guard sits in the sub-select, which sees the statement's snapshot, so the
  `payment_intents` statement **also** carries
  `(customer_id IS NULL OR customer_id = $1)` on the row it writes: under
  `READ COMMITTED` a session create can give the intent to Y while the erasure
  waits on it
  (`an_erasure_and_a_session_create_naming_another_customer_leave_that_customers_intent_alone`).
  `charges` and `refunds` do not need the second guard: an intent's customer can
  change only while the intent has no charge.
- **An old intent whose sessions named both X and Y is redacted by either
  payer's erasure.** Exactly: an erasure of X reaches intent `I` when
  `I.customer_id = X`, or when `I.customer_id IS NULL` and at least one session
  on `I` names X. Nothing recorded which of the two paid, so the error goes
  toward erasure and never toward disclosure — if Y paid, X's erasure removes
  Y's MSISDN from vpay's own charge row, and what is lost is vpay's record of
  which number paid (dispute evidence). Only intents whose sessions were all
  created before ADR-0025 was deployed can have this shape **with a charge**, and
  a charged intent can never get another session, so the ambiguity is permanent
  for the rows that have it. ADR-0027 names the alternative it did not choose
  (reach through a session only when no session on the intent names anyone
  else) and says the change would be one more predicate on the session branch.
  ~~_(The maintainer's decision of 2026-10-08 is to keep this behaviour. That
  decision is relayed to this repository and is **not yet written in any vpay
  document at `a33aac61`**; trust the ADR for the mechanism and ask before
  "fixing" the ambiguity.)_~~ **Corrected 2026-10-09: it is written down.** The
  maintainer decided on 2026-10-08 to keep this behaviour (either payer's erasure
  redacts the ambiguous historical intent, and the error goes toward erasure), and
  vaam-apps/vpay#271 (merged 2026-10-09) recorded it in
  `docs/flows/customers/privacy-and-erasure.md`, in the section "The erasure
  covers every copy vpay kept, not just the row", in the paragraph that begins
  "**Decided 2026-10-08, and one consequence ADR-0027 does not name.**" ADR-0027
  itself is not edited and still does not say it. Do not "fix" the ambiguity
  without the maintainer.
- **The consequence that paragraph records: if `Y` paid and `X` is erased, `Y`'s
  refund cannot be paid out through vpay.** `Y`'s charge now carries the redaction
  marker in `payer_ref`, and a later refund of it hands the rail the marker where
  the MSISDN to pay out to should be. What survives is on the rail's side:
  `charges.provider_txn_id` and `provider_reference_id` are classified
  `subject: none` in `schemas/privacy-inventory.yaml` (the `sys_provider_ref`
  class) and are not touched by an erasure, so which number paid can still be
  recovered from the rail, and the refund made there, outside vpay. Only intents
  whose sessions all predate vaam-apps/vpay#253 can have this shape with a charge,
  so it does not grow.
- **Erasure writes nothing onto the intent and detaches nothing.** After it, the
  intent still names nobody, the session still names X, and the list filters
  return what they returned before. The payer is gone from the rows, not from
  the relationships.
- **A session create takes `FOR SHARE` on the customer before it touches the
  intent** (`customers::erased_under_share_lock`, the function the idempotency
  store already uses). ADR-0025's create locked the intent first and the
  customer second; erasure locks the customer (`FOR UPDATE`) first and, since
  this change, also writes intents an old session names. On an intent reached
  both ways the two deadlocked — reproduced against the real code on
  2026-09-23, Postgres aborting one side with `40P01`, which surfaced as a
  `503`. `FOR KEY SHARE` would also have removed the deadlock, and was refused
  because the create then reads `anonymized_at` under the lock, and a plain
  `UPDATE` of that column does not conflict with `FOR KEY SHARE`. **If you add a
  writer that locks an intent and then a customer, you have rebuilt the
  deadlock**; the suite's
  `a_session_create_and_an_erasure_of_its_customer_serialise_in_either_order`
  covers both orders. The cost is that a concurrent `last_used_at` stamp or
  customer update waits for the create's few statements; neither holds an
  intent lock, so neither can close a cycle.
- **A create against a just-erased customer is refused with a `409`**
  (`DbError::CustomerErased`, which `vpay_api` renders as the very bytes of the
  pre-check's `409`). Before this, a create that read the customer before the
  erasure committed produced a session and wrote the **erased** customer onto
  the intent, leaving the payer's MSISDN on a payment that no later erasure
  visits (a second `DELETE` is a no-op and the sweep skips erased customers). An
  intent that already names the customer — every invoice session — proceeds as
  before; whether an erased customer's open invoice may still be paid is
  **not** decided here.
- A refund of such a charge after the erasure hands the rail the marker as
  `payer_ref`. That was already true of a charge on an intent naming an erased
  customer; ADR-0027 decides nothing new there. _(The ambiguous case above is who
  that hurts: `Y`, who paid and was not erased. See the bullet there.)_

`sql_audit`'s `EXPECTED_ASSERT_SITES` went 71 → 74 for the three interpolations
(ADR-0027 § Consequences, as of 2026-09-23). No migration, and
`schemas/privacy-inventory.yaml` did not change.

## Why `webhook_deliveries.payload_sha256` is cleared

`webhook_deliveries` stores a digest and not the bytes (`0022`), ~~so it holds
no copy of the payer~~ — _corrected 2026-09-23: the digest holds none, but
`response_excerpt` can (the table above), and has its own statement since
2026-09-19._ The digest gets a statement for the opposite reason to a leak: the
digest is recorded by the first signed attempt and compared on every later one,
so rewriting `events.data` makes a pending delivery fail that comparison and
**dead-letter**, with an operator-facing message blaming "a renderer changed
under a live delivery". The merchant then never learns the payer was erased,
and un-parking a dead letter is manual. Only deliveries that can still be
attempted are cleared; `succeeded` and `exhausted` ones are forensics.
`an_erasure_mid_ladder_redelivers_the_redacted_body_instead_of_dead_lettering`
in `tests/webhooks.rs` is the proof.

## The marker CHECK, and the `IS NOT DISTINCT FROM` trap

`anonymized_customers_carry_the_marker` (`0041`) refuses any row whose
`anonymized_at` is set and whose eleven identifier columns are not all in their
erased state: the literal `[redacted]` in the nine text ones, `NULL` in the two
coordinate ones.

**It is spelled `IS NOT DISTINCT FROM`, not `=`, and that is not style.** A
CHECK is violated only when its expression evaluates to FALSE, and
`name = '[redacted]'` over a NULL `name` is NULL, which **passes**. The `=`
spelling therefore accepted an `anonymized_at` row with a NULL identifier —
the first state a missed assignment produces, since the columns an erasure most
easily misses are the ones nobody filled in. The review caught this on
2026-09-11. If you add a twelfth identifier column, add it to this CHECK in the
same spelling; the uniformity is what makes an odd one visible.

The two coordinate columns are `NULL` rather than a marker because they are
`BIGINT` and **there is no integer that is not a possible place** — a marker
value would be a coordinate somewhere real on a row claiming the payer is gone.
`anonymized_at` is what still says a payer was there.

All eleven are written, including components the payer never filled in, because
_which fields a record carried is itself information about the person_.

`at_least_one_identifier` was **not** relaxed and does not need to be: the
marker is not NULL. It now backstops the erasure in the one direction that
matters — an erasure that NULLed the three identifiers instead of marking them
is refused outright.

`address_coordinates_are_both_or_neither` and the two shape CHECKs
(`phone_is_a_canonical_msisdn`, `address_country_is_iso_3166_1_alpha_2`) each
carry an `anonymized_at IS NOT NULL` disjunct, so the marker CHECK is the
**only** constraint that can fire on a row claiming to be erased. That is what
lets the marker CHECK be tested one column at a time.

**All of these are multi-column and therefore invisible to `cratestack migrate
baseline` in both directions.** The drift report cannot be the guard for them.
`postgres_smoke.rs` carries the multi-column CHECK inventory, and
`an_anonymised_customer_carries_the_marker_in_every_identifier_column` writes
the rows they exist to refuse.

## The evidence, and the one limit it has

`an_erasure_leaves_no_payer_identifier_in_any_column_of_any_table` scans
**every** `text`, `character varying` and `jsonb` column `information_schema`
reports in `public`, before and after, for six fixture literals — found in
**ten** named places before the `DELETE` and nowhere after. ~~five fixture
literals~~ _(Corrected 2026-09-29: six since ADR-0027, 2026-09-23. The sixth,
`SESSION_MSISDN`, is carried by a payment whose only link to the payer is a
checkout session, and the test now also asserts, by name, that it sits in four
places before the erasure — `charges.payer_ref`, `charges.failure_raw`,
`refunds.failure_raw` and `payment_intents.last_payment_error_message` — because
the generic check passes on the first literal's copies alone.)_ ~~seven named
places~~ **Corrected 2026-09-23:** the seven of 2026-09-16 (`customers.name`,
`customers.address_line1`, `events.data`, `charges.payer_ref`,
`charges.failure_raw`, `refunds.failure_raw`, `idempotency_keys.response_body`)
plus `payment_intents.last_payment_error_message` and
`webhook_deliveries.response_excerpt` (2026-09-19, #211) and
`manual_payments.reference` (2026-09-23, step A). The list is the `for expected
in [...]` array in `backends/tests/integration/tests/customers.rs`; a new
store that holds a payer literal must join it, or the "found before" half
silently stops proving anything about that column. A test that named
tables would have named the wrong ones, which is exactly what happened to
issue #68.

Three stated limits: `public` only; it can only find a copy of a literal the
fixture wrote; and it reads text and jsonb, so the **two `BIGINT` coordinate
columns are outside it in principle**. Widening it to numeric columns would not
help — every integer is a possible coordinate, so a hit and a miss both mean
nothing. Those two are asserted **directly, by name, as NULL**. A `jsonb`
column cast to `TEXT` does render a number as digits, so the fixture's latitude
_is_ findable in `events.data` and `idempotency_keys.response_body` before the
erasure and must not be after.
