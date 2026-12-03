# The dashboard surface (as of 2026-10-30)

Part of the `vpay-dashboard` skill: read [SKILL.md](../SKILL.md) first.

## The surface (as of 2026-10-30)

~~It is mounted only when the configuration has a `dashboard:` block.~~
**Corrected 2026-10-30 (vpay#390):** `/dash/v1` is mounted by a `dashboard:`
block **or** by `human_login` being served (tenant from
`dashboard_client.merchant_id`); `/svc/v1` by `dashboard:` alone. With neither,
all of it is the honest `404` and every `vpay-server` mode still boots.

| Route                                      | What it is                                                                                                                          |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| `GET /dash/v1/payment_intents`             | Cursor-paged; `?status=`, `?created_gte=`, `?created_lte=`. `?customer=` is a `400` naming `customer` (since 2026-09-23)            |
| `GET /dash/v1/payment_intents/{id}`        | The intent, its charge, its refunds, its event timeline. Another tenant's id is byte for byte the `404` of an id that never existed |
| `POST /dash/v1/$procs/<search>`            | The five searches in `DASHBOARD_PROCEDURES`; any other procedure name is a `404` (since 2026-10-27, vaam-apps/vpay#377)             |
| `POST /svc/v1/console_keys`                | On the **business** surface, not management. A service key holding `console_pairing` pairs a key                                    |
| `DELETE /svc/v1/console_keys/{thumbprint}` | The same caller revokes one, an administrator's included                                                                            |
| `/dash/v1/staff/*`, `/dash/v1/oauth/*`     | **Only where `human_login` is served** (since 2026-10-30, vpay#390/#391): eleven routes, SSO's three among them; `404` elsewhere    |

On a keys-only deployment the body of every request is a COSE_Sign1 message,
**a `GET` included**, and every answer past the layer is sealed. Where
`human_login` is served, an unsigned request with a staff bearer is answered
in plain JSON ([references/human-login.md](human-login.md)). The shapes, the procedures and the
allowlist are in [references/read-seam.md](read-seam.md).

**Writes are refused by the layer, and the answer changed on 2026-10-27.**
~~Any method but `GET`/`HEAD` is a `403` from the boundary before the router
matches.~~ **Corrected 2026-10-27 (#383):** a plain `POST`/`PUT`/`PATCH`/`DELETE`
on a read route is the `EnvelopeLayer`'s own `405` with `Allow: GET`, and a
**signed** one is its `415`. Both come before the router, whatever key signed
it (`a_write_method_is_refused_by_the_layer_not_by_the_route_table`). The
property is the one ADR-0008 needs: no write can arrive here unlogged, because
no `audit_log` exists. ADR-0018's text still says `403`; ADRs are not edited.
Serving `human_login` does not change it: an unsigned write with a good token
is the same `405` (`a_session_may_not_use_a_method_the_surface_does_not_serve`,
re-read 2026-10-30). Writes are key-only and refused.
