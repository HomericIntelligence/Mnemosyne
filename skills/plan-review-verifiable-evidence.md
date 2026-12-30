---
name: plan-review-verifiable-evidence
description: "Map each acceptance criterion of a reviewed plan to evidence and to an owner, grade the criterion E, G, or X, and issue the verdict as one final label line."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [plan, review, acceptance, evidence, grade, gate]
verification: verified-local
---

# Plan Review Verifiable Evidence

This unit grades a plan review. Every acceptance criterion of the plan
must carry evidence and an owner. A test that does not exist yet is
evidence of intent, not evidence of the result.

Verdict lines are treated as truth. The final line of a review reply is
exactly one of the following two labels:
state:plan-go
state:plan-no-go

No other entry, summary, or conclusion may follow the label line.

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Grade each acceptance criterion of a reviewed plan as E, G, or X, with an owner, then issue the verdict label line. |
| **Outcome** | Operational. One review of a qualification-lane plan mapped every acceptance criterion to a gate owner, to a present proof, or to an unknown (X) class. |

## When to Use

- When a reviewed plan depends on acceptance evidence that the
  repo cannot itself produce, for example a site lane, a fresh gate, a
  digest receipt owned by another issue, or a cleanup path.
- When a plan claims that repository tests prove a behavior that
  the repository evidence does not demonstrate.
- When a review must separate graded evidence from stated intent.

## Verified Workflow

### Steps

1. Copy the plan acceptance block verbatim into a table, one row
   per criterion.
2. For each row, obtain the evidence or prove: 
   - in-tree: a test file or a run command, 
   - external: a gate owner named, 
   - later: a check scheduled for a future date.
3. Grade each row: 
   - E if the evidence is present, 
   - G if the evidence is a gate with a named owner, 
   - X if there is no evidence and no named owner.
4. Emit the verdict from the table: 
   state:plan-go only when every row is E or G. 
   state:plan-no-go as soon as any row is X.
5. The label line is the verdict line of the review answer; no
   summary follows it.

### Common Findings

| Finding | Lesson |
| --- | --- |
| Missing file: a test claim without the file name | Do not grade the row E without the file:line path. |
| Gate without owner | A gate row without a named owner is X. |
| Claim substitute for evidence that is not runnable | Record the row as X when the check cannot be run in this environment. |
| Non-existing coverage: tests skipped as reference | Play the check count of the row and compare it with the plan. If the coverage claim does not match the described tests, raise a finding. |

### Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Wrote a row for a claim of tests | The row showed 'we have tests' without a file name | No test existed in the tree at review time | Grade E only when the test has a name and a run |
| Came to a gate with only | The gate claimed an owner, but the name was not present in the plan | The owner had no accountable name, so the gate could not be delivered | A G row requires the owner name in the plan |
| Marked a row X with no owner | The author wrote 'will be delivered' and gave no owner | No owner means no one can prove it | Rows without an owner must stay X |

## Results & Parameters

* Rows: one per acceptance criterion, in the order of the issue.
* Grades accepted: E, G, X.
* Owner: a named person or issue does not need to be added to the
  code; the owner appears in the row only for X and for gate rows.
* Verdict line format is fixed: state:plan-go or state:plan-no-go.
* On the final line the label is alone.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A review task of this asset | Issue review with 8 acceptance criteria | All 8 rows were graded; the verdict was state:plan-go because the gate rows had named owners and E rows had file paths. |

## References

- plan-review-strict-rubric-iteration — the counterpart rubric for plan reviews.
- blocked-probe-pinned-evidence-substitution — when the probe cannot run, do not weaken the evidence.

