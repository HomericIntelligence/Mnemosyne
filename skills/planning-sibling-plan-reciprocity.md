---
name: planning-sibling-plan-reciprocity
description: "Plan one issue in a wave of concurrently planned sibling issues whose plans are already approved. Use when: (1) the new plan must declare what it does not own and which component or sub-component owns each excluded concern, and sibling plans already publish boundary tables; (2) two sibling plans name different owners for the same excluded concern; (3) a sibling plan carries a provenance claim (file-history attribution, live issue state, knowledge-base lesson version) that the new evidence base would cite; (4) two sibling pages both describe one shared mechanism and need an explicit ownership split; (5) the evidence base attributes a boundary row or provenance sentence to one or more named sibling plans, and you did not read the quoted item in each named plan comment."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - planning
  - sibling-plans
  - boundary-table
  - reciprocity
  - provenance
  - evidence-base
  - verify-before-cite
  - attribution-verification
  - claim-source-lookup
  - ownership-split
---

# Planning: Sibling-Plan Boundary Reciprocity and Provenance Verification

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Keep the boundary statements and the evidence base of one issue plan consistent with the approved sibling plans in the same wave. |
| **Outcome** | Operational. Boundary tables that agree in both directions, one resolved owner reference per excluded concern, and provenance facts re-derived from the base tree and the knowledge checkout that was actually read. |

## When to Use

- You author one issue plan in a coordinated wave, and sibling issues already carry reviewer-approved plans that publish boundary or ownership tables.
- Your page or component must state what it does not own and which component or sub-component owns each excluded concern.
- Two sibling plans name different owners for the same excluded concern.
- Two sibling plans both describe one shared mechanism, state machine, or evolution, and the new plan must say which page owns what.
- You intend to copy a file-history attribution, a live issue state, or a knowledge-base lesson version from a sibling plan into the new evidence base.
- The evidence base attributes a specific boundary row, owner reference, or provenance sentence to one or more named sibling plans, and you did not yet read the quoted item in each named plan comment.
- Sibling plans disagree on whether the other siblings have published plans or which labels they carry.

## Verified Workflow

### Quick Reference

```bash
# 1. Read each approved sibling plan directly; do not trust its meta-claims.
gh issue view <n> --json state,labels,title
gh api repos/<owner>/<repo>/issues/comments/<plan-comment-id> --jq .body

# 2. Reciprocal ownership check: every row a sibling uses to point at THIS subject
#    must be owned here; every excluded concern names its sibling owner.
#    Resolve one conflicting outer owner reference by reading the live issue titles:
gh issue view <a> --json title --jq .title   # sub-component page
gh issue view <b> --json title --jq .title   # parent component index

# 3. Re-derive provenance before citing it.
git log --all --oneline -- <path>             # empty output = path never existed in history
gh pr view <pr> --json files --jq '.files[].path'    # what the named PR actually changed
grep -m1 '^version:' <knowledge-checkout>/skills/<lesson>.md   # version actually present
git -C <knowledge-checkout> rev-parse HEAD    # bind lesson citations to this revision

# 4. Confirm each evidence attribution in the exact comment named as its source;
#    repeat for every cited comment.
gh api repos/<owner>/<repo>/issues/comments/<plan-comment-id> --jq .body \
  | grep -io '<row or claim phrase>'
```

### Suggested Approach

1. **Treat an approved sibling plan as a source to verify, not as verified evidence.** Read the live issue state and labels, then the plan comment body itself. Reviewer approval covers the plan at its base commit; it does not prove that every provenance sentence in the plan is correct.

2. **Make the boundary table reciprocal in both directions.** For each excluded concern in the new plan, name the owning component or sub-component and its issue. Then read the sibling plans and check the reverse rows: when a sibling row says "not owned here -> this subject", the new plan must own that subject; when a sibling states an ownership split for a shared mechanism (for example, one page owns the lifecycle semantics of a generation and the other owns the recorded transitions), state the same split in the new plan. Copy the structure of the sibling tables; do not copy an ownership claim that was not checked.

3. **Resolve a cross-sibling owner contradiction by reading the live issue titles.** Two sibling plans can point at different owner issues for the same excluded concern, for example one at a sub-component page and one at the parent component index. Read the live titles and their tier, then select the reference whose tier matches the new plan's own tier and the parent boundary statement. Do not combine the two references and do not list both. Record the selected reference and note the divergence as a plan observation.

4. **Re-derive each provenance claim instead of quoting it.** A sibling plan can state that a template or artifact path "was removed by merged PR X", while the path never existed in repository history and the named PR removed only a sibling artifact. Confirm path history with `git log --all -- <path>` (empty output means no commit ever touched the path) and read the named PR's changed-file list. Apply the same rule to live labels and states: read them directly.

5. **Cite the knowledge-base revision and versions that were actually read.** Sibling plans can cite lesson versions higher than the versions in the local knowledge checkout (the corpus moves between sessions). Record the checkout revision, read each lesson's frontmatter version, and cite the observed values. Do not repeat a sibling's version string.

