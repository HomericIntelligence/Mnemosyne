---
name: continuation-prompt-after-verified-publication
license: BSD-3-Clause
description: "Answer a continuation prompt that follows a helper-verified terminal publication with read-only re-verification, not a repeated write. Use when: (1) a worker session or sub-agent reports a verified publication and stops, then receives a prompt such as 'continue the work that was interrupted' or 'resume', (2) the parent or coordinator cannot tell whether the worker stopped early or finished, (3) the temporary workspace from the earlier turn no longer exists, or (4) a one-marker protocol forbids a second create for the same role."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - continuation
  - resume
  - read-only-verification
  - review-exchange
  - issue-plan
  - publication-receipt
  - one-marker-invariant
  - idempotent-response
  - subagent
  - workspace-expiry
---

# Continuation Prompt After Verified Publication

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide what a completed worker session does when a later prompt says to continue work that already finished with a verified one-write publication, without repeating the write. |
| **Outcome** | Successful. A delegated issue-plan review published a verified GO carrier and stopped; two later continuation prompts were answered with fresh read-only snapshot and inspect, and the live review identity and state digest matched the recorded publication receipt both times. No duplicate marker was created. |

A helper-verified publication receipt is proof of a completed terminal write. A
continuation prompt does not change that proof. Repeating the write path can
create a duplicate canonical artifact or an identity conflict. Treat the prompt
as a request for a read-only state check and a completion report.

## When to Use

- A delegated session or sub-agent published a canonical artifact with a helper verifier (issue plan, issue review, comment, or review record) and returned a final report with receipt identifiers.
- A later prompt says to continue the work, resume, or finish the interrupted task, although the session already completed its terminal step.
- The parent or coordinator cannot distinguish an early stop from a completed stop.
- The protocol keeps one canonical artifact for each role, so a second create breaks the exchange identity.
- The temporary workspace from the earlier turn is gone, and the only durable facts are on the forge and in the reported receipt.

## Verified Workflow

### Quick Reference

```text
continuation prompt after a verified terminal write
  -> read-only re-verification on the live forge
  -> compare live artifact identity and state digest with the reported receipt
  -> equal: report complete and name the next role's action
  -> not equal: report the drift class and withhold the write
```

### Suggested Approach

1. Classify the earlier turn before you act. If the final report recorded a verified publication status and a publication receipt, the write step is complete. Do not treat the continuation prompt as evidence of an unfinished write.
2. Do not repeat the preparation or the publication. The role's canonical marker is an identity. A second create produces a duplicate marker or an identity conflict. A prepare helper run against a completed exchange either withholds or asks for a role you do not own.
3. Read the live state through the protocol's own read-only path. Take a fresh canonical snapshot and run the helper's inspect command. Do not use the earlier temporary workspace as evidence; it can expire between turns.
4. Compare the live state with the receipt in the final report: artifact comment identity, complete-body digest, and state digest. Also confirm that the requirements identity and the peer artifact digest did not change.
5. Select the outcome:
   - Live values equal the receipt: report the verified completion state read-only. Name the next role's action from the inspector's next-action field (for example, finalize, author response, or human decision) and stop.
   - Live values differ or an identity diagnostic appears: report the drift class (missing, moved, foreign marker, or changed peer) with the read-only evidence. Do not write to repair the exchange without protocol authority.
   - The inspector reports an action that this role owns: perform only that action through the normal prepare, fresh-snapshot, re-prepare, write, and verify sequence.
6. Keep receipt identifiers in the durable final report: artifact identity, body digest, operation digest, state digest, and the next action. A later turn can rebuild the comparison from the live state when the temporary workspace is gone. Compute each digest from the exact bytes; do not write a remembered or placeholder digest.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | --------------- | ------------- | --------------- |
| Attempt 1 | Rely on the earlier temporary workspace to hold the receipt for the next turn. | The workspace was removed between turns, so local receipt files were absent; the live forge state and the reported receipt values were the only durable evidence. | Put the receipt identifiers in the final report and re-derive state from the forge. |
| Attempt 2 | Write a remembered digest prefix into the review visible content before computing the hash. | The prefix was a placeholder, not the digest of the exact visible bytes; it was detected and replaced with the computed digest before preparation. | Compute every digest from the exact bytes before you write it into a carrier or a report. |

## Results & Parameters

### Configuration

```yaml
continuation_check:
  trigger: "continue the work that was interrupted"
  mode: read-only
  read_path: "fresh canonical snapshot, then protocol inspect"
  compare:
    - artifact_comment_id
    - artifact_body_sha256
    - state_sha256
    - requirements_sha256
    - peer_body_sha256
  outcomes:
    match: "report completion read-only; name next_action"
    mismatch: "report drift class; withhold write"
  final_report_must_include:
    - artifact_comment_id
    - body_sha256
    - operation_sha256
    - state_sha256
    - next_action
```

### Expected Output

- No second carrier or duplicate marker is created for the exchange.
- The live artifact identity and digest agree with the published receipt.
- The response reports the verified state and names the next role's action.
- A mismatch is reported with read-only evidence and no write.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private documentation review exchange (privacy-generalized) | One delegated issue-plan review published a verified GO carrier and stopped; two later continuation prompts were answered by fresh snapshots and inspect against the recorded receipt | See [notes](continuation-prompt-after-verified-publication.notes.md). |

## References

- [forge-exact-byte-comment-publication](forge-exact-byte-comment-publication.md) — exact-byte write path and the one-comment-per-role invariant.
- [background-lane-timeout-artifact-reconcile](background-lane-timeout-artifact-reconcile.md) — reconciliation when a lane's write state is unknown after a timeout.
- [reconcile-before-retry-mutation-status-loss](reconcile-before-retry-mutation-status-loss.md) — decide whether a mutating command with an unobserved status is complete.
- [verify-completion-report-against-forge](verify-completion-report-against-forge.md) — coordinator-side verification of a lane completion report.
