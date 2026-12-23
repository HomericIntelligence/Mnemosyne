---
name: model-revision-staging-verification
license: BSD-3-Clause
description: "Stage a newer upstream model revision into a new sibling tree on each serving cluster and verify exact file content before any pin, manifest, release, or replica changes. Use when: (1) a served model must move to a newer upstream revision without changing the active tree, (2) a staged model tree must match the upstream tree at an exact revision, (3) an upstream tree mixes Git LFS payloads and regular Git files, (4) a pin already names the revision but a cluster has no staged tree or no current verification, or (5) staging must run as a service principal."
category: tooling
date: 2026-12-23
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - model-weights
  - staging
  - verification
  - upstream-revision
  - huggingface
  - git-lfs
  - git-blob-oid
  - content-identity
  - rollout-gate
  - service-account
---

# Model Revision Staging Verification

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-23 |
| **Objective** | Move a served model to a newer upstream revision by staging and verifying a new sibling tree on every target cluster, while the current tree, release records, and running replicas stay unchanged. |
| **Outcome** | Operational. Two upstream revisions were staged into new revision-suffixed sibling trees on two clusters. Verification matched every expected file by byte size and content identity (LFS SHA-256 or Git blob object ID), with zero drifted, missing, or extra files. The pin branch stayed unmerged until both clusters passed. |

The upstream revision is an immutable source identity, not a serving activation.
Staging proves that the bytes on each cluster equal the upstream tree at that
revision. It does not prove quality, engine support, or serving readiness.

## When to Use

- A serving platform must move a model to a newer upstream repository revision,
  and the active tree and running replicas must stay unchanged during staging.
- A staged model tree must be proven equal to the upstream tree at an exact
  commit SHA before you update a cookbook pin, path, manifest, or release record.
- The upstream tree contains Git LFS payloads and regular Git files, or a
  revision changes only code or metadata files while weight shards stay equal.
- The repository pin already names the new revision, but a target cluster has
  no staged sibling at that revision or has no current verification result.
- Staging must run as the service account that owns the model store, and your
  personal administrator credential is pending or ineligible.

For tree relocation, resumable copy, and promotion of an existing tree, use
[slurm-shared-storage-artifact-relocation](slurm-shared-storage-artifact-relocation.md).
For complete paginated upstream size and tree reads, use
[hf-repo-size-estimation-paginated-tree](hf-repo-size-estimation-paginated-tree.md).
For issue-tracked retargeting of the upstream pin, use
[model-version-retarget-issue-tracked-enablement](model-version-retarget-issue-tracked-enablement.md).

## Verified Workflow

### Quick Reference

```text
RESOLVE   exact upstream commit SHA; complete recursive tree at that SHA; delta against the current pin
STAGE     new sibling <model>-<sha-prefix> under the active model store; never replace the current tree
PRINCIPAL run as the owning service account; clean checkout at origin/main; explicit cluster placement
VERIFY    each expected path: byte size plus content identity
          LFS object -> local SHA-256 equals upstream LFS object ID
          regular Git file -> local Git blob object ID equals upstream tree object ID
          exclude only root download-cache metadata (for example .cache); report its count separately
REPORT    matched, drifted, missing, extra, irregular entries; ok only when all bad counts are zero
GATE      merge pins and activate a release only after every cluster reports ok
CLEANUP   remove staging checkouts only; keep staged sibling trees and evidence
```

### Suggested Approach

1. **Bind the upstream revision and inspect the delta.**
   Resolve the exact immutable upstream commit SHA and record the observation
   time. Read the complete recursive tree at that SHA with file sizes and object
   identity fields. Follow server pagination until no next page remains; a
   partial listing can pass as complete and produce a false result. Check shard
   name totals when names carry `-of-000NN` counts. Compare the new tree with the
   current pinned revision and report the real delta: weight shards may stay
   unchanged while code, documentation, or evaluation files change. Do not say
   that weights changed when the listing does not show a weight-shard change.

2. **Stage into a revision-suffixed sibling.**
   Create one new destination per target cluster below the active model store,
   named from the logical model and a unique prefix of the upstream revision.
   Keep the current tree, legacy manifests, active release records, routing, and
   running replicas unchanged. Do not point the pin or serving path at the new
   sibling before verification passes. A pin that already names the revision is
   not proof that every cluster has a staged tree at that revision.

3. **Use the owning service principal and a clean checkout.**
   Run staging as the service account that owns the destination model store.
   Start from a clean checkout or detached worktree of that principal's own
   clone at the current default-branch commit. If your personal administrator
   credential is pending or ineligible, do not treat it as a precondition.
   Check whether your access path already permits a login as the required
   service principal (for example, an access-proxy SSH login). A successful
   login plus remote identity and directory-ownership checks proves that you
   can run as that principal. If that login is unavailable, record the block
   and use the owning principal's handoff path; do not stage the tree under
   your own account.
   Submit the staging job with the cluster placement fields explicit (partition,
   account, QoS, or the local equivalent). Keep job identifiers, the submission
   record, scheduler state, exit status, and logs in a durable evidence
   directory outside the model tree. Require terminal job success before
   verification.

