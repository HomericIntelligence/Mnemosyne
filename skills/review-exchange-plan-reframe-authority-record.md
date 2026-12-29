---
name: review-exchange-plan-reframe-authority-record
description: "Recover an issue-plan review exchange whose plan carrier binds a stale requirements digest while a retained review comment exists, through an authority-backed reframe record. Use when: (1) the inspection returns withheld with a requirements-drift diagnostic and a human-decision next action, the issue content did not change, and a retained review comment prevents the plan-only rebind, (2) plan preparation rejects an authority record with 'The authority record body is not canonical JSON', (3) plan preparation rejects an authority record with 'The authority record does not match its action context', (4) a reframe authority record binds an exchange identifier that is not the helper's deterministic derivation, (5) publication verification rejects the request with 'missing prepared; unknown expected', or (6) the post-publication inspection reports pending_reframe with next action prepare_review."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - review-exchange
  - issue-plan
  - reframe
  - authority-record
  - requirements-drift
  - canonical-json
  - deterministic-identity
  - exchange-id
  - receipt-digest
  - exact-byte
  - pending-reframe
---

# Review Exchange Plan Reframe Authority Record

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Recover an issue-plan review exchange that an inspection withholds on a requirements-drift diagnostic while a retained review comment exists, by preparing and publishing one authority-backed reframe plan revision. |
| **Outcome** | Operational rule derived from one live round-2 publication. The authority record was corrected to canonical JSON and to the helper's deterministic exchange identifier, the reframe preparation returned one update operation on the retained plan comment, a fresh-snapshot re-preparation returned the identical operation, the publication verified, and the post-publication inspection returned ready with next action `prepare_review`. |

## When to Use

- An issue-plan review exchange inspection returns `withheld`, next action `human_decision`, and diagnostic `requirements_drift` ("The plan carrier does not bind the current issue requirements."), although the issue content did not change.
- The exchange has one plan comment and one retained review comment, so the plan-only rebind route is not available: the review state binds the old requirements digest.
- A reframe authority record comment exists on the issue, but plan preparation rejects it with "The authority record body is not canonical JSON." or "The authority record does not match its action context."
- You must compute or check the exchange identifier of a reframe authority record against the helper's deterministic derivation.
- Publication verification rejects the request with "publication verification has invalid fields: missing prepared; unknown expected."
- After the reframe plan revision is published, the inspection returns ready with next action `prepare_review` and diagnostic `pending_reframe`.

## Verified Workflow

### Quick Reference

```text
Drift shape: one plan comment + one retained review comment, issue content unchanged
  inspection: withheld / next_action human_decision / diagnostic requirements_drift
  route: repository authority publishes one reframe authority record comment
  author: prepare-plan with the reframe event, publish one update of the retained plan
          comment, verify the publication
  inspect: ready / next_action prepare_review / diagnostic pending_reframe

Authority record body: one canonical JSON object, sorted keys, compact separators,
no trailing newline
  schema_id               athena.review-exchange.authority
  schema_version          1
  action                  reframe
  target                  common review target: provider, repository, number, url
  exchange_id             "issue-" + sha256(canonical JSON of {
                            "target": <full snapshot target, with host and issue node id>,
                            "requirements_sha256": <current canonical digest>,
                            "supersedes_state_sha256": <retained review state digest>
                          })[:24]
  requirements_sha256     current canonical requirements digest
  prior_state_sha256      null
  supersedes_state_sha256 retained review state digest
  decisions               []

Receipt: reference = comment identity string
         sha256 = SHA-256 of the exact live comment body bytes
Prepare-plan event (exact fields): event_type=reframe,
  previous=<retained review state envelope>, authority_receipt=<receipt>,
  scope=<retained target list>
Publication verification request: snapshot=<fresh produced snapshot>, prepared=<prepare result>
```

### Suggested Approach

1. Confirm the drift shape and the epoch contents from a fresh produced snapshot. An
   inspection that returns `withheld` with `next_action: human_decision` and diagnostic
   `requirements_drift` on an exchange with one plan comment and one retained review comment
   means that the plan carrier binds a different requirements digest than the current
   canonical snapshot. The plan-only rebind route does not apply because the retained review
   state also binds the old digest. The executable recovery is an authority-backed reframe.
