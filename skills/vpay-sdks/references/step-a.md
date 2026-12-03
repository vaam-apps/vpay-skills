# Step A: two new parameters, one source break in Rust

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first.

## Step A: two new parameters, one source break in Rust

Since vaam-apps/vpay step A (RFC-0004 §§ 5–6, merged in vaam-apps/vpay#251). **No method
was added**; two existing ones take more:

- **`customer` on `payment_intents.list`, `checkout.sessions.list` and
  `refunds.list`**, in both SDKs, validated by neither. An older server ignores
  it and returns the **unfiltered** list; both SDKs' doc comments say so.
- **`invoices.pay` takes one optional out-of-band object** (ADR-0024 D19) —
  Rust `out_of_band: Option<OutOfBandParams>`, Node `outOfBand` — whose
  presence puts `paid_out_of_band=true` and `out_of_band[…]` on the wire and
  no URL. A URL beside it is refused before any request.
- **ADR-0025 changed the `customer` doc comments in both SDKs, and nothing
  else** (2026-09-23, vaam-apps/vpay#253; no signature, field or wire change —
  `docs/status/merchant-sdks.md` has the row). A checkout session created with
  `customer` on a customer-less intent now writes it onto the intent _on a
  server that has ADR-0025_, so the intent and refund `customer` filters find
  its payment; a server without it, or a session from before 2026-09-23, keeps
  the customer on the session only. Neither SDK can tell which server it is
  talking to. The comments also corrected the contradiction refusal from `409`
  to `400` (`invalid_param` naming `customer`) — the server always answered
  `400`. Do not add SDK logic that "reconciles" the two lists.

> **BREAKING in `sdks/rust` — source, not wire.** `ListPaymentIntentsParams`,
> `ListCheckoutSessionsParams`, `ListRefundsParams` and `PayInvoiceParams`
> each gained a public field, so a struct literal naming every field with no
> `..Default::default()` stops compiling (`E0063`). A three-field
> `ListPaymentIntentsParams { … }` literal is the likeliest casualty.
> Constructors, `Default::default()` and `..Default::default()` are
> unaffected, and the bytes on the wire are the same. **`sdks/nodejs` is not
> breaking.** Recorded in `sdks/rust/README.md` § Status.

**Node's first camelCase request fields are deliberate:** `outOfBand` and
`receivedAt`, by the maintainer's decision of 2026-09-23. Do not "fix" either
SDK to match the other. Shapes, counts and the corrected parity note:
[references/parity.md](parity.md) § "Step A".