4. **Verify every expected file by content identity.**
   Build the expected map from the complete upstream tree at the exact
   revision. For every expected path, confirm that the staged entry is a
   regular file, has the expected byte size, and matches the upstream content
   identity:

   - **Git LFS object:** compute the local file SHA-256 and compare it with the
     upstream LFS object ID (`oid`/`sha256`).
   - **Regular Git file:** compute the Git blob object ID for the local bytes
     and compare it with the upstream tree entry's object ID. For a standard
     SHA-1 repository, hash `blob <byte-size>\0` followed by the file bytes.
   - **Never use path and byte size alone as content proof.** Do not trust a
     download-cache record unless you also confirm that the file has not
     changed since that record was made.
   - Walk the staged tree without following links. Exclude only the known
     root-level download-cache metadata directory (for example `.cache`) and
     report its entry count separately. Treat any other extra path, symlink, or
     special file as an irregular or extra entry unless the staging method
     documents it.

   Report counts of matched, drifted (size or identity mismatch), missing,
   extra, and irregular entries, plus file count and total bytes. Set an overall
   `ok` flag only when drifted, missing, extra, and irregular counts are zero.
   Save the upstream tree snapshot, per-file digest table, and verification
   JSON with the job evidence. If verification fails, stop the pin and release
   gates, keep the current serving path unchanged, and repair or replace only
   the new sibling.

5. **Gate pin changes on every cluster.**
   Keep cookbook pins, paths, context limits, documentation, and manifest
   updates on a reviewable branch while staging and verification run. Merge or
   apply them only after every target cluster reports terminal staging success
   and `ok: true` with zero drifted, missing, extra, and irregular entries. If
   one cluster is still running or failed, report the partial state and keep the
   old pin. Treat release activation — changing the active release record,
   routing, replica count, or serving pointer — as a separate rollout step.

6. **Clean up temporary staging material and preserve evidence.**
   After verification, remove only staging worktrees, staging checkouts, and
   local scratch files. Run removal as the principal that owns those paths.
   Removal of a shared-storage worktree with a populated virtual environment can
   outlast a foreground command timeout; run it in the background, wait for its
   completion, and confirm the path is absent before you report cleanup. Do not
   start a second removal while the first still runs. Keep the staged sibling
   trees, the old trees, and all verification evidence until the rollout is
   complete. Report per model and cluster: revision, destination, job result,
   file count, total bytes, verification counts, excluded metadata count, and
   each unchanged active component.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| 1 | Treated the pending or ineligible personal administrator credential as a blocker for staging on one cluster. | The cluster path required the service-principal identity, and the personal credential was not available. The required service-principal login was already reachable and could run the job as the owning principal. | Test the required service-principal login before you wait on a personal credential. Create the checkout, staging job, and verification as that principal. |
| 2 | Ran shared-storage worktree removal as a foreground command with a 120 s timeout. | The worktree held a populated virtual environment with many files. Removal did not finish in the timeout and continued in the background. | Run removal of a large shared-storage worktree in the background. Confirm the path is absent before reporting cleanup, and do not start a second removal. |

## Results & Parameters

### Configuration

```yaml
upstream_binding:
  revision: "full commit SHA from the upstream API; record observation time"
  listing: "complete recursive tree at that exact revision; follow pagination to the last page"
  delta: "compare with the current pin; report weight and non-weight file changes"
staging:
  destination: "<active-model-store>/<logical-model>-<sha-prefix>"
  sibling_only: true
  preserve:
    - current model tree
    - legacy manifests
    - active release records
    - routing
    - running replicas
  principal: "service account that owns the destination store"
  checkout: "clean checkout or detached worktree of that principal's clone at origin/main"
  placement: "explicit partition, account, QoS, or local equivalent"
  evidence_directory: "durable notes directory outside the model tree"
verification:
  per_file:
    - relative path
    - byte size
    - content identity
  git_lfs_identity: "local SHA-256 equals upstream LFS object ID"
  regular_git_identity: "local Git blob object ID equals upstream tree object ID"
  excluded:
    - "root-level download-cache metadata only (for example .cache); report count separately"
  report_fields:
    - matched
    - drifted
    - missing
    - extra
    - irregular
    - total_files
    - total_bytes
    - ok
promotion_gate:
  merge_pins: "only after every target cluster reports terminal job success and ok: true"
  release_activation: "separate step; not implied by staging verification"
cleanup:
  remove:
    - staging worktrees
    - staging checkouts
    - local scratch files
  keep:
    - staged sibling trees
    - current and old trees
    - verification evidence
```

### Expected Output

- One new verified sibling tree per model per target cluster, with the current
  tree and active serving components unchanged.
- A per-cluster verification report with zero drifted, missing, extra, and
  irregular entries, plus counts and total bytes for every expected file.
- Saved upstream tree snapshots, per-file digest tables, verification JSON, and
  staging job logs in a durable evidence directory.
- A pin branch that stays unmerged until every target cluster passes, and a
  release activation that remains a separate step.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Model-serving platform | Two upstream revisions staged into sibling trees on two clusters and verified by complete file identity | See [notes.md](./model-revision-staging-verification.notes.md). |

## References

- [Hugging Face repository size estimation through the paginated tree API](hf-repo-size-estimation-paginated-tree.md)
- [Slurm shared-storage artifact relocation](slurm-shared-storage-artifact-relocation.md)
- [Model version retarget for issue-tracked enablement](model-version-retarget-issue-tracked-enablement.md)
