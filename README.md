# Agent Skills

Decision-record skills for agentic development: every lasting choice gets
logged where future agents and humans can read it. Each skill is packaged as
a directory containing a `SKILL.md` file and can be installed with Vercel's
`skills` CLI.

## Install

List the available skills:

```bash
npx skills add axodouble/skills --list
```

Install one skill:

```bash
npx skills add axodouble/skills --skill adr
```

Install all skills globally for Codex:

```bash
npx skills add axodouble/skills --skill '*' --agent codex --global
```

Install all skills for every detected agent:

```bash
npx skills add axodouble/skills --all
```

Install all skills together: the two review skills share one evidence
taxonomy (`adr-review/EVIDENCE.md`), and `decision-records` dispatches to all
of them.

## Available Skills

| Skill | Purpose |
| --- | --- |
| `decision-records` | Master skill: fires whenever a decision is made and routes to the right record skill. |
| `adr` | Record architecture and technical decisions in `docs/adr/`. |
| `adr-review` | Audit every ADR against code and docs; proposes fixes. |
| `fdr` | Record features as Feature Decision Records in `docs/fdr/`. |
| `fdr-review` | Audit every FDR against the codebase; proposes fixes. |

## Make the logging always-on

Skill descriptions fire on relevance. To make decision logging *automatic* in
a repository — every decision recorded, not just when someone remembers — add
this block to its `AGENTS.md` / `CLAUDE.md` (or your global agent config):

```markdown
## Decision records (ADR / FDR)

Every decision made while working — tech, architecture, or feature behavior —
gets logged with the `decision-records` skill before the task continues; that
skill routes to `adr`, `fdr`, `adr-review`, and `fdr-review`.
```

Keep the block to one sentence: it rides in every prompt, so it only has to
name the leading word (`decision-records`) — the skill itself carries the
rules.

## Repository Layout

The `skills` CLI discovers skills from `skills/<name>/SKILL.md`:

```text
skills/
  decision-records/
    SKILL.md      # master router: fires on any decision
  adr/
    SKILL.md
  adr-review/
    SKILL.md
    EVIDENCE.md   # evidence taxonomy shared with fdr-review
  fdr/
    SKILL.md
  fdr-review/
    SKILL.md
```

Every `SKILL.md` must include YAML frontmatter with a unique `name` and a
`description` stating *when to use* the skill:

```markdown
---
name: adr
description: Use when any architecture or technical decision is made, proposed, changed, or superseded — recording it, retrieving it, or checking it.
---
```

## Local Verification

From this repository, verify discovery with:

```bash
npx skills add . --list
```
