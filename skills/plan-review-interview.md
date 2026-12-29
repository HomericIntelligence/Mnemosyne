---
name: plan-review-interview
license: BSD-3-Clause
description: "Resolve material choices in an implementation plan through focused questions and recorded decisions. Use when a draft or rejected plan needs owner scope choices, when a plan-review NO-GO waits on requirements authority, or when an owner decision must move scope to a successor issue and drive a fresh independent review to GO."
category: evaluation
date: 2025-12-30
version: "1.2.0"
user-invocable: false
verification: verified-local
tags: [plan-review, interview, owner-decision, requirements-authority, issue-body, plan-no-go, plan-go, successor-issue, scope-split, independent-review, batched-questions, decision-record]
---

# Plan Review Interview

Resolve material choices in an implementation plan through focused questions and recorded
decisions. Treat the issue body as the requirements authority that the next plan review binds to.

## Overview

| Date | Objective | Outcome |
| ------ | ----------- | --------- |
| 2026-12-29 | Resolve material choices in an implementation plan through a focused owner interview and recorded requirements | Owner decisions are recorded in the requirements authority, deferred scope has a linked successor, and each plan reaches plan-GO through independent review without self-approval |

## When to Use

- A draft implementation plan needs stakeholder validation.
- An issue carries a plan-review NO-GO verdict, and the blocker needs an owner choice about scope,
  priority, interface tradeoff, release target, or a requirement that conflicts with reviewer
  preference.
- A review finding requires authority that a planner cannot supply, or part of an issue's scope
  must move to a successor.
- An owner decision must change the requirements that the next plan revision and review read.
- You need to record decisions in a form that keeps the issue, plan, and review aligned.

Use `blocked-label-backlog-triage-interview.md` when the only task is to classify blocked-label
issues and route them back to a planning queue. Use `plan-review-strict-rubric-iteration.md` for
the reviewer-side rubric and locator checks.

## Verified Workflow

### Quick Reference

```text
For each issue:
  1. Read live labels, title, body, milestone, latest canonical plan, and latest review.
  2. Classify each blocker: owner choice | plan defect | stale premise.
  3. Batch only material owner choices into grouped questions.
  4. Record each answer as a dated decision section in the issue body.
  5. Update scope, requirements, acceptance criteria, title, milestone, and dependencies.
  6. Move deferred scope to a linked successor with moved requirement IDs and boundaries.
  7. Revise the canonical plan and fix every blocking finding.
  8. Obtain a fresh independent review bound to the updated body and revised plan.
  9. Swap to plan-GO only after the review verdict; keep all other labels.
Owner override:
  record as a binding requirement and acceptance criterion; do not re-open it in review.
Untouched:
  issues already plan-GO, foreign comments, and non-verdict labels stay unchanged.
```

### Suggested Approach

1. **Bind the live issue state first.** Read the current verdict label, title, body, milestone,
   dependencies, latest canonical plan, and latest review. Confirm that the issue still needs
   work; do not re-plan an issue that already carries plan-GO. Preserve foreign comments,
   non-verdict labels, and issues outside the task scope.

2. **Classify each blocker before you ask.**

   | Blocker | Evidence | Decision owner | Where it goes |
   | --- | --- | --- | --- |
   | Owner choice | Two or more valid scope, target, interface, or tradeoff options; a review preference conflicts with the requirement | Owner | Dated decision section in the issue body |
   | Plan defect | Wrong path, count, or citation; missing test, failure state, or verification step against the current tree | Planner | Revised canonical plan |
   | Stale premise | Cited target, page, artifact, release gate, or waiver is absent or expired at the current base | Owner selects the current target; verify the history | Issue body records the current requirement and the historical fact |

   State facts that the tree decides without asking the owner. Ask only for material choices that
   change the valid plan.

3. **Run a batched structured interview.** Group related questions by topic or shared root cause.
   Keep each round to 3-4 questions. For each question, state the gap, affected issue, evidence
   and consequence, and 2-3 meaningful options with the recommended option first. Record exact
   free-text constraints and overrides. Continue independent work while an answer is pending.

4. **Write decisions into the issue body as requirements authority.** Add or update a dated
   decision section in the issue body. Update the affected scope, requirements, acceptance criteria, title,
   milestone, and dependencies to match. A comment or plan text explains a decision, but the body
   carries the requirements identity that the next review binds to. A comment-only decision leaves
   the plan bound to stale requirements and invites drift or repeated review debate.

   ```markdown
   ## Owner decisions — YYYY-MM-DD

   1. <Decision> — scope: <what stays>; moved: <requirement IDs to successor>.
   2. <Override or constraint> — the plan must satisfy <acceptance criterion>.
   ```

   When an owner reframes the issue, state that the prior behavior request is superseded so the
   next planner does not restore it. When an owner requires a stricter outcome than the planner or
   reviewer preferred, record it as a binding requirement. For example, if the owner requires an
   all-or-nothing outcome across durable records and live effects, the plan must define the
   serialization or compare-and-swap protocol, immutable evidence for rollback, recovery state for
   each fault window, guard ordering, and protection for any new path. Do not replace that
   requirement with a preferred "record the uncertain result" option.

   For a stale or missed premise, record the historical fact as it happened. Remove expired
   waiver or exemption authority from the body. Plan against the current entry point and do not
   restore retired pages, trees, or checkers.

