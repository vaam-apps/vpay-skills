# 6. Runtime view

## The parity rule

> **Every feature lands in three places or it has not landed: the code, the
> docs, and the skills.**

vpay's own rule is that a status page which lags is worse than none, because
people trust it. A skill that lags is worse still, because an agent does not
merely trust it — it acts on it, at machine speed, across every session that
loads it.

So this repository ships a gate, and it fails in **both** directions:

```bash
node tools/verify-coverage.mjs /path/to/vpay
```

- **docs → skills.** A page in `docs/flows/` that no skill claims fails the
  gate. That is the half that catches a feature shipping with no briefing.
- **skills → docs.** A path claimed in `coverage.json` that no longer exists in
  vpay fails the gate. That is the half that catches a skill still describing
  something that moved or was deleted.

A one-directional gate rots in the direction nobody looks. vpay learned this
with `verify-status`, which gained its second direction on 2026-09-03 and has
been the model for every gate since.

`coverage.json` is the map. An entry earns its place by prose that actually
covers the path — the gate checks the claim exists, and a reviewer checks it is
true.

CI runs the gate against vpay's `master` daily and on every push, so a vpay
merge that outruns this repository shows up here as a red build rather than as a
confidently wrong agent three weeks later.

## The gate, in order

```mermaid
sequenceDiagram
  participant CI as verify.yml
  participant G as verify-coverage.mjs
  participant V as vpay master (full history)
  CI->>V: check out vpay, fetch-depth 0
  CI->>G: node tools/verify-coverage.mjs vpay
  G->>G: each SKILL.md: frontmatter, stamp, linked references
  G->>V: does each claimed path exist?
  G->>V: is each stamp a descendant of the baseline?
  G->>V: is each docs/flows page claimed?
  G-->>CI: exit 0, or exit 1 naming each gap and the file that closes it
```

```mermaid
stateDiagram-v2
  [*] --> InParity
  InParity --> Gap: vpay adds a docs/flows page no skill claims
  InParity --> Gap: vpay moves or deletes a claimed path
  Gap --> InParity: a skill covers the page, or the claim and its prose move
  Gap --> Gap: refused: a stamp older than the baseline
```
