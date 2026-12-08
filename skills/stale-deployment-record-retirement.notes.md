# Stale Deployment Record Retirement — Notes

Privacy-safe evidence for [stale-deployment-record-retirement.md](./stale-deployment-record-retirement.md).
No project, path, or host identifiers. Only mechanics and decision steps.

## Case evidence

- A rename landed on the repo side (canonical spelling). The shared,
  installer-managed tree kept a policy record, a recipe record, a
  registration record, and pool records for the retired spelling.
- A stale recipe record pointed at a missing weights tree and pinned the
  wrong topology (single-node, single-replica shape).
- The stale pool record held a stale replica count and load hold with zero
  live replicas, so the pool read as floor-breached or absent.
- Authority: the repo carried the rename. The tree did not refresh by
  itself. The stale records' only fix was a verified removal by hand, not a
  re-register under the retired spelling.

## Decision points and their evidence

- Equivalence was verified across the records before any removal: the same
  source revision, the same source manifest, the same bounds shape and slot
  cost between the stale and canonical records. The canonical pool carried
  the serving identity.
- Historical logs, audits, ledgers, and snapshot files referenced the retired
  spelling as history and were left untouched.
- The backup was copied to a scratch location outside the tree before any
  removal, with the backup path recorded in the report.
- The canonical record and pool were not edited, removed, or duplicated in
  the process.
- The release process owned any tree refresh; the hand-edit was a removal,
  not a re-seed.

## Limits

- One observed retirement. The removal branches are rules, not reproduced
  failures; no failed removal was exercised in the session.
- No live rerun of a stale pool after retirement; the status read after the
  removal was the check.
- The removal was authorized explicitly by the owner of the tree. Without
  that explicit instruction, the removal should stop and report.
