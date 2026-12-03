# Console keys: pairing, one signed call, revocation, and what they replaced

_Verified against vpay `f885170c` (2026-10-27), the merge of
vaam-apps/vpay#383, by reading `docs/flows/dashboard-auth.md`, ADR-0036,
`docs/status/backend.md` § "`/dash/v1` is a signed message under a paired
console key", `docs/reference/vpay-config.md` and the identifiers below in the
code. **Nothing here was re-run for this page**: the test names are checked to
exist, not to pass. On a vpay before `f885170c` none of this exists, and
`/dash/v1` takes a bearer token minted by a staff sign-in. **Re-read against
vpay `10f42747` (2026-10-30)** for the passages marked **Corrected
2026-10-30**: the envelope mode, the built table, the configuration's
mounting rule, "Upgrading" and "What this replaced". Since vpay#390 a
deployment that serves `human_login` takes a staff token beside the key:
[human-login.md](human-login.md). See
[VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

_Re-read against vpay `acafba2c` (2026-11-19) for the passages marked
**Changed 2026-11-19**: the break-glass is now **bounded and journalled**
(vpay#152, ADR-0038). `staff pair-key` defaults to a **24-hour** key
(`--ttl-hours`, at most 30 days) and both `staff pair-key` and `staff
revoke-key` **require `--operator`** and write to the append-only
`audit_events` journal (migration `0063`); the life `CHECK` is
`console_keys_lives_at_most_thirty_days`, not `…_exactly_…`._

The mechanism is `docs/flows/dashboard-auth.md` (rewritten by #383, 244 lines
as of 2026-10-27, one page with no directory). The decision is
`docs/adr/0036-the-console-is-a-signed-message-under-a-paired-key.md`
(Accepted, dated 2026-10-26). It supersedes ADR-0017 and ADR-0030 entirely,
and ADR-0008's "OIDC session" credential. It does not touch ADR-0018's tenancy
rule. The signed transport itself (what a signature binds, the replay cache,
the coarse refusal) is `/v1`'s, from ADR-0035 and
`docs/flows/signed-transport.md`. This page is only what differs on `/dash/v1`
and `/svc/v1`.

## The invariant, verbatim

> **No `/dash/v1` request is handled unless it is a COSE_Sign1 message signed
> by a console key that is registered to an active member of the dashboard's
> merchant, was paired less than 30 days ago, has not been revoked, is
> addressed to this deployment, and has not been seen before. Every answer to
> such a request is a COSE_Sign1 message signed by this deployment.**

A console key is a **P-256 key a browser generated with WebCrypto
`extractable: false`**, `ESP256` on the wire, stored in `console_keys`
(migration `0056`). vpay answers under one of the two Ed25519 response keys
`/v1` is sealed with. ~~The layer is `EnvelopeMode::Required`: **there is no
optional mode, no compatibility mode and no token fallback.**~~ **Corrected
2026-10-30 (vpay#390, ADR-0037 decision 8):** the layer is `Required` where
`human_login` is not served (vaam), `Optional` where it is, and `Off` where
`keypair` is off too (`SurfaceMode::for_dashboard`; the `$procs` layer's
`ProcedureSigning`). Under `Optional` a signed request takes exactly the path
below; an unsigned one must carry a staff access token. `/svc/v1` is
`Required` everywhere. Do not add another mode, or a fallback inside the key
path, to make a client easier to write.

## What is built and what is not (as of 2026-10-27)

| Built and proven against a real Postgres                                               | Not built, and not to be described as built      |
| -------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `console_keys` (`0056`), its 30-day `CHECK`, the prefix index (`0057`)                 | the console's own sign-in in the browser (VP-6b) |
| the `/dash/v1` and `$procs` `EnvelopeLayer`s, under console keys                       | vaam's side of `/svc/v1`: its key and its call   |
| `POST /svc/v1/console_keys`, `DELETE /svc/v1/console_keys/{thumbprint}`                | the pairing screen on vaam's admin phone         |
| `vpay-server staff pair-key` and `staff revoke-key`                                    | listing a person's keys (only pair and revoke)   |
| `service_clients:` and `dashboard:` in the YAML; ~~`RetiredKey`~~ (deleted 2026-10-30) | any rate limit on `/svc/v1`                      |
|                                                                                        | a run in a cluster; the Helm render was not run  |

The suites: `backends/tests/integration/tests/console_pairing.rs` (10 cases
per `docs/status/backend.md`), `dashboard_read_surface.rs`,
`dashboard_procedure_transport.rs`, `vpay-db`'s `repositories.rs`
(`the_console_key_table_refuses_malformed_rows` and the `migration_0056_…`
case) and `vpay-server`'s `tests/cli.rs`. The guard-by-guard proof is
`docs/status/verification/2026-10-26-vp6a-console-keys.md`. The unsigned-`401`
cases assert the layer's own body, not only the status, so loosening
`Required` to `Optional` fails them.

**The only signing client in the repository is test code**
(`backends/tests/integration/tests/support/sealed.rs`). vpay ships no
console, CLI or SDK that signs a `/dash/v1` request, so as of 2026-10-30 a
person reads `/dash/v1` with a key only through a client they bring. ~~The
dashboard app renders a notice saying so.~~ **Corrected 2026-10-30:** its
`/login` says so (`PairedKeyOnly`) where `human_login` is not served; where it
is, the app signs a person in with a password and still reads nothing.

## Pairing: two doors, one function

Both end in `vpay_api::console_keys::store_key`.

1. **`POST /svc/v1/console_keys`**, called by a **service** (vaam), never by a
   person or a merchant. Body
   `{vaam_user_id, public_key, possession_proof, issued_at}` plus optional
   `display_name` and `label`, with `deny_unknown_fields` (`PairBody`, which
   calls that "a security property": a `role` or `merchant_id` is a `400`, not
   a field silently ignored). The order of checks: the signing key is a
   `service_clients` key whose entry holds `console_pairing`; the shape of
   every field; `|now - issued_at| ≤ 300 s` (`PROOF_MAX_SKEW_SECS`); then the
   possession proof, ECDSA-SHA256 over
   `"vpay.console-pair.v1\n" + publicKey + "\n" + issuedAt` (`PROOF_TAG`,
   `possession_message`). Then the person is looked up by
   `(issuer = "vaam", subject = vaam_user_id)` in `credentials`
   (`kind = oidc`, the link row ADR-0019 designed; `VAAM_ISSUER`).
   - **Not linked yet:** one transaction provisions a **plain** member
     (`is_admin = false`) of `dashboard.merchant_id`, the link and the key
     (`pair_console_key_in_tx`). A refusal leaves no member and no link.
   - **Linked:** an administrator is refused (`403`
     `console_key_administrator`, logged as such); a disabled member or one of
     another merchant is `403` `console_key_not_permitted`, one answer for both.
   - Answers `201` with `{thumbprint, staff_member_id, expires_at, …}`, `200`
     for a repeat of the same pairing.
2. **`vpay-server staff pair-key --staff <email|stf_…> --public-key <key>
[--label …] --operator <identity> [--ttl-hours <n>]`**, the break-glass (owner
   ruling Q2, bounded and journalled since vpay#152/ADR-0038), for an
   **existing, active** member. No possession proof, because an operator with
   database access already holds more authority than a pairing grants. It
   creates no member, changes no flag, and prints one line:
   `<staff id> <key id> <thumbprint> <expires_at>`. The key lives **24 hours**
   by default (`--ttl-hours`, at most the ordinary 30 days), **`--operator` is
   required**, and the pairing writes a `console_key:pair` row to the
   append-only `audit_events` journal in the same transaction as the key. Do
   not drop the operator flag or widen the default: both are the point.

`public_key` is the 65-byte SEC1 **uncompressed** point as base64url. A
compressed point is refused, not normalised
(`a_bad_proof_a_stale_one_and_a_compressed_point_write_nothing`).

### What a pairing never does

These are the rules an agent is most likely to "simplify" away:

- **It never creates or upgrades an administrator.** The body has no role
  field and rejects one. A provisioned member is `is_admin = false`. An
  existing member's flag is never written. A linked administrator is refused
  outright, because a service holding `console_pairing` can name **any**
  linked person, and this route must not be a way to a key that speaks as an
  administrator. Proof: `pairing_never_creates_or_upgrades_an_administrator`.
  **The only way to key an administrator is `staff pair-key`, and the only way
  to make one is `vpay-server staff add --admin`.** Both are run by an
  operator. ADR-0036 says this outright; it is not an accident.
- **It never names a tenant.** There is no field for one. The tenant comes
  from `dashboard.merchant_id` in configuration.
- **It never moves or reinstates a key.** A thumbprint is unique for ever and
  the row is never deleted (`vpay_db::ConsoleKeys` has no `delete`). Another
  member's key, a revoked key and an expired key are all `409`
  `console_key_taken` (`KeyTaken`). Two vaam ids that differ only in letter
  case collide on `staff_members.email` and get their own `409`,
  `console_key_identity_taken`, "cannot be provisioned", and nothing is
  written (`an_identity_collision_is_not_a_taken_key_and_writes_nothing`).
- **The proof binds the key and the instant, not an audience.** ADR-0036
  decision 2 records why that is enough: the proof only reaches vpay relayed
  by the trusted service, and a lifted proof can only register the key its
  signer chose, for the person the service already names. Do not "harden" it
  by adding an audience the browser cannot know.

## Revocation, expiry, and the per-request read

- **Revocation has two doors**: `DELETE /svc/v1/console_keys/{thumbprint}` runs
  `console_keys::revoke`;
  `vpay-server staff revoke-key --thumbprint <64 hex> --operator <identity>`
  runs `console_keys::revoke_from_operator` and, since vpay#152/ADR-0038,
  **requires `--operator`** and writes a `console_key:revoke` row to
  `audit_events` in the same transaction as the revoke. Either may revoke
  **an administrator's** key. The asymmetry with pairing is deliberate:
  revoking grants nothing, and a service that could not cut off the most
  privileged keys would be useless in the incident it exists for. Idempotent
  (`a_revocation_takes_effect_on_the_next_request_and_is_idempotent`).
- **A key lives at most 30 days (720 h) from `paired_at`**, enforced by the
  `CHECK` `console_keys_lives_at_most_thirty_days` and by the read. The ordinary
  vaam pairing writes exactly 720 hours; `staff pair-key` writes its shorter
  break-glass life (24 hours by default). There is no job to run and no
  extension. A console pairs again with a **new** key.
- **Revocation and expiry take effect on the next request.** The resolver
  (`vpay_api::envelope::console`, `ConsoleKeyResolver`) reads `console_keys`
  on every request and **caches nothing**. Do not add a cache to save the
  read: that turns "revoked" into "revoked within the TTL". The read is
  `thumbprint LIKE '<kid>%'` before the signature is verified, so every
  well-formed `kid` costs one query; `0057` adds a `text_pattern_ops` index,
  partial on `revoked_at IS NULL`, because the unique btree answers a prefix
  `LIKE` only under the C collation (ADR-0036 decision 12).
- **A database that cannot answer is a `500`, never a miss.** "No key" would
  make an outage look like a revocation. "Yes" would make it a bypass.
- After the signature verifies, the handler side re-reads the key (revoked
  between the two reads → `403`) and the member (disabled, gone or of another
  merchant → sealed `403`).

A lost browser profile is a revocation, not a password reset. There is
nothing to reset.

## One call

The body of **every** request is a COSE_Sign1 message, a `GET` included.

| Cause                                                                                      | Answer                                                                                                    |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| no signature, unknown key, revoked key, expired key, bad signature, wrong audience, replay | the layer's coarse `401` (`UNAUTHORIZED`), **unsigned, identical bytes** for every cause                  |
| a merchant's key or a service's key on `/dash/v1`; a console key on `/v1`                  | the same `401`: each surface resolves against its own registry only                                       |
| `POST`/`PUT`/`PATCH`/`DELETE` on a `/dash/v1` read route                                   | the layer's own `405` with `Allow: GET`; a **signed** write is its `415`. Before the router, whatever key |
| an anonymous bodiless `OPTIONS`                                                            | the router's `405`, never a `500`                                                                         |
| a verified key whose member is disabled, gone or of another merchant                       | sealed `403`, one answer for the three                                                                    |
| an administrator naming a merchant this deployment does not serve                          | sealed `400` naming `merchant_id`                                                                         |

**Three layers, not one**: `/dash/v1`'s hand-written reads, CrateStack's
procedure transport under `/dash/v1/$procs/…` (a layer the generated module
builds, because its route table and contract digests are private to
`vpay-db`), and `/svc/v1`. Each has its own contract domain tag in
`vpay-wire` (`vpay/dash-route-contract/v1`, `vpay/svc-route-contract/v1`), so
one surface's digest is never another's. `/dash/v1` resolves keys against
`console_keys`, `/svc/v1` against `service_clients`, `/v1` against
`merchant_clients`, and **boot refuses one public key in two lists**
(`DuplicateCoseKey` spans merchants and services).

## Configuration

See [console-keys-configuration.md](console-keys-configuration.md).

## Where each piece lives

See [console-keys-configuration.md](console-keys-configuration.md).

## What this replaced, and what this skill said about it before

See [console-keys-configuration.md](console-keys-configuration.md).
