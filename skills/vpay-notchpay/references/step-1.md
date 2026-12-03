# Notch Pay: what step 1 showed

Part of the `vpay-notchpay` skill: read [SKILL.md](../SKILL.md) first.

What step 1 showed:

- **The path takes Notch Pay's `trx.…` reference only** (item 2,
  contradicted). Process and read by vpay's UUID are `404` "Payment Not
  Found". Ours comes back as `trxref` and `merchant_reference`; `reference`
  is the `trx.…`. **Fixed in vaam-apps/vpay#304**: the adapter keeps the
  `trx.…` as `ref_extra["notchpay_reference"]` and addresses process and
  read by it. That fix met Notch Pay's sandbox in step 5 (2026-10-21), as
  above.
- **`GET /payments?search=` finds the `trx.…` only**, not our reference and
  not the description, and list items carry no `trxref` (item 19). So the
  fix (carry the `trx.…` in `ref_extra`) kept a **residual crash window**:
  a crash after the USSD prompt and before `ref_extra` was durable left a
  payment vpay could not read. ~~State it as a risk; do not claim it is
  solved.~~ **Corrected 2026-10-23 (ADR-0032, built on the maintainer's
  instruction and Accepted the same day):** closed on vpay's side by committing the
  `trx.…` before the prompt (§ "How the adapter behaves"). ~~Notch Pay's
  sandbox has not run the split~~; since 2026-10-23 the probe has run its
  Notch Pay side (below), and vpay itself has not. Say "closed in vpay,
  proven against WireMock and Postgres", not "proven against Notch Pay".
- **The "insufficient funds" number read `complete`** with `amounts.total`
  105 of `amount` 107. `total` equalled `amount` everywhere else. **In step
  5 (230 XAF) the adapter refused it**: the first read answered `pending`,
  and each of the eleven reads after it (reads 2 to 12, in 15 minutes) read
  `complete` for the charge's amount with a short `amounts.total`, and was
  refused as `Malformed` ("money moved, not this charge's amount; an
  operator must reconcile it"). At 15 minutes the charge was `pending` and
  the intent `processing`, with no event and no ledger entry: **never
  `succeeded`, and not `requires_payment_method` either.** The run recorded
  no `amounts.total` (vpay logs no response body). **Since 2026-10-23
  (vaam-apps/vpay#313) that answer is `ProviderError::NeedsReconciliation`**.
  The worker escalates the charge to `unresolved`, hourly and alerting, on
  the **first** read that says so. Proven against WireMock and a real
  Postgres (`worker_recovery.rs`), never against Notch Pay. _(Until then it
  was `Malformed`, a `Warn`-severity rail error that the worker retried on
  the ladder, waking nobody until the 24 h horizon.)_
- **`provider_requests` records that refused read as answered**:
  `status_code` 0 with its `error_kind`, since vaam-apps/vpay#314
  (`6d9dfbf`, 2026-10-21). A refused _status read_ moves no money and is
  recorded as answered. A refused _submit_ stays `NULL` (unresolved), because
  recovery would read an answered submit row as acceptance. In step 5 itself
  the eleven refused reads were written as "no answer" (`status_code` and
  `responded_at` NULL), because `record_failure` then ran for every
  `ProviderError`. Evidence:
  `docs/status/verification/2026-10-21-provider-requests-refused-answers.md`.
  _(This bullet said `provider_requests` "records that refused read as "no
  answer"", in the present tense, until 2026-10-22. vpay's
  `adapter-notchpay.md` said the same until vaam-apps/vpay#334.)_
- `cm.mobile` honours the outcome numbers; a repeated reference is `409`
  "Reference already existing"; answers use `transaction`/`endpoint`/
  `endpoints`; a payment answer has **no `id`**; `POST /webhooks` returns
  **no signing secret**, makes a second endpoint for a repeated URL, and
  carries `status`, not `active`; `DELETE /webhooks/{id}` answered `404`
  (the maintainer deleted the probe's endpoints by hand).
- Not measured: item 7 (signature) and 17's delivery, for want of a public
  URL; item 11. _(On 2026-10-23 a public URL was used, and still nothing
  arrived; below. On 2026-10-24 an endpoint registered in the dashboard
  received four, which answered item 7 and not item 17; "What the 2026-10-24
  dashboard deliveries showed", below.)_
