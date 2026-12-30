---
name: guard-marker-callsite-review
description: "Review a fix that passes a private marker flag to get through a guarded command façade. Use when a wrapper rejects a command shape unless the caller passes an internal marker keyword, when a regression test asserts the marker on an injected runner, or when a fix adds the marker at one call site."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - guard-marker
  - facade
  - keyword-argument
  - marker-consumption
  - regression-test
  - mutation-check
  - pr-review
  - command-shape
---

# Review a guard-marker call-site fix

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Verify that a call site marks a guarded command correctly, that the guard consumes the marker, and that the regression fails without the fix. |
| **Outcome** | The call-site fix, marker consumption, sibling call sites, and test non-vacuity were verified in a read-only review. |

## When to Use

- A guarded façade rejects a raw command shape unless the caller passes a private marker keyword.
- A fix adds that marker at one call site and adds a regression test.
- A regression test injects a fake runner and asserts the marker keyword on the fake.
- A typed dispatcher or several builders produce the same guarded command shape.
- You must state whether the regression protects the reported failure.

## Verified Workflow

### Quick Reference

```bash
# 1. Exercise the real façade and patch only the lowest raw executor.
#    Assert: guard accepts the call, executor kwargs lack the marker,
#    and argv has no marker token.
# 2. Extract the exact reviewed head to a scratch copy.
git archive <sha> | tar -x -C <scratch>
# 3. Remove the marker line in the scratch copy and rerun the focused test.
#    It must fail. Restore the line. It must pass.
```

### Trace the marker through the guard

1. Find the guard that raises on the command shape. Confirm the shape check
   matches the argv that the call site builds.
2. Confirm the guard removes the marker keyword before the raw executor call.
   A `pop` with a default is correct. A read without removal forwards the
   keyword to the executor.
3. Confirm each intermediate transport forwards its keyword arguments without
   change. The guard then owns marker removal.
4. Confirm the call site uses the guarded façade by default. A class with
   multiple base classes can take the runner from a different base class.
   Check the method resolution order.

### Prove acceptance and no forwarding

An injected fake runner receives the marker, because the call site passes it
before the guard runs. That test proves the call-site contract. It does not
prove that the real guard accepts the call, or that the raw executor does not
receive the marker.

Run the production façade with only the lowest raw executor patched. Assert
three points:

- The call returns without the guard error.
- The executor keyword arguments have no marker key.
- The executor argv has the expected tokens and no marker token.

This probe also finds a guard that pops the marker but rejects another control
keyword on the same call path.

### Enumerate all builders of the guarded shape

Search the whole layer for each builder of the guarded command shape. Do not
check only the fixed call site. For each builder, confirm that it either marks
the call internal or uses the typed dispatcher that marks it. State the
enumeration in the review.

### Prove that the regression is not vacuous

Run the new test at the exact reviewed head. It must pass. Then remove the
marker at the call site in a scratch copy of that head and rerun the same test.
It must fail. This result proves that the test detects the reported defect.

Use a scratch copy from `git archive`, or an isolated worktree. Do not change
the reviewed checkout. Remove the scratch copy after the check.

If the test passes with the marker removed, the test is vacuous. Do not report
the fix as verified.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Accepted the new injected-runner test as proof of guard acceptance | The fake runner never executes the guarded façade, so a rejection or a forwarded marker stays unseen | Run the real façade with only the raw executor patched |
| 2 | Checked only the fixed call site | A different builder of the same guarded command shape can stop with the same guard error | Enumerate all builders of the guarded shape |
| 3 | Read the marker assertion as proof that no argument leaks to the executor | An intermediate layer can forward the marker when the guard does not pop it | Assert raw executor kwargs and argv directly |
| 4 | Edited the reviewed checkout to remove the marker for the non-vacuity check | The reviewed tree can stay changed or carry a partial edit | Do the mutation in a scratch copy of the exact head |

## Results & Parameters

### Expected Output

- The focused regression passes at the reviewed head.
- The same regression fails after marker removal in the scratch copy.
- The real-façade probe returns success.
- The raw executor kwargs have no marker key.
- The raw executor argv has no marker token.

### Scope Limits

- A passing injected-runner test is call-site evidence only.
- A class default runner comes from the method resolution order, not from the
  nearest class by file name.
- If the real-façade probe cannot run, report that limit and report the
  verification as local call-site evidence only.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python automation codebase | Read-only review of a one-line guard-marker fix | The focused regression passed at the reviewed head, failed after marker removal in a scratch copy, and the real façade consumed the marker without forwarding. |

## References

- [Non-vacuous regression guards](testing-non-vacuous-regression-guards-behavior-unchanged.md)
- [PR review evidence discipline](agents-pr-review-evidence-discipline.md)
- [Exact argv admission at the subprocess boundary](tooling-command-admission-exact-argv-boundary-enforcement.md)
