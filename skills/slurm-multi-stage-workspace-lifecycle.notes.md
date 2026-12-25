# Slurm Multi-Stage Workspace Lifecycle — Supporting Notes

These notes hold privacy-safe evidence for the main entry. They do not add rules.

## Observed case

A command driver created one persistent workspace under a shared administrative
root for a build that ran as several scheduler stages on different nodes. The
workspace held a repository clone, caches, logs, stage receipts, and staged
artifacts. Completed and abandoned workspaces accumulated under the shared
administrative root.

The first replacement used the driver host local temporary directory. A review
found that the base, probe, and publish stages run on other nodes and cannot see
that path. Same-host tests with stubbed stage submission passed because the stub
and the driver shared one filesystem.

The selected design puts the driver workspace on a shared temporary location
outside the administrative root and the published store. Stage-only scratch
stays in each stage job's node-local temporary directory. The driver removes its
workspace in a `finally` path after success or failure. Before removal, it reads
a bounded tail of the stage logs, prioritizes the failing stage log, and includes
the text in the error. A guard refuses workspace paths inside the administrative
root or the published store, including a default temporary path that points
there.

## Evidence limits

- Focused local tests passed for temporary-root placement, administrative-root
  refusal, cleanup on success and failure, bounded log tails, and non-stage
  failure notes.
- A live multi-node scheduler run was not performed for the final shared-handoff
  selection. Cross-node visibility remains review-derived in this capture.
- The design does not prove that all nodes see a given path from device metadata.
  Confirm visibility from an execution node or use a deployment-declared shared
  mount.
