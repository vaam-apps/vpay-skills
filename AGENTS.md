# AGENTS.md: working in vpay-skills

Agent skills for vpay: one directory per skill under `skills/`. People start at
[README.md](README.md).

## Rules

- A skill is a briefing, not a tour: the rules are in
  [CONTRIBUTING.md](CONTRIBUTING.md). Never describe an unbuilt feature in the
  present tense.
- Date every version-sensitive claim ([VERSIONING.md](VERSIONING.md)).
- Every reference page is linked from its `SKILL.md`, and every skill has an
  entry in `coverage.json`.
- No Markdown page over 2,400 words. Move whole sections of depth into a
  reference page; keep warnings in `SKILL.md`.

## Checks

```bash
node tools/verify-coverage.mjs /path/to/vpay
npx prettier@3 --check "**/*.{md,json,yml}"
node tools/check-page-length.mjs && node tools/context-budget.mjs --strict
```

## Pointers

- [docs/architecture/](docs/architecture/README.md): how the repository and its gate work.
