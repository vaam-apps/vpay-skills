# 8. Cross-cutting concepts

## Versioning — read this before you trust a skill

> **A skill is true of _a_ vpay, not of vpay.** A feature that exists on
> `master` may be absent from the tree you are editing.

Every `SKILL.md` is stamped, under its title, with the vpay commit it was
verified against:

> **Verified against vpay `f063ee96` (2026-09-15).**

That stamp is machine-enforced — the gate refuses a skill that carries none, or
one whose stamp disagrees with `coverage.json`'s `baseline`. And
`verify-coverage` reports how far the checkout you point it at has drifted:

```text
baseline: these skills were verified against vpay f063ee96 (2026-09-16);
this checkout is 9a3d5732 (2026-09-14) — 0 commit(s) newer,
2 commit(s) it does not have.
```

Run against an older vpay, the gate legitimately fails on paths that do not
exist there yet. That is not a bug; it is the tool telling you these skills are
newer than that tree.

Inside the prose, the mechanism is **dated claims** — "one shipping binary since
2026-09-07 (issue #77); it was two before that". vpay has had release tags
since 2026-09-17 (`v0.1.1` through `v0.5.0` as of 2026-09-23), but skills are
verified against `master` between them, so a commit and a date are still the
precise version identity. See [VERSIONING.md](../../VERSIONING.md). _(This said
"vpay has no release tags and its workspace version has never moved off
`0.1.0`" until 2026-09-23, and had been wrong since 2026-09-17.)_

Full policy, release naming, and how to write a version-sensitive claim:
[VERSIONING.md](../../VERSIONING.md). What changed between releases, including any
claim that **stopped** being true: [CHANGELOG.md](../../CHANGELOG.md).

## The briefing test

A skill is judged on whether an agent that read it does the right thing, not on
whether it is complete. The rules that follow from it, and the four `SKILL.md`
pages kept long for their warnings, are in
[CONTRIBUTING.md](../../CONTRIBUTING.md).

## Page length

No Markdown page here is over 2,400 words. A long `SKILL.md` keeps its warnings
and negative claims, and moves whole sections of depth into reference pages it
links. A one-line pointer stays where each section was.
