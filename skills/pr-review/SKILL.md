---
name: pr-review
description: Review GitHub pull requests, including drafts, with multiple analytical passes, confidence-scored inline findings, and follow-up reviews on comments and fixes until the reviewer approves. Checks out the PR branch directly in the current repository without using git worktrees.
disable-model-invocation: true
---

# Review PR & Code Quality

Own the review from the first pass through approval. Review follow-up comments and fixes, submit approval once the current revision meets the review standard, then stop watching and settle the thread.

The review leverages direct branch checkout in the repository (without using git worktrees), parallel analytical perspectives followed by independent verification and confidence scoring, filtering out pedantic nitpicks and false positives, and submitting verified actionable findings as **inline comments directly on the code diff** via GitHub's Review API.

---

## The Approval Standard & Review Philosophy

- **Continuous Improvement Over Perfection:** Approve a change when it definitely improves overall code health, even if it isn't perfect. Don't block a change because it isn't exactly how you would have written it. If it improves the codebase and follows project conventions, approve it.
- **Lead With What Matters:** Order findings by leverage: correctness and security first, then structural regressions and missed simplifications, then everything else. If you have one structural problem and ten nits, the structural problem *is* the review.
- **Propose the Move, Not Just the Problem:** When flagging an architectural or structural problem, propose a concrete named restructuring or replacement code block rather than just stating "this is complex."
- **Honesty & Anti-Sycophancy:** Do not rubber-stamp ("LGTM" without review). Do not soften real issues. Quantify problems where possible (e.g., "This N+1 query adds ~50ms per item in the list"). Push back on problematic approaches directly while maintaining focus on the code, not the author.

---

## Environment & Prerequisites

- **Branch Checkout Requirement**: Always check out the PR branch directly in the current repository before performing the review (`gh pr checkout <pr_number_or_url>`).
- **Strict No-Worktrees Policy**: Never create or use `git worktree` (e.g., `git worktree add`). All file inspection, code analysis, git history checks, repository instruction discovery, and local test executions must run directly on the checked-out branch in the active workspace repository.
- **GitHub Tooling**: Prefer the harness's PR operations for inspection, review submission, and monitoring where available. Use `gh` for direct checkout and as a fallback for unsupported operations. The CLI examples below show the GitHub fallback.
- **Git Inspection**: Use local `git` commands for deep history and invariant analysis (`git log -S`, `git blame -L`, `git log -p -n 5 <file>`).

---

## Execution Modes & Subagent Parallelism

This skill is agent-agnostic and supports two execution models depending on the harness capabilities:

### 1. Subagent / Multi-Agent Harness (Antigravity, Gemini CLI, Claude Code, OpenAI Codex)
- **T3 Code Delegation Preference:** When T3 Code's `delegate_task` tool is available in the session, prefer `delegate_task` (`mode: "async"`) over native subagent tools (`invoke_subagent`, `Agent`, `spawn_agent`) so T3 tracks child runs and wakes the parent turn automatically.
- **Same-Provider Policy:** Always dispatch every subagent and `delegate_task` using the **same provider as the current session** (when using `delegate_task`, omit `target` to inherit the session provider/model, or set `target.providerInstanceId` to `inheritedProviderInstanceId` from `orchestrator_capabilities`). Never switch to a different provider (e.g., Codex/OpenAI, Claude, OpenCode, or another provider instance) unless the user explicitly requests it.
- **Pre-Flight & Branch Checkout:** Check out the PR branch directly into the working directory (do not use worktrees). Run fast/lightweight models **within the current session's provider** (or the inherited session model) for pre-flight eligibility checks, repo instruction discovery, and initial diff summary.
- **Autonomous File Triage:** Before subagents are dispatched, classify all changed files using Step 5. Decide which files warrant review without asking the user to review or skip them. Pass the resulting exclusions and reasons to all analytical review subagents.
- **Parallel Multi-Perspective Review:** Dispatch parallel subagents across the analytical review lenses using standard/capable models **within the current session's provider** (preferring the inherited session model), explicitly instructing them on the agent-selected exclusions. Subagents inherit the workspace and inspect the checked-out repository directly without creating separate worktrees. Each subagent focuses deeply on its assigned dimension.
- **Parallel Independent Verification:** Dispatch parallel verification subagents to evaluate and confidence-score candidate issues before aggregating findings into inline comments.

