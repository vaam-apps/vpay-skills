# Capabilities

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first.

## Capabilities

`flow` (`Push` | `Redirect`), `supports_refunds`,
`supports_partial_refunds`, `delivers_callbacks`, `requires_ip_allowlist`,
`supports_account_holder_lookup`, `refund_destination: RefundDestination`
(`Origin` | `Required`, **new on 2026-09-15**), `submit_steps: SubmitSteps`
(`One` | `PrepareThenSubmit`, **new on 2026-10-23**, ADR-0032: whether a
charge is one call that prompts, or `prepare` then `submit` with the
rail-issued key material committed between them; `One` on `mtn_momo` and
`orange_money`, `PrepareThenSubmit` on `notchpay`, not persisted, no
coherence rule, and `prepare_is_unsupported_exactly_on_a_one_step_rail` holds
the method to it), and — **new on 2026-10-22**
(RFC-0013) — `callback_url_mode: CallbackUrlMode` (`PerRequest` |
`Registered`): whether the rail is told its callback URL on every submit
(`mtn_momo`'s `X-Callback-Url`, `orange_money`'s `notif_url`) or holds it
registered with the account (`notchpay`). A new adapter must set it; the
conformance case `the_submit_tells_the_rail_where_to_call_back` now asserts
its per-rail census against this value, and
`the_endpoint_check_is_unsupported_exactly_on_a_per_request_rail` holds the
method to it.

`Capabilities::is_coherent()` is `!supports_partial_refunds ||
supports_refunds`. It is **mirrored by a real DB CHECK** —
`partial_refunds_imply_refunds` in
`backends/migrations/0002_create-providers.sql`, proven to fire by
`partial_refunds_without_refunds_is_rejected_by_the_database` in
`backends/tests/integration/tests/postgres_smoke.rs`. Belt and braces, not a
substitute either way. `vpay_api::v1::boot::boot_seeds` also refuses an
incoherent pair at boot (`ConfigError::IncoherentCapabilities`, exit 78).

`Capabilities::callbacks_are_coherent()` is the second rule, kept **apart**
from `is_coherent` on purpose: `Registered` requires `delivers_callbacks`.
It has no CHECK, because `callback_url_mode` is not persisted; boot refuses
it as `ConfigError::IncoherentCallbackMode` (exit 78), and `vpay-server`'s
`every_registered_callback_url_belongs_to_a_rail_that_calls_back` asserts it
over every linked adapter. Do not fold it into `is_coherent`, whose rules are
exactly the ones a database CHECK mirrors.

`supports_account_holder_lookup` and `refund_destination` are **deliberately
not persisted**: unlike the other four they have no column in `providers` and
no field on `vpay_db::ProviderSeed`. Nothing reads a capability out of that
table — `vpay_api` resolves an adapter in-process and asks it — so a column
would be a second copy of an answer the linked code already owns.

**`refund_destination` is deliberately NOT in `is_coherent`**, and the
obvious rule ("a rail that cannot refund must declare `Origin`") was
considered and refused: neither value means anything when refunds are off, so
the rule would be an arbitrary sentinel called coherence, and there is no
`providers` column to mirror it with — a Rust-only "coherence" rule with no
database half would be a different kind of thing wearing that method's name.
`a_refund_destination_is_inert_to_coherence` pins the decision and what would
have to change to reverse it. Read the field **only when `supports_refunds`
is true**: on a rail that cannot refund the value is inert, no code path
reaches it, and it must still be a truthful statement about that rail's refund
product — because it is the value that governs the moment `supports_refunds`
flips, and Orange's flipping on 2026-09-15 is not hypothetical.
