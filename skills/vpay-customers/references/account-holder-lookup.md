# `GET /v1/account_holders` — the three-way answer and three provisional controls

_Verified against vpay `b747e5d5` (2026-09-23). § "The three controls" and
every 2026-11-17 note were re-read at `c3358352`, after vpay#404 (issue #56
and #152) merged — on an older `master` the controls do not exist.
Version-sensitive claims carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

"Whose mobile-money account is this number?" Built for issue #47: an integrator
whose refund flow lets a buyer nominate a _different_ number must match the
nominated account's registered name against the buyer's verified one.

Code: `backends/crates/vpay-api/src/v1/account_holders.rs`. Flow page:
`docs/flows/account-holder-lookup.md`.

**This is the only route on `/v1` that returns information about a person who
is not the caller.** Everything below follows from that.

## Since 2026-09-16 the route is not the only caller — and that moves three rules

`POST /v1/refunds` asks the same question about a nominated payee before it
instructs a transfer (`vpay_api::v1::refunds::verify_registered_holder`),
branching on `Capabilities::supports_account_holder_lookup` and never on a
rail code — so it runs on `mtn_momo` and is skipped on `orange_money`, where
RFC-0003 § 1 accepts the destination unverified.

**It goes through `account_holders::ask_rail`, not through the adapter.** It
reached the adapter directly until review on 2026-09-16, which broke two
stated properties at once: `vpay_account_holder_lookups_total` stopped being
_every_ lookup vpay makes — under the very alarm the flow doc asks an operator
to set on a sustained `not_found` rate — and a refused payee left **no trace
at all**, because the refusal happens before any row, any attempt and any rail
instruction. `ask_rail` is now the single place that can break rules 3 and 4
below, which is the point of it. It carries a `caller` **`tracing` field**
(`v1_account_holders` / `v1_refunds_create`) and deliberately **not** a second
metric label: the counter stays at one label, and only a log needs the two
apart.

What follows for the rest of this page:

- **the four rules below now describe every lookup vpay makes**, not this
  route's;
- **the controls govern _lookups_, not a path.** A merchant can ask the same
  question through `POST /v1/refunds` and read the answer off the `400`, so
  since 2026-11-17 the scope, the rate-limit budget and the audit journal all
  sit in `ask_rail` and the refund path, not on this route alone;
- **the refund caller never compares a name.** It branches on `Some`/`None`:
  registered means the transfer may be attempted, `Ok(None)` is a `400` naming
  `destination`, and an `Err` keeps its `502`/`500`. vpay holds no verified
  buyer name to compare against — matching names stays the merchant's job,
  which is what this route is for.

## The three-way answer, and why nothing may collapse it

| The port says      | `/v1` answers                                                                     | What it means                                          |
| ------------------ | --------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `Ok(Some(holder))` | `200`, `name: "…"`, `verified: true`                                              | the rail named a holder                                |
| `Ok(None)`         | `200`, `name: null`, `verified: false`                                            | **the rail answered and has no record of this number** |
| `Err(..)`          | the classified status — `502` unreachable, `500` misconfigured, `400` no such API | **nobody asked, or the rail could not answer**         |

The middle row is a fact about the **number**. The bottom row is a fact about
the **lookup**. Issue #47's caller refuses on both, but only one of them is the
buyer's to fix and only one is worth paging an operator about. **A rail that
could not be reached, reported as `Ok(None)`, tells an integrator that a real
person's real account does not exist.**

So: `Ok(None)` is documented on the port method as "the rail has no record,
never we could not ask"; the MTN adapter maps **exactly one** status (`404`) to
it; and `ask_rail` **matches** on the result rather than `?`-ing it — which is
also what lets the counter see the failure, for both callers.

Since 2026-09-16 the bottom row also decides whether a **refund** is refused.
`verify_registered_holder` turns `Ok(None)` into a `400` naming `destination`
and lets an `Err` keep its own class, so an unreachable rail refuses the
merchant's refund as a server error rather than telling them their payee does
not exist.

### The silent-total-failure mode to watch for on the first real call

