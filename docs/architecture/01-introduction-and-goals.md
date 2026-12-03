# 1. Introduction and goals

vpay-skills holds the agent skills for [vpay](https://github.com/vaam-apps/vpay),
a payment orchestrator for Cameroon mobile money rails. A skill is a briefing for
an agent that is about to change vpay.

vpay is large and unusually opinionated. It has eighteen machine-enforced gates
(as of 2026-11-17; seventeen from 2026-10-27, sixteen from 2026-10-26, fifteen
from 2026-09-20, fourteen before that, twelve until 2026-09-17), a
documentation tree with three tiers and its own discipline, an adapter port that
rails must be reached through, and one cardinal rule: **never make the system
look more finished than it is.** An agent dropped into that repository without
context does not fail slowly — it fails by writing something plausible, going
green, and moving a status marker it has not earned.

## Quality goals

| Goal        | What it means                                                                                 | Checked by                                        |
| ----------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Actionable  | An agent that read only the skill does the right thing on its first attempt                   | Review ([CONTRIBUTING.md](../../CONTRIBUTING.md)) |
| In parity   | Every `docs/flows/` page of vpay is claimed by a skill, and every claimed path exists in vpay | `tools/verify-coverage.mjs`, daily in CI          |
| Versioned   | Every `SKILL.md` names the vpay commit it was verified against                                | `tools/verify-coverage.mjs`                       |
| Installable | Every `SKILL.md` frontmatter parses as YAML, and its `name` equals its directory              | `tools/verify-coverage.mjs`                       |
| Short       | No Markdown page over 2,400 words, about a 10-minute read                                     | `tools/check-page-length.mjs`                     |

## Stakeholders

- **Agents** at work in vpay, or in a project that talks to vpay.
- **People** evaluating, integrating or operating vpay: they start at the
  human documentation, [vpay-oss.vaam.store](https://vpay-oss.vaam.store).
- **vpay's maintainers**: vpay's `master` is what each skill is verified against.
