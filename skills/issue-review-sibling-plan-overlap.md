---
name: issue-review-sibling-plan-overlap
description: "Adjudicate overlap between an issue plan under review and sibling plans in the same planning wave that touch the same files. Use when a reviewed plan declares sibling conflicts, when planned issues share a source file or test module, or when you must decide whether concurrent plans are independently implementable under epic wave sequencing."
category: evaluation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-review
  - plan-review
  - sibling-plan
  - planning-wave
  - file-overlap
  - shared-test-module
  - independent-implementability
  - epic-sequencing
  - risk-record
  - review-finding
---

# Issue Review: Adjudicate Sibling-Plan Overlap in a Planning Wave

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Decide whether an issue plan under review and the sibling plans of the same planning wave that touch the same files are independently implementable, and record an unrecorded same-file overlap. |
| **Outcome** | Successful. A round-1 issue-plan review found that the plan named two sibling conflicts from the tracker track text but omitted the actual same-file sibling: a plan in the same wave that edited another region of the same page renderer function and the same test function. The reviewer fetched the sibling plan and the tracker plan, compared the edited regions at the declared base, found disjoint source hunks and one shared test function under a documented wave sequence, judged the plans independently implementable, and raised the missing record as a non-blocking suggestion. Verdict: GO. |

A planning wave plans several issues against one base commit. Each plan touches files that other
plans also touch. File-level overlap alone does not show that the plans conflict, and a plan's own
risk section can name the wrong siblings. Compare the actual edited regions and test functions at
the base before you select a verdict.

## When to Use

- A review target is an issue plan, and a tracker epic plans sibling issues in the same wave.
- The plan's risk section names sibling items, or the tracker assigns sibling items to adjacent
  waves.
- Two planned issues share a source file, a function, or a test module.
- One plan updates a test function that another plan's tests rely on.
- You must decide whether an unrecorded same-file sibling is a blocking finding or a suggestion.

## Verified Workflow

### Quick Reference

| Check | Evidence to collect | Disposition |
|-------|---------------------|-------------|
| Declared sibling list | Plan risk section; tracker track text | Treat as incomplete; compare with the file-scope sweep |
| Actual sibling plans | Plan comments of issues whose plans name the same paths | Use these for the overlap decision |
| Sequencing | Tracker plan comment with wave and step order | Required for independent implementability |
| Source-region overlap | Exact function and line regions each plan edits at the base | Disjoint regions in one function: no blocker |
| Shared test surface | Test functions each plan edits or relies on | Name the shared function in the review |
| Missing same-file sibling record | Declared list against actual sibling set | Suggestion when hunks are disjoint and sequenced; blocking otherwise |

### Suggested Approach

1. Bind the base commit and read the reviewed plan. Extract its declared sibling list, its
   declared scope, and the exact functions and test functions it changes.
2. Enumerate the actual sibling plans of the wave from file scope. Read the plan comments of the
   child issues in the tracker epic and of other issues planned in the same wave that name the
   same paths. Do not trust the declared sibling list; it often copies tracker track wording and
   can name items that change another layer.
3. Fetch the tracker plan comment. Record the wave and step order. A sequence that puts one plan
   before the other turns a mechanical text conflict into a planned adaptation for the later plan.
4. Compare edited regions at the base commit, not at file granularity. Read the base file at the
   cited lines and name each region. Two plans that edit one function in different regions have
   no semantic overlap. Record the nearest adjacent hunks as a possible mechanical conflict only.
5. Classify the shared test surface. A shared test module is normal. A shared test function is the
   conflict surface: state which plan edits it and which plan relies on assertions in it that
   remain unchanged.
6. Select one outcome:
   - Disjoint source regions and a documented wave sequence: independently implementable. An
     unrecorded same-file sibling in the risk section is a suggestion finding; keep the verdict.
   - Disjoint source regions with no sequence and a shared edited test function: name the
     coordination needed as a required finding.
   - Overlapping source regions with the same behavior change, or mutually exclusive designs:
     block as an unresolved dependency or scope conflict.
7. Record the adjudication in the review visible content: sibling plans checked, edited regions,
   sequencing source, shared test function, and conclusion.
8. If the plan names sibling items that do not share the changed code and omits the plan that
   does, raise one suggestion finding to record the actual same-file sibling. Give the file, the
   function, and the shared test function as evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|-----------------|---------------|----------------|
| Trust the plan's declared sibling list | Took the risk-section sibling names as the full overlap set | The named siblings changed another layer, and the actual same-file sibling was a different plan in the same wave | Enumerate sibling plans from file scope, then compare them with the declared list |
| Block on a shared test module | Both plans edited one test file, so the reviewer considered a required finding | The plans edited different test functions; the shared function was an update target for one plan and unchanged relied-on assertions for the other | Classify the shared test function and check whether the relied-on assertions change |
| Treat a shared function as overlap without regions | Both plans named the same renderer function | The edits were in disjoint regions of the function and had no semantic interaction | Compare edited regions at the base commit, not function names |

## Results & Parameters

### Configuration

Inputs for the check:

```yaml
base_commit: <immutable base revision named by both plans>
reviewed_plan: <canonical plan comment of the issue under review>
sibling_plans: <plan comments of issues in the same wave with matching paths>
tracker_plan: <tracker plan comment with wave and step order>
```

### Expected Output

- One adjudication sentence: independently implementable, or the named conflict and its
  coordination condition.
- The sibling plans checked, with the edited regions and the shared test function when present.
- At most one non-blocking suggestion finding when the only gap is a missing sibling record under
  disjoint hunks and a documented sequence.
- A verdict that stays unchanged when the plans are independently implementable.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| A Python web application repository | Issue-plan review of a server-rendered dashboard change, one planning wave | Read-only base verification in a detached worktree; no implementation followed. See [notes](../skills/issue-review-sibling-plan-overlap.notes.md). |

## References

- [sibling-pr-mutually-exclusive-design-conflict](sibling-pr-mutually-exclusive-design-conflict.md) — the open-PR merge-conflict counterpart after implementation starts.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — re-run the plan's own count, line-range, and absent claims.
- [planning-epic-verify-live-child-state](planning-epic-verify-live-child-state.md) — verify live child-issue state before planning or completing an epic.
- [pre-implementation-plan-review-wave](pre-implementation-plan-review-wave.md) — review a tracker plan and its child issues together before implementation.
