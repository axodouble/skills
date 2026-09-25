# ADR-001: Pair the decision-record pack with superpowers process skills

**Date:** 2026-09-23
**Author:** jasper
**Status:** Accepted

## Context

Agents working with the superpowers process pack (brainstorming, writing-plans, executing-plans, subagent-driven-development, systematic-debugging, finishing-a-development-branch) run the work but leave its reasoning behind. Baseline scenario testing of this pack before the change showed: records were written but never committed with the work they describe (0 of 8 runs), records were almost never handed to dispatched subagents (roughly 2 of 10), and the review skills fired only when a human asked, so drift after a plan run went unnoticed. The pack was write-only guidance: it never told the agent to read the log before designing, and it never named the process skills it exists to complement.

## Decision

State the pairing explicitly in the skills themselves. The `decision-records` master skill carries the full phase map — each superpowers phase both reads the record log first and writes the decisions it produces — as the single source of truth for the integration; `adr` and `fdr` carry only their own facet (read the log before designing in an area, write the record the moment a choice lands mid-flow, hand records to subagents); the review skills gain a trigger at the points drift is born (end of a plan run, after a large merge); records commit together with the work they describe. The record log is framed as the "agent understanding": the durable *why* that fresh agents and subagents inherit.

## Consequences

- The phase map names superpowers skills but is expressed as generic shapes (brainstorm, plan, execute, brief, debug, finish), so the pack stays useful without superpowers installed.
- `decision-records` grows by roughly 100 words — it is the router and loads on any decision, so the growth was traded against removing the duplicate "implementation shows what" bullet.
- Facet lines in `adr`/`fdr` intentionally re-express the read-then-write rule at the point of direct invocation; the router keeps the canonical phase map, so behavior changes stay one-place edits in the table.
- Records become part of the change set: reviewers see the *why* in the same diff as the code.
