# The admission, and the risk it accepts

Part of the `vpay-notchpay` skill: read [SKILL.md](../SKILL.md) first.

## The admission, and the risk it accepts

Notch Pay's `GET /payments/{reference}` is documented as authenticated by
the **public** key. ADR-0029 D1 rule 3 as written refused such a provider.
**ADR-0031 (2026-10-20) amended rule 3 for every provider**, after the
maintainer emailed Notch Pay and got no answer: "Let's do a full
implementation and warn the developer about the risks in prod. They never
answered to me too". Write "admitted under ADR-0031 (rule 3 amended)".
**Never write "rule 3 passes"**: it does not.

Whoever holds a merchant's public key can **read** any payment on the
account, **initialize** one, **process** a pending one to **any** phone
number (a USSD prompt in the merchant's name), and **cancel** any pending
one, vpay's included. vpay cannot prevent any of it once the key leaves the
server. `docs/flows/adapter-notchpay.md` § "Production risks" is the
operator's copy, and `docs/security/threat-models/notchpay.md` is the STRIDE
model.

ADR-0031's conditions are the admission. **Weakening any one of them is
"way B done silently"**, which RFC-0012 and ADR-0031 both refuse:

1. **`X-Grant` with the private key on every call.** The client does it.
   Every stub mapping requires the header. Removing it was measured to fail
   three conformance cases.
2. **Boot refuses a config without `private_key`.** It is in
   `REQUIRED_RAIL_KEYS`, beside `public_key`.
3. **The exposure is documented**: flow page, RFC-0012 § 9, and comments in
   `config/application.yml`, `.env.example` and Helm values.
4. **The process says it at boot.** `Adapter::accepted_exposure` returns the
   four operations. `vpay_api::boot::warn_about_accepted_exposures` logs a
   `WARN` per configured rail in `serve` and `worker`, prefixed
   `LIVEMODE, REAL MONEY` in livemode. **It never prints a key.** **In
   livemode, boot also refuses the rail** unless its block says
   `settings.accept_public_key_exposure: true`
   (`ConfigError::PublicKeyExposureNotAcknowledged`, naming the setting and
   `credentials.public_key`, never a value). The maintainer asked for it on
   2026-10-20: "Livemode acknowledgement: YES, require it." A sandbox only
   warns. An acknowledged livemode boot **still warns**: do not make the
   setting silence the line, and do not make it optional in livemode.
5. **A success is accepted only for the charge's own amount and currency.**
   Anything else is `NeedsReconciliation`, and so is a float amount
   (`5000.0`). **Since #303 it also needs `amounts.total` to be the charge's
   amount**, checked after (not instead of) amount and currency: the sandbox
   read a short collection as `complete`. A short `total` is
   `NeedsReconciliation` with its own message (money moved, not this charge's
   amount; an operator must reconcile it). A missing or non-integer `total`
   is `NeedsReconciliation` too. Do not drop the `total` check, and do not fold
   it into the amount message. **Do not turn any of the three back into
   `Malformed`**: the worker escalates on `NeedsReconciliation` at once and
   rides a `Malformed` at `Warn` for 24 h (vaam-apps/vpay#313; all three were
   `Malformed` until 2026-10-23).
6. **The question to Notch Pay stays open** (RFC-0012 § 10 item 1). A yes
   moves the rail to ADR-0031's first limb and retires the warning.
