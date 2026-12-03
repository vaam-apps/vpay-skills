# 3. Context and scope

The skills are installed into other projects, checked against vpay, and named by
the human documentation.

```mermaid
flowchart LR
  agent["Coding agent<br/>[Person or bot]<br/>Changes vpay or integrates with it"]
  skills["vpay-skills<br/>[Software system: Markdown]<br/>Briefings, one directory per skill"]
  vpay["vpay<br/>[Software system: GitHub repository]<br/>The gateway and its docs/"]
  docs["vpay-docs<br/>[Software system: VitePress site]<br/>Human documentation, pinned to a vpay release tag"]
  installer["npx skills add<br/>[External tool]<br/>Fetches one skill directory"]
  agent -->|Loads a skill| installer
  installer -->|Fetches skills/name/| skills
  skills -->|verify-coverage reads docs/ and git history| vpay
  docs -->|verify-parity checks every skill is referenced| skills
```

## For people rather than agents

These skills brief an agent that is already at work. A **person** evaluating,
integrating or operating vpay should start with the human documentation at
**[vpay-oss.vaam.store](https://vpay-oss.vaam.store)**
([vaam-apps/vpay-docs](https://github.com/vaam-apps/vpay-docs)). It is pinned
to a vpay **release tag**, not to a commit, and every page there names the
skills here that cover the same ground, with their install commands.

That link runs in both directions, and it is checked. vpay-docs'
`verify-parity` fails when a page names a skill that does not exist here, and
when a skill here is referenced by no page there. Its `release-parity` workflow
checks this repository's `main`, so **a new skill surfaces there as a gap at
the next vpay release**. Nothing here fails because of it, and nothing blocks.
