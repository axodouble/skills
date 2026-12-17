---
name: issue-driven-development
description: "Use for all non-trivial work on Gitea or Forgejo repos where this skill is vendored under the repo's `.agent/skills/` directory and an issue-capable MCP server is present: turn planned work into issues and milestones, then drive each task through branch → PR → merge so the tracker alone can reconstruct the application's shape. Fires on features, fixes, refactors, and migrations — anything beyond a one-line change. Without an issue MCP, notify once and run the plain git flow instead."
---

# Issue-Driven Development (idd)

The remote tracker is the application's memory. Code shows *what was built*; issues, milestones, and merged PRs show *what the system is becoming* — and a fresh agent can reconstruct that view from the remote alone, without asking anyone. This skill makes every non-trivial task land there: planned, created, worked, merged, and closed in a way that keeps the tracker true.

## Preconditions — check once per session

Verify in order before using this workflow:

1. **Issue MCP present.** An MCP server exposing issue, milestone, pull-request, and merge tools. Gitea and Forgejo APIs are compatible, so treat tool names as whatever the server actually exposes — list its tools rather than assuming a fixed API.
2. **Repo opted in.** This skill lives under the current repository's `.agent/skills/` directory. That placement *is* the repo saying "run me issue-driven." If the skill is loaded but not vendored in this repo (e.g., installed globally into someone else's project), do nothing — this workflow is not for that repo, and saying so would just be noise.
3. **Creation works.** Do not pre-verify by creating throwaway issues — that pollutes the real tracker. Attempt the first real creation, and if it fails, degrade as described under *Failure and degradation*.

If precondition 1 fails: tell the user once that no issue tracker is connected, then run the plain git flow (branch → PR → merge, or direct commit) without issues or milestones for the rest of the session. Do not ask again, and do not retry the MCP lookup every task.

## Trivial vs real work

The threshold is explicit, so it isn't relitigated per task:

- **Trivial** = a single self-contained change with no design decision, completable in one commit: a typo, a one-line fix, a config tweak, a doc correction. Commit it directly to the standard branch. If the push is rejected by branch protection, fall back to the full branch → PR flow without an issue, and mention the fallback to the user.
- **Real work** = anything planned, multi-step, spanning sessions, involving a design choice, or touching more than one concern. Real work gets issues. When in doubt, it's real work — a redundant issue is cheap; an untracked architectural change is not.

## Planning: one batch confirmation

When a chunk of work is planned — from a superpowers `writing-plans` run, a feature request, or a refactor — draft the issue set and any milestone proposals, then present them to the user **once**: titles, which milestone each belongs to, and the suggested order. Get approval for the list, then create everything without re-asking. One confirmation per batch; do not confirm again within an approved batch, and do not add new issues to a batch without a fresh confirmation.

This is the one place the workflow asks permission, because issue creation writes to a shared remote and is awkward to undo. Everything after approval is autonomous.

## Issue shape

Each issue body follows the same template, so the tracker reads as one coherent document:

```markdown
## Context
Why this work exists. Cite the plan, the user's ask, or the driving decision.

## Acceptance criteria
- [ ] verifiable outcome
- [ ] verifiable outcome

## Out of scope
What this issue deliberately does not do.

## Linked records
ADR/FDR files this touches or supersedes, if any.
```

- Title: imperative and specific ("Add CSV export to the reports page"), never vague ("Improve export").
- Milestone: assign when the issue belongs to a coherent group (see below).
- Labels: use the repo's existing labels if it has any; don't invent a taxonomy the maintainers never adopted.
- Cross-references: if work on the issue produces or consumes a decision, cite the ADR/FDR in the issue and the issue number in the record — the tracker and the record log cite each other. Route the decision itself through the `decision-records` skill; idd tracks *work*, records capture *why*.

## Milestones

A milestone is a view of the application at a point in its evolution: one per epic, feature, or architectural phase — "Reporting MVP", "Auth migration", "v2 API". Propose milestones during the batch confirmation, not silently afterward.

- Create a milestone when two or more approved issues share a coherent destination.
- For future-architecture work, multiple milestones are correct — each one a stage an agent could pick up cold.
- One-off real-work issues that share no destination go unassigned; don't force a "misc" bucket.
- Milestone description: one or two sentences stating what the system can do when the milestone is complete. This is what makes the tracker reconstructable — read the milestones and you know where the app is going.

## The per-issue loop

For each approved issue, in order:

1. **Resolve the standard branch.** Read the remote's default branch (via MCP repo info or `git remote show origin`). If detection fails or is ambiguous, ask the user once and remember the answer for the session. Never guess between `main` and `master` silently.
2. **Branch off it:** `type/issue-N-slug` — e.g. `feat/12-add-csv-export`, `fix/31-login-timeout`. Types: `feat`, `fix`, `refactor`, `docs`, `chore`. No issue (trivial fallback or tracker down): `type/slug` without the number.
3. **Do the work.** Commit as usual; the PR carries the tracker link, so commits don't need issue numbers unless the repo's history already does that.
4. **Open a pull request** targeting the standard branch. The PR body states what changed and why, links the linked records, and ends with the close keyword: `Closes #N`. Gitea and Forgejo both honor this and auto-close the issue on merge.
5. **Merge when green.** If checks pass, merge without asking — on a repo where agents do the work, the PR is an audit trail, not a review gate. Stop and surface to the user only when: checks fail, branch protection blocks the merge, or the diff does something the plan didn't authorize. Never force-merge past a red check; a green-but-unreviewed merge is the whole point of the gate.
6. **Reconcile after merge.** Confirm the issue actually closed (the close keyword occasionally needs a manual nudge depending on server config); if not, close it via MCP and comment the merge commit or PR link. Then update the milestone: close it when its last issue is done, or adjust its description/due state if scope shifted during the work. A milestone that lies is worse than none.
7. **Comment the trail.** When work starts or hits a blocker worth recording, comment on the issue — briefly. The goal is that a reader six months out can follow issue → branch → PR → merge without interviewing anyone.

## Failure and degradation

- **Issue creation fails mid-batch:** notify the user, keep the approved list in the conversation, and continue with the branch → PR flow. Note in the PR body that the tracker was unavailable. Never create filler issues to work around a broken server.
- **PR or merge tool missing:** push the branch and give the user the compare URL; do the rest manually and say so.
- **MCP auth or repo mismatch:** stop and ask — pushing to the wrong remote is unrecoverable in a way that a missing issue is not.

## Completion criterion

A batch is done when: the approved issues and milestones exist on the remote; every issue has a branch, a PR that closed it, and a merged result; every milestone reflects reality; and a reader of the remote alone could describe what the application now does and what it's working toward.