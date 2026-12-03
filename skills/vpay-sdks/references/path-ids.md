# A path id that is empty or only dots is refused

Part of the `vpay-sdks` skill: read [SKILL.md](../SKILL.md) first.

## A path `id` that is empty or only dots is refused (2026-10-21)

Since vaam-apps/vpay#306 (2026-10-21); absent from any vpay older than that.
Both merchant SDKs put a caller's id into a URL path through **one helper
each** — `path_segment(id)?` in `sdks/rust/src/resources.rs` and
`pathSegment(id)` in `sdks/nodejs/src/validate.ts` — and it refuses `""` and
any id made only of dots before anything is sent, the token request included:
`Error::InvalidParams { param: "id", .. }` in Rust, a
`VpayInvalidParamsError` with `param === "id"` in Node (a bare `TypeError`
until vaam-apps/vpay#315, later the same day), one fixed message that never
quotes the id. Escaping could not do this, because
the URL parser under each SDK reads `%2E%2E` as `..`: before the fix,
`customers.del("..")` was a `DELETE /v1/`. What vpay answered for each method
is on vpay's `docs/status/verification/2026-10-21-sdk-dot-segment-ids.md`.

- **A new method that takes an id calls the helper and gets a line in both
  test lists**, `every_id_taking_call` (`sdks/rust/tests/resources.rs`) and
  `everyIdTakingCall` (`sdks/nodejs/src/client.test.ts`). Never interpolate
  `percent_encode(id)` or `encodeURIComponent(id)` directly. Both tests count
  the id-taking methods off the source text and fail when the list is
  shorter, and both pin **21**; move that number and the prose citing it
  together.
- **`...` and longer runs are refused by decision**, the same one the
  server-side port's `vpay_provider::http::path_segment` took on 2026-10-20
  (`vpay-provider-adapters`). They are not dot segments to either URL
  standard. Do not relax the guard to `""`, `.` and `..`: a mutation that did
  is one of the cases the tests were checked against.
- ~~**Node's `TypeError` is deliberate.** It matches the amount refusal, and
  the dated `⛔` "the refusal is one of this SDK's own error types" covers
  both.~~ **Corrected 2026-10-21, later the same day (vaam-apps/vpay#315):
  every local refusal in `sdks/nodejs` is a `VpayInvalidParamsError` now**:
  amount, id, the form encoder's, and `invoices.pay`'s URL beside
  `outOfBand`. The class `extends VpayError` and carries `param`, and the
  `⛔` is closed. A new refusal in Node throws
  `new VpayInvalidParamsError(param, detail)`, never `TypeError` and never a
  bare `Error`. Its `message` is Rust's `Display`,
  `invalid request parameter {param}: {detail}`. It is **not** a `TypeError`
  and cannot be one, because a class has one superclass. Code that matched
  `instanceof TypeError` broke on purpose (that PR's title carries `!`). Do
  not "restore" the old behaviour by making `VpayError` extend `TypeError`,
  which would make every error the package throws one.
- **It is a behaviour change, not a signature change.** Every method already
  returned `Result<_, Error>` / a `Promise`, and `InvalidParams` already
  existed. A caller who saw a `404` for these inputs now gets the local
  refusal. Both READMEs' § Status say so.
- **The payer surfaces are not exposed, by construction and, since
  2026-10-21, by test.** `@vaam-apps/vpay-stripe-js`'s `parseClientSecret`
  and the Flutter plugin's `_tryParseClientSecret` take the id out of a client
  secret and require it to start with `pi_` or `cs_` and be longer than that
  prefix. That rule is the only thing keeping `.` and `..` out of a
  `/v1/browser` path, because escaping leaves dots alone. The Tauri plugin
  builds no path of its own: its guest-JS calls stripe-js. Since
  vaam-apps/vpay#309, tests drive every method that builds a path, the
  embedded frame's `/e/{id}` included, through sixteen such secrets and
  assert nothing is sent. The list is
  `sdks/stripe-js/src/testing/unroutable-secrets.ts`, with a copy in
  `sdks/flutter/vpay_checkout_flutter/test/browser_client_test.dart`. Other
  tests pin that an id carrying `/../` stays one segment. A new payer method
  that builds a path gets a line in those tests, and a new refused shape
  goes in both lists. _(This said "No test there names a dot segment, so
  loosening that prefix check would reopen it silently" until 2026-10-21.)_
