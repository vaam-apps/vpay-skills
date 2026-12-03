# Observability: two ports, twenty-one names, an optional OTLP export, and no scraper

_Verified against vpay `a33aac61` (2026-09-29) for the queue-age gauge note, and against `82a68f4e` (2026-10-23) plus the pull request that adds the 2026-10-23 Notch Pay sandbox verification page for the `notchpay` sentence in the `vpay_callback_endpoint_checks_total` row, restamped with its merge, and against `9499f09d` plus the pull request that adds `docs/status/verification/2026-10-23-notchpay-defaults-and-wrong-network.md` for the `off` bullet under `VpayCallbackEndpointUnconfirmed`, restamped with its merge, and, for the OpenTelemetry sections and the rows added with them, against vpay `7a9fee5` (2026-11-27: vaam-apps/vpay#426, ADR-0039, and its review follow-up #428); the rest of this page was last read at `d3a8810b` (2026-09-16). Version-sensitive claims
carry the date they became true — see [VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

**Nothing has ever scraped any of this.** The series exist; the alerts on them
have never been evaluated. Every claim below is about what a scrape _would_
find.

## Two listeners, and why that way round

| Path           | Port                                           | Answers                                       | Probe role                     |
| -------------- | ---------------------------------------------- | --------------------------------------------- | ------------------------------ |
| `GET /livez`   | `--observability-bind`, default `0.0.0.0:9090` | a static `ok` — no state, no database         | **liveness**, both modes       |
| `GET /metrics` | same                                           | Prometheus text (`text/plain; version=0.0.4`) | —                              |
| `GET /healthz` | `--bind`, 8080                                 | `SELECT 1` against Postgres                   | **readiness**, serve mode only |

**Why liveness is the stateless one:**

> A liveness probe that fails on a database outage restarts every pod in the
> deployment, repeatedly, and **a restart cannot fix a database**. A readiness
> probe that fails on one correctly takes the pod out of service.

**Why a second port rather than two more routes on 8080:** `/metrics` "names
every rail this deployment talks to, every route pattern it serves and every
error code it has produced", and `--bind` is the port an Ingress fronts. The
chart's NetworkPolicy admits 9090 from the monitoring namespace only — **a
policy it can only express because the two are different ports**, where a
path-based exclusion would depend on an ingress controller's rule ordering
staying correct forever.

`--observability-bind` is on **both** modes. The worker had no HTTP listener of
any kind before it, which is why the chart renders a **headless worker Service
with `metrics` only** — it exists so the worker can be scraped.

## The thirteen metrics

Owned by `vpay_core::metrics`, which **describes them and installs no
recorder**; each binary installs exactly one recorder, beside its rustls
provider. All thirteen have a live seam; `docs/status.md` names the seam for
each. **Fourteen since 2026-10-22**: RFC-0013 added
`vpay_callback_endpoint_checks_total`. **Fifteen since 2026-10-23**: RFC-0014
added `vpay_provider_callbacks_total`. **Twenty-one since 2026-11-27** (vpay ADR-0039, #426): the webhook backlog gauges, the pool gauges and the exporter's own two counters, the last three rows below. The heading keeps "thirteen", as vpay's
`docs/flows/deployment.md` § 6a does, so links to it keep working.

| Metric                                                                                | Note                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vpay_build_info`                                                                     | see the `git_sha` caveat below                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `vpay_http_requests_total`, `vpay_http_request_duration_seconds`                      | labelled by matched route **pattern**, never a concrete path, and by one of nine methods or `other`. **Both label sets are closed, because an unauthenticated caller controls both the path and the method** — an open label set there is a cardinality bomb anyone can fire                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `vpay_provider_requests_total`, `vpay_provider_request_duration_seconds`              | per **port call**, not per HTTP request                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `vpay_charge_transitions_total`                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| three `vpay_jobs_*`                                                                   | including `vpay_jobs_oldest_claimable_age_seconds` — see below                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `vpay_error_events_total`, `vpay_alert_events_total`                                  | **incremented in the same statements that write `alert = true` to the log, so the two cannot diverge**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `vpay_webhook_deliveries_total`                                                       | emitted at the two points a delivery attempt's outcome becomes durable                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `vpay_account_holder_lookups_total`                                                   | once per `GET /v1/account_holders`, on **every** path including refusals. Its `outcome` label is the only thing that tells `found` from `not_found`, which are both `200` — and **no label on it carries the number looked up or the name returned**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `vpay_callback_endpoint_checks_total`                                                 | once per rail per `ensure_callbacks` pass (worker job or `vpay-server callbacks ensure`), labelled `provider` and `state`: `present`, `created`, `drifted`, `foreign`, `missing`, `locked`, `failed`. **A counter, not a gauge**: the singleton runs on whichever worker claims it, so a per-process gauge would keep each process's last answer. `present` and `created` are healthy, and so is an occasional `locked`. On `notchpay` they mean "listed", not "delivering": since 2026-10-23 the sandbox is known to store `url: null` for an endpoint created by API and to deliver nothing to it (the `vpay-notchpay` skill). `missing` and `failed` mean callbacks may not be arriving, and the rail's charges settle by polling alone; `drifted` means some event types are not subscribed; `foreign` means they arrive through an endpoint vpay did not create |
| `vpay_provider_callbacks_total`                                                       | once per rail callback that names a charge this deployment holds, by `vpay_api::provider_callback`, labelled `provider` and `verdict`: `verified`, `verified_previous` (matched only the previous signing secret: a rotation in flight; remove the previous secret when it stops increasing), `invalid`, `not_checked`, `no_secret`, `unavailable` (RFC-0014, 2026-10-23; `verified_previous` from its security review the same day). `invalid` and `unavailable` did not pull the poll forward. **`invalid` with no `verified` beside it is this deployment's own signing secret gone stale** (rotated in the provider's dashboard, not in the Secret); `invalid` beside `verified` is someone sending forgeries. A body that does not parse and an unknown reference are not counted. No alert rule reads it yet                                                   |
| `vpay_webhook_deliveries_pending`, `vpay_webhook_oldest_pending_overdue_seconds`      | the delivery backlog, gauges sampled once a minute by the **worker** from the partial index `webhook_deliveries_live_idx`. **A failed read writes nothing** (a stale series, never a zero). The overdue age is **clamped at zero**: a retry rung in the future is pending, not late. Unlike the job-queue gauge above, never negative                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `vpay_db_pool_connections{state}`, `vpay_db_pool_max_connections`                     | **this process's** pool (`state` is `idle` or `in_use`), read from the pool's counters with no round trip, by the worker's gauge loop and by a task in serve mode. A sum across pods is the deployment's connection count                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `vpay_telemetry_exports_total{signal,result}`, `vpay_telemetry_dropped_total{signal}` | the OTLP exporter's own counters. **They do not exist when telemetry is off**: absence is the truth, not a zero                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

That last constraint generalises: if you add a metric on a path that touches
personal data, the label set is part of the privacy review
(**ADR-0020**, privacy-controls-and-evidence — that document was a second
`0018` until vpay#172 renumbered it on 2026-09-16; `0018` now means
cross-tenant admin reads and nothing else).

## Three things to know before trusting a dashboard

**`vpay_jobs_oldest_claimable_age_seconds` goes negative on a healthy idle
queue.** It is `now - min(run_at)` over unleased rows **including future ones**,
so a deployment whose only queued work is the hourly sweep reports around
`-3500`. Read it as "seconds until (negative) or since (positive) the next
queued work was due".

> A `> 300` alert is unaffected; **an `abs()` applied to make the graph tidy
> would hide the case it exists for.**

_Added 2026-09-29 (ADR-0026, 2026-09-23):_ the subtraction is done by Postgres
now. `Jobs::oldest_runnable_age()` (it was `oldest_runnable_run_at()`, which the
worker then subtracted from its own `now_utc()`) returns
`now() - min(run_at)` computed in SQL over the same unleased, unparked rows, so a
worker host whose clock disagrees with the database no longer skews the gauge.
The sign convention — negative while the next job is in the future — did not
change, and neither did the metric name or its `abs()` warning above.

**`vpay_build_info{git_sha}` is `unknown` unless the image was built with
`--build-arg VPAY_GIT_SHA=…`.** `release.yml` passes `github.sha`; **every local
build and every `compose*.yml` do not, and nothing ever shells out to `git`.**
So `unknown` in a local or compose stack is correct, not a bug.

**`VpayProviderErrorRateHigh` will fire on ordinary declines.** Its numerator is
`error_kind!=""` — every failed port call, which is what makes it able to fire
during a rail outage (`provider_unavailable`) at all — and that set includes
`charge_declined`, **a rail decision rather than a rail failure**. On mobile
money that is a large, normal share of traffic. Whether to exclude declines is a
maintainer decision to be made with the threshold itself, against measured
traffic. See `docs/runbooks/provider-error-rate.md`. Since 2026-10-23 the set
also includes `charge_needs_reconciliation` (vaam-apps/vpay#313). That one is
not a rate problem: each escalates one charge to `unresolved`, so
`VpayUnresolvedChargesRising` and `docs/runbooks/unresolved-charges.md` cover
it, and an `unresolved` charge is no longer always 24 hours old.

## Alert rules

See [observability-alert-rules.md](observability-alert-rules.md).

## Logging

See [observability-alert-rules.md](observability-alert-rules.md).

## Request correlation

See [observability-alert-rules.md](observability-alert-rules.md).

## Traces and OTLP: off unless a collector is configured

See [observability-alert-rules.md](observability-alert-rules.md).
