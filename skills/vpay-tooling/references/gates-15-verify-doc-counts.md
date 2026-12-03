# 15. verify-doc-counts

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [gates.md](gates.md).

## 15. `verify-doc-counts`

_The fifteenth gate, 2026-09-20
([#233](https://github.com/vaam-apps/vpay/pull/233)). Found from a
documentation survey the same day that turned up **35** checkably-false claims
in the live docs — **13** of them a number that had drifted since somebody
last measured it, and **none** of them a claim any other gate reads. It is the
only gate here that changed a number it is itself responsible for checking:
adding it to the `verify` recipe is what made the recipe's own tally fifteen,
and `docs/status.md`'s gate-count sentence is the marker this gate was built
to protect._

**Refuses:** any `<!-- count:KIND ARG… -->` marker whose measured value
disagrees with the number cited immediately before it on the same line; an
unknown `KIND`; a `KIND` given the wrong number of arguments; a marker whose
path or directory no longer exists; a marker guarding no digits (a count
spelled out as a word cannot be checked); an unterminated `<!-- count:` with
no `-->` on the same line; and — the case that matters most — **finding no
marker at all** in any of the tracked `*.md` files this gate reads, because a
gate wired into `just verify` and protecting nothing is the exact
documentation failure it exists to prevent, committed by the gate itself.

**Implements:** `cargo xtask verify-doc-counts`, `verify_doc_counts` in
`.xtask/src/main.rs`.

### The marker convention

A number a document wants machine-checked carries an HTML comment,
**on the same line as the digits**, immediately after them:

```markdown
**27 cases** <!-- count:tokio-tests backends/tests/integration/tests/staff_sign_in.rs -->
```

_(The example's file, `staff_sign_in.rs`, was deleted on 2026-10-27 by
vaam-apps/vpay#383. The syntax is unchanged; a marker pointing at a deleted
file is what this gate refuses. **Corrected 2026-10-30:** vaam-apps/vpay#390
(VPA-3) restored the file. The `27` is still only an illustration: the same
example in `.xtask/src/main.rs`'s doc comment is not a live marker (the gate
reads `*.md`), and the restored suite has **28** `#[tokio::test]` lines at
`10f42747` (a grep, not the gate's measurer) — count it, do not copy the
number.)_

Same-line placement is load-bearing and it is safe here because
`.prettierrc.json` sets `proseWrap: "preserve"` — prettier never reflows prose
in this repository, so a formatter cannot split a marker from the number it
guards. The gate reads the **last run of ASCII digits before the marker** on
that line, so `**27**`, `` `27` `` and `(27)` all read as 27 — but a marker
parked at the end of a line that happens to end in a date
(`re-measured 2026-09-20 <!-- … -->`) would guard `20`. Put the marker
immediately after the number, not at the end of the sentence.

**Six measurers, a closed vocabulary — adding a marker with an unlisted `KIND`
is a hard failure, not a skip:**

| `KIND`              | Arguments                      | Measures                                                        |
| ------------------- | ------------------------------ | --------------------------------------------------------------- |
| `tokio-tests`       | a path to a Rust test file     | lines starting `#[tokio::test]`                                 |
| `files-with-suffix` | a directory, a filename suffix | files directly in that directory ending in the suffix           |
| `env-vars`          | a path to a configuration file | distinct `${UPPER_SNAKE_CASE}` references, outside `#` comments |
| `pub-async-fn`      | a path to a Rust source file   | occurrences of the literal text `pub async fn`                  |
| `dir-entries`       | a directory                    | direct subdirectories                                           |
| `verify-gates`      | none                           | the `verify:` recipe's dependency count, minus `verify-docs`    |

`verify-gates` is the self-referential one: it greps the `justfile`'s
`verify:` line rather than any list kept beside it, and subtracts
`verify-docs` exactly the way the recipe's own closing `@echo` does — so
`docs/status.md`'s "the gate tally" sentence in **vpay itself** (not this
skills repository, which `verify-doc-counts` never reads) carries
`count:verify-gates` and must read eighteen (seventeen until vpay#397 on
2026-11-17, sixteen until 2026-10-27). #397 moved `AGENTS.md`, `CLAUDE.md`,
`docs/status.md` and `docs/status/gates.md` with it.

**Frozen archives are skipped entirely, by directory name:** `docs/plans/`
and `docs/status/verification/` — dated records where a number that was true
the day it was written stays correct — plus `.claude/worktrees/` (nested
checkouts). A marker inside one of those is never read, so do not add one
there expecting it to be enforced.

**What it deliberately does not check:** a count spelled out as a word
("fourteen gates") is invisible to it — a document that wants a count
protected has to switch to digits; the `justfile`'s own closing `@echo`
string, which is prose in a file this gate does not scan (`*.md` only); and
any `#anchor`-style claim that is not a bare number.

**To add a new machine-checked count to a vpay document:** write the number in
digits, immediately follow it on the same line with
`<!-- count:KIND ARG… -->` using one of the six kinds above, and run
`cargo xtask verify-doc-counts` (or `just verify-doc-counts`) before
committing — it prints the shell command (`grep`, `ls`, `find`, …) that
reproduces the measurement, so you can sanity-check it by hand. If the count
you need does not fit any of the six kinds, it is not something this gate can
protect yet — do not invent a seventh kind by hand-waving the syntax; a
measurer has to be added to `measure_count` in vpay's `.xtask/src/main.rs`
first.

**How you trip it:** editing something that changes a count (adding a gate,
adding a migration, adding an env var) without re-running the marker's own
measurement — the exact drift this gate exists to catch; or writing a new
marker with the wrong arity, an unreadable path, or no digits before it on the
line.

## The report: `verify-docs`

`cargo xtask verify-docs` runs last in `just verify` and **exits 0 whatever it
finds**. It reports doc-comment lines against code lines per crate, every
production function of 80 lines or more, every ` ```ignore ` doctest fence and
every `#[allow]`/`#[expect]` in production code.

It is a report and not a gate on purpose (Step 7 decision 4; ADR-0016 standard
6 keeps it that way): **the cheapest way to pass a doc-ratio gate is to delete
the `# Errors` and `# Panics` sections** that ADR-0011 and rustdoc depend on. A
number that is read is worth more here than a number that is enforced.

It is last so the report a human reads is the final thing on the terminal. The
`verify: ok` line the recipe prints afterwards means the eighteen gates passed
and says nothing about the numbers `verify-docs` printed.

## 16. `verify-security-inventory`

_The sixteenth gate, 2026-10-26 (issue #150, ADR-0034). The security
counterpart of `verify-privacy-inventory`: it keeps
`schemas/security-inventory.yaml` honest against the tree._

**Refuses:** an unknown key anywhere in the inventory (`deny_unknown_fields`
is on every struct, so a misspelt `tables:` is a hard error); a service path,
named crate, implementation path, evidence path, runbook, ADR, threat model,
Dockerfile stage, workflow or package manifest that does not exist; a table a
migration does not create **or** a live table no state store names (both
directions); a `config_keys` entry outside the closed set of `vpay-config`
paths (so `rails.mtn_momo.api_key` and `webhooks.signing_secret` are refused);
a cited test name no Rust source declares; a control status outside
`implemented`/`partial`/`gap`; a `gap` control with no `related_gap`; a gap
with no tracker or two trackers; and an issue number that no document under
`docs/` cites (an offline liveness proxy — it does not call GitHub).

**Implements:** `cargo xtask verify-security-inventory`,
`verify_security_inventory` in `.xtask/src/main.rs`, with eleven mutation
tests in `test_security_inventory`.

**How you trip it:** add a migration table without adding it to a state store;
rename a cited test; write a plausible-looking config path that `vpay-config`
does not declare; or mark a control `implemented` while its evidence path is
only aspirational.

## 17. `verify-mcp-parity`

_The seventeenth gate, 2026-10-27 (vaam-apps/vpay#377, ADR-0033 D8). It makes
the merchant MCP endpoint's parity with `/v1` a gate rather than a promise._

**Refuses:** a route in `V1_ROUTES` (`backends/crates/vpay-api/src/v1/mod.rs`)
with no row in `docs/api/mcp-parity.md`, or two rows for one route; a row
naming a route `V1_ROUTES` does not mount; a row whose answer is
`` tool `name` `` for a tool `schemas/vpay.cstack` does not declare with
`@mcp(tool: …)`; a gap that is not `gap YYYY-MM-DD: reason`, or an exclusion
with no reason; and a declared tool that no row names. Both directions.

**Does not check:** that a tool behaves like its route. That is
`backends/tests/integration/tests/mcp_merchant.rs`, against a real Postgres.

**Implements:** `cargo xtask verify-mcp-parity`, `verify_mcp_parity` in
`.xtask/src/main.rs`, with three unit tests in `mcp_parity_tests`. CI's
`self-checks` job runs it through `just verify-mcp-parity`. That step was
missing from the job on the PR's first pushes, and was added before merge.
Printed on 2026-10-27: "37 /v1 route(s), each with one row in
docs/api/mcp-parity.md: 9 served by a tool, 28 dated gap(s), 0 excluded; all 9
declared tool(s) named".

**How you trip it:** add a `/v1` route without a parity row, the usual way;
add an `@mcp(tool)` procedure without naming it in the table; or write a gap
without a date. **A gotcha seen 2026-10-27:** with two vpay worktrees sharing
one `CARGO_TARGET_DIR`, `cargo xtask verify-mcp-parity` can run the other
worktree's stale xtask binary and answer `xtask: unknown command`. Touch
`.xtask/src/main.rs` or use separate target dirs.

## 18. `verify-adr-numbers`

_The eighteenth gate, merged 2026-11-17 (vaam-apps/vpay#397, issue #170; dated
2026-11-16 in vpay's own docs). Read at `c3358352`._

**Refuses:** a file in `docs/adr/` whose name is not `NNNN-slug.md` — four
ASCII digits, a hyphen, a slug of lowercase ASCII letters, digits and
hyphens, `.md`; two files sharing a leading `NNNN` (the error names **every**
colliding file); and an empty `docs/adr/`. **Gaps are allowed** — a withdrawn
number need not be reused.

**Implements:** `cargo xtask verify-adr-numbers`, `verify_adr_numbers` in
`.xtask/src/main.rs`, with four unit tests in `adr_numbers_tests` (valid
names with gaps, a duplicate, a malformed name, an empty directory). CI's
`self-checks` job runs it as its own step through `just verify-adr-numbers`.

**How you trip it:** two branches each writing "the next ADR" with the same
number — the ADR-0018 collision issue #170 was filed about — or a file named
`0038_Foo.md`. Whichever lands second renumbers, exactly as gates do above.
It checks names only, and **every** regular file in `docs/adr/` is held to the
pattern — so a `README.md` or an index file dropped into that directory fails
it (there is none at `c3358352`). It does not read an ADR or its status.
