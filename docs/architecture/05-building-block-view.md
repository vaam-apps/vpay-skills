# 5. Building block view

| Block            | Path                            | What it does                                                                                           |
| ---------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------ |
| A skill          | `skills/<name>/SKILL.md`        | The briefing. Its frontmatter `name` equals the directory; its `description` decides when it loads     |
| Reference pages  | `skills/<name>/references/*.md` | Depth an agent opens on demand. Each one is linked from its `SKILL.md`                                 |
| The coverage map | `coverage.json`                 | Which vpay paths each skill covers, and the `baseline` commit every stamp must contain                 |
| The parity gate  | `tools/verify-coverage.mjs`     | Checks the map both ways, each skill's frontmatter and stamp, and that every reference page is linked  |
| Page length      | `tools/check-page-length.mjs`   | Fails on a Markdown page over 2,400 words                                                              |
| Agent guide      | `tools/context-budget.mjs`      | Keeps `AGENTS.md` within 400 words                                                                     |
| Workflows        | `.github/workflows/`            | `verify.yml` (the gate, prettier, the page checks), `quality.yml` (org checks), `issue-governance.yml` |

The skills, and when to load each one, are listed in [README.md](../../README.md#the-skills).
`vpay` is the orientation skill and routes to the rest.
