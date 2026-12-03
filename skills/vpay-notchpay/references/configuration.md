# Notch Pay configuration, and the trap in it

Part of the `vpay-notchpay` skill: read [SKILL.md](../SKILL.md) first.

## Configuration, and the trap in it

The boot rules are in `vpay_config::config::REQUIRED_RAIL_KEYS`, whose rows
gained `setting_values`, `currencies` and `test_marked_credentials` on
2026-10-20. **The livemode rule is on the keys**: in livemode a key
containing `test.` or `test_` refuses to boot, and outside livemode a key
with neither refuses to boot (`TEST_KEY_MARKERS`). **Real Notch Pay sandbox
keys carry `test.` (`pk…test.…`, `sk…test.…`), not the documented
`test_`**: measured on the maintainer's test-mode keys on 2026-10-20. The
rule read `test_` alone until then, which refused every genuine sandbox key
and admitted one in livemode. Do not narrow it back to `test_`.
`a_key_shaped_like_notch_pays_real_sandbox_keys_is_a_test_key` pins it. Notch Pay has one host for sandbox and production,
so the host rule cannot help. A fourth column, `livemode_acknowledgement`,
carries condition 4's `settings.accept_public_key_exposure`: required as
`true` in livemode, optional in a sandbox, and refused in either mode if it is
anything but `true` or `false`. Name fixture keys so a secret scanner cannot
read them as Stripe's (`public-key-test_0001` or `public-key-test.0005`,
never `pk_test_…`).

**`config/application.yml` carries the `notchpay` block commented out.** Boot
checks every _configured_ rail, `enabled` or not, so uncommenting it makes
`NOTCHPAY_PUBLIC_KEY` and `NOTCHPAY_PRIVATE_KEY` mandatory for every
deployment of the image. No compose stack enables the rail. `wiremock-notchpay`
exists with no host port. The proof that a Notch Pay config boots is
`vpay-server`'s
`a_notchpay_rail_is_warned_about_at_boot_and_its_keys_are_never_printed`,
which runs the real binary, and for livemode
`a_livemode_notchpay_rail_boots_only_acknowledged_and_still_warns`.

**The Hash Key** (2026-10-23, RFC-0014). The endpoint's Hash Key is a vpay
credential now, `credentials.callback_signing_secret: ${NOTCHPAY_HASH_KEY}`,
with `callback_signing_secret_previous` only during a rotation. The
maintainer lifted RFC-0012 § 2's "hash key is evidence only, never vpay
configuration" rule for this purpose on 2026-10-23. Treat it like the two
keys: never print, log or commit it; real values only through the
environment; fixtures are obviously fake (`signing-secret-test_0003`, never
`hsk_…`). Notch Pay's create answer carries no secret, so vpay's
registration does not supply it: the operator copies it from the dashboard.
That key is the signing secret: all four sandbox deliveries of 2026-10-24
verified under it (RFC-0012 § 10 item 21, answered for the sandbox; a live
endpoint is unmeasured).
Without it a sandbox `WARN`s and **livemode refuses to boot**
(`CallbackSigningSecretMissing`) unless the block says
`callbacks: { verify: off }`, the operator's written acceptance; `off`
beside a secret is refused (`CallbackVerifyOffWithSecret`). Do not add
`verify: off` to make a livemode boot pass without that person's decision.
Since the 2026-10-23 security review, in either mode: a Hash Key with a
trailing newline or other surrounding whitespace is refused
(`CallbackSigningSecretWhitespace`; create the Secret with `--from-literal`,
not `echo` into a file), `_previous` without a current key is refused
(`CallbackSigningPreviousWithoutCurrent`), and `serve` warns at every boot
while `_previous` is set; remove it once `verified_previous` stops
counting.
`config/application-notchpay-sandbox.yml` configures no secret, so runbook
B's stack answers `NoSecret`.

**`callbacks.register`** (2026-10-22): `ensure`, `check`, or `off`; **unset
is `off` on this rail since 2026-10-23** (the adapter's declared default; it
was `ensure`).
`config/application-notchpay-sandbox.yml` sets **`check`**, so the worker
started by runbook B2 lists the real sandbox account's endpoints and never
creates one. Do not change it to `ensure` outside runbook B4: that is a
write to a real account, and Notch Pay's API cannot delete what it creates.
Since 2026-10-23 there is a second reason: the sandbox delivered nothing to
an endpoint created that way. `off`, with vpay's URL registered by hand in
the dashboard, is what `adapter-notchpay.md` advises an operator who wants
callbacks, and since 2026-10-24 that route is measured to deliver (to a
capture endpoint; not yet to vpay). _(This said the sandbox "stored
`url: null`" for the API-created endpoint until 2026-10-24.)_
