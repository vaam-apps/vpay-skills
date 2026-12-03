# The duplicate ADR number — resolved 2026-09-16

Part of the `vpay-conventions` skill: read [SKILL.md](../SKILL.md) first. It continues [adr-index.md](adr-index.md).

## The duplicate ADR number — resolved 2026-09-16

~~**Two files are both numbered `0018`**:
`docs/adr/0018-cross-tenant-admin-reads.md` and
`docs/adr/0018-privacy-controls-and-evidence.md`. They are unrelated
decisions.~~

**Resolved by [#172](https://github.com/vaam-apps/vpay/pull/172), 2026-09-16.**
The second file is now `docs/adr/0020-privacy-controls-and-evidence.md`, and
`docs/adr/` runs ~~`0001`–`0022`~~ ~~`0001`–`0024`~~ ~~`0001`–`0027`~~ ~~`0001`–`0028`~~ ~~`0001`–`0036`~~ `0001`–`0037`
(as of 2026-10-28, vpay `3bcf0763`; 0023 on 2026-09-22, 0024 and 0025 on 2026-09-23, 0026 and 0027
on 2026-09-24, 0028 on 2026-10-09, 0029 on 2026-10-17, 0030 and 0031 on 2026-10-20, 0032 on
2026-10-23, 0034 on 2026-10-26, 0033, 0035, 0036 and 0037 on 2026-10-27 — merge dates, UTC) with **no gap and no duplicate**. `0018` means
_cross-tenant admin reads_ and nothing else.

The section is kept because the **method** below is what a reader needs, and
because a six-week-old checkout still has the duplicate — on such a tree,
`0018` is ambiguous and this paragraph is how you tell which document someone
meant.

ADR-0021's own header records how it was resolved, and the method is worth
copying: the author ran `git ls-tree origin/master docs/adr/` (20 entries for
19 numbers), checked every **open PR's diff** with `gh pr diff --name-only`,
found that PR #172 already renumbers the second `0018` to
`0020-privacy-controls-and-evidence.md`, and took `0021` — "the next number
free of both the tree and every open PR's diff". The header is titled
**"Number checked at branch time, not assumed."**

So: **before you write a new ADR, check the tree _and_ every open PR.**
~~As of 2026-09-16 `0020` is reserved on a branch and not on `master`.~~

**ADR-0022 is the worked example, and the method was vindicated within hours.**
Its author found `0020` still an unused gap in the tree and took `0022` anyway
— monotonic above `0021` — precisely because the plan page
`docs/plans/2026-09-13-flutter-plugin.md:419` calls a future decision
"ADR-0020 shaped" (line 419 when ADR-0022 cited it; the sentence is at line
578 as of vpay `b747e5d5`), and reusing the number would have made that sentence point
at the wrong document.

**Then [#172](https://github.com/vaam-apps/vpay/pull/172) landed** (after
ADR-0022 merged as `9653ee94`, the same day) and claimed `0020` for
`0020-privacy-controls-and-evidence.md` — the document that had been waiting
for it — which also retired the duplicate `0018`. Had ADR-0022 filled the gap,
#172 would have had to renumber twice.

**Current state of `docs/adr/` as of 2026-10-09: `0001`–`0028`, no gap, no
duplicate** (it was ~~`0001`–`0027`~~ on 2026-09-29, ~~`0001`–`0024`~~ on 2026-09-23
and `0001`–`0022` on 2026-09-16). ~~`0028` is the next number free **on `master`**,
and an open vpay PR is expected to take it (the same reservation pattern ADR-0025
to ADR-0027 each recorded)~~ — it was taken by vaam-apps/vpay#271 on 2026-10-09.
`0029` is the next number free **on `master`** at `87166eaf`; open PRs were not
checked here, so check them, as below, before you take it. ADR-0023's own header
records the same check — `ls docs/adr` and every open PR's files — so the
method is now the habit, not the exception. The lesson stands and is now demonstrated rather than asserted:
**a gap in the numbering is a reservation, not an opening.** Check the tree
_and_ every open PR before you take a number.
