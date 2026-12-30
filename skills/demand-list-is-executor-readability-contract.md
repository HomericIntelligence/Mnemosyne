---
name: demand-list-is-executor-readability-contract
description: "Render a launch record's demand list as a readability contract on the identity that executes it: demand only the paths the artifact resolves, verify every demanded path under the executing identity, and re-point the record when content moves. Use when: (1) a record rendered by a privileged identity fails under an ordinary identity with a missing-file or permission error, (2) a demand list such as container mounts is built from an inventory of approved roots rather than from resolved usage, (3) an artifact was relocated and the launch still fails at the old recorded path, (4) you must choose between widening a closed root and shrinking the demand, (5) an explicit destination mount source must keep its parent approved root mounted, (6) a host-only image or archive path must add no container mount, or (7) an opt-in approved root must stay gated while emitted roots are filtered."
category: architecture
date: 2026-12-30
version: "1.1.0"
user-invocable: false
tags:
  - launch-records
  - cross-identity
  - posix-permissions
  - mounts
  - path-resolution
  - shared-storage
  - demand-list
---

# A Demand List Is a Readability Contract on the Executor

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep a launch record's demands satisfiable by the identity that executes them, and pick the correct fix class when they are not. |
| **Outcome** | Successful in the source. A cross-identity launch failure was traced end to end: the record demanded roots the executor could not traverse, the demand list was built from an inventory of roots rather than from artifact usage, and one manual relocation left the record pointing at the old root. A follow-up implementation filtered emitted container mounts by resolved artifact paths and explicit destination sources, kept approval checks and artifact-less callers unchanged, and passed focused tests and CI. See the [notes](demand-list-is-executor-readability-contract.notes.md). |

## When to Use

- A component running under one identity renders a launch record, step spec, or manifest with absolute paths that a different identity consumes, for example a node donated to a shared pool or a containerized engine started by an ordinary user.
- A launch fails with a missing-file or permission error on a path that the rendering identity can see and read.
- A record's demand list, such as container mounts, staged roots, or recorded artifact paths, is built from an inventory of approved roots rather than from the paths the artifact resolves.
- An artifact was moved to an executor-readable store, and the launch still fails at the old path.
- You must choose between widening a closed root and shrinking the demand.
- A resolved launch path or explicit destination mount source must keep its parent approved root mounted.
- A host-only path, such as a serving image or archive read by the scheduler or a preflight probe, must not add a container mount.
- An opt-in approved root must remain gated by its opt-in flag while the rendered demand list is filtered.

This entry covers demands that cross an identity boundary. A baked path in one rendered artifact that a later phase of the same system moves, such as an upgrade pruning a version root, is covered by [rendered-artifact-paths-bind-at-runtime](rendered-artifact-paths-bind-at-runtime.md): bind such paths at run time.

## Verified Workflow

### Quick Reference

```text
For every path the record demands:
  1. Name the identity that wrote it and the identity that resolves it.
  2. Walk the path under the resolving identity. The first ancestor that
     identity cannot traverse is the failure, whatever error text the
     consumer printed.
  3. Build candidates from resolved artifact paths and expanded
     destination-mount sources. A host-only input adds no container mount.
  4. Keep approval validation on the full approved root set with its
     existing opt-in flags. Filter only emitted approved roots.
  5. A demand with no user is a demand you can drop. Omit the filter for a
     caller with no artifact; it keeps the full approved root set.
  6. After any move: read the resolver. A recorded path returned verbatim
     did not move with the file. Re-point the record or bind at run time.
```

### Suggested Approach

1. **Triage under the executor, not the renderer.** A consumer error conflates "missing" and "unreachable": when any ancestor of a path is not traversable for the resolving identity, the lookup fails before the leaf is consulted, and the printed error may name the leaf. A missing-file error from the executor does not prove that the artifact is absent or corrupt. Walk the chain under the resolving identity. For each ancestor, name the access class (owner, group, other) that supplies the needed bit, and confirm the executor holds that class. The design-time form of this walk is [per-user-writable-path-under-closed-root](per-user-writable-path-under-closed-root.md).

2. **A demand is a readability requirement.** Every path the record demands must be readable by the executor. A list built from an inventory of approved roots demands every root, including roots the artifact never reads, and turns each closed root into a launch requirement for every consumer.

3. **Render demand from resolved usage.** Each emitted approved root should correspond to a resolved artifact path the launch actually uses: weights, tokenizer, an explicit destination-mount source, or another artifact path that a container process opens. Keep the approval inventory as the definition of what may be referenced. Filter only the emitted demand list. Filtering demand does not change what is approved, and it does not weaken the check that a resolved path is approved.

4. **Keep permission validation and emission separate.** Compute the approved root set exactly as before, including an opt-in root only when its flag is true. Validate every explicit destination source against that same set. Do not use the filter to widen approval: an explicit source under an opt-in root still fails without the flag. After validation, emit only approved roots that contain a candidate path.

5. **Include destination sources and exclude host-only inputs.** Expand variables in destination-mount sources before containment checks, and add those sources to the candidate set so an explicit file mount also keeps its parent root mounted. Leave the destination mounts themselves unconditional. Do not treat a path as a container read when only the scheduler, host preflight, host-side sidecar, or in-image probe uses it. A serving image loaded by the scheduler and read as image content is not a host container-mount trigger.

