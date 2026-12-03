# Deployment: images, the chart, and what it deliberately does not do

_Verified against vpay `10f42747` (2026-10-30) for the `management` row and the 2026-10-30 correction under `deployment.surfaces`; against `3bcf0763` (2026-10-28, after vpay#384) for the `-token` Ingress row and the `/v1/oauth` split under `deployment.surfaces`; against `f885170c` (2026-10-27) for the surface table; against `87166eaf` (2026-10-09) for § "Verifying the chart", and against `a33aac61` (2026-09-29) for § "Publishing the chart", re-read in full; the rest of this page was last read at `9653ee94` (2026-09-16). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

Everything here renders and validates. **Nothing here has run on a cluster.**
(~~Nothing here has run.~~ The release workflow's chart-publishing job has —
see "Publishing the chart" below. No cluster has installed the chart.) See the
`SKILL.md` preamble.

## Images

`.github/workflows/release.yml` is the only thing in this repository that pushes
an image; `ci.yml` builds the backend image for the e2e stack and throws it
away. arm64 is built on native `ubuntu-24.04-arm` runners rather than under QEMU
(step-6 decision (8)).

### `backends/Dockerfile`

cargo-chef, three stages. **Only one `FROM` names the rust image** (the `chef`
stage); `planner` and `builder` are both `FROM chef` — "so the three stages
cannot drift apart by construction. **Do not turn that into three literals.**"
Runtime is `FROM scratch AS server`, `USER 65532:65532`, `EXPOSE 8080`,
`ENTRYPOINT ["/vpay-server"]`.

It passes `--target` set to the builder's **own host triple**, read from
`rustc -vV` at build time (ADR-0014), so it is never a cross-compile. It bakes
the whole `config/` directory into the image at `/config` and sets
`VPAY_CONFIG`.

`ARG VPAY_GIT_SHA=unknown` — `release.yml` passes `github.sha`; **every local
build and every `compose*.yml` do not, and nothing ever shells out to `git`.**

There was a second `FROM scratch AS worker` stage until 2026-09-07. It is gone:
"the two binaries were always one `cargo` invocation over one dependency graph,
so the second image bought a second pull and a second signature for the same
code."

### `frontends/Dockerfile`

`base` → `dashboard-builder` → `runner`
(`CMD ["node", "frontends/apps/dashboard/server.js"]`), and
`checkout-builder` → `checkout` (`USER node`, `EXPOSE 3000`,
`CMD ["node", "frontends/apps/checkout/server.js"]`).

The checkout image runs as `node` (uid 1000) with a read-only root filesystem
and a memory-backed `emptyDir` on `/tmp`, **holds no merchant credential, no
rail credential and no signing key, and reads no YAML** — its whole
configuration is two environment variables.

**Since 2026-09-16 (ADR-0022) the `runner` (dashboard) stage matches it**:
`USER node`, `HOME`/`XDG_CACHE_HOME` at `/tmp`, `HOSTNAME=0.0.0.0`, and a
`HEALTHCHECK` against `/healthz` — a route that did not exist in the dashboard
app before that commit. This page previously described the dashboard image as
builder-plus-`CMD` only, which was accurate: the stage declared no `USER` and
its behaviour under `readOnlyRootFilesystem` had never been observed, which is
why the chart refused to template it (the retired `dashboard-not-templated`
guard).

`HOSTNAME=0.0.0.0` is load-bearing, not cosmetic. Docker injects
`HOSTNAME=<container id>` into every container and Next's standalone server
binds whatever that resolves to — the bridge IP. Without the explicit value,
`docker run -p` works while **every `127.0.0.1` probe is refused**, which is
what the `HEALTHCHECK` and a kubelet's probe both dial.

### Passing `worker` as an argument

Two platforms, two spellings, and the difference matters:

- **Compose:** `command: ["worker"]`. Compose's `command:` _is_ the Docker CMD,
  and the image's `ENTRYPOINT` is `["/vpay-server"]`.
- **Kubernetes:** `args: ["worker"]`. Kubernetes `args` _is_ the CMD; its
  `command` would **replace** the entrypoint — "so the chart must not use it and
  does not."

## What the chart renders

`deploy/helm/vpay/`. Both backend workloads run **one image**; the worker
Deployment passes `args: ["worker"]`.

| Object                             | Notes                                                                                                                                                                                                                                                                                                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Deployment` server                | `server.replicaCount` (2) — **or no `spec.replicas` at all** when `server.autoscaling.enabled`, so the HPA governs                                                                                                                                                                                                                           |
| `Deployment` management            | optional, `management.enabled` **false** by default; fixed `replicaCount` (2), **never autoscaled**                                                                                                                                                                                                                                          |
| `Deployment` worker                | 1 replica, `strategy: Recreate`, server image + `args: ["worker"]`                                                                                                                                                                                                                                                                           |
| `Deployment` checkout              | optional, `checkout.enabled` **false** by default                                                                                                                                                                                                                                                                                            |
| `Deployment` dashboard             | optional, `dashboard.enabled` **false** by default; fixed 2 replicas, **never autoscaled**                                                                                                                                                                                                                                                   |
| `HorizontalPodAutoscaler`          | optional (`server.autoscaling.enabled`), **server only**                                                                                                                                                                                                                                                                                     |
| `Service`                          | ClusterIP, ports `http` (8080) and `metrics` (9090)                                                                                                                                                                                                                                                                                          |
| `Service` worker                   | **headless, `metrics` only** — exists so the worker can be scraped                                                                                                                                                                                                                                                                           |
| `Service` management, dashboard    | with their Deployments                                                                                                                                                                                                                                                                                                                       |
| `ServiceAccount`                   | `automountServiceAccountToken: false`                                                                                                                                                                                                                                                                                                        |
| `PodDisruptionBudget`              | `minAvailable: 1`; server, **and management when enabled**                                                                                                                                                                                                                                                                                   |
| `ConfigMap` overlay                | optional; mounted with `subPath`. **Splits into two** when `management.enabled` — each tier needs its own `deployment.surfaces`                                                                                                                                                                                                              |
| `ConfigMap` checkout               | optional, since 2026-11-30: `checkout.branding` / `checkout.config` → the page's `branding.yaml` / `config.yaml` at `/etc/vpay/checkout`; nothing rendered when both are empty                                                                                                                                                               |
| `Ingress` ×4                       | `-api` (`/v1`), `-token` (`/v1/oauth/token`, tighter `limit-rps`; mounted behind it only where `auth.methods` permits `machine_tokens`, which an absent key does, and since 2026-10-27 it mints `/v1` and `/mcp/v1` tokens; from 2026-10-26 until then only `/mcp/v1`), `-provider` (`/provider`, **on by default**), `-checkout` (optional) |
| `HTTPRoute`                        | optional (`route.enabled`); **one** object, **four rules** since ADR-0022 added `/dash/v1`                                                                                                                                                                                                                                                   |
| `NetworkPolicy`                    | optional, default-deny both directions                                                                                                                                                                                                                                                                                                       |
| `ServiceMonitor`, `PrometheusRule` | optional; every threshold proposed. Scrapes server, worker **and management**; the dashboard exports no metrics and gets none                                                                                                                                                                                                                |

**It renders no Secret and no database.**

## Publishing the chart to GHCR — added 2026-09-19; ran for real on 2026-09-20

See [deployment-publishing-the-chart-to.md](deployment-publishing-the-chart-to.md).

## Surfaces: one image, two tiers (ADR-0022, 2026-09-16)

See [deployment-surfaces-one-image-two.md](deployment-surfaces-one-image-two.md).

## The three Secrets you must create first

See [deployment-surfaces-one-image-two.md](deployment-surfaces-one-image-two.md).

## Postgres is deliberately outside the chart

See [deployment-surfaces-one-image-two.md](deployment-surfaces-one-image-two.md).

## The two configuration facts that will bite you

See [deployment-surfaces-one-image-two.md](deployment-surfaces-one-image-two.md).

## Rotation and rollback

See [deployment-surfaces-one-image-two.md](deployment-surfaces-one-image-two.md).

## Routing

See [deployment-surfaces-one-image-two.md](deployment-surfaces-one-image-two.md).

## The checkout page needs two API URLs, and a third thing outside the chart

See [deployment-the-checkout-page-needs.md](deployment-the-checkout-page-needs.md).

## Verifying the chart

See [deployment-the-checkout-page-needs.md](deployment-the-checkout-page-needs.md).
