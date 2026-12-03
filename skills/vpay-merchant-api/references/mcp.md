# The merchant MCP endpoint, /mcp/v1

Part of the `vpay-merchant-api` skill: read [SKILL.md](../SKILL.md) first.

## The merchant MCP endpoint, `/mcp/v1` (since 2026-10-27)

_vaam-apps/vpay#377, ADR-0033 step 3 (ADR-0033 is still **Proposed**). Source:
vpay `docs/flows/mcp.md`, `docs/api/mcp-parity.md`,
`docs/reference/vpay-api/mcp.md`, `docs/security/threat-models/mcp.md`._

`POST /mcp/v1` speaks MCP revision `2026-07-28` over Streamable HTTP to a
merchant's **agent**. It is mounted only when `deployment.surfaces` names
`mcp` (above), so a default deployment does not have it.

- **Nine tools, as of 2026-10-27:**
  - `create_payment_intent`, `retrieve_payment_intent`,
    `confirm_payment_intent` and `cancel_payment_intent`;
  - `create_refund`, `retrieve_refund` and `cancel_refund`;
  - `search_payment_intents` and `search_refunds`, the dashboard's existing
    search procedures. These page by `offset`/`limit` and return
    database-shaped summary rows, not the `/v1` list object.

  The other **28** `/v1` routes are dated gaps in `docs/api/mcp-parity.md`:
  customers, checkout sessions, invoices, invoice items, events, account
  holders and the refund metadata update. **Do not tell an agent a tool exists
  for them.**

- **A tool runs the `/v1` operation, never a copy of it.** The tools are
  `@mcp(tool)` procedures in `schemas/vpay.cstack`. Each write's body calls the
  `MerchantOperations` port (`vpay-db`). `vpay-api` implements that port
  (`mcp::MerchantOps`) by running the route's own `*_with` function, which
  vaam-apps/vpay#375 split out of each handler. It passes a
  `PostRequest::for_tool` whose parameters are what the form body would have
  decoded to, so validation, idempotency and the rail call are `/v1`'s. **A
  new rule belongs in the `*_with` function, where both surfaces get it**, not
  in the procedure body.
- **`idempotency_key` is a required argument on every write.** It is claimed
  in the same per-merchant `idempotency_keys` store, under
  `("MCP", "tool/<name>", hash of the arguments)`. A replay returns the first
  answer; the same key with different arguments is `idempotency_key_in_use`.
- **Shapes differ from `/v1` in named places, because MCP schemas take no free
  JSON:**
  - `metadata` is `[{key, value}]`;
  - confirm's payer fields are `payer_fields: [{name, value}]`;
  - outputs rename `next_action.type` to `kind` and
    `payment_method_details.type` to `method_type`;
  - outputs carry no `object` and no `client_secret`.

  A refusal is an `isError` result whose message starts with `/v1`'s own
  `error.code` and `(param)`.

- **Authentication is a bearer token only**: a signed request is not an MCP
  credential, and the `mcp` surface refuses to boot unless `auth.methods`
  permits `machine_tokens` (`McpNeedsMachineTokens`, since 2026-10-27). A
  client in `disabled_clients` is refused on its next call, even with a token
  minted before the switch (ADR-0037).
  - A merchant opts in by adding `{public_base_url}/mcp/v1` to its
    registration's `allowed_audiences`.
  - Its agent gets a token from `/v1/oauth/token` (`client_credentials` +
    `private_key_jwt`) with `audience=` or RFC 8707 `resource=` set to that
    URL. The OP honours `resource` since vpay#377; it silently dropped it
    before.
  - `mcp::MerchantMcpAuth` validates the audience, maps the client to its
    merchant (`MerchantScope::for_mcp`), and lets a write through only for
    `payments:write`. **Since vpay#404 (2026-11-17) the call also carries
    the token's own `client_id` and scopes** — its `scope` claim intersected
    with the registration's YAML, exactly as `/v1`'s bearer path computes them,
    never widened. (An earlier revision of that PR ran a tool call as an
    invented `mcp:<merchant>` principal with the payments scopes only, so a
    `create_refund` with a `destination` was always `403` and the lookup
    budget was per tenant; the review fixed it before merge.) Now
    `create_refund` with a destination needs `account_holders:read` (its tool
    description says so, and the RFC 9728 metadata lists the scope) and spends
    the same per-client budget as that client's `/v1` calls. Proven at its
    seams only: no integration test drives it end to end.
  - A token for any other audience is `401` with an RFC 9728 challenge naming
    `/.well-known/oauth-protected-resource/mcp/v1`.
  - A foreign `Origin` is refused.
- **CrateStack's generated `procedure_router` mounts every procedure**, so the
  merchant writes would also be routable on `/dash/v1/$procs`. Three things
  stop that, and **removing any of them is a defect**:
  - `only_dashboard_procedures` in `vpay-api/src/lib.rs` allowlists the five
    searches;
  - each write's `@allow` needs `audience == "merchant"`;
  - the dashboard's registry has no port.

  The generated `@vpay/dash-client` still lists the seven procedures.

- **A gate keeps it honest:** `cargo xtask verify-mcp-parity` (the
  seventeenth `just verify` gate, see `vpay-tooling`) fails on a `/v1` route
  with no row in `docs/api/mcp-parity.md`, on an undated gap, and on a declared
  tool no row names. **A `/v1` route you add needs a parity row in the same
  change.**
- **Not built, as of 2026-10-27:**
  - **No MCP resources.** ADR-0033 D5's `jsonb` measurement was never made.
  - **No staff endpoint.** It waits on an upstream CrateStack per-audience
    feature. Its auth design is also open: ADR-0033 assumed the staff OAuth
    that vpay#383 deleted. _(2026-10-30: VPA-3, vpay#390, restored that OP
    behind `human_login`, so ADR-0033 now says its staff design can be built
    only on a deployment serving that method — still with one client,
    `dashboard_client`, not the second one it needs — and that a keypair-only
    deployment's staff-agent auth is a maintainer question. Nothing of it is
    built.)_
  - **No Helm or compose workload.**
  - **No real MCP client or agent host has called it.** The suite speaks
    JSON-RPC over HTTP.
  - **No MCP case drives a confirm to `succeeded`.**
  - **No per-merchant amount ceiling.** That is the maintainer's call.
  - **Nothing issues its tokens once VP-4 retires the OP.** That is an open
    decision.
