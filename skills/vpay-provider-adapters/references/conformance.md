# The conformance suite

_Verified against vpay `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

`backends/tests/conformance/` — package `vpay-tests-conformance`, one test
file (`tests/adapter_conformance.rs`, ~3 250 lines as of 2026-09-16 — it was
~2 400 before the refund family landed; 3 256 lines, unchanged, at
`b747e5d5`) and one mappings directory per rail
under `wiremock/`.

## The rule

> ONE suite, parameterised over every adapter. **Adding a rail means making
> this pass — not writing a new suite.** That is the real test of whether the
> provider port is a port or just a folder.

The wire-level cases were written **before** the adapters, deliberately: this
file was the specification the MTN and Orange implementers coded against.

Nothing in it is `#[ignore]`d. `just verify-ignored` holds the count at
**zero** for this suite, so an ignored test here would be hiding a regression
rather than declaring an absence. **67 tests, 67 passed, 0 skipped as of
2026-09-16** (`docs/status/verification/2026-09-16-w3-merge.md`); it was 54 on
2026-09-15, before the refund-destination and refund-wire families. The test
file has not changed since, through `b747e5d5`, and the suite was not re-run
for this page. Only mappings moved (below).

## No `if rail == …` in a test body

Each case runs once per rail, against that rail's own stub container.
Differences are either capability values (`flow`, `supports_refunds`) or
table data. From the file's own header:

> If a case ever needs `if rail == MtnMomo` to pass, **the port has leaked
> and that is the finding, not the fix.**

The rail's name appears in **eight** table functions — seven until
`refund_body_pattern` joined them on 2026-09-15 — `mappings_dir`, `start`,
`documented_declines`, `declared_failure_codes`, `documented_callback_body`,
`callback_url_pattern` (an `Option` since 2026-10-20: `None` is a rail whose
callback URL is registered with the account, and the shared case then asserts
the URL appears **nowhere** in the stub's journal — RFC-0010 § 8's change,
carried by `notchpay`), `refund_body_pattern`, `return_url_pattern`; plus the
two places that construct **every** adapter rather than selecting one,
`adapters()` and `a_required_rail_parses_its_own_destination`.
`declared_failure_codes` reads the adapter's own `PRODUCED_FAILURE_CODES` —
the suite keeping its own copy of that list would be the failure mode the
list exists against.

## The stub is a container, never an in-process double

ADR-0006: a rail stub is a WireMock **host in configuration**, reached over
HTTP exactly as a real rail is. `vpay_testkit::containers::start_wiremock`
starts `wiremock/wiremock` from the **same** `wiremock/{rail}/mappings`
directory `compose.yml` bind-mounts, so a mapping fixed for one is fixed for
both.

**The Rust `wiremock` crate must never appear in this package's manifest.**
It is an in-process double that would replace the very transport these cases
exist to exercise. `cargo xtask verify-no-mocks` cannot police a
dev-dependency — the whole package is test-only — so the guard is a comment
in `Cargo.toml` plus the fact that nothing there would compile against it.

## The mapping contract a new rail must satisfy

