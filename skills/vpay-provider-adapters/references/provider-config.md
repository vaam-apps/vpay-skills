# ProviderConfig is per deployment today

Part of the `vpay-provider-adapters` skill: read [SKILL.md](../SKILL.md) first.

## `ProviderConfig` is per deployment today, whatever its doc says (2026-10-16)

`ProviderConfig`'s doc comment calls it "Opaque per-merchant, per-rail
configuration", and the port hands it to every method per call. **The core
builds one per rail, not per merchant.** `vpay_api::v1::ResourceConfig::from_config`
projects each `providers[]` entry into one `RailConfig`, `MerchantClient` names
no provider account, and `charges` records `provider_code` and no account.
Measured on vaam-apps/vpay `master` at `44c5bf5`.

So on a deployment with two `merchant_id`s, both merchants are paid into the
one account `providers[].credentials` belongs to on each rail. **Pass-through
holds only on a deployment that serves one merchant.** Do not write an adapter
that assumes it is handed a particular merchant's account, and do not describe
a multi-merchant deployment as pass-through. Draft RFC-0009 proposes the fix;
the port's trait would not change.

**What decides aggregation is whose money it is, not how many `merchant_id`s
there are (2026-10-22).** The maintainer decided the merchants served for now
are projects of one company. RFC-0009's revision (vaam-apps/vpay#336) treats
that as the company being a merchant: one account per rail holding the
company's own money is not aggregation. The operator's rule is therefore one
deployment per **legal entity**: several projects of one company may share
one, and a merchant that is another company, a subsidiary included, needs its
own. ~~**Nothing in code enforces this yet.** RFC-0009's phase A
(`deployment.legal_entity`, a `legal_entity` on each merchant, a boot refusal
for a second company, `charges.provider_account_id`) is unbuilt, and counsel
has not been asked. Do not configure a second company onto a deployment, and
do not describe phase A as built.~~

_Corrected 2026-11-27: phase A is built_ (vaam-apps/vpay#422 and #423).
`deployment.legal_entity` and `merchant_clients[].legal_entity` exist and a
deployment with two or more `merchant_id`s refuses to boot without them
(the `vpay-ops` skill's configuration reference); `charges.provider_account_id` is
written as `default` and resolved per charge (`vpay-payments`). **What it does
not do:** the boot refusal checks that the declared ids agree, not that two
merchants really are one company, so it is the operator's declaration rather
than proof. Counsel has still not been asked. Do not configure a second company
onto a deployment, and do not describe phase B as built.
