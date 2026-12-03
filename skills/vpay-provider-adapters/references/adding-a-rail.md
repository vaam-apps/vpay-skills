# Adding a rail

_Verified against vpay `a33aac61` (2026-09-29) for § 3b; the rest of this page was last read at `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

The canonical checklist is `docs/flows/provider-port.md` § "Adding a rail".
**Two of its steps are wrong and are corrected in place there** — the
corrections are dated 2026-09-06 and are reproduced below, because the wrong
version is what a reader of an older checkout has.

## 0. Answer the preconditions first — before writing code

`docs/flows/provider-port.md` § "Preconditions, per flow shape". These are
commercial questions, not engineering ones:

**A push rail must satisfy both:**

- you can supply your own idempotent reference on submit;
- you can query final status by that reference, **indefinitely**.

Both are load-bearing because the payer's phone starts buzzing before you
learn whether your request succeeded.

**A redirect rail must satisfy:**

- the submit response is persistable before the payer can act;
- status is queryable by material you hold after that persist.

> Ask these **during commercial negotiation**, not after signing. If either
> fails for a push rail, **stop and renegotiate** before writing code.

## 1. A `providers[]` entry in the deployment's YAML — not an INSERT

**CORRECTION (2026-09-06).** `docs/flows/provider-port.md` step 2 said
`INSERT INTO providers`. In a running deployment nobody writes that table by
hand: `providers` is reconciled from `config.yaml` at **boot step 4** by
`vpay_db::ConfigReconcile::reconcile`, which is the **only writer**. So the
real step is a `providers[]` entry in the deployment's YAML plus the adapter
of step 3.

The sentence still holds where it matters: **adding a rail needs no schema
migration.** Providers are rows in a table, never enum variants (ADR-0002).

A hand-written `INSERT` at a psql prompt is still possible, but since
migration `0033` it must name **all eight** columns — the five capability
booleans have no column default, so an omitted one is a `23502` rather than
an invented capability. Pinned by
`a_hand_written_provider_insert_must_now_name_every_capability_column` in
`backends/tests/integration/tests/postgres_smoke.rs`.

## 2. Hosts are configuration — there is no `provider_hosts` table

**CORRECTION (2026-09-06).** `docs/flows/provider-port.md` step 3 said
`INSERT INTO provider_hosts`. **There is no such table and there never has
been** — no migration under `backends/migrations` creates one. The only
other mention in the tree is a `vpay-testkit` doc comment that inherited the
error from that page.

A rail's hosts are `providers[].host.{url,label}` in the deployment's YAML
(`vpay_config::ProviderHost`), one entry per deployment. That is what makes a
sandbox, a production rail and a WireMock stub **three profiles rather than
three rows** (ADR-0003: a profile selects a FILE, never a code path — same
binary, same image, different YAML). See `docs/flows/configuration.md`.

`ProviderHost::effective_callback_url` derives
`{public_base_url}/provider/{code}/callback` unless the YAML overrides it.
The adapter must send that value **verbatim**; the conformance suite asserts
equality, not presence, because an adapter sending its `base_url`, an empty
string or a hard-coded constant would satisfy a presence check and be exactly
as broken.

## 3. `backends/crates/vpay-adapter-<rail>/`

Mirror the two existing crates' module split — it is not cosmetic:

| module       | holds                                                  | rule                                                                                                                                                 |
| ------------ | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lib.rs`     | the `Adapter` struct, the trait impl, the transport    | the outcome of each response is a **pure function** of `(status, body)`, so it is provable without a network                                         |
| `wire.rs`    | only the JSON shapes the rail exchanges                | **never** `#[serde(rename_all = "snake_case")]` — that attribute is the workspace convention for _vpay's own_ wire; these types model the **rail's** |
| `mapping.rs` | the rail's error vocabulary → `vpay_core::FailureCode` | a table a reviewer can diff against the rail's documentation                                                                                         |
| `token.rs`   | the rail's half of the token cache                     | the endpoint, grant, body shape and refresh margin are the rail's alone                                                                              |

