---
name: rex-dispatch
description: Dispatch atomic, single-commit agent handoffs in waves across Rex tabs and git worktrees with side-by-side diff panes and a human-approved commit loop. Use when orchestrating isolated coding tasks in Rex where each handoff must stay small enough for fast human review before committing.
---

# Rex dispatch

Orchestrate parallel coding handoffs in Rex tabs backed by isolated `git worktree` checkouts, keep every handoff sized to one atomic commit, inspect each diff in a side-by-side pane, and commit only after explicit human approval. Answer in the user's language.

## Check prerequisites and session

This workflow requires the `rex` CLI. Check availability and locate the target session with `rex whoami --json`, `rex ls --json`, and `rex session inspect --json`.

- If `rex` is unavailable or not running, disclose the limitation and use [swarm](../swarm/SKILL.md) for in-process parallel subagents instead of fabricating Rex dispatch.
- Identify the Rex session that belongs to the task (`$REX_BLOCK` when inside Rex, or an explicit session name/ID). Confirm with the user if uncertain.
- Before launching concurrent workers that might share mutable state outside their worktrees, read [separate before serializing shared state](../principle-separate-before-serializing-shared-state/SKILL.md).

## Size handoffs as atomic commits

Read [sequence verifiable units](../principle-sequence-verifiable-units/SKILL.md) before partitioning the plan. One handoff equals **one atomic commit** covering **one cohesive concern** (such as one package, one migration and store pair, one client adapter, or one CLI command with its focused tests).

Enforce this reviewability budget and anti-bundling discipline:

- **Target diff budget:** aim for **~100–300 lines of total diff** (including tests and newly created untracked files) across **~1–4 files**, with a **hard ceiling of ~400 lines** per handoff (excluding mechanical or generated artifacts).
- **Never bundle unrelated packages:** do not merge distinct modules into one handoff merely because their file paths do not overlap; split them into separate parallel handoffs.
- **Never bundle sequential layers to avoid waves:** do not merge stacked layers (for example, storage -> domain flow -> CLI command) into one mega-handoff; split them into dependent tasks (`T1` -> `T4` -> `T7`) and schedule them across waves.
- **Pre-dispatch plan check:** list the full numbered task graph (`T1`, `T2`, ...) with estimated scope, owned paths, and `depends_on` edges before opening Rex tabs, and split any slice likely to exceed the ~400-line ceiling.

## Prepare worker briefs

Give each handoff a self-contained brief defining:

- Exact scope, owned files or module boundaries, upstream dependencies, and isolated `git worktree` path and branch plan.
- Explicit diff budget (~100–300 lines target, ~400 lines ceiling including tests and new files); instruct the worker to stop and report follow-up tasks instead of expanding scope past the budget.
- Mandatory [simplify diff](../simplify-diff/SKILL.md) self-pass **before** finishing: trim overdefensive checks, one-off helpers, and redundant test permutations so only clean, necessary code enters the review pane.
- Required verification checks and where to write a short completion handoff report (e.g., a scratch handoff file).
- Strict git boundary: **do not stage, commit, or push**; leave all changes unstaged in the worktree for human review.

Use the coding CLI and model requested by the user (or confirm the default before launching); never assume or hardcode an unavailable CLI or vendor model name.

## Dispatch waves in Rex

Dispatch **only the currently unblocked wave** of tasks, keeping concurrent open review tabs bounded (around 4–6 small tabs at once so the review inbox stays scannable).

For each task in the active wave:

1. **Create one Rex tab per handoff** in the target session and launch the agent:
   - `rex window new <label> -s <session> -c <worktree-or-repo-dir> --json -- <agent-command>`
   - Ensure the agent creates or operates inside its assigned `git worktree` before editing.
2. **Open a right split for live diff review** once the worktree directory exists:
   - Capture the tab's primary pane block ID from `rex window new --json` (or `rex window inspect <window-id> --json`).
   - Run `rex split -b <block-id> --split=right -c <worktree-dir> -- <diff-command>`, preferring `hunk diff` when installed (check `command -v hunk`) and falling back to a watch/diff command such as `git diff` or `git status` when unavailable.
3. **Preserve user focus** when launching multiple tabs (`--focus=false` where appropriate) and record window/block IDs for every dispatched handoff.

## Review inbox and wave progression

Monitor worker progress (via `rex capture` or checking their report files) and present a compact inbox (`T1`, `T2`, ...) showing status, checks run, Rex window ID, changed file count, and **total diff lines (`+added / -deleted`, explicitly counting untracked new files as well as tracked diffs)**.

If a completed worker exceeded the ~400-line ceiling, flag it explicitly in the inbox and offer to run [simplify diff](../simplify-diff/SKILL.md) or split its commit stack via [incremental commits](../incremental-commits/SKILL.md) before merging.

Wait for explicit user approval per handoff (for example, approving `T2`). For each approved handoff:

1. **Collect the handoff report** from the worker (have it write the summary and notes to a file if it has not already).
2. **Run optional verification gates** when warranted by risk or requested: [interrogate](../interrogate/SKILL.md) for adversarial review or a final [simplify diff](../simplify-diff/SKILL.md) check.
3. **Commit onto the target integration branch** specified by the handoff or user as one atomic commit (or a short split stack if oversized), following [incremental commits](../incremental-commits/SKILL.md) (plain human-friendly commit messages, no co-author trailer, no `git push` unless requested).
4. **Clean up and unblock the next wave:** close the Rex tab (`rex window close <window-id>`), remove the temporary `git worktree`, and branch/dispatch any newly unblocked downstream tasks from the updated integration branch.

When reading worker reports reveals follow-up improvements or new subtasks, list them clearly and dispatch follow-up handoffs only within the user's authorized scope.
