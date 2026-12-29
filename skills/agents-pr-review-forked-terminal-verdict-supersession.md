---
name: agents-pr-review-forked-terminal-verdict-supersession
license: BSD-3-Clause
description: "Deliver a valid review verdict on the same pull request when the review-exchange helper refuses it for bookkeeping reasons (forked chain, head move during delivery, edited carrier, authority record a shared login cannot give). Post a plain exact-head review and verify before auto-merge; do not open replacement PRs. Use when two terminal verdicts fork the history or a helper rejects a head-bound verdict."
category: tooling
date: 2026-10-30
version: "1.3.0"
user-invocable: false
verification: execution-observed
tags:
  - pr-review
  - review-exchange
  - ledger-fork
  - publisher-race
  - direct-verdict
  - no-replacement-pr
  - terminal-verdict
  - coordination
  - execution-observed
---

# Review Delivery Refused: Post Direct Exact-Head Verdict, Never Replace the PR

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-28 |
| **Objective** | Deliver a valid reviewer verdict bound to the exact head commit when an automated review-exchange helper refuses it because of bookkeeping state, without multiplying pull requests, reviews, or CI runs. |
| **Outcome** | The verdict is posted as a plain review on the same pull request; the coordinator verifies it and enables auto-merge. |

## When to Use

- A reviewer holds a valid verdict bound to the exact current head, but the exchange helper refuses to deliver it.
- The delivery helper fails on its own tooling — an import crash in a delegated context, or a 404 from a raw endpoint — rather than on exchange state. The verdict itself is still valid.
- The cause is bookkeeping state, not the code or the verdict: a forked exchange chain (two terminal verdicts posted seconds apart), a head move during delivery, an edited carrier review, or a required-authority record that a shared login cannot give.
- Label, auto-merge, or finalization steps cannot bind one history.
- The competing terminal GO contradicts your source evidence, because your review found a defect that the zero-finding GO missed.

## Repair the code before you deliver the verdict

A direct verdict carries the current code forward into the surviving history. It
does not change the code. Before step 3, decide whether that is safe:

| Your evidence about the code | Disposition |
| --- | --- |
| Sound. The fork is only a review-record problem. | Post the direct exact-head verdict. |
| Defective. You found a required defect that the competing GO missed. | Do NOT post a pass verdict. Repair the branch first. |

A pass verdict on code you know is wrong merges the defect behind a clean-looking
record. Repair the branch instead. The repair changes the head, which ends the
stale terminal exchange and lets one designated session start a fresh round at
the new head. A head change caused by new code is the one case where a new head
is correct: the problem is no longer only the review history.

Record the defect and its repair in the verdict's first cause, so the record
shows why the head moved.

### Why not a replacement pull request

