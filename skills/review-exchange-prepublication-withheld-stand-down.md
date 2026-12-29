---
name: review-exchange-prepublication-withheld-stand-down
description: "Stand down an issue-exchange role when the mandatory fresh-snapshot re-prepare before writing returns withheld because a parallel session under the same shared forge identity already advanced the exchange. Use when: (1) a ready plan or review operation turns withheld with a changed precondition digest between the first snapshot and the pre-write revalidation, (2) new canonical comment artifacts appear in that window, (3) the diagnostic says the exchange no longer awaits your role (for example state_not_awaiting_author), or (4) the existing artifacts are actor-owned under the authenticated shared identity and the exchange may already be complete."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - review-exchange
  - issue-plan
  - issue-review
  - concurrency
  - shared-identity
  - withheld
  - precondition-drift
  - fresh-snapshot
  - stand-down
  - role-handoff
  - stale-snapshot
---

# Review Exchange Pre-publication Withheld Stand-Down

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Prevent a duplicate or overwriting publication when a parallel session already advanced an issue-plan exchange during preparation. |
| **Outcome** | Operational. A plan-issue author prepared a ready create operation from an issue snapshot with no comments. Before the write, the mandatory fresh snapshot showed two new actor-owned comments and the re-prepare returned withheld with a changed precondition digest. The author made no forge write, inspected the fresh snapshot, found the exchange complete with a terminal GO and `next_action=finalize`, confirmed the published plan used the same closeout disposition, and stopped at the role boundary. |

## When to Use

- You prepared a ready `create` or `update` operation for an issue-exchange artifact (canonical plan comment or canonical review comment) through the exchange helper.
- The mandatory pre-publication revalidation (fresh canonical snapshot plus re-prepare) returns `withheld`, with a diagnostic such as `state_not_awaiting_author` or a changed precondition digest.
- New canonical comments appear between the first snapshot and the fresh snapshot, or the issue comment count changed in the preparation window.
- More than one session shares the authenticated forge identity, so a parallel lane's comment shows the same author as your own.
- You must decide whether the drift is normal exchange progress to stand down on, or an ownership conflict to escalate.

## Verified Workflow

### Quick Reference

```text
snapshot 1: N comments, no plan -> inspect next_action=prepare_plan
prepare-plan -> status=ready, precondition P1, create operation O1
snapshot 2: M > N comments -> re-prepare -> status=withheld, precondition P2 != P1
  -> publish nothing; do not retry with snapshot 1
inspect(snapshot 2):
  plan/review author_id == snapshot actor id  -> same-actor progress, not an ownership conflict
  phase=complete, verdict=GO, next_action=finalize -> stop the author role, zero writes
  plan/review author_id != snapshot actor id  -> ownership conflict; withhold and request direction
```

### Suggested Approach

1. Treat the withheld re-prepare result as an authoritative protocol outcome. Exit code 0 with
   `status=withheld` is not an operational error. Do not retry the write from the older snapshot.
   Do not create a second canonical comment. Do not change a prepared `create` into an `update` of
   another lane's comment.
2. Compare the two preparations and keep both receipts. Record the first precondition and
   operation digests, and the fresh precondition digest with the withheld diagnostic. The ready
   operation stays as preserved withheld evidence; it is not a write authorization.
3. Run `inspect` on the fresh snapshot and classify the drift. A canonical artifact's `author_id`
   equal to the snapshot's authenticated actor id is normal progress under a shared identity, not
   an ownership conflict. A marker owned by a different actor is an ownership conflict: publish
   nothing and request human direction.
4. Stop when `next_action` is not yours. When the fresh state is complete, or when `next_action`
   names another role (review, finalize, or human decision), stop your role with zero forge writes.
   Do not call the reviewer skill, do not self-review, and do not finalize: finalization replaces
   the issue body and belongs to its own skill and authorized actor.
5. Verify convergence before you report. Read the published artifact in the fresh snapshot and
   confirm its disposition matches your findings. If the published artifact differs materially from
   your prepared content, report the difference; the exchange's current state is the authority for
   the verdict, not your draft.
6. Report the disposition with the published artifact identities, requirements digest, withheld
   digests, and the terminal `inspect` result. When a later directive asks to continue the
   interrupted flow, re-inspect live state first. An exchange that is already complete accepts no
   author write.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Trust the first snapshot as a binding | Prepared a ready create from a snapshot with no comments and planned the single create write | Between that snapshot and the pre-write fresh snapshot, a parallel session under the same shared identity published the canonical plan and a round-1 review; the re-prepare returned withheld with a changed precondition | A ready preparation is a candidate, not a binding; the fresh-snapshot re-prepare is the decision point |
| Continue the role after the withheld stand-down | A continuation request suggested finishing the interrupted publication | The live snapshot was already complete with a terminal verdict and `next_action=finalize`; a create would add a second canonical plan marker | Re-inspect the live snapshot before any continuation; an exchange already complete accepts no author write |
| Classify same-actor artifacts as a foreign conflict | The new plan and review carried the same author identity as the authenticated actor | Escalation would be wrong: the exchange progressed normally, not a foreign overwrite | Compare the canonical artifact author id with the snapshot actor id; escalate only on a different owner |
| Fill the missing review or finalize step | The exchange needed reviewer assessment and finalization after the peer's plan publication | The author role cannot self-review or replace the issue body; those steps belong to other skills and authorized actors | Stop at the role boundary and report the next actor named by the exchange state |

## Results & Parameters

### Configuration

```yaml
pre_write_gate: fresh canonical snapshot + re-prepare
write_allowed_only_when: same precondition and byte-identical operation
on_withheld:
  - publish_nothing
  - keep_prepared_operation_as_evidence
  - inspect_fresh_snapshot
  - stop_when_next_action_names_another_role
same_actor_drift: artifact.author_id == snapshot.actor.id   # normal progress, not an ownership conflict
foreign_owner: artifact.author_id != snapshot.actor.id      # ownership conflict: withhold, request direction
author_role_boundary: no self-review; no finalize or issue-body edit
```

### Expected Output

- Zero duplicate markers, zero overwrites, and zero retries after a withheld re-prepare.
- A report that names the published artifact identities, the requirements digest, the withheld
  operation, body, and precondition digests, and the terminal `inspect` next action.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A shared-identity multi-lane repository (identifier withheld) | Issue-plan author flow, 2026-12-29, planning an already-shipped closeout issue; a parallel lane published the plan and a round-1 review during preparation; the exchange was already complete with a terminal GO | Details generalized in [notes](review-exchange-prepublication-withheld-stand-down.notes.md) |

## References

- [pr-review-carrier-prepublication-enumeration.md](pr-review-carrier-prepublication-enumeration.md) — the pull-request review-carrier sibling: enumerate existing review records before publishing a chain
- [mid-drive-peer-completion-audit.md](mid-drive-peer-completion-audit.md) — audit peer completion on the live forge instead of redoing the work
- [forge-exact-byte-comment-publication.md](forge-exact-byte-comment-publication.md) — exact-byte comment publication and the one-comment-per-role invariant
- [review-exchange-plan-only-requirements-rebind.md](review-exchange-plan-only-requirements-rebind.md) — a different withheld class: stale requirements digest on a plan-only epoch
- [review-exchange-role-independence.md](review-exchange-role-independence.md) — separation of the author and reviewer roles
- [planning-check-already-shipped-before-planning.md](planning-check-already-shipped-before-planning.md) — the closeout disposition that the published plan used
