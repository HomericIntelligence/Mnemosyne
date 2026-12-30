---
name: path-helper-single-subdirectory-join
description: "Keep fixed directory joining with one owner and reject a path that repeats that subdirectory. Use when a state-root, journal, cache, or artifact path helper appends a fixed subdirectory and a caller passes its output to another helper that appends the same subdirectory."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - path-helper
  - directory-join
  - state-root
  - journal-path
  - duplicate-subdirectory
  - literal-path-test
---

# Path Helper: Single Subdirectory Join

## Overview

| Field | Value |
| ------- | --------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent a path helper from joining its fixed subdirectory two times when an adapter and a storage helper both call a subdirectory helper. |
| **Outcome** | Successful: the adapter passes the base state root, and a literal-path test proves the final location. |

## When to Use

- A helper returns `base / "fixed-subdir"`, and a save, load, or delete helper calls a path builder that also joins `fixed-subdir`.
- An adapter passes a helper result as the `state_root` argument to a storage helper.
- A round-trip test calls the same save and load helpers, so both sides can agree on a wrong nested path.
- A journal, cache, record, or artifact directory moves below a repository state root.

## Verified Workflow

### Quick Reference

One helper owns the fixed subdirectory. Pass the unjoined base root to it.

```python
# Wrong: the adapter joins the subdirectory before the storage helper joins it again.
# save_record(record, subdir_root(base))

# Correct: pass the base root and let the storage helper join once.
# save_record(record, base)
```

### Suggested Approach

1. Trace the call path from the adapter to the writer. Name the function that adds the fixed subdirectory.
2. Decide which function owns that join. Pass the unjoined state root to every helper that calls the owner.
3. Keep one path builder for save, load, and delete. Do not compose a helper result into another argument that the helper joins again.
4. Add one regression test with a literal expected path. Compute the expected path by hand, not with the production helper.
5. Assert that the file exists at the expected path and that the repeated directory does not exist.
6. Run a save, load, and delete round trip through the public helpers after the literal-path check.
7. If old records already exist at the nested path, report the migration condition and do not delete them silently.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Round-trip test used only the storage helper pair | The test saved and loaded through the same helpers | Both operations joined the same subdirectory two times, so the round trip passed while the file location was wrong | Assert the exact literal path independent of the production path helpers |
| Adapter passed a helper-joined root to the storage helper | The adapter called the subdirectory helper, then the storage helper called it again | The record went below `<base>/<subdir>/<subdir>/` | Let the storage helper own the join and pass the base root |

## Results & Parameters

### Configuration

Use one path owner:

```python
def record_root(base: Path) -> Path:
    return base / "records"

def record_path(base: Path, record_id: str) -> Path:
    return record_root(base) / f"{record_id}.json"

def save_record(base: Path, record_id: str, text: str) -> None:
    path = record_path(base, record_id)
    # Write atomically to path.
```

### Expected Output

- The record exists at `<base>/records/<record_id>.json`.
- The path `<base>/records/records` does not exist.
- Load returns the saved record, and delete removes the file.
- The literal-path test fails when a caller skips one join level or adds one extra join.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local automation package | A durable journal adapter passed a helper-joined root to a save helper that joined the same fixed subdirectory | Fixed the caller to pass the base state root and added a literal-path regression test. Focused tests, lint, type checks, and fast tests passed. |

## References

- [python-path-resolution-cwd-resolve-contract.md](python-path-resolution-cwd-resolve-contract.md)
- [planning-default-state-dir-centralization.md](planning-default-state-dir-centralization.md)
