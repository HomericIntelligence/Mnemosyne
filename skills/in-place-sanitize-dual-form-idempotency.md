---
name: in-place-sanitize-dual-form-idempotency
description: "Keep a re-runnable import idempotent after an in-place scrub rewrites the stored provenance field that the import compares, and keep the canonical manifest complete across incremental passes. Use when: (1) an import skips an item only if a stored source or provenance field equals the current source value, (2) a later sanitize pass rewrites that field inside already-imported records, (3) the next import run reports every prior item as a source conflict, (4) an aborted import has already written some records, or (5) an incremental pass rewrites the manifest file with only the items written in that pass."
category: architecture
date: 2026-12-18
version: "1.1.0"
user-invocable: false
tags: [idempotency, sanitization, provenance, import, archive, exact-match, partial-write, reconciliation, manifest, merge, lineage]
---

# Keep Re-Runnable Imports Idempotent After an In-Place Sanitization

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-18 |
| **Objective** | Keep a re-runnable import able to skip already-imported items after a sanitize pass rewrote, in place, the stored provenance field that the import compares. |
| **Outcome** | Operational. The import compared the stored sanitized value with the raw live source value, so every prior item looked like a foreign source and the run aborted. A comparison that accepts both forms, a writer that emits the sanitized form, and reconciliation of the aborted pass's writes restored a clean run with zero conflicts. An incremental refresh keeps the canonical manifest complete by merging per-invocation records keyed by leaf identity and filtering to live destinations after the conformance prune. |

## When to Use

- An import tool decides "already imported" by exact string equality between a stored provenance field in each destination record and the current source value.
- A later sanitize or normalization pass rewrites that stored field in already-imported records, for example from an absolute path to a relative or placeholder form.
- The next re-run of the import reports most or all existing destinations as conflicts: "exists but was imported from a different source".
- An import pass aborted after it had already written new records, and a clean re-run must also produce the full manifest.
- An incremental import pass writes the manifest path given on its command line with only the records written in that pass, and the canonical manifest must keep records from all invocations.

## Verified Workflow

### Quick Reference

```text
1. Sequence the sanitize pass last, after all pending imports, unless the comparison accepts both forms.
2. If the sanitize pass already ran: compare against both the raw and the sanitized form, and write the sanitized form.
3. Treat an aborted import as partially applied: inspect, quarantine, and then re-run.
4. Quarantine or exclude sources that the delivery rule rejects, so a re-run does not create them again.
5. Never give an incremental pass the canonical manifest path: write a per-invocation manifest, merge by stable leaf key (new record wins), and drop records whose destination no longer exists after the prune.
```

### Suggested Approach

1. Read the import predicate. Find the exact comparison between the stored provenance value and the live source value. Note every site that reads or writes the field.
2. When you control the order, run all imports and merges before the sanitize pass. If the sanitize pass already ran, change the comparison to accept the raw form and the sanitized form. Do not convert only the existing records back to the raw form: the sanitize pass would then drift again.
3. Change the writer so every new record stores the sanitized form. Use one shared helper for the comparison and the write path, so both forms stay consistent.
4. Re-run the import and check the counts: planned items equal only the not-yet-imported items, the idempotent skip count equals the existing items, and the conflict count is zero.
5. Treat a failed batch import as partially applied. The tool can write a record for each item as it scans, and then report the collected conflicts and exit. Count the records the failed pass wrote before you retry. Move them aside if the clean pass must write them again.
6. Expect that an idempotent skip emits no manifest record, and that the import rewrites the manifest file given on its command line with only the items it wrote in that pass. For an incremental pass, give the import a separate per-invocation manifest path. Then merge the canonical manifest: key each record by its stable leaf identity (model, runtime, topology, datatype, input tokens, output tokens, concurrency, run), let the new record win on a duplicate key, and drop records whose destination path no longer exists after the conformance prune. Use the move-aside method when one clean pass must write the canonical manifest directly: if the canonical manifest must include records for records the failed pass wrote, move those destination records aside, then run the clean pass so it writes them and emits their manifest records.
7. Check for records that a delivery rule rejected but that the import keeps re-creating. A healthy source with a missing destination is planned on each run. Quarantine or exclude those sources, or the clean pass writes and prunes them on every run.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Re-run the import after the sanitize pass | Ran the existing comparison against the sanitized destinations | Every prior destination looked foreign because the stored value was sanitized and the live source stayed raw; the pass collected thousands of conflicts | An in-place rewrite of the exact-match key breaks idempotency; update the comparison or sequence the sanitize pass last |
| Treat the aborted pass as complete rollback | Re-ran the import without inspecting the destination | The tool wrote records item by item and aborted only after the full scan; the failed pass had already written new records | A batch import that aborts after a scan is not atomic; reconcile the destination before a retry |
| Expect the clean pass to add manifest records for records already on disk | Left the records that the failed pass wrote in place | Already-imported items are skipped and emit no manifest record, so the canonical manifest missed those records | Move aside records that a failed pass wrote when the clean pass must record them |
| Point the incremental refresh pass at the canonical manifest path | Drafted the periodic refresh driver to pass the canonical manifest file to the import tool | The importer returns no record for an idempotent skip and rewrites its manifest file with only the items written in that pass, so a delta pass would reduce the canonical manifest to the delta | Write a per-invocation manifest and merge it into the canonical manifest by stable leaf key; drop records whose destinations were pruned |
| Remove only the rejected partial records | Deleted the rejected records and re-ran | The healthy source had no destination, so the import wrote the same rejected records again | Quarantine or exclude the rejected sources so each pass does not re-create them |

## Results & Parameters

### Configuration

```python
def sanitized_form(source):
    return source_relative_to_sanitize_root(source)  # the sanitized writer form

def already_imported(stored, source):
    # Accept both forms so records from before and after the sanitize pass skip.
    return stored in (str(source), sanitized_form(source))

# The writer emits the sanitized form for every new record.
record["provenance"] = sanitized_form(source)
```

```yaml
rerun_checks:
  planned_items: "only the not-yet-imported items"
  idempotent_skips: "all previously imported items"
  conflicts: 0
  manifest: "lists only items written in this pass"
  canonical_manifest:
    invocation_manifest: "separate path per invocation"
    merge_key: [model, runtime, topology, datatype, isl, osl, c, run]
    duplicate_key_winner: "new record"
    post_prune_filter: "destination exists"
```

### Expected Output

- The re-run reports zero conflicts and skips every previously imported item.
- The planned count equals only the new items.
- New records store the sanitized form, and the existing records stay valid.
- The manifest lists the records written in this pass.
- The canonical manifest keeps every live record from all merged invocations, and records whose destinations were pruned are dropped.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A benchmark archive publication pipeline | Import re-run after an in-place provenance sanitize (2026-10-18) | 2,415 existing items skipped, 45 new items written, 0 conflicts after the dual-form fix. See [notes.md](in-place-sanitize-dual-form-idempotency.notes.md). |
| A benchmark archive publication pipeline | Incremental refresh driver for the archive import (2026-10-09) | Archiver records only newly written leaves; the driver captures a per-invocation manifest, merges by leaf key, and filters merged records to live destinations after the conformance prune. See [notes.md](in-place-sanitize-dual-form-idempotency.notes.md). |

## References

- [durable-export-overwrite-guard](durable-export-overwrite-guard.md)
- [provenance-absence-warns-when-digest-check-remains](provenance-absence-warns-when-digest-check-remains.md)
- [communication-redaction-avoid-internal-leaks](communication-redaction-avoid-internal-leaks.md)
