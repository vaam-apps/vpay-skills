# Middleware, and why the order is load-bearing

Part of the `vpay-merchant-api` skill: read [SKILL.md](../SKILL.md) first. It continues [routes.md](routes.md).

## Middleware, and why the order is load-bearing

Outer stack, applied to the whole router in `router`:

1. `discard_unusable_request_id` — vet the caller's own `x-request-id`
2. `SetRequestIdLayer::x_request_id(MakeRequestUuid)` — mint one if none survived
3. `mirror_request_id_header` — copy it onto the response under Stripe's
   `request-id` spelling
4. `TraceLayer` with `make_request_span` — open the span carrying `request_id`
5. `PropagateRequestIdLayer::x_request_id`

That order is what makes `Category::Internal`'s "Contact support with the
request id" a promise a merchant can act on: the id exists before the span is
built and reaches the caller afterwards. Nothing in `vpay_api::error` generates
an id of its own — a second id would appear in the log and in no header, which
is worse than none.

Per-nest layers, **inside** each nest:

- `track_http_metrics` on _every_ nest individually, and on the outer router
  **before** the `.nest()` calls. `Router::layer` wraps only the routes that
  exist when it is called, so the outer copy covers `/healthz` and the outer
  404 only. Moving that line below the nests would double every `/v1` count and
  label half of them `unmatched`. A request's route _pattern_ only exists once
  the nest has matched, which is why the layer cannot live outside.
- ~~`RequestBodyLimitLayer` **outside** the auth layer on `/v1`, `/dash/v1` and
  the `$procs` transport, so an anonymous caller cannot make the process buffer
  a body before the 401.~~ **Corrected 2026-10-27:** since vpay#380 (and #383
  for `/dash/v1`, `$procs` and `/svc/v1`) the body limit is **inside** the
  `EnvelopeLayer`: the layer itself buffers at most `ENVELOPE_BODY_LIMIT_BYTES`
  of COSE message, and the limit then bounds the _opened_ payload the handler
  reads. `vpay_api::envelope`'s module header has the diagram.
- `CorsLayer` on `/v1/browser` and nowhere else.
- The `$procs` transport carries its **own** `.fallback(not_found)` added after
  its token layer, and it is not optional: `Router::nest_service` registers a
  _catch-all_ in the outer path table, which beats the fallback router where
  `Router::nest` put `dash::routes`' fallback. Without it, `GET
/dash/v1/not_a_route` with a valid token answers `403` instead of `404`.
