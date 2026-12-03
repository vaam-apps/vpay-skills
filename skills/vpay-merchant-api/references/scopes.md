# Scopes, and why refusals are 403

Part of the `vpay-merchant-api` skill: read [SKILL.md](../SKILL.md) first.

## Scopes, and why refusals are 403

Two strings, defined once in `vpay_api::v1`: `SCOPE_PAYMENTS_WRITE`
(`payments:write`) and `SCOPE_PAYMENTS_READ` (`payments:read`).
`required_scopes(method)` is **fail-closed** — `GET`/`HEAD` accept either;
everything else, including verbs no route answers, requires write.

**A third scope, and a route-declared policy (issue #56, vpay#404,
2026-11-17).** `SCOPE_ACCOUNT_HOLDERS_READ`
(`account_holders:read`) guards `GET /v1/account_holders`. Every `V1_ROUTES`
entry now declares a `scopes: fn(&Method)` policy — `default_payment_scopes`
(which is `required_scopes`, unchanged) for every route but that one — and
`required_scopes_for(matched_template, method)` resolves it, with `HEAD` held
to the route's `GET` policy (axum serves `HEAD` from the `GET` handler, so the
method default would have let a payments-only credential trigger a rail
lookup). `every_mounted_v1_route_has_a_declared_scope_policy` pins it. **No
payment scope implies the new one, and it was enforced with no migration
window** (provisional, RFC-0002 D5): a registration without it is `403` on the
lookup and on **any refund that names a `destination`** — the refund route's
own `payments:write` policy is unchanged, and the extra check is in
`v1::refunds::resolve_target`, keyed on a `CallerCredential` (the signer's
thumbprint or the token's `client_id` and scopes) that every `/v1` request now
carries. The same credential keys the lookup rate limit (`429` + `Retry-After`,
`rate_limit_error`/`rate_limit`). See the `vpay-customers` skill for the
budget and the audit journal, all on PROVISIONAL values. Since
2026-10-26 a signer's scopes are its registered `scopes:` from YAML, read by
`vpay_api::envelope::scope`. Since 2026-10-27 a token caller's are the
intersection of its `scope` claim and the same registration's **current** YAML
`scopes` (`ResourceConfig::token_holds`), so a scope removed from the YAML
stops working for tokens minted before the restart.

| Situation (since 2026-10-26)                             | Answer                                                         |
| -------------------------------------------------------- | -------------------------------------------------------------- |
| unsigned, unknown key, disabled client, replay, …        | `401`, coarse and **unsigned**, identical bytes for every case |
| verified signer, no scope for this method                | `403` `forbidden`, sealed                                      |
| verified signer, client disabled between the two lookups | `403` `forbidden`, sealed                                      |
| verified signer, object belongs to another merchant      | `404`, byte-identical to a nonexistent id                      |
| a path or method that is no operation                    | `404` `unknown_route`, the honest one, not a `401`             |
| a signed request that also carries `Authorization`       | `400`, sealed (since 2026-10-27, every deployment)             |

A **token caller** (since 2026-10-27, only where `machine_tokens` is permitted)
gets the plain, unsealed answers in the `auth.methods` section above:
`401` `missing_bearer_token` or `invalid_token`, `503` on an unreadable JWKS,
`403` `forbidden` for no registered client or no scope.

_(Until the morning of 2026-10-27 the first row said "no bearer token → `401`
`missing_bearer_token`", and the second and third said "valid token". Those
were removed when #380 made `/v1` signed-only, then came back for token callers
with vpay#384 the same day.)_

The rule to internalise: a statement about the **credential** is 403 (the
caller can see its own registration); a statement about an **object** is a
uniform 404, because anything else is an enumeration oracle.

A token request naming no `scope` is granted the client's registered
`scopes:` (RFC 6749 §3.3's "locally defined default", applied in
`op::token::token_handler`), for `/v1` and `/mcp/v1` tokens alike. _(This said
"For `/mcp/v1` only" while that was the OP's one customer.)_
