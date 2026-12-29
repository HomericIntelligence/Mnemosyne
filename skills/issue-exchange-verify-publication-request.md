---
name: issue-exchange-verify-publication-request
license: BSD-3-Clause
description: "Verify a published issue-exchange comment with the complete prepared result embedded in the verification request, and classify the outcome before any follow-up action. Use when: (1) a plan or review comment was created or updated from a helper-prepared exchange operation and you must run the helper's publication verification against a fresh readback snapshot, (2) publication verification exits non-zero with a one-line diagnostic and no JSON on standard output although the comment already exists, (3) you must distinguish a request-shape rejection from an unknown publication outcome before any retry, or (4) you must record the verified comment identity, URL, and digests for a report."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [issue-exchange, verify-publication, prepared-result, snapshot, request-shape, protocol-rejection, unknown-outcome, receipt, readback, stdout-stderr-separation]
---

# Issue-Exchange Publication Verification Request

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Run the issue-exchange helper's publication verification with the correct request shape, and classify its result before any follow-up action. |
| **Outcome** | Operational. A stub verification request carrying only the snapshot and the new comment id was rejected with exit status 1 and no JSON result. The request rebuilt from the complete prepared result and a fresh snapshot verified the readback and returned the state digest and receipt. |
| **Verification** | verified-local: one live round-1 plan publication in a bounded issue-exchange batch, plus a local reproduction of the request-shape rejection against the helper (exit status 1, empty standard output, one-line diagnostic on standard error). |

## When to Use

- You created or updated a canonical plan or review comment from a helper-prepared operation, and the helper's publication verification command has not yet run.
- Publication verification exits non-zero with a one-line diagnostic and no JSON result, although the published comment exists.
- You must decide whether the verifier call failed at request validation (correct the request and re-run the verifier) or returned an ambiguous publication outcome (do not retry the write).
- You must report the published comment's URL, comment id, and operation, body, or state digests from the verified result.

## Verified Workflow

### Quick Reference

```bash
# 1. Build the request from the saved prepare result and a fresh readback snapshot.
python3 -c "import json; json.dump({'prepared': json.load(open('prepared.json')), 'snapshot': json.load(open('snapshot-after-write.json'))}, open('verify.json','w'))"

# 2. Run the helper with separate streams and capture the exit status.
python3 <exchange-helper> verify-publication verify.json > verify-result.json 2> verify.err; rc=$?
echo "exit=$rc"; cat verify.err
python3 -m json.tool verify-result.json
```

### Suggested Approach

1. Keep the exact result of the prepare command (`prepare-plan` or `prepare-review`) from the moment the publish operation runs. Do not rebuild or edit it. The verification request takes exactly two top-level fields:
   - `prepared`: the complete ready prepare result, including its operation, body digest, and precondition digest.
   - `snapshot`: a fresh snapshot taken after the comment write.
   Do not build a minimal request from the comment id or the snapshot alone. The helper validates the exact field set and the internal digests of the complete prepared record.
2. Capture standard output and standard error in separate files, and record the exit status. Merging the streams hides the difference between a JSON result and a one-line diagnostic.
3. Classify the result before you act:
   - Exit status 0 with a JSON result on standard output: read its `status` field.
     - `verified`: the readback matches the prepared operation. The result carries `state_sha256` and a `receipt` with `operation_sha256`, `action`, `artifact`, `comment_id`, `url`, `body_sha256`, and `verified_precondition_sha256`. Take reported URLs and comment identities from this receipt or the saved forge response, not from memory or terminal output.
     - `unknown_outcome`: the helper could not prove the exact publication. The result has no receipt. Do not retry the write; apply the exchange recovery contract with the diagnostic.
   - Exit status 1 with a one-line diagnostic on standard error and empty standard output: request or protocol rejection. This call did not verify a publication outcome and did not change the forge. When the write already succeeded and only the request shape was wrong, rebuild the request from the saved prepare result with a fresh snapshot and run the verifier again. Do not publish a new comment to recover from a request error.
   - Exit status 2: operational failure, such as an input read error or an unusable helper corpus. Recover the operational cause before you retry.
4. Confirm the follow-up inspection. After a `verified` result, take another fresh snapshot and run the helper's inspection command. Confirm that its next action matches the role you published (for example `prepare_review` after a plan publish, or `finalize` after a terminal review).
5. Keep the verified digest and receipt with the publication record for the report. Record the receipt fields as data, not as a retyped copy.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Attempt 1 | Built the verification request from the fresh snapshot and the new comment id only: `snapshot` plus a `publication` object naming the comment. | The helper accepts exactly `prepared` and `snapshot`. It rejected the field set with exit status 1 and a one-line diagnostic on standard error, and wrote no JSON to standard output. | Build the request from the saved complete prepare result under `prepared` and a fresh snapshot under `snapshot`. A request rejection asserts no publication outcome, so correcting the request and re-running the verifier is safe when the write already succeeded. |
| Attempt 2 | Merged standard error into the captured output file and parsed that file as JSON. | The capture held the helper's one-line diagnostic, not a result. The JSON parse error also hid the helper's own field-set message. | Redirect standard output and standard error to separate files, and print the exit status before parsing a result. |


## Results & Parameters

### Configuration

Request shape (exactly two top-level fields):

```json
{
  "prepared": {
    "schema_id": "<prepare-result schema>",
    "schema_version": 1,
    "status": "ready",
    "operation": {},
    "...": "complete ready prepare result"
  },
  "snapshot": {
    "schema_id": "<snapshot schema>",
    "...": "fresh snapshot after the comment write"
  }
}
```

Verified result shape:

```json
{
  "status": "verified",
  "state_sha256": "<digest or null>",
  "receipt": {
    "operation_sha256": "<digest>",
    "action": "create",
    "artifact": "plan",
    "comment_id": "<forge comment id>",
    "url": "<comment url>",
    "body_sha256": "<digest>",
    "verified_precondition_sha256": "<digest>"
  },
  "diagnostics": []
}
```

### Expected Output

- A verified run exits 0, writes one JSON object to standard output, and leaves standard error empty.
- The result has `status: "verified"` and a populated `receipt`; `diagnostics` is empty.
- A field-set rejection exits 1, writes nothing to standard output, and writes one diagnostic line to standard error, for example `publication verification has invalid fields: missing prepared; unknown publication.`.
- The reported URL and comment id equal `receipt.url` and `receipt.comment_id`.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private automation monorepo (privacy-generalized) | Issue-exchange plan publication in a bounded batch: a stub verification request was rejected and the request rebuilt from the prepared result verified the readback | See [notes](issue-exchange-verify-publication-request.notes.md). |

## References

- [forge-exact-byte-comment-publication](forge-exact-byte-comment-publication.md) — exact-byte write path for the helper-prepared comment body that this verification request follows.
- [review-exchange-plan-only-requirements-rebind](review-exchange-plan-only-requirements-rebind.md) — snapshot producer and requirements digest in the issue-plan exchange.
