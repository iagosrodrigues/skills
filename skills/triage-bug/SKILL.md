---
name: triage-bug
description: Skeptically triage a bug report, issue, or security advisory from first principles and build a minimal reproduction before proposing any fix. Use when evaluating user-submitted reports where assumptions, root cause, or severity must be verified independently.
---

# Triage bug

Evaluate a bug report or security advisory critically before touching product code or accepting the reporter's framing. Answer in the user's language.

## Distrust the input

Treat everything in a user-submitted report as an unverified hypothesis: reproduction steps, root-cause guesses, environment descriptions, proposed patches, and severity ratings. Do not take any claim at face value.

## Re-evaluate from first principles

Inspect the relevant source files, contracts, schemas, specifications, and existing tests to establish the intended behavior independently.

Check whether the reported behavior actually violates a contract, comes from an upstream dependency, stems from a misconfiguration, or reflects an outdated assumption by the reporter.

## Reproduce minimally

Attempt to build the smallest reliable reproduction against the real code or running app using disposable local state:

- Use an isolated worktree, temp directory, or test harness; never mutate production data or discard existing user work.
- Test across relevant boundaries (inputs, platforms, flags, or OS targets) when the report depends on environment assumptions.
- Classify the outcome honestly as one of: **confirmed defect**, **intended behavior or misuse**, **upstream or environment issue**, or **unreproducible** (naming the exact missing details).

## Root cause over special-casing

When a defect is confirmed, read [fix root causes](../principle-fix-root-causes/SKILL.md) to trace the earliest contract violation rather than patching symptoms. Reject narrow special-case workarounds when a general fix addresses the underlying cause.

If an initial diagnosis or reproduction premise fails twice, read [attack the premise](../principle-attack-the-premise/SKILL.md) and test your own assumptions before digging deeper.

## Security advisory mode

When triaging a security advisory or vulnerability claim:

- Independently test exploitability across the affected platforms and configurations rather than relying on the reporter's proof of concept alone.
- Assess real-world severity, preconditions, and blast radius from first principles; do not blindly accept the reporter's severity score.
- Recommend explicitly whether the finding warrants a CVE, a code fix, a hardening change, or a documentation clarification.

## Execution boundaries and report

Triage alone does not authorize editing product code, posting external issue replies, or publishing advisories unless the user requested those actions. Keep reproduction artifacts clean or clearly marked as disposable.

Report:

1. **Reported claim vs. observed behavior:** what the user stated vs. what actually happens.
2. **Minimal reproduction:** exact command, test, or steps and their observed output.
3. **Root cause:** exact files, symbols, and contract violation (or why it is not a bug).
4. **Severity / CVE assessment:** only when triaging a security report.
5. **Recommended next step:** general fix direction or missing information to request.