```
                  ┌───────────────────────────────┐
                  │ Pre-Flight & Branch Checkout  │
                  │   (Direct checkout, no WT)    │
                  └───────────────┬───────────────┘
                                  │
                  ┌───────────────┴───────────────┐
                  │ Repo Guidelines & Diff Context│
                  └───────────────┬───────────────┘
                                  │
                  ┌───────────────┴───────────────┐
                  │ Autonomous File Triage        │
                  │ (All files, any delta size)   │
                  │ Agent decides review or skip │
                  └───────────────┬───────────────┘
                                  │ (Provide exclusions)
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│ Subagent Lens A │      │ Subagent Lens B │      │ Subagent Lens C │
│  (Correctness)  │      │ (Architecture)  │      │   (Security)    │
│ [Skip Excluded] │      │ [Skip Excluded] │      │ [Skip Excluded] │
└────────┬────────┘      └────────┬────────┘      └────────┬────────┘
         │                        │                        │
         └────────────────────────┼────────────────────────┘
                                  ▼
                  ┌───────────────────────────────┐
                  │ Parallel Confidence Scoring   │
                  │     & Verification (>= 80)    │
                  └───────────────┬───────────────┘
                                  ▼
                  ┌───────────────────────────────┐
                  │   Submit PR Review Payload    │
                  │  (Inline Diff Comments + Body)│
                  └───────────────────────────────┘
```

### 2. Single-Agent Harness (Cursor, Single-Session CLI)
- Check out the PR branch directly in the working directory (no worktrees).
- Run pre-flight checks, repository guideline discovery, and diff extraction.
- Classify all changed files and decide review scope using Step 5 without prompting the user.
- Execute sequential analytical passes across each review lens in the current session (omitting skipped files).
- Systematically evaluate confidence scoring for each candidate issue before assembling the inline comments and review submission.

---

## Change Sizing & Review Scope

Understanding change sizing is critical for directing review depth and budget:

```
~100 lines changed   → Good. Reviewable in one sitting.
~300 lines changed   → Acceptable if it's a single logical change.
~1000 lines changed  → Inspect file type and content to set review depth automatically.
```

> [!IMPORTANT]
> **Agent Scope Decisions Only:**
> Use change sizing to allocate review effort automatically. Never pause for review-or-skip confirmation. **Do NOT post review comments to GitHub telling the author that changes are too large, files have too much delta, or asking them to split the PR.**

- **Large Deltas (>1,000 Lines):** Treat additions + deletions above 1,000 as a cue for closer classification, not a confirmation gate or automatic exclusion. Review substantive source changes, schemas, and migrations regardless of size. Apply the same skip criteria to small files.
- **Watch Total File Size:** Around 1000 *total* lines in a single file is an architectural signal. When reviewing additions to an already-large file, check whether new functionality should be factored into cohesive subcomponents or helpers rather than inflating an existing monolith.
- **Change Descriptions:** Require a concise imperative first line ("Delete the FizzBuzz RPC", not "Deleting...") and an informative body explaining *what* and *why*, linking design docs, bug trackers, and benchmark results.

---

## Step-by-Step Review Workflow

### 1. Pre-Flight Eligibility Check

Inspect the pull request and read the conversation as described in Step 9 before deciding whether to start or resume a review.

```bash
gh pr view <pr_number_or_url> --json url,number,title,state,isDraft,author,baseRefOid,headRefOid,comments,reviews
```

**Do not proceed if:**
- The PR is closed or merged.
- The PR does not need a review (e.g., trivial automated bot PR, auto-generated dependency bump without manual intervention requested).
- Your effective published verdict is approval for the current `headRefOid` and a fresh conversation read confirms there is no new feedback that warrants re-review. Go directly to the completion step in Step 9.

