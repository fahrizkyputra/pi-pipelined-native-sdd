# Pipelined Native SDD

An Agent Skill for executing a multi-task implementation plan without stopping independent work for code review. The main session writes the code and fixes findings; async reviewers only read. **Implementation stays sequential. Review overlaps with implementation.**

## Install

**Pi — from npm:**

```sh
pi install npm:@fahrizkyputra/pi-pipelined-native-sdd
```

If you installed the original unscoped npm package, remove it with `pi remove npm:pi-pipelined-native-sdd` before installing the scoped package to avoid loading the skill twice.

**Pi — from GitHub:**

```sh
pi install git:github.com/fahrizkyputra/pi-pipelined-native-sdd
```

**Other Agent Skills harnesses:**

```sh
npx skills add fahrizkyputra/pi-pipelined-native-sdd --skill pipelined-native-sdd
```

The full workflow requires Git worktrees and a harness that can run read-only reviewers asynchronously. Installing the skill does not add reviewer support to a harness. Superpowers is optional: use its task-brief tooling when available, or write briefs manually.

## Quick start

In Pi, pass an approved implementation plan to the skill:

```text
/skill:pipelined-native-sdd Execute the approved plan at ./plan.md. Use the configured async reviewer. Keep all changes local.
```

The plan should identify each task, its acceptance checks, and its target PR and base branch. The session also needs a reviewer and fallback, plus a workspace for the progress ledger and review artifacts. Your repository's instructions govern testing and verification.

## How the workflow runs

1. **Set up:** Create one worktree per PR. Write a brief per task and record shared files or interfaces in `progress.md`.
2. **Implement:** Work test-first. Prove that a regression test catches a disabled guard, restore the guard, and compare wider-suite failures with the base by test ID. Record checks blocked by repository policy instead of claiming they ran. Commit locally and save the report and diff.
3. **Overlap:** Launch a read-only reviewer for the commit. Start the next independent task without waiting. If it shares a contract that review could change, resolve that overlap before proceeding.
4. **Fix and close:** Queue Critical and Important findings. Fix them in the owning worktree and request scoped re-review. A task is done only when the latest review is `APPROVED` and its queue is empty. Then run the final cross-PR review and repository checks. Push, open PRs, or deploy only after explicit approval.

### Example

Task A fixes CSV quoting. Task B caps pagination size and shares no files or interfaces with A. After committing A, the main session starts B while a reviewer reads A's diff. If the reviewer finds broken quote escaping, the session records the finding, returns to A at the next safe point, adds a regression test, and commits the fix. The follow-up review checks that fix without reopening unrelated work.

Use this skill when review latency can overlap with independent work. For tightly coupled tasks that cannot proceed safely while a contract is under review, use a serial workflow.

## Reference and license

- [Full skill instructions](skills/pipelined-native-sdd/SKILL.md)
- [MIT License](LICENSE)
