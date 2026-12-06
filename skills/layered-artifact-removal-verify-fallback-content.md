---
name: layered-artifact-removal-verify-fallback-content
description: "Remove a checked-in artifact that a layered resolver can also supply only after proving the next layer holds byte-equal content. Use when a repository copy is declared redundant because a shared, generated, cached, or packaged root is canonical."
category: architecture
date: 2026-12-01
version: "1.0.0"
user-invocable: false
tags:
  - artifact-removal
  - resolution-order
  - fallback-content
  - content-migration
  - consumer-sweep
---

# Layered Artifact Removal

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-01 |
| **Objective** | Delete a preferred-layer artifact without changing the content that production resolves. |
| **Outcome** | Operational. The fallback layer serves verified byte-equal content, and no consumer still loads the removed path. |

## When to Use

Use this skill when one of these conditions applies:

- A resolver checks a checkout path first, then a shared, generated, cached, or packaged root.
- A plan says "remove the static copy; the dynamic store is canonical."
- A checked-in file has a counterpart in an administrative or generated store.
- A cleanup would make the second resolution layer authoritative.

Do not use it for an artifact that no resolver reads, or for content that has no second layer. A plain deletion of an unreferenced file is a different task.

## Verified Workflow

### Quick Reference

Deleting the preferred layer is a content migration, not a cleanup. Prove that the next layer holds byte-equal content before you delete anything.

```text
map resolution order -> compare identity and digest -> publish if stale
-> sweep non-default consumers -> delete -> resolve and re-hash
```

### Map the resolution order

Read the production resolver. Record each layer, its precedence, and how the process selects it. Include layers selected by deployment context, installation mode, or environment. Do not infer the order from a comment or from the presence of a directory.

Identify two artifacts:

- the effective artifact before deletion, which is the first match;
- the effective artifact after deletion, which is the next match.

If no next match exists, the name becomes unavailable. Continue only when every consumer tolerates absence or the absence is the requested outcome.

### Compare content, not existence

A copy in the next layer is not proof of equality. Compare these items between the copy to delete and the next-layer copy:

- identity fields, such as record identifiers, source revisions, schema versions, and declared digests;
- a digest of the complete file or tree;
- fields that change behavior, such as profiles, limits, paths, and parameters;
- file size and mode bits.

A manifest match alone is insufficient when other fields drive runtime behavior. Record the comparison result before you change anything.

### Publish before you delete

If the next layer is stale, partial, or absent, publish a replacement first:

1. Build it from the exact content that the preferred layer serves now.
2. Publish atomically, with an exclusive create or a replace of a temporary file.
3. Keep the read-only modes of the store, and restore the parent directory mode.
4. Re-read the published artifact and compare its digest with the source.

Make the order publish, verify, then delete. Do not delete first and plan to repair later; the interval changes production content.

If a layer is inaccessible, it is unverified, not absent. Stop the deletion of that artifact and report the layer that you could not read.

### Sweep consumers the default gate does not run

A green required check does not prove that every consumer ran. Search the repository for:

- the artifact name and its absolute path;
- direct-path loaders that bypass the resolver;
- optional, nightly, or release-only test tiers;
- menu, allowlist, and default constants;
- code comments, documentation, and generated catalogs.

Record each hit and decide whether it loads, names, or only records the artifact. Fix direct loaders before deletion.

### Verify after deletion

For each affected name, call the production resolver again and record the returned layer. Re-hash the resolved artifact and compare it with the pre-deletion digest. Then check that no remaining consumer opens the removed path. A passing resolver call plus equal digests is the completion evidence; a merged change is not.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Treated a next-layer copy as a duplicate because it had the same name. | The next-layer copy carried older content, so deleting the preferred copy silently changed production behavior. | Existence is not equality. Compare identity fields and a whole-file digest. |
| 2 | Relied on the required pull-request checks. | A nightly-only tier loaded the removed file by direct path and failed after merge. | Sweep tiers that the default gate does not execute, plus direct loaders and constants. |
| 3 | Deleted the preferred copy and scheduled the fallback publication as a follow-up. | Content changed between merge and repair, and a second repair change was necessary. | Publish and verify the fallback before the deletion. |
| 4 | Treated an unmounted or unreadable layer as an absent layer. | The deletion would have moved authority to unknown content. | An inaccessible layer is unverified. Stop and report it. |
| 5 | Compared only a manifest or version field. | Behavior-affecting fields differed even though the identifier matched. | Compare the full content digest and every field that drives behavior. |

## Results & Parameters

### Pre-deletion record

Keep one row for each artifact that you will remove:

```yaml
artifact: <repository-relative path>
effective_before: <resolved layer and path role>
effective_after: <resolved layer and path role>
identity:
  record_id: <value>
  source_revision: <value>
  schema_version: <value>
digest_sha256: <whole-file digest>
size_bytes: <value>
mode: <value>
fallback_digest_equal: true
fallback_published: false
```

### Post-deletion checks

```text
resolve(<name>, production resolver) -> <next-layer path>
sha256(<resolved path>) == <recorded digest>
search(<name>) -> only historical records, comments, or policy entries remain
```

### Expected output

- The production resolver returns the next layer for every affected name.
- Each resolved digest equals the digest recorded before deletion.
- No test tier or helper opens the removed path.
- Policy entries that make a future dynamic artifact admissible remain in place.

### Completion criteria

The change is complete when the resolver output, digest equality, consumer sweep, and any repair are recorded together. If a consumer sweep or layer check was unavailable, report that evidence gap instead of claiming a verified removal.

## References

- [Tolerant readers for cross-version records](tolerant-reader-cross-version-records.md)
- [Single source for fallback values](shared-default-fallback-single-source.md)
