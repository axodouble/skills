# Agent Skills

Decision-record skills for agentic development: every lasting choice gets
logged where future agents and humans can read it. The pack also carries
`issue-driven-development`, which turns planned work into issues and
milestones on Gitea and Forgejo repos and drives each task through
branch → PR → merge. Each skill is packaged as a directory containing a
`SKILL.md` file and can be installed with Vercel's `skills` CLI.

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
| `issue-driven-development` | Turn planned work into issues and milestones on Gitea/Forgejo, then drive each through branch → PR → merge. |

## Use alongside superpowers

These skills pair with [superpowers](https://github.com/obra/superpowers), a
process pack that carries work from idea to merged branch: brainstorming →
writing-plans → executing (often via subagents) → finishing. Superpowers
governs *how the work is done*; this pack preserves *why the codebase ends up
shaped the way it is*, so every fresh agent and dispatched subagent inherits
the reasoning instead of re-deciding it.

- Each superpowers phase reads the record log before designing and writes the
  decisions it makes — the `decision-records` skill carries the phase map.
- Subagent briefs ride with the relevant ADRs/FDRs: the *why*, not only the
  *what*.
- Records commit together with the work they describe; the review skills audit
  at the points drift is born (end of a plan run, after a large merge).

The phase map names superpowers skills but applies to any agent workflow with
the same shapes: brainstorm, plan, execute, finish.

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

## Make the issue workflow always-on

`issue-driven-development` is opt-in per repository: it only runs when the
skill is vendored under the repo's `.agent/skills/` directory *and* an
issue-capable MCP server (Gitea or Forgejo) is connected. To make it fire on
every task rather than when someone remembers, add this block to the repo's
`AGENTS.md` / `CLAUDE.md`:

```markdown
## Issue-driven development

Every non-trivial task follows the `issue-driven-development` skill: planned
work becomes issues and milestones (confirmed once per batch), and each issue
is worked on a branch and merged through a PR that closes it.
```

Without an issue MCP the skill notifies once and falls back to the plain git
flow; without the vendored skill in `.agent/skills/` it stays silent.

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
  issue-driven-development/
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
