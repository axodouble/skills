---
name: decision-records
description: "Use whenever a decision, choice, or design direction is made, proposed, weighed, or changed while working on a project — tech stack, architecture, data, protocols, feature behavior, or process. Also use when asked where decisions are recorded or how to audit them. Routes to the adr, fdr, adr-review, and fdr-review skills."
---

# Decision Records

A decision is not made until a future maintainer can read it. Log it before the task continues — the record is part of the work, not an afterthought.

## Route every decision to its record

| What was decided | Skill |
|---|---|
| Architecture or tech: stack, storage, data models, protocols, APIs, security, deployment | `adr` |
| A feature: what it does for users, its design choices, permissions, rationale | `fdr` |
| Audit all architecture records for drift | `adr-review` |
| Audit all feature records against the codebase | `fdr-review` |

Ambiguous call? The axis is reach: a choice that other features or services inherit is architecture (`adr`); a choice only this feature feels is a feature decision (`fdr`).

## Discipline

- Record while the reasoning is in hand — mid-task, unprompted. Write the record, then continue the task.
- First record in a repo seeds the log: create `docs/adr/INDEX.md` or `docs/fdr/INDEX.md`; each record skill carries its TOC header.
- One decision touching both kinds: write each record and cite the counterpart (citations flow FDR → ADR).
- Implementation shows *what* was chosen; only the record carries the *why*.

## Red flags — these mean write the record now

- "This choice is too small to log" — small choices outlive their authors.
- "I'll write it up later" — later arrives without the reasoning.
- "The code and comments already say it" — they can't carry the why.
- "The human should ask if they want it" — the point is nobody has to ask.

## Completion criterion

A decision made here that will still matter in a month ends with: record file on disk, an `INDEX.md` row, following the routed skill's template.
