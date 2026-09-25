# ADR-002: Attribute every decision record to an author

**Date:** 2026-09-25
**Author:** jasper
**Status:** Accepted

## Context

Record templates carry a date and a status but no person. A single-author project can fall back on git blame for "who decided this?"; a multi-user project can only answer "who owns this decision, and who last verified it?" by digging through history. Agents worsen the gap: an agent often types the record for a human, so a naive author field drifts to the agent's name or a container's git bot user — and "author" is itself ambiguous between decider, creator, and last editor, since FDRs are rewritten by many hands as the feature evolves.

## Decision

Both templates gain **Author** in the date/status block. The author is the human accountable for the decision, never the agent typing it: read the name from `git config user.name`, ask the human once per session when it is unset or bot-like; set it once at creation, never edit it. ADR: author = the decider; later status changes are attributed by git history and the superseding ADR's own author. FDR: Author stays the creator, and "who verified it lately" moves to **Last reviewed**, bumped with date and reviewer on every update. Both INDEX TOCs gain an Author column. New records only; nothing is backfilled.

## Consequences

- Attribution outlives the typewriter: the name is the accountable human whoever held the pen.
- Names follow each contributor's `git config user.name`, staying consistent with commits; per-machine drift is possible and harmless.
- An FDR's Author goes stale by design — current ownership reads from Last reviewed and git blame.
- Scanning the TOC shows who decided what without opening a record.
- Logs are mixed: records predating the change carry no Author; readers treat its absence as predating attribution, not as an error.
