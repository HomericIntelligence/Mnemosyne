---
name: ci-gate-removal-preserve-test-cadence
description: "Remove a wrapper CI validation gate without losing the per-pull-request test execution, proof assurance, or scan posture that the gate supplied. Use when: (1) a change deletes a CI job, a reusable workflow, or a validator command table that re-ran test modules also listed in a test-tier inventory, (2) you must decide whether a module's tier membership gives the same check that the gate gave on a pull request, (3) the removed gate carried a process-wide deadline, a shell syntax check, a linter pin, a dedicated JUnit proof, or the only CI scan of a specific artifact, (4) the change deletes the job's own wrapper script and regression tests, or (5) a base merge or rebase already moved some affected modules so the change record may overstate the branch delta."
category: ci-cd
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - ci-cd
  - test-tier
  - gate-removal
  - coverage-parity
  - per-pr-execution
  - nightly-tier
  - promotion-profile
  - pytest-timeout
  - process-deadline
  - tier-inventory
  - junit
  - regression-test-deletion
  - security-posture-record
  - image-scan
  - verified-ci
---

# CI Gate Removal: Preserve Per-PR Test Cadence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Remove a wrapper CI validation gate without dropping the per-pull-request test execution, deadline, or proof assurance that only the gate supplied, and without silently shrinking a security posture the gate carried. |
| **Outcome** | Operational. A gate-removal change passed review in two rounds. Review round 1 found that four modules the gate ran per pull request stayed in the nightly tier and lost per-pull-request execution. The fix moved the modules to the pull-request tier, restored the 180-second deadline as a test-level timeout mark with a self-test, and corrected the change record. Hosted CI passed at the merged head. A second case deleted a per-pull-request image-scan job: review round 1 flagged that the PR body and the docs had not stated that the removed job was the only CI scan of the image, so the body and the docs now state the residual posture and the deleted tests are named. |

## When to Use

- A change deletes a CI job, a reusable workflow, or a validator command table whose pytest selections duplicate modules listed in a test-tier inventory.
- You want to claim that a removed gate was redundant with the test tiers.
- The removed gate carried an assurance that the tier runner does not carry: a process-wide timeout, a shell syntax check, a linter pin, a dedicated one-case JUnit proof, or the only CI scan of a specific artifact.
- A base merge or rebase moved the same modules or edited the same prose while the change waited, so the branch delta differs from the original removal.
- The change deletes the job's own wrapper script and regression tests — tests whose only subject is the removed job, for example a wrapper-script test file or a step-level test of a step inside the removed job.
- The change deletes the only CI check that scanned a specific artifact — for example, a scan of a container image — so the PR body and the change record must name the residual posture, not only the changed files.

## Verified Workflow

### Quick Reference

```text
# 1. Read every pytest module that the gate ran, from its command table at the merge base.
# 2. For each module, select the profile that executes it at the change head:
<runner> select-modules pr          # what the pull-request job runs
<runner> select-modules nightly     # what the scheduled job runs
<runner> select-modules promotion   # the complete root-module inventory
# 3. A module that the pull-request profile does not select loses the pre-merge check.
```

### Suggested Approach

