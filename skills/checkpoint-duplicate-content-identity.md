---
name: checkpoint-duplicate-content-identity
description: "Verify that a local model or checkpoint directory duplicates a canonical stored copy by content identity, not by shard names or byte sizes. Use when: (1) a cleanup counts local checkpoints that may duplicate a hosted or shared model store, (2) candidate directories have identical weight-shard filenames and byte sizes, (3) a manifest source-path field names a local directory, or (4) a canonical copy or its manifest is unreadable."
category: tooling
date: 2026-12-23
version: "1.0.0"
verification: verified-local
user-invocable: false
tags: [shared-storage, cleanup, model-weights, checkpoint, content-digest, manifest, download-cache, duplicate-detection]
---

# Checkpoint Duplicate Content Identity

## Overview

| Field | Value |
| ------- | ------------- |
| **Date** | 2026-12-23 |
| **Objective** | Decide whether a local model or checkpoint directory is a confirmed content duplicate of a canonical stored copy before counting it as reclaimable space. |
| **Outcome** | Operational. A layout-only comparison produced false duplicate candidates because distinct training steps share weight-shard names and byte sizes. Sealed manifest digests and download-cache content hashes separated confirmed duplicates from derivatives, metadata stubs, and unverified copies. |

## When to Use

- A cleanup counts or removes local model or checkpoint directories because a hosted or shared store has a canonical copy.
- Candidate directories have the same weight-shard filenames and byte sizes as a canonical model directory.
- A manifest names a local source path in a provenance field, and you must decide whether that path is still live.
- You need to classify copies as confirmed duplicate, layout-only match, derivative, metadata stub, or unverified.

Do not use this skill to prove behavior equivalence when configuration or runtime fields differ. Use
[layered-artifact-removal-verify-fallback-content](layered-artifact-removal-verify-fallback-content.md).
For retention rules, live pointers, open files, and parent-directory delete authority, use
[shared-storage-cleanup-candidate-triage](shared-storage-cleanup-candidate-triage.md).

## Verified Workflow

### Quick Reference

```text
build canonical manifest map -> check canonical completeness
-> compare candidate content proof, not shard names and byte sizes
-> exclude layout-only matches, metadata stubs, and unreadable copies
-> check live consumers and parent delete authority before removal
```

### Suggested Approach

1. **Separate layout from content.** Build a layout fingerprint from sorted relative weight
   filenames and byte sizes. Treat it as export shape only. Distinct training steps, fine-tuned
   derivatives, and differently trained models with the same architecture, quantization, and
   export tool can have identical shard names, shard counts, and byte sizes. Never call a layout
   match a confirmed duplicate.

2. **Prove the canonical copy is complete.** Read the sealed manifest and record its per-file
   paths, sizes, SHA-256 values, total size, and checkpoint identity. Require every recorded file
   to exist with the recorded size. A canonical directory that is unreadable or missing an entry
   is unverified, not absent.

3. **Prove the candidate content.** Accept a confirmed duplicate only when every weight file
   matches the canonical content:
   - Match per-file content hashes from a local download-cache tree or object metadata against
     the canonical manifest by relative path and digest.
   - Verify that the cached hash is still valid for the file on disk. Compare the file
     modification time with the recorded download metadata time; if the file changed after that
     record, recompute the file hash.
   - If no metadata exists and a file or shard is practical to hash, compute its SHA-256 and
     compare it with the manifest value.
   - Treat a subset of matching files, a matching file list without digests, or a matching
     index mapping as unverified. They do not prove every weight tensor is equal.

4. **Classify non-artifact candidates separately.** Marker-only directories that state that
   payloads are in an archive, and tiny state files such as random-number or scheduler state, are
   not local weight copies. Report them in a separate count and exclude them from reclaimable
   checkpoint totals. A directory with the same layout but different weight hashes or behavior
   fields is a derivative, not a duplicate.

5. **Check live use and delete authority before removal.** A source-path field in a manifest
   records provenance only; it is not a runtime selector by itself. Search active deployment
   configuration, the repository, runtime records, and open file descriptors for consumers. Then
   apply [shared-storage-cleanup-candidate-triage](shared-storage-cleanup-candidate-triage.md).
   Removing the top-level entry requires write and execute permission on its parent directory,
   even when the target directory is group-writable.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| 1 | Counted directories as duplicates when weight-shard filenames and byte sizes matched. | Successive training steps and derivatives from one architecture shared every shard name and byte size, but their weight values differed. | Layout equivalence is not content equality. Require per-file content digests or a manifest match. |
| 2 | Treated a matching index file and file sizes as enough to confirm a derivative duplicate. | Config and weight hashes differed between the candidate and the canonical model. | A matching index or shard manifest proves shape, not values. Compare the weight hashes and behavior fields. |
| 3 | Included marker-only checkpoint directories and tiny state-only `.pt`/`.pth` files in the checkpoint count. | These directories contain no local model weights; they are archive stubs or training state fragments. | Inspect payload presence before counting. Report stubs and state fragments separately. |
| 4 | Treated an unreadable canonical model directory as absent. | Without the canonical manifest and weight files, the candidate could not be verified as equal or different. | An inaccessible canonical copy is unverified. Stop the duplicate claim and request owner verification. |
| 5 | Assumed a manifest `source_repo` path was a live consumer. | The field recorded the origin of the sealed copy; active configuration and open files did not select that path. | Provenance is not a live pointer. Still check runtime records and processes, but do not count provenance alone as a dependency. |

## Results & Parameters

### Configuration

```yaml
duplicate_verdict:
  canonical_manifest:
    readable: true
    every_recorded_file_present: true
    sizes_match: true
  candidate_evidence:
    - all_weight_file_hashes_match_manifest_or_download_cache
    - or_actual_file_sha256_matches_manifest
  cache_freshness:
    rule: "file mtime must not be newer than the download metadata record; otherwise rehash"
  not_duplicate_proof:
    - matching_relative_weight_names_and_sizes
    - matching_code_config_or_index_only
    - provenance_source_path_field_alone
  excluded_from_weight_count:
    - marker_only_archive_stubs
    - state_only_rng_or_scheduler_files
  deletion_gate:
    - no_live_consumer
    - parent_directory_write_and_execute_permission
```

### Expected Output

- A count of confirmed content duplicates, layout-only matches, derivatives, metadata stubs, and
  unverified copies.
- Canonical manifest completeness and readability evidence for each model.
- Target paths that pass content identity, live-use, and delete-authority checks.
- Explicit separation of unverified copies when a canonical directory is unreadable.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared model-store cleanup | Read-only duplicate census and staged removal | Sealed manifest hashes and download-cache hashes separated confirmed duplicates from same-layout training steps. See [notes](checkpoint-duplicate-content-identity.notes.md). |

## References

- [layered-artifact-removal-verify-fallback-content](layered-artifact-removal-verify-fallback-content.md)
- [shared-storage-cleanup-candidate-triage](shared-storage-cleanup-candidate-triage.md)
- [rm-permission-denied-owner-readonly-repair](rm-permission-denied-owner-readonly-repair.md)
- [hf-repo-size-estimation-paginated-tree](hf-repo-size-estimation-paginated-tree.md)
