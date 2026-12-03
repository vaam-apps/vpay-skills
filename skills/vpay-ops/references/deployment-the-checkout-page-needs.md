# The checkout page needs two API URLs, and a third thing outside the chart

Part of the `vpay-ops` skill: read [SKILL.md](../SKILL.md) first. It continues [deployment.md](deployment.md).

## The checkout page needs two API URLs, and a third thing outside the chart

- **`checkout.apiUrl`** — _this pod's_ view of vpay. `middleware.ts` calls
  `GET {apiUrl}/v1/browser/checkout/origins?key=…` server-side to build the
  embedded page's `frame-ancestors`. Empty means this release's own server
  Service. **Missing entirely is not an error**: the CSP becomes
  `frame-ancestors 'none'` — correct, fail-closed, and no merchant can embed.
- **`checkout.publicApiUrl`** — _a payer's browser's_ view. Required when the
  page is enabled, enforced by a named guard rather than defaulted, "because the
  app throws on a missing `NEXT_PUBLIC_VPAY_API_URL` and a default would be a
  pod that starts, fails readiness and never says why."
- **`checkout.public_base_url` in vpay's own profile overlay** — the origin every
  payer link vpay mints is built on. **The chart cannot check it** (the overlay
  is opaque YAML to it) and a disagreement is a `session.url` that resolves to
  nothing, **with no log anywhere naming a port**.
- **The page's branding and settings files**, since 2026-11-30, from
  `checkout.branding` and `checkout.config`; see
  [configuration.md](configuration.md), "The checkout page reads its own two
  files". Before that the chart could not supply them at all.

## Verifying the chart

`just helm-check` — exactly what CI's `deploy` job runs. It lints and templates
~~three~~ **four** value sets (the defaults, `ci/values-full.yaml`,
`ci/values-route.yaml`, `ci/values-route-networkpolicy.yaml`), renders every file
under `ci/guards/` requiring each to **fail with its own guard name**, checks the
expected guard names are exactly the files on disk, greps the rendered Ingress
annotations for rate-limit ordering, asserts the Gateway API capability gate in
both directions, checks the `/dash/v1` route and the `-management` NetworkPolicy
agree, **renders the chart as a subchart of a parent that sets `global`**, and
runs `kubeconform -strict -summary` over ~~all three renders~~ the four renders.
~~(A **skipped** schema would mean nothing was checked, so zero-skipped is
asserted.)~~ _(Corrected 2026-10-09: this page said "three value sets" and "all
three renders", omitted the subchart step, and claimed a zero-skipped assertion
that the recipe at `87166eaf` does not contain: it passes no
`-ignore-missing-schemas`, so a schema kubeconform cannot fetch is an error rather
than a skip, but no count of skipped resources is checked. The recipe's own comment
dates its "four value sets" correction 2026-09-16.)_

**The chart accepts a top-level `global`, and ignores it** (vaam-apps/vpay#270,
merged 2026-10-09; issue #269). `values.schema.json` is `additionalProperties:
false`, and Helm hands a parent chart's `global` to every subchart whether or not
the parent sets it, so before this the chart could not be a dependency of any other
chart. The schema now lists `global` as an object with any keys, and **nothing in
the chart reads `.Values.global`**: a value set there changes no rendered object.
Configure vpay from the parent under the `vpay:` key; every other unknown key, at
the top level or under `vpay:`, is still refused. The "wrapper chart" step of
`helm-check` (`deploy/helm/fixtures/wrapper`, a parent that depends on the chart by
`file://` path) is what keeps that true. It proves the `file://` dependency only;
**nobody has installed the published OCI chart as a dependency from a registry**,
and no cluster has run any of this. See `vpay-tooling` → `references/recipes.md`
§ Helm.

**It is not in `just ci`** — kubeconform downloads schemas. Guards are proven
negatively: neutering a `fail` in `templates/_validate.tpl` makes the recipe
report that the guard "did not fire" and name it.

Open follow-ups the chart names itself: a kind smoke test ("deferred by decision
(9), worth doing"); `helm unittest` for object shapes; a dashboard workload once
someone has run that image with a non-root UID; a cluster run of the checkout
path-prefix shape on either mechanism; a rendered example of the rate-limit
object `route.token.filters` is meant to reference; an HPA "once anything has
measured what would drive it".
