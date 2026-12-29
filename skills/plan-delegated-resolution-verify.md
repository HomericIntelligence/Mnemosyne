---
name: plan-delegated-resolution-verify
license: BSD-3-Clause
description: "Verify a plan's claims that a delegated mechanism resolves or mitigates its work: an acceptance criterion resolved by a dependency plan's deletion, an obsolete criterion half, or a named operational workaround. Use when: (1) a plan lands after a sibling plan and marks one or more acceptance criteria resolved by that dependency, (2) the dependency plan deletes every instance of a check that the criterion asks to consolidate, (3) a criterion half or test half is declared obsolete because the dependency removes the code path that can raise the condition, (4) a plan or sequencing contract names a command or offline path as the workaround for a path that stays broken, or (5) a plan asks review to ratify a declared deviation or resolution instead of a plan step."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - plan-review
  - plan-sequencing
  - resolved-by-dependency
  - acceptance-criteria
  - obsolete-criterion
  - deletion-resolution
  - workaround-verification
  - argument-guard
  - precondition-verification
  - affected-class
  - delegated-resolution
---

# Plan Delegated Resolution and Workaround Verification

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a plan's delegated claims hold: an acceptance criterion resolved by a dependency plan, an obsolete criterion half, or a named operational workaround. |
| **Outcome** | Operational review rule from one independent plan review. The review accepted a deletion-resolved criterion after it verified the dependency issue and plan, and found a workaround whose argument guard excluded the affected class. |

A plan can delegate a requirement instead of implementing it. It can state that an earlier plan removes the check that a criterion targets, that a test half is obsolete because its code path goes away, or that a command is the workaround until the change lands. Each claim names a delegate: another plan, a deleted code path, or a command. Confirm that the delegate covers the affected case at its own precondition. Do not accept the claim because the named symbol, branch, or sibling plan exists.

## When to Use

- A plan states that it lands after a sibling plan, and marks one or more acceptance criteria "resolved by" that dependency.
- The dependency plan deletes every instance of a check, and the criterion asks for one shared helper or one documented opt-in instead.
- A plan declares a criterion half or test half obsolete because the dependency removes the code path that can raise the condition.
- A plan or sequencing contract names a command, offline path, or procedure as the workaround for a path that stays broken until the change lands.
- A plan asks review to ratify a declared deviation, a resolution, or an obsolete criterion instead of a plan step.

## Verified Workflow

### Quick Reference

```text
resolved-by claim  -> read the dependency issue's own acceptance criteria and the dependency plan's step
                      prove: removal is required by the dependency issue;
                             the step names the symbol and every call site;
                             no instance of the checked behavior remains on the criterion path
workaround claim   -> read the command handler and its argument or eligibility guards
                      prove: the affected class (role, credential class, object kind, mode)
                             reaches the workaround branch; a branch or flag hit is not proof
obsolete test half -> prove: no code path can raise the condition after the dependency lands
                      record: an explicit finding with a disposition, not silent acceptance
verdict            -> accepted and conditional on dependency order, partial, or blocking
```

### Suggested Approach

1. **Read the normative requirement map first.** Compare each mapped criterion with the issue's acceptance criterion text. Grade against the map and the code you read. A rationale sentence can mislabel a criterion or describe two separate checks as sharing one validator. Treat that as a non-blocking note unless it changes a step.

2. **For a criterion declared resolved by a dependency plan:**
   - Read the dependency issue's own acceptance criteria. Confirm that the dependency requires the removal or deletion. A removal that the dependency issue does not require is an invented justification, not a resolution.
   - Read the dependency plan's owning step. Confirm that it names the exact symbol and every call site. Search each call site in the tree. A step that names one site beside several live call sites leaves the criterion unresolved.
   - Test the criterion's intent against the dependency's result. When the criterion asks for one shared helper plus a single opt-in to stop drift, and the dependency deletes every instance of the check, the consistency intent holds with zero instances. Deletion is a valid resolution. Do not demand dead machinery, and do not call it a scope dodge. If a path still enforces the check, the resolution is incomplete: raise a blocking finding.
   - Require the plan to declare the sequencing contract. Record the resolution as accepted and conditional: the dependency must land first.

