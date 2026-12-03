# MTN MoMo: products, the token mint and reading the response

Part of the `vpay-mtn-momo` skill: read [SKILL.md](../SKILL.md) first.

## Two products, two subscription keys, two token scopes

`token.rs`'s `Product` is the value that makes this a type rather than a
convention. It has been in `docs/flows/adapter-mtn-momo.md` § "Credential
hierarchy" since Step 3 and **nothing acted on it until Disbursements was
built on 2026-09-15**.

| `Product`       | path segment   | `credentials.*` / `settings.*`                                                   | what it serves                                   |
| --------------- | -------------- | -------------------------------------------------------------------------------- | ------------------------------------------------ |
| `Collections`   | `collection`   | `subscription_key`, `api_key`, `api_user`                                        | `requesttopay`, the status read, `basicuserinfo` |
| `Disbursements` | `disbursement` | `disbursement_subscription_key`, `disbursement_api_key`, `disbursement_api_user` | `transfer` — the refund, the only money-out call |

**Both path segments are singular and neither matches the product's English
name**; a plural in either is a 404 from the gateway. `target_environment` is
the one setting the two products share.

**A missing Disbursements key does not fall back to the Collections one**,
deliberately: the failure that convenience creates is silent and lands on the
money-out path — Collections' Basic credentials sent to the Disbursements
token mint produce a 401 that reads as "MTN refused our partner credentials",
pages, and names nothing that is actually wrong.

**Two mechanisms keep a Collections bearer off a `transfer`, and the review of
2026-09-15 corrected which is primary.** The primary one is structural:
`Adapter` holds two named cache fields and `Adapter::slot` matches on the
product. The product discriminator in `Credentials::fingerprint` is **defence
in depth** for the map-or-single-slot design this adapter nearly took.
Removing either one alone leaves the whole crate and all 67 conformance cases
green — one unit test each is the whole of the evidence
(`a_collections_bearer_is_never_served_to_a_disbursement`,
`a_products_bearer_is_stored_where_only_that_product_can_read_it`), and
**neither mechanism is reachable from the conformance suite**, which
configures different keys per product so the copy-pasted-configuration case is
never constructed.

## The token mint — the bug a WireMock suite could not see

`POST {base}/{product}/token/`, HTTP Basic `api_user:api_key`, plus
`Ocp-Apim-Subscription-Key` and `X-Target-Environment`, **plus a JSON body**:

```rust
const CLIENT_CREDENTIALS_JSON: &str = r#"{"grant_type":"client_credentials"}"#;
// .header(CONTENT_TYPE, "application/json").body(CLIENT_CREDENTIALS_JSON)
```

