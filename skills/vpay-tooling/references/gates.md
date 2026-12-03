# The eighteen gates

_The gate count (eighteen) and § 18 were read against vpay `c3358352`
(2026-11-17, after vpay#397). The 2026-10-30 note under "The marker
convention" was read against vpay `10f42747` (2026-10-30). Otherwise verified against vpay `67c90ea5` (2026-09-20) — the merge of
[#233](https://github.com/vaam-apps/vpay/pull/233), on top of `0799a8d2`
(2026-09-18, #187), with #197, #200, #204 and #206 beneath that. Version-
sensitive claims carry the date they became true — see
[VERSIONING.md](https://github.com/vaam-apps/vpay-skills/blob/main/VERSIONING.md)._

**Eighteen as of 2026-11-17.** ~~Seventeen.~~ ~~Sixteen.~~ ~~Fifteen.~~ ~~Fourteen.~~ ~~Twelve.~~ It was
twelve until 2026-09-17, when [#201](https://github.com/vaam-apps/vpay/pull/201)
appended `verify-versions`; [#187](https://github.com/vaam-apps/vpay/pull/187)
appended `verify-privacy-inventory` and made it fourteen on 2026-09-18;
[#233](https://github.com/vaam-apps/vpay/pull/233) appends `verify-doc-counts`
and makes it fifteen on 2026-09-20; issue #150 / ADR-0034 appends
`verify-security-inventory` and makes it sixteen on 2026-10-26; and
[#377](https://github.com/vaam-apps/vpay/pull/377) (ADR-0033 D8) appends
`verify-mcp-parity` and makes it seventeen on 2026-10-27. #377 had added it as
the sixteenth on a branch that predated #356, and renumbered itself on merge,
by the rule below. [#397](https://github.com/vaam-apps/vpay/pull/397) (issue
#170) appends `verify-adr-numbers` and makes it eighteen; it merged on
2026-11-17, and its own docs date the gate 2026-11-16, the day it was written.

> **Read the recipe, not the prose — and here is the authority rule caught in
> the act.** Measured on `master` `aeb9e242` (2026-09-18), a full day after
> #201 merged and **before** the merges this page is now verified against: the
> `verify` recipe ran **thirteen** gates and echoed _"the thirteen gates above
> passed"_, while `AGENTS.md` said _"on this commit the gates are twelve"_ and
> listed twelve, `docs/status.md` said _"twelve gates and one advisory report"_
> over a twelve-row table with no `verify-versions` row, and the `justfile`
> header said _"Twelve invariants"_. One change had moved the recipe, the echo,
> `verify_all` and the CI step and left **every prose count in the tree**
> behind it. **Closed by #206 (thirteen) and #187 (fourteen)** — so the tree
> agrees with itself again as of `0799a8d2`, and the window is the lesson, not
> a live defect. `AGENTS.md` predicted it about itself: "it has gone stale at
> nearly every count it has carried".

`just verify` runs eighteen gates and then one report:

```text
verify: verify-no-mocks verify-status verify-errors verify-sdk-parity \
        verify-links verify-npm-scope check-schema verify-serde \
        verify-repositories verify-toolchain verify-ui verify-migrations \
        verify-versions verify-privacy-inventory verify-doc-counts \
        verify-security-inventory verify-mcp-parity verify-adr-numbers \
        verify-docs
```

Sixteen are `cargo xtask` subcommands implemented in `.xtask/src/main.rs`;
`check-schema` and `verify-ui` are shell in the `justfile`. CI's `self-checks`
job runs exactly this list in exactly this order, and that job has no
`changes` gating — **it runs on every push and every pull request**.

The order is chronological by the date each gate landed, deliberately, so that
ordinals written down in other files ("check-schema is the seventh gate") stay
true when a gate is appended. Do not re-sort it by subject. Two gates landing
on the same day from branches that had not seen each other is a **normal**
event here, not a mistake — `verify-npm-scope`/`check-schema` collided that way
on 2026-09-05 and `verify-versions`/`verify-privacy-inventory` did on
2026-09-17. It is resolved the same way both times: both, in the order they
landed, and whichever lands second renumbers itself.

`cargo xtask verify-all` chains the fifteen xtask gates,
`verify-doc-counts` included since 2026-09-20, `verify-security-inventory`
since 2026-10-26 and `verify-mcp-parity` since 2026-10-27. It excludes `verify-citations` (network) and cannot
run `check-schema` or `verify-ui`, which are shell. `just verify` is the real
list; `verify-all` is a convenience.

## Both-directions gates

Five gates fail in **both** directions (2026-09-18; four before
`verify-privacy-inventory`) — `verify-status`, `verify-sdk-parity`,
`verify-serde`, `verify-migrations` and `verify-privacy-inventory`. That is the
property to remember, because the intuitive half is the one that never bites
you:

- **`verify-status`** — a token in code with no declaration fails, _and_ a
  declaration whose token no longer exists fails, _and_ (since 2026-09-16) a
  `<rail>::…` token carried outside that rail's adapter crate fails. **Three**
  directions now, not two — see [§ 2](#2-verify-status) for the measured hole
  the third one closes.
- **`verify-sdk-parity`** — a claim naming a missing test fails, _and_ a method
  either SDK declares with no matrix row fails, _and_ a row whose method is
  gone fails. Two-directional since 2026-09-06; before that, deleting a whole
  row passed.
- **`verify-serde`** — a non-compliant type fails, _and_ an exemption row
  naming a type that now complies, or no longer exists, fails. A stale
  exemption is a decision the code already reversed, described as current.
- **`verify-migrations`** — an edited file fails, _and_ a manifest line whose
  file is gone fails.
- **`verify-privacy-inventory`** — a migrated column no inventory element
  classifies fails, _and_ an inventory copy naming a column no migration
  creates fails. See [§ 14](#14-verify-privacy-inventory).

**`verify-links` is not one of them**, though it is the one people add to this
list from memory: it fails a link that resolves to no tracked path and has no
second direction — nothing fails a tracked file that no link points at, and
nothing could, because most files are not link targets.

And the property has a floor, which [§ 14](#14-verify-privacy-inventory) is the
proof of: **both directions of a derive-then-compare gate read the same derived
set**, so a deriver that answers "nothing" for input it does not understand
makes both directions agree about something neither can see. Two directions
are only as good as the oracle they share.

## What the gates last printed

vpay's own `docs/status.md` carries this table and re-runs it; these are its
figures **as re-run on 2026-09-16**, on `888b00c3` — the last commit before
the table was filled in, which is **not** the merge commit `7a79684e`, so a
number that counts documents or links can legitimately be a few higher on the
merged tree. Re-run the gate rather than quoting this page if a count is
load-bearing for you.

| Gate                  | Last printed (2026-09-16)                             |
| --------------------- | ----------------------------------------------------- |
| `verify-status`       | 1 unimplemented item                                  |
| `verify-errors`       | 20 error types, 17 `#[from]` variants                 |
| `verify-sdk-parity`   | 603 proving tests, 36 dated gaps, 35 methods, 39 rows |
| `verify-links`        | 1 731 links in 375 files                              |
| `check-schema`        | 27 declarations                                       |
| `verify-serde`        | 96 types, 17 exemptions                               |
| `verify-repositories` | 4 implementations, 83 source files outside            |
| `verify-migrations`   | 48 files                                              |

Six of these moved between 2026-09-11 and 2026-09-16 — `verify-errors` 19→20,
`verify-sdk-parity` 550/35/32→603/36/35, `verify-links` 1 600/352→1 731/375,
`check-schema` 26→27, `verify-serde` 90→96, `verify-migrations` 42→48. That
rate is the reason every count on these pages carries a date.

**`docs/status.md` re-ran all fourteen on 2026-09-18**, on #187's merge of
`master` at `bd5c85d1` — the newest full column, and the first that includes
both new gates **green**. It notes it has been re-run "three times in three
days", which is the rate these figures move at:

| Gate                       | 2026-09-16 (`888b00c3`)        | 2026-09-18 (`bd5c85d1`, 14 gates)           |
| -------------------------- | ------------------------------ | ------------------------------------------- |
| `verify-sdk-parity`        | 603 tests, 36 gaps, 35 methods | **662 tests, 37 gaps, 35 methods, 39 rows** |
| `verify-links`             | 1 731 links in 375 files       | **1 741 links in 402 files**                |
| `verify-serde`             | 96 types, 17 exemptions        | **102 types, 17 exemptions**                |
| `verify-repositories`      | 4 impls, 83 files outside      | **4 impls, 84 files outside**               |
| `verify-versions`          | did not exist                  | **21 version references, all 0.1.1**        |
| `verify-privacy-inventory` | did not exist                  | **295 columns / 25 elements / 10 surfaces** |

`verify-status` is still **1**; `verify-migrations` still **48**;
`check-schema` still **27**, under cratestack 0.12.0; `verify-errors` 20 types
/ 17 `#[from]`; `verify-npm-scope` 2 publishable, 1 private; `verify-toolchain`
1.98.0. `verify-ui` prints nothing at all on success — exit 0 is its whole
output, so there is no number to quote and a green run is the only evidence
there is.

`verify-privacy-inventory`'s line breaks down further: **295 columns, 25
elements** of which 16 are personal-data and 17 `necessary`, **10
non-database surfaces** of which 6 are not yet statically enumerable. It read
295 on **every one** of the four merges leading here (303 on 2026-09-16, before
`DROP TABLE` was modelled). `cargo test -p xtask` is **285 passed, 0 ignored**
— 276 from #187's own branch plus #206's nine `version_tests` — of which **26**
are `privacy_inventory_tests`.

~~`verify-versions` is red, and that is the gate working.~~ **Corrected
2026-09-18:** it is **green on this tree, for the first time since it landed**.
It went red on `master` the night #201 added it, on the first release
release-please ever cut; #204 found the cause and restored the two files, #206
gave the refusal its tests. The row is kept in this page's history rather than
erased, because "a gate table with a green row for a red gate is worse than no
table" — and because a gate that catches a real regression on its second day is
the argument for the next one.

`verify-links` is the count to distrust most: 1 731/375 → 1 719/399 → 1 741/402
in three days, and the middle step went **down** across **more** files, which is
what a documentation split does rather than evidence of deletion. Different
branches measured different figures on the same day (#200's tree said 1 711 in 397) and none of them is wrong.

**`verify-status` moved twice in one day and came back.** It printed **2**
partway through 2026-09-15, when RFC-0003 § 5 gave `orange_money` a `refund`
token, and **1** again by 2026-09-16, because the same day's MTN work retired
`NotImplemented("mtn_momo::refund")` by writing the Disbursements `transfer`
call. Same number, different token, different reason.

## 1. `verify-no-mocks`

**Refuses:** any test-only crate reachable from a shipping binary through
non-dev edges of the **resolved** dependency graph.

**Implements:** `cargo xtask verify-no-mocks`, `verify_no_mocks` in
`.xtask/src/main.rs`. It walks `cargo metadata` rather than grepping manifests
— the question "which crates are reachable from a shipping binary" is about the
resolved graph and no amount of manifest grepping answers it.

**How you trip it:** adding `vpay-testkit` (or any mock adapter) as a normal
dependency instead of a `[dev-dependencies]` one, to make a binary easier to
run locally. This is ADR-0006's rule: a stub rail is a **separate process
reached over HTTP via configuration**, never a code path inside the app.

## 2. `verify-status`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 3. `verify-errors`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 4. `verify-sdk-parity`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 5. `verify-links`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 6. `verify-npm-scope`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 7. `check-schema`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 8. `verify-serde`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 9. `verify-repositories`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 10. `verify-toolchain`

See [gates-2-verify-status.md](gates-2-verify-status.md).

## 11. `verify-ui`

See [gates-11-verify-ui.md](gates-11-verify-ui.md).

## 12. `verify-migrations`

See [gates-11-verify-ui.md](gates-11-verify-ui.md).

## 13. `verify-versions`

See [gates-11-verify-ui.md](gates-11-verify-ui.md).

## 14. `verify-privacy-inventory`

See [gates-14-verify-privacy-inventory.md](gates-14-verify-privacy-inventory.md).

## 15. `verify-doc-counts`

See [gates-15-verify-doc-counts.md](gates-15-verify-doc-counts.md).

## The report: `verify-docs`

See [gates-15-verify-doc-counts.md](gates-15-verify-doc-counts.md).

## 16. `verify-security-inventory`

See [gates-15-verify-doc-counts.md](gates-15-verify-doc-counts.md).

## 17. `verify-mcp-parity`

See [gates-15-verify-doc-counts.md](gates-15-verify-doc-counts.md).

## 18. `verify-adr-numbers`

See [gates-15-verify-doc-counts.md](gates-15-verify-doc-counts.md).

## `verify-citations` — a gate, but not one of the eighteen

See [gates-verify-citations-a-gate.md](gates-verify-citations-a-gate.md).
