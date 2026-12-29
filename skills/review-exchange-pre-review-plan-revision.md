---
name: review-exchange-pre-review-plan-revision
description: "Revise a published issue plan before its first review through the plan-review exchange. Use when: (1) plan decisions change after the canonical plan comment exists and no review comment exists yet, (2) plan preparation returns withheld with a not-awaiting-a-plan diagnostic although the reviewer has not started, (3) the same retained plan comment must receive the revision with no second plan comment, (4) a requirements change by the issue owner must reopen the plan preparation gate as a fresh initial exchange, or (5) a later decision round arrives before any review and the fresh-initial route repeats on the retained comment."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
verification: verified-live
tags:
  - review-exchange
  - issue-plan
  - plan-revision
  - withheld
  - state-not-awaiting-author
  - prepare-plan
  - prepare-review
  - requirements-identity
  - fresh-initial-exchange
  - scope-change-reason
  - canonical-plan-comment
  - multi-round-revision
  - append-only-amendment
  - requirements-owner
---

# Review Exchange Pre-Review Plan Revision

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Publish a revised issue plan through the transition that the plan-review exchange permits while it awaits its first reviewer. |
| **Outcome** | Successful. Plan preparation returned withheld for an unchanged requirements identity; after the issue owner recorded the changed decisions in the issue body, the same preparation produced one update of the retained plan comment, publication was verified, and the following inspection reported ready for the first review. A second decision round repeated the same route on the same retained comment. |
| **Verification** | verified-live in one issue-plan exchange across two pre-review revision rounds: withheld preparation, owner-recorded body amendment, ready preparation (update action), fresh re-preparation with an identical precondition and operation, verified readback, and a post-publication inspection ready for review each round. |

## When to Use

- A canonical issue-plan comment is published, no review comment exists, and the author changes a decision that the plan needs to record.
- Plan preparation returns withheld with diagnostic `state_not_awaiting_author` ("The exchange is not awaiting a plan.") and next action `prepare_review`, although no reviewer has started.
- The revised plan must land on the retained plan comment as one `update`, with no second plan comment and no hand-edited carrier.
- The issue owner changes the requirements content, and the exchange must reopen plan preparation as a fresh initial exchange.
- A later decision round arrives before any review comment exists, and the request must repeat the fresh-initial route on the same retained comment.
- The planning session's actor is the requirements owner, so the session records the owner's decisions in the issue body itself instead of routing the edit to another actor.

Out of scope: a stale requirements digest that no content change caused, and drift with a review comment present. For those shapes, use `review-exchange-plan-only-requirements-rebind` and keep the exchange withheld for a human decision. For pull-request head refresh and carrier repair, use `review-exchange-head-refresh-carrier-repair`.

## Verified Workflow

### Quick Reference

```text
epoch shape: one plan comment + no review comment + requirements identity unchanged
  inspect                    -> ready, next action prepare_review
  prepare-plan (new text)    -> withheld, diagnostic state_not_awaiting_author

unblock: the issue owner records the changed decisions in the issue body
  append one dated, marked, verbatim resolutions section; keep prior body bytes
  (a body-only change flips the requirements digest; criteria edits are not required)

after the requirements content changes:
  inspect (fresh snapshot)   -> ready, next action prepare_plan
  prepare-plan:
    responses = []
    scope_change_reason = null
    scope = complete revised target set
    visible text records the decisions and their resolution source
                             -> ready, action = update, comment_id = retained comment
  fresh snapshot -> prepare-plan again -> same precondition digest and same operation
  update the comment with the exact prepared body
  readback -> verify-publication -> verified
  inspect -> ready, next action prepare_review

the next decision round before any review repeats this sequence on the same comment
```

### Suggested Approach