**The body is load-bearing and so is its content type.** Measured against the
real sandbox on 2026-09-15 (commit `f063ee96`, PR #177), on **Collections**;
the Disbursements mint is assumed to behave the same way and has never been
called:

| what was sent                                               | what MTN's gateway answered                                                   |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------- |
| no body at all                                              | **HTTP 411 Length Required**                                                  |
| `grant_type=client_credentials` form-encoded                | **HTTP 200, an HTML "Request Rejected" page** — not JSON, not an error status |
| `{"grant_type":"client_credentials"}` as `application/json` | a token                                                                       |

The form-encoded spelling is the one **`vpay-adapter-orange-money` uses**.
The two rails must NOT be assumed interchangeable. (An HTTP/2-only theory was
tested and disproven; the ALPN change made under it was reverted.)

~~The stub pins this: `wiremock/mtn/mappings/token.json` carries
`"bodyPatterns": [{ "contains": "client_credentials" }]`, so a bodyless or
form-encoded mint cannot match the stub.~~ **Corrected 2026-09-16: that
matcher did not hold it.** `grant_type=client_credentials` — the exact
form-encoded spelling PR #177 fixed — _also_ contains the substring, so the
regression would have gone green. Since 2026-09-15 the mapping is

```json
"bodyPatterns": [{ "equalToJson": { "grant_type": "client_credentials" } }],
"headers": { "Content-Type": { "contains": "application/json" } }
```

on **both** minting mappings, Collections' and Disbursements' — `equalToJson`
refuses a form body because a form body is not JSON, and the header matcher
refuses it a second time. (The third mapping, the one that answers 401 to the
`bad-key` subscription key, matches on that header alone.) Proven by
mutation: swap the adapter's `.body(CLIENT_CREDENTIALS_JSON)` for `.form(..)`
and every wire case fails.

Token facts worth not re-deriving: `REFRESH_MARGIN` 60 s;
`ASSUMED_LIFETIME` 300 s when MTN omits `expires_in`; `expires_in` parses as
a number **or** a quoted string; `minted_at` is read **before the send**, so
the round trip is not credited to the token's life; the fingerprint hashes
`[subscription_key, api_key, api_user]`, with `api_key` in **because** it is
the password — leaving it out meant a key-only rotation kept serving the
bearer minted from the old one. `send_authorized` re-mints **once** on a 401,
then treats a second 401 as `Rejected{ProviderAccountBlocked}`: the
credentials are wrong, not stale, and that pages.

## Read the response with a pure function

`submit_outcome`, `status_outcome` and `account_holder_outcome` are free
functions of `(StatusCode, &str)`. That is the part that has to be right: it
is proven row by row without a network, and the conformance suite then proves
the same rows arrive over a real socket. **Put new behaviour in these
functions, not in the request builder.**

### `submit` — `POST /collection/v1_0/requesttopay`

| status        | outcome                                                            |
| ------------- | ------------------------------------------------------------------ |
| `202`         | `Ok(Submitted)`                                                    |
| **`409`**     | **`Ok(Submitted)`** — the rail already has this reference          |
| `400`         | `Rejected` with `mapping::failure_code(code)`                      |
| `401` / `403` | `Rejected{ProviderAccountBlocked}` — ours, and it pages            |
| `500`         | `mapping::internal_error(..)` — **never a blind retry**, see below |
| other `5xx`   | `Transport`                                                        |
| `404`         | `Config("check base_url")` — the endpoint, not the charge          |
| `3xx`         | `Malformed` — redirects are never followed                         |

**409 → `Ok` is the line that makes same-reference retry safe.**
`X-Reference-Id` is a UUID written to the database _before_ the network call
(`docs/flows/crash-safety.md`), so a worker that crashed mid-submit re-sends
the identical request, MTN answers 409, and the adapter reports the charge as
submitted. Make 409 an error and you have turned crash recovery into a
duplicate charge or a stuck one.

Headers on every submit: bearer, subscription key, target environment,
`X-Reference-Id`, `X-Callback-Url`, and `.timeout(config.request_timeout)`.
The callback header is a **contract the stub matches on** — delete it and the
mapping stops matching, WireMock answers 404, and the adapter raises
`Config("check base_url")`.

### `query_status` — `GET /collection/v1_0/requesttopay/{reference_id}`

`200` → `PENDING` | `SUCCESSFUL` (+ `financialTransactionId`) | `FAILED` (+
mapped reason). An undocumented status string is `Malformed`, never guessed.

**`404` → `ChargeStatus::NotFound`, never `Failed`.** The whole recovery
story rests on that line: `NotFound` tells the reconciler nothing has
happened yet, and a push rail can say it about a charge it is about to
accept. `Failed` would close a charge that may still be alive.
`vpay_worker::recovery_step` needs _three_ consecutive `NotFound`s over ≥60 s
before concluding the rail never received the submit.

### `parse_callback`

**This request is not authenticated in any way.** MTN signs nothing and sends
no shared secret; the only thing between the body and the open internet is
that the callback host is one MTN was told about. That is why the port
returns identifiers and not a status — the most an attacker gains is causing
us to ask MTN, over an authenticated channel, about a charge of ours.
`wire::CallbackBody` has **no `status` field**; do not add one. It prefers
`referenceId` (the rail's copy), falls back to `externalId` (ours, set to the
same UUID by `RequestToPay`), and is `Malformed` if neither parses — failing
closed.

**MTN sends each callback once and never retries it**
(<https://momodeveloper.mtn.com/api-documentation/callback>, read
2026-10-20), and recommends polling — which the poll ladder already does. A
callback only pulls the next poll forward, so a missed one costs latency.
_(vpay said until 2026-10-21 that both rails retry a non-2xx;
vaam-apps/vpay#319 corrects it.)_ MTN's pages also disagree on the method:
`POST` on the callback page, `PUT` in "API Methods", and both allowed in the
setup steps. The route mounts `POST` only. That is "To confirm with MTN" item
1 in `docs/flows/adapter-mtn-momo.md`: unobserved, and not something to change
from the documentation alone.

**The observation is issue #330, and it is still unanswered (2026-11-17).**
`mtn-sandbox-test/test.sh` (from vpay#395, carried in vpay#402) is a **by-hand**
helper for it: it creates the sandbox API user with a request inspector's host
as `providerCallbackHost`, sends request-to-pays, polls them, and writes
redacted evidence to `mtn-sandbox-test/evidence/` following
`evidence-template.md`. **It has never completed a payment** — its author's one
run ended `FAILED` / `INTERNAL_PROCESSING_ERROR` with no callback received — so
nothing about the method question moved. It is not a test, it is in no `just`
recipe or CI job, and it calls MTN directly rather than through this adapter:
a green run of it would say something about MTN's sandbox, not about vpay.