Every case steers by **reference**: MTN matches the `X-Reference-Id` header,
Orange matches the body's `order_id` (which is `ChargeRef::reference_id`
rendered), and Notch Pay (2026-10-20, vaam-apps/vpay#295,
`357c825`) matches the initialize body's `reference` and the read's path. So
every rail stubs the **same UUIDs**, and adding a rail means adding one
mappings directory and a row per table function rather than editing a
case. **One Notch Pay mapping steers by the request instead** (2026-10-23):
`payments-process.json`'s first entry, priority 5, answers the sandbox's
`422` "Invalid CM Mobile Money" (`errors.phone` alone) to any process whose
`channel` is `cm.mtn` and whose `data.phone` is an Orange `+23769…` number,
because the refusal depends on that pair and not on the charge.
`notchpay_a_number_on_the_other_network_is_an_invalid_payer` drives it with
`REF_ACCEPTED`, a method type of `mtn_wallet` and an Orange number, and
expects `Rejected { invalid_payer }`; the two-way gate adds `invalid_payer`
for Notch Pay by hand, naming that case, as it adds `provider_unavailable`.
_(Read against vpay's `master` at `9499f09d` plus the pull request that adds `docs/status/verification/2026-10-23-notchpay-defaults-and-wrong-network.md`, restamped with its merge.)_

| constant          | UUID (low bits) | what your mappings must do                                                                                                                                                                                                                                                                                             |
| ----------------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `REF_ACCEPTED`    | `…0202`         | accept the submit (MTN 202; Orange 201 with a `pay_token` + `payment_url`)                                                                                                                                                                                                                                             |
| `REF_DUPLICATE`   | `…00dd`         | report the reference as already existing, **twice**, naming the **same payment** both times. A push rail with no key material at all; a redirect rail with the token it already minted. A redirect rail's pair must be a WireMock **scenario**, so the second answer is served by a mapping that _could_ have differed |
| `REF_UNKNOWN`     | `…0404`         | answer the status query `404`                                                                                                                                                                                                                                                                                          |
| `REF_UNAVAILABLE` | `…05aa`         | answer the status query `503`                                                                                                                                                                                                                                                                                          |
| `REF_SLOW`        | `…0560`         | answer the status query after a `fixedDelayMilliseconds` well above `SHORT_REQUEST_TIMEOUT` (100 ms)                                                                                                                                                                                                                   |
| `REF_SCENARIO`    | `…0ce0`         | a WireMock scenario: first status query `PENDING`, second `SUCCESSFUL`                                                                                                                                                                                                                                                 |
| `REF_REDIRECT`    | `…0302`         | answer the **submit** `307` with `Location: REDIRECT_TARGET`, **and** stub that path with the rail's _accepted_ answer                                                                                                                                                                                                 |
| `REF_HUGE`        | `…0b16`         | answer the status query `200` with a valid body padded past `MAX_RAIL_BODY_BYTES` (256 KiB)                                                                                                                                                                                                                            |
| decline block     | `…0f01…`        | one reference per documented failure reason in your `mapping.rs`                                                                                                                                                                                                                                                       |

**These UUIDs steer the adapter directly and are unaffected by payer
validation.** An MSISDN a mapping matches for an _integration_ or demo path,
through `POST /v1/payment_intents/{id}/confirm`, has had to be a valid
Cameroon mobile number since 2026-09-16. `vpay_api::v1::payer_fields` refuses
a documentation number such as `237600000400` with vpay's own `400` first. So
MTN's `requesttopay.json` decline row matches `237670000400`. Keep a mapping
that proves a _rail's_ decline on a number vpay will let through.

Plus one `ProviderConfig` whose credentials are wrong (`Credentials::Rejected`
in `start`), and a mapping answering it `401`, to prove a credential failure
is not reported as a payer's problem.

`REF_REDIRECT`'s target is stubbed with the _accepted_ answer on purpose: a
followed redirect then fails `redirects_are_refused_and_never_followed`
twice over — once because `submit` would return `Ok`, and once because the
request would appear in the stub's journal.

## The refund family — new on 2026-09-15, and what it does not prove

Five wire cases plus two container-free ones, all steered by **the refund's
own reference**, never the charge's:

| constant                    | value           | what your mappings must do                                                    |
| --------------------------- | --------------- | ----------------------------------------------------------------------------- |
| `REF_REFUND_ACCEPTED`       | `…0d02`         | accept the transfer (MTN: `202` with an empty body)                           |
| `REFUND_PAYEE`              | `+237600000200` | the payee, as a merchant sends it — the registered-holder number reused       |
| `REFUND_PAYEE_CANONICAL`    | `237600000200`  | the same payee in the shape `RefundTarget::mobile_money` hands the rail       |
| `REFUND_PAYEE_UNREGISTERED` | `+237600000404` | a payee the rail refuses — asserted a **decline**, never an accepted transfer |

`REF_REFUND_ACCEPTED` is deliberately **not** `REF_ACCEPTED`: the refund
path's reference is the refund's own, and a suite reusing the charge's would
model the very confusion that makes a second partial refund of one charge come
back `409 RESOURCE_ALREADY_EXIST` and be reported as _accepted_.

The payee is built by calling the adapter's **own** `parse_destination` (the
suite's `refund_destination()` helper), not by this file constructing a
`RefundTarget` — so every case exercises the wire key the adapter owns as well
as the transfer it produces.

**`claims_refunds` gates the wire cases on three states, not two.** It tested
only `supports_refunds` until 2026-09-15; both halves moved that day and left
a pair it could not express:

| Rail           | `supports_refunds` | `refund`                                 | the wire cases                    |
| -------------- | ------------------ | ---------------------------------------- | --------------------------------- |
| `mtn_momo`     | `true`             | written — MTN's Disbursements `transfer` | run                               |
| `orange_money` | `true`             | `NotImplemented("orange_money::refund")` | assert the token, then return     |
| _(none today)_ | `false`            | the port's default                       | assert `Unsupported`, then return |

The middle state is **not a silent skip**: a rail that declares the capability
and has not built the call owes a `NotImplemented` token naming _itself_, and
that is asserted through the same container the wire cases use, so the
`orange_money` parameterisation of every refund case still proves something.
Gating on the capability alone made
`a_duplicate_refund_reference_is_accepted_and_never_paid_twice` fail on Orange
the moment the two branches met.

**What `a_refund_on_a_rail_that_refunds_reaches_the_rail_and_is_accepted`
proves, and what it does not.** MTN's stub answers `202` **only** for a
request carrying the bearer minted from `/disbursement/token/` _and_ the
per-product `Ocp-Apim-Subscription-Key`; anything else — the Collections
bearer already in the adapter's cache, the Collections key, a plural path
segment — matches no mapping and becomes `ProviderError::Config`. The `submit`
before it is not decoration: it puts a Collections bearer in that cache first,
so the case fails if the refund reuses it. What none of it proves is that
**MTN behaves this way** — nothing in this repository has ever called MTN's
Disbursements product, in sandbox or anywhere else, and a stub faithful to the
documentation but not to the rail would pass every assertion.

Two cases run with **no container at all**, because parsing a merchant's
parameters is pure: `a_destination_is_offered_exactly_when_the_capability_demands_one`
pins the suite's own helper (measured 2026-09-15: with its `Required` arm
returning `None`, all 54 cases then in the suite still passed), and
`a_required_rail_parses_its_own_destination` asserts the property no adapter
can assert about itself — that a rail declaring `Required` has actually
**overridden** `parse_destination` rather than inheriting the port's
`Unsupported`, canonicalises the payee, and refuses `600000200`,
`not a phone number`, `+0600000200`, `+1234567` and an **empty sub-map** as
`Malformed` without any refusal naming the value it refused.

