# Migration 0049 (step A)

Part of the `vpay-data-layer` skill: read [SKILL.md](../SKILL.md) first.

## Migration `0049` (step A): the database says what a CHECK cannot

Since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251). The pattern is
reusable, and the traps are specific:

- **A cross-table invariant is a composite foreign key, not a CHECK.** A CHECK
  sees one row of one table. `manual_payments_agree_with_their_invoice` points
  `manual_payments (invoice_id, merchant_id, livemode, currency_code, amount,
paid_out_of_band)` at `invoices_payment_record_key`, a six-column `UNIQUE`
  on `invoices` that exists only to be its target; `manual_payments.paid_out_of_band`
  is pinned `true` by `records_an_out_of_band_payment`. So a record exists only
  for an invoice flagged paid out of band, with that invoice's amount, tenant,
  mode and currency, and `NO ACTION` freezes those invoice columns once a
  record exists. The writer never needs the key — it copies the values off the
  invoice inside `INSERT … SELECT` — and the key is the guard that survives a
  writer who does not.
- **CrateStack 0.12.0 introspects no foreign key** (**unverified at 0.15.0** —
  vpay's docs and comments still say 0.12.0 here, and the drift total did not
  move across the bump, which is consistent with it and does not prove it), so
  the drift report cannot see that key at all, and a six-column `@@unique` would generate an index
  name past Postgres's 63-byte limit, so `invoices_payment_record_key` cannot
  be declared: it is one permanent `[safe] index` line in the drift.
  `the_out_of_band_invariants_are_enforced_by_the_database_itself` writes each
  refused row straight past the API — that test, not the drift count, is the
  guard for every multi-column constraint here.
- **`model ManualPayment` was born with the table**, in `invoice_items`'
  shape (no `jsonb`, `bytea`, native enum, `int4`, or writer-named DEFAULT),
  so every column is compared. Its CHECK and unique index are created under
  CrateStack's generated names (`manual_payments_method_enum_check`,
  `manual_payments_invoice_id_key`) so declaration and live object are one
  object to the diff engine. One read runs through it
  (`Invoices::manual_payment_for_invoice`, a generated `find_many` behind
  `@@allow("read", auth().isSystem())`); the write is hand-written, because a
  generated `create` takes values and the amount must be copied in the
  statement. Losing that `@@allow` arm makes every render of an out-of-band
  invoice a `500` (`every_action_this_module_calls_has_an_allow_arm`).
- **`0049` was edited in place, and that was legal**: review added the
  composite key while the migration was unshipped, and the manifest line was
  re-derived. The rule is "a **shipped** migration is never edited".
  ~~Once step A merges, `0049` is shipped.~~ **It merged on 2026-09-23
  (#251): `0049` is shipped, and not a byte of it may change.** The next
  change is `0050`. _(2026-10-22: `0050` is `staff_sso_attempts` and `0051`
  is `jobs-ensure-callbacks`, which reopens `jobs.kind_is_known` for
  RFC-0013's `ensure_callbacks`; the next is `0052`.)_ _(2026-10-23: `0052`
  is `provider-requests-prepare` (ADR-0032), which reopens
  `provider_requests.operation_is_known` for `prepare`, and `0053` is
  `method-types-and-routing-decisions` (ADR-0029 D6/D10): `charges.method_type`
  with CHECK `method_type_is_known`, and `routing_decisions`, one row per
  routed charge written by `TxRepositories::insert_routing_decision` in the
  transaction that opens the charge, read by `Charges::routing_decision_for`.
  Its `method_type_is_known` list moves in lockstep with
  `vpay_core::routing::MethodType`, as `jobs.kind_is_known` does with
  `JobKind`. The next is `0054`.)_ _(2026-10-24: `0054` is
  `payment-intents-charge-rail`. It adds `payment_intents.charge_rail` (a
  foreign key onto `providers`) and `charge_method_type` (CHECK
  `charge_method_type_is_known`, the same list, so it too moves with
  `MethodType`), plus `charge_method_type_needs_a_rail`, and a backfill that
  copies each charge's pair. `charges::insert_for_intent` writes the pair in
  the transaction that opens the charge, a compare-and-swap guarded on
  `charge_rail IS NULL`. The next is `0055`.)_ _(2026-10-27: `0055` is `create-envelope-nonces`
  (vaam-apps/vpay#380, the `/v1` replay cache); `0056` is `console-keys`
  (vaam-apps/vpay#383), which creates `console_keys` with its 30-day `CHECK`,
  drops `staff_sessions`, `oauth_authorization_codes` and `staff_sso_attempts`,
  and deletes every `password` and `totp` row of `credentials`; `0057` is
  `console-keys-thumbprint-prefix-index`. So `0050`'s table no longer exists,
  and `0050` stays applied and unedited regardless. ~~The next is `0058`.~~)_
  _(2026-10-30: `0058` is `restore-human-login-tables` (vaam-apps/vpay#388,
  VPA-2): it recreates `staff_sessions`, `oauth_authorization_codes` and
  `staff_sso_attempts`, **empty**, with the DDL of `0035`, `0040` and `0050`,
  and drops `credentials_password_and_totp_are_retired`. `0056` stays as
  written — forward-only, so the fix was a new file, not an edit. **`0058`
  does not bring back the staff `password` and `totp` credentials `0056`
  deleted**: a deployment upgrading across both keeps them only by exporting
  before `0056` runs and importing after `0058` (vpay
  `docs/runbooks/deploy-and-rollback.md` § "Keeping staff passwords across
  0056 and 0058"); otherwise those staff enrol again. The next is `0059`.)_
  _(2026-11-17, verified at `c3358352`: `0059` is `charges-requires-review`
  (issue #96, vpay#403) — `requires_review` added to
  `charges_state_enum_check` and kept out of `charges_live_idx`; see the
  `vpay-payments` skill. `0060` is `audit-events-and-lookup-rate-limits` and
  `0061` is `rate-limit-window-expiry` (vpay#404):
  `audit_events` with triggers that refuse `UPDATE`/`DELETE`/`TRUNCATE`, the
  `lookup:merchant_key` scope on `rate_limit_windows_scope_is_known`, and
  `rate_limit_windows.window_expires_at` (add nullable, backfill start + 300 s,
  `SET NOT NULL`). **Both branches had numbered their first file `0059`;
  vpay#404 renumbered its two before merging** — the rule below permits
  renaming or editing a file that has never shipped, and only that. 61 files
  on `master`. ~~The next is `0059`.~~)_
  _(Pending in vpay#406 when written: `0062` is
  `charges-payer-ref-masked` (issue #79 item 4). It clears any
  `payer_ref_masked` that is not the derived mask, backfills the mask for rows
  whose `payer_ref` is a normalised 8–15-digit number, and adds
  `payer_ref_masked_derives_from_payer_ref` — a mask is `NULL` or exactly the
  mask of its own row's number. Its validation scans `charges` under an
  `ACCESS EXCLUSIVE` lock, and the migration says so. A two-column CHECK, so the
  drift report cannot see it; `postgres_smoke.rs` lists it by name. The next
  after it is `0063`.)_
- **The ADD COLUMN backfills with a DEFAULT and drops it in the next
  statement** (`0042`'s device), which is why `model Invoice.paid_out_of_band`
  carries no `@default` and costs the drift nothing.
