# verify-citations — a gate, but not one of the eighteen

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [gates.md](gates.md).

## `verify-citations` — a gate, but not one of the eighteen

`just docs-check-citations` → `cargo xtask verify-citations`. ~~The thirteenth
gate.~~ **Renumbered 2026-09-18:** `verify-versions` and
`verify-privacy-inventory` took the thirteenth and fourteenth places, and this
one was never in the list they are in anyway. **Renumbered again 2026-09-20:**
`verify-security-inventory` took the sixteenth place, pushing `verify-docs` — the
report, not a gate — to being the **sixteenth** thing `just verify` prints,
and `verify-citations` to the **seventeenth**. **And again 2026-10-27:**
`verify-mcp-parity` is the seventeenth gate, so `verify-docs` is the eighteenth
thing printed and `verify-citations` the nineteenth. **And again 2026-11-17
(vpay#397):** `verify-adr-numbers` is the eighteenth gate, `verify-docs` the
nineteenth thing printed and `verify-citations` the twentieth, as vpay's
`justfile` header says. It is **not** in `just verify` and **not** in `just ci`,
because it needs the network and an authenticated `gh`. It is deliberately
excluded from `cargo xtask verify-all` too.

It resolves every workflow-run id, pull request and issue that a tracked `*.md`
cites as evidence — `run 33929374661`, `PR #31`, `Issue #11` — against this
repository, and fails on one that does not exist.

**It FAILS when `gh` is missing or unauthenticated.** It does not print
"skipped" and exit 0, because a check that downgrades itself reports success
for a run in which nothing was checked, in a log indistinguishable from a run
in which everything passed.

Run it when you add or edit a document that cites an id. Fix a dead citation
with a struck-through, dated correction — never by substituting an id you have
not checked.
