# Agent Skills

A small collection of reusable agent skills. Each skill is packaged as a
directory containing a `SKILL.md` file and can be installed with Vercel's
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

## Available Skills

| Skill | Purpose |
| --- | --- |
| `adr` | Maintain Architecture Decision Records in `docs/adr/`. |
| `adr-review` | Review Architecture Decision Records in `docs/adr`. |
| `fdr` | Maintain Feature Decision Records in `docs/fdr/`. |

## Repository Layout

The `skills` CLI discovers skills from `skills/<name>/SKILL.md`:

```text
skills/
  adr/
    SKILL.md
  adr-review/
    SKILL.md
  fdr/
    SKILL.md
```

Every `SKILL.md` must include YAML frontmatter with a unique `name` and a
clear `description`:

```markdown
---
name: technical-writing
description: Create, update, review, and audit technical documentation.
---
```

## Local Verification

From this repository, verify discovery with:

```bash
npx skills add . --list
```
