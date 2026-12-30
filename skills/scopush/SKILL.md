---
name: scopush
description: Inspect recent threads and uncommitted changes in the current worktree, group diffs into well-scoped commits with relevant messages, and push pending commits. Skips slow pre-commit hooks on intermediary commits while keeping security and leak checks active, then runs full checks on the final commit and push.
---

# Scopush

Read recent threads and pending diffs in the current worktree, split changes into well-scoped commits, and push all pending commits to the remote branch.

## 1. Inspect worktree and recent threads

1. **Git state:**
   - Check the current branch, `worktreePath` (`git rev-parse --show-toplevel`), upstream branch, and unpushed commits.
   - Stop and ask before committing or pushing directly to `main` or `master`.
   - Stop and report if a merge, rebase, cherry-pick, or revert is in progress.
   - Inspect `git status --short --untracked-files=all`, `git diff`, and `git diff --cached`.
   - If the working tree is clean and there are no unpushed commits, report that and stop. If the working tree is clean and only unpushed commits remain, skip straight to step 5.

2. **Recent threads in this worktree:**
   - When T3 thread tools are available, call `t3_thread_list` (scoped to this project, `includeSubagents: false`) and `t3_thread_search` to find recent threads sharing this `worktreePath` or branch.
   - If a sibling thread on the same worktree is currently `running`, warn the user and stop instead of racing on the git index.
   - Read the relevant recent threads with `t3_thread_read` (newest first) to understand the intent, decisions, and task boundaries behind the current changes.
   - In harnesses without T3 thread tools, use the current conversation history, recent commit messages (`git log -n 10 --oneline`), and any local session history available.

## 2. Plan scoped commits

1. **Match repo conventions:** Check `AGENTS.md`, `CLAUDE.md`, `commit-msg` hooks, and recent `git log -n 10 --oneline` for commit format rules (such as Conventional Commits) and wording restrictions.
2. **Group by logical scope:** Use thread context and diffs together to split work into cohesive commits. Keep related implementation and tests together unless tests were a distinct task. Order commits so dependencies land before callers.
3. **Avoid artificial splits:** If all changes belong to one focused task, make one commit.
4. **Stage selectively:**
   - Never run `git add -A` or `git add .`. Stage explicit file paths.
   - If one file contains unrelated hunks for separate commits, stage hunks non-interactively by building a patch and applying it with `git apply --cached`, then verify `git diff --cached`. Never invoke interactive `git add -p`.
   - Leave out unrelated scratch files, local configs, build outputs, or secrets, and call them out in the final report.
5. **Write grounded commit messages:** State what changed and why using concrete details from the diff and thread context. Add a short body when non-obvious rationale or trade-offs matter.

## 3. Classify pre-commit hooks

Inspect the repo's hook setup (`.pre-commit-config.yaml`, `lefthook.yml`, `.husky/pre-commit`, or `git config core.hooksPath` and `.git/hooks/pre-commit`).

Never use `git commit --no-verify` (`-n`) or `git push --no-verify`.

For intermediary commits (`1` through `N - 1` when `N > 1`), build a skip list of slow `pre-commit` stage hooks using `SKIP=<id1>,<id2>,...` (for `pre-commit` or `prek`) or `LEFTHOOK_EXCLUDE=<name1>,<name2>` (for Lefthook):

- **Never skip:**
  - Secret and leak scanners: `gitleaks`, `detect-secrets`, `detect-private-key`, `trufflehog`, `ggshield`, `secretlint`, and similar credential checks.
  - Security and SAST scanners: `bandit`, `semgrep`, `gosec`, `brakeman`, `trivy`, `pip-audit`, `safety`, and similar security hooks.
  - Commit-message validators: `commit-msg` hooks such as `check-commit-msg` or `commitlint`.
  - Fast hygiene and syntax hooks: `check-merge-conflict`, `check-added-large-files`, `check-yaml`, `check-toml`, `check-json`, `trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending`, and fast linters or formatters like `ruff` and `ruff-format`.
- **Skip on intermediary commits only:**
  - Test suites: `pytest`, `jest`, `vitest`, `unittest`, `cargo-test`, `go-test`.
  - Whole-repo or slow type checkers and static analyzers: `mypy`, `dmypy`, `pyright`, `tsc`, `frontend-tsc`, `eslint`, `import-linter`, `deptry`, `lint-deps`, `ast-grep`, `pylint`, `clippy`, `golangci-lint`.
  - Slow generators, builds, schema checks, doc checks, or Docker-backed hooks: `export-openapi-spec`, `npm run build`, `check-claude-docs`, `verify-cypher-schema`.

If a repo uses a custom hook script with no selective skip mechanism, run it as-is rather than passing `--no-verify`.

## 4. Create commits

Record `START_SHA=$(git rev-parse HEAD)` before the first commit.

1. **Intermediary commits (`1` through `N - 1`):**
   - Stage only that commit's files or hunks and check `git diff --cached --stat`.
   - Commit with `SKIP=<slow-hook-ids> git commit -m "<subject>"` (plus `-m "<body>"` if needed).
   - If a security or leak hook fails, stop immediately and report the finding without printing secret values.
   - If a fast auto-fix hook modifies files, inspect the diff, re-stage only this commit's intended hunks, and retry the commit.

2. **Final commit (`N`, or the sole commit when `N == 1`):**
   - Stage the remaining scoped changes and run `git commit -m "<subject>"` with **no `SKIP`** so every pre-commit hook runs.
   - When `N > 1` and any slow hooks were skipped on earlier commits, run the full pre-commit suite across all files touched in the batch (`pre-commit run --from-ref "$START_SHA" --to-ref HEAD`, or the repo's equivalent) so file-filtered hooks still check paths changed only in intermediary commits.
   - If a hook fails or updates generated files (such as OpenAPI specs or lock files), fix the issue, amend or add a clean commit before pushing, and rerun the full check until it passes.

## 5. Push pending commits

1. Push without `--no-verify` so all `pre-push` hooks (tests, migration checks, and other push gates) run in full:
   - With an upstream set: `git push`
   - Without an upstream set: `git push -u origin <branch>`
2. Never force-push unless the user explicitly asked for it.
3. If the remote rejects the push because upstream moved ahead, stop and report instead of rebasing or force-pushing unasked.
4. If a `pre-push` hook fails, diagnose the failure. Fix clear, contained issues, commit cleanly, and push again. Stop and ask if fixing it requires a product or design decision.

## 6. Report

Give a concise summary:
- Commits created (short SHA, subject, key files).
- Hooks skipped on intermediary commits and confirmation that full pre-commit and pre-push checks passed.
- Remote branch pushed.
- Any files intentionally left unstaged and any sibling threads referenced (using verbatim thread links when T3 tools were used).
