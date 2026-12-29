---
name: bounded-verification-scope-receipt
description: "Execute and report a verification request that fixes an exact revision, an explicit command list, and named exclusions. Use when a read-only test agent must preserve known failures, separate a known blocker, and avoid a full-suite or completed-scope claim."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [testing, verification, scope, exact-head, known-failure, evidence, reporting]
---

# Bounded Verification Scope Receipt

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Run only the requested verification, preserve its first results, and report what the evidence does and does not prove. |
| **Outcome** | Operational. A read-only verification run kept its exact source binding, ran the requested checks once, reported a separate known blocker as RED, and made no broader completion claim. |

## When to Use

Use this rule when a request fixes one or more of these conditions:

- The verification must run at one exact Git head.
- The requester supplies exact commands, test selections, environment settings, or working-directory rules.
- The request names failures that must not be retried or diagnosed.
- A known blocker must stay separate from the checks that are expected to pass.
- The request forbids edits, a broad profile, a full-suite run, live actions, or another side effect.
- The final report must state whether the requested scope is complete.

Do not use this rule when the requester asks for diagnosis, repair, a baseline comparison, or a broader validation campaign. Those requests change the verification scope.

## Verified Workflow

### Quick Reference

```bash
# Bind the source before testing.
git rev-parse HEAD
git status --porcelain=v1

# Run each requested command once. Record its exit code and complete result.
<requested-command-1>
<requested-command-2>

# Run a separately named known blocker once when the request requires it.
<known-blocker-command>

# Confirm that the read-only run did not change the binding.
git rev-parse HEAD
git status --porcelain=v1
```

Do not put `set -e` around separate checks when the report needs each result. A nonzero result is evidence, not a reason to stop the remaining requested commands unless the request says so.

### Suggested Approach

1. **Bind the source first.** Read the exact head and the cleanliness form that the request names. If either does not match the request, stop before testing and report the mismatch.
2. **Treat the command list as a contract.** Run each command as written. Do not add flags, change the interpreter or environment, combine commands, select more tests, or retry a failure that the request places outside the run.
3. **Preserve first results.** Record the command, exit code, pass or fail count, and the failure identity for each check. A warning does not change a passing exit code unless the request makes warnings decision-relevant.
4. **Keep known classifications separate.** If the requester already classified a failure as a baseline failure or known blocker, do not diagnose, repair, or rerun it. Run the named blocker only when the request names it, and report its result as a separate section.
5. **Use the narrowest completion language.** A passing selection proves only that selection. A silent exit code of zero is evidence for that command, not for adjacent tests or for the full suite. State that no full-suite or full-CI claim is made when those runs were not requested.
6. **State incomplete scope plainly.** When a named blocker fails, the requested scope is incomplete even if every other requested check passes. Do not call the work verified, ready, or complete on the strength of the passing subset.
7. **Confirm the unchanged binding afterward.** Read the head and cleanliness again. Report that the read-only run left them unchanged, or report the difference without hiding it.
8. **Name excluded actions as unperformed.** If the request excludes live, release, deployment, or other side-effecting actions, state that they were not performed.

### Decision Branches

| Observation | Required report |
| --- | --- |
| Head or clean-worktree precondition fails | Stop before tests; report the mismatch and do not run the command list. |
| A requested command passes | Report its exact count and exit code; do not extend the claim. |
| A requested command fails and is not excluded | Report RED with its exact identity and count; do not infer scope completion. |
| A named known blocker fails | Report it separately as RED; do not retry, edit, or merge it into the passing results. |
| An excluded failure is listed by the requester | Do not run it; state that it was not retried. |
| A check produces no output but exits zero | Report exit code zero as the check result; do not treat silence as a pass for another check. |
| All requested checks pass | Report completion of the requested scope only; do not claim full CI or production readiness. |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The direct read-only run followed the exact command contract and preserved each first result. | N/A | No retry or scope expansion was needed. |

## Results & Parameters

### Configuration

```text
source binding: <exact-head>
cleanliness check: <requested-status-command>
commands: <exact requested commands, run once each>
known blocker: <separate command, when requested>
excluded failures: <listed failures that must not run>
excluded side effects: <live, release, deployment, or other actions>
```

### Expected Output

- The exact head and the initial clean-worktree result.
- One result section per requested command, with exact counts and exit codes.
- A separate RED result for a named known blocker.
- A statement that excluded failures were not retried.
- A statement that no full-suite or full-CI result was produced when those runs did not occur.
- A scope verdict: complete for the requested scope, or incomplete with the reason.
- The final head and clean-worktree result after the read-only run.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| A software repository | Read-only exact-head verification with an explicit command list and one named known blocker | The selected tests and documentation check passed; the known blocker failed separately; the report stated that the scope was incomplete and that no full-CI or live action occurred. |

## References

- [verification-evidence-audit](verification-evidence-audit.md) — match evidence to the tested revision and claim.
- [local-failure-set-baseline-diff](local-failure-set-baseline-diff.md) — compare failure sets when a baseline comparison is in scope.
- [testing-shared-host-env-pinning-and-baseline](testing-shared-host-env-pinning-and-baseline.md) — pin shared-host environments and classify host failures.
