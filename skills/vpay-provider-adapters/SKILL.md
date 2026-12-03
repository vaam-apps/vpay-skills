---
name: vpay-provider-adapters
description: The vpay provider port (`vpay-provider`) and how to add a payment rail — the `ProviderAdapter` trait and its fourteen methods as of 2026-10-23 (payer_fields since 2026-09-16, accepted_exposure since 2026-10-20, prepare, default_callback_registration and verify_callback since 2026-10-23), the `Unsupported` vs `NotImplemented` rule that decides which error a missing operation returns, the rail-agnostic refund destination (`RefundDestination`, `RefundTarget`, `parse_destination`), the capability flags the core branches on instead of provider codes, the shared HTTP/token modules, the shared conformance suite a new adapter must pass, where per-provider state is written (`docs/status/providers.md`), the Draft designs for Stripe and PayPal adapters and for callback registration (RFC-0010, -0011, -0013), and the Notch Pay rail (RFC-0012), admitted under ADR-0031 and merged, called against Notch Pay's sandbox only (2026-10-21, step 5; load `vpay-notchpay` for it). Load this before writing or changing any `vpay-adapter-*` crate, before touching `backends/crates/vpay-provider`, and before adding a rail.
---

# The provider port, and adding a rail

> **Verified against vpay `a33aac61` (2026-09-29).** The two Notch Pay passages
> that say what step 5 did ("RFC-0012" in the RFC list, and "`backends/crates/vpay-notchpay`
> is the Notch Pay client") were also read against vpay `e28292d`
> (2026-10-21), the merge of vaam-apps/vpay#310. The RFC-0013 entry's
> sentence on what Notch Pay's sandbox stored for an API-created endpoint was
> read against vpay `82a68f4e` plus the pull request that adds
> `docs/status/verification/2026-10-23-notchpay-sandbox-two-step-and-channels.md`,
> restamped with its merge. The method count, the
> `default_callback_registration` bullet and the RFC-0013 entry's
> `callbacks.register` default were read against vpay's `master` at `9499f09d` plus the pull request that adds `docs/status/verification/2026-10-23-notchpay-defaults-and-wrong-network.md`, restamped with its merge. Version-sensitive claims below
> carry the date they became true — a feature in vpay's `master` may be absent
> from the tree you are editing. On an older or newer vpay, trust the
> repository over this page. See [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md).
> What they say about Notch Pay's 2026-10-24 webhooks (the
> `default_callback_registration` bullet, the RFC-0012 and RFC-0013 entries
> and the RFC-0014 heading) was read against vpay `4df5e0d2` (2026-10-24), the
> merge of vaam-apps/vpay#364. The 2026-11-17 bullet on what an error may say
> about a payer was read on the unmerged vpay#406 (`ea604522`); restamp when
> it lands.

One trait, `vpay_provider::ProviderAdapter`, in
`backends/crates/vpay-provider/src/lib.rs`. The core owns the payment
lifecycle, ledger, reconciliation and failure taxonomy; an adapter owns
exactly one rail's wire protocol (ADR-0002).

**`if provider == "mtn_momo"` outside a `vpay-adapter-*` crate is a defect,
and nothing greps for it.** The structural guard is that the port is only
ever held as `Box<dyn ProviderAdapter>` — which is also why the trait is
`#[async_trait]` rather than using native `async fn`, since that is not
dyn-safe. The core branches on capability _values_, never on a code.

## The headline: `Unsupported` vs `NotImplemented`

Two ways for an operation to be absent, and they are not interchangeable.
Getting this wrong is the single most likely mistake in an adapter.

