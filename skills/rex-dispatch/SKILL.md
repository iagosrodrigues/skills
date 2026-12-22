---
name: rex-dispatch
description: Dispatch parallel agent handoffs across Rex tabs and git worktrees with side-by-side diff panes and a human-approved commit loop. Use when orchestrating multiple isolated coding tasks in Rex and reviewing each handoff before committing.
---

# Rex dispatch

Orchestrate parallel coding handoffs in Rex tabs backed by isolated `git worktree` checkouts, inspect each diff in a side-by-side pane, and commit only after explicit human approval. Answer in the user's language.

## Check prerequisites and session

This workflow requires the `rex` CLI. Check availability and locate the target session with `rex whoami --json`, `rex ls --json`, and `rex session inspect --json`.

- If `rex` is unavailable or not running, disclose the limitation and use [swarm](../swarm/SKILL.md) for in-process parallel subagents instead of fabricating Rex dispatch.
- Identify the Rex session that belongs to the task (`$REX_BLOCK` when inside Rex, or an explicit session name/ID). Confirm with the user if uncertain.
- Before launching concurrent workers that might share mutable state outside their worktrees, read [separate before serializing shared state](../principle-separate-before-serializing-shared-state/SKILL.md).

## Prepare numbered handoffs

Break the approved plan into disjoint, human-reviewable handoffs numbered sequentially (`T1`, `T2`, ...). Each handoff brief must be self-contained and define:

- Exact scope, owned files or module boundaries, and dependencies.
- Isolated `git worktree` path and branch plan.
- Required verification checks and where to write a short completion handoff report (e.g., a scratch handoff file).
- Strict boundary: **do not commit and do not push**; leave all changes unstaged in the worktree for human review.

Use the coding CLI and model requested by the user (or confirm the default before launching); never assume or hardcode an unavailable CLI or vendor model name.

## Dispatch in Rex

For each parallelizable handoff (`T1`, `T2`, ...):

1. **Create one Rex tab per handoff** in the target session and launch the agent:
   - `rex window new <label> -s <session> -c <worktree-or-repo-dir> --json -- <agent-command>`
   - Ensure the agent creates or operates inside its assigned `git worktree` before editing.
2. **Open a right split for live diff review** once the worktree directory exists:
   - Capture the tab's primary pane block ID from `rex window new --json` (or `rex window inspect <window-id> --json`).
   - Run `rex split -b <block-id> --split=right -c <worktree-dir> -- <diff-command>`, preferring `hunk diff` when installed (check `command -v hunk`) and falling back to a watch/diff command such as `git diff` or `git status` when unavailable.
3. **Avoid interrupting the user's focus unnecessarily** when launching multiple tabs (use `--focus=false` where appropriate) and track window/block IDs for every dispatched handoff.

## Review inbox and approval loop

Monitor worker progress (via `rex capture` or checking their report files) and present a compact inbox (`T1`, `T2`, ...) showing status, checks run, summary of changes, and Rex tab IDs.

Wait for explicit user approval per handoff (for example, approving `T2`). For each approved handoff:

1. **Collect the handoff report** from the worker (have it write the summary and notes to a file if it has not already).
2. **Run optional quality gates** when warranted or requested: [simplify diff](../simplify-diff/SKILL.md) to trim excess diff code or [interrogate](../interrogate/SKILL.md) for adversarial review.
3. **Commit to the target branch or place** specified in the handoff or by the user, following [incremental commits](../incremental-commits/SKILL.md) (plain human-friendly commit messages, no co-author trailer, no `git push` unless requested).
4. **Clean up only after changes are safely committed:** close the Rex tab (`rex window close <window-id>`) and remove the temporary `git worktree`.

When reading worker reports reveals follow-up improvements or new subtasks, list them clearly and dispatch follow-up handoffs only within the user's authorized scope.
