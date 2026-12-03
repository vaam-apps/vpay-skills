# Money, and invoices

Part of the `vpay-payments` skill: read [SKILL.md](../SKILL.md) first.

## Money

Integer minor units, everywhere, with **no floating point in the workspace** —
`clippy::float_arithmetic` is denied. `docs/flows/money.md` is the flow page.

`Money::new(5_000, Currency::Xaf)` is **5 000 FCFA**, not 50.00: XAF is
zero-decimal, universally. The exponent is a property of the _currency_, not of
a deployment or an environment.

Two currencies exist and the second needs explaining: `Xaf` (exponent 0) and
`Eur` (exponent 2). **EUR is there only because MTN's sandbox rejects XAF.** It
is not a market vpay serves, and an agent should not read its presence as
multi-currency support.

- **No negative money.** `Money::new` refuses a negative amount. A refund is
  its own object, never a negative charge.
- `Money` is a **boundary type, not a wire type and not a storage type.** The
  wire carries `amount: i64` plus a lowercase `currency` string; the database
  carries `BIGINT` columns plus an uppercase `currency_code TEXT`. `Money` is
  constructed at the provider port, in the confirm path and in `vpay-ledger`.
  **Case is a real trap**: `Currency::from_code` accepts **uppercase only**,
  because ingress normalises first.
- `to_provider_string()` is the **single conversion point** to a rail's major
  units (`5000 EUR` → `"50.00"`, `5000 XAF` → `"5000"`).
  `to_provider_minor()` returns the minor units unchanged, for a rail whose API
  takes a JSON number. Sending `to_provider_minor()` to a rail that wants major
  units overcharges by 100× on a two-decimal currency, with nothing downstream
  able to detect it.

## Invoices

`draft → open → paid | void | uncollectible`. **There is no `draft → void`** —
`void_in_tx`'s `WHERE` names `status = 'open'` alone, and a draft is deleted
rather than voided. ~~Two doc comments in vpay say otherwise and are stale.~~
Both were fixed on 2026-09-24 (vaam-apps/vpay#255); `vpay-invoices` has the
detail. Plus a
`DELETE` that removes a draft entirely. `paid` is only reachable with
`amount_remaining = 0` (`paid_means_nothing_remaining`, migration `0036`).

**`paid` has two writers since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251 on 2026-09-23)** — before it, one. The settlement transaction of a succeeded
intent, and `POST /v1/invoices/{id}/pay` with `paid_out_of_band=true`, a
compare-and-swap `open → paid` under `NO_LIVE_INTENT` that records a
merchant's statement in `manual_payments`. **The second moves no money and
posts nothing to the ledger**: no rail saw the money, and under pass-through
vpay has no account it arrived in (ADR-0024 D8). So from that merge on,
`status = 'paid'` on an invoice no longer implies a charge, a settlement or a
ledger entry — `paid_out_of_band` says which. Migration `0049`'s
`paid_names_how` makes a `paid` row with neither an intent nor the flag
unstorable, and `paid_out_of_band_is_never_refunded` keeps refunds off it. The
intent state machine is untouched: no intent is created, and an attached
canceled intent stays canceled and attached.

**There is deliberately no `can_transition_to` on `InvoiceStatus`.** A method
there would be a second copy of a rule that has to be in the statement to be
enforced at all — every transition in `vpay_db::invoices` is a compare-and-swap
`UPDATE ... WHERE status = '<from>'`, and a Rust guard beside it is the thing a
future writer calls _instead of_ taking the lock. `vpay_core::settlement::settle`
is the counter-example that earns its place: it decides something no `UPDATE`
can express. (`vpay-invoices` owns the resource; this is the state rule.)

Full tables, the charge lifecycle, the crash-safety ordering rule and the
failure taxonomy: [references/state-machines.md](state-machines.md).

**Proposed, not built (2026-09-23):** the Draft RFCs vaam-apps/vpay#244
merged as `7997536b` (`docs/rfc/0004`–`0008`) would
add three things: new writers of `paid` (~~out-of-band payments, and~~ in
RFC-0005 a prepaid balance applied at finalize); a statement matcher that
calls the ordinary settlement transaction (RFC-0007); and a router choosing
between rails (RFC-0008). **Each keeps one charge per intent.** RFC-0008
explicitly refuses to retry a declined intent on another rail. None of it
exists. See `vpay-invoices` and `vpay-provider-adapters`.
**Corrected 2026-09-23:** this paragraph listed out-of-band payments as
proposed. They are built since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged
in vaam-apps/vpay#251; ADR-0024), as the second writer of `paid` described above. The
prepaid balance, the statement matcher and the router are still Draft and
unbuilt, and out-of-band `bank_transfer` is a label a merchant sends, not
RFC-0007's matcher. _(Corrected 2026-10-17: the router — RFC-0008 — is
**accepted** through ADR-0029, less its § 7 on health, and still unbuilt;
the prepaid balance and the statement matcher remain Draft.)_ **_(Corrected
2026-10-23: the router is built, with a provisional formula.)_** A confirm
naming a payment-method type (`mtn_wallet`, `orange_wallet`) is routed by
`vpay_core::routing::route` before the charge is opened, and the charge's
transaction also commits its `routing_decisions` row. _(2026-10-24: the
same transaction copies the charge's rail and type onto the intent, which
renders them as `payment_method_details`; a declined charge keeps them,
because it is still the intent's one charge.)_ **Still one charge per
intent** (D11): a decline returns the intent to `requires_payment_method` on
the rail that declined, and nothing retries it elsewhere. The score is a
configured weight only (`provisional-1`). The maintainer chose on 2026-10-23
(RFC-0008 § R8): the estimated fee as the next score component; the
completion rate is reported for the operator to weigh by hand, never scored.
Neither is built.
