---
name: vpay-mtn-momo
description: The MTN MoMo Cameroon adapter (`vpay-adapter-mtn-momo`) — a push rail, and the first rail vpay called for real (Notch Pay's sandbox followed on 2026-10-21). Covers the Collections token mint and the JSON-grant-body fix a real sandbox run found, the pure response-outcome functions (409 means accepted, 404 means NotFound), the wire-type serde and redaction rules, and the Disbursements `transfer` that `refund` became on 2026-09-15 — written, WireMock-proven and never once called against MTN. Load before changing anything under `backends/crates/vpay-adapter-mtn-momo` or its WireMock mappings.
---

# MTN MoMo — the push rail

> **Verified against vpay `a33aac61` (2026-09-29).** The 2026-10-21 correction
> under "Status as of 2026-09-16" was read against vpay `e28292d`
> (2026-10-21), the merge of vaam-apps/vpay#310. The 2026-11-17 `mtn-sandbox-test`
> paragraph was re-read at `c3358352` (vpay#402 on `master`). Version-sensitive claims below
> carry the date they became true — a feature in vpay's `master` may be absent
> from the tree you are editing. On an older or newer vpay, trust the
> repository over this page. See [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md).

`backends/crates/vpay-adapter-mtn-momo/` — `lib.rs` (transport + trait impl),
`token.rs` (auth), `wire.rs` (MTN's JSON), `mapping.rs` (MTN's vocabulary →
the core taxonomy).

Push: the payer is prompted on their own handset, **we** supply the
reference (`X-Reference-Id`), and status stays queryable by that reference
indefinitely. Both are what the poll ladder is built on.

**Status as of 2026-09-16**: ~~the one rail vpay has ever called for real~~
(**corrected 2026-10-21:** the first; vpay's `notchpay` adapter took
test-mode payments through Notch Pay's sandbox on 2026-10-21, see the
`vpay-notchpay` skill), and only on its **charge path**. A EUR PaymentIntent was created, confirmed and
settled against **MTN's sandbox** on 2026-09-15. No production rail, no real
payer, and MTN's sandbox rejects XAF — EUR is load-bearing in
`config/application-live.yml`. That run exercised the token mint,
`requesttopay` and the status query, **and nothing else**: not
`basicuserinfo`, and not the Disbursements `transfer` `refund` became on the
same day. See `docs/status/verification/2026-09-15.md` and
`docs/runbooks/live-sandbox-test.md`.

**Aggregate clarified 2026-10-20 from the firsthand confirmation of Valantine Suh (@Valsuh45),
who ran the tests:** the testing recorded on 2026-09-15 included **over seven
successful payments against MTN's real sandbox**. The session described above
had three attempts, two token-mint failures followed by one settlement; it is
one documented session, not the total of the testing. "The one rail" meant MTN
was the only provider called for real (until 2026-10-21, see above), not that
only one payment succeeded.

## Two products, two subscription keys, two token scopes

See [references/tokens-and-responses.md](references/tokens-and-responses.md).

## The token mint — the bug a WireMock suite could not see

See [references/tokens-and-responses.md](references/tokens-and-responses.md).

## Read the response with a pure function

See [references/tokens-and-responses.md](references/tokens-and-responses.md).

## The 500s that are our own misconfiguration

`mapping::CONFIGURATION_CODES` — `INVALID_CURRENCY`,
`NOT_ALLOWED_TARGET_ENVIRONMENT`, `INVALID_CALLBACK_URL_HOST` — arrive with
**HTTP 500** and are permanent until a human edits configuration. That is the
reason a 500 is never blindly retried here: `internal_error()` maps these to
`ProviderError::Config`, which stops the poll ladder, and everything else on
a 500 to `Transport`. A retry loop against them is an outage that looks like
a flake. All three vocabularies, row by row and with what each is evidenced
by, are in [references/failure-mapping.md](references/failure-mapping.md).

**What those errors may print (pending in vpay#406, issue #147,
2026-11-17).** The `basicuserinfo` URL carries the payer's MSISDN in its path,
and reqwest's own `Display` ends in `for url (…)`: every transport failure now
names the rail's **origin** only (`vpay_provider::http::redact_url`, through
`ProviderError::transport_from`). An unexplained 500 and a refused
`basicuserinfo` 400 keep the status, MTN's documented error fields and the
body's length — a `code` only if `http::rail_token` admits it — never free
text; the decode sites use `ProviderError::malformed_json`, because serde's
message quotes the value it choked on; 401/403 refusals of our keys are
`ProviderError::credentials_refused` (both products). A decline's rail text
still reaches `failure_raw`, not `Display`. Canaries:
`a_lookup_transport_failure_never_prints_the_payers_number` and four more in
this crate. The masked-MSISDN log lines (`+2376••••NNN`) were left as they are
— RFC-0002 D3.

## `wire.rs` — three rules

**Never `#[serde(rename_all = "snake_case")]` in that file.** That attribute
is the workspace convention for types modelling _vpay's own_ wire, so a field
added as `payTo` fails review. These model **MTN's** wire, which is camelCase,
and the per-field `#[serde(rename = "…")]` attributes are what make each one
exact. A blanket `rename_all` would be a no-op masked by those renames on the
fields that have one, and a **silent wire break** on the fields that do not.
Same for `token.rs`'s `TokenResponse`: a rail whose casing coincides with ours
today is not a promise about tomorrow.

**Liberal in, exact out.** A rail that starts quoting a number must not turn
a settled payment into a parse error the poll ladder retries forever (hence
the untagged `Scalar` and `Reason` enums); a request body that drifts from
the documented shape is a charge the rail refuses (hence the exact-equality
assertion in `the_request_body_has_the_documented_shape`). `amount` is a
decimal **string** here; Orange takes the same amount as a JSON number.

**`BasicUserInfo` redacts each name half separately.** It keeps two of MTN's
six fields, so `birthdate`, `locale`, `gender` and `status` have no home and
serde drops them where bytes first become a Rust value. Its `Debug` is
hand-written: it was derived until 2026-09-06, and a mutation showed the cost
— one `tracing::debug!(?parsed)` put a third party's name in an operator's
log and the conformance privacy case did **not** fail, because it grepped for
the joined `"Amina Nkeng"` and the derived `Debug` printed the two halves,
never adjacent. The field _names_ are still printed, or the "four dropped
fields have no home" test would pass vacuously.

## `refund` — written since 2026-09-15, and **never once called against MTN**

~~`refund` is `Err(ProviderError::NotImplemented("mtn_momo::refund"))`, the
workspace's only remaining token.~~ **Corrected 2026-09-15 (RFC-0003 § 5):**
it is a real `POST {base}/disbursement/v1_0/transfer`. The token is retired
and `verify-status` no longer counts it. Grep any page that still says
otherwise — the adapter's own module header was the most-read of the stale
copies and was fixed on review.

**Both of the next two paragraphs belong on any page that mentions this.
Either one alone is wrong.**

**The call is real.** A Disbursements subscription key, a separately scoped
bearer from `POST /disbursement/token/`, `X-Reference-Id` and the body's
`externalId` both set to `charge.reference_id`, and
`wire::Transfer { amount, currency, externalId, payee: { partyIdType:
"MSISDN", partyId } }` — `RequestToPay` with **`payee` in place of `payer`**,
a separate struct on purpose: one struct with a runtime `#[serde(rename)]`
would put the two products' bodies one boolean apart, and a `payer` on a
transfer is money leaving to the wrong party. `amount` is a decimal string on
both products. **No `X-Callback-Url`** — `parse_callback` reads a _charge_
reference, so a Disbursements notification would find no charge and be
`Malformed` on every delivery; the header goes in when a refund poll job
exists to pull forward.

**The rail has never answered it. Nothing in this repository has ever called
MTN's Disbursements product — not in production, not against the sandbox, not
once — and no REAL Disbursements credential exists in the project.** Every
deployment leaves `config/application.yml`'s three keys empty except the
e2e/demo compose stack, whose values are stubs aimed at a `wiremock/wiremock`
container (since 2026-09-16, so the SDKs' live refund suites reach the `202`).
So every assertion about this method — seven conformance cases and thirteen
unit tests, per `docs/status.md` read 2026-09-16 — is against a stub written
from MTN's own documentation, and **a body, header set or status table
faithful to that documentation but not to the rail would pass all of it**.
Writing "MTN refunds work" is this repository's cardinal sin;
`docs/status.md` § "`mtn_momo::refund` is written, WireMock-proven and
rail-unproven" is the long form.

**One of those seven is weaker than its name.**
`a_rail_without_the_refund_capability_answers_unsupported` describes an arm
that **no longer runs on any rail** — since 2026-09-15 no rail declares
`supports_refunds: false`. On MTN what is left is the weak half: whatever a
refunding rail answers, it is not "this rail cannot refund". The name is kept
on purpose, because live pages and a dated verification record cite it and
renaming would orphan a record that must not be rewritten. Do not cite it as
evidence that a refund works; the case that carries that weight is
`a_refund_on_a_rail_that_refunds_reaches_the_rail_and_is_accepted`, and it
reaches a WireMock container, not MTN. The `vpay-provider-adapters` skill's
conformance page has the full accounting of which case proves what.

Those three keys are also **three new `${VAR}` names** every environment
loading `config/application.yml` must define — the list went seven to ten on
~~2026-09-15~~ 2026-09-16 (the branch was written on the 15th; they reached
`master` with vaam-apps/vpay#178 on the 16th — `git log -S` on the file, and
vpay's `docs/flows/configuration.md`, say 2026-09-16). Empty is fine; **absent
is an unresolved placeholder and exit 78 in every mode of the one
`vpay-server` binary** (~~on both binaries~~: there has been one since
2026-09-07, issue #77), before any key check runs.

### `refund_outcome(status, body)` — the money-out table

Pure, like `submit_outcome`. Put new behaviour here, not in the request
builder.

| status        | outcome                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------- |
| `202`         | `Ok(Refunded { ref_extra: empty, fee: None })` — **accepted, not settled**                  |
| **`409`**     | **`Ok`**, same value — the rail already has this reference                                  |
| `400`         | `Rejected` with `mapping::failure_code(code)` — Collections' vocabulary                     |
| `401` / `403` | `Rejected{ProviderAccountBlocked}` — the **Disbursements** credentials                      |
| `500`         | `mapping::internal_error(..)` — the same `CONFIGURATION_CODES` table                        |
| other `5xx`   | `Transport`                                                                                 |
| `404`         | `Config` — likeliest symptom of a base URL with no Disbursements product                    |
| `3xx`         | `Malformed` — never followed; a hop would replay the key, bearer **and the payee's number** |

Three things about that table are worth not re-deriving.

**A 202 is `Ok` and means the rail took the instruction, not that the payee
has the money.** `transfer` is asynchronous exactly as `requesttopay` is, its
outcome is read from `GET /disbursement/v1_0/transfer/{referenceId}`, and this
adapter does not make that call because `ProviderAdapter` has no
`query_refund_status` and `Refunded` has no status field. A write path that
marked a refund `succeeded` on an `Ok` from here would assert something no MTN
response has said.

**409 → `Ok` is safe only under the reference invariant below.** It says "this
transfer was already instructed", which is what a crash retry needs to hear.

**The failure vocabulary is Collections' `ErrorReason`, reused as a stated
assumption.** MTN publishes no schema document for the Disbursement API at all
(re-checked 2026-09-11), so there is nothing to compare a Disbursements table
against.

### The reference the transfer carries — an invariant the core owes

`X-Reference-Id` and `externalId` are both `charge.reference_id`, and **that
is only correct if the core hands this method the refund's own
`provider_reference_id`** (RFC-0003 § 3 step 2; `refunds.provider_reference_id`,
migration `0017`). The port cannot express the difference — `refund` takes a
`ChargeRef`, which carries one reference — so one of the two has to be the
refund's, and it is this one. Hand it the _charge's_ reference instead and the
failure is silent: a second partial refund reuses a reference MTN has seen,
gets `409 RESOURCE_ALREADY_EXIST`, and is reported **accepted** — a refund the
merchant is told happened and for which no money moved.
`the_transfer_is_addressed_by_the_reference_the_core_supplied` pins what the
method does.

### The destination — `Required`, and a `None` is `Config`

`capabilities().refund_destination` is `RefundDestination::Required` (and
`supports_partial_refunds` is `true` here, unlike Orange). MTN has no "send it
back the way it came": the collection and the disbursement are different
products with different subscription keys.

`parse_destination` reads `destination[mtn_momo][msisdn]` and owns **only that
key** — `DESTINATION_MSISDN_KEY`, the one place in the workspace that spells
it. It is vpay's merchant-facing parameter (RFC-0003 § 1), not a field of
MTN's API, which is why it need not match `payee.partyId`. A missing key, a
non-string value (a JSON number is **refused, not coerced** — a leading `+` or
`0` does not survive one) and a blank string are each `Malformed`. The _number_
is validated by `RefundTarget::mobile_money`, not here: the adapter owns the
key, the port owns the number, and an adapter cannot construct an invalid
`RefundTarget` at all. So a bare `600000200` is refused here while
`GET /v1/account_holders` accepts it. **No message ever contains the value.**

A `None` destination is `ProviderError::Config` — RFC-0003 open question 6,
left to "the first adapter to make a real transfer call" and decided here. Not
`Rejected` (blames a rail nobody asked), not `Malformed` (there is no answer),
and not `Unsupported`/`NotImplemented`, which are both lies now.

### `fee: None`, and nothing settles a pending refund

MTN's documented transfer response has no fee field and its `202` carries an
empty body, so `Refunded::fee` is `None` — "the rail did not report a fee",
where `Some(zero)` would say "the rail said it was free". Collapsing them is
the exact defect issue #46 was filed about, and whether Disbursements reports
a fee at all is unverified, because the product has never been called.

It could not be written down anyway: there is **no refund poll ladder**
(RFC-0003 open question 8), so a transfer this rail **accepts** leaves the
refund `pending` indefinitely — `invoices.amount_refunded` never moves and
`refunds.fee` is written by nothing. Only a refusal moves a refund, and it
moves it to `failed`; `succeeded` is reached by
`Settlement::apply_refund_succeeded` alone and nothing a merchant can do
reaches it. **Do not write a page that narrates a refund reaching a payee.**

## See also

- [references/failure-mapping.md](references/failure-mapping.md) — the three
  vocabularies row by row, and what each is evidenced by.
- [references/account-holder-lookup.md](references/account-holder-lookup.md)
  — real code, never called against the real rail, two assumptions that fail
  quietly together, and the **second caller it gained on 2026-09-16**: the
  refund path refuses an unregistered payee through the same port method.
- `vpay-provider-adapters` skill — the port and the conformance suite.
- `docs/flows/adapter-mtn-momo.md`, `docs/reference/rails.md`,
  `docs/flows/failures.md`.
