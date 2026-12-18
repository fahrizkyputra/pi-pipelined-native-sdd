---
name: pipelined-native-sdd
description: >-
  Use when executing multiple implementation tasks in the main session and independent work can continue during review, especially when a plan spans several pull requests or worktrees. Also use for "eksekusi native", "jangan saling tunggu reviewer", or "lanjut task berikutnya selagi review".
---

# Pipelined native SDD

**Pipeline** is the leading word: implementation never stalls on review, and review never edits. The main session is the only writer in a worktree; reviewers read; findings flow into a **queue**.

Use `superpowers:subagent-driven-development` for the ledger, briefs, and review packages when available. This skill controls execution: the main session implements and fixes findings, and independent tasks continue during review.

Read each target repository's instructions before setup. Run the verification steps below by default. If repository policy blocks a step or requires explicit permission you do not have, record each skipped step and why in the ledger and task report. Run the allowed checks and report the remaining gap. Apply this rule to setup, implementation, review fixes, and final verification.

## Inputs

- `<plan>`: the implementation plan, in whatever format the project uses. Read its Global Constraints and Review Focus (or their equivalents) first.
- `<tasks>`: ordered list, each mapped to a PR, a repository, and the target base branch specified by the plan or repository policy.
- `<reviewer>`: model for read-only review. Name a fallback for 404 or 5xx; if the named model has no credentials, stop and ask which to use.
- `<workspace>`: the SDD folder holding `progress.md` (ledger), `task-N-brief.md`, `-report.md`, `-diff.patch`, `review-N-R.md`.

## Setup

1. **One worktree per PR**, cut from that PR's base branch. Never stack PRs. Set up dependencies and copy permitted local-only test fixtures into each worktree. Prefer copying over symlinking when tooling would resolve paths back to the main checkout. Done when each worktree runs its focused tests against its own code, subject to the repository's test policy.
2. **Pre-flight table in the ledger**: one row per pair of tasks that share a file or an interface, naming what one produces and the other consumes. Rule on each conflict in the ledger before Task 1. Done when every shared seam has a row and a ruling.
3. **Create one brief per task.** For a supported plan, use `bash <sdd-skill-dir>/scripts/task-brief PLAN_FILE N`. If the script is unavailable or the plan format is unsupported, write the same brief manually: copy the plan's binding constraints and the full task text, preserving exact interfaces and acceptance checks. Record relevant worktree details and pre-flight rulings with the brief.

## The loop, per task

1. **Implement in the main session, test first.** Write the failing test, watch it fail for the right reason, implement the change, and watch it pass. Record RED and GREEN from your own runs.
2. **Prove one guard.** Disable a key rule, confirm the test fails for the expected reason, restore it, and confirm the test passes again.
3. **Check against base.** Run the wider suite. Compare failures with the unchanged base by test ID. Record which failures are pre-existing and fix new failures before committing.
4. **Commit locally** with explicit `git add` and Conventional Commits unless the repository requires a different message format. Write `task-N-report.md` and save `task-N-diff.patch`.
5. **Launch the reviewer** asynchronously: read-only, output to `review-N-R.md`, verdict line `APPROVED` or `NEEDS_FIXES`. Brief it with the report, patch, ledger rulings and the plan's Review Focus. Done when the run id is in the ledger.
6. **Start the next task immediately.** Do not wait, poll or sleep.

## The fix queue

When a reviewer notice arrives, read the findings file and append every Critical and Important finding (and any Minor you choose to take) to the queue in the ledger, with the owning worktree.

Drain the queue at the next safe point: between tasks, or at once for a Critical. Fix each finding test first, as a follow-up commit on the task's own branch. Done when each queued finding shows a commit or a recorded decline with its reason.

Request a scoped re-review only when a Critical or Important finding was fixed. Name the prior findings file so the reviewer verifies closure and nothing else.

## Overlap rule

Before starting task N+1, list the files and interfaces it shares with every task whose review is still open.

- Shared and the finding could change the contract: read the finding first, or build against the stricter reading.
- A finding that changes a contract: append a dated ruling to every downstream brief (`task-M-brief.md`) and to the ledger before touching them.
- Disjoint: proceed without waiting.

A reviewer may also name work that belongs to a later task. Move it to that brief rather than fixing it early.

## Verify yourself

A report is a claim. Rerun the focused tests and the repository's required mirror or lint checks. Recheck the baseline comparison and record any policy-blocked checks before marking a task done. A task is complete only when its latest review is `APPROVED` and the queue holds nothing for it.

## Tracker and ledger

Update the ledger at every milestone: task committed, review launched, findings queued, fixes landed, review approved. Update the progress tracker when a task reaches complete, with commit ids and test counts, and never before.

## Close-out

1. Run the plan's whole-series review over every PR's diff from its own base.
2. Run the repo's one-time full verification, delegated as its rules require.
3. Draft and verify each PR description using the rules below.
4. Push, open PRs, deploy and write to staging only after explicit approval.
5. Report PRs, commits per task, findings fixed, and anything unverified.

### PR descriptions

- Before drafting, check the monorepo root and the target repo/worktree for `AGENTS.md`, `CLAUDE.md`, applicable PR skills or referenced rules, and `.github/pull_request_template.md` (or a PR template directory). Check each repo separately for cross-repo work. Use the target repo's template verbatim for required headings and fields; add useful sections without replacing required ones.
- Include design references, review summaries, or security audit evidence when the repository requires them. Report missing evidence; never claim a check or audit that did not run.
- Check off only what was verified. For UI, include the required visual evidence or state what is missing; label static mocks **MOCK, not live**. For companion PRs, cross-link both and state deploy order and migration prerequisites. If there is no template, use Summary, Test plan, and Rollout when relevant.
- Before `gh pr create` or `gh pr edit`, compare the actual body with the template and repo rules. An explicit `--body` or `--body-file` replaces the default template, so put the required sections in the body yourself.

## Pitfalls

- A reviewer that returns 404 on credentials is a model problem: retry on the named fallback, never skip review.
- A worktree's dependency set can differ from the main checkout; build its environment from its own requirements before trusting a red or green.
- Write files containing backslashes through the editor or a quoted heredoc.
- When a reviewer measures a prompt or docstring against a size budget, rerun that budget test after every wording fix.
