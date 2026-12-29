---
name: issue-review-blocked-by-dependency-adjudication
description: "Adjudicate an issue-plan review when an acceptance criterion or a validation command names an artifact that does not exist at the bound base commit and another issue delivers it. Use when a plan records a blocked-by dependency, when a referenced template or structural test is absent at the base, or when a reviewer must choose between a recorded blocked-by dependency and a self-containment defect."
category: evaluation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-review
  - plan-review
  - blocked-by
  - dependency
  - deliverable
  - absent-at-base
  - scope-fidelity
  - ownership
  - wave-order
  - review-verdict
---

# Issue-Plan Review: Recorded Blocked-By Dependency With an Absent Deliverable

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether an issue plan is honest and approvable when its acceptance criteria or validation commands name artifacts that are absent at the bound base commit because a blocker issue owns them. |
| **Outcome** | Operational. One independent round-1 plan review proved the absence at the base, checked the blocker issue's deliverables and dependency declaration, rejected the self-containment option as duplicate ownership, and returned GO with nonblocking notes. |

An issue plan in a multi-issue epic or wave can bind an acceptance criterion to an artifact that a
blocker issue creates later, for example a canonical architecture template or a structural test. At
the plan's base commit that artifact is absent. The absence alone is not a plan defect, and the plan
is also not honest if it cites the artifact as present. Adjudicate the recorded dependency from the
issue requirements, the blocker issue record, and the base tree.

## When to Use

- An acceptance criterion or a validation command in a plan names a file, test, or interface that
  does not exist at the bound base commit.
- The plan declares the dependency through a blocked-by statement, a wave order, or an epic
  dependency record.
- The blocker issue is still open and can follow a different planning pipeline or format.
- You must choose between GO with a recorded dependency and a required finding that the plan is not
  self-contained.
- The plan says a validation command applies only after the blocker lands.

## Verified Workflow

### Quick Reference

```text
A recorded blocked-by dependency is legitimate when all four conditions hold:
  1. The issue's own requirements name the absent artifact.
  2. Another issue owns the artifact and lists it as a deliverable.
  3. The plan scopes the dependent command as applying after the blocker lands and
     never claims the artifact exists at the base.
  4. The dependency direction matches the blocker issue's own declaration.

Verdict: GO, with a nonblocking note when the blocker is open or carries a
non-ready planning verdict in another pipeline.

A required finding applies instead when any condition fails:
  - no issue owns the absent artifact;
  - the plan cites the absent artifact as present at the base; or
  - the plan declares a blocked-by dependency that the issue does not declare.
```

### Suggested Approach

1. Bind the base commit and prove the absence with a read-only tree query. Use a command such as
   `git cat-file -e <base>:<path>` or `git ls-tree <base> -- <dir>`. Record the base commit
   identifier and the result. The working tree is not the base tree.
2. Read the issue body, which is the requirements source. Confirm that the issue itself names the
   absent artifact in its requirements or acceptance criteria. If only the plan names it, the plan
   adds scope.
3. Read the blocker issue. Confirm that it exists, that it lists each absent artifact as a
   deliverable, and that its own dependency declaration matches the plan's direction. For example,
   a blocker that declares itself as the wave root and the blocker of the other issues matches a
   plan that declares the blocker.
4. Apply the self-containment test. Ask whether the plan could create the artifact without
   duplicating another issue's deliverable, breaking the ownership split, or expanding the declared
   scope. When the answer is no, the recorded dependency is the simpler complete option. A plan
   that copies owned deliverables to look self-contained is the defect.
5. Check the validation scoping. A legitimate plan lists the dependent command and states that it
   applies after the blocker lands. It does not claim that the command can pass at the base.
6. Record the blocker's live state as a nonblocking note when the blocker is open, uses a foreign
   plan format, or carries a non-ready planning verdict such as NO-GO. Plan review is not
   implementation authorization. Wave order controls implementation; it does not control the plan
   verdict. Do not withhold GO for an open, recorded blocker when the four conditions hold.
7. Return the verdict with the evidence. Name the verified base, each absent artifact, the owning
   issue and its deliverable position, and each nonblocking note. Do not request unrelated scope
   to remove the dependency.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | ---------------- |
| Treated the absent template and structural test as a plan defect | Raised a required finding that the plan was not self-contained because the named artifacts did not exist at the base | The issue's own requirements named those artifacts and the blocker issue owned them as deliverables; self-containment would duplicate another issue's deliverables | Apply the self-containment test before you call an absent deliverable a defect |
| Proposed local duplication of the blocker deliverables | Suggested that the plan create the template and the test itself to satisfy the acceptance criteria | It duplicates owned deliverables and breaks the wave ownership split | Choose the recorded dependency when duplication is the only alternative |
| Withheld the plan verdict until the blocker merged | Held the GO because the blocker was open and carried a non-ready verdict in another planning pipeline | Plan review does not authorize implementation; wave order controls implementation start | Record the live blocker state as a nonblocking note and keep sequencing separate from the verdict |
| Trusted the plan text for absence | Accepted the plan statement that the files did not exist yet | Absence is a base-tree fact; a later base can contain the artifact or a different path can provide it | Prove absence with a read-only query at the bound base commit |

## Results & Parameters

### Configuration

```text
inputs:
  base commit   -> the commit the plan binds
  issue body    -> requirements source; must name the absent artifact
  blocker issue -> owns the absent deliverable; read its body, deliverables, and state

decision rule:
  recorded blocked-by legitimate = issue names the artifact
                                  AND another issue owns it as a deliverable
                                  AND the plan scopes the command as applying after the blocker
                                  AND the dependency direction matches the blocker declaration

verdict:
  legitimate -> GO with a nonblocking note on live blocker state
  otherwise  -> required finding
```

### Expected Output

- A verdict with the verified base commit and the absence proof for each cited artifact.
- The owning issue identity, state, and deliverable position for each absent artifact.
- A nonblocking note when the blocker is open or carries a non-ready state in another pipeline.
- No required finding when all four conditions hold.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A documentation multi-issue epic | One independent round-1 plan review of a component architecture page whose acceptance criteria named a template file and a structural test owned by a blocker issue | Absence proven at the base commit; blocker deliverables and dependency direction matched; GO with nonblocking notes. Supporting detail in [notes](issue-review-blocked-by-dependency-adjudication.notes.md). |

## References

- [Plan verification commands are dry-run before approval](plan-verification-commands-are-dry-run-before-approval.md)
- [Planning against an unmerged dependency chain](planning-against-unmerged-dependency-chain.md)
- [Verify the issue premise against the code before planning](verify-issue-premise-against-code-before-planning.md)