2. Keep the authority record the authority holder's artifact. The record is a live comment
   that is not a carrier and whose author has repository authority; the snapshot marks that
   author with `is_authority: true`. An author agent does not invent or rewrite the record:
   when the posted record is noncanonical or binds a wrong exchange identifier, compute the
   exact expected values, report them with the exact rejection message, and let the authority
   holder correct the record. An encoding-only normalization still writes a foreign role
   artifact; obtain explicit ratification first. Keep one live reframe record on the issue;
   a second record makes receipt selection ambiguous.
3. Serialize the complete comment body with the canonical encoder: sorted keys, compact
   `(",", ":")` separators, UTF-8, no indentation, and no trailing newline. A pretty-printed
   body fails plan preparation with "The authority record body is not canonical JSON." This
   is an input rejection: nothing is published, so correct the record and retry.
4. Check every record field against the action context. The helper compares the record
   fields with its own expected context, except `decisions`. Any difference gives "The
   authority record does not match its action context." The usual mismatch is `exchange_id`.
   - The reframe exchange identifier is deterministic, not a free label:
     `"issue-" + sha256(canonical JSON of {target, requirements_sha256,
     supersedes_state_sha256})[:24]`, where `target` is the snapshot's full target
     (including host and issue node identity). The record `target` field uses the common
     review target instead (provider, repository, number, url). Compute the identifier from
     the produced snapshot and the two digests; do not derive it from the record `target`
     field and do not invent it. A posted identifier that no derivation produces matches no
     context.
   - Confirm that `requirements_sha256` equals the current canonical digest that the
     inspection reports, that `supersedes_state_sha256` equals the retained review state
     digest from the review carrier, and that `prior_state_sha256` is null.
5. Bind the receipt to the live body bytes. Any edit of the record, an encoding fix or an
   identifier correction, changes the body digest. Re-read the live body, re-serialize
   canonically, recompute the receipt `sha256`, and build the request again from a fresh
   produced snapshot. The receipt `reference` is the comment identity string; the issue-plan
   helper resolves it against the authority-flagged comments of the produced snapshot.
6. Prepare the reframe with exact event fields. Run plan preparation with the request
   fields `snapshot`, `content`, and `event`, where `event` has exactly `event_type:
   "reframe"`, `previous` (the retained review state envelope extracted from the review
   carrier), `authority_receipt`, and `scope` (the retained target list). Send no other
   event fields; the answers to the open findings live in the visible plan content. Expect
   a `ready` result with `next_action: prepare_review`, empty diagnostics, and one `update`
   operation whose artifact is `plan` and whose `comment_id` is the retained plan comment.
   The prepared result echoes the authority receipt and the requirements digest; its `state`
   and `state_sha256` are null because the new epoch state comes into existence at
   publication. The authority record alone does not change inspection: before publication
   the inspection still returns `withheld` with `requirements_drift`, and a plain author
   event is refused earlier because the exchange is not awaiting a plan.
7. Gate the publication with three checks:
   - the operation `expected_body_sha256` equals the SHA-256 of the current live retained
     plan comment body, which proves that the comment did not change since the prior round;
   - a second preparation from a fresh produced snapshot returns the identical
     `operation_sha256`, the identical body, and the identical `precondition_sha256`;
   - the prepared body contains the retained plan marker and the visible answers to the
     open findings.
8. Publish the update byte-exactly and verify it. Write the prepared body string to the
   retained plan comment with one exact-byte update call and confirm the readback byte
   equality and the `body_sha256` digest. Then run publication verification with the request
   `{"snapshot": <fresh produced snapshot>, "prepared": <the preparation result>}`. A key
   such as `expected` in place of `prepared` fails with "publication verification has
   invalid fields: missing prepared; unknown expected." Expect `status: "verified"`, empty
   diagnostics, and a receipt that echoes the operation digest, the body digest, the
   comment identity, and the verified precondition. Do not create a second plan comment; the
   operation action is `update`.
9. Hand off at the pending-reframe boundary. Inspect again and expect `status: ready`,
   `next_action: prepare_review`, the current canonical requirements digest, and diagnostic
   `pending_reframe` ("The reframed plan requires an explicit reframe review event"). The
   published plan carrier binds the new exchange identifier, the current requirements
   digest, and the superseded review state digest as its prior state. The next reviewer
   event must be an explicit reframe review event. Do not self-review. Leave the superseded
   review comment and the authority record untouched.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | --------------- | --------------- |