**One exception to this table (2026-10-20).** RFC-0012 puts Notch Pay's
wire in its own crate, `backends/crates/vpay-notchpay`, so
`vpay-adapter-notchpay` holds `lib.rs` and `mapping.rs` (plus `tests.rs`) and
**no `wire.rs`**, and no `token.rs`, since Notch Pay authenticates with
static keys. The adapter, admitted under ADR-0031, is on `master` since `357c825`
(vaam-apps/vpay#295, 2026-10-20). Before that, the client was linked by
nothing. The `vpay-notchpay` skill is the briefing. MTN and Orange follow
the table above as it stands.

**A rail whose status read takes a key the provider calls public** is
admissible only on ADR-0031's six conditions (2026-10-20). Two are code an
agent writes: override `accepted_exposure` (see `vpay-provider-adapters` §
"The methods"), and list the secret key in `REQUIRED_RAIL_KEYS`. A third
is a row value: set the row's `livemode_acknowledgement`, so livemode refuses
the rail until its block accepts the exposure (condition 4, amended
2026-10-20). If your rail is one, read ADR-0031 before step 4.

Required in `Cargo.toml`: add the crate to the workspace `members` list in
the root `Cargo.toml` and to `[workspace.dependencies]`.

The pure-function split matters because it is what the crate's own unit tests
assert row by row, and the conformance suite then proves the same rows arrive
over a real socket.

**A URL that interpolates a value the caller chose is one of those pure
functions too** (added 2026-10-20). Build it in a function that returns
`Result<String, ProviderError>`, route the value through
`vpay_provider::http::path_segment(x)?`, and call that function **before**
`send_authorized` or any request, so a refused value costs no token fetch.
`vpay-adapter-mtn-momo`'s `account_holder_url` is the only one so far (as of
2026-10-20). `path_segment` refuses an empty or all-dots value as `Malformed`;
do not write your own copy of that check, and assert the dot inputs on _your_
URL function and on the method, not on the helper alone. The reasoning and the
tests are in [SKILL.md](../SKILL.md), "What the port owns".

## 3b. `payer_fields` — what the payer types, declared once

Added 2026-09-16 (vpay#186). This page did not have the step until
2026-09-23, and `docs/flows/provider-port.md`'s "Adding a rail" checklist still
does not (its interface _table_ gained the `payer_fields` row on 2026-09-24,
vaam-apps/vpay#255; the checklist did not move). If the payer
types something vpay forwards to the rail, as a push rail's MSISDN is,
override `ProviderAdapter::payer_fields` with a `const &[PayerField]`: name,
kind, `required`, `label_key`. `vpay_adapter_mtn_momo`'s `PAYER_FIELDS` is
the one example. A rail that collects nothing, as a redirect rail does, keeps
the default `&[]`. Do not override it to return `&[]` explicitly.

What reads it, so you know what a wrong declaration breaks:

- `vpay_api::v1::payer_fields` validates every `confirm`'s
  `payment_method_data[<code>][…]` against it. An undeclared key is a `400`
  naming the key. A `Phone` field is parsed and canonicalised for its `region`
  before `submit` runs. **Steering numbers in your integration tests and demo
  mappings must therefore be valid numbers in that region**, or vpay refuses
  them before your rail sees them. `requesttopay.json`'s move from
  `237600000400` to `237670000400` is the precedent.
- `vpay_api::browser::checkout_sessions::build_rails` puts it in the payer
  surface's `RailSpec.fields`, beside `flow` and the deployment's optional
  `providers[].display_name`.
- The value is a fact about the rail's product, never read from
  `ProviderConfig`. `PayerFieldKind::Phone`'s `region` doc says why.

## 4. A mapping table into the failure taxonomy

`docs/flows/failures.md` is the closed taxonomy (eleven `FailureCode`
values). Your `mapping.rs` needs:

- the reason→code table itself, case-insensitive, with an unmapped string
  falling back to `FailureCode::ProviderError` **carrying the raw string**
  (an unmapped reason is still a decline; `provider_error` is an alert, not a
  resting place);
- **`pub const PRODUCED_FAILURE_CODES: [FailureCode; N]`** — every code this
  rail can emit. The conformance suite reads this from the adapter rather
  than keeping its own copy, and asserts the declared list and the stubbed
  decline rows agree. It cannot be derived from the table alone: codes that
  arrive from HTTP 401/403 or from the fallback are not table rows.
- if the rail publishes an error enum, snapshot it as a `#[cfg(test)]` const
  and assert every published code is **either mapped or deliberately
  unmapped**. That is the shape issue #59 established for
  `vpay-adapter-mtn-momo`; it is what caught `payer_declined` being defined
  by the core, promised in buyer copy, and produced by nothing.

## 4b. A `Required` rail: `parse_destination`, and the rules around the number

See [adding-a-rail-4b-a-required-rail.md](adding-a-rail-4b-a-required-rail.md).

## 5. WireMock mappings under `backends/tests/conformance/wiremock/<rail>/mappings/`

See [adding-a-rail-4b-a-required-rail.md](adding-a-rail-4b-a-required-rail.md).

## 6. Wire it into the binary and the suite

See [adding-a-rail-4b-a-required-rail.md](adding-a-rail-4b-a-required-rail.md).

## 7. Boot refuses the half-done states

See [adding-a-rail-4b-a-required-rail.md](adding-a-rail-4b-a-required-rail.md).

## 8. A flow doc recording its quirks

See [adding-a-rail-4b-a-required-rail.md](adding-a-rail-4b-a-required-rail.md).

## The test of whether you did it right

See [adding-a-rail-4b-a-required-rail.md](adding-a-rail-4b-a-required-rail.md).
