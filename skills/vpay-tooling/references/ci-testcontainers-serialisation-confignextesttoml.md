# Testcontainers serialisation — .config/nextest.toml

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [ci.md](ci.md).

## Testcontainers serialisation — `.config/nextest.toml`

This is the one real flake in the Rust suite and it was engineered out rather
than retried. Read the file before changing test parallelism.

**The symptom:** `vpay-tests-integration` starts a fresh `postgres:16-alpine`
container per `#[tokio::test]`. Under nextest's default parallelism (one thread
per CPU) 13+ of them race to start and port-map a container at once, which
intermittently fails with testcontainers' own "container port" error. Measured:
the identical test passes 3/3 in isolation at ~1 s each, and fails roughly 1
run in several full-workspace runs. On rootless Docker the same race shows up
as `RootlessKit PortManager.AddPort(): bind: address already in use`.

**The configuration:**

```toml
[test-groups]
postgres-containers = { max-threads = 1 }
```

applied by an override whose filter is
`package(vpay-tests-integration) | package(vpay-tests-conformance) |
package(vpay-db) | package(vpay-server) | package(vpay-testkit)`.

The group is "our tests that ask Docker for a port", **not** "our tests that
use Postgres" — `vpay-tests-conformance` starts a WireMock container per rail
per test and contends for the same random host ports.

**Two rejected alternatives, both with the measurement that rejected them:**

- **`max-threads = 3`** still produced a "container port" failure roughly 1 run
  in 14 across ~30 full-workspace runs. A real improvement over unbounded, but
  not the zero-failures bar this needs. The binding constraint is not the
  host's CPU count but the Docker VM's own allocation, which is what
  testcontainers' port mapping goes through.
- **A shared container in a `once_cell`/`OnceLock` `static`** leaks the
  underlying Docker container forever, because **Rust does not drop statics at
  process exit** — so `ContainerAsync`'s `Drop` never runs. Proven, not
  assumed: 8+ consecutive runs left hundreds of orphaned `postgres:16-alpine`
  containers still `Up`, which drove the Docker VM into memory pressure and
  OOM-killed an unrelated container.

The cost of `max-threads = 1` is wall-clock, not correctness: each test keeps
its own container and its already-correct `Drop` cleanup; only the _starts_ are
serialised.

A `package(...)` naming a package that does not exist is a **hard nextest
config error**, not a no-op, so that filter list cannot silently rot when a
crate is renamed.

`nextest-version = { required = "0.9.59" }` is a bare **minimum**, not a
comparator — a future 0.9.x or 0.10.x is not rejected by it.

## `docs.yml`

`pull_request` on `docs/**`, `README.md`, `AGENTS.md`, `CLAUDE.md`. One job,
`status-is-current` / "status.md matches the code": resolve the channel from
`rust-toolchain.toml`, run `cargo xtask verify-status`. `permissions: contents:
read` — it never comments, labels or pushes.

## `release.yml`

`namespace` (derive the registry namespace) → `build` (a matrix over images ×
platforms, amd64 on `ubuntu-latest` and arm64 on `ubuntu-24.04-arm`, uploading
digests as artifacts) → `merge` (`docker buildx imagetools create` to make the
manifest list, then keyless `cosign` signing via GitHub OIDC) → `publish-chart`
(needs `namespace` and `merge`; tags only — see below).

It groups concurrency by `github.ref` with **`cancel-in-progress: false`** —
deliberately the opposite of `ci.yml`. A half-cancelled `imagetools create`
leaves a tag pointing at whichever manifest list won, so every run there is
allowed to finish.

`backends/Dockerfile` builds the **builder's own host triple**, which is why
`.cargo/config.toml` spells out `+crt-static` for both musl triples: a
static-linking decision that applied on only one of two published
architectures would not be a decision (ADR-0014).

**`publish-chart`, added 2026-09-19 and never run as of this writing**,
packages `deploy/helm/vpay` and pushes it to
`oci://ghcr.io/vaam-apps/charts/vpay`, tagged with `Chart.yaml`'s hand-bumped
`version:` and signed with the same keyless cosign identity as the images.
Full mechanics — the tags-only/no-`edge` decision, the three-way republish
guard, and the install/verify commands — belong to `vpay-ops`, not here:
[`vpay-ops`'s `references/deployment.md`](https://github.com/vaam-apps/vpay-skills/blob/main/skills/vpay-ops/references/deployment.md#publishing-the-chart-to-ghcr--added-2026-09-19-has-never-run).

`just release-dry-run` is the local rehearsal — it builds all three images
for the host arch only, then packages (but does not push or sign) the chart,
then runs `just helm-check`. Packaging is the one step of `publish-chart`
that needs no registry; the already-published guard, the push and the
signature do not run locally.
