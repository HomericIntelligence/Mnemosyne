---
name: review-exchange-retired-protocol-completion
description: "Complete an issue plan-review cycle whose published comments still carry retired review-exchange carriers by using the installed non-binding plan-issue and issue-review skills. Use when: (1) an issue has a carrier-based plan comment and review comment from an older runtime and the installed skill tree no longer ships the review-exchange skill or its helper scripts, (2) the canonical snapshot producer and exchange inspection return a withheld result with a requirements-drift diagnostic and a human-decision next action because the carriers bind an older snapshot normalization, (3) a prior review verdict is NO-GO and its findings must be answered after the carrier protocol was retired, or (4) a continuation task asks to advance or close a carrier-based plan review without the retired tooling."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - review-exchange
  - retired-protocol
  - plan-issue
  - issue-review
  - verdict-label
  - carrier
  - requirements-drift
  - issue-plan
---

# Review-Exchange Retired Protocol Completion

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Bring an issue plan-review cycle to its current end state when its published artifacts still use the retired carrier-based review-exchange protocol. |
| **Outcome** | Successful. The retired exchange was not revived. The actor-owned plan comment received a revised plan in the installed format, the next review round was published as a new comment, and the verdict state label was applied and read back. |
| **Verification** | verified-live in one issue cycle: the plan comment read-back matched the revised bytes, the new review comment read-back matched the prepared review, and the label read-back held one verdict label with the sibling absent. |

## When to Use

- An issue still has a plan comment with a review-exchange author-event carrier and a review comment with a state carrier from an older runtime.
- The installed skill tree no longer ships the review-exchange skill or its helper scripts. The installed plan-issue skill writes one marker-first actor-owned plan comment, and the installed issue-review skill publishes a review comment plus a verdict state label.
- The canonical snapshot producer and exchange inspection return a withheld result with a requirements-drift diagnostic and a human-decision next action, because both carriers bind an older snapshot normalization.
- A prior review verdict is NO-GO, and its findings must be answered after the carrier protocol was retired.
- A continuation task asks to advance or close a carrier-based plan review without the retired tooling.

## Verified Workflow

### Quick Reference

```text
1. Read the installed plan-issue and issue-review skills; confirm no review-exchange skill exists.
2. Do not revive the carrier state machine with an older helper corpus.
3. plan-issue: update the same actor-owned plan comment (marker line first, revised text, no carrier fence); read back exact bytes.
4. issue-review: publish the next review round as one new review comment; set the verdict state label; read back the comment and the label set.
```

### Suggested Approach

1. Establish which contract is installed. Read the installed plan-issue and issue-review skill files and list the installed skill directory. When review-exchange and its helpers are absent, the installed contract is the non-binding, label-based plan review flow. Carrier blocks in old comments are history, not an active protocol.
2. Do not reconstruct the retired exchange state. Do not fetch an older tool corpus to run the retired helper, do not hand-edit a carrier, and do not post a reframe or human-decision authority record that no authorized person issued. The legacy helper withholds a carrier that a retained review comment depends on, and it does not rebind a stale requirements digest.
3. Answer the prior review findings in a revised plan on the same actor-owned plan comment. Put the artifact marker line first, state the revision and the prior review round in the text, and map each prior required finding to the text that closes it. Omit the retired carrier fence; the installed plan format carries no carrier.
4. Publish the exact prepared bytes with the forge comment update mechanism. Read the comment back and compare it with the prepared text.
5. Deliver the next review round with the installed issue-review skill. Publish one new review comment for the round; do not overwrite the prior round comment. Start the comment with the review marker line and include the architecture decision, requirement coverage, the resolution of each prior finding, the test-quality assessment, residual risks, and the verdict.
6. Set the matching state label for the review kind and verdict, and remove the sibling label. Keep unrelated labels. If a delivery helper reports a label write failure after it already published the comment, do not run the helper again; apply only the label with a supported method and read the labels back.
7. Stop when the plan comment bytes, the new review comment bytes, and the single verdict label are each confirmed by read-back.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Inspect the old exchange with the canonical helper | Built the issue snapshot with the canonical producer and ran the exchange inspection on the live issue. | Both carriers bound a digest from an older ad-hoc snapshot. The inspection returned withheld with requirements drift and a human-decision next action. | A carrier that a retained review comment depends on is not rebindable by the helper. The carrier state does not match the current workflow. |
| Continue the carrier protocol with an older helper corpus | Ran the older exchange helper against a hand-normalized snapshot and checked the reframe and rebind routes. | The installed skill tree removed the protocol, and the older helper refuses the drifted carrier. | A retired helper is not a lost file to restore. Use the installed skills. |
| Re-run the delivery helper after its label step failed | The helper posted the review comment, then its label write returned HTTP 404 and the helper reported delivery failed. | A second run would post a duplicate review comment. | Repair only the label write with a supported method and read the labels back (see the GitHub issue-label write method fallback skill). |

## Results & Parameters

### Configuration

- Installed-contract check: the installed plan-issue skill instructs one marker-first actor-owned plan comment; the installed issue-review skill instructs a review comment plus a verdict label; no review-exchange skill or exchange helper exists in the installed skill tree.
- Retired-carrier check: the old plan comment ends with an author-event carrier fence and the old review comment ends with a state carrier fence; an extraction by the older helper binds the old requirements digest.
- Completion set: one updated plan comment, one new review comment for the next review round, and one verdict state label for the plan review kind.

### Expected Output

- Plan comment read-back equals the prepared visible plan bytes.
- Review comment read-back equals the prepared review bytes and carries one review marker line.
- Label read-back contains the new verdict label, does not contain its sibling verdict label, and keeps unrelated labels.

## Supporting Detail

See [notes](./review-exchange-retired-protocol-completion.notes.md) for the generalized evidence sequence and limits.
