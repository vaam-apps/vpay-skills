# Publishing the chart to GHCR — added 2026-09-19; ran for real on 2026-09-20

Part of the `vpay-ops` skill: read [SKILL.md](../SKILL.md) first. It continues [deployment.md](deployment.md).

## Publishing the chart to GHCR — added 2026-09-19; ran for real on 2026-09-20

~~**Read this whole section as a description of code, not of an event.** … As of
this writing it has never executed: no `v*` tag has triggered it, no chart has
ever been pushed to a registry, nothing has been signed.~~ **Corrected
2026-09-29 (vpay `a33aac61`):** it has executed twice, and the first execution
found three defects. What vpay's own pages (`docs/flows/deployment.md` § 2a and
§ Status, `docs/status/infrastructure.md`'s "Helm chart publishing" row,
`docs/runbooks/release.md` § 8) record:

| Date       | Tag / run                   | Outcome                                                                                                                                                 |
| ---------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-09-20 | `v0.2.2`, run `35491807158` | thirteen jobs green, `publish-chart` red: the chart **was pushed** (as `0.2.1` — see below) and `cosign sign` then died `UNAUTHORIZED: unauthenticated` |
| 2026-09-20 | `v0.3.0`, run `35492982589` | all fourteen jobs green **including `publish-chart`**: packaged, pushed, signed. The first end-to-end success                                           |

`release.yml`'s `publish-chart` job is at lines 416-650 as of `a33aac61`
(~~392-527 as of 2026-09-19~~; the file grew). It pushes this chart to the same
registry the images use, as its own OCI artifact:
`oci://ghcr.io/vaam-apps/charts/vpay`. Helm has needed no separate
chart-repository format since 3.8, so this is a publish path, not new hosting.

**Three defects the first run found, each fixed on its own PR:**

