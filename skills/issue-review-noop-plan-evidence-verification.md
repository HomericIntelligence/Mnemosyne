---
name: issue-review-noop-plan-evidence-verification
description: "Independently re-verify the evidence of an issue plan that says the requirement is already satisfied at a recorded base commit and needs no code change. Use when you review a no-op plan that cites a merged change, a green test run, and a red-capability or mutation proof, when the checkout has moved past the plan's base commit, or when visible plan prose and the exchange carrier disagree on an identity digest."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-review
  - plan-review
  - no-op-plan
  - already-satisfied
  - evidence-verification
  - base-commit
  - blob-identity
  - mutation-probe
  - red-demonstration
  - isolated-copy
  - review-exchange
---

# Issue Review: Verify a No-Op Plan's Evidence

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Accept or reject an issue plan that proposes no code change because a merged change already satisfies the requirement at a recorded base commit. |
| **Outcome** | Successful. One independent plan review verified the delivery ancestry, transferred the test evidence to the base commit by blob identity, reproduced the green run, and reproduced the plan's red claim with a selective mutation on an isolated copy. The review returned GO with one nonblocking prose finding. |

A no-op plan asks the reviewer to accept that no work remains. Its proof usually names a merged change, a base commit, existing test nodes, a green count, and a red-capability demonstration. The reviewer must reproduce these claims independently. Reading the plan text is not evidence.

**Supporting cases:** [notes](issue-review-noop-plan-evidence-verification.notes.md)

## When to Use

- You review an issue plan that says a merged change already satisfies the requirement at a recorded base commit and proposes no code change.
- The plan cites existing tests as validation and reports both a green result and a red-capability or mutation demonstration.
- The current checkout or the default branch has moved past the plan's base commit.
- The plan recommends a close-as-satisfied disposition and leaves the close decision to maintainers.
- Visible plan prose cites an identity digest or value that disagrees with the structured exchange carrier, and you must judge the materiality.

## Verified Workflow

### Quick Reference

```bash
# 1. Prove the delivery is in the recorded base, not only in the default-branch tip.
git merge-base --is-ancestor <delivery-merge> <base-commit> && echo "delivered in base"
git merge-base --is-ancestor <base-commit> origin/<default-branch>

# 2. Prove the evidence bytes match between the base and the current checkout.
git rev-parse <base-commit>:<evidence-path> HEAD:<evidence-path>   # equal OIDs = equal bytes

# 3. Reproduce the green run and reconcile the count with the parametrization.
<python> -m pytest -p no:cacheprovider -q --no-header -o addopts="" <cited-node-ids>

# 4. Reproduce the red claim on an isolated extraction of the base bytes.
git archive <base-commit> -- <test-path> <fixture-path> | tar -x -C <scratch>
# Run unmutated first; then mutate only the claimed bound and rerun.
```

### Suggested Approach

1. **Verify the delivery ancestry against the recorded base.** A merged state or an ancestor check against the default-branch tip does not prove that the change is in the base commit that the plan binds. Prove `git merge-base --is-ancestor <delivery-merge> <base-commit>`, and prove that the base commit is on the default-branch lineage. If the delivery landed after the base commit, the plan's base claim is false; re-scope the evidence to the tip or reject the base claim.

2. **Transfer test evidence by blob identity.** For each file the cited tests read, compare the Git blob OID at the base commit with the blob OID at the current checkout (`git rev-parse <base-commit>:<path> HEAD:<path>`). If all are equal, the current checkout holds the exact base bytes and a run at HEAD is bound evidence for the base commit. Record the equal OIDs. If one blob differs, extract the base tree into an isolated directory or worktree and run there. This avoids a worktree move and keeps the base binding exact.

3. **Reconcile the green count with the parametrization product.** Run the exact cited node IDs. Check that the collected count equals the sum of the parametrized cases across the selected nodes (for example `2 + 8 + 6 + 2 + 1 = 19`). A smaller count means a case vanished or the selection missed it. Record the command, the source binding, and the result.

