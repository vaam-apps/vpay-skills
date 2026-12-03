# Not accepted — read the status line before you build on it

Part of the `vpay-conventions` skill: read [SKILL.md](../SKILL.md) first. It continues [adr-index.md](adr-index.md).

## Not accepted — read the status line before you build on it

**ADR-0022 and ADR-0023 are `Status: Proposed`** (as of 2026-09-23, and still
on 2026-09-29, vpay `a33aac61`), and their rows above say so. Both were written
and taken by implementing agents; neither has been put to the maintainer as a
whole. Build on what their code does, not on the ADR having been accepted.

**ADR-0033 (MCP) and ADR-0034 (the security inventory) are `Status: Proposed`**
as of 2026-10-27 (vpay `f885170c`), and their rows above say so. ADR-0033's
status line says nothing it decides is built, while its own amendment records
the merchant MCP endpoint's first slice (vaam-apps/vpay#377). So code exists
under a decision that has not been accepted. Read what that code does; do not
extend it on the strength of the ADR's later decisions.

~~**ADR-0026 is `Status: Accepted in part`** (as of vpay `a33aac61`, 2026-09-29).
Its rule is the maintainer's; its eight decisions D1–D8 are the implementing
agent's and say they "need the maintainer's confirmation in review". The row
above says so. A vpay PR that confirms them was in flight when this page was
written; until `master` says "Accepted", the unconfirmed half is D6–D8, the line
between scheduling instants and facts. Do not move a fact (D6) onto the
database's clock, or a scheduling instant off it, on the strength of this
page.~~ **Corrected 2026-10-09: ADR-0026 is `Status: Accepted (2026-10-08)`** and no
longer belongs in this section; the maintainer confirmed D1–D8 (vaam-apps/vpay#271
carried the status edit). The instruction survives as a rule rather than a caveat:
do not move a fact (D6) onto the database's clock, or a scheduling instant off it,
without reading D6 and ADR-0028 § "Related findings" first.

**ADR-0013 database-backups-and-retention is `Status: Proposed`.** Its own
first bullet:

> Nothing here is implemented. **No backup of any vpay database has ever been
> taken**, no restore has ever been performed, and no restore drill has ever
> run. This ADR records obligations the schema already creates and proposes a
> policy to meet them; **every number in it is proposed, not measured.**

The recovery objectives, the 30-day PITR window and the 90-day full retention
are all proposed values nobody has measured against anything. The ADR exists
because "the schema already commits vpay to holding things whose loss cannot be
recovered from anywhere else" — money, the only evidence an operator would have
about money, and replay protection, "a security control whose loss is not
visible in any dashboard".

`docs/runbooks/restore-from-backup.md` had every SQL statement in it executed
against a scratch Postgres — but nothing about backups, PITR or the restore
itself has been exercised.

## RFCs — proposals, not decisions

As of 2026-10-20 there are **fourteen** (this list named only 0001 and 0002
until 2026-09-23; 0003 arrived 2026-09-16 with vpay#178, 0004–0008 on 2026-09-23
with vpay#244, 0009 on 2026-10-16, 0010 and 0011 on 2026-10-17, and 0012,
0013 and 0014 on 2026-10-20 — it said "thirteen" for part of 2026-10-20,
"eleven" from 2026-10-17 until 2026-10-20, and
"eight" before that):

- `docs/rfc/0001-settlement-and-payouts.md` — **Draft**.
- `docs/rfc/0002-gdpr-policy-and-operator-decisions.md` — **Under review**.
- `docs/rfc/0003-refunds-destinations-and-the-first-ledger-postings.md` —
  **Draft** by its own status line. It landed in vpay#178 alongside the refund
  path it proposes; read `docs/status/` for what that built, not the RFC.
- `docs/rfc/0004-billing-on-top-of-invoices.md` — **Draft, except § 5's
  `customer` filters and § 6 (manual payments)**, accepted 2026-09-23 as
  ADR-0024, **and § 7 (one adapter per provider)**, accepted 2026-10-17 as
  ADR-0029 and **not built**. Everything else in it — subscriptions, the
  invoice preview — is unbuilt; `/v1/subscriptions` does not exist.
- `docs/rfc/0005-prepaid-customer-balances.md`,
  `0006-card-processing-without-a-psp.md`,
  `0007-bank-transfer-reconciliation.md` — **Draft**. None is built.