A prior comment or changes-requested review on the same head is context for Step 9. Use the recorded review state to decide whether to scan, post a new verdict, or wait for follow-up.

*(Note: Draft PRs (`isDraft: true`) are explicitly supported to provide early feedback on architecture, correctness, and implementation approach before marking ready for review.)*

### 2. Check Out PR Branch Directly (No Worktrees)

Always check out the PR branch directly in the current repository:

```bash
gh pr checkout <pr_number_or_url>
```

- **Strict No-Worktrees Policy:** Do **NOT** use `git worktree`, `git worktree add`, or create isolated worktree folders. All file reads, symbol lookups, git commands, and local tests must execute directly in the current workspace repository on the checked-out branch.
- **Clean Working Tree:** Ensure any uncommitted local modifications are resolved before checking out so `gh pr checkout` succeeds cleanly without overwriting unstaged work.
- **Reviewed Revision:** Verify `git rev-parse HEAD` matches the PR head captured for this pass before inspecting files or dispatching reviewers. After a force-push, fetch the PR head and check out the exact new commit directly in the clean workspace if the local PR branch cannot fast-forward.
- **Fallback Checkout:** If `gh pr checkout` is not supported in the current environment, fetch and check out the branch directly:
  ```bash
  git fetch origin pull/<pr_number>/head:<branch_name> && git checkout <branch_name>
  ```

### 3. Discover Repository Guidelines & Project Instructions

With the branch checked out locally, locate project-specific instruction and guideline files to understand the repository's coding standards:
- Search root and parent directories: `AGENTS.md`, `CLAUDE.md`, `COPILOT.md`, `CURSOR.md`, `.cursorrules`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`, style guides, or architecture docs.
- Search touched target subdirectories for localized guideline files.
- Note discovered rules (do not flood context with irrelevant sections until auditing specific files).

### 4. Extract PR Context, Changes & Intent

Retrieve the full diff and metadata:

```bash
gh pr diff <pr_number_or_url>
gh pr view <pr_number_or_url> --json baseRefOid,headRefOid,title,body
```

- Review the test changes first: What behavior do the tests expect? Are edge cases covered?
- Summarize intent, touched modules, architectural impact, and critical paths.
- Inspect the checked-out files directly for surrounding context.
- Note exact file paths and line numbers modified in the diff for mapping inline review comments.

### 5. Autonomous File Triage & Review Scope

Decide which changed files warrant review before dispatching analytical subagents. Do not ask the user whether to review or skip individual files, including files with more than 1,000 lines of delta.

Inspect the changed-file inventory and per-file additions and deletions:

```bash
# Option A: Query file additions and deletions via GitHub CLI
gh pr view <pr_number_or_url> --json files --jq '.files[] | {path: .path, additions: .additions, deletions: .deletions, totalDelta: (.additions + .deletions)}'

