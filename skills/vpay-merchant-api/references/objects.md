# Wire objects

_Verified against vpay `b747e5d5` (2026-09-23); the struck staff-surface paragraph at `f885170c` (2026-10-27, vaam-apps/vpay#383) and its correction at `10f42747` (2026-10-30); the refund `destination` paragraphs at `98f4d32b` (2026-10-24, vaam-apps/vpay#363); the `payment_method_details` row and paragraph, the key count and the routing sentences at `08fb2566` (2026-10-24, vaam-apps/vpay#365). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Every wire DTO lives in one module: `vpay_api::model`
(`backends/crates/vpay-api/src/model.rs`). They are rendered, never returned as
errors, and never deserialised from a merchant's request — request shapes are
separate `Deserialize` structs in each `v1::*` handler module.

## The rule that governs every object here

**`#[serde(skip_serializing_if)]` is the exception in this module, never the
default**, deliberately. Every other key is present on every render, so an SDK can model a field as
_required and nullable_ and an absent key never means "unknown". `name: null`
on an `account_holder` is a **meaningful answer** — "the rail does not know
this number" — which an omitted key could not express.

The module header says there is none "anywhere below". There are **five**
attributes on **four** types in `vpay-api/src/model.rs`, all on the payer
surface or an erased customer, each argued in place:

- `CheckoutSessionForPayer::merchant` — present only on the payer surface;
- `RailSpec::display_name`, and both of `RailDisplayName`'s `en`/`fr` — the
  payer surface's per-rail descriptor, since 2026-09-16 (vpay#186); omitted
  when the deployment configured no name, "matching `merchant`'s convention";
- `CustomerObject::deleted` — present only on an erased customer.

_(This said "two exceptions" until 2026-09-23, when the restamp first wrote
"four sites". That counted types, not attributes; `RailDisplayName` carries
two. The `RailSpec` and `RailDisplayName` attributes postdate the `d3a8810b`
stamp.)_

~~The staff surface (`vpay-api/src/staff/mod.rs`) has four more:
`otpauth_uri`, `enrolment`, `access_token` and `access_token_expires_at`,
each on a sign-in or enrolment response rather than a `/v1` object.~~
**Corrected 2026-10-27:** vaam-apps/vpay#383 deleted `vpay-api/src/staff/`
with the staff sign-in, and those four went with it. As of vpay `f885170c`
no `skip_serializing_if` remains anywhere in `vpay-api/src/` outside
`model.rs`; the console-key object on `/svc/v1` (`vpay_api::svc`) carries
none. **Corrected 2026-10-30:** vaam-apps/vpay#390 (VPA-3) restored
`vpay-api/src/staff/`, and at `10f42747` its `mod.rs` carries the same four
again (`otpauth_uri`, `enrolment`, `access_token`, `access_token_expires_at`),
served only where `human_login` is. They are still the only ones outside
`model.rs`.

If you add a field, add it unconditionally. `cargo xtask verify-serde` checks
the _naming_ convention (snake_case on the wire, with a table of exemptions in
ADR-0016) but not this rule; the rule is held by the module's own tripwire
tests, which pin each object's exact key set (e.g.
`the_refund_object_is_the_documented_ten_keys`). **Adding a key to an object
breaks its tripwire test on purpose** — update the count and the SDKs together.

## Id prefixes

`vpay_core::ids` owns all of them, with `is_well_formed(prefix, id)` and a
minting function per type.

