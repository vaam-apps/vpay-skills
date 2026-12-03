# The port's methods

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first.

## The methods

**Fourteen as of 2026-10-23.** ~~"The ten methods"~~ was this heading until
then, "Twelve" until later the same day, and "Thirteen" until RFC-0014. Ten since the Notch Pay adapter
(2026-10-20, vaam-apps/vpay#295, on `master` since `357c825`, after this
page's stamp): `accepted_exposure`, below; eleven with
`ensure_callback_endpoint` (2026-10-22); twelve with `prepare` (2026-10-23,
ADR-0032, below); thirteen with `default_callback_registration` (2026-10-23,
RFC-0013's amendment, below); fourteen with `verify_callback` (2026-10-23,
RFC-0014, below). Everything else in this section was nine.

~~The seven methods~~ **Corrected 2026-09-23:** the trait has **nine** `fn`s
at `b747e5d5`. The code block below always listed eight, and
`payer_fields` became the ninth on 2026-09-16 (vpay#186). This page went on
saying "seven" through its `7997536b` stamp.
**`parse_destination` was added on 2026-09-15 (RFC-0003 open question 4) and
`refund` grew a `destination` parameter the same day.** An adapter written
against the shape before that does not compile against this port.

```rust
fn code(&self) -> &'static str;                   // == a rail code in payment_method_types
fn capabilities(&self) -> Capabilities;
async fn submit(&self, charge, config)      -> Result<Submitted, ProviderError>;
async fn query_status(&self, charge, config)-> Result<ChargeStatus, ProviderError>;
fn parse_callback(&self, body: &[u8])       -> Result<CallbackRef, ProviderError>;
fn parse_destination(&self, raw: &serde_json::Map<String, Value>)
                                            -> Result<RefundTarget, ProviderError>; // default: Unsupported
async fn refund(&self, charge, amount, destination: Option<&RefundTarget>, config)
                                            -> Result<Refunded, _>;   // default: Unsupported
async fn account_holder_name(&self, msisdn, config)-> Result<Option<AccountHolder>, _>; // default: Unsupported
fn payer_fields(&self) -> &'static [PayerField];  // default: &[] — since 2026-09-16
fn accepted_exposure(&self) -> Option<AcceptedExposure>; // default: None — since 2026-10-20
```

- **`accepted_exposure` is ADR-0031's boot warning, through the port**
  (2026-10-20). ADR-0031 amended ADR-0029 D1 rule 3. A status read
  authenticated by a key the provider calls **public** is admissible only if
  the adapter declares what that key lets anyone else do. `None` (the
  default) is right for every rail whose read takes a secret. `notchpay` is
  the only rail that declares one. `vpay_api::boot::warn_about_accepted_exposures`
  logs it at `WARN` for every _configured_ rail, in `serve` and `worker`.
  `Measured` must forward it, like `payer_fields`: a wrapper that took the
  default would silence the warning on every rail
  (`the_accepted_exposure_is_forwarded_not_defaulted`). An adapter admitted
  on ADR-0031's second limb that does not override it is the "way B done
  silently" both RFC-0012 and ADR-0031 refuse.

- **`payer_fields` is what the payer must type, and vpay enforces it
  generically** (since 2026-09-16, vpay#186). A push rail that collects an
  instrument declares its `PayerField`s as a `const`. MTN declares one:
  `msisdn`, `Phone { region: "CM", phone_type: Mobile }`, required. A redirect
  rail keeps the default `&[]`. The checkout's per-rail `RailSpec` renders the
  declaration. `vpay_api::v1::payer_fields` validates `confirm` against it,
  refuses any key the declaration does not name, and **checks the phone number
  for real** before the rail is asked. So a stub or test steering on a
  documentation MSISDN (`2376000000xx`) now gets vpay's own `400` on the
  confirm path and never reaches the mapping. MTN's `requesttopay.json`
  decline row moved to `237670000400` for that reason. The conformance suite calls adapters
  directly and is unaffected. **Its default is a trap for wrappers:**
  `Measured` must forward it. It silently answered `&[]` until that was caught
  against the live demo stack on 2026-09-16, and
  `payer_fields_is_forwarded_to_the_inner_adapter_and_not_defaulted` in
  `vpay_provider::measured` now
  pins it. Any new decorator over `dyn ProviderAdapter` must forward every
  defaulted method. ~~`docs/flows/provider-port.md` does not mention
  `payer_fields` at all.~~ **Corrected 2026-09-29:** since vaam-apps/vpay#255
  (2026-09-24) its interface table lists all nine methods, `payer_fields`
  included (it listed six, and said "three network methods" where there are
  four, until then). Its "Adding a rail" checklist still has **no step** for
  `payer_fields`, at `a33aac61`.

- **`ensure_callback_endpoint` is the eleventh method (2026-10-22, RFC-0013).**
  `async`, defaulting to `ProviderError::Unsupported`; called only on a rail
  whose `callback_url_mode` is `Registered`, by the worker's
  `ensure_callbacks` job and `vpay-server callbacks ensure`, under the
  registration lock. It takes `EndpointCheck { marker, write }` and the
  rail's `ProviderConfig`, and answers `EndpointReport { state, retirable }`,
  `state` one of `Present { endpoint_id, repaired }`, `Created`, `Drifted`,
  `Foreign`, `Missing`. **Four rules** (its doc comment): list the account's
  endpoints whole, every page; create at most once per call, and only when
  `write`; never modify or delete an endpoint without this deployment's
  marker; a create whose answer was lost is not repeated in the same call.
  `Measured` forwards and counts it (operation `ensure_callback_endpoint`).
  Only `notchpay` overrides it. _(This bullet said "RFC-0013 proposes a tenth
  method …; it does not exist" until 2026-10-22.)_

- **`prepare` is the twelfth method (2026-10-23, ADR-0032).** It is
  `async`, takes `(&ChargeRef, &ProviderConfig, PriorSubmits)`, answers
  `Result<RefExtra, ProviderError>`, and defaults to `ProviderError::Unsupported`; called only on a rail whose
  `submit_steps` is `PrepareThenSubmit`, before `submit`. It creates the
  payment on the rail **without prompting anyone** and returns the key
  material the rail is addressed by. The core writes a `prepare` row,
  calls it, commits the answer on the charge (`Charges::record_prepared`),
  and only then writes the `submit` row and calls `submit`, which on such a
  rail is the prompt alone. `PriorSubmits` is the core's evidence: `None`
  when no `submit` row exists for the charge (nothing ever asked the rail to
  prompt), `Some` when one does. `Measured` forwards and counts it
  (operation `prepare`). Only `notchpay` overrides it, as initialize. The
  error table gains a `prepare` column: `Rejected` there also covers a rail
  holding a payment no submit prompted for (`PriorSubmits::None`), and
  `NeedsReconciliation` a duplicate a submit may have prompted (`Some`).
  **Do not move the commit into the adapter**: an adapter that writes to the
  database is a core concern in a rail crate (ADR-0002).

- **`default_callback_registration` is the thirteenth method (2026-10-23,
  RFC-0013's amendment).** Synchronous, `-> CallbackRegistrationDefault`
  (`Ensure` | `Off`), defaulting to `Ensure`. It is what the registration
  pass does on a `Registered` rail when the deployment leaves
  `providers[].callbacks.register` unset; an explicit setting always wins.
  Only the binary's plan reads it (`vpay-server`'s `callback_plan`, through
  `From<CallbackRegistrationDefault> for vpay_worker::callbacks::Registration`),
  and it logs one `info` line for a rail it leaves `off`. **Only `notchpay`
  overrides it, with `Off`**: the maintainer's "Default to `off` for Notch
  Pay", after the sandbox delivered nothing to an API-created endpoint
  (2026-10-23). _(This said the sandbox "stored an API-created endpoint with
  `url: null`" until 2026-10-24: the listing shows `null` for a
  dashboard-registered endpoint that delivers too.)_ It is a method and not a `Capabilities` field
  for `accepted_exposure`'s reasons: nothing persists it and the core never
  branches on it. It exists so the binary does not match on `"notchpay"`,
  which ADR-0002 forbids outside an adapter crate. There is no `Check`
  default. `Measured` must forward it, like every defaulted method
  (`the_default_callback_registration_is_forwarded_not_defaulted`): a wrapper
  that took the default would put Notch Pay back on `ensure`.

- **The error-surface table in the trait's own doc comment is the contract.**
  It is a markdown grid, one row per `ProviderError` variant and one column
  per method. An adapter may raise fewer variants than a row allows; it may
  **not** raise a variant the table does not give it. There is deliberately
  no `ProviderError::retryable()` — retry policy is `Classify::retry` and a
  second oracle beside it is what ADR-0011 exists to prevent.
- **`parse_callback` is synchronous so that it cannot make a network call.**
  A callback is a hint; an adapter that could fetch something while
  "parsing" one could smuggle a status out of an unauthenticated request. It
  returns identifiers only — returning a status is a design error, and both
  shipping adapters' callback wire types have **no field** for the rail's
  `status` at all, so there is nowhere to put one. **`parse_destination` is
  synchronous for the same reason**, from 2026-09-15: it reads a merchant's
  parameters, and an adapter that could call a rail while "parsing" them
  would turn one refund request into an unbounded number of outbound calls.
  The two are the only pure functions in the error-surface table, and the
  blank `Config`/`Rejected`/`Transport` cells in their columns are as
  load-bearing as the ticks — there, those variants would not merely be
  unused, they would be untrue.
- **`submit` must report a duplicate as `Submitted`, never as an error.**
  That is what makes same-reference retry safe after a crash. On a two-step
  rail that is `submit`'s own duplicate (Notch Pay's "already processed",
  read and reported `Submitted`); `prepare`'s duplicate is the `409` above,
  decided by `PriorSubmits` (2026-10-23).
- **`query_status` must remain callable indefinitely**, long after any payer
  prompt expired. A rail with no record is `ChargeStatus::NotFound`, which is
  **not** an error and **not** a decline.
- Only `ProviderError::Rejected` says the money did not move. `Transport`,
  `Malformed` and `NeedsReconciliation` leave the charge's fate **unknown**,
  which is the distinction the whole port is arranged around.
- **What an error may say about a payer (issue #147, RFC-0002 PR 4; pending in
  vpay#406, 2026-11-17).** An error's `Display` reaches every
  `ApiError`/`JobError` log line, `jobs.last_error` and the worker's
  `job failed:` line — copies the personal-data inventory does not govern — so
  after that change:
  - `Rejected` is `{ code, message, context }` and its `Display` is
    `rail rejected the request: <code>` **without the rail's words**. `message`
    (the rail's text, `rail_failure_text`) still reaches `charges.failure_raw` /
    `refunds.failure_raw`. `context: Option<String>` is the **adapter's own**
    sentence and is in `Display` — never rail-authored text, never a payer
    identifier. A refusal of this deployment's own keys is built with
    `ProviderError::credentials_refused("<rail>: the rail refused our
credentials (HTTP 403)")`, so the `ProviderAccountBlocked` page still says
    which rail and 401 or 403. A new adapter writes `context: None` for a plain
    decline and uses that constructor for 401/403 — do not put the rail's body
    in `context`.
  - A rail URL reaches a `Display` chain as its **origin** only:
    `vpay_provider::http::redact_url`, applied in `RailFailure`'s
    (now hand-written) `From<reqwest::Error>` and in `HttpBodyError::read`.
    MTN's lookup path carries the MSISDN. Build `Transport`/`Malformed` through
    `transport_from` / `malformed_from` (which take `impl Into<RailFailure>`),
    never by naming the variant, or the redaction is skipped.
  - A body serde could not decode is `ProviderError::malformed_json(context,
&err)`, not `format!("…: {e}")` — serde quotes the scalar it choked on. A
    rail error body in a `Transport`/`Config`/`Malformed` context keeps the
    status, the length and only a code that `http::rail_token` admits (a
    token, at most four digits), never free text.
  - Eighteen canary tests each assert the protected literal absent **and** the
    correlation present. There is **no static scanner** over `tracing!` sites:
    a new `tracing::info!(msisdn = %raw)` passes every gate. vpay's
    `docs/runbooks/privacy-telemetry.md` is the operator's statement of what
    each telemetry surface may hold; every retention period and owner in it is
    "undecided (RFC-0002 Dn)".
- **`Malformed` versus `NeedsReconciliation`** (the seventh variant, since
  2026-10-23, vaam-apps/vpay#313). `Malformed` is an answer the adapter could
  not read, which a later read may fix; the poll ladder retries it at `Warn`.
  `NeedsReconciliation { context }` is an answer the adapter understood and
  refused for good, or lost key material it cannot ask without. Only a person
  can settle it, and the worker escalates the charge to `unresolved` on the
  first one. It gets code `charge_needs_reconciliation`, `Error`, and the
  API's `502`. Pick by "can asking again change it?", never by how bad it
  looks.