# Option B: Query local git diff numstat against the base branch
git diff --numstat origin/<base_branch>...HEAD
```

- **Skip low-value artifacts:** Exclude generated code, binary files, compiled or minified bundles, build output, vendored dependencies, and other files that do not benefit from line-by-line review. Confirm classification using repository attributes, generated headers, file format, or content rather than file size or path alone. AI-assisted source code is not a generated artifact for this purpose.
- **Use judgment for other files:** Skip repetitive snapshot output, bulk data, lockfile churn, or purely mechanical changes when their source and intent can be checked elsewhere. Inspect relevant metadata or representative changes when needed to assess behavior, dependency resolution, or security. Do not exclude hand-written code, schemas, migrations, tests, configuration, or documentation solely because they are large or have a particular extension. When classification is uncertain, review the file.
- **Review the source of skipped output:** Review changed generators, templates, manifests, build configuration, and consuming code where relevant. If the source is unavailable, state that limitation in the final response to the user.
- **Record and propagate scope:** Keep an explicit `SKIPPED_FILES` list with a short reason per file. Give the same exclusions to analytical and verification subagents. Excluded files are outside line-by-line review and inline findings; any targeted metadata or consistency checks should be assigned explicitly.
- **Continue automatically:** Briefly report exclusions to the user in the final response without requesting confirmation. Do not post file-size complaints or internal triage details to the PR author. Limit conclusions to the reviewed scope. If every file is excluded, report that outcome to the user without claiming a full code review or submitting an automatic clean approval.

### 6. Parallel Multi-Perspective Deep Review (The Analytical Lenses)

Analyze the pull request independently across these analytical lenses (via parallel subagents inheriting the checked-out workspace or dedicated sequential passes). Subagents must be instructed to skip any files excluded during Step 5. Each lens flags candidate findings with exact file path, diff line number (and `start_line` if multi-line), description, and concrete code replacement:

#### Lens 1 — Repository Guidelines & Project Conventions
- Audit changes against discovered instruction files (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `.cursorrules`, etc.).
- Verify compliance with explicit project rules, architectural boundaries, naming conventions, and patterns.
- *Note*: Ignore authoring-only advice that does not apply to code review.

#### Lens 2 — Correctness, Logic & Error Handling
- **Functional Bugs:** Scan modified lines for logic errors, off-by-one errors, null/nil pointer dereferences, type coercion traps, unhandled error paths, and state inconsistencies.
- **Edge Cases:** Check boundaries (null, empty strings, zero, negative values, maximum collections, unexpected types).
- **Concurrency & State:** Look for race conditions, deadlock risks, un-synchronized shared mutable state, or improper transaction boundaries.
- **Test Integrity:** Verify tests test real behavior and assertions (not mock implementation details), and verify that regression tests accompany bug fixes.

#### Lens 3 — Architecture, Structural Integrity & Complexity Reduction
- **Concept Count:** Does this refactor reduce complexity or just relocate it? Count the concepts a reader must hold. If a "cleaner" version leaves that count unchanged, prefer restructuring that eliminates whole branches, modes, or layers.
- **Module Boundaries:** Is feature-specific logic leaking into shared/general-purpose modules? Keep logic in its owning package.
- **Canonical Helpers:** Is the change introducing a bespoke near-duplicate of an existing helper instead of reusing the canonical one?
- **Type Boundaries:** Question gratuitous `any`, `unknown`, loose type assertions, or silent fallbacks that paper over an unclear invariant.
- **Design Smells:**
  - *Bolted Conditionals:* Is a new conditional bolted onto an unrelated flow? Push logic into its own helper, state, or policy.
  - *Repeated Conditionals on Same Shape:* Signals a missing polymorphic model or explicit dispatcher.

#### Lens 4 — Readability, Simplicity & Code Hygiene
- **Simplicity:** Could this be done in fewer lines without sacrificing clarity? Are abstractions earning their complexity (don't generalize until the third use case)?
- **Naming & Flow:** Are names descriptive and context-rich (no ambiguous `temp`, `data`, `res`)? Is control flow straightforward (no nested ternaries, deep callback pyramids)?
- **Dead Code Hygiene:** Identify any dead code artifacts: unreachable paths, no-op variables (`_unused`), obsolete shims, or commented-out code.

#### Lens 5 — Security & Boundary Hardening
- **Input Validation & Sanitization:** Ensure all external inputs (API payloads, query params, headers, files, webhooks) are validated and sanitized at system boundaries.
- **Secrets:** Verify no API keys, credentials, tokens, or PII are exposed in code, logs, or version control.
- **Injection Risks:** Check for parameterized database queries (no SQL string concatenation), command injection, and output encoding for XSS prevention.
- **Auth & Access Control:** Verify authentication and authorization checks exist at all protected endpoints and action handlers.

#### Lens 6 — Performance & Scalability
- **Database & I/O:** Look for N+1 queries, missing batch lookups, or unindexed filters.
- **Resource Constraints:** Identify unbounded loops, unconstrained data fetching, missing pagination on list endpoints, and memory/resource leaks (unclosed streams, file handles).
- **Execution Paths:** Check for unnecessary synchronous operations blocking async loops, heavy object allocations in hot loops, and unnecessary UI re-renders.

#### Lens 7 — Git History, Invariants & Regression Analysis
- **Commit History & Blame:** Inspect `git blame -L <start>,<end> <file>` and `git log -S "<symbol>" -p -n 5 <file>` on modified sections in the checked-out repository.
- **Invariant Preservation:** Ensure the PR does not inadvertently revert past bug fixes, break historical invariants, or violate domain assumptions established in prior commits.

#### Lens 8 — Prior PR Context & Historical Discussions
- **Related Issues & PRs:** Search related discussions touching the same files:
  ```bash
  gh pr list --state all --search "<file_or_feature>"
  gh issue list --search "<keyword>"
  ```
- Check if similar changes encountered regressions, reviewer objections, or unexpected edge cases in the past.

#### Lens 9 — Dependency Discipline & Lockfile Audit
- **New Dependencies:** Ensure existing standard library or existing utilities cannot solve the problem. Verify license, bundle size impact, and maintenance health.
- **Upgrades:** Review changelogs (not just version numbers). Ensure one dependency per change. Check relevant lockfile metadata for consistency with manifest changes and signs of manual edits. Follow Step 5 for any deeper lockfile inspection.

---

## Structural Remedies: Proposing Named Moves

When flagging architectural or design problems, propose the specific structural remedy:

| Structural Problem | Recommended Remedy |
|---|---|
| Chain of conditionals on shape/type | Replace with a typed model, strategy pattern, or explicit dispatcher. |
| Duplicate branching logic | Collapse duplicate branches into a single unified flow. |
| Mixed concerns | Separate orchestration/coordination from core business logic. |
| Leaking domain logic | Move feature-specific logic out of shared modules into the owning domain package. |
| Bespoke duplicate utility | Reuse the existing canonical helper. |
| Fuzzy type fallback | Make the type boundary explicit so downstream branching disappears. |
| Unnecessary indirection | Delete pass-through wrappers that add layers without clarifying the API. |
| Bloated file (>1000 lines) | Extract focused subcomponents, helpers, or cohesive submodules. |

---

## Confidence Scoring & False Positive Filtering

For each candidate issue identified across the lenses, perform rigorous verification on the checked-out codebase and assign a score on a scale of **0–100**:

### Confidence Rubric

| Score | Classification | Description |
|---|---|---|
| **0** | Invalid / False Positive | Pre-existing issue on unmodified code, misunderstanding of PR intent, or incorrect assumption. |
| **25** | Low Confidence / Unverified | Possible issue but cannot be verified. Stylistic preference not mandated by repository guidelines. |
| **50** | Moderate Confidence | Real issue, but a minor nitpick, low-frequency edge case, or negligible impact relative to PR scope. |
| **75** | High Confidence | Verified issue likely encountered in practice, breaking edge case, or explicit violation of repo guidelines. |
| **100** | Absolutely Certain | Definite bug, security vulnerability, data corruption/loss risk, or regression backed by hard evidence. |

### False Positive Discard Rules (Always Discard < 80 Score)

**Threshold: Discard any issue with a score strictly less than 80.**

Always discard candidate issues that fall into these categories:
1. **Pre-existing code:** Issues on lines not modified by the PR.
2. **Pedantic style nitpicks:** Stylistic preferences not explicitly codified in the repository's guideline files.
3. **Linter/Compiler territory:** Issues caught by compiler, typechecker, or linter (e.g., missing imports, syntax errors, formatting) — assume CI handles these.
4. **Unmandated quality commentary:** General commentary (e.g., "could add more tests") unless explicitly mandated by project guidelines.
5. **Explicitly suppressed rules:** Code containing explicit lint-ignore comments (e.g., `// nolint`, `# noqa`, `@ts-ignore`).
6. **Intentional functional changes:** Modifications that are central to the PR's stated objective.
7. **Change size / PR scope commentary:** Issues or comments complaining that a file or PR is too large, has too many lines of delta, or asking the author to split the PR. Change sizing guides the agent's review effort and is never author-facing review feedback.

