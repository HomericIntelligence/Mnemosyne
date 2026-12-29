# review-exchange-pre-review-plan-revision — notes

Supporting evidence for [review-exchange-pre-review-plan-revision.md](./review-exchange-pre-review-plan-revision.md).
The repository, issue numbers, and actor names of the source session are withheld.

## Evidence type

- verified-live: the helper results below are observed command outcomes on one live issue
  exchange. The planning work made no production change.

## Observed sequence (one issue-plan epoch)

1. An initial canonical plan comment was published and verified.
2. The author resolved four open design questions. A revised plan was drafted and one plan
   preparation was submitted against the unchanged requirements identity.
3. Result: status withheld; diagnostic `state_not_awaiting_author`; next action
   `prepare_review`. The pre-existing inspection also reported next action `prepare_review`.
4. Analysis of the installed helper: the inspection selects `prepare_plan` for an existing
   initial plan comment only when the plan carrier's requirements digest differs from the current
   requirements digest and no review comment exists. A normal plan event is rejected unless the
   inspection next action is `prepare_plan`.
5. The issue owner edited the issue body: the open design-questions section became resolved
   decisions, and the Requested list and acceptance criteria were updated. The requirements digest
   changed.
6. Inspection on a fresh snapshot: status ready, next action `prepare_plan`; the plan summary still
   named the retained comment.
7. Preparation with the revised visible content, a changed scope target set, empty responses, and a
   null scope-change reason: status ready, action `update`, comment identity equal to the retained
   plan comment, `expected_body_sha256` equal to the prior published body, and new body and
   operation digests returned.
8. Fresh snapshot and second preparation: identical precondition digest and identical operation
   digest. One update applied with the exact prepared body.
9. Readback and publication verification: status `verified` with comment identity and body digest
   matching.
10. Post-publication inspection: status ready, next action `prepare_review`, plan body digest
    updated, requirements digest equal to the new content digest.
11. Invariants confirmed: exactly one issue comment family (one canonical plan comment), issue open,
    and the planning actor changed no label.

## Second pre-review revision round (same exchange, later the same day)

1. After the round-1 publication was verified and the post-publication inspection returned ready
   with next action `prepare_review`, a second set of four authoritative decisions arrived from the
   requirements owner through a coordinating channel, verbatim.
2. The decisions were recorded as one append-only block appended to the same marked resolutions
   section in the issue body: every prior body byte stayed unchanged, the round-1 block stayed in
   place, and a new dated block quoted the decisions verbatim. The body digest before the edit was
   recorded first.
3. The requirements digest covers the title and the complete body, so the body-only amendment
   flipped the digest; the acceptance-criteria and Requested sections were not edited.
4. Inspection on a fresh snapshot: status ready, next action `prepare_plan`; the retained plan
   comment stayed the artifact identity.
5. Preparation with the revised visible content and a changed scope target set (empty responses,
   null scope-change reason): status ready, action `update`, comment identity equal to the retained
   comment.
6. Fresh snapshot and re-preparation: identical precondition digest and identical operation digest.
   One update applied with the exact prepared body; readback and publication verification returned
   `verified`.
7. Post-publication inspection: status ready, next action `prepare_review`, bound to the new
   requirements digest and the new plan body digest.
8. Readback invariants: exactly one comment on the issue (the retained plan comment), labels
   unchanged, and the issue body contained both resolutions blocks.

## Amendment actor condition observed in this session

- The planning session's authenticated actor matched the issue author identity and held repository
  authority, and the requirements owner relayed the decisions verbatim. The session therefore
  applied the append-only body amendment itself under the owner's identity. The authorization
  condition was the provenance of the decisions plus the matching actor identity.
- The plan workflow forbids forge changes beyond the canonical plan comment. The body amendment was
  the requirements owner's own requirements record; the plan comment changed only through the
  prepared update operation. When the session actor is not the requirements owner, the owner
  performs the edit.

## Later observed drift (same issue, later date)

- A later session published another revision on the same plan comment bound to a different
  requirements digest (a body change or a different snapshot normalization between sessions both
  produce this effect). A review comment then bound that revision, and a state label was applied.
- An inspection from the earlier snapshot producer on a later snapshot reported status withheld,
  diagnostic `requirements_drift`, and next action `human_decision`.
- Decision value: labels and review text are not exchange state. Run the inspection to confirm the
  carrier identity before you act. This agrees with the canonical-producer rule in
  `review-exchange-plan-only-requirements-rebind`.

## Limits

- One live issue-plan exchange with two pre-review revision rounds. The fresh-initial constraints
  were also confirmed from the installed helper source.
- The author-continuation fallback (revision after a round-1 review) was not observed live; it
  follows from the bounded-exchange contract.
- Rounds beyond two were not observed live; the repeat rule follows from the verified post-round
  inspection shape (plan-only epoch again).
