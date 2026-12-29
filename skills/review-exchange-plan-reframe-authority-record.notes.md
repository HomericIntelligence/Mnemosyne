# Notes: review-exchange-plan-reframe-authority-record

Supporting evidence for the main entry. One issue-plan review exchange, one
requirements-drift wedge, two author preparation attempts, one publication.

## Evidence sequence

1. An issue-plan exchange had one plan comment and one retained round-1 review
   comment. The issue title, body, and acceptance criteria did not change. The
   inspection returned `withheld`, next action `human_decision`, and diagnostic
   `requirements_drift`: "The plan carrier does not bind the current issue
   requirements." A hand-built legacy snapshot and a non-canonical review-time
   snapshot had bound different requirements digests than the mandated
   canonical snapshot producer.
2. The plan-only rebind route did not apply: the retained review state bound the
   old digest, and that shape stays withheld by design (see
   review-exchange-plan-only-requirements-rebind).
3. A repository-authority actor posted one reframe authority record comment on
   the issue. The snapshot marked it `is_authority: true`. The record fields were
   semantically the expected context: action `reframe`, the current canonical
   requirements digest, the retained review state digest as supersession, null
   prior state, empty decisions, and the four-field common review target.
4. First preparation attempt rejected the record: "The authority record body is
   not canonical JSON." The record body was pretty-printed JSON. Canonicalizing
   the encoding of the identical record (sorted keys, compact separators, no
   trailing newline) changed the body digest, and the readback matched the new
   bytes.
5. Second preparation attempt rejected the record: "The authority record does
   not match its action context." Source inspection of the installed exchange
   helper showed the expected context: every record field except `decisions`
   must equal the helper's expected context, and the reframe exchange identifier
   is derived deterministically as `"issue-" + sha256(canonical JSON of {target,
   requirements_sha256, supersedes_state_sha256})[:24]`. The derivation uses the
   snapshot's full target (host, issue node identity, number, provider,
   repository, url); the record `target` field uses the common review target
   (number, provider, repository, url).
6. The helper's own derivation over the mandated snapshot gave one exchange
   identifier. The posted record carried a different identifier. A bounded check
   over plausible variants (three candidate requirements digests, two candidate
   supersedes digests, and four target shapes) reproduced the posted identifier
   in no combination. The authority holder corrected only the `exchange_id`
   field in the existing comment; the receipt digest was recomputed from the new
   canonical body.
7. With the corrected record, preparation returned `ready`, next action
   `prepare_review`, empty diagnostics, and one `update` operation on the
   retained plan comment. The result echoed the authority receipt and the
   current requirements digest; `state` and `state_sha256` were null. The
   operation `expected_body_sha256` equaled the live retained plan comment
   digest.
8. A second preparation from a fresh produced snapshot returned the identical
   operation digest, body digest, and precondition digest. The prepared body was
   written with one exact-byte update call; readback was byte-exact and its
   digest equaled the operation `body_sha256`.
9. Publication verification first failed with "publication verification has
   invalid fields: missing prepared; unknown expected." because the request used
   an `expected` key. With the request fields `snapshot` and `prepared`, it
   returned `status: "verified"`, empty diagnostics, and a receipt echoing the
   operation digest, body digest, comment identity, and verified precondition;
   `state` and `state_sha256` were null.
10. The post-publication inspection returned `ready`, next action
    `prepare_review`, the current canonical requirements digest, and diagnostic
    `pending_reframe`: "The reframed plan requires an explicit reframe review
    event." The published plan carrier is an author-event envelope binding the
    new exchange identifier, the current requirements digest, and the superseded
    review state digest as `prior_state_sha256`. The inspection's retained state
    view still showed the superseded exchange; the pending-reframe diagnostic
    marks the next required reviewer transition.

## Boundary

- This entry covers the requirements-drift wedge with a retained review comment
  on an issue-plan exchange. The plan-only shape (no review comment) takes the
  reducer-native rebind route and the single-producer mandate in
  review-exchange-plan-only-requirements-rebind.
- Pull-request exchanges use different receipt surfaces and reference forms;
  see github-authority-receipt-resolution. The issue-plan helper resolved the
  receipt against the authority-flagged comments of the produced snapshot; the
  decimal comment identity string worked as the receipt reference there.
- The authority record is the authority holder's artifact. Encoding and
  identifier defects were corrected on the record with the holder's explicit
  ratification; an author agent should compute the expected values and report
  them rather than rewrite the record on its own.
- Canonical-JSON rejections share the encoder rule with the pull-request
  terminal-manifest input class (review-exchange-terminal-manifest-construction);
  the artifact and the rejection message differ.

## Session measurements

| Gate | Result |
| --- | --- |
| Preparation attempts before correction | 2 rejections (noncanonical body; action-context mismatch) |
| Deterministic identifier variants checked against the posted identifier | 24 combinations, 0 matches |
| Re-preparation from a fresh snapshot | identical operation digest, body digest, and precondition digest |
| Publication verification | `status: verified`, empty diagnostics |
| Post-publication inspection | `ready`, `next_action: prepare_review`, diagnostic `pending_reframe` |