---

## Finding Classification & Severity Prefixes

Label all verified findings with clear severity prefixes so the author immediately knows what is blocking vs. optional:

| Prefix | Meaning | Author Action |
|---|---|---|
| **Critical:** | Blocks merge | Security vulnerability, data loss, severe functional bug, or regression. |
| *(no prefix)* | Required change | Functional bug, explicit guideline violation, or structural debt that must be resolved. |
| **Optional:** / **Consider:** | Suggestion | Valuable suggestion or cleaner alternative; author may adopt or decline. |
| **Nit:** | Minor optional | Cosmetic preference or tiny cleanup; author may ignore. |
| **FYI** | Informational | Context for future reference; no action required. |

---

## GitHub PR Review & Inline Comment Guidelines

Instead of posting a single comment that tags or links to code blocks, submit **inline review comments directly on the modified diff lines** via GitHub's Pull Request Review API.

### Inline Comment Rules
- **Direct Diff Attachment:** Attach each issue directly to the relevant file path (`path`) and line number (`line`) in the PR diff. For multi-line spans, specify `start_line` and `line` (`side: "RIGHT"`).
- **Use Suggestion Blocks:** Whenever proposing a concrete fix or replacement, use GitHub's markdown suggestion syntax (```` ```suggestion ````) so the author can review and accept the change with a single click.
- **Concise & Actionable:** Keep descriptions direct, crisp, and focused on solutions without decorative emojis or filler.
- **High-Level Summary in Body:** The review `body` provides the overall summary and notes on architectural health, while line-specific findings are placed in the `comments` array. PR-wide findings that don't correspond to a specific diff line remain in the review `body`.

