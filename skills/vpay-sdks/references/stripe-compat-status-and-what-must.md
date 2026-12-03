# Status, and what must not be read as proven

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first. It continues [stripe-compat.md](stripe-compat.md).

## Status, and what must not be read as proven

**Built and proven against a real stack, 2026-09-03**: the real
`stripe@22.6.1` driven through `createStripeHttpClient` (through `createStripeAuthenticator` until 2026-10-26) against a real
`vpay-server` + Postgres + WireMock rails + worker + WireMock receiver, out of
process over TCP. **25 cases as of 2026-09-16, 0 skipped** (plus the six
invoice cases of 2026-11-17, above, whose only run so far was outside the
compose job), via `just demo_port=18080
stripe-compat`; CI runs it in the `e2e (compose)` job. The suite **cannot
skip** — `src/preflight.ts` fails the run when no stack answers.

Not proven:

- **The `stripe-should-retry: true` direction is not observed.** Provoking
  `IdempotencyKeyInFlight` needs two concurrent requests where one holds the
  key long enough to collide, and the only slow operation is a confirm whose
  rail-side delay is keyed by a server-minted reference. A deterministic stage
  would need a test double, which ADR-0006 forbids in a shipping process. The
  _derivation_ is unit-tested in `vpay-api`; its effect on stripe-node is not.
- **The `502` re-POST is reasoning, not a measurement.** A `502` stripe-node
  retries under the same `Idempotency-Key` meets vpay's "one charge per intent,
  forever" rule and comes back a `409`. That is the correct thing to want and
  it is not what happens — stated because it is the predictable consequence of
  the header, not because anything observed it.
- **Nothing here touches refunds.** The suite gained no refund case when the
  five routes were mounted on 2026-09-16, so every sentence above about
  `stripe.refunds.*` against vpay is reasoning from the shapes, not a
  measurement.
- **The rail is a WireMock host.** MTN has never been called through this
  suite. No money has moved. The `succeeded` it polls to is a stub mapping
  driven through the real worker, the real settlement transaction and the real
  `/v1` renderer — but the approval itself is fiction.
- **The receiver is a WireMock host too.** No merchant endpoint has ever been
  POSTed to. Deliveries do go through `vpay_worker::ssrf` since Step 8; the
  compose stack's private receiver is permitted by the sandbox profile's
  `webhooks.allow_private_targets`, not by the guard being absent.