1. **`helm` and `cosign` do not share a credential store.** `helm registry
login` writes `$XDG_CONFIG_HOME/helm/registry/config.json`; cosign reads
   `~/.docker/config.json`. The job now logs in twice (`docker/login-action`
   beside `helm registry login`; vaam-apps/vpay#223). The signature step had
   been what failed.
2. **`Chart.yaml`'s `version:` was hand-bumped, and nobody bumped it.** At
   `v0.2.2` it still read `0.2.1`, so the pushed chart was numbered `0.2.1`
   while `appVersion` said `0.2.2`, and defaulted `images.*.tag` to a release
   it was not named for. ~~**The artifact's tag is `Chart.yaml`'s hand-bumped
   `version:` field**, `version:` is deliberately not release-please's to
   manage.~~ **Since 2026-09-20 (vaam-apps/vpay#225) release-please owns
   `version:`** through an `x-release-please-version` annotation on that line,
   and `publish-chart` asserts **`version == appVersion == the tag`**
   (`version` is `0.5.0` on `a33aac61`, with `appVersion`). The cost, stated
   in `Chart.yaml`: **the chart can no longer be released independently of the
   application** — a chart-only fix waits for the next app release or gets one
   cut for it. Do not name the annotation token in prose anywhere in
   `Chart.yaml`: `verify-versions` scans every line for the literal string and
   a comment that mentions it fails the gate.
3. **The republish guard was wrong about what a hit means.** Push-then-sign is
   not atomic: after the first run pushed and failed to sign, the guard refused
   every re-run because it saw the chart that same run had pushed. It now has
   **four** answers, not three (below).

**Tags only. There is no `edge` chart** — the one place this job does not
mirror what §"Images" above describes for the three images. An OCI chart's
tag is not a label a workflow step can choose independently of
`Chart.yaml`; an `edge` chart would mean either republishing one version
over itself on every push to `master`, or inventing accumulating
pre-release strings that `helm search` would then offer as real releases.
Between releases the chart stays exactly what it has always been — a
directory in a clone, installed with `helm upgrade --install vpay
deploy/helm/vpay`, which is what this page and `just helm-check` have always
exercised. So the job runs only `if: startsWith(github.ref, 'refs/tags/v')`.

**`needs: [namespace, merge]`**, not the per-architecture `build` matrix:
`values.yaml` defaults `images.*.tag` to `.Chart.AppVersion`, so a chart
published before all three images are merged, signed and pushed would
resolve to tags GHCR does not have yet. The chart cannot exist before the
thing it points at.

**The republish guard reads four outcomes, not three.** `helm push` to an
OCI registry overwrites an existing tag with no error and no warning —
measured against a throwaway local `registry:2` (2026-09-19): pushing the
same chart twice returned exit 0 both times. Before pushing, the job runs
`helm show chart oci://ghcr.io/vaam-apps/charts/vpay --version <chart
version>` and reads it:

| `helm show chart`                                      | Reads as                                    | Job does                                                              |
| ------------------------------------------------------ | ------------------------------------------- | --------------------------------------------------------------------- |
| exit 0, and a signature exists for its digest          | published **and signed** — a real collision | fails the release                                                     |
| exit 0, **no signature**                               | a previous run died between push and sign   | **resumes**: skips the push, signs the digest already in the registry |
| non-zero, `not found`                                  | never published                             | packages and pushes                                                   |
| non-zero, anything else (connection refused, TLS, 5xx) | the registry did not answer                 | fails rather than pushing past an unanswered question                 |

~~exit 0 → "already published" → fails, naming the fix: bump `Chart.yaml`'s
`version:`.~~ That was the three-outcome design and it is the one this page
described until 2026-09-29. Resume re-signs the existing digest rather than
re-packaging, because `helm package` is not byte-reproducible: a second package
of identical content hashes differently and the signature would attach to a
copy nobody pulls. **Proven against the real registry:** the "not found → push"
branch (`v0.3.0`) and the "published AND signed" branch (checked against a
signed `0.3.0`, confirmed to report a collision and refuse). **Never fired in a
real run: the resume branch** — `v0.3.0` was a clean first-time publish, so
nothing was stranded.

A missing chart **name** and a missing **version** return the textually
identical `not found` message (measured against the local registry), which is
why the guard greps for that string instead of trying to tell the two apart.

**Signed exactly like the images: keyless cosign, GitHub OIDC, the same
certificate identity** (`release.yml` at that ref). A chart manifest is an
ordinary OCI artifact to cosign, so the same verification shape
`docs/runbooks/release.md` §3 gives for the images works on the chart with
only the reference changed:

```bash
cosign verify \
  --certificate-identity-regexp '^https://github\.com/vaam-apps/vpay/\.github/workflows/release\.yml@refs/tags/v.*$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/vaam-apps/charts/vpay:<version>
```

**What is established, and what is not.** `0.3.0`'s signature exists and
`cosign download signature` finds it. **`cosign verify` has still never been
run** against a chart manifest or against anything else this repository
produced: it was attempted from an authoring machine and could not reach
sigstore's TUF CDN (`tuf-repo-cdn.sigstore.dev`, connection refused, twice).
So the command above is written from Fulcio's documented identity format, not
from a certificate somebody read. And **no cluster has ever installed this
chart**, from a registry or any other way.

**Visibility.** ~~GHCR creates a package **private** on first push; making it
public is a one-time change a human makes in package settings.~~ **Corrected
2026-09-29:** vpay measured on 2026-09-20 that `ghcr.io/vaam-apps/charts/vpay`
answered an anonymous manifest pull with HTTP 200, i.e. the chart package is
**public**, and says this corrects "the standing assumption elsewhere that a
first push leaves a private package". That measurement was of `0.2.1`, which
was deleted from GHCR the same day; no vpay page I found repeats it for
`0.3.0` or later. The three **images** are still unmeasured and the evidence
(an anonymous token request answering `UNAUTHORIZED`) points at not
anonymously pullable.

**What to hand a user who wants to install a released chart:**

```bash
helm show chart  oci://ghcr.io/vaam-apps/charts/vpay --version <version>
helm show values oci://ghcr.io/vaam-apps/charts/vpay --version <version> > my-values.yaml

helm upgrade --install vpay oci://ghcr.io/vaam-apps/charts/vpay \
  --version <version> -f my-values.yaml
```

`<version>` is `Chart.yaml`'s `version:`. ~~It was hand-bumped, was `0.2.1` when
this page was written, and was **not** the `v*` git tag — "say so explicitly if
the person reaches for the tag from a release notification, because it will
not resolve".~~ **Corrected 2026-09-29:** since 2026-09-20 `version:` equals the
release tag without its `v` (`0.5.0` on `a33aac61`; the job refuses a tag it
disagrees with), so `v0.5.0` still will not resolve but `0.5.0` is the right
argument. `charts/vpay:0.2.1` **no longer exists**: the maintainer deleted that
mislabelled, unsigned version from GHCR on 2026-09-20. Which versions after
`0.3.0` were actually published is not recorded in the vpay pages this skill
was checked against; `helm show chart` answers it.