|                     | `ProviderError::Unsupported`                              | `ProviderError::NotImplemented("crate::fn")`                              |
| ------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------- |
| Means               | **The rail has no such API, permanently**                 | **Unbuilt work on our side**                                              |
| Whose fact          | the rail's                                                | ours                                                                      |
| Capability flag     | `false`                                                   | stays **`true`** — the rail can do it                                     |
| How to produce it   | do **not** override the trait method; inherit the default | **override** the method and return your own token                         |
| Category / severity | `Conflict` (409), severity overridden to `Error`          | `NotImplemented`                                                          |
| Seen by             | nothing — it is a settled answer                          | `cargo xtask verify-status`, which fails if it is not in `docs/status.md` |

`refund`, `parse_destination` and `account_holder_name` all default to
`Err(ProviderError::Unsupported)` in the trait.

**The trap:** a rail whose API _does_ exist but which you have not written
must **override the default with its own `NotImplemented` token**. Inheriting
`Unsupported` would hide our gap as a fact about the rail, and
`verify-status` would never see it.

~~`vpay_adapter_mtn_momo::Adapter::refund` is the live example, and
`vpay-adapter-orange-money` does the opposite: it does not override `refund`
at all, because Orange documents no refund API for Web Payment.~~
**Corrected 2026-09-16 — both halves of that moved on 2026-09-15 (RFC-0003
§ 5), and the example is now the other rail:**

| Rail           | `supports_refunds` | `refund` answers                                       |
| -------------- | ------------------ | ------------------------------------------------------ |
| `mtn_momo`     | `true`             | a real `POST /disbursement/v1_0/transfer`              |
| `orange_money` | `true`             | `NotImplemented("orange_money::refund")` — the example |

**Neither shipping rail answers `Unsupported` for `refund` any more**, and a
skill, doc or test that says one does is stale. Orange's flag flipped because
an Orange refund _is_ an outbound transfer: the rail refunds, so `Unsupported`
would be a lie about Orange, and what is missing is vpay's work — this
repository holds no Orange transfer specification. The reason changed, not
just the value.

