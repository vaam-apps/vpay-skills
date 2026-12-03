---
name: vpay-sdks
description: "The six packages under sdks/ and the parity rule that binds the two merchant SDKs — add a capability to one and you add it to all, or you write a dated gap row. Covers what each SDK is and which are published, how a parity row is written and all three directions of cargo xtask verify-sdk-parity with the measured holes that motivated each, the Stripe SDK compatibility story, the five refund methods and the destination[<rail>][msisdn] payee whose leading + no SDK may add for you, the three payer surfaces — browser, Flutter and the Tauri v2 plugin whose Rust half no root gate compiles — and the generated code that exists (pigeon, ZenStack) versus the OpenAPI codegen that does not. Load before adding, renaming or removing any SDK method or test, and before touching anything under sdks/tauri."
---

# vpay SDKs

> **Verified against vpay `a33aac61` (2026-09-29); the method-type paragraph under
> "Refunds" at `98f4d32b` (2026-10-24, vaam-apps/vpay#363); the
> `payment_method_details` paragraph at `08fb2566` (2026-10-24,
> vaam-apps/vpay#365); the two merchant-SDK rows of "The packages" at `f885170c`
> (2026-10-27).** Version-sensitive claims below
> carry the date they became true — a feature in vpay's `master` may be absent
> from the tree you are editing. On an older or newer vpay, trust the
> repository over this page. See [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md).

The Tauri payer plugin arrived with
[vpay#238](https://github.com/vaam-apps/vpay/pull/238), merged 2026-09-22 as
`999a23f9`; it is absent from any `master` checkout older than that.
~~This page carried a note that #238 was unmerged and that
`node tools/verify-coverage.mjs` therefore failed against `master`.~~
**Corrected 2026-09-22:** it merged, the stamp above moved onto the merge
commit, and the gate passes against `master`.

`sdks/` holds **six** packages as of 2026-09-22 (five until then). Two are
merchant SDKs, **three** are payer surfaces, and one is evidence rather than an
SDK. **Five of them carry vpay's own version** — `0.5.0` since the `v0.5.0`
release of 2026-09-23 (vpay#239; `sdks/rust` through `version.workspace`);
release-please moves all twenty-four annotated version lines together, so no
package has a release line of its own. _(Qualified 2026-10-20: "twenty-four"
is the count of 2026-09-23. vaam-apps/vpay#285 (merged 2026-10-20 as `b8be107`)
added one more annotated line, the `vpay-notchpay` pin in the root `Cargo.toml`:
`cargo xtask verify-versions` counted 24 version references on 2026-10-17 at
vpay `44c5bf5` and counts 25 at `b8be107`. The Notch Pay adapter
(vaam-apps/vpay#295, `357c825`, 2026-10-20) adds the `vpay-adapter-notchpay` pin
and counts 26. `0.5.0` here is likewise a figure
of 2026-09-23; vpay's workspace is at `0.8.0` since the release of 2026-10-20, vpay#282.)_ `sdks/stripe-compat` is `0.0.0`,
private, and never released. `npm view` answers `0.5.0` for `@vaam-apps/vpay-sdk` and
`@vaam-apps/vpay-stripe-js`, and `404` for `@vaam-apps/vpay-tauri-checkout`
(measured 2026-09-23).

## The rule, before anything else

> **Add a capability to one SDK and you add it to all of them — or you write a
> dated `⛔` row in `docs/sdks/parity.md` for the ones that do not have it.**

That is ADR-0015, and `cargo xtask verify-sdk-parity` enforces it on every
`just verify`, which is in `just ci`. It is not advisory and it is not a
reviewer's job.

Three things follow that catch people out:

- **Renaming a test breaks the build.** A `✅` cell names the test(s) that prove
  the capability; the gate looks each one up by exact name under that column's
  directory. Rename `a_cached_token_is_reused_across_calls` and `just verify`
  fails naming the cell.
- **A method with no row breaks the build**, naming the `file:line` it is
  declared on.
- **An `#[ignore]`d, `it.skip`ped or `skip: true` test does not count.** Nor
  does a commented-out declaration, nor a title that only appears inside a
  string.

> **A `✅` proves a test NAME exists. It never proves anything RUNS it.**
> `verify-sdk-parity` reads the name and finds it in that SDK's sources; it
> cannot tell whether any job executes it. Measured 2026-09-16: the Rust
> column's `live_refund_lifecycle` and `live_refund_destination_refusals` were
> `✅` on **three rows for a full day** while `.github/workflows/ci.yml` named
> only `--test live_invoices`, so nothing compiled that binary. The workflow
> names `--test live_refunds` too now. **Read a `✅` as "a case exists that
> would fail", not "something ran it."** Adding a row whose test lives in a
> new binary means adding that binary to the workflow in the same change —
> the gate will not remind you.

Full mechanics, including how to write a row and what each direction of the
gate refuses: `references/parity.md`. Read it before editing
`docs/sdks/parity.md`.

## The packages

See [references/packages.md](references/packages.md).

## Refunds: five methods each since 2026-09-16, and one trap that will bite

Both SDKs ship **create, retrieve, update, list and cancel** on `refunds`, and
both event unions carry `charge.refunded` and `charge.refund.updated`.
`refunds.create` takes a `destination`. `balance.retrieve` is now the only SDK
method in either package with no route behind it.

**The wire shape is `destination[<rail_code>][msisdn]`** — a rail-agnostic
envelope with a rail-specific interior, and **the rail's own code is the outer
key**, not a constant. The rail is not a preference: a refund goes back on the
rail the charge was made on, the server reads that off the charge, and a
`destination` naming any other rail is a `400` naming `destination`.

> **The trap.** The server's validator — `vpay_provider::RefundTarget::
mobile_money`, which is fallible and canonicalising — **requires a leading
> `+`**. `+237600000200` is a payee; the bare national `600000200` is a `400`
> naming `destination`, even though `GET /v1/account_holders` accepts the bare
> form on the same server. The asymmetry is deliberate and runs in the safe
> direction: a lookup that guesses the country wrong returns the wrong name, a
> transfer that guesses wrong sends the money.
>
> **Neither SDK normalises the number, and neither may start.** They send the
> string the merchant wrote, byte for byte — no `+` added, none stripped, no
> rewriting. An SDK that "helpfully" canonicalised would pass every one of its
> own fixtures and fail against the real server the moment the server's rule
> widened, because the fixtures would be asserting the SDK's rule back to
> itself. `the_sdk_never_normalises_a_payees_number` and `refunds.create never
normalises a payee's number on its way to the wire` are the cases; deleting
> either is how this regresses.

`destination` is optional in both param types **only** because the port allows
a rail that refunds to the instrument that paid, and such a rail refuses one.
Neither rail on `master` at `b8be107` is one — both declare
`RefundDestination::Required` — so there a create with no `destination` is a
`400`. **`notchpay` is one** (2026-10-20, vaam-apps/vpay#295,
`357c825`): it refuses a `destination`, and its `refund` is a declared
`NotImplemented` token. That branch also adds `notchpay` to both SDKs'
`PaymentMethodType`, and a push-rail confirm shape: `ConfirmPaymentIntentParams::notchpay(msisdn)`
in Rust and `NotchPayPaymentMethodData` in Node, with one parity row and a
test in each SDK.

**`mtn_wallet` and `orange_wallet` join both SDKs' `PaymentMethodType` on
2026-10-23**, on the **create** side only: a merchant can create an intent the
server will route, and the hosted checkout can confirm it. Neither SDK's
`ConfirmPaymentIntentParams` can confirm by type or send the
`payment_method_options[<type>][rail]` pin — a ⛔ row dated 2026-10-23 in
`docs/sdks/parity.md`. Do not paper over it with a confirm shape that guesses
the fields: `orange_wallet`'s depend on the rail the server ranks first
(`return_url` for `orange_money`, `msisdn` for `notchpay`). The Rust enum is
`#[non_exhaustive]`, so the variants are additive. A type in an
account-holder lookup is refused by the server, which wants a rail code there.
In a refund's `destination` (`RefundDestination`'s `payment_method_type`, this
same enum) a type is **accepted since 2026-10-24** (vaam-apps/vpay#363), but
only the type the charge records: pass `MtnWallet`/`mtn_wallet` to refund a
charge the server routed as `mtn_wallet`, without knowing which rail won. Any
other type, or a type on a charge that records none, is a `400` naming
`destination`, and the type-checker cannot tell the two apart. Both SDKs' doc
comments on the field say so.

**An intent says which rail its charge went to since 2026-10-24.** Both SDKs
decode `payment_method_details`:

- Rust: `vpay_sdk::PaymentMethodDetails { method_type: Option<String>, rail:
String }` (`type` on the wire) on `PaymentIntent::payment_method_details`.
- Node: `PaymentMethodDetails`, `payment_method_details?: … | null`.
- `null` until the intent has a charge. `method_type` is `None` where the
  charge records no type (a rail-code `notchpay` confirm, an old charge).
- Optional with `#[serde(default)]` / `?`, because an older vpay omits the
  key. Proven by a parity row in `docs/sdks/parity.md`.
- `@vaam-apps/vpay-stripe-js` types it too, and the Tauri fixture carries it.
- **The Flutter checkout plugin does not model it.** Its `fromJson` ignores
  the key. A Dart change belongs with a test that runs.

**And the sentence none of this changes: no rail has ever returned money to
anyone.** A `201` from `refunds.create` means a row exists and its amount is
reserved against the intent. It does not mean the payee has been paid: the
refund is `pending` and **nothing settles a pending refund** (RFC-0003 open
question 8). Both SDKs' module docs open with that; keep it there.

One asymmetry recorded rather than faked: Rust's `CreateRefundParams` has a
hand-written `Debug` that redacts the payee and the Node package **cannot** —
its params are an object literal the merchant allocated, so `util.inspect` and
`JSON.stringify` print the number in full. A `⛔ 2026-09-16` row, written
because the row above it was `✅/✅` on a title naming `inspect` while neither
Node test checked it.

## Step A: two new parameters, one source break in Rust

See [references/step-a.md](references/step-a.md).

## A path `id` that is empty or only dots is refused (2026-10-21)

See [references/path-ids.md](references/path-ids.md).

## Parity is per capability, not per method name or per shape

ADR-0015 decision 1. Two deliberate asymmetries you will meet:

- **One spelling divergence exists and it is a table, not a rule.**
  `PARITY_COLUMN_SPELLINGS` in `.xtask/src/main.rs` carries exactly one entry:
  Node's `invoices.markUncollectible` is the row's `invoices.mark_uncollectible`.
  Rust cannot spell the first (`non_snake_case`) and the Node package should
  not spell the second (Stripe's own Node SDK says `markUncollectible`).
  **An entry in that table that exempts nothing fails the build**, the way
  ADR-0016's serde exemption table does. A _rule_ ("TypeScript may camel-case
  any row") was rejected: it would make every future divergence silent.
- **Types diverge where the languages do.** A patch field is three-state in
  both (`Option<Option<String>>` / `string | null | undefined`) because
  `description=` clears; an _invoice item_ patch field is two-state in both,
  because its columns are `NOT NULL` and `description=` is a `400`. `refund.fee`
  is `Option<i64>` in Rust and `fee?: number | null` in TypeScript. Each cell's
  proving test asserts the resulting **body**, never the type.

## The live suites fail rather than skip

`sdks/rust/tests/live_invoices.rs` and `live_refunds.rs` (both behind the
`live-stack` cargo feature) and `sdks/nodejs/src/{invoices,refunds}.live.test.ts`,
all run by `just sdk-live` and CI's `e2e` job.

**The two languages are wired differently, and only one of them is safe.**
Node's live cases are one vitest project matching a **glob** —
`vitest.live.config.ts`, `src/**/*.live.test.ts`, with `passWithNoTests: false`
— so a new `*.live.test.ts` is picked up with no wiring. A Rust live binary
must be **named explicitly** in `.github/workflows/ci.yml`: the step is `cargo
test -p vpay-sdk --features live-stack --test live_invoices --test
live_refunds`, and `live_refunds` was missing from it for a day after wave 3
added the file, which is the measurement behind the parity-gate warning above.
Add a Rust live binary and add it to the workflow in the same change.

`sdks/stripe-compat` works the same way:
`src/preflight.ts` is a vitest `globalSetup` that fails the run when no stack
answers `/healthz` or the merchant handshake does not complete.

Run with no `VPAY_BASE_URL` they **fail, naming the variable**. They never
skip, because `AGENTS.md` forbids `#[ignore]` for exactly this reason: a suite
that skipped itself would print `ok` with zero cases and be indistinguishable,
in a CI summary, from one that passed.

It earned its keep immediately: the first live run found that `currency` is
**required** on `POST /v1/invoices`, which both SDKs had documented as optional
with a deployment default that does not exist.

## There is no OpenAPI spec and no OpenAPI codegen

Both merchant SDKs are **hand-written** against the wire contract in
`docs/flows/merchant-auth.md` and the flow docs. `verify-sdk-parity` is what
keeps them in step — there is no generator to re-run and no spec to edit.
Generated code that _does_ exist (pigeon, ZenStack) and how to regenerate it is
in `references/generated-code.md`.

## The Tauri plugin: what an agent must know before touching it

See [references/tauri-before-you-touch.md](references/tauri-before-you-touch.md).

## More

- `references/parity.md` — how to write a row, all three directions of the
  gate, and the measured holes each direction closed. **Read this before
  editing the matrix.**
- [references/parity-step-a-the-rows.md](references/parity-step-a-the-rows.md) — continues `references/parity.md`: Step A: the rows it moved.
- `references/stripe-compat.md` — using the official Stripe SDKs against vpay:
  the one seam, and the divergences an integration actually hits.
- [references/stripe-compat-the-divergences-an-integration.md](references/stripe-compat-the-divergences-an-integration.md) — continues `references/stripe-compat.md`: The divergences an integration actually hits.
- [references/stripe-compat-status-and-what-must.md](references/stripe-compat-status-and-what-must.md) — continues `references/stripe-compat.md`: Status, and what must not be read as proven.
- `references/flutter-plugin.md` — the payer plugin's three architectures
  (WebView → payer's browser → native sheet), which one is current, the
  screen machine and what still has no native analogue.
- [references/flutter-plugin-remember-this-number-on.md](references/flutter-plugin-remember-this-number-on.md) — continues `references/flutter-plugin.md`: "Remember this number on this device" — page memory (2026-09-17/18).
- [references/flutter-plugin-gates-2026-09-17.md](references/flutter-plugin-gates-2026-09-17.md) — continues `references/flutter-plugin.md`: Gates, 2026-09-17 (docs/status/verification/2026-09-17-flutter-native-sheet.md).
- `references/tauri-plugin.md` — the Tauri v2 payer plugin: the shape, the
  wire between guest-JS and the four hosts, T1–T7 with the reason for each,
  the dated gaps, and which `just` recipe proves what. **Read it before
  editing anything under `sdks/tauri/`.**
- [references/tauri-plugin-gate-and-tooling-facts.md](references/tauri-plugin-gate-and-tooling-facts.md) — continues `references/tauri-plugin.md`: Gate and tooling facts that will cost you time.
- [references/tauri-plugin-the-example-app-the.md](references/tauri-plugin-the-example-app-the.md) — continues `references/tauri-plugin.md`: The example app, the real builds, and the two runs (2026-09-22).
- `references/generated-code.md` — pigeon and ZenStack, and the hand-added line
  that regeneration will silently drop.
