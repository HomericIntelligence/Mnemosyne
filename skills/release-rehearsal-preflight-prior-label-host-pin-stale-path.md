---
name: release-rehearsal-preflight-prior-label-host-pin-stale-path
description: "Prepare a release rehearsal so it does not fail on a known setup trap. Use when: (1) a rehearsal names the prior version by an unpublished label and a typed check needs the prior manifest, (2) a re-run in a fresh run directory fails at the first step after the operator slot moved, (3) a host job that has no node pin cannot reach an operator that listens only on its own node, (4) a release step reads an artifact path from a manifest and the artifact was moved by a reclaim to another store, or (5) a non-production rehearsal reaches a step that writes only on the production lane."
category: ci-cd
date: 2026-12-16
version: "1.0.0"
user-invocable: false
tags: [release, rehearsal, prior-release, run-directory, node-pin, stale-path, manifest, warn-and-follow]
---

# Release Rehearsal Preflight: Prior Label, Run Directory, Host Pin, Stale Path

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-16 |
| **Objective** | Remove four setup traps before a release rehearsal step runs. |
| **Outcome** | Operational. Each trap has a cheap read-only check and a fix that keeps the numbered steps unchanged. |

## When to Use

- The rehearsal prior version is a label that was never published.
- A rehearsal restarts in a run directory that an earlier run used, or the operator slot moved after the run directory was made.
- A host job runs on a node that is not the node where the operator listens.
- A manifest lists an artifact path, and the artifact may have moved to another store.
- A rehearsal runs in a non-production lane, and a step writes only on the production lane.

## Verified Workflow

### Quick Reference

| Trap | Check before the step | Fix |
| --- | --- | --- |
| Unpublished prior label | Does a published release asset hold the prior manifest? | Use the latest published tag as prior. |
| Old run directory | Did the operator slot move since this directory was made? | Make a new run directory. Do not patch the old one. |
| Host job without node pin | Is the operator reachable only from its own node? | Pin the host job to that node. |
| Stale carried path | Does the file exist in every accepted store? | Warn and follow the file. Do not stop the service start. |
| Production-only step in a rehearsal lane | Does the step name the production lane as its only writer? | Stop the run at that step. Do not force it. |

### Suggested Approach

1. Choose the prior version from published release assets. A typed prior-release check reads a prior manifest from a published asset. A draft or an unpublished label has no such asset, so the check fails. The latest published tag is the correct prior.
2. Treat a run directory as bound to the operator slot at its creation. After the slot moves, the first step of a re-run in the same directory fails. Create a new run directory (and a new candidate if the candidate is also bound) instead of editing recorded state.
3. When the operator listens only on its own node, place the host job there with an explicit node pin. A job without a pin can land on a node that cannot reach the operator. Check reachability from the placed node before you blame the operator.
4. Before a release step uses a path from a manifest, test the path in every accepted store. A reclaim can move an artifact to another store and leave the manifest path stale. If the artifact exists in another accepted store, log a warning and use the file at its real location. A stale path must not stop a service generation that already runs or is starting; record the path and the real location for traceability.
5. A step that writes only on the production lane fails by design in a non-production lane (lane mismatch). Stop the run at the first such step. Do not force it and do not edit the lane to pass it. Record the skipped step and the reason. If a fresh run directory cannot pass its first step, run each lane-specific step alone with an explicit single-step selector. For the hot path, the acceptance test is a second hot generation swap on the same gateway allocation, with the allocation never cancelled.
6. If a check is not available, continue the independent steps and record the missing evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Unpublished label as prior | Named a prior label that had no published release. | The typed check found no prior manifest asset. | Use the latest published tag. |
| Re-run in the old run directory | Re-ran after the operator slot moved. | The first step failed on the stale slot binding. | Make a new run directory. |
| Host job with no pin | Submitted the host job without a node. | It landed on a node that could not reach the operator. | Pin it to the operator node. |
| Force a production-only step | Ran a production-only step in a rehearsal lane. | The lane check refused the write by design. | Stop at the first such step and record it. |
| Stop on a stale manifest path | Treated a missing manifest path as fatal. | The artifact existed in another accepted store after a reclaim. | Warn and follow the file. |

## Results & Parameters

```yaml
prior_version: latest published tag (asset holds the prior manifest)
run_directory: new when the operator slot moved
host_job: node pin = operator node
artifact_lookup: all accepted stores; missing path warns, real location is used
```

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A scheduler-managed model-serving deployment | Release rehearsals, 2026-12 | Each trap stopped one rehearsal run. The fixes above let the next run pass its steps. |

## References

- [release-context-change-prior-client-before-cutover](release-context-change-prior-client-before-cutover.md): a related release-step ordering trap.
- [rehearsal-shares-production-state-store-identity](rehearsal-shares-production-state-store-identity.md): a rehearsal that shares a state store.
