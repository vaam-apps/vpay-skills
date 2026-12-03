# Using the official Stripe SDKs against vpay

_The 2026-11-17 invoice section and the `account_holders:read` sentence under
"Refunds" were re-read at `c3358352` (vpay `master` after vpay#403 and #404). Verified against vpay `f885170c` (2026-10-27) for the seam and the `401` row; against `a33aac61` (2026-09-29) for the `customer` bullet and `98f4d32b` (2026-10-24, vaam-apps/vpay#363) for the refunds section's first bullet; the rest of this page was last read at `b747e5d5` (2026-09-23). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Source of record: `docs/flows/stripe-sdk-compat.md`. Evidence:
`sdks/stripe-compat`.

vpay's `/v1` object model, form encoding, error envelope and idempotency
semantics **are** Stripe's. Its **authentication is not**: there is no API key,
and since 2026-10-26 (vaam-apps/vpay#380, ADR-0035) this compat path signs every
call and opens every answer. Since 2026-10-27 (vpay#384, ADR-0037) a deployment
may also take a bearer token on `/v1`, but **the SDKs still only seal**; their
token modes are VPA-6, not built, so nothing here sends one.

## The one seam: `config.httpClient` (since 2026-10-26)

`stripe-node` accepts an arbitrary `config.httpClient`, the object that turns
one outbound request into one response. That is the seam a signed transport
needs, because **the signature is the request body** and the answer is a
signed body to open before stripe-node reads it. `@vaam-apps/vpay-sdk/stripe`'s
`createStripeHttpClient` fills it:

```js
const httpClient = createStripeHttpClient({
  baseUrl: "https://api.vpay.example",
  clientId: "acme-cameroon",
  privateKey: readFileSync("./merchant.seed", "utf8"), // an Ed25519 seed
  serverKeys: { current: CURRENT, next: NEXT }, // vpay's response keys, pinned
});

const stripe = new Stripe("unused", {
  httpClient,
  host: "api.vpay.example", port: "443", protocol: "https",
  maxNetworkRetries: 0,
});
```

- **The key string is never sent.** stripe-node requires a non-empty one when
  an `httpClient` is given, and the client ignores the `Authorization` header
  stripe-node builds.
- **It seals only for `baseUrl`'s origin** and refuses, signing nothing, a
  request addressed anywhere else. `host`/`port`/`protocol` are therefore not
  optional garnish.
- **Transport is `node:http(s)`, not `fetch`**, because a sealed `GET` has a
  body and `fetch` forbids one. Sealing is the Rust SDK compiled to WebAssembly
  (`sdks/rust/wasm`).
- **A refusal reaches you once, as a Stripe error with
  `stripe-should-retry: false`.** vpay's coarse `401` is
  `StripeAuthenticationError` with `code: "unsigned_response"`. An answer that
  fails the pinned keys is `StripeAPIError` with `code: "unverified_response"`
  (or `"response_too_large"` over 8 MiB). A real transport failure is still a
  retried `StripeConnectionError`, re-sealed per attempt. A `POST` keeps its
  `Idempotency-Key`; a `DELETE` gets a new one per attempt, so set
  `maxNetworkRetries: 0` if a repeated `DELETE` answering `404` is not
  acceptable.

~~`createStripeAuthenticator` filled `config.authenticator`, which wrote one
`Authorization: Bearer …` header minted from an RFC 7523 `private_key_jwt`
assertion (ADR-0010).~~ **Corrected 2026-10-27:** that was the seam until
vpay#380 deleted it. An `authenticator` can only add a header, so it cannot
carry a signed body. Source of record: vpay `docs/flows/stripe-sdk-compat.md`.

## Compatible, unchanged

|                                           | Why                                                                                                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The resource paths                        | `/v1/payment_intents`, `/{id}`, `/{id}/confirm`, `/{id}/cancel` are the four vpay serves and the four stripe-node hardcodes                                                    |
| Form encoding, nested and indexed         | stripe-node percent-encodes then decodes brackets back, so a space is `%20` and a literal `+` is `%2B` — what `vpay_api::form` requires. Arrays are **indexed** (`expand[0]=`) |
| `Idempotency-Key`                         | stripe-node generates one for **every** v1 POST unconditionally. vpay _requires_ one — stricter than Stripe, and free for a stripe-node user                                   |
| The list envelope and `autoPagingToArray` | Needs only `data[].id` and `has_more`; `ListObject` supplies both plus `url`                                                                                                   |
| The error envelope                        | `{error: {type, code, message, param?}}`, same closed `type` vocabulary                                                                                                        |
| `webhooks.constructEvent`                 | vpay's signature construction is **byte-identical** to Stripe's                                                                                                                |

## Error mapping

stripe-node picks the error class from the **status code first** and consults
`type` only inside 400/404. vpay derives status, `type` and `code` from one
classification (ADR-0011), so this is two designs meeting rather than anything
written to line up.

| vpay answers            | You catch                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `404 resource_missing`  | `StripeInvalidRequestError`, `err.code === "resource_missing"`                                                           |
| `400 invalid_request`   | `StripeInvalidRequestError`, `err.param` names the field                                                                 |
| `400 idempotency_error` | `StripeIdempotencyError`                                                                                                 |
| `401`                   | `StripeAuthenticationError`, `code: "unsigned_response"` since 2026-10-26 (the coarse unsigned refusal, never retried)   |
| `403`                   | `StripePermissionError` — **despite** carrying `type: invalid_request_error`, because stripe-node branches on the status |
| `409`                   | `StripeAPIError` — 409 falls through every branch of `generateV1Error`                                                   |
| `502`                   | `StripeAPIError`, **and stripe-node retries it**                                                                         |
| `429`                   | never emitted — nothing constructs `Category::RateLimited`                                                               |

`err.requestId` comes from a **`request-id`** response header; stripe-node
never reads `x-request-id`. vpay emits **both names with one value**.

### `stripe-should-retry`

stripe-node consults this header **above** its own status rules, and vpay needs
both directions: `409` gets `false` (stripe-node retries every 409
unconditionally, and a lifecycle refusal is not something waiting fixes);
`IdempotencyKeyInFlight`'s `400` gets `true` (stripe-node retries no 4xx, and a
key still in flight is the one refusal that clears itself).

**A replayed response carries the advisory the original carried.** Migration
`0025`'s `idempotency_keys.response_retry` stores the header's own text, read
off the rendered `HeaderMap` at finish and written back at replay. Re-deriving
it from the stored status at replay time was the fix **deliberately not taken**:
ADR-0011 makes one classification the source of status _and_ retry, and a
second derivation running the other way is exactly the drift it exists to
prevent.

## The divergences an integration actually hits

See [stripe-compat-the-divergences-an-integration.md](stripe-compat-the-divergences-an-integration.md).

## Webhooks

See [stripe-compat-the-divergences-an-integration.md](stripe-compat-the-divergences-an-integration.md).

## There is no Rust twin

See [stripe-compat-the-divergences-an-integration.md](stripe-compat-the-divergences-an-integration.md).

## Status, and what must not be read as proven

See [stripe-compat-status-and-what-must.md](stripe-compat-status-and-what-must.md).
