---
name: documentation-plan-absorption-and-boundary-review
description: "Review a documentation plan's source-absorption and boundary-handoff claims against the issue and sibling plans. Use when a component-page plan states which decisions or files it absorbs, cedes responsibilities to sibling issues in a boundary table, or absorbs no decision record."
category: documentation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - plan-review
  - documentation
  - architecture-docs
  - decision-record
  - absorption
  - boundary
  - sibling-issues
  - issue-body-authority
  - claim-map
  - scope-fidelity
---

# Documentation Plan Absorption and Boundary Review

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a documentation plan must absorb decision-record content, and prove its cross-issue boundary-handoff claims. |
| **Outcome** | Successful review of one component-page plan in a multi-issue documentation epic. The issue named no decision record, so the no-absorption decision was correct. Two adjacent records had no owner in the sampled sibling issue bodies and their subjects lay outside the declared boundary; one became a non-blocking note. A quoted sibling handoff matched only after a case-insensitive search. Verdict: GO with one non-blocking finding. |

A documentation plan in a multi-issue epic claims two things about scope. It
claims which earlier decisions or files it absorbs, and it claims which
responsibilities it cedes to sibling issues. Each claim has an authority: the
issue body for absorbed sources, and the sibling issue and plan records for
ceded boundaries. Check the claims against those authorities before you grade.

## When to Use

- A documentation or architecture plan states which sources it absorbs
  (decision records, design programs, files), or states that it absorbs none.
- A plan cedes responsibilities to sibling issues in a boundary table and quotes
  sibling plan text as the source of a handoff.
- Reviewing a plan from a multi-issue documentation epic whose issue bodies name
  absorbed sources and sibling boundaries.
- An acceptance criterion says that no absorbed content is lost, or that no
  content floats outside the component boundary.

## Verified Workflow

### Quick Reference

```bash
# 1. The issue body is the absorption authority
gh issue view <issue> --json body

# 2. Claim map: which sibling issue bodies name which decision record
for n in <sibling-issues>; do
  gh issue view "$n" --json body --jq '.body' \
    | grep -oE 'ADR-[0-9]{4}' | sort -u
done

# 3. Confirm a quoted sibling handoff by content, not case
gh api "repos/<owner>/<repo>/issues/<sibling>/comments?per_page=100" \
  | grep -io '<quoted phrase>'
```

### Suggested Approach

1. **Read the issue body as the absorbed-source authority.** The plan must
   absorb the sources that the issue requirements name. If the issue names no
   decision record, verify that absence against the base decision-record
   inventory and do not require the plan to absorb one. An added absorption
   requirement invents an acceptance criterion.
2. **Build the decision-record claim map before you judge an adjacent record.**
   List each record identifier named by a sibling issue body. A body that names
   a record claims it. A record that no body names is unclaimed at this point.
3. **Compare each adjacent unclaimed record with the issue's declared
   boundary.** When the subject of the record belongs to another component per
   the boundary table, the gap is non-blocking: record one note and route the
   disposition to the owning wave or the epic closeout sweep. Raise a required
   finding only when the subject sits inside the declared boundary and no issue
   owns it.
4. **Confirm a quoted sibling handoff by content match, then check its
   direction.** Search the sibling plan comment for the phrase without case
   sensitivity. A markdown table row capitalizes its first word, so a
   case-sensitive literal search can report a false miss. Read the matched row
   and confirm that the sibling cedes the item to this issue, not the reverse.
5. **Check the boundary table against the sibling plans, not only the issue
   titles.** A sibling plan can narrow what its issue body names. Quote the
   exact assignment row in the review evidence so a later round can re-check it
   without a new scan.
6. **Record an adjudicated no-absorption decision in the review.** State the
   evidence: the issue names none, the inventory scan result, and the boundary
   comparison. This stops the next round from repeating the debate.
7. **Do not expand the review scope.** Do not make an unclaimed item that the
   issue never named a blocker. Report it as a note with its owner route.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Case-sensitive literal search for a quoted handoff | Searched the sibling plan comment for the handoff phrase exactly as the review quoted it | The search returned no match and suggested a missing handoff; the phrase was in a boundary table row whose first word is capitalized | Search case-insensitively on the phrase content before you report a missing handoff |
| Treated an unclaimed adjacent record as a possible plan gap | An adjacent record was named by no sibling issue body, so the review weighed a required finding | The issue named no record and the record subject lay outside the declared boundary; requiring absorption added scope the issue never named | Apply the issue-body authority and the boundary table first; route an out-of-boundary unclaimed record to the owning wave or closeout |

## Results & Parameters

### Configuration

```bash
# Absorption authority: the issue body names the sources.
gh issue view <issue> --json body

# Claim map across sibling issue bodies.
for n in <sibling-issues>; do
  gh issue view "$n" --json body --jq '.body' | grep -oE 'ADR-[0-9]{4}' | sort -u
done

# Case-insensitive confirmation of a quoted handoff in sibling plan comments.
gh api "repos/<owner>/<repo>/issues/<sibling>/comments?per_page=100" \
  | grep -io '<quoted phrase>'
```

### Expected Output

- An absorption decision with evidence: sources the issue names, inventory
  scan result, and boundary comparison.
- A claim row for each adjacent decision record: claimed by a sibling, or
  unclaimed.
- One disposition per adjacent unclaimed record: out-of-boundary note, or
  in-boundary required finding.
- Each quoted handoff confirmed with a content match and its direction.
- No invented absorption requirement.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------------- |
| A documentation epic review session | Round-1 plan review of one component architecture page | Issue named no decision record; the inventory scan found adjacent records; two unclaimed records fell outside the declared boundary (one non-blocking note); one claimed record matched the sibling body; one quoted handoff matched only case-insensitively. Verdict: GO with one non-blocking finding. See [notes](../skills/documentation-plan-absorption-and-boundary-review.notes.md). |

## References

- [ADR authoring, indexing, and maintenance](adr-authoring-indexing-and-maintenance.md)
- [Read the cited decision record before planning](audit-finding-read-adr-before-planning.md)
- [Documentation state machine consistency review](documentation-state-machine-consistency-review.md)