1. Classify the exchange epoch first. Build one complete snapshot of the issue (every top-level comment; the completeness flag is set only after the final short page) and run the inspection. Proceed only when the shape is exactly one actor-owned plan comment with an initial author-event carrier, no review comment, and a plan carrier bound to the current requirements identity. In that shape the inspection next action is `prepare_review`, and plan preparation returns withheld with `state_not_awaiting_author`.
2. Do not force the gate with an improvised identity change. Do not change the acceptance-criteria extraction, snapshot normalization, or body whitespace so that the requirements digest differs. The digest is the shared identity of the requirements and must come from one canonical producer over the real issue content. A digest difference that other actors do not compute makes the carrier unreadable to their inspection: the exchange reports `requirements_drift` and next action `human_decision`. Do not edit the plan comment body or its carrier by hand; the carrier binds the exact visible bytes.
3. Record the changed decisions in the issue body through the requirements owner. The digest covers the title and the complete body, including the acceptance-criteria list, so a body-only change flips the identity; edits to the Requested list or the acceptance criteria are optional unless those sections are wrong. Prefer one append-only amendment: keep every prior body byte, and append one dated, clearly marked section that quotes the decisions verbatim with their source. Record the body digest before the edit. If the planning session's authenticated actor is the requirements owner (the normalized actor identity equals the issue author and holds repository authority), the session applies this append-only amendment itself; give the decisions and their source verbatim and change no other body byte. If the actor is not the owner, ask the owner to make the edit.
4. Reinspect with a fresh snapshot. A changed requirements identity on a plan-only epoch selects `prepare_plan` as a fresh initial exchange on the SAME retained comment. If the inspection instead reports a drift diagnostic, stop: the exchange shape is not eligible for this route (see the boundary in When to Use).
5. Prepare one fresh initial plan event. Send `responses: []` and `scope_change_reason: null`; an initial event cannot carry a scope-change reason or answers. Declare the complete revised scope target set, and write the decisions and their resolution source in the visible plan text. The prepared artifact revision binds the retained comment identity (a `pending:` visible-digest token applies only when no plan comment exists). Accept only a ready result whose operation is one `update` of the retained comment, with the current published body digest as `expected_body_sha256`.
6. Recheck before the write. Take a fresh snapshot, run the preparation again, and require the same precondition digest and the exact same operation digest. Publish only the returned body with one update. Read the issue again and run the publication verification; accept only `verified`. Confirm the readback state: the issue has exactly one plan comment (the retained comment), the labels did not change, and the issue body holds every resolutions block. Run a final inspection and confirm it reports ready with next action `prepare_review`.
7. Repeat for each later decision round before any review. A verified fresh-initial publication returns the exchange to the same eligible shape: one plan comment with an initial author-event carrier bound to the new requirements identity, and no review comment. When new authoritative decisions arrive, append their block to the same body section, reinspect to confirm the digest flip selects `prepare_plan`, and repeat the sequence on the same retained comment. Any number of rounds before the first review uses this one route.
8. If the issue owner cannot or will not change the issue body, do not force a revision. Keep the current plan bound; the first reviewer assessment binds it, and the revision then ships as an author continuation that answers the reviewer's findings in the bounded exchange. This preserves the review chain at the cost of one review round on the older plan text.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|-----------------|---------------|----------------|
| Prepare the revision with unchanged requirements | Submitted the revised plan text and a widened scope through plan preparation while the initial plan carrier bound the current requirements and no review existed. | The preparation returned withheld with `state_not_awaiting_author` and next action `prepare_review`: the exchange reopens a plan-only epoch only when the requirements identity changed. | A content-only revision cannot pass the pre-review gate. Change the requirements content through its owner, or wait for the review round and answer as an author continuation. |
| Manufacture the digest difference locally | Changed the snapshot normalization or acceptance-criteria extraction so that the preparation would see a different requirements digest. | The digest is the shared identity of the requirements. An improvised producer makes the carrier unreadable to other actors, and a later inspection returns withheld `requirements_drift` with next action `human_decision`. | Never create a digest change from your own extraction. Only a real content change by the requirements owner is legitimate. |
| Edit the comment or carrier directly | Replaced the visible plan text or the embedded carrier in the comment without the preparation helper. | The carrier binds the exact visible bytes with a digest, and the artifact identity binds the full comment digest. A hand edit breaks both, and the inspection withholds the artifact. | Publish only the exact body of a ready prepared operation, then verify the readback. |
| Reopen after a review exists | Ran the fresh-initial preparation after a review comment had bound the old plan. | With a review carrier present, a changed requirements identity keeps the exchange withheld with next action `human_decision`; the review state binds the old requirements identity and cannot be silently orphaned. | Gate the route on the plan-only epoch shape (no review comment). Drift with a review carrier is an owner or human decision. |

## Results & Parameters

- Eligible shape: exactly one actor-owned plan comment with an initial author-event carrier; no review comment; plan carrier bound to the current requirements identity; a decision change that the requirements owner can record in the issue body.
- Rejected shape with unchanged requirements: `status=withheld`, diagnostic `state_not_awaiting_author`, next action `prepare_review`.
- Fresh-initial plan event constraints: `responses == []`; `scope_change_reason == null`; complete scope target set; artifact revision is the retained comment identity (or `pending:<visible-content-digest>` when no plan comment exists); the prepared operation is one `update` with the current body digest as `expected_body_sha256`.
- Publication contract: fresh snapshot; identical precondition digest and operation digest across the re-preparation; one update; `verify-publication` result `verified`; post-publication inspection ready with next action `prepare_review`.
- Amendment contract: one dated, marked, verbatim resolutions section appended to the issue body; prior body bytes unchanged; body digest recorded before the edit; a body-only change flips the requirements digest (criteria edits are not required). The session may apply it when its authenticated actor is the requirements owner; otherwise the owner applies it.
- Repeatability: a verified fresh-initial publication leaves the same plan-only eligible shape with the new requirements identity. Each later decision round before the first review appends its block to the resolutions section and repeats the route on the retained comment; the body digest and the requirements digest each move once per round.
- Readback assertions after each round: comment count equals one (the retained plan comment); labels unchanged; every resolutions block present in the issue body; plan body digest equals the verified receipt.
- Boundary entries: `review-exchange-plan-only-requirements-rebind` for spurious requirements drift and the canonical snapshot producer; `review-exchange-head-refresh-carrier-repair` for pull-request head refresh and carrier repair; `review-author-reviewer-role-separation` for author and reviewer role separation.

### Verified On

| Project | Context | Details |
|---------|---------|---------|
| Mnemosyne | Issue-plan exchange (identifiers withheld) | [notes.md](./review-exchange-pre-review-plan-revision.notes.md) |
