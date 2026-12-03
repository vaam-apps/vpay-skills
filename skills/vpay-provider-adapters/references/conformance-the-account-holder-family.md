# The account-holder family — and the digits-only rule

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first. It continues [conformance.md](conformance.md).

## The account-holder family — and the digits-only rule

These steer on a **payer reference** rather than a charge reference, because
`account_holder_name` takes no charge at all — it is a stateless read of a
number.

| constant              | value          | what your mappings must do                                                                 |
| --------------------- | -------------- | ------------------------------------------------------------------------------------------ |
| `MSISDN_REGISTERED`   | `237600000200` | name a holder (`David Mbarga`)                                                             |
| `MSISDN_UNREGISTERED` | `237600000404` | report no record — the rail's own "not found"                                              |
| `MSISDN_SLOW`         | `237600000560` | answer past `SHORT_REQUEST_TIMEOUT`                                                        |
| `MSISDN_HUGE`         | `237600000616` | answer with a valid body padded past the cap                                               |
| `MSISDN_FULL_OF_PII`  | `237600000700` | a **named** holder buried in as much other personal data as the rail could plausibly carry |

**Digits only, all of them, and that is not cosmetic.** `GET
/v1/account_holders` validates Cameroon E.164 server-side, so a hex-lettered
steering number of the kind `requesttopay.json` uses could never reach this
port method from the API. A suite that steered on one would be exercising a
path no caller has.

The refund family reuses two of these numbers deliberately, so one table
answers both questions — but spelled **with a leading `+`**, because
`RefundTarget::mobile_money` requires one where `GET /v1/account_holders` does
not. That asymmetry is the maintainer's decision of 2026-09-15, and the two
spellings are two constants on purpose: a test using one string for both would
not notice if the canonicalisation stopped happening.

**A rail declaring `supports_account_holder_lookup: false` stubs none of
them.** `claims_account_holder_lookup` asserts
`Err(ProviderError::Unsupported)` for it — not `NotImplemented`, and
certainly not `Ok(None)` — out of the same shared body, so "Orange has no
such API" is _checked_ rather than skipped. All five cases still run for that
rail.

The PII case asserts on the name **and on the two halves the rail sends it
in**. Asserting on the joined `"Amina Nkeng"` alone was a hole, found by
mutation on 2026-09-06: a `tracing::debug!(?parsed)` of the adapter's wire
type printed `given_name: Some("Amina"), family_name: Some("Nkeng")` and the
case passed. A leak is a leak of the halves.

## What a conformance charge stands for

`Rail::charge` builds a charge as it looks **after `submit`**, because that
is the only kind `query_status` ever sees in production.

- **`payer_ref`, by capability:** push → `Some("237600000000")`, redirect →
  `None`.
- **`ref_extra`, by rail, from `submitted_key_material`** (a per-rail data
  table beside `documented_declines`, since vaam-apps/vpay#304,
  2026-10-21): MTN `{}` (addressed by our reference), Orange
  `{"pay_token": …}`, Notch Pay `{"notchpay_reference": "trx.test_{ref}"}`.
  Until #304 it was chosen by flow (push: empty), which Notch Pay, a push
  rail addressed by its own token, broke. The submit case asserts every
  seeded key comes back from `submit`; the push half of the duplicate case
  asserts the duplicate returns exactly the charge's key material.
