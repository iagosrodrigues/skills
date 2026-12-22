---
name: incremental-commits
description: Split completed work into stacked, incremental, human-reviewable commits with clear commit messages. Use when a diff or branch needs to be organized into coherent commits without pushing or adding co-author trailers.
---

# Incremental commits

Organize completed changes into stacked, reviewable commits on top of each other without losing or altering working-tree behavior. Answer in the user's language.

## Inspect and plan commits

Run `git status` and inspect the full diff (`git diff` and `git diff --cached`). When asked to split existing unpushed commits on a feature branch, inspect `git log` against the base branch first and confirm before rewriting any commit history.

Plan the commit stack using [sequence verifiable units](../principle-sequence-verifiable-units/SKILL.md):

- Break the work into logical, incremental commits stacked in dependency order.
- Avoid tiny, noisy micro-commits and avoid one mega-commit. Each commit should ship a coherent piece a human can review in isolation.
- Prefer keeping the tree buildable and tested at each commit boundary where practical.

## Stage safely

Preserve unrelated user edits in the working tree. Use selective staging (`git add <path>` or `git add -p`) so each commit includes only its planned changes.

Never run `git reset --hard`, discard uncommitted user work, or run `git push --force` unless explicitly authorized.

## Commit message rules

Write commit messages that are direct, accurate, and easy for a human to scan:

- Explain **what** was done and **why** in plain language.
- Avoid jargon, semicolons, and em-dashes.
- Include benchmark numbers only when relevant **and already run** as part of the task; do not invent numbers or run unrequested benchmarks just for the message.
- Include issue, PR, or specification references when relevant.
- Follow established repository prefix conventions (such as Conventional Commits) when present, unless the user specifies otherwise.
- Do **not** add a `Co-Authored-By` trailer unless the user explicitly asks for one.
- Do **not** run `git push` unless explicitly requested.

## Verify and report

After creating the stack, run `git log --oneline -n <count>` and `git status` to verify the resulting commits and confirm what remains in the working tree.

Report each created commit (short SHA and subject), the scope of files it covers, any checks run, and any edits intentionally left unstaged.