| Pretty-printed authority record | The authority holder posted the reframe record as indented JSON for readability | Plan preparation rejected it: "The authority record body is not canonical JSON." The parser requires the exchange canonical byte form, not only parseable JSON | Serialize the complete comment body with the canonical encoder (sorted keys, compact separators, no trailing newline), publish it in one exact-byte write, and compute the receipt digest over the live body bytes |
| Free-chosen reframe exchange identifier | The authority record carried an exchange identifier chosen by its publisher, not derived from the snapshot | Plan preparation rejected it: "The authority record does not match its action context." The helper derives the new exchange identity over the full snapshot target, the current requirements digest, and the superseded state digest; the posted value matched no variant of the derivation | Compute the identifier from the produced snapshot (full target with host and issue node identity) and the two digests before publication. Correct the identifier before the record is bound; the receipt digest changes with the corrected body |
| Plain author event against a withheld inspection | Ran plan preparation with the ordinary author-response event while the inspection stayed withheld on requirements drift | Refused before preparation: the inspection is withheld, so the exchange is not awaiting a plan. The authority record alone does not change the inspection result | Use the reframe event with the authority receipt. Inspection stays withheld until the reframe plan revision is published |
| Wrong key in the publication-verification request | Sent the prepared result under a different request key than the helper requires | Rejected with "publication verification has invalid fields: missing prepared; unknown expected." | Send exactly `snapshot` and `prepared` in the verification request |

## Results & Parameters

### Configuration

```yaml
authority_record:
  body_form: canonical JSON (sorted keys, compact separators, no trailing newline)
  schema_id: athena.review-exchange.authority
  schema_version: 1
  action: reframe
  target: common review target (provider, repository, number, url)
  exchange_id: "issue-" + sha256(canonical JSON of {target: full snapshot target, requirements_sha256, supersedes_state_sha256})[:24]
  requirements_sha256: current canonical requirements digest
  prior_state_sha256: null
  supersedes_state_sha256: retained review state digest
  decisions: []
receipt:
  reference: comment identity string
  sha256: SHA-256 of the exact live comment body bytes
prepare_plan_event:
  event_type: reframe
  previous: retained review state envelope
  authority_receipt: receipt
  scope: retained target list
publication_verification_request:
  snapshot: fresh produced snapshot
  prepared: prepare-plan result
post_publication_inspection:
  status: ready
  next_action: prepare_review
  diagnostic: pending_reframe
```

### Expected Output

- The preparation returns `ready` with one `update` operation on the retained plan comment;
  its `expected_body_sha256` equals the live plan comment body digest.
- A fresh-snapshot re-preparation returns the same operation digest, body digest, and
  precondition digest.
- Publication verification returns `status: "verified"` with a receipt that echoes the
  operation and body digests and the comment identity; diagnostics are empty.
- The post-publication inspection returns `ready`, next action `prepare_review`, and the
  `pending_reframe` diagnostic; the plan carrier binds the new exchange identifier and the
  superseded review state digest as its prior state.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Issue-plan two-sided review exchange | One requirements-drift wedge with a retained review comment: an authority-backed reframe record was corrected to canonical JSON and the deterministic exchange identifier, prepared, published as one update of the retained plan comment with an idempotent re-preparation gate and byte-exact readback, verified, and inspected to ready with next action prepare_review and diagnostic pending_reframe | [notes](review-exchange-plan-reframe-authority-record.notes.md) |

## References

- [review-exchange-plan-only-requirements-rebind](review-exchange-plan-only-requirements-rebind.md) — the plan-only drift shape without a review comment and the single-producer mandate; its retained-review boundary is the shape this entry recovers.
- [review-exchange-head-refresh-carrier-repair](review-exchange-head-refresh-carrier-repair.md) — reframe supersession binding and carrier-chain rules for pull-request exchanges; a supersession binding must name the current logical state.
- [github-authority-receipt-resolution](github-authority-receipt-resolution.md) — authority receipt surface and reference forms for pull-request exchanges; the issue-plan exchange resolves the receipt against the authority-flagged comments of the produced snapshot.
- [review-exchange-terminal-manifest-construction](review-exchange-terminal-manifest-construction.md) — canonical-JSON rejection class for helper artifacts.
- [forge-exact-byte-comment-publication](forge-exact-byte-comment-publication.md) — exact-byte forge write and readback discipline for helper-prepared comment bodies.
