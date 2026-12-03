# Orange Money: token_url and submit

Part of the `vpay-orange-money` skill: read [SKILL.md](../SKILL.md) first.

## `token_url` — OAuth at the host root, payments under a path

```text
base_url          = https://api.orange.com/orange-money-webpay/dev
token endpoint    = https://api.orange.com/oauth/v2/token
payment endpoints = {base_url}/v1/webpayment, {base_url}/v1/transactionstatus
```

Orange puts the environment in the **path** of the payment API but serves
OAuth from the **host root**, so the two URLs cannot both be derived by
appending. `token_url(base)` does `Url::join("/oauth/v2/token")` — scheme,
host, port and userinfo kept; path, query and fragment replaced.

**Deriving both from one configured value, rather than adding a second YAML
key, is what stops a deployment pointing its payments at one host and its
tokens at another.** A `base` that is not an absolute URL is
`ProviderError::Config` — a mistake in `providers[].host.url`, exit 78.

The grant is `grant_type=client_credentials`, **form-encoded**, written out
as a `&'static str` rather than using reqwest's `form` feature (which would
add `serde_urlencoded` to every binary to encode eleven constant bytes).
**MTN's token endpoint rejects this spelling** — see the `vpay-mtn-momo`
skill. Do not "unify" the two.

`EXPIRY_MARGIN` 60 s. A missing `expires_in` is **not** an error and means
"use it once, do not cache it", not an invented default. The fingerprint
hashes `client_id` **and** `client_secret`, so rotating only the secret
evicts the bearer on the next call.

## `submit` — `POST {base_url}/v1/webpayment`

`WebPaymentRequest`: `merchant_key`, `currency`, `order_id`, `amount`,
`return_url`, `cancel_url`, `notif_url`, `lang`. `order_id` is our own
`reference_id` rendered. `amount` is a JSON **number**
(`Money::to_provider_minor`); MTN's equivalent field is a decimal string.
`currency` is **the amount's own**, not `ProviderConfig::currency` — if a
route ever hands this rail another currency, the rail refusing it is the
correct outcome.

### `return_url` and `cancel_url` get the same value, deliberately

Both carry `ChargeRef::return_url` verbatim. The core fills that field; **the
adapter never invents it**, and a charge with none is `ProviderError::Config`
— a redirect rail must be told where the payer goes next.

Orange's page distinguishes the two ("paid" vs "the payer gave up") and
**vpay cannot yet tell those apart on the way back**: the outcome comes from
the authenticated status query, not from which link the payer clicked, and a
charge the payer abandoned is `Pending` until it expires. Sending two
different URLs would be a claim this system does not check.

This is a fix, not an oversight. Until 2026-09-04 both were read from
_deployment_ settings falling back to the notification endpoint — one answer
per deployment to a per-charge question, so a merchant's `return_url` was
stored on `charges`, echoed back on `next_action`, and **never sent to the
rail that would act on it**. The two settings keys are gone; nothing shipped
set them.

`lang` is **the only defaulted field in the body** (`DEFAULT_LANG = "fr"`).
Defaulted rather than required because it selects wording on Orange's page
and nothing else; refusing a payment over a missing display language would be
the worse failure.

### The `payment_url` is validated before it can reach a browser

`mapping::checked_redirect_url` refuses anything that is not `http://` or
`https://` and anything over 2048 characters (the `charges.redirect_url`
column limit). **A refusal never quotes the URL.**

Every field of the 2xx body is `Option` even though the flow doc shows all
three present, so a missing `pay_token` produces a precise `Malformed`
**naming the field** rather than a serde error naming a line and column of a
body we must never log.