### Inline Comment Format

#### Format for Single-Line or Multi-Line Finding with Code Suggestion:

```markdown
**Critical:** Memory leak caused by unremoved event listener on component unmount. (Violates resource cleanup guidelines)

```suggestion
  useEffect(() => {
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, [handleResize]);
```
```

#### Format for Finding with Explanation / Structural Move:

```markdown
**Consider:** Extract duplicated tax calculation into the canonical `calculateOrderTax` helper.

*Suggested fix:* Replace lines 45-52 with `const tax = calculateOrderTax(order.items, customer.jurisdiction);`
```

---

## Review Payload Structure & Templates

### 1. PR Review Submission Payload (JSON for `gh api`)

When issues are found, structure the submission payload for `POST /repos/{owner}/{repo}/pulls/{pull_number}/reviews`:

```json
{
  "commit_id": "<reviewed_head_sha>",
  "body": "### Code Review Summary\n\nFound 2 issues on modified lines in the reviewed files.\n\n🤖 Generated by Agent PR Review",
  "event": "REQUEST_CHANGES",
  "comments": [
    {
      "path": "src/services/payment.ts",
      "line": 42,
      "side": "RIGHT",
      "body": "**Critical:** Potential unhandled promise rejection if gateway times out.\n\n```suggestion\n  try {\n    return await paymentGateway.charge(params);\n  } catch (err) {\n    logger.error({ err, orderId: params.orderId }, \"Payment gateway charge failed\");\n    throw new PaymentProcessingError(\"Unable to complete transaction\", { cause: err });\n  }\n```"
    },
    {
      "path": "src/utils/formatters.ts",
      "start_line": 15,
      "line": 18,
      "side": "RIGHT",
      "body": "**Consider:** Use canonical `formatCurrency` helper instead of bespoke string concatenation."
    }
  ]
}
```

### 2. Review Body Template When No Issues Are Found

When all lenses pass with 0 verified issues (score >= 80):

```markdown
### Code Review Summary

No issues found in the reviewed files. Checked correctness, security, architecture, performance, regressions, git history, and repository guideline compliance.