5. **Move deferred scope to a linked successor issue.** When the owner moves a distinct requirement
   cluster out of the issue, create or identify the successor and link it. Transfer the moved
   requirement and acceptance-criterion identifiers, evidence, and boundaries with the original
   issue and adjacent owners. Keep the original issue free of the moved scope; do not duplicate it.
   The successor needs its own canonical plan and fresh independent review before it is ready. If
   the scope goes to an existing issue, link it and do not edit it outside your authority. Report
   a successor that still waits for planning or review as pending.

6. **Revise the plan and obtain an independent review.** Resolve every blocking finding from the
   prior review and make a substantive revision, not a label or version change. Re-derive cited
   paths, line ranges, counts, and test selectors at the current base. Map every requirement in the
   updated issue body to a plan step and a verification check. Request a fresh independent review
   bound to the updated body and the revised plan. The author must not set plan-GO by self-
   assessment. After the review verdict, swap the verdict label in one edit and preserve every
   non-verdict label. Apply the same loop to a successor; a successor can need several review
   rounds while its owner decisions stay fixed.

7. **Read back the result.** Confirm each issue body records the owner decisions and updated
   requirements, carries the plan-GO verdict, has a review that binds the current body and plan,
   and has live successor links. Confirm that untouched issues are unchanged and that no
   implementation branch or pull request exists when the task asks only to reach plan-GO. Report
   any unresolved item instead of claiming completion.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Re-plan from the review findings alone | Revised the plan without obtaining the missing owner scope or override decision | The plan cannot choose a requirement or override a review preference; the next review still lacked requirements authority | Separate owner choices from plan defects, ask the owner before replanning, and keep the answers in the requirements record |
| Record decisions only in a comment or plan text | Used a comment timestamp as the decision record and left the issue body unchanged | The issue body stayed the requirements authority that the review binds to; a comment leaves the old requirements in force and invites drift or repeated debate | Put the dated decision section and updated requirements in the issue body; comments and plans reference it |
| Re-propose the preferred design after an owner override | The plan kept the planner or reviewer preference for an uncertain result after the owner required a strict atomic outcome across several records | The owner decision is requirements authority, and the review rejected plans that did not meet it; closing the gap took a concrete serialization, rollback-evidence, recovery-state, and protected-path design | Record the override as a binding requirement and acceptance criterion, then design and review against it |
| Drop deferred scope or keep it implicitly in the original plan | Moved work out of the plan without a linked successor or moved requirement identifiers | The requirement could disappear or two owners could claim it, and the original plan no longer matched its issue | Create or link a successor, move the identifiers and evidence, state the boundaries, and give the successor its own plan and independent review |
| Keep an expired target, waiver, or retired artifact in the plan | Planned against an old release target, old exemption authority, or a deleted target surface | The review rejected a plan grounded in retired machinery and false history | Record a missed target as history, remove expired authority, verify the removal, and plan against the current entry point |
| Set plan-GO after a self-revised plan | Treated the author's own revision as approval without a fresh independent review | The verdict label is machine state for a reviewed plan; self-approval breaks the gate and lets an unbound plan proceed | Flip the label only after an independent review bound to the updated body and revised plan |

## Results & Parameters

### Configuration

```yaml
intake:
  read: [live verdict label, title, body, milestone, dependencies, latest canonical plan, latest review]
  keep_unchanged: [already plan-GO issues, foreign comments, non-verdict labels]
classify:
  owner_choice: ask owner
  plan_defect: fix from the current tree
  stale_premise: verify history; owner selects the current target
interview:
  questions_per_round: 3-4
  options_per_question: 2-3
  recommended_option: first
authority_record:
  location: dated decision section in the issue body
  update: [scope, requirements, acceptance criteria, title, milestone, dependencies]
  override: binding requirement and acceptance criterion
  stale_premise: record the historical fact; remove expired waivers; use the current entry point
successor:
  content: moved requirement identifiers, acceptance criteria, evidence, and ownership boundaries
  gate: own canonical plan and fresh independent review
review:
  bind_to: updated issue body and revised canonical plan
  verdict_owner: independent reviewer
  label_swap: after GO only, in one edit; preserve all non-verdict labels
  implementation_before_plan_go: forbidden
```

### Expected Output

- Each target issue body records the owner decisions and updated requirements.
- Deferred scope is in a linked successor with moved identifiers, evidence, and boundaries.
- Each issue reaches plan-GO only from a fresh independent review bound to its current body and
  plan.
- Readback confirms the labels, review bindings, and successor links; untouched issues remain
  unchanged and no implementation work starts before plan-GO.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A multi-issue planning backlog | Six rejected plan issues (one additional issue already approved and left unchanged), one owner interview, one linked successor, and fresh independent reviews to plan-GO | Generalized evidence in [notes](plan-review-interview.notes.md) |

## References

- [Blocked-label backlog triage interview](blocked-label-backlog-triage-interview.md) — backlog
  discovery and grouped owner questions when issues carry blocked labels.
- [Iterative plan review with strict rubric](plan-review-strict-rubric-iteration.md) — reviewer
  rubric, requirements rebinding, and locator verification.
- [GitHub labels as a state vocabulary](architecture-github-labels-as-state-vocabulary.md) — one
  exclusive state label and atomic label swaps.
- [Author response provable authority binding](author-response-provable-authority-binding.md) —
  binding each finding closure to provable authority and evidence.
- [Planning: verify issue and plan premises before implementing](planning-verify-issue-premise-before-implementing.md) —
  checking stale premises and authority records before acting.