`cargo xtask verify-status` therefore reported **exactly one** token from
2026-09-16 — Orange's — down from eight on 2026-09-03 and from **two** partway
through 2026-09-15. **It reports two again with the Notch Pay adapter
(2026-10-20, vaam-apps/vpay#295, `357c825`):
`notchpay::refund`**, a third rail that refunds and whose refund vpay has not
written (`vpay-notchpay` skill). `orange_money::refund` is the same string that left the
list on 2026-09-03 meaning something else entirely (then: Orange has no refund
API; now: vpay has not written the transfer), so do not read a token's
reappearance as a regression. The gate also gained a **third direction** on
2026-09-15 — a token whose prefix names a shipping rail must live in **that
rail's crate** — because the two older directions compare token _strings_ and
a copy-paste between adapters was invisible to both. See
[references/adding-a-rail.md](references/adding-a-rail.md) § 8.

`Unsupported` is a 409 for the merchant but `Severity::Error` for us:
reaching that arm means the core skipped the `Capabilities` check it is
supposed to branch on first, and logging it at `Conflict`'s default `Info`
would bury our own bug among merchants' typos.

**Where a provider's gaps are written down: `docs/status/providers.md`
(since 2026-10-20).** One matrix, a row per provider (`mtn_momo`,
`orange_money`, `notchpay`, `stripe`, `paypal` and `flutterwave` as of
2026-10-20 — the last has no RFC and no code, and its admission is `unknown`;
`fapshi` since 2026-10-23, also with no RFC and no code, from a desk study)
and a column per thing the port asks of an adapter. It writes a gap
by the rule above and by no other: a cell reads **unsupported** where the rail
cannot (`ProviderError::Unsupported`, the capability flag `false` beside it)
and **token** where the rail can and vpay has not
(`NotImplemented("rail::op")`, declared in `docs/status.md`). The rest of its
legend — `proven`, `stub-only`, `sandbox`, `client`, `designed`, `gated`,
`unknown` — says how far a real call is. It says no new error type is needed
and none should be added: a third "not supported" would be a second way of
saying one of these two. Read the row before you touch a rail, and move the
row in the same change that moves the rail. **No gate reads the matrix**:
`verify-status` reads the tokens in `docs/status.md` and nothing here, and the
page itself says deriving its capability columns from each adapter's
`Capabilities` is not built — so a stale cell fails nothing.

## The methods

See [references/methods.md](references/methods.md).

## Capabilities

See [references/capabilities.md](references/capabilities.md).

## The refund destination — `RefundDestination`, `RefundTarget`, `parse_destination`

New on 2026-09-15 (RFC-0003 § 1 and open question 4). A refund on a
mobile-money rail is an **outbound transfer**, so it needs a payee; a refund
on a card or wallet goes back to the instrument that paid. The port carries
that difference as a capability, never as a rail code.

| `refund_destination` | The core, before it calls `refund`                                                                                           | `destination` argument |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| `Required`           | refuses a request **without** a payee                                                                                        | always `Some`          |
| `Origin`             | refuses a request **carrying** one (accepting and dropping it would tell a merchant their nominated payee had been honoured) | always `None`          |

Both rails vpay carries declare `Required`, so the `Origin` arm ships with
**no shipping example**. Since 2026-10-17 (RFC-0010 § 7, delivery step 1) it
has an integration guard instead of a census: two cases in
`backends/tests/integration/tests/refunds.rs` drive `POST /v1/refunds` on an
`Origin` rail that exists only in that test binary —
`an_origin_rail_refuses_a_destination_through_the_route` (the `400`) and
`a_refund_without_a_destination_succeeds_on_an_origin_rail_and_names_the_payment`
(the accepting arm). The conformance case
`every_shipping_rails_refund_destination_agrees_with_its_parser` states the
rule — a `Required` rail overrides `parse_destination`, an `Origin` rail does
not — and no longer asserts that no `Origin` rail ships. _(Until 2026-10-17
that case was `no_shipping_rail_returns_a_refund_to_the_paying_instrument`,
whose message listed those two cases and an RFC-0003 § 1 amendment as the
price of relaxing it; all three were paid in the change that renamed it.)_

**An `Origin` rail is told which payment it unwinds.** The refund
`ChargeRef`'s `ref_extra` carries the charge's `provider_txn_id` under
`vpay_api::v1::refunds::REFUND_PROVIDER_TXN_ID_KEY` (the string
`provider_txn_id`), or nothing when the charge recorded none — the column is
nullable, and a `Required` rail never needs it. A `Required` rail ignores the
key; both shipping adapters do, and a `Required` adapter that reads it is a
bug. An `Origin` adapter reads it and answers `ProviderError::Config` when it
is missing — the port's settled answer for a broken invariant: never an
invented id, never a decline. Until 2026-10-17 `ref_extra` was empty on every
refund.

**The adapter parses the wire shape, not the core.** The merchant sends
`destination[<rail_code>][…]`; the core strips its own envelope — the outer
key is a `code()`, which is core knowledge by definition — and hands the
**rail-scoped inner map** to `parse_destination`. Symmetric with
`parse_callback`, and that symmetry is the whole point: a bank-account
upstream tomorrow is a new adapter method body and **zero core change**. Both
shipping adapters read the key `msisdn`.

**The adapter owns the key; the port owns the number.**
`RefundTarget::mobile_money` is **fallible and canonicalising** (maintainer's
decision, 2026-09-15 — it was infallible before), the field is private and
that constructor is the only way in, so an invalid destination cannot be
built and no adapter re-spells the rule. It **requires a leading `+`**,
unlike `GET /v1/account_holders`, which still takes the bare national form.
The full rules — the `+` asymmetry, why a refusal may never name the number,
and why `parse_destination`'s `Malformed` must be **translated** by its
caller rather than forwarded — are in
[references/adding-a-rail.md](references/adding-a-rail.md) § "A `Required`
rail".

**If the core's invariant is ever broken — a `Required` rail handed `None` —
answer `ProviderError::Config`.** Settled 2026-09-15 by
`vpay_adapter_mtn_momo::Adapter::refund`, the first adapter here to make a
real transfer call (RFC-0003 open question 6). Not `Rejected`, which blames a
rail nobody asked; not `Malformed`, which is about an answer that does not
exist; not `Unsupported` or `NotImplemented`, which on a rail that refunds
are both lies. `Config` is the closest true sentence the enum offers, and
what matters is its classification — it stops the poll ladder, it pages, and
it never reaches a payer as a decline.

## An `Ok` from `refund` is an acceptance. It is **not** a settlement

Read this before writing anything that turns a `Refunded` into a stored
status. `Refunded` has **no status field** and the trait has **no refund
status read** — there is no `query_refund_status` to pair with `query_status`.
So the strongest thing an adapter can mean by `Ok` is _the rail took the
instruction_, and on the one rail that implements it that is literally so:
MTN's Disbursements `transfer` answers `202 ACCEPTED` with an empty body and
its outcome is read back from
`GET /disbursement/v1_0/transfer/{referenceId}`, **a call vpay does not
make**.

A caller that writes `refunds.status = 'succeeded'` on an `Ok` is telling a
merchant money moved on the strength of a response that did not say so.
`pending` is what an `Ok` supports, and `pending` is what `POST /v1/refunds`
writes. RFC-0003 open question 8 stays open because closing it needs a refund
poll ladder that does not exist. **No rail has ever returned money to
anyone**, and `mtn_momo::refund` is WireMock-proven and rail-unproven: no real
MTN Disbursements credential exists in this project, so a deployment reaching
that call today gets `ProviderError::Config` naming the credential it lacks.

## What the port owns, and an adapter must not re-implement

See [references/what-the-port-owns.md](references/what-the-port-owns.md).

## `ProviderConfig` is per deployment today, whatever its doc says (2026-10-16)

See [references/provider-config.md](references/provider-config.md).

## Proposed port changes that do not exist (2026-09-23)

See [references/proposed-port-changes.md](references/proposed-port-changes.md).

## Method types and the router (built 2026-10-23)

See [references/method-types-and-router.md](references/method-types-and-router.md).

## Where to go next

- [references/adding-a-rail.md](references/adding-a-rail.md) — the full
  checklist, including two corrections to `docs/flows/provider-port.md` you
  must not follow literally, and what a `Required` rail owes.
- [references/adding-a-rail-4b-a-required-rail.md](references/adding-a-rail-4b-a-required-rail.md) — continues `references/adding-a-rail.md`: 4b. A Required rail: parse_destination, and the rules around the number.
- [references/conformance.md](references/conformance.md) — the shared suite,
  the mapping contract a new rail's stubs must satisfy, and the techniques.
- [references/conformance-the-account-holder-family.md](references/conformance-the-account-holder-family.md) — continues `references/conformance.md`: The account-holder family — and the digits-only rule.
- `vpay-mtn-momo` skill — the push rail in detail.
- `vpay-orange-money` skill — the redirect rail in detail.
- `vpay-notchpay` skill — the aggregator push rail admitted under ADR-0031,
  and its production risk.
- `docs/status/providers.md` (the per-provider matrix, 2026-10-20),
  `docs/plans/2026-10-23-fapshi-evaluation.md` (Fapshi, a desk study),
  `docs/reference/vpay-notchpay.md` (the client crate, 2026-10-20),
  `docs/rfc/0012-notchpay-adapter.md`,
  `docs/rfc/0013-vpay-registers-its-own-callbacks.md`.
- `docs/reference/rails.md`, `docs/flows/provider-port.md`,
  `docs/adr/0002-provider-port.md`, `docs/adr/0011-error-modelling.md`.

- [references/notchpay-client-fapshi-and-rfc-0014.md](references/notchpay-client-fapshi-and-rfc-0014.md) — continues `references/proposed-port-changes.md`: The Notch Pay client, Fapshi, and RFC-0014.
