# Model Revision Staging Verification — Notes

Privacy-safe supporting evidence for the main entry. Project, model, vendor,
cluster, account, host, path, job, and issue identifiers are generalized.

## Source context

A model-serving platform needed to update two logical models on two serving
clusters to the latest upstream repository revisions. One upstream revision
changed one Python file only. The other revision changed its README and added
one evaluation result file. Neither revision changed a weight shard. The
current model trees, legacy manifests, active release records, and running
replicas stayed unchanged.

## Staging and verification evidence

- Each model was staged into a new revision-suffixed sibling directory under the
  active model store on each cluster. Two clusters and two models produced four
  verified sibling trees.
- Staging ran as the service principal that owns the model store, from a clean
  detached worktree at the current default-branch commit. The scheduler
  placement fields were explicit for each cluster.
- The staging checkout, submission record, job logs, upstream tree snapshots,
  per-file digest tables, and verification JSON stayed in a durable evidence
  directory outside the model tree.
- Verification compared every expected path, byte size, and content identity
  with the complete upstream tree at the exact revision. It used SHA-256
  against the upstream LFS object ID for Git LFS files and the Git blob object
  ID for regular Git files. It excluded only root-level download-cache metadata
  and reported its entry count separately.
- On one cluster, the two models matched 112/112 and 119/119 expected files;
  both had 0 drifted, 0 missing, 0 extra, and no irregular entries. Each tree
  held about 1.561 TB. Root metadata entries excluded were 227 and 241. The
  second cluster verified both revisions with 0 drift, 0 missing, and 0 extra.
  Both verification reports returned `ok: true`.
- Cookbook pin, path, context-limit, and documentation updates stayed on an
  unmerged branch while staging and verification ran. No release record, route,
  replica count, or serving pointer changed during staging.

## Cleanup evidence

- Staging worktrees on both clusters, the local preparation worktree, and local
  temporary files were removed after verification. The four staged sibling
  trees and the evidence directories stayed in place.
- Removal of one shared-storage worktree with a populated virtual environment
  took longer than a 120 s foreground timeout. It continued in the background
  and completed; the path was then confirmed absent. A second removal was not
  started while the first still ran.

## Limits

- This verification proves that each staged tree matches the upstream tree at
  the pinned revision. It does not prove model quality, engine compatibility,
  runtime behavior, or serving readiness.
- Pin merge and release activation remained separate steps. The staged sibling
  trees and evidence stayed in place for the rollout.