- `docs/rfc/0008-payment-method-routing.md` — **Accepted** 2026-10-17 as
  ADR-0029, less its § 7 (health); **revised 2026-10-23** ("a score of each
  payment solution for each checkout", the maintainer) with § 4's sort
  superseded, and **slice 1 built** the same day: method types beside rail
  codes, the scored router with formula `provisional-1`, and
  `routing_decisions`. **Its R8 questions were answered on 2026-10-23**
  ("go with your defaults"): the estimated fee is the next score component;
  the completion rate is **reported** per rail and type for the operator to
  set `routing.weights` by hand, never scored ("Go with (a)", § R8.1; neither
  is built); the operator alone sets weights until RFC-0009; health reports
  and never moves traffic, and no measured quantity does; the confirm follows
  the rail the page showed while it is eligible (**not built**: the confirm
  re-ranks today); no exploration; the tie-break to the lower rail code is
  kept. _(This bullet
  listed 0008 among the Drafts until 2026-10-17, and said "not built …
  no router exists" until 2026-10-23.)_
- `docs/rfc/0009-provider-accounts-per-merchant.md` — **Draft**, proposed
  2026-10-16. It starts from a measured gap, not a feature request: provider
  credentials are configured once per deployment, so pass-through holds only on
  a deployment that serves one merchant. See `vpay-provider-adapters`.
- `docs/rfc/0010-stripe-adapter.md` — **Draft**, proposed 2026-10-17. The
  design of `vpay-adapter-stripe` (rail code `stripe`, hosted Checkout as a
  `Redirect` rail) and of the two core changes any `Origin`-refunding rail
  needs. No crate, mapping or stub exists. See `vpay-provider-adapters`.
- `docs/rfc/0011-paypal-adapter.md` — **Draft**, proposed 2026-10-17. The
  design of `vpay-adapter-paypal` (rail code `paypal`, Orders v2 as a
  `Redirect` rail whose `query_status` **captures** an approved order,
  because PayPal's wallet is not auto-captured on approval). No crate,
  mapping or stub exists. See `vpay-provider-adapters`.
- `docs/rfc/0012-notchpay-adapter.md` — **Draft**, proposed 2026-10-20. **Since
  `357c825` (2026-10-20, vaam-apps/vpay#295) it is admitted under ADR-0031
  and built**: the adapter exists,
  has called only Notch Pay's sandbox (RFC-0012's step 5, 2026-10-21), and the
  `vpay-notchpay` skill is its briefing.
  What follows is the RFC as it stood on `master`, **not buildable as
  written**: Notch Pay (a Cameroon mobile-money aggregator)
  fails ADR-0029 D1's third hard rule on its own documentation: its payment
  status read accepts the key Notch Pay calls public, and that rule says
  _secret_-authenticated, worded for exactly this provider. The maintainer
  decided on 2026-10-20 to ask Notch Pay in writing (the RFC's way A) and to
  leave the rule as written; the adapter is not written until Notch Pay
  answers, and no answer is in the repository as of 2026-10-20. The design is
  `vpay-adapter-notchpay`, rail code `notchpay`, a `Push` rail. **What exists
  is only the client crate**, `backends/crates/vpay-notchpay` (2026-10-20, 34
  unit tests), which no adapter uses and no binary links. See
  `vpay-provider-adapters`.
- `docs/rfc/0013-vpay-registers-its-own-callbacks.md` — **Draft**, proposed
  2026-10-20; **steps 2–4 built 2026-10-22 for Notch Pay** (its § "As built";
  `ensure_callbacks`, `vpay-server callbacks ensure`). _(The rest of this
  entry, from "nothing in it is built" to "neither of which exists", is as
  written on 2026-10-20; both names exist now.)_ ~~**nothing in it is
  built**.~~ On a rail that registers its callback
  URL with the provider account (Stripe, PayPal, Notch Pay) vpay would register
  its own endpoint, in a worker job and never on the boot path; MTN and Orange
  take the URL per request and would be asked nothing. It proposes
  `Capabilities::callback_url_mode` and `ProviderAdapter::ensure_callback_endpoint`,
  **neither of which exists**. Its § 11 lists findings about vpay's own
  documentation (for one, the claim that MTN retries a callback, which MTN's
  documentation contradicts); ~~vpay has not yet corrected them~~
  **updated 2026-10-21:** vaam-apps/vpay#319 corrects items 1–3 and leaves 4
  and 5, and **2026-10-22:** vaam-apps/vpay#326 corrects 4 and 5, which
  completes step 0 — see `vpay-troubleshooting`'s known-wrong-docs page. See `vpay-provider-adapters`.
- `docs/rfc/0014-verifying-rail-callbacks.md` — **Draft; the port and
  Notch Pay's check built on 2026-10-23** (against `master` `82a68f4e` plus
  the RFC-0014 branch), stub-proven, and since 2026-10-24 checked offline
  against four real Notch Pay webhooks, all `Verified`; none has reached a
  running vpay. _(This said "stub-proven; never verified against a real
  Notch Pay delivery" until 2026-10-24.)_
  `ProviderAdapter::verify_callback` and `Capabilities::callback_check`, run
  after the charge is found; the verdict gates only the pull-forward, so
  callbacks stay hints. The secret is a credential under port-fixed names,
  not § 5's list; six boot refusals, all `ConfigError` exit 78
  (`IncoherentCallbackCheck`, `CallbackSigningSecretMissing`,
  `CallbackSigningSettingUnread`, `CallbackVerifyOffWithSecret`, and from the
  same day's security review `CallbackSigningPreviousWithoutCurrent` and
  `CallbackSigningSecretWhitespace`); a declared check that is not performed
  fails closed at the route; a match under the previous secret is
  `verified_previous`. Notch Pay
  was the first consumer, not Orange: Orange's `BodyToken` (open question 2)
  is not built, nor are Stripe's and PayPal's. The RFC's § "Built" records
  every choice it left open. It **lifts RFC-0012 § 2's "hash key is evidence
  only, never vpay configuration" refusal**, by the maintainer's decision of
  2026-10-23, for this purpose only. See `vpay-provider-adapters`.

## Maintainer decisions recorded in place, not as an ADR status

These are live open questions sitting inside Accepted documents. An agent that
"tidies" one has reversed a decision nobody took.

| Where                                                                 | What is open                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docs/flows/errors.md`, the policy-table note                         | Splitting `Category::Idempotency` so an in-flight key can answer `409` as Stripe does. "An ADR-level change and deliberately left as a maintainer decision."                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ~~ADR-0017~~                                                          | ~~Four in-place reservations, including whether the credential lifetime default should move and one the ADR explicitly declines to take ("that is a maintainer decision and this ADR does not take it").~~ **Struck 2026-10-27:** ADR-0017 is superseded by ADR-0036 and the sign-in it reserved decisions about is deleted. The reservations are moot, not open. _2026-10-30: that sign-in is served again under `human_login` (vaam-apps/vpay#390). Whether the four reservations are live again is recorded nowhere in vpay at `10f42747` — treat them as a maintainer's question, not as settled either way._ |
| `deploy/helm/vpay/README.md` + `docs/runbooks/provider-error-rate.md` | Whether `VpayProviderErrorRateHigh` should exclude declines. It counts every non-successful port call, which on mobile money includes `charge_declined` — a large, normal share of traffic. To be decided **with measured traffic**, together with the threshold.                                                                                                                                                                                                                                                                                                                                                 |
| `docs/flows/hosted-checkout/not-built-and-not-proven.md`              | Whether `checkout_not_configured` should answer `503` rather than `500`. A truthful `503` needs a new `Category` or `Configuration` moving — an ADR-0011-level change, **left to the maintainer**. _(Corrected 2026-09-23: this row cited the overview page, and read as though the maintainer had decided it.)_                                                                                                                                                                                                                                                                                                  |
| ~~ADR-0024, open question 3~~                                         | ~~Whether a checkout session's `customer` should be written onto a customer-less intent. Undecided as of 2026-09-23.~~ **Answered the same day by ADR-0025** (yes — see its row above); ADR-0024 itself still reads "Still open" because ADRs are immutable. **Struck 2026-09-29: this is no longer an open question, and an agent must not treat the write as optional.**                                                                                                                                                                                                                                        |
| `docs/flows/deployment.md`                                            | Deleting or archiving the retired `ghcr.io/vaam-apps/vpay-worker` GHCR package — "written here as a task with an owner rather than as a fact". Nobody holds the `delete:packages` scope.                                                                                                                                                                                                                                                                                                                                                                                                                          |
