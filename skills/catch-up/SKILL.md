---
name: catch-up
description: Trigger this if the user says 'catch up' or 'catch me up' on the current thread, branch, or worktree.
---

# Catch up

Give the user a 15-second briefing on this thread's branch or worktree so they can decide what to do next.

## 1. Gather state

Inspect live git, PR, and sibling-thread state across this worktree and branch:

1. **Git and base branch:**
   - Check the current branch, `worktreePath`, working-tree status, and unpushed commits.
   - Resolve the true base branch from the open PR's `baseRefName`, thread context, or nearest upstream branch for stacked work.
   - Run `git fetch origin` to check whether the base branch moved, merged into the default branch, or was force-pushed since divergence.
   - Check base-branch changes since divergence for conceptual conflicts (changed APIs, invariants, moved or deleted paths, schema or generated-file drift). For design or research threads with no commits, check whether the cited files and assumptions still hold on the current default branch.
2. **Pull request state:**
   - Use T3's `pull_request_read` when available, falling back to `gh pr view` or `gh pr list`.
   - Record the PR link, author, state (open, draft, merged, closed), live CI, mergeability, and unresolved review threads.
   - Check if a teammate's merged or further-along open PR already solves the same problem.
3. **All threads on this worktree or branch:**
   - Use `t3_thread_list` (scoped to this project, `includeSubagents: false`) and `t3_thread_search` to find all threads sharing this `worktreePath`, `branch`, or linked PR, plus siblings in the same T3 thread group.
   - Read relevant sibling threads with `t3_thread_read` to capture commits, rebases, fixes, reviews, and babysitting done across the whole worktree.
   - Note live background activity attached to those threads: active PR watches, running subagents, scheduled tasks, local dev servers, or remote workstations.

## 2. Recommend a direction

Pick one recommendation grounded in the evidence:

- **Continue:** Work is still needed and the current approach still fits.
- **Salvage:** Part of the branch or PR is still needed, or base-branch changes require a smaller rewrite or subset.
- **Superseded:** Another thread on this branch or PR is actively carrying the work forward.
- **Drop:** Clear evidence the work is merged, already fixed on the default branch, or obsolete.

Use **Drop** only when the evidence is clear. For borderline calls, recommend **Continue** or **Salvage** and state the tradeoff.

## 3. Summarize in plain English

Keep the reply scannable in 15 seconds and cite sibling threads with their verbatim T3 `link`:

- **Verdict:** **Continue**, **Salvage**, **Superseded**, or **Drop**, with a one-sentence reason.
- **What this is:** One sentence on the goal and whether it still matters against the live base branch.
- **Where it's at:**
  - Branch, resolved base branch, commit/push/dirty state, and PR link with author, CI, and review state.
  - Rollup of actions across all threads sharing this worktree or branch (and any group siblings), with verbatim thread links.
  - Base-branch drift or conceptual conflicts, plus any live watches, subagents, scheduled tasks, dev servers, or remote workstations.
- **What's left:** 1 to 3 bullets on actual blockers, stale assumptions, or remaining work.
- **Next step:** One concrete recommended action or decision, recommendation first, waiting for user confirmation.