4. **Reproduce the red claim with a selective mutation on an isolated copy.** A plan that says its tests are not shape, wiring, or string checks must show that a behavior change makes them fail. Extract only the base test module and the files it reads (`git archive <base-commit> -- <paths> | tar -x -C <scratch>`). Run the unmutated copy as a sanity control; all selected cases must pass. Then make one minimal mutation of the exact claimed bound and rerun. Require the exact predicted parametrized cases to fail and the other selected cases to pass. An unexpected failure set, or zero failures, disproves the guard claim.
   - Keep the scratch copy minimal. If a test conftest imports the package under test and the selected nodes use no fixture from it, extract without that conftest so the module imports only its direct dependencies (standard library, test runner, parser). Record the choice.

5. **Judge a stale identity literal in visible prose as nonblocking.** In a structured review exchange, the carrier and the helper digest from the canonical snapshot bind the identity. If the visible plan prose self-cites a superseded digest while the carrier records the current one, record a minor suggestion finding and keep GO. State that the epoch binding is sound. A stale carrier or a stale requirements binding is a required finding; a prose literal is not.

6. **Check the context claims cheaply.** Confirm the cited change request state (closed or merged), the cited branches, and that no sibling record duplicates the finding. The plan's close recommendation stays a recommendation: a reviewer does not close, label, or edit the issue.

7. **State the evidence limits.** If local test execution is not available, report the validation as unavailable, list the static checks that passed, and name the unexecuted checks. Do not report a reproduced result that you did not run.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The direct verification succeeded in the source session. | N/A | No change was necessary. The constraint rows below record the failure modes this workflow prevents. |
| Check only that the delivery merged and is on the default-branch tip | Ancestor check against the tip, not against the recorded base commit | A delivery that merged after the base commit would look valid | Test `--is-ancestor <delivery-merge> <base-commit>` against the bound base |
| Run the cited tests at the current checkout without comparing blobs | Ran the nodes at HEAD and treated the result as base-bound | The result proves the base only when the test bytes match at both revisions | Prove equal blob OIDs first; otherwise extract the base tree |
| Assume subprocess tests are behavior tests | Read a subprocess call and accepted the guard | A shape or wiring test can also launch a script | Mutate the claimed bound on an isolated copy; require the predicted cases to fail |
| Report the stale prose digest as a required finding | Blocked a sound plan over a visible text literal | The carrier bound the canonical digest; the binding was correct | Treat a prose literal mismatch as a nonblocking suggestion |

## Results & Parameters

### Configuration

```bash
# Base-bound evidence transfer and isolated extraction
git rev-parse <base-commit>:<path-a> HEAD:<path-a>
git rev-parse <base-commit>:<path-b> HEAD:<path-b>
git archive <base-commit> -- <test-module> <fixture-directory> | tar -x -C <scratch-root>

# Focused run with repository add-ons disabled and no cache writes
python -m pytest -p no:cacheprovider -q --no-header -o addopts="" <five-node-ids>
```

### Expected Output

- Equal blob OIDs for each cited evidence file, or an isolated extraction at the base commit.
- A green run whose collected count equals the parametrization sum.
- An unmutated scratch run with all selected cases passing, then a mutation run where only the predicted parametrized cases fail.
- A verdict with one declared scope, the bound identity, and any nonblocking findings.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| An internal Python service repository | Independent issue-plan review of an already-satisfied no-op plan bound to one base commit | Three evidence files were blob-identical between the base and the checkout. 19 of 19 cases passed (2 + 8 + 6 + 2 + 1). On the isolated copy, the mutated bound failed exactly 2 of 6 supervisor cases. See [notes](issue-review-noop-plan-evidence-verification.notes.md). |

## References

- [planning-check-already-shipped-before-planning](planning-check-already-shipped-before-planning.md) — premise check for planners and implementers who verify whether work already shipped.
- [probe-mutation-restore-verification](probe-mutation-restore-verification.md) — scratch-copy mutation hygiene and restore proof when a mutation touches a tracked worktree.
- [merged-content-verify](merged-content-verify.md) — ancestry and content checks for a merged delivery.
- [review-exchange-epoch-token-classification](review-exchange-epoch-token-classification.md) — classify content digests and epoch tokens before verification.