`every_shipping_rails_refund_destination_agrees_with_its_parser` is the rule
the premise guard became on 2026-10-17: a rail declaring
`RefundDestination::Required` must have overridden `parse_destination`, and a
rail declaring `Origin` must **not** have — the port's `Unsupported` is the
permanent, correct answer there. It admits an `Origin` rail. On `master` at
`b8be107` it drives none, because no shipping rail declares `Origin`.
**`notchpay` does** (2026-10-20, vaam-apps/vpay#295, `357c825`), so
there the `Origin` arm has a live case. _(Until 2026-10-17 it was
`no_shipping_rail_returns_a_refund_to_the_paying_instrument`, which asserted
that every shipping rail declares `Required` and listed three debts as the
price of relaxing it — an integration case sending `destination` to an
`Origin` rail through `POST /v1/refunds` and asserting the `400`, a case that
a refund **without** one succeeds there, and RFC-0003 § 1 amended. All three
were paid in the change that renamed it: the two cases are
`an_origin_rail_refuses_a_destination_through_the_route` and
`a_refund_without_a_destination_succeeds_on_an_origin_rail_and_names_the_payment`
in `backends/tests/integration/tests/refunds.rs`, on an `Origin` rail that
exists only in that test binary.)_

## The account-holder family — and the digits-only rule

See [conformance-the-account-holder-family.md](conformance-the-account-holder-family.md).

## What a conformance charge stands for

See [conformance-the-account-holder-family.md](conformance-the-account-holder-family.md).

## Two techniques worth copying

See [conformance-the-account-holder-family.md](conformance-the-account-holder-family.md).

## The case list

See [conformance-the-account-holder-family.md](conformance-the-account-holder-family.md).
