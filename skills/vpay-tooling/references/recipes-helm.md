# Helm

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [recipes.md](recipes.md).

## Helm

`just helm-check` needs `helm` and `kubeconform` on PATH and **HTTPS**
(kubeconform fetches the upstream schema mirror plus the CRD catalog for
ServiceMonitor/PrometheusRule). CI's `deploy` job runs this recipe, not a copy
of its commands.

What it proves: the chart lints under ~~three~~ **four** value sets (the defaults,
`ci/values-full.yaml`, `ci/values-route.yaml` and
`ci/values-route-networkpolicy.yaml`); ~~all three~~ all four render (the Gateway
API ones need `--api-versions gateway.networking.k8s.io/v1`, without which the
`HTTPRoute` templates render **nothing** and every check below would pass over an
empty file); the **24 named guards** under
`deploy/helm/vpay/ci/guards/` are exactly the 24 the recipe lists and each
fires _by name_ with a non-zero exit; the default render templates no checkout
page and `ci/values-full.yaml`'s does; the Ingress carries `limit-rps` and the
token Ingress is **tighter** than `/v1`'s; both mechanisms route `/provider`;
the `/dash/v1` route and the `-management` NetworkPolicy agree when both render;
the chart **as a subchart** (below); and every rendered object validates against
upstream schemas (`kubeconform -strict`, over the four renders).

_This section said "three value sets" and "all three render" until 2026-10-09. The
recipe's own comment dates the correction to four value sets 2026-09-16
(`ci/values-route-networkpolicy.yaml` is the fourth), so the sentence was already
wrong when this page was stamped. It also omitted the step added by
vaam-apps/vpay#270 (merged 2026-10-09): **"wrapper chart"**._

**The wrapper-chart step** (`wrapper := "deploy/helm/fixtures/wrapper"` in the
`justfile`). `deploy/helm/fixtures/wrapper` is a real parent chart that depends on
`deploy/helm/vpay` by `file://` path and sets a top-level `global`; it is a fixture
for `helm-check`, not something that ships (`release.yml` packages `chart` alone).
Helm passes a parent's `global` to every subchart, **adds the key even when the
parent sets nothing**, and validates it against the subchart's
`values.schema.json`, which is `additionalProperties: false`. Until 2026-10-09 the
schema did not list `global`, so any chart that depended on vpay's failed
`helm lint` and `helm template` with `additional properties 'global' not allowed`,
while every other step stayed green: they all render the chart as the root.
The step builds the dependency (`helm dependency build`; `charts/` and `Chart.lock`
are removed by the recipe's `trap`, so a dirty fixture directory is not a result),
lints and renders the wrapper, requires a `Deployment` in it, requires the render
to equal the default root render except for the `# Source:` comments (`global` is
**accepted, not read**: nothing in the chart reads `.Values.global`), and requires
`--set vpay.bogus=1` to still be refused by the schema. Only the `file://`
dependency is exercised; the published OCI chart has never been consumed as a
dependency from a registry. The wrapper's render is **not** among the four
`kubeconform` inputs.

_This said **22** until 2026-09-16, when ADR-0022 retired
`dashboard-not-templated` (the chart now templates the dashboard) and added
`connection-budget` and `networkpolicy-management-route`._ Note that **24
guards are covered by 25 fixture files**: the harness learned
`<guard>.<n>.yaml` variants so `connection-budget` could be gated in both
directions, and the recipe's own count is of guard _names_, not files.

The guard set is written out rather than counted, because "22 files found, 22
fired" is also what deleting a guard _and_ its values file looks like.

**What it proves about a cluster: nothing. Nothing here has ever been applied
to one.**

`just test-alert-rules` (2026-10-23) needs `helm` and `promtool` on PATH and no
network. It renders the PrometheusRule with `metrics.prometheusRule.enabled=true`,
copies its `spec.groups` into a plain rule file, and runs `promtool check rules`.
It then refuses any rendered alert that lacks a firing case (`exp_labels`) or
a silent case (`exp_alerts: []`) in `deploy/helm/vpay/ci/prometheusrule.test.yaml`,
and any test of an alert the chart does not render. Last it runs
`promtool test rules`. **promtool compares labels and annotations exactly**, so
any edit to a rule's text, threshold or window fails until the test file
matches. Neither recipe is in `just ci`. CI's `deploy (helm chart)` job runs
both, installing promtool 3.13.5 from the Prometheus release tarball, pinned by
version and SHA-256.

## SDK

| Recipe                                        | Does                                                                                                                      |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `just build-sdk-node` / `test-sdk-node`       | `@vaam-apps/vpay-sdk`                                                                                                     |
| `just build-sdk-browser` / `test-sdk-browser` | `@vaam-apps/vpay-stripe-js`                                                                                               |
| `just test-sdk-rust`                          | `cargo nextest run -p vpay-sdk` (scoping only — `test-rust` already covers it)                                            |
| `just build-checkout-browser`                 | vendors `sdks/stripe-js/dist/` into `examples/checkout-browser/dist/stripe-js/`                                           |
| `just sdk-conformance-node`                   | mints an assertion with `sdks/nodejs/scripts/mint-assertion.mjs` and verifies it with the Rust `verify_assertion` example |

Adding an SDK method means adding its row in `docs/sdks/parity.md` in the same
commit — `verify-sdk-parity` fails in both directions.