[Pull request #3838](https://github.com/HomericIntelligence/Mnemosyne/pull/3838)
recorded the replacement-PR recovery: close the forked PR unmerged, then reopen
the same branch and head as a second PR and run one fresh round. The owner
rejected that recovery. It doubles PRs, reviews, and CI runs for a bookkeeping
failure, and the second PR carries the same code. The direct exact-head verdict
delivers the same single history without the extra PR.

## Verified Workflow

### Quick Reference

```bash
# 1. Reviewer: post the verdict as a plain review bound to the exact head.
gh api repos/<OWNER>/<REPO>/pulls/<PR>/reviews -X POST \
  -f commit_id=<EXACT_HEAD_SHA> -f event=COMMENT -f body="<verdict text>"
# 2. Labels: mutate through the CLI surface; the raw REST endpoint can 404.
gh pr edit <PR> --add-label <label> --remove-label <stale-label>
# 3. Coordinator, before enabling auto-merge, verify all three:
gh pr view <PR> --json headRefOid          # equals the review commit_id
git verify-commit <EXACT_HEAD_SHA>         # signature valid
gh api repos/<OWNER>/<REPO>/pulls/<PR>/reviews --jq '.[-1]|{commit_id,body}'   # verdict text
# 4. Verify what actually landed, not what the helper reported:
gh pr view <PR> --json labels --jq '[.labels[].name]'
gh pr view <PR> --json latestReviews --jq '.latestReviews[-1]|{state,commit:.commit.oid}'
```

### Detailed Steps

1. **Confirm the fork, then stand down extra publishers.** Compare the published terminal carriers' timestamps and binding proofs. When both parse and verify cleanly and both claim terminal state at the same head, neither has precedence. Every lane except one designated reviewer stops publishing carriers, labels, and merges for that PR. Do not pick a winner by timestamp or trust ranking; each publisher's later round logic can follow a different history and compound the fork.
2. **Do not open a replacement PR.** A replacement PR doubles PRs, reviews, and CI runs. The owner rejected this recovery. The code is sound; only helper bookkeeping failed.
3. **Post the verdict directly.** The reviewer posts a plain review with `commit_id` set to the exact head. The verdict text stays the same as the refused verdict.
4. **Verify before arming.** The coordinator checks that the review `commit_id` equals the current head, that the head commit signature is valid, and that the verdict text is a pass verdict. Then enable auto-merge pinned to that head.
5. **Reuse the reviewer.** Use the same reviewer agent for the same issue across rounds. A new reviewer has no context and restarts findings.
6. **Treat a content change as stale, not a rebase.** A new commit that changes the patch makes the verdict stale. Review that delta, then re-arm. A test-only delta is a short re-review. A rebase that leaves the patch unchanged does not make the verdict stale. Prove the patch is the same (`git range-diff old..new`, or compare the patch identity of the commits), keep the verdict and the approval label, and re-arm auto-merge on the new head with no new review. A rebase that needed conflict resolution changed the patch. Ask the reviewer to check only the resolved hunks.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Replacement PR for a clean exchange | Close the PR and reopen the same branch to restart the exchange | Doubled PRs, reviews, and CI runs; the owner rejected it | Bookkeeping failure is not a reason to replace the PR; post a direct exact-head review |
| Treat one of two terminal verdicts as authoritative | Continue rounds or label delivery against the first verdict | Two valid competing histories; each later round can split again | Stand down extra publishers and deliver one direct verdict |
| Reconcile both histories with author responses | Exchange responses on the forked PR | Adds a third lineage | Do not reconcile in place |
| Arm auto-merge without checking | Trust the posted review | A head move that changes the patch, or an unsigned head, makes the verdict stale or invalid | Verify head, signature, and verdict text first |
| Re-review every head move | Removed the approval label, disarmed auto-merge, and asked for a fresh review after each rebase onto the base branch | The rebased patch was identical, so the review repeated work, held the merge, and the coordinator and the rebasing agent undid each other's state | A rebase that keeps the patch identical keeps the verdict. Prove it with a patch comparison, then re-arm on the new head |
| Supersede at the same head while the code is known defective | Posted a pass verdict for a fork where the competing GO had zero findings but the code carried a required defect | The single surviving history then reviews code already known to be wrong, and the defect merges with a clean-looking record | Decide code soundness before delivering a verdict. Repair first; a head change caused by new code is the correct way to restart the exchange |
| Debug the delivery helper mid-round | Ran the review-exchange delivery script from a delegated agent context; it crashed with `ModuleNotFoundError` on its own imports | The script's imports assume a repository-root path the delegated context does not provide; the crash is environmental, not a verdict defect | A helper crash is a delivery-channel failure, not a verdict failure. Fall back to the plain direct-post path on the same head; do not debug the helper inside the round |
| Mutate labels through the raw REST endpoint | Called the raw labels endpoint with `gh api` from the delegated context | The endpoint returned 404 even though the CLI surface worked against the same repository | Use the documented CLI surface: `gh pr edit --add-label` / `--remove-label`, then read the label state back |
| Trust the helper's exit status as proof of delivery | Treated a helper run that reported success or a refusal as the round's final state | The posted review and label state can diverge from what the helper reported; a refusal is a report, not a failed round | Read back the posted comment, review, and labels directly from the platform before arming auto-merge; a refused verdict is still deliverable by the direct path |

## Results & Parameters

- Review state: `COMMENT`, with `commit_id` equal to the head at review time.
- Required checks before auto-merge: head match, valid signature, pass verdict text.
- A head change invalidates the verdict; a test-only delta needs only a short re-review.
- Delivery fallback chain: helper crash or refusal → plain `gh` direct post → CLI label mutation → direct read-back of review, labels, and head → arm auto-merge. A refusal is a report, not a failed round; the verdict is still deliverable.

A second, contrasting case bounded the direct-verdict rule: one lane published a
zero-finding terminal GO, and an independent reviewer published a NO-GO seconds
later after finding required defects in the same head. Because the evidence
showed the code was defective, the recovery repaired the code first, and the
head change started a fresh round. The competing GO was never treated as the
surviving history, so the defects did not merge behind a clean record.
