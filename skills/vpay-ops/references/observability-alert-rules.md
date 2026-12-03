# Alert rules

Part of the `vpay-ops` skill: read [SKILL.md](../SKILL.md) first. It continues [observability.md](observability.md).

## Alert rules

`deploy/helm/vpay/templates/prometheusrule.yaml`. **Every threshold is proposed,
not derived** (step-6 decision (5)): the two runbooks that predate the chart
contained no numbers to transcribe ("crosses its threshold", "more than one
hour"), so the figures were invented against a system that has never taken a
real payment. Each rule carries `provisional: "true"` and the `PrometheusRule`
is off by default.

The `Alert` column in `docs/runbooks/README.md` maps each rule to the runbook
its `runbook_url` points at: `VpayUnresolvedChargesRising`,
`VpayProviderErrorRateHigh`, `VpayJobQueueBehind`, `VpayJobsDeadLettered`,
and since 2026-10-23 `VpayCallbackEndpointUnconfirmed`
(`docs/runbooks/callback-endpoints.md`).

**`VpayCallbackEndpointUnconfirmed`** reads `vpay_callback_endpoint_checks_total`.
It fires when a rail's `ensure_callbacks` passes ran across
`metrics.prometheusRule.callbackEndpointWindow` (default `3h`, three hourly
passes) and none counted `present`, `created` or `foreign`: every pass said
`missing`, `drifted`, `failed` or `locked`. Three things to know before you
change it:

- It is written with `unless`, not `== 0`. A rail never once confirmed has no
  confirming series at all, and `sum(...) == 0` over a series that does not
  exist returns nothing. The comparison form cannot fire for a `check`
  deployment that was never registered, or for a key refused from the first
  pass.
- It is a `warning`, in `check` mode too. Callbacks are hints, so a missing
  endpoint costs latency and never money. The metric has no `registration`
  label, and in `check` mode `missing` is what the operator asked to be told.
- It never fires for an `off` rail, which counts no sample, and **`off` is
  `notchpay`'s default since 2026-10-23**: on a deployment that leaves
  `callbacks.register` unset, the alert says nothing about Notch Pay at all
  (`configuration.md` § `callbacks.register`).
- It cannot fire before a worker's second pass (a counter's first sample shows
  no increase), and it cannot fire for a pass that never runs. The job rules
  cover that case.

**Every rule has unit tests (2026-10-23).** `just test-alert-rules` renders the
rules with `helm template`, runs `promtool check rules`, and runs
`promtool test rules` over `deploy/helm/vpay/ci/prometheusrule.test.yaml`. It
**refuses a rendered rule that lacks a firing case or a silent case**, and a test
of a rule the chart no longer renders. promtool compares annotations exactly,
so changing a rule's description, a threshold or a window fails until the test
file says the same. CI's `deploy (helm chart)` job runs it, with promtool
3.13.5 pinned by SHA-256. The series are synthetic: this proves the
expressions, and nothing about vpay's real series, which no Prometheus has
scraped.

**`VpayChargeRequiresReview` (critical; issue #96, vpay#403, 2026-11-17).** It reads
`vpay_charge_transitions_total{to="requires_review"}`, which
`vpay_db::settlement` counts once per charge, after the commit that parks a
rail-accepted payment whose intent was already `canceled` (see the
`vpay-payments` skill). Runbook: `docs/runbooks/charges-requires-review.md`,
whose SQL is the only listing of parked charges — no dashboard screen and no
operator action exist. Two things to know before you touch it:

- **It has two halves joined by `or`, and both are load-bearing.** Nothing
  registers the series at 0, so the first parked charge on a pod creates it
  already at 1 and `increase()` over it is 0. One half fires on a series that
  exists now and did not an hour ago (`unless … offset 1h`), the other on
  `increase(...[1h]) > 0`. Both aggregate to `{provider, from, to}` so one
  charge is one alert. `prometheusrule.test.yaml` pins both halves, including a
  series that appears already at 1. "Simplifying" it to `increase() > 0` makes
  the commonest case — the first one — silent.
- **The charge id is not a label** (unbounded cardinality); it is on the
  `alert = true` line the same commit writes.

Like every rule here it carries `provisional: "true"` and has never been
evaluated against a real scrape.

`VpayPageableErrorEvents` has no runbook of its own: it fires on any error
ADR-0011 classifies `Severity::Page`, and **the classification _is_ the alert —
there is no threshold to tune.** That is the design paying off: if you want
something paged, give its leaf error `Severity::Page`; do not add a rule.

## Logging

**What a log line may hold about a person is now an operator document:** vpay's
`docs/runbooks/privacy-telemetry.md` (pending in vpay#406, issue #147,
2026-11-17) goes surface by surface — logs, metrics, traces, error responses,
webhook payloads, the diagnostic columns beside them — and says what form each
may hold, how to find the copies earlier builds wrote (read-only SQL over
`jobs.last_error` and `webhook_deliveries.response_excerpt`), and that **every
retention period and owner is "undecided (RFC-0002 D1/D9/D13)"**. It has never
been followed against a deployment. Correlate by vpay's opaque ids (`pi_…`,
`ch_…`, delivery UUIDs, `x-request-id`) and read the row; do not add a payer
identifier to a log line to make an incident easier — no static scanner would
stop you, and that is the gap the runbook names first.