🤖 Generated by Agent PR Review
```

---

## Post-Flight Check & Submitting Review

### 7. Post-Flight Eligibility Recheck
Before submitting, confirm the PR is still open and re-read its draft status, base and head SHAs, and feedback received since the pass began. If the reviewed revision changed or new feedback could affect the verdict, return to Step 9 and review the update before posting. Tie the submission to the SHA actually reviewed.

```bash
gh pr view <pr_number_or_url> --json state,isDraft,baseRefOid,headRefOid,comments,reviews
```

### 8. Submit GitHub PR Review with Inline Comments

Submit the summary and any new inline findings in one review. The lead reviewer owns the verdict after the analytical and verification passes.

- **Approve** an open, ready PR once the reviewed code meets the approval standard and all blocking feedback has been evaluated and addressed. Optional findings may accompany approval. Approval by another reviewer is context for your decision.
- **Request changes** on a ready PR with verified blockers. Use a comment review for draft feedback. When waiting on a fix or for a draft to become ready, ask the author in the review to reply when it is ready for another pass.
- **Use a comment review** for a clean draft, then wait for it to become ready. Reuse the review evidence on the same revision and check the latest feedback before approving.

With T3 Code, use `pull_request_review` and pass the reviewed SHA as `expectedHeadSha` for approval. With `gh`, submit the template above using `gh api repos/<owner>/<repo>/pulls/<pr_number>/reviews --input <payload_file>`. Set `commit_id` to the reviewed SHA and `event` to `APPROVE`, `REQUEST_CHANGES`, or `COMMENT` as appropriate. Omit `comments` for a clean review.

#### Standalone Inline Comment

If adding a single standalone inline comment outside a batch review:

```bash
gh api repos/{owner}/{repo}/pulls/<pr_number>/comments \
  -f body="<inline_comment_body>" \
  -f commit_id="<reviewed_head_sha>" \
  -f path="<relative_file_path>" \
  -F line=<diff_line_number> \
  -f side="RIGHT"
