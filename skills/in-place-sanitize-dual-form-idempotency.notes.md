# Notes: in-place-sanitize-dual-form-idempotency

Supporting evidence for the main skill. All details are generalized.

## Observed sequence (2026-10-18)

1. A data-archive import tool ran over a consolidated stage. It wrote each
   leaf record immediately and skipped a leaf only when the stored
   `source` field in the destination record equaled the absolute stage path.
2. An earlier sanitize pass had rewritten every stored `source` value to a
   stage-relative form (a ratified requirement for the published tree).
3. The next import pass compared the stored relative value with the absolute
   stage path. Every already-imported leaf raised a conflict. The pass
   collected the conflicts, printed them, and aborted with a non-zero exit.
4. The abort message said no write happened, but the pass had already written
   47 new destination records (45 from the intended new source, 2 from a
   different source that the prune rule had rejected).
5. The fix changed two sites in the import tool:
   - the idempotency comparison now accepts the stored value if it equals the
     raw path or the sanitized path;
   - the `_archive.source` field writer and the manifest record writer emit
     the sanitized form.
6. The re-run result: 2,415 idempotent skips, 45 new writes, 0 conflicts,
   17 unhealthy-probe skips. The canonical manifest merge was 2,462 old + 45
   new -> 2,460 live records (2 stale records dropped).

## Reconciliation details after the aborted pass

- The 47 destination records written before the abort were moved to a labeled
  quarantine directory.
- The 45 records were moved because an idempotent skip returns no record, so
  a clean pass over the same destination cannot add those records to the
  invocation manifest. With the destination cleared, the patched pass wrote
  them and recorded all 45.
- The 2 records from the other source were re-created because the prune rule
  rejects single-run points (the point requires three runs). The import sees
  a healthy source and a missing destination, so it writes them again on each
  pass. Moving the two stage sources aside stopped the repeat.
- After the clean pass, a prune reported 0 pruned points and the correct leaf
  count.

## Manifest lineage across incremental passes (2026-10-09)

- The importer returns no manifest record when the destination exists and was
  archived from the same source ("already archived from this source:
  idempotent skip"). The pass appends a manifest record only for each item it
  writes, then writes the manifest file given on its command line after the
  scan. A failed pass returns before the manifest write, but records written
  before the failure stay on disk and unrecorded.
- The incremental refresh driver therefore writes each invocation to a
  separate manifest path. It then merges into the canonical manifest: build a
  map keyed by the stable leaf identity (model, runtime, topology, datatype,
  input tokens, output tokens, concurrency, run); load the old canonical
  records; override each key with the new invocation record; keep only
  records whose destination record file exists on disk after the conformance
  prune; report old, new, live, and stale counts.
- A direct canonical manifest path is unsafe for an incremental pass: the pass
  would replace the full record set with only the records written in that
  pass, because idempotent skips emit no record.
- Pre-flight evidence: the consolidated-mode dry run planned 2,443 runs across
  10 models with 18 documented skips and 0 failures; the conformance prune dry
  run on the already-clean archive kept 847 full points and would prune 0
  partial points and drop 0 extra-run leaves.

## Limit

The sanitize step is not wrong by itself. The defect is the exact-match
comparison between a field that a later pass rewrites and a raw live value.
