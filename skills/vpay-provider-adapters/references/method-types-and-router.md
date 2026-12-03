# Method types and the router

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first.

## Method types and the router (built 2026-10-23)

A **method type** is what the payer uses; a **rail** is the adapter that
processes it. Each adapter declares what it serves in
`Capabilities::method_types` (`vpay_core::routing::MethodTypes`, a set):

| Rail           | `method_types`                |
| -------------- | ----------------------------- |
| `mtn_momo`     | `mtn_wallet`                  |
| `orange_money` | `orange_wallet`               |
| `notchpay`     | `mtn_wallet`, `orange_wallet` |

- **A new rail declares at least one type**, or boot refuses it when
  enabled (`ConfigError::RailServesNoMethodType`), and the conformance
  suite's `every_adapter_declares_the_method_types_it_serves` pins the exact
  table above, so a rail added or changed fails there until the table names
  it. `card` and `bank_transfer` are reserved spellings: no adapter may
  declare them until RFC-0010 / D4 build them.
- **`ChargeRef::method_type`** carries the payer's choice to `submit`,
  `query_status` and `refund`. `None` means a charge confirmed by the code of
  a rail serving several types, or one from before migration `0053`. An
  adapter serving one type may ignore it; `notchpay` sends `cm.mtn` /
  `cm.orange` from it and its `settings.channel` (`cm.mobile`) when it is
  `None`.
- **The router names no rail.** `vpay_core::routing::route` is one pure
  function: a hard eligibility filter (serves the type, enabled, settles the
  currency, the pin), then a score per candidate with a breakdown. Never add
  a rail-code branch to it; `vpay-server`'s `the_router_names_no_rail` reads
  its source and fails. **The formula is provisional** (`provisional-1`, a
  configured weight per rail, `routing.weights`, default 100, ties to the
  lower rail code). RFC-0008's R8 was answered on 2026-10-23: the next score
  component is the estimated fee; the completion rate is reported for the
  operator to turn into a weight by hand, never scored (§ R8.1, "Go with
  (a)"); neither is built; health never enters the score (R8.3); there is no exploration
  (R8.5); the tie-break is kept. A new component is a `Component` variant
  and its breakdown entry, not a sort key. vpay's evidence:
  `docs/status/verification/2026-10-23-method-type-routing.md`.
