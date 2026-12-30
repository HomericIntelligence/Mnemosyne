---
name: multi-artifact-checkpoint-failure-safety
description: "Preserve valid checkpoint generations that combine a JSON manifest with referenced sidecars across uncertain reads, failed commits, failed deletes, and byte changes. Use when periodic or timeout snapshots replace an earlier generation or cleanup removes sidecars and orphans."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - checkpoint
  - sidecar
  - generation
  - failure-path
  - atomic-write
  - exact-bytes
  - cleanup
---

# Preserve Multi-Artifact Checkpoint Generations

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep the last valid checkpoint generation intact when a read is uncertain, a capture or write fails, payload bytes are not UTF-8, or deletion fails. |
| **Outcome** | Operational pattern verified by focused failure-path and real-process tests. |

A multi-artifact checkpoint has an index or manifest plus payload sidecars that
the manifest references. The manifest is the generation pointer. A valid
generation requires the manifest and its referenced sidecar to agree on name,
byte count, and digest. Failure handling must preserve that pair before it
optimizes cleanup.

## When to Use

- A checkpoint combines a JSON manifest with sidecar files, blobs, or diffs.
- Periodic, dispatch, or timeout snapshots replace an earlier valid generation.
- Resume, discard, or timeout cleanup reads and unlinks the manifest and then
  removes referenced sidecars and untracked orphan files.
- Captured payloads can contain arbitrary bytes that are not valid UTF-8.
- Tests mock the payload capture helper or the secure write helper, so a bad
  argument sequence or unsupported payload type can stay hidden.

## Verified Workflow

### Quick Reference

```text
Read:    missing or malformed -> no usable record
         valid                 -> use the generation
         other read OSError    -> uncertain; stop and keep manifest + sidecars

Replace: write new sidecar -> write new manifest (commit point) -> verify
         success -> remove old sidecar and orphans
         failure -> remove only the new sidecar; keep the prior generation

Discard: unlink manifest (commit point) -> remove sidecar and orphans
         unlink failure -> stop before sidecar or orphan cleanup
```

### Suggested Approach

1. **Make the manifest the generation commit point.** Write a new sidecar
   durably before the manifest that references it. Write the manifest last with
   an atomic replacement. On discard, unlink the manifest before its sidecars.
   Readers then see the old generation or the new generation, not a mixture.
2. **Classify a manifest read into three outcomes.** Missing file, malformed
   content, and unsupported schema mean that no usable record exists. Any other
   `OSError` means the read state is uncertain. Do not collapse that error into
   "no record". Stop replacement and cleanup when the read is uncertain. A
   resume-context reader can return an empty advisory result, but a writer must
   not replace or delete files that it could not inspect.
3. **Persist exact payload bytes.** Capture output can contain invalid UTF-8.
   Do not decode it with `surrogateescape` and then pass the string to a strict
   UTF-8 text writer. Use a byte-capable secure writer, or an explicit
   reversible encoding that the reader decodes. Keep the original byte count
   and digest. Verify a sidecar with a read bounded to the maximum size plus
   one byte, then compare both byte count and digest.
4. **Validate capture through a real producer.** A direct process argument
   sequence must start with the executable. A mocked bounded-capture helper
   accepts any tuple and returns synthetic text, so it cannot prove that the
   operating system starts the intended program. Add one real-process test
   with a temporary repository and a change that contains a non-UTF-8 byte.
   Assert that capture succeeds and that the sidecar contains the exact bytes.
5. **Preserve the previous generation on capture and write failure.** A failed
   capture or new-sidecar write keeps a valid previous generation unchanged.
   A failed manifest write removes only the new, now unreferenced sidecar. The
   atomic manifest writer leaves the previous manifest in place. Run old
   sidecar and orphan cleanup only after the new manifest is committed.
6. **Stop destructive cleanup at the first failure.** If manifest unlinking
   raises an error, return before removing the referenced sidecar or generated
   orphans. An unlink failure can leave a manifest that still references the
   sidecar. Keep the accepted bounds, read limits, and process timeouts when
   you repair ordering.
7. **Test each failure boundary with real files.** Inject an `OSError` on the
   manifest read during a failed capture, on the sidecar write, on the manifest
   write, and on the manifest unlink during discard. Assert exact bytes and
   existence for the manifest, referenced sidecar, and orphan. Keep positive
   tests for real non-UTF-8 payload bytes, owner-only mode, and bounded reads.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | -------------- |
| Collapse every manifest read error to absent | Caught all `OSError` values and returned "no record" | A transient read error hid the valid generation, so a later capture failure replaced the manifest and deleted its sidecar | Distinguish missing or malformed content from uncertain read state; stop mutation on uncertain reads |
| Decode captured output and use a text writer | Decoded raw bytes with `surrogateescape` and passed the string to a strict UTF-8 writer | Encoding raised `UnicodeEncodeError`, and the checkpoint degraded to patch-free JSON | Persist exact bytes through a byte-capable secure writer and test a real non-UTF-8 payload |
| Omit the executable from a direct argument tuple | Mocked the bounded-capture helper and passed only the subcommand | Tests passed while the process API started another utility, so real capture failed with no patch | Include the executable as the first element and keep a real-process regression |
| Log a manifest unlink failure and continue cleanup | Caught the error, logged it, and still removed the referenced sidecar and orphans | The manifest remained on disk while its referenced payload was lost | Return immediately on unlink failure and preserve every sidecar until deletion succeeds |
| Remove old sidecars before manifest commit | Treated new payload creation as the generation commit | A failed manifest write could leave the active manifest pointing to deleted payloads | Commit the manifest last, remove only the new sidecar on failure, and clean old files only after success |

## Results & Parameters

### Configuration

```yaml
checkpoint_generation:
  manifest_commit_order: last_on_replace_first_on_discard
  uncertain_read_action: preserve
  payload_storage: exact_bytes
  digest: sha256
  bounded_read_bytes: max_payload_bytes + 1
  removal_on_failed_commit: new_sidecar_only
  unlink_failure_action: stop_cleanup
  file_mode: "0600"
```

### Expected Output

- A transient manifest read error leaves the prior manifest and sidecar
  unchanged.
- A failed capture or write leaves the prior valid generation usable.
- A real non-UTF-8 capture produces a sidecar with identical bytes, byte count,
  digest, and owner-only permissions.
- A failed manifest unlink leaves the manifest, referenced sidecar, and
  generated orphans in place.
- Bounded sidecar reads and operation timeout behavior remain unchanged.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An automation checkpoint implementation | Manifest-plus-sidecar persistence with periodic and timeout snapshots | Focused local suites passed with real-process, real-file, and failure-path regressions; see [notes](multi-artifact-checkpoint-failure-safety.notes.md). |

## References

- [Durable export overwrite guard](durable-export-overwrite-guard.md) — protect verified prior content from destructive replacement.
- [Sealed tree eviction quarantine commit point](sealed-tree-eviction-quarantine-commit-point.md) — use one commit point before destructive cleanup.
- [Testing subprocess helper mocks during refactoring](testing-subprocess-helper-mocks-during-refactor.md) — match mocks to the real helper contract and use real subprocess tests.