6. **Keep non-artifact mounts and defaults unchanged.** Filter only approved roots. Keep the control environment, optional cache-seed, temporary work root, and explicit destination mounts as before. Make the path filter opt-in in the builder: omitted paths keep every approved root for artifact-less callers such as a gateway; present paths, including an empty sequence, filter emitted roots from candidates plus destination sources. Separate directory creation from mount emission: a directory may stay created unconditionally while a launch mounts it only when used.

7. **Preserve shared helpers and old-generation compatibility.** Keep the contract of existing boolean helpers used by other callers, such as bind-approval decisions, and build them on the same candidate path extraction only when their behavior stays exact. New renders and step specs can carry the shorter mount list; running jobs keep their existing argv, and an older step wrapper treats the spec mount list as opaque and appends only its local mount. Update exact mount assertions in existing tests, not only new tests.

8. **Do not move the boundary.** Adding the executor to the service group grants more than read access and does not scale to the next executor. Widening the closed root's mode changes a trust boundary. Both trade one local failure for a standing exposure. Shrink the demand, or move the content.

9. **Classify the fix for a stale recorded path.** If the resolver returns the recorded path verbatim, moving the artifact left the record demanding the old location. Re-point the record, or change resolution to a name-and-digest lookup across store roots. Read the resolver's precedence, such as recorded path, selection pointer, catalog pin, and default, before you declare a relocation complete. For the run-time binding rule that prevents this class of failure, see [rendered-artifact-paths-bind-at-runtime](rendered-artifact-paths-bind-at-runtime.md). If the pool has no protected replica, moving rather than copying the only copy breaks new launches until the record is re-pointed.

10. **If the content must stay closed and the executor needs it, project it.** A reader-visible projection of approved content, such as a public hardlink farm, exposes the data without opening the source root: [sealed-artifact-public-hardlink-projection](sealed-artifact-public-hardlink-projection.md).

### Failure Shapes to Recognize

- The operator can see the file; the executor reports missing-file. The team re-stages the artifact into the same unreadable root, and the failure repeats.
- The launch fails on a root the artifact never reads, because the spec demanded every approved root unconditionally.
- The operator moves the artifact to a readable store; the launch still fails at the old path because the resolver returns the recorded path verbatim.
- The fix adds the executor to the service group or opens the root mode; the next executor meets the same wall.
- A demand filter applied to every caller breaks a caller that has no artifact and needs the full root set.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Widen group membership | Proposed adding the executor to the service group so it could traverse the root | It grants more than read access and does not scale to the next executor | Shrink the demand or move the content; do not move the boundary |
| Move the file only | Relocated the artifact to an executor-readable store without touching the record | The resolver returned the recorded path verbatim; the launch still demanded the old path | Every move needs a matching record re-point, or run-time binding |

## Results & Parameters

### Configuration

```yaml
recorded_path_review:
  writing_identity: <the service or admin identity>
  resolving_identity: <the donor, container, or service-account identity>
  demand_source: resolved-usage | root-inventory   # prefer resolved-usage
  resolver_form: verbatim-recorded-path | name-and-digest lookup
  re_point_on_move: required when resolver_form is verbatim
  filter_scope: opt-in per caller; artifact-less callers keep the full set
```

### Expected Output

- Every demanded path resolves under the resolving identity, or the demand is dropped.
- The demand list contains only roots that a resolved artifact path uses.
- The approval inventory and its validation behavior are unchanged.
- Every relocation has a matching record re-point, verified by re-rendering the record, not by moving the file.
- A caller with no artifact keeps the full root set.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal cluster-serving repository | Cross-identity node launch, Dec 2026 | Traced a donated launch failure end to end: the root mode bits and the executor group list came from a node listing, and the resolver's verbatim path return and the unconditional demand builder came from code reads. A follow-up implementation filtered emitted container mounts by resolved artifact paths and expanded destination sources, kept approval checks and artifact-less defaults unchanged, and passed focused tests and CI. The specific cause of the consumer's missing-file error, traversal denial versus the moved file, was not isolated; the rules above do not depend on that attribution. See [notes](demand-list-is-executor-readability-contract.notes.md). |

## References

- [rendered-artifact-paths-bind-at-runtime](rendered-artifact-paths-bind-at-runtime.md) — the run-time binding rule for a path that a later phase moves.
- [per-user-writable-path-under-closed-root](per-user-writable-path-under-closed-root.md) — the design-time ancestor walk for a user-reachable path.
- [sealed-artifact-public-hardlink-projection](sealed-artifact-public-hardlink-projection.md) — expose closed content through a reader-visible tree.
- [slurm-shared-storage-artifact-relocation](slurm-shared-storage-artifact-relocation.md) — relocation mechanics across shared storage.
- [release-rehearsal-preflight-prior-label-host-pin-stale-path](release-rehearsal-preflight-prior-label-host-pin-stale-path.md) — a stale recorded path after an artifact moved to another store.
- [POSIX access control: permission bits and the sticky bit](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap04.html)