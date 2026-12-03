# 12. Glossary

| Term           | Meaning                                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| Skill          | One directory under `skills/`: a `SKILL.md` briefing and its reference pages, installed with `npx skills add` |
| Reference page | A page under `skills/<name>/references/`, linked from its `SKILL.md` and opened on demand                     |
| Description    | The `description` frontmatter of a `SKILL.md`: the only thing an agent reads before it loads the skill        |
| Stamp          | The line under a skill's title naming the vpay commit and date it was verified against                        |
| Baseline       | `coverage.json`'s `baseline`: the vpay commit every stamp must contain                                        |
| Coverage map   | `coverage.json`: the vpay paths each skill claims to cover                                                    |
| Parity rule    | A feature lands in the code, the docs and the skills, or it has not landed                                    |
| Dated claim    | A version-sensitive sentence that carries the date it became true                                             |