`tracing_subscriber::fmt()`, **`.json()` by default**
(`--log-format json|text`), to **stdout**. `--log-filter` / `RUST_LOG` builds an
`EnvFilter`; an unparseable directive falls back to `info` rather than failing.

On a startup failure `main` prints the full error chain to **stderr** with
`eprintln!("{e:#}")`, "because `tracing` may not be initialised yet when
configuration fails". So a boot failure is on stderr and everything afterwards
is JSON on stdout.

**The error/log contract** (`ApiError::into_response`):

```text
status = err.category().http_status()
body   = { "error": { "type": …, "code": …, "message": err.public_message(), "param"?: … } }
log    = at err.severity(), alert=true when Page, with the full Display + source chain
```

**The full chain goes to the log; only `public_message()` goes to the
merchant.** A storage error's leaf text reaches the log and never the body; an
idempotency key is never echoed past an 8-character hint, in the log only.

## Request correlation

`tower_http`'s `MakeRequestUuid` plus `SetRequestIdLayer` /
`PropagateRequestIdLayer`. An inbound proxy-supplied id is vetted by
`discard_unusable_request_id` — a caller cannot inject an arbitrary
`request_id` into your logs. The id is emitted as a Stripe-compatible
`request-id` response header.

`request_id` is recorded **on the span**, not as a field on each event, so every
error logged while serving a request carries it
(`an_error_logged_while_serving_a_request_carries_the_request_id`).

## Traces and OTLP: off unless a collector is configured

_On vpay `master` since 2026-11-27 (ADR-0039, #426); every build before it had no traces, and this page said so._

Step-6 decision (6) chose `metrics` + `metrics-exporter-prometheus` over the
OpenTelemetry SDK. ADR-0039 reverses that **in part**: `/metrics` is unchanged,
and `vpay-server` in `serve` and `worker` mode **also** exports over OTLP/HTTP
JSON through the `vpay-telemetry` crate, **only when
`OTEL_EXPORTER_OTLP_ENDPOINT` (or a signal's own endpoint) is set**. With none,
nothing is built. One-shot `staff` and `callbacks` commands never export.

- **Metrics:** `meter::Fanout` is the process's one `metrics` recorder:
  Prometheus first, the OpenTelemetry bridge second. The bridge forwards only
  the names of `vpay_core::metrics::ALL` and the label keys of `LABELS`, so a
  label added for the listener does not reach the collector by accident.
- **Spans:** one server span per HTTP request, with **four** fields:
  `http.request.method`, `http.route` (the pattern), `http.response.status_code`
  and `vpay.auth.method`. `path`, `request_id`, events, links and status messages
  never leave; an inbound `traceparent` is never read.
- **Logs:** `INFO`-and-above events of `vpay*` targets, **message of letters
  only**; most of vpay's lines carry ids and are exported as `redacted`. Do not
  read an empty log panel as a quiet system.
- **Configuration is strict.** `VPAY_OTEL_HEADERS_FILE` carries credential
  headers (never `OTEL_EXPORTER_OTLP_HEADERS`), and every `OTEL_*` variable the
  SDK would obey silently (per-signal compression, temporality preference, span
  event and link limits, ...) is refused at start with exit 78.
- **Series cap and instance identity (vpay#428).** At most 4096 distinct metric
  series reach the collector; the rest are dropped and counted in
  `vpay_telemetry_dropped_total{signal="metrics"}` (`/metrics` still has
  everything). `service.instance.id` is `OTEL_RESOURCE_ATTRIBUTES`' value, else
  `HOSTNAME`, else a UUID made at start, so two replicas never share an identity;
  the UUID changes at every restart. `Guard::shutdown(deadline)` flushes the three
  providers in parallel; a `Guard` dropped without it still flushes, blocking
  the thread for at most two seconds.
- **Not built:** spans for worker jobs or rail calls, intent-level state counts,
  and the Helm chart's wiring of the collector address and headers file (you
  set the `OTEL_*` variables and mount the file yourself).
- **Privacy:** `docs/runbooks/privacy-telemetry.md` has a Traces section and the
  personal-data inventory has a `traces` row (nine allowlisted span fields, only
  four on any span today). Retention and owners stay undecided.
- **Dashboards** are Grafana JSON generated by `tools/dashboards/*.py`
  (`just dashboards`; `just dashboards-check` is the drift check). Edit the
  script, never the JSON.
- **Honesty:** the rail panels count calls to the host a rail is configured
  with. A stub host reports like a live rail; `docs/status.md` says which rails
  have been called live. No panel says a rail works. Payment-intent counts by
  state are **not** exported (no index to count by).
- **Never run** (no test or deployment has used one) against a real collector, Grafana or OpenObserve.

Adding a span for a worker job or a rail call is a change to `vpay-telemetry`'s
allowlist (`filter::FIELDS`) and its tests, not a dependency you add in passing.
