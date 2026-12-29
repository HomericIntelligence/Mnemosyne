---
name: review-exchange-issue-marker-conflict
description: "Classify and report a withheld issue-plan review exchange whose canonical comment markers conflict, without deleting a comment or publishing another marker. Use when: (1) issue_exchange.py inspect returns status=withheld, diagnostic marker_conflict, and next_action=human_decision, (2) an issue holds two plan comments or two review comments that each carry the same canonical marker, (3) a marker-only plan or review comment from another protocol or an out-of-band rewrite sits beside an older carrier-bearing comment, or (4) one comment carries both the plan and review markers."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - review-exchange
  - issue-plan
  - issue-review
  - marker-conflict
  - withheld
  - human-decision
  - canonical-marker
  - unversioned-artifact
  - legacy-import
  - identity-conflict
---

# Review Exchange Issue Marker Conflict

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop an issue-plan exchange role when the canonical comment markers conflict, name the conflicting comments, and identify the read-only recovery branches for the owner. |
| **Outcome** | Operational. A resumed independent review ran the canonical snapshot and inspection, received `status=withheld` with diagnostic `marker_conflict` and `next_action=human_decision`, made no forge write, and classified the conflicting plan and review comments. Local probes against the exchange helper showed which duplicate removal returns the exchange to `ready` and which leaves it withheld. |
| **Verification** | verified-local: one live issue inspection returned the `marker_conflict` diagnostic and the null plan/review fields; two synthetic snapshots, each with one duplicate marker comment removed, were inspected with the same exchange helper to check the recovery branches. No forge write was attempted. |

## When to Use

- `issue_exchange.py inspect` returns `status=withheld`, diagnostic `code=marker_conflict`
  ("The issue contains multiple canonical planning markers."), and `next_action=human_decision`.
- An issue has two or more comments whose body holds the same role marker as a complete top-level
  line, for example two `<!-- HomericIntelligence:issue-review -->` comments.
- A plan comment or a review comment was rewritten without its exchange carrier (a marker-only
  comment, often after another protocol version or a manual edit) beside an older comment that still
  holds a carrier.
- One comment holds both the plan marker and the review marker.
- A delegated brief asks for a review or plan publication while the inspection withholds on marker
  identity.

## Verified Workflow

### Quick Reference

```text
inspect(snapshot):
  status=withheld, code=marker_conflict, next_action=human_decision
    -> stop the plan or review transition; make no write
census every comment:
  count exact top-level plan marker lines and review marker lines per comment
  same role in two comments -> multiple-comment conflict
  plan marker plus review marker in one comment -> identity conflict
  record conflicting comment identities and whether each has a carrier
report the conflict and request human direction; do not delete or adopt a comment
after the owner removes one duplicate:
  fresh snapshot -> inspect
  single marker-only plan and review (no carriers) -> ready, next_action=prepare_review
  old carrier review beside new marker-only plan -> withheld, review_drift, human_decision
  plan marker only -> ready, next_action=prepare_review
```

### Suggested Approach

1. Build the snapshot with the canonical snapshot producer and run the inspection before any other
   review or plan work. Do not use a delegated brief, a saved body, or a state label as the
   exchange identity.

2. Treat the withheld result as an identity refusal, not an operational error. When the diagnostic is
   `marker_conflict`, the result reports `plan=null`, `review=null`, `state_sha256=null`, and
   `next_action=human_decision`. Stop the plan or review transition. Do not call `prepare-plan` or
   `prepare-review`, and do not publish a comment for the role.

3. Run the marker census. List each comment that holds a complete top-level plan marker line or
   review marker line. Marker text in prose, inline code, a blockquote, a list item, a fenced code
   block, or an indented code block does not count as an artifact identity. Record the count for each
   role and the identity of each conflicting comment.

4. Classify each conflict:
   - **Same role in two comments.** The usual cause is a second comment that another protocol
     version, a manual rewrite, or a partial migration added. One comment can hold a carrier and the
     other can be marker-only. A marker-only comment is an active unversioned artifact, not a valid
     carrier and not an absent artifact.
   - **Both role markers in one comment.** The comment cannot be selected, updated, or finalized. Do
     not treat either role as present or absent from it.

