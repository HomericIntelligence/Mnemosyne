---
name: plan-review-sibling-overlap-adjudication
description: "Adjudicate two same-wave issue plans that share files, functions, or tests during plan review. Use when an epic sequences a plan before a sibling plan, when either plan edits a shared function or shared test module, when the sibling claims a test stays green without edits, or when an unrecorded overlap needs a blocking or non-blocking severity decision."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - plan-review
  - issue-review
  - sibling-overlap
  - same-wave
  - epic-sequencing
  - hunk-separation
  - shared-tests
  - nonblocking-suggestion
  - interface-compatibility
  - rebase-risk
---

# Plan Review: Adjudicate Same-Wave Sibling Plan Overlap

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether two same-wave issue plans that touch the same files, functions, or tests are independently implementable under the epic's order, and select the correct finding severity for an overlap that a plan does not record. |
| **Outcome** | One independent round-1 plan review mapped both plans' regions at the common base, confirmed that the plans merge cleanly in the epic's order, and recorded the missing cross-reference as one non-blocking suggestion. The verdict stayed GO. |

File-level overlap is a question to measure, not an automatic blocker. Two plans that edit one
file can merge cleanly when their hunks are separated, their call sites stay compatible, and
their shared test edits preserve the assertions each plan relies on. Two plans that edit one
function can also conflict when they change the same hunk, the same symbol contract, or the
same existing test expectation.

## When to Use

- You review an issue plan and a sibling planned change in the same wave or epic edits the same
  files, functions, or tests.
- The epic plan declares an order between the plans, or declares that they are independent.
- The sibling plan states that a shared test stays green without edits, or depends on a shared
  renderer, helper, or data symbol.
- An overlap exists and you must choose between a blocking finding and a non-blocking suggestion.
- Both plans are bound to one common base commit and neither is merged yet.

## Verified Workflow

### Quick Reference

```text
1. Bind both plans to the common base commit and read the epic's declared order.
2. Map every edit region of both plans: file, line range, symbol, test name.
3. Measure the gap between the closest regions; look for the same hunk, the same existing test
   body, or the same symbol contract.
4. Check three compatibility controls:
   - shared-test claim: does each plan preserve the assertions the sibling relies on?
   - call-site compatibility: is a new parameter keyword-only with a default, and is no
     removed or renamed symbol still used by the sibling?
   - new output: does added output change a set that the sibling asserts?
5. Separated regions + compatible controls + declared order
   -> independently implementable; unrecorded overlap = minor suggestion.
6. Same hunk, contradictory shared-test edit, or incompatible contract
   -> required finding: reconcile the design or record the sequencing.
```

```bash
# Map one plan's edit regions to base lines (read-only)
git show <base>:<path> | nl -ba | sed -n '<start>,<end>p'

# When the sibling already has a branch, measure its regions
git diff <base>..<sibling-branch> -- <path>
```

### Suggested Approach

1. **Bind both plans to one immutable base commit.** Read the epic plan and the sibling plan
   at that base. Record the declared order and both declared scope sets. A sibling plan bound
   to another base cannot supply line evidence.
2. **Inventory both edit regions.** For each plan, list the exact file, line range, symbol, and
   test name it changes. In one function, a signature, a filter line, a rendering block, a CSS
   rule, and a route body are separate regions. In one test module, four edited tests and new
   appended tests are separate regions from new appended tests alone.
3. **Measure the gap and check for real overlap.** Non-adjacent hunks in one file or function
   merge in either order; a gap of a few lines is not a conflict. Real overlap is the same
   hunk, the same existing test body, or the same symbol contract.
4. **Check the shared-test claim.** When the sibling says a shared test stays green without
   edits, list the assertions it relies on (for example pill, link, header, or cache-header
   assertions). Confirm that this plan changes only other parts of that test, such as
   query-shape fixtures, and keeps the relied-on assertions. A plan that removes or changes
   those assertions makes the sibling claim false.
5. **Check call-site compatibility.** A new keyword-only parameter with a default keeps
   existing renderer and test call sites valid. A removed constant, a renamed symbol, a
   required parameter, or a changed return shape breaks the sibling plan's calls and tests.
   Grep the symbol at base; every consumer must belong to one plan.
6. **Check new output against the sibling's new assertions.** If the sibling asserts a link
   set or a text set from a shared renderer, confirm that this plan's added output does not
   change that set. An informational card without links does not change a link assertion; a
   new link or a new heading could.