```

### 9. Watch, Re-review, and Settle

1. **Read the conversation on the first pass and on every wake.** Read fresh PR state, base and head SHAs, draft status, published reviews, top-level comments, inline replies, and open and resolved review threads. Page through relevant results and ignore unpublished reviews. In T3 Code, request `comments` and `threads` from `pull_request_read` with `includeResolved: true`. Use `gh pr view` and the GitHub API for details the harness omits, including paginated reviews and GraphQL `reviewThreads`. Keep the PR URL, reviewed revision, outstanding blockers, and last processed conversation activity in the thread so the next turn can resume.
2. **Reassess on meaningful changes.** New commits, relevant new or edited comments or reviews, thread resolutions or reopenings, and a draft becoming ready can warrant another pass. Recheck out the current head as needed using Step 2. Check earlier blockers against the current code and the author's replies. Verify that a blocker is addressed before dropping it, even if its thread is resolved or outdated. Use Steps 3–6 to review the delta and scan affected callers, tests, and invariants for regressions. Scan the full PR again when a rebase or broad change invalidates earlier conclusions. Use fresh reviewers where the subagent workflow applies.
3. **Post when the verdict changes, the current revision earns approval, or there is new actionable feedback.** Return to Steps 7–8 when the review is ready to submit. Continue tracking existing blockers using their original threads. Wait on unchanged snapshots, checks-only wakes with no impact on the review, and your own previously processed reviews. If a submission result is uncertain, read the published reviews before retrying.
4. **Wait while approval is pending.** After handling existing feedback, register the watch with the canonical PR URL. In T3 Code call `watch_pull_request` with `until: "merged"` for each newly watched PR so monitoring stays active past completed checks, then end the turn. Resume at Step 9 on a wake and retain existing watches. Rely on native wakes and ask for a reply when a fix is pushed or a draft is ready, since pushes and thread resolution alone may not wake the thread.
   - In other harnesses, use native monitoring where available. Otherwise, take fresh `gh` snapshots at a reasonable cadence while the session can stay attached and the harness permits polling. Report if monitoring is unavailable.
5. **Finish after verified approval.** Refresh the PR and conversation. Confirm the reviewed head is still current, your published `APPROVED` review applies to it, and no new feedback requires another pass. Once verified, stop watching that PR with `unwatch_pull_request` or the harness equivalent. After all requested PRs are approved and their watches are stopped, settle the current thread with `t3_thread_organize` and `action: "settle"` in T3 Code, or the harness equivalent if supported, then report the approvals.
   - Track each PR independently. Review one checkout at a time in a shared repository and stop each watch as its PR is approved.
   - On cancellation, PR closure, merge, or a blocker requiring user action, stop the corresponding watch and report its actual outcome. If GitHub rejects approval because the authenticated account authored the PR, report that a different reviewer is needed.

Keep follow-up on the reviewer side. Authoring fixes, pushing changes, or merging requires separate authorization.

---

## Review Speed, Disagreements & Quality Gates

### Review Speed & Cadence
- **Respond promptly:** The cost of reviewer context-switching is far lower than the waiting cost imposed on the author and team.
- **Prioritize fast turnaround on updates:** Quick iterations reduce cycle time even if multiple rounds are required.

### Handling Disagreements (Hierarchy of Authority)
When resolving review disputes, apply this strict hierarchy:
1. **Technical facts and empirical data** override opinions and preferences.
2. **Repository style guides & instruction files** are the absolute authority on style matters.
3. **Software design principles** must be evaluated on engineering merits (coupling, cohesion, complexity).
4. **Codebase consistency** is acceptable as long as it does not degrade overall health.
5. **Never accept "I'll clean it up later"**: Deferred cleanup rarely happens. Require cleanup before merge, or require a linked issue filed with self-assignment for genuine emergencies.

### Common Rationalizations & Red Flags

| Rationalization | Reality |
|---|---|
| *"It works, that's good enough"* | Working code that is unreadable, insecure, or architecturally tangled creates compounding debt. |
| *"I wrote it, so I know it's correct"* | Authors are blind to their own assumptions. Every change needs independent verification. |
| *"We'll clean it up later"* | Later never comes. The review is the quality gate. Require cleanup before merge. |
| *"AI-generated code is probably fine"* | AI code requires more scrutiny, not less. It is confident and plausible even when subtly wrong. |
| *"Tests pass, so it's good"* | Tests are necessary but not sufficient. They do not catch architectural rot, security flaws, or unhandled boundaries. |
| *"The refactor makes it cleaner"* | Relocating complexity is not reducing it. Count the concepts the reader must hold. |
| *"It's only a small addition to this file"* | Small diffs can push a bloated file over the edge. Decompose before piling more on. |
| *"It's just a routine dependency bump"* | A bump is a behavioral change written by a third party. Read the changelog; inspect lockfile diffs. |

### Final Verification Checklist

Before finalizing and submitting the review:
- [ ] PR branch checked out directly in the working repository (`gh pr checkout`) without using git worktrees.
- [ ] Context understood (PR intent, requirements, touched systems).
- [ ] Diff size assessed (~100 / ~300 / ~1000 lines) and file size evaluated.
- [ ] All changed files triaged autonomously, exclusions and reasons recorded, and analytical and verification subagents informed without prompting the user.
- [ ] All 9 analytical lenses evaluated directly on the checked-out repository (excluding skipped files).
- [ ] Confidence scoring applied to all findings (discarded all < 80).
- [ ] Findings categorized by severity (`Critical:`, *(Required)*, `Consider:`, `Nit:`, `FYI`).
- [ ] Line-specific findings formatted as inline comments with exact `path`, `line` (or `start_line`..`line`), and `side: "RIGHT"`.
- [ ] Concrete replacement code formatted with GitHub ` ```suggestion ` blocks where applicable.
- [ ] Structural remedies proposed for design and architectural issues.
- [ ] PR state, reviewed revision, and new feedback rechecked before submitting the verdict.
