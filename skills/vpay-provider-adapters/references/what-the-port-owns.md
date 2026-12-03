# What the port owns, and an adapter must not re-implement

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first.

## What the port owns, and an adapter must not re-implement

- **`vpay_provider::http`** — `client()` / `client_with_timeouts()`. Vendored
  Mozilla roots via `webpki_roots`; **`reqwest::Client::new()` _panics_ in
  the `FROM scratch` runtime image** (ADR-0004), so this is the only correct
  client. It also _removes_ two reqwest defaults: redirects are **not
  followed** (a 3xx arrives intact and must be refused as `Malformed`, never
  taken — taking it would replay your credentials at whatever `Location`
  named) and proxy environment variables are ignored. `read_rail_body`
  bounds every response at `MAX_RAIL_BODY_BYTES` (256 KiB);
  `Response::text()`/`bytes()` read to end of stream and let the peer decide
  how much memory a worker allocates.
- **`vpay_provider::http::path_segment(x)?`** — the one way a value you did
  not write (a payer's number, a caller's reference; not a typed `Uuid` or a
  constant of yours) gets into a URL path, because the request carries
  **your deployment's credentials**. It percent-encodes everything outside
  RFC 3986's unreserved set. It was `fn(&str) -> String` until 2026-10-20 and
  now returns `Result<String, ProviderError>`: an **empty input, or one made
  only of dots** (`""`, `.`, `..`, `...`), is refused as
  `ProviderError::Malformed` before anything is sent, with a fixed message
  that never quotes the input. Escaping cannot cover those inputs: `.` and
  `..` are unreserved, and URL parsers read `%2E%2E` as `..` too, so
  `…/payments/..` is the API root and `…/payments/` the collection. `...` is
  not a dot segment to either URL standard and is refused **as a decision** —
  nothing an adapter interpolates is legitimately all dots. The argument is
  in `docs/reference/rails.md`, § "A path segment the caller chose". What that
  asks of an adapter:
  - **Call it and propagate with `?`.** Do not map the refusal to `Ok(None)`
    or a decline. It is `Malformed` for a request that never left the
    process — the same compromise as `parse_destination`'s (§ 4b of
    [adding-a-rail.md](adding-a-rail.md)).
  - **Build the URL before the request, the token fetch included**, so a
    refused value costs the rail nothing. MTN's `account_holder_name` calls
    `account_holder_url(..)?` before `send_authorized`.
  - **Write no copy of the guard.** There is no unchecked variant to reach
    for, and a private "reject `..`" check beside it is the second copy that
    disagrees with the port's.
  - **Test the adapter's _use_ of it, not the helper.** Put the URL in a pure
    function and assert the dot inputs are refused there; then assert at the
    method that they come back `Malformed` against a config pointing at a
    port nothing listens on, where a request that did leave the process would
    come back `Transport`. MTN's pair is
    `the_lookup_url_escapes_the_payer_reference_it_interpolates` and
    `a_dot_segment_reference_is_refused_before_any_request`; a test of the
    helper alone stayed green when the adapter's call was deleted (the
    `vpay-mtn-momo` skill's account-holder-lookup page).
- **`vpay_provider::token`** — `fingerprint(&[&str])` (length-prefixed
  SHA-256; hash the **secret** halves too, so rotating only a secret evicts
  the cache on the next call), `usable_until()`, `CachedToken` with a
  redacting `Debug`. The refresh margin is **per-rail** and passed in.
- **`vpay_provider::measured::Measured`** — the counter and histogram. It is
  applied **once**, in `vpay_api::v1::boot::adapters_by_code`, the single
  funnel every rail call passes through. Do not instrument inside an adapter.
  One increment per **port call**, not per HTTP request; `parse_callback` is
  not counted.

Adapters take the process's one `reqwest::Client` by clone. Neither shipping
adapter derives `Default` — `Default` would have to invent a client.

Every deployment gets `DEFAULT_CONNECT_TIMEOUT` (5 s) and
`DEFAULT_REQUEST_TIMEOUT` (20 s), carried on `ProviderConfig` rather than on
the client because one client is shared by every rail. **Apply
`config.request_timeout` per request.** See the timeout lesson in
[references/conformance.md](conformance.md) — Orange did not, and
the suite said it was fine.

`ProviderConfig`, `AccountHolder` and `RefundTarget` all have hand-written
redacting `Debug` impls. So do both adapters' credential and wire types, and
so does `vpay_api::v1::refunds`' `CreateParams` — which holds a payee's number
in a raw `serde_json::Map` that has none of its own. Keep it that way.
