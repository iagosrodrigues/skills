---
name: simplify-diff
description: Run a focused post-implementation pass over the current diff to achieve net less code while preserving behavior. Use before committing to strip overdefensive checks, one-off helpers, and redundant tests; reporting no worthwhile simplification is a valid outcome.
---

# Simplify diff

Do a tight, behavior-preserving pass over the current diff to remove unnecessary code. Leave untouched code alone. Answer in the user's language.

## Scope the pass

Read repository instructions and inspect `git status` and `git diff` (staged, unstaged, or the requested branch diff against its base). Preserve existing unrelated user changes.

Limit edits to the active diff and the callers or tests it directly touches. Do not turn a post-implementation cleanup into a repository-wide refactor; when broader structural work is needed, route to [code gardening](../code-gardening/SKILL.md).

## Targets to simplify

Look for changes that result in genuine net less code without losing clarity or safety:

- **Overdefensive validations:** checks on invariants already guaranteed upstream, or guards around conditions that naturally produce acceptable errors downstream. Read [boundary discipline](../principle-boundary-discipline/SKILL.md) before removing a guard at a real trust boundary.
- **Speculative abstractions and one-off helpers:** overly generalized functions, unused configuration hooks, or tiny single-use helpers that force a reader to jump around without clarifying intent. Apply [laziness protocol](../principle-laziness-protocol/SKILL.md) and [minimize reader load](../principle-minimize-reader-load/SKILL.md).
- **Redundant or low-value tests:** duplicate assertions covering the same contract, or brittle tests coupled to internal structure rather than observable outcomes. Consult [test behavior, not implementation](../principle-test-behavior-not-implementation/SKILL.md).

## Accept no-op

There may be nothing worthwhile to simplify. If no edit makes the diff genuinely shorter and clearer without weakening contracts, state that clearly and leave the files untouched. Never churn code stylistically just to produce a diff.

## Verify and report

After any simplification edit, run focused checks on the affected behavior using [prove-it-works](../prove-it-works/SKILL.md). Do not weaken assertions or delete failing tests to claim a cleanup.

Report:

- Whether simplifications were applied or none were warranted.
- Net line change across the simplified files and why each removed element was redundant.
- Checks run on the final state and their observed results.