- **A two-step rail is submitted through `prepare`** (2026-10-23, ADR-0032).
  `Rail::submit_as_the_core` clears the charge's key material, calls
  `prepare` (`PriorSubmits::None`) and submits with what it returned, as the
  core does; every submit case calls it, so a `PrepareThenSubmit` adapter is
  exercised the way it runs. Notch Pay's old duplicate case
  (`notchpay_a_duplicate_it_cannot_resolve_fails_closed`) became two:
  `notchpay_a_duplicate_a_submit_may_have_prompted_for_fails_closed`
  (`PriorSubmits::Some` → `NeedsReconciliation`) and
  `notchpay_a_duplicate_no_submit_prompted_for_is_a_clean_decline`
  (`PriorSubmits::None` → `Rejected { provider_unavailable }`, and exactly
  one request in the stub's journal). That decline has no row in
  `documented_declines`, so `the_declines_prove_every_code_each_rail_can_produce`
  adds `provider_unavailable` for Notch Pay by hand, naming this case, as it
  adds `provider_account_blocked` on every rail. The census
  `prepare_is_unsupported_exactly_on_a_one_step_rail` holds the method to
  the capability on every rail.
- **`return_url: Some(..)` on both** — deliberately _not_ selected by flow.
  The core fills it for any charge whose merchant sent one and leaves it to
  the adapter to decide whether the rail has a use for it. A push rail's case
  would be vacuous if the field were `None`.

Seeding a redirect rail's `pay_token` keeps
`not_found_is_never_on_its_own_a_failure` a test of the rail's 404 rather
than an accidental test of our own missing-token branch. Only `pay_token` is
seeded — `notif_token` is deliberately absent, because no port method reads
one from a `ChargeRef`, and seeding a value nothing consumes is how a suite
starts describing a contract it does not check.

## Two techniques worth copying

### The request journal is the only witness for a request that should NOT happen

`requests_recorded_for` / `requests_matching` POST to the stub's own
`/__admin/requests/count`. Asserting on the adapter's return value alone
cannot distinguish "the redirect was refused" from "the redirect was followed
and the answer was then rejected for some other reason". Every case starts
its own container, so the journal is empty at the top of a test and needs no
reset. The count is dug out of the JSON by hand rather than with
`serde_json`, to keep this package's dev-dependency set minimal.

### The timeout lesson — build the client with production defaults

`start()` builds the `reqwest::Client` with `DEFAULT_CONNECT_TIMEOUT` and
`DEFAULT_REQUEST_TIMEOUT`, and puts the **short** deadline on the
`ProviderConfig` only. That is deliberate, and it was found the hard way:

> With the short deadline on the _client_, an adapter that ignored
> `ProviderConfig::request_timeout` entirely **still passed** — reqwest's
> client-level timeout fired for it, and the case proved nothing about the
> adapter. **Orange did ignore it**, on both its token call and every payment
> call, and this suite said it was fine.

A black-holed Orange host therefore held a worker task for as long as the
shared client allowed. With the deadline on the `ProviderConfig` alone, the
only thing that can make
`an_unavailable_rail_is_a_transport_error_never_a_decline` pass is the
adapter applying the configured deadline **per request**. Attach
`.timeout(config.request_timeout)` to every `RequestBuilder`, token mint
included.

## The case list

Capability-level (no rail, no container — these cover a rail added tomorrow
without anyone touching the file): `every_adapter_declares_coherent_capabilities`,
`adapter_codes_are_unique`, `unimplemented_operations_never_fabricate_success`,
`a_destination_is_offered_exactly_when_the_capability_demands_one`, and
`every_shipping_rails_refund_destination_agrees_with_its_parser` — the last
two added 2026-09-15 and 2026-09-16, the last of them as
`no_shipping_rail_returns_a_refund_to_the_paying_instrument` until 2026-10-17.
~~`refund_is_refused_when_the_capability_is_absent`~~ **no longer exists under
that name**; its subject is `a_rail_without_the_refund_capability_answers_unsupported`
below.

Per rail but container-free: `a_required_rail_parses_its_own_destination`
(2026-09-15).

Wire-level, once per rail: `the_submit_tells_the_rail_where_to_send_the_payer_back`,
`the_submit_tells_the_rail_where_to_call_back`,
`submit_returns_a_reference_and_a_flow_shaped_result`,
`duplicate_submit_reports_submitted_not_an_error`,
`not_found_is_never_on_its_own_a_failure`,
`a_declined_charge_maps_to_the_documented_failure_code`,
`the_declines_prove_every_code_each_rail_can_produce`,
`an_unavailable_rail_is_a_transport_error_never_a_decline`,
`bad_credentials_are_not_reported_as_a_payer_problem`,
`a_callback_body_round_trips_to_identifiers_only`,
`a_rail_without_the_refund_capability_answers_unsupported`,
`pending_then_successful_walks_the_scenario`,
`redirects_are_refused_and_never_followed`,
`an_oversized_rail_body_is_refused_at_the_cap`, the five refund wire cases
(`a_refund_on_a_rail_that_refunds_reaches_the_rail_and_is_accepted`,
`the_refund_is_addressed_to_the_payee_the_merchant_nominated`,
`a_refund_to_a_payee_the_rail_rejects_is_a_decline_and_never_an_accepted_transfer`,
`a_duplicate_refund_reference_is_accepted_and_never_paid_twice`,
`a_refund_never_puts_the_payees_number_in_a_log_line`), and the five
account-holder cases.

**`a_rail_without_the_refund_capability_answers_unsupported`'s name now
describes the arm that does not run**, and it is kept rather than renamed
because live pages and a dated verification record cite it. No rail declares
`supports_refunds: false` since 2026-09-15, so what runs is the other arm: a
rail advertising refunds must not answer `Unsupported`, and when it answers a
token the token must name **that** rail. The property the dead arm exercised —
that the port's `refund` default is `Unsupported` — moved to
`a_rail_with_no_refund_api_takes_the_default_and_answers_unsupported` in
`vpay-provider`, on a stub that overrides nothing. Keeping a case is not the
same as still proving it.

Orange-only, and **about the stub rather than about the adapter**: the four
hosted-page payer-window cases, plus
`a_test_number_typed_on_the_rails_hosted_page_reaches_the_documented_outcome`
(which since 2026-11-17, issue #106 in vpay#402, submits the page's own form
as a browser does), and three more from that change —
`the_payers_actions_on_the_hosted_page_sit_below_every_demo_mapping` (reads
both mapping files, no container),
`a_click_on_one_charges_page_does_not_decide_a_demo_amounts_charge` and
`a_hostile_return_url_survives_the_form_on_the_rails_page`. See the
`vpay-orange-money` skill before reading anything into them.
