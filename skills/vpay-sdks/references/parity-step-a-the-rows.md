# Step A: the rows it moved

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first. It continues [parity.md](parity.md).

## Step A: the rows it moved

Since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251). No SDK
method was added, so the method count did not move. One new row (the
out-of-band `invoices.pay`) and `customer` added to the three `*.list` rows.
~~`verify-sdk-parity` printed **757 proving tests**, 45 dated gaps, 35
methods across 40 rows.~~ **Corrected 2026-09-23:** 757 is what
`docs/status/verification/2026-09-23-manual-payments.md` recorded on the
branch; on the merged tree, vpay `b747e5d5`, the gate prints **767** proving
tests (45 / 35 / 40 unchanged). Quote the gate, not the page.

- **`customer`.** Rust: `ListPaymentIntentsParams`,
  `ListCheckoutSessionsParams`, `ListRefundsParams` each gain
  `customer: Option<String>`. Node: `ListCheckoutSessionsParams` and
  `ListRefundsParams` gain `customer?`, and `paymentIntents.list` takes a new
  exported `ListPaymentIntentsParams` (`ListParams` stays, unchanged). Proven
  by exact-query-string cases in both; the Rust integration case for intents
  also drives it through `vpay-sdk` against a real server. No live-suite case.
- **Out of band.** Rust `PayInvoiceParams.out_of_band` or
  `PayInvoiceParams::out_of_band(…)`; Node
  `pay(id, { outOfBand: { method?, reference?, receivedAt? } })`, where
  `PayInvoiceParams` became a union whose hosted arm is the old shape. An
  empty object is Stripe's bare flag. A URL beside it is refused before any
  request (`Error::InvalidParams` / `TypeError`, a `VpayInvalidParamsError`
  naming the URL since 2026-10-21): the Node type makes it
  unrepresentable, the Rust struct cannot, so Rust relies on the runtime check.
  Both `Invoice` types decode `paid_out_of_band` and `out_of_band_payment`
  with a default, so an older server still decodes. Each live suite gained a
  case and ran green against a compose stack (`just sdk-live`, 2026-09-23:
  Rust 5 passed, Node 6).
- **Counts on the branch, 2026-09-23:** `sdks/rust` 183 passed, 0 skipped;
  `sdks/nodejs` 226 passed, 0 skipped.

## What the matrix does not claim

- Not that a `✅` row is bug-free. It claims a named test in that SDK fails when
  the capability breaks. Nothing more.
- Not that a capability works against a deployed vpay. Both merchant SDKs test
  against in-process stubs; `docs/status.md` is where "has this ever run" is
  answered.
- Not that the server offers every capability. ~~`refunds.create` and
  `balance.retrieve` are SDK methods with no route — they reach the nest's
  `404`.~~ **Corrected 2026-09-16:** `refunds.create` **is routed** since
  2026-09-16 (RFC-0003 § 2, vpay#178), along with update, list and cancel.
  `balance.retrieve` is the only one left with no route — a ledger read path
  exists (`vpay_db::Ledger::merchant_payable_balance`) and nothing mounts it.
  That remains a **server** gap tracked in `docs/status.md`, not a parity gap.
  A routed `refunds.create` still settles nothing: an accepted refund stays
  `pending` indefinitely — only a refusal moves it, to `failed` — and no rail
  has ever returned money.

## The gap ledger

The bottom of `docs/sdks/parity.md` is a list of standing gaps, with closed
ones **struck through and dated** rather than deleted. Open entries as of
2026-09-23 include: no CI-gated real-OP conformance for the Node assertion;
`token_type` not validated on the Rust token response; `invalidate()` with no
compare-and-swap; no retry policy beyond the single 401; `request-id` not
surfaced; `stripe-should-retry` not read; the browser package never run against
a live stack; the popup surface never driven by a real browser; for the
Flutter plugin, that none of its `just` recipes is in `just ci`; and, since
2026-09-22, the Tauri plugin's five (no gate compiles its Rust/Kotlin/Swift,
iOS cannot reach `stopUrlReached`, desktop has no dismissal signal, no deep
link ever observed, Chrome declined the partial Custom Tab).

**Two rows from the 2026-11-17 batch (vpay#402 and #404, re-read at `c3358352`):**

- **The browser surface (issue #65, vpay#402).** `docs/sdks/parity.md` §
  "The browser surface" names the new `src/popup.test.ts` cases for the popup's
  two completion channels — vpay's own `vpay:complete` first, pinned to
  `checkoutBaseUrl`'s origin and the opened window; the `success_url` message
  as fallback; once per session id. The "never driven by a real browser" ledger
  entry above **stands**: every window is still a stub. The Tauri web host and
  the Flutter web platform were not changed and still complete on the fallback
  only, so do not cite the stripe-js rows as proof for either plugin.
- **A rate-limited `429` (issue #56, vpay#404).** A new merchant row —
  "a rate-limited request exposes `Retry-After` and maps to a typed rate-limit
  error" — is `⛔`/`⛔` dated 2026-10-30: Rust decodes the `429` the lookup
  limiter answers as a generic `Error::Api` and drops the headers; Node maps it
  to a generic `VpayApiError` without `Retry-After`. Neither SDK tells a
  merchant **when** to retry. Closing it is a capability in both, or a dated
  row each — not one.

~~**The ledger's "iOS and macOS hosts … compiled by nobody" line is stale for
iOS and nobody has struck it** (as of `b747e5d5`).~~ **Corrected 2026-09-29:**
vaam-apps/vpay#255 (2026-09-24) struck that ledger row and narrowed it to macOS
(it now reads "narrowed 2026-09-23, iOS only"; verified at `a33aac61`), so the
paragraph below is history for the ledger and still current for the rest. The Flutter table's own
row was narrowed on 2026-09-16 — the iOS host was built and driven on an
iOS Simulator that day — and `docs/status/mobile-flutter-plugin.md` was
corrected on 2026-09-20; only macOS is still compiled by nobody. Trust the
table row over the ledger line ~~(no longer needed)~~. _(This page repeated
the ledger's wording until 2026-09-23.)_

Keep the strikethroughs. They are the only signal a reader has about which
sentences on the page have been checked recently.