3. **For a declared obsolete criterion half or test half:**
   - Confirm that no code path can raise the condition after the dependency lands. For a tolerated platform error, search for the call that raises it.
   - Confirm that the plan declares the deviation and asks for ratification. Do not demand a test for a path that no longer exists.
   - Record the deviation as a finding with one explicit disposition. Accept it under the stated arms, or require a named test. Do not accept it silently.
   - If the author makes the half obsolete by a mechanism change rather than a removal, require the half to return to live scope with a named test.

4. **For a named workaround or mitigation:**
   - Read the workaround command or handler in the tree. Find the argument guard or eligibility branch that decides whether the affected class can use the workaround.
   - Confirm that the affected class reaches the alternate branch. A guard that refuses the affected class, for example an offline branch that accepts only one key kind, limits the workaround to the admitted classes.
   - Set severity by effect on the plan. An inaccurate operational note with no dependent step is non-blocking. Report it with the exact guard. A plan that relies on the workaround for validation or rollout has a blocking defect.

5. **Keep the verdict tied to the delegate's evidence.** Cite the dependency issue criterion, the dependency plan step, and the tree search or guard that proves or contradicts each claim. Leave the claim as unverified when you cannot read the delegate.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Reject a deletion-resolved criterion as a scope dodge | Demanded the helper that the criterion named, because the plan contributed no step for it | The dependency issue's own acceptance criterion required removal of every instance of the check, and the dependency plan named the helper and all three call sites. The deleted check removed the drift surface that the criterion targeted | Verify the dependency issue's acceptance criteria and the step's call-site coverage before you call a deletion a dodge |
| Accept a resolved-by criterion from the dependency summary | Took the sibling plan's removal summary as proof that the criterion is closed | A removal step can name one site while other call sites remain on the criterion path | Search every call site in the tree. The resolution holds only when no instance remains |
| Accept a workaround from a branch search | Found the offline issuance call in the command handler and accepted the stated workaround | The handler's argument guard refused every non-service key, so the broken ordinary-user path stayed without a workaround | Read the argument guard for the affected class. A present branch or flag is not proof that the class reaches it |
| Treat a declared deviation as silent closure | Marked an obsolete test half as covered because the plan said the code path goes away | A declared deviation is a gap for explicit disposition, not a closure. An accepted criterion needs a recorded answer | Record the deviation as a finding, confirm the raised path is removed, and state the disposition |
| Trust the plan's description of shared structure | Graded the plan as already consolidated because its prose said two checks share one validator | The two checks had separate clause lists and shared only an identity-comparison helper. The step still had one consolidation to make | Read both sites. Grade against the normative requirement map and the code, not the rationale prose |

## Results & Parameters

| Claim | Required evidence | Verdict |
| ------- | ------------------- | --------- |
| Criterion resolved by a dependency plan | Dependency issue requires the removal; dependency plan names the symbol and every call site; no instance remains on the path | Accepted, conditional on the declared dependency order |
| Dependency plan names only part of the sites, or another path keeps the check | A live call site on the criterion path at the review base | Blocking finding |
| Obsolete criterion half or test half | No code path raises the condition after the dependency lands; the plan declares the deviation | Finding with an explicit disposition |
| Named workaround or mitigation | Command guard admits the affected class | Accepted; otherwise partial (non-blocking unless a step depends on it) |

### Expected Output

- One verdict per delegated claim: accepted and conditional, partial, or blocking.
- One explicit disposition for each declared deviation or obsolete criterion.
- Non-blocking notes separated from blocking findings, each with its evidence.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private service repository, independent plan review | One round review of an issue plan that declared it lands after a sibling plan and marked criteria resolved by that dependency | Read-only: the plan text, the dependency plan, both issue bodies, the cited source ranges, and the workaround command handler were inspected; no test ran. Supporting detail is in [notes](./plan-delegated-resolution-verify.notes.md) |

## References

- [plan-review-strict-rubric-iteration](plan-review-strict-rubric-iteration.md) — requirements-map, locator, and amendment-rebinding checks.
- [planning-removal-scope-all-expressers](planning-removal-scope-all-expressers.md) — removal scope and all expressers of a refusal.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — premise verification and overtaken-by-events disposition.
- [deprecated-api-removal-plan-review](deprecated-api-removal-plan-review.md) — operator-facing removal plans and workaround procedures.
- [testing-retired-lever-inertness-guard](testing-retired-lever-inertness-guard.md) — proof for a retired runtime lever whose branches are already absent.