5. Preserve the comments. Do not delete, edit, or overwrite a conflicting comment, even when the
   authenticated actor owns it. Do not adopt one marker and ignore the other. Do not publish another
   marker to "replace" the conflict; a new comment creates a third marker and keeps the inspection
   withheld.

6. Report the conflict to the human owner. Give the conflicting comment identities, which comment
   carries a carrier, which comment is marker-only, and the diagnostic fields. Request the identity
   direction from the owner.

7. After the owner removes one duplicate, take a fresh snapshot and inspect again. Select the outcome
   from the inspection result:
   - **One marker-only plan comment and one marker-only review comment, no carriers.** The
     inspection is `ready` with `next_action=prepare_review`. Continue as the reviewer with one
     explicit round-1 assessment that adopts the unversioned artifacts through `legacy_import`, only
     when the issue-planning contract permits that adoption for active unversioned artifacts, and
     update the retained review comment.
   - **The old carrier-bearing review remains beside the marker-only plan.** The inspection stays
     `withheld` with diagnostic `review_drift` and `next_action=human_decision`, because the carrier
     binds a superseded plan and issue state. Do not publish over that carrier. The owner must
     remove the stale carrier comment too.
   - **One marker-only plan comment and no review comment.** The inspection is `ready` for the first
     review; proceed under the normal reviewer path.

8. Record the read-only result with the conflicting comment identities, the diagnostic code and
   message, and the inspection next action. No forge write occurs in this conflict transition.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | --------------- |
| Prepare or publish the requested review from the delegated brief | Ran the normal review publication while the live inspection returned `marker_conflict` | The helper withholds before it prepares any operation, and another review comment would add a third canonical marker to the issue | Treat `withheld` as an identity stop; report the census and request direction |
| Delete the "extra" review comment under the authenticated owner identity | Removed the newer marker-only review comment to leave the older carrier-bearing review comment | The older carrier binds a superseded plan and issue state, so the next inspection returns `withheld` with `review_drift` | Comment identity is canonical artifact identity; the owner must choose which comment survives |
| Delete the older carrier-bearing review comment and keep the newer one | Removed the carrier-bearing comment to reduce the review comment count to one | This branch does recover the exchange, but a reviewer must not delete a forged comment without owner direction | Report the recovery branches; let the owner remove the duplicate |
| Treat the marker-only plan comment as missing and plan again | Prepared a new plan comment for the same issue | The marker-only plan is an active unversioned artifact; a new plan comment adds a second plan marker and a new conflict | Count markers per role before any create |

## Results & Parameters

### Configuration

```yaml
withheld_diagnostic:
  status: withheld
  diagnostic_code: marker_conflict
  message: "The issue contains multiple canonical planning markers."
  next_action: human_decision
  plan: null
  review: null
  state_sha256: null
marker_census:
  unit: complete top-level Markdown line in one comment
  roles: [plan_marker, review_marker]
  conflicts: [same_role_in_two_comments, both_roles_in_one_comment]
  ignored_locations: [prose, inline_code, blockquote, list_item, fenced_code, indented_code]
recovery_probe:
  remove_old_carrier_review: {status: ready, next_action: prepare_review}
  remove_newer_marker_review: {status: withheld, diagnostic_code: review_drift, next_action: human_decision}
  remove_all_review_markers: {status: ready, next_action: prepare_review}
```

### Expected Output

- Zero forge writes while the inspection reports `marker_conflict`.
- A report that lists each conflicting comment identity, its role marker, and whether it carries an
  exchange carrier.
- One named read-only outcome for each duplicate-removal branch the owner can choose.
- A fresh inspection after the owner resolves the conflict, before any prepare or publish step.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Private planning context (identifiers withheld) | Resumed issue-plan review exchange with two canonical review comments and marker-only plan and review comments; read-only recovery probes | See [notes](review-exchange-issue-marker-conflict.notes.md) |