Two MTN facts are unverified because **this endpoint** has never been called
against the real sandbox — the 2026-09-15 live run covered the token mint,
`requesttopay` and the status query and nothing else: the case of the
`accountHolderIdType` path segment, and whether MTN answers `404` for an
unknown holder at all (it documents `200`, `401` and `500` only).
**Wrong together they are silent.** A wrong path segment makes MTN's gateway
answer `404` to _every_ lookup, and `404 → Ok(None)` renders every one as
`{"name": null, "verified": false}` with HTTP `200`: a total misconfiguration
looks exactly like "nobody in Cameroon is registered", with nothing in
`vpay_account_holder_lookups_total` but a `not_found` rate of 1.0. The first
sandbox call should check a number known to be registered before it trusts a
`not_found`; an operator should alert on a sustained `not_found` rate near 1.0.
Reversing either decision costs one constant
(`vpay_adapter_mtn_momo::ACCOUNT_HOLDER_ID_TYPE`) or one match arm.

**Since 2026-09-16 that failure mode also refuses money.** The same
`Ok(None)` is what `POST /v1/refunds` turns into a `400 destination`, so a
mis-cased path segment would refuse **every** MTN refund with "the nominated
payee is not a registered account" — for payees that are all perfectly real,
and still with nothing but a `not_found` rate of 1.0 to see it by.

## Privacy rules that apply here and nowhere else

**1. A name, and nothing else.** MTN's `basicuserinfo` body is OIDC-shaped and
carries `given_name`, `family_name`, `birthdate`, `locale`, `gender`, `status`.
vpay reads two. The projection is `vpay_adapter_mtn_momo::wire::BasicUserInfo`,
which has **no field** for the rest, so serde drops them at the first point the
bytes become a Rust value and a field MTN adds tomorrow is dropped by the same
rule with no edit. `vpay_provider::AccountHolder` carries one private `String`
and a hand-written `Debug` that redacts even that, so a `{:?}` of a holder — or
of any `Result`/`Option` containing one — cannot print a name.

**2. The name and the number are never stored — but since 2026-11-17 the
question is.** ~~Nothing is persisted. Not the name, not the number, not the
fact that the question was asked.~~ _(True until vpay#404, issue #56.)_
Every lookup, from either caller, now writes two `audit_events` rows (see §
"The three controls" below): `initiated` before the rail is asked and a
terminal outcome after, carrying an HMAC of `tenant:canonical MSISDN` — never
the raw number, never the name. The tension this rule used to name — an audit
trail _is_ a record of who asked about whom — was resolved by keying the
target, on a **provisional** answer to RFC-0002 D3.

**3. Logs carry a masked number and never a name.** One line per lookup, at
`info` (`warn` on a rail failure), carrying the rail's code, `+2376••••200`,
whether a holder was found and which caller asked. **The bullet count is fixed, not one per hidden
digit** — a mask whose length revealed the input's length would be a small
oracle for free. ~~A gap, named: nothing writes `charges.payer_ref_masked` yet;
the confirm path stores `NULL`, and this route's mask is the first producer of
the shape in the workspace.~~ **Pending in vpay#406 (issue #79 item 4,
2026-11-17):** the confirm path writes `charges.payer_ref_masked` as
`+237••••67` — the first three and last two digits, four bullets — from
`vpay_core::privacy::payer_msisdn_mask`, and migration `0062` backfills and
constrains it. **That is a different shape from this log mask on purpose:**
#79 decided the stored column only; the log lines keep `+2376••••NNN` because
the log and telemetry shape is RFC-0002 D3, still open. Do not unify them
without that decision.

**4. No metric label carries the number, the name, the merchant, or even the
rail.** `vpay_account_holder_lookups_total{outcome}`, `outcome` one of
`found` / `not_found` / `unsupported` / `error`
(`vpay_core::metrics::account_holder_outcome`). A Prometheus label is retained,
queryable and shipped wherever the scrape goes. The four outcomes are not
derivable from the HTTP status — `found` and `not_found` are both `200`, which
is why the series exists at all. `unsupported` covers every refusal decided on
`payment_method_type`; `error` covers a **malformed `msisdn`** as well as rail
trouble, which is a merchant's mistake sitting in a label an operator reads as
an outage (a fifth `invalid_request` value is a reserved decision recorded on
the constant).

## The three controls — BUILT on 2026-11-17, every value PROVISIONAL

See [account-holder-lookup-the-three-controls-built.md](account-holder-lookup-the-three-controls-built.md).

## The wire, and two more shapes that are decisions

See [account-holder-lookup-the-three-controls-built.md](account-holder-lookup-the-three-controls-built.md).

## Capability, not provider code

See [account-holder-lookup-the-three-controls-built.md](account-holder-lookup-the-three-controls-built.md).

## ~~The tenant is bound and unused, on purpose~~ — used since 2026-11-17

See [account-holder-lookup-the-three-controls-built.md](account-holder-lookup-the-three-controls-built.md).