7. **Choose the severity from the evidence.**
   - Separated regions, compatible controls, and a declared epic order mean the plans are
     independently implementable in that order without mutual rebase work. Record the
     unrecorded overlap as a minor suggestion: name the sibling plan and the order in one
     sentence of the plan's risks or dependency section.
   - The same hunk, one existing test edited with contradictory expectations, an incompatible
     shared symbol, or an overlapping contract change with no declared order is a real
     conflict. Raise a required finding to record the sequencing or reconcile the design.
   - File-level overlap alone supports neither result. Measure before you judge.
8. **Keep the review boundary.** Do not ask this plan to implement the sibling change or to
   wait for it. The question is only whether this plan is independently implementable under
   the declared order.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Treat a shared file as an automatic blocker | Considered a required finding because both plans edit one module and its test file | The edit regions were separated hunks in one function plus disjoint test edits; the plans merge cleanly in the declared order, so a blocker would be a false finding | Measure regions, symbols, and tests at the common base before you judge overlap |
| Judge the overlap from the scope lists | Compared the two plans' declared paths only | One shared function held two separate regions, and the shared test module held four edited tests plus additive new tests; a path list cannot show a conflict or its absence | Map the exact edit regions and test names for both plans |
| Read the sibling's unchanged-test claim as a formality | Accepted the claim without listing which assertions the sibling relies on | The plan edited that same test's query-shape fixtures while keeping its pill and cache assertions; a different edit could remove a relied-on assertion and invalidate the claim | List the sibling's relied-on assertions and confirm the edit preserves them |
| Treat any signature change as a call-site break | Assumed a new parameter in the shared renderer breaks the sibling's renderer call sites | A new keyword-only parameter with a default leaves existing call sites valid, so the sibling test still runs | Check the parameter kind and default, not only the signature line |

## Results & Parameters

### Decision Table

| Evidence at base | Judgement | Finding |
| --- | --- | --- |
| Non-overlapping hunks in shared files or functions; keyword-only defaulted parameter; additive tests; preserved shared-test assertions; declared order | Independently implementable in the declared order; no mutual rebase work | Minor, suggestion (non-blocking): record the sibling and the order in one sentence |
| Same hunk; one existing test with contradictory expectations; removed or renamed shared symbol; required parameter; changed shared return shape | Real conflict | Required: reconcile the design or record the sequencing |
| File overlap not mapped to regions | Incomplete assessment | Inspect the edit regions before you judge |

### Parameters

- **Base binding:** both plans at one immutable base commit.
- **Gap rule:** non-adjacent, non-overlapping hunks merge in either order. No numeric threshold
  is needed; a small gap between different regions is not a conflict.
- **Severity rule:** an unrecorded but safe overlap is a non-blocking suggestion. An actual
  incompatibility is a required finding.
- **Fix scope:** one sentence in the plan, in a risk, dependency, or ordering section.
- **Do not require:** implementation of the sibling change, a rebase, or a new worktree plan.

### Expected Output

- A region map for each plan: file, line range, symbol, and test name.
- The measured gap between the closest regions.
- The shared-test claim result: relied-on assertions preserved or lost.
- The call-site result: compatible or breaking, with the defaulted parameter recorded.
- One finding with the correct severity, or none when the plan already records the overlap.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Public repository issue-plan review | Independent round-1 review of two same-wave plans at one base commit that shared a dashboard renderer module and its test module | Regions mapped at base (separated hunks, closest 4 lines, non-adjacent); the sibling's unchanged-test claim checked against the plan's edit; a defaulted keyword-only parameter kept renderer call sites valid; plans judged independently implementable under the epic order; missing cross-reference recorded as one minor suggestion; verdict GO |

## References

- [sibling-pr-mutually-exclusive-design-conflict](sibling-pr-mutually-exclusive-design-conflict.md)
- [planning-cross-pr-interface-dependency](planning-cross-pr-interface-dependency.md)
- [architecture-serial-depends-on-chain-code-serial](architecture-serial-depends-on-chain-code-serial.md)
- [audit-remediation-verify-evidence-before-planning](audit-remediation-verify-evidence-before-planning.md)
- [pre-implementation-plan-review-wave](pre-implementation-plan-review-wave.md)
