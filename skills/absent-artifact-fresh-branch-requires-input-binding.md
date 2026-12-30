---
name: absent-artifact-fresh-branch-requires-input-binding
description: "Validate an admission that points to an artifact in mutable source state. Use when: (1) a current artifact is absent or not finalized and the validator has an early return for a fresh admission, (2) an admitted digest names a sealed artifact that a later source change can remove, (3) a workflow can create its own artifact after admission and rebind the digest, or (4) a changed intake must hold for reconciliation instead of entering a new-work path."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - admission
  - digest-binding
  - artifact-validation
  - fresh-path
  - fail-closed
  - reconciliation
  - mutable-source
  - intake-change
  - sealed-artifact
  - regression-test
---

# Absent Artifact Fresh Branch Requires Input Binding

**Supporting evidence:** [notes](./absent-artifact-fresh-branch-requires-input-binding.notes.md)

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Keep an admission validator fail-closed when the admitted artifact is absent or not finalized in mutable source state. |
| **Outcome** | Operational. A validator that returned early for every non-finalized artifact accepted a changed intake as a fresh admission. The repair binds the fresh path to the admission digest and holds every other case for reconciliation. |

## When to Use

- A validator compares mutable source state, such as an item body or plan, with an immutable admission digest.
- The validator has a fresh path for absent or non-finalized source state.
- An admission can carry a sealed artifact digest, and a later edit can replace the artifact with ordinary input text.
- A workflow can create a private artifact after admission and then rebind the admission to that artifact.
- The caller must stop a changed intake before dispatch, with an explicit hold or reconciliation result.

Do not use this rule for optional provenance that leaves an independent content digest check in place. If missing traceability keeps a mandatory digest check active, select the warning path. Use this rule when the missing record removes the digest check itself.

## Verified Workflow

### Quick Reference

| Current source state | Admission evidence | Decision |
| --- | --- | --- |
| Artifact present and finalized | Current digest and expected input match the admitted digest | Accept |
| Artifact present and finalized | Digest or expected input differs | Reject or hold as changed intake |
| Artifact absent or not finalized | Admission digest matches the current input that the fresh admission was created for | Accept the fresh path |
| Artifact absent or not finalized | This admission recorded its own produced artifact digest and it matches the attempt | Accept the post-planning path |
| Artifact absent or not finalized | Neither condition holds | Reject or hold for reconciliation |

The absent state alone is never proof of a fresh admission.

### Suggested Approach

1. Identify the immutable admission value. Find the digest or sealed identity that the admission carries. Treat mutable source state as an untrusted read.
2. Remove the unconditional early return. For absent or non-finalized state, test the admission digest against the current input. A fresh admission binds its digest to that input, such as the issue body that the admission was created for.
3. Reject every mismatch. A sealed admission whose artifact disappeared now looks absent, but its admission digest does not match the current input. Hold it for reconciliation. Do not let it start a new planning or implementation path.
4. Record artifacts that the workflow produces after admission. When a planning step creates a private artifact and rebinds the admission digest to it, record that produced digest in the validating component with an explicit operation. Later validation can accept the recorded digest when the mutable source still has no finalized artifact. Do not infer the produced state from a changed digest or from a stale variable.
5. Keep the finalized check strict. When source state is finalized or present, require both the exact digest match and the expected-input match. Do not weaken either comparison to accept a changed intake.
6. Test both sides of the branch. Test a fresh admission whose digest binds to the current input, and test a sealed admission whose input was replaced by ordinary non-finalized text. Drive the real intake path. Assert that the fresh case proceeds and the changed case holds with the reconciliation reason and no job dispatch. Add a test for the post-admission private artifact path so that the stricter branch does not break legitimate planning.
7. Verify at the exact head and compare with the merge base. Run the focused validator and intake tests, then the static checks. Confirm that the changed-intake test failed at the old head and passes after the repair.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Return early when the current plan is not finalized | The validator treated every non-finalized plan as a fresh issue and skipped all digest checks. | A sealed admission whose source body was replaced by an ordinary idea passed the fresh path and bypassed the intake-change hold. | Absence is not a fresh admission. Bind the fresh path to the admission digest and the current input. |
| Require a finalized plan for every admission | The first strict form rejected all absent state before the workflow could create its own plan. | A legitimate fresh path produces a private plan after admission and then rebinds the admission to that plan. | Keep a record of the artifact that the admission itself produced. Do not remove the fresh path. |
| Infer the produced artifact from a changed digest | The validator compared the attempt digest with the original admission digest to detect a produced plan. | Test replacements and future admission modes can also change the digest, so the inference accepts states that it did not prove. | Record the produced digest at the explicit bind point and accept only that recorded value. |
| Test only the old failure or only the new fixed case | The old test covered the changed intake, and the new test covered only the fresh case. | The first strict repair broke the legitimate private-plan path, and the narrow test did not show it until the wider selection ran. | Add both negative and positive branches, plus the post-planning path, to the same focused selection. |

## Results & Parameters

### Configuration

```text
admission:
  immutable_digest: required
fresh_branch:
  accept_only_when:
    - digest(current_input) == admission_digest
    - or produced_artifact_digest == attempt_digest
else:
  action: hold
  reason: reconciliation_required
```

### Expected Output

- A fresh admission reaches its planning or dispatch path only when its digest binds the current input.
- A changed intake on a sealed admission stops with a reconciliation hold before any job or mutation starts.
- A private artifact produced after admission continues through later validation from its recorded digest.
- Focused tests cover the fresh, changed, and produced-artifact branches.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| An automation pipeline | Admission validator repair at a pull-request head | The changed-intake regression failed at the review head, passed at the repair head, and the focused file selection passed 73 tests. See [notes](./absent-artifact-fresh-branch-requires-input-binding.notes.md). |

## References

- [Provenance absence warns when digest check remains](provenance-absence-warns-when-digest-check-remains.md) — use that warning rule only when an independent digest check still protects every use.
- [Reconcile before retry after mutation status loss](reconcile-before-retry-mutation-status-loss.md) — treat unknown or absent state as a distinct case and keep the in-flight state until reconciliation proves the outcome.
- [Acceptance check receipt requires explicit success](acceptance-check-receipt-requires-explicit-success.md) — require an explicit success receipt instead of accepting empty or missing output.