6. **Verify sibling state claims before using them as dependency context.** Sibling plans can contradict each other about which siblings already have published plans, and their plan-time snapshots predate the new plan. List the live labels and plan comments for each sibling cited, and record that quote-time fact.

7. **Attribute each claim to the exact sibling plan comment where you read it.** When an evidence sentence names a sibling plan as the source of a boundary row, an owner reference, or a provenance claim, confirm that the item occurs in that comment body. Search each named comment separately with a case-insensitive phrase match; a table row capitalizes its first word. Do not extend an attribution from the sibling you read to another sibling with a similar table. Cite only the sibling plan comment that carries the item. A wrong attribution leaves the plan scope and boundary table intact and is a minor nonblocking finding; after a terminal GO the sealed plan cannot change, so the correction stays in the review record.

8. **Keep the checks inside the new plan's evidence base.** Report the command, its actual output (including empty output), and the base commit or checkout revision that produced it. Do not request edits to the sibling plans; their boundary rows and provenance belong to their own reviews.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Copy a sibling plan's file-history attribution | Reused a sibling sentence that a template path was removed by a named merged PR. | The path never existed in repository history (`git log --all -- <path>` was empty); the named PR's changed-file list contained only a structural test path. A second sibling plan stated the correct history. | Re-derive every file-history claim with `git log --all -- <path>` and the named PR's file list before putting it in an evidence base. |
| Copy lesson versions from sibling plans | Cited the lesson versions that the sibling plans listed. | The local knowledge checkout held lower versions of those lessons; the copied version strings did not match the checkout that was read. | Record the knowledge checkout revision and the versions read from the inspected frontmatter. |
| Combine two sibling owner references for one concern | Two sibling plans excluded the same concern but named different owner issues. | One reference was the sub-component page and the other the parent component index; combining them mis-states ownership. | Read the live issue titles and select the reference whose tier matches the plan boundary; note the sibling divergence. |
| Trust sibling boundary tables without the reverse check | Named sibling owners in the new table but did not verify the sibling rows that point back at the new subject. | The reciprocal ownership existed only in the siblings; the new page could claim more or less scope than the approved siblings assigned to it. | Check the reverse rows: every subject that a sibling delegates to this plan must appear as owned here, with the split stated. |
| Treat an approved sibling plan as verified evidence | Assumed every provenance sentence in a reviewer-approved sibling plan was current and correct. | Reviewer approval covers the plan at its base commit; a direct reading still found an inaccurate attribution and version citations that did not reproduce. | Verify each claim that is cited; approval is not evidence for a provenance sentence. |
| Attribute a boundary row to two sibling plans after reading it in one | The evidence bullet named two approved sibling plans as the source of the same boundary assignment. | A per-comment lookup found the row in one sibling plan only; the other sibling plan's boundary named different concerns. Review recorded a minor nonblocking finding, and a terminal approval sealed the plan before correction. | Cite only the sibling plan comment where the row was read; run the case-insensitive phrase lookup against each named comment before publication. |

## Results & Parameters

### Configuration

```text
boundary_row:   excluded concern | owning component or sub-component (issue)
reverse_check:  every sibling "not owned here -> <this subject>" row is owned here
split_row:      shared mechanism | page A owns X | page B owns Y (mirrored in both plans)
provenance:     claim | re-derived command | observed output | base commit or checkout revision
attribution:    claim or row | exact sibling plan comment where read | per-comment lookup output
owner_ref:      one live issue reference whose tier matches the plan boundary
```

### Expected Output

- A boundary table that agrees in both directions with every approved sibling plan, with one owner reference per excluded concern.
- An evidence base whose file-history facts come from `git log --all` and named-PR file lists, and whose lesson versions come from the inspected knowledge checkout revision.
- An evidence base whose claim attributions exist in the exact sibling plan comment named for each claim.
- One recorded note for each sibling contradiction that was resolved, with the evidence that decided it.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Multi-session documentation wave planning | Two approved sibling plans with reciprocal boundary rows, one conflicting owner reference, one inaccurate file-history attribution, and lesson version citations that differed from the local checkout | [notes](planning-sibling-plan-reciprocity.notes.md) |
| Multi-session documentation wave planning — claim attribution | An evidence bullet attributed one boundary row to two sibling plans after reading it in one; the reviewer confirmed one source and filed a minor nonblocking finding under a terminal approval | [notes](planning-sibling-plan-reciprocity.notes.md) |

## References

- [planning-epic-verify-live-child-state](planning-epic-verify-live-child-state.md) — re-verify live child-issue state before planning an epic or wave.
- [audit-remediation-verify-evidence-before-planning](audit-remediation-verify-evidence-before-planning.md) — verify captured-plan and audit claims against the live tree.
- [plan-identity-rebind-before-review](plan-identity-rebind-before-review.md) — recompute plan identity and dependency states before review.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — verify issue and plan premises against authoritative sources before acting.