| Prefix  | Object                                                                                                                                                                       |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pi_`   | PaymentIntent                                                                                                                                                                |
| `ch_`   | Charge (internal — never on the wire)                                                                                                                                        |
| `re_`   | Refund                                                                                                                                                                       |
| `evt_`  | Event                                                                                                                                                                        |
| `cs_`   | CheckoutSession                                                                                                                                                              |
| `cus_`  | Customer                                                                                                                                                                     |
| `in_`   | Invoice                                                                                                                                                                      |
| `ii_`   | InvoiceItem                                                                                                                                                                  |
| `stf_`  | Staff member                                                                                                                                                                 |
| `cred_` | Credential                                                                                                                                                                   |
| `lt_`   | Ledger transaction (internal — never on the wire; added 2026-09-15)                                                                                                          |
| `mp_`   | Manual (out-of-band) payment — on the wire only as `invoice.out_of_band_payment.id`; since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251, 2026-09-23) |

Also in `ids`: `CLIENT_SECRET_INFIX` (`_secret_`), `client_secret_suffix()`
(160 bits from the OS CSPRNG), `client_secret(id, suffix)`, and
`return_token()`. Cursor paging validates the prefix, so a `pi_…` cursor on
`/v1/events` is a `400` naming the parameter rather than an empty page.

## PaymentIntent — `PaymentIntentObject`

| Field                    | Type                    | Notes                                                             |
| ------------------------ | ----------------------- | ----------------------------------------------------------------- |
| `id`                     | string                  | `pi_…`                                                            |
| `object`                 | `"payment_intent"`      |                                                                   |
| `amount`                 | integer                 | **minor units** — see `vpay-payments`                             |
| `currency`               | string                  | **lowercase on the wire**, uppercase in the database              |
| `status`                 | enum                    | `IntentStatus` — five values, **no `failed`**                     |
| `payment_method_types`   | string[]                | rail codes and/or method types — see below the table              |
| `payment_method_details` | object or null          | `{ type, rail }` of the one charge; `null` before one — see below |
| `next_action`            | object or null          | redirect rails only                                               |
| `last_payment_error`     | object or null          | `{ code, message }`                                               |
| `metadata`               | object of string→string |                                                                   |
| `description`            | string or null          |                                                                   |
| `customer`               | string or null          | `cus_…`; accepted-and-dropped before S4a, stored since            |
| `created`                | integer                 | Unix **seconds**                                                  |
| `livemode`               | boolean                 |                                                                   |

**`payment_method_types` takes two kinds of value since 2026-10-23**
(ADR-0029 D6). A **rail code** (`mtn_momo`, `orange_money`, `notchpay`) means
that rail, pinned, exactly as before. A **method type** (`mtn_wallet`,
`orange_wallet`) means the payer's wallet network: a create accepts one only
when an enabled rail serves it in the intent's currency (else `400` naming
`payment_method_types`; `card` and `bank_transfer` are refused as reserved),
and a confirm whose `payment_method_data[type]` is a type is **routed** to the
highest-scored rail, with the payer's fields under the type
(`payment_method_data[mtn_wallet][msisdn]`) and an optional pin,
`payment_method_options[<type>][rail]=<code>` (a `400` naming it when that rail
cannot take the payment; never a fallback). `payment_method_types` shows what
the merchant asked for; **the chosen rail and the type are on the object since
2026-10-24, as `payment_method_details`**, and **the ranking is on none** (D10
as amended that day): it is only in `routing_decisions`. _(Until 2026-10-24
this said "the chosen rail and the ranking are on no `/v1` object".)_ The ranking's formula
is provisional (`provisional-1`). `orange_wallet` can route to a redirect rail
(`return_url`) or a push rail (`msisdn`), so a server confirming it should pin.
The confirm ranks on its own: following the rail the checkout page showed is
decided (RFC-0008 § R8.4, 2026-10-23) and **not built**.
Neither SDK can confirm by type yet (`docs/sdks/parity.md`, dated
2026-10-23). Before 2026-10-23 this row read "rail codes: `mtn_momo`,
`orange_money`".

**`payment_method_details` since 2026-10-24** (migration `0054`, the
maintainer's "Both" and then "Go with A"). It is `null` until the intent has a
charge, then `{ "type": "mtn_wallet", "rail": "mtn_momo" }`:

- `rail` is the rail the one charge was made on, never `null` inside the
  object.
- `type` is the method type the charge records, the same value a refund's
  `destination[<method type>]` must name, or `null` where it records none: a
  rail-code confirm on `notchpay`, or a charge from before `0053`. It is never
  inferred from the rail, so an old `mtn_momo` charge says `null`.
- Its source is two columns on `payment_intents` that
  `vpay_db::charges::insert_for_intent` copies from the charge in the
  transaction that opens it.
- It reaches every rendering: `/v1`, `/v1/browser` (the payer sees it), and
  every `payment_intent.*` event written since. Events written before it have
  thirteen keys and are never rewritten.
- The **outcome**, not the decision: the candidates, scores and configuration
  version stay in `routing_decisions`.

`PaymentIntentWithSecret` is the same object `#[serde(flatten)]`ed plus
`client_secret`: **fourteen** keys plus one, as the table above lists and
`the_browser_wrapper_is_the_fourteen_keys_plus_the_client_secret` pins.
_(This said "twelve keys plus one" until 2026-09-23 (`customer` became the
thirteenth on 2026-09-06, S4a), and "thirteen" until 2026-10-24, when
`payment_method_details` made fourteen. It also said that `model.rs`'s own
doc comments still said "twelve", which stopped being true on 2026-09-23. And
it said the wrapper is returned by `confirm`, which it is not.)_ It is
returned by `create`, `retrieve` and the two `/v1/browser` reads. `confirm`,
`cancel`, a list and `events.data` render the plain object
(`SecretRendering::Omit`).

`NextAction` is `#[serde(tag = "type")]` with exactly one variant today:
`redirect_to_url` → `RedirectToUrl { url, return_url }`. A rail given no
`return_url` renders `return_url: null`, not a missing key.

`LastPaymentErrorObject.code` is a **`String`, not `vpay_core::FailureCode`**,
and that is deliberate on both SDKs too: the column is text, the vocabulary is
owned by the core and may grow, and a value that failed to parse would make a
merchant's `GET` answer `500` instead of showing them why their payment failed.
The vocabulary is enforced where it is _written_, not on the read path.

## Refund — `RefundObject`

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## CheckoutSession — `CheckoutSessionObject`

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## Customer — `CustomerObject`

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## Invoice — `InvoiceObject`

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## Event — `EventObject`

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## AccountHolder — `AccountHolderObject`

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## Lists and deletions

See [objects-refund-refundobject.md](objects-refund-refundobject.md).

## Validation bounds

See [objects-refund-refundobject.md](objects-refund-refundobject.md).