1. **Audit execution cadence, not list membership.** A module in a nightly tier does not run on a pull request. The pull-request job runs only the pull-request profile. The nightly profile runs only its own schedule, usually on the default branch. The promotion profile runs the complete root-module inventory. Read the gate command table at the merge base and name each pytest module or node it ran. For each one, ask the inventory runner which profile selects it at the change head. Every module that the pull-request profile does not select loses the pre-merge check that the gate supplied.
2. **Keep pre-merge execution, or record the exact loss.** For each module that loses per-pull-request execution, do one action: move the module to the pull-request tier, or name the module and the exact loss in the change record. Do not state that all affected modules keep the same checks. A move makes the module run on every pull request, not only on changes that touch its paths, and removes it from the nightly profile. Measure the suite locally first; the wall time adds to every pull request. If the tier policy assigns the module class to the nightly tier, state why the move is the correct exception.
3. **Restore non-test assurance in-process, or name the removal.** A process-wide deadline can become a test-level deadline. Add the timeout plugin to the development dependencies, put the timeout mark with the original value on the diagnostic node, and add a self-test that asserts the marker name and its argument. Shard-level JUnit output and upload remain where the tier runner already passes a JUnit path and uploads the file. A dedicated one-case proof artifact does not return by itself. Name each removed assurance, for example the only linter pin or the only shell syntax check, in the change record and in the PR body. The same rule covers a removed check that was the only CI scan of a specific artifact — for example the only scan of a container image. In that case the PR body must state plainly that the removal also drops that scan, and that the residual posture is local verification only, not a new CI control. Do not write that the removed check was redundant when the loss is a security posture.
4. **Delete the job's own tests, or keep only tests that outlive the job.** A test whose only subject is the removed job — a wrapper-script test, or a step-level test of a step inside the removed job — must be deleted in the same change. Kept, it either fails because the subject is gone or tests nothing. Keep tests of modules and steps that survive, and keep the check that the surviving change set is still exercised. Do not reverse this to keep the tests: obsolete tests are dead weight that CI still runs.
5. **Prove the restored contract with the runner's own loader.** Replace an inverted tier expectation with a parametrized test that calls the real inventory loader and profile selector. Assert for each recovered module that it is in the pull-request profile, in the promotion profile, and not in the nightly profile. Keep the deadline self-test next to the diagnostic node.
6. **Re-diff against the moved base before you describe the delta.** The default branch can move the same module or edit the same prose while the change waits. After a rebase or base merge, diff the branch against the new base and describe only that delta. A module that the base already moved is kept, not moved again. Re-run the affected node selections on the merged head before you report the result.
7. **Report exact-head evidence.** Record the local node selections and their results, the inventory check, and the hosted run links for the exact head. Do not reuse a result from a superseded head.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Treat the wrapper gate as pure duplication | Deleted the gate and wrote that all affected modules keep their tiered checks | Review round 1 found four modules that only the nightly tier listed, so the gate was their only per-pull-request runner; the review returned NO-GO | Tier membership is not execution cadence; compare the gate module list with the profile that runs on pull requests |
| Record the loss and stop there | Corrected the record to name the four modules and the lost deadline and proof, and kept nightly-only execution | The reviewer accepted the corrected record as a closure, but the pre-merge signal stayed lost until the owner asked for the tier move | Recording the loss is honest; restoring pre-merge execution through the existing inventory is small and needs no new machinery |
| Name the removal as a redundancy claim only | Wrote that the removed check was redundant and did not state that the removed job was the only CI scan of the container image | A reviewer round flagged that the PR body and the docs understated the residual posture; the record-only fix had to be corrected again | Name the removed check's exact loss in the PR body and the docs, including the only CI scan of a specific artifact, and state the residual posture honestly |
| Restore the deadline in the record only | Named the removed process-wide deadline in prose | The tier runner does not carry a process-wide wrapper for a single node | Restore the deadline as a test-level timeout mark on the node and a self-test that asserts the marker and its argument |
| Claim the full module move after a base merge | Kept the original text that the change moves all four modules after the base had already moved one module itself | The branch-versus-base diff moved three modules; the fourth was already in the pull-request profile on the base | Re-diff against the merged base and describe only the branch delta |

## Results & Parameters

### Configuration

```yaml
gate_removal_audit:
  source: "<merge-base>:<gate-command-table>"
  per_module_profile: "runner select-modules <pr|nightly|promotion>"
  lost_per_pr: "module not selected by the pr profile"
  resolution: "move_to_pr_tier | name_loss_in_record"
  deadline_restore:
    dependency: "pytest-timeout"
    marker: "@pytest.mark.timeout(<seconds>)"
    self_test: "asserts marker name and argument on the diagnostic function"
  tier_test: "parametrized over recovered modules using the runner loader"
  record_rule: "name every removed assurance and every remaining loss, in the change record and the PR body"
  posture_rule: "name the only CI scan of a specific artifact as a removed assurance; state the residual posture honestly"
  test_deletion_rule: "delete tests whose only subject is the removed job; keep tests of surviving modules and steps"
```

### Expected Output

- Each pytest module that the removed gate ran is classified by the profile that executes it at the change head.
- A module that lost per-pull-request execution is either moved to the pull-request tier or named in the change record with the exact loss.
- A removed deadline or other assurance is restored in-process with a self-test, or named as removed.
- Every test whose only subject was the removed job is deleted in the same change; tests of surviving modules and steps are kept.
- The PR body and the change record name the removed check's exact loss — including the only CI scan of a specific artifact — and state the residual posture honestly.
- A parametrized tier-placement test proves the restored placement through the runner loader.
- Hosted CI passes on the exact head, and the change record matches the branch-versus-base diff.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A private multi-tier Python monorepo | A gate-removal change whose review round 1 found the per-pull-request coverage loss | Generalized identifiers; measurements and the two-round outcome are in [notes](ci-gate-removal-preserve-test-cadence.notes.md). |
| A private container-image repository | A per-pull-request image-scan job removed as redundant; review round 1 found that the PR body and the docs had not stated the residual posture | Generalized identifiers; the shape of the case, the deletion, and the review outcome are in [notes](ci-gate-removal-preserve-test-cadence.notes.md). |

## References

- [ci-test-partition-new-modules.md](ci-test-partition-new-modules.md) — the inventory partition invariants that the tier move must keep.
- [changed-path-gate-deletion-classification.md](changed-path-gate-deletion-classification.md) — classification of deleted paths in a fail-closed changed-path gate.
- [ci-hygiene-and-validation-gates.md](ci-hygiene-and-validation-gates.md) — design of lightweight validation gates.
