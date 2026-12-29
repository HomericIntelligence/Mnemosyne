---
name: stage-handoff-paths-not-cwd-relative
license: BSD-3-Clause
description: "Keep a persisted stage handoff record (stats JSON, manifest, checkpoint) resolvable in the consumer stage, and fail closed when a listed input is missing. Use when: (1) stage A writes a state file of input paths that stage B opens from another working directory; (2) stage B reports zero processed items or empty categories and exits 0 without writing output; (3) an intermediate state record is reconstructed from completed artifacts; or (4) a consumer checks if a path exists and silently skips missing inputs."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [pipeline, handoff, relative-path, working-directory, manifest, checkpoint, fail-closed, false-success, stage, resume]
---

# Stage Handoff Paths Are Not Relative to the Consumer Working Directory

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Stop a later stage from silently processing zero inputs when a persisted handoff record holds paths that resolve from the producer working directory but not from the consumer working directory. |
| **Outcome** | Operational. A consumer stage printed an empty category table, a summary line, and exit code 0 while it wrote no output. Storing absolute paths in the reconstructed handoff record made it write the expected records. |

## When to Use

- A stage writes a state, stats, manifest, or checkpoint file that lists input file paths for a later stage or job.
- The consumer stage runs from a different working directory than the producer, for example after a `cd` to the code directory.
- You reconstruct a missing intermediate state record from completed artifacts and pass it to the next stage.
- A consumer reads recorded paths with `if os.path.exists(path)` and skips the rest.
- A downstream stage reports zero processed items or empty category rows and still exits 0.

## Verified Workflow

### Quick Reference

```text
Producer: store absolute paths, or store a base directory with relative paths.
Consumer: resolve every recorded path from the recorded base; fail on a missing input.
Verify:   the stage declared output files exist, are non-empty, and parse.
Recover:  derive a missing stage record from completed artifacts; do not rerun the stage.
```

### Suggested Approach

1. **Store resolved paths.** In the producer, or in a recovery script that reconstructs the state record, store absolute paths. If the record format keeps relative paths, store the base directory in the record and tell the consumer to resolve against it.
2. **Resolve against the recorded base.** In the consumer, resolve each listed path with that base. Do not resolve relative paths against the consumer current working directory. The producer and consumer can start in different directories.
3. **Fail closed on a missing input.** Do not use an existence check plus skip. Raise an error that names the missing path and exit non-zero. A stage that found zero inputs must not report success.
4. **Verify the declared outputs.** Treat a summary line and exit code 0 as claims. List the output directory and check that the declared files exist, are non-empty, and parse.
5. **Rebuild a missing intermediate record from artifacts.** When the first stage wrote its outputs but ended before it wrote the record that the second stage requires, derive the record from the artifacts: enumerate the batch files, count the kept records, and aggregate the drop manifests. Run the second stage on the reconstructed record. Do not rerun the first stage. Apply steps 1 through 4 to the reconstructed record before you rely on the stage result.

```python
# Producer or recovery script: store paths that do not depend on the consumer cwd
record["paths"] = [str(Path(p).resolve()) for p in output_files]

# Consumer: fail closed instead of skipping a missing listed input
for path in record["paths"]:
    if not os.path.exists(path):
        raise FileNotFoundError(f"handoff input missing: {path}")
```

A two-stage batch export showed the failure. Stage 1 completed 12,507 work
batches but stopped before it wrote its stats record. A recovery script rebuilt
the record from the batch files and kept the paths from a relative listing.
Stage 2 started in its code directory and found none of the recorded paths. It
printed `correct: 0 docs (empty)` for all six categories, then a summary line
that reported the kept count, and exited 0. No chunk file existed. Absolute
paths made the next run write 3 records into two chunk files.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Run the consumer on a reconstructed record with relative paths | A recovery script rebuilt the missing stage record from the completed artifacts and kept the paths returned by its listing | The consumer ran from another working directory, so the existence check was false for every listed file; it skipped all inputs, printed 0 docs per category, and exited 0 | Store absolute paths or a recorded base directory in the handoff record, and fail the consumer when a listed input is missing |
| Treat exit code 0 and the summary line as completion evidence | Accepted exit 0 and the printed summary as proof that the stage wrote its output | No output file existed; only a listing of the target directory showed that the stage wrote nothing | Verify the declared output artifacts exist, are non-empty, and parse before you accept the stage result |
| Start the consumer without a stage record | Ran stage 2 directly after stage 1 stopped | The stage stopped with a missing-record error and produced nothing | Rebuild the missing record from the completed artifacts instead of rerunning stage 1 |

## Results & Parameters

### Configuration

```yaml
handoff_record:
  base_dir: /abs/path/to/run       # required when paths are not absolute
  paths: [/abs/path/to/file1.jsonl]
consumer:
  missing_listed_input: error      # do not skip
  success_requires: declared output files exist, are non-empty, and parse
```

### Expected Output

- With resolved paths, the consumer reads every listed input and writes its declared output files.
- With a missing listed input, the consumer exits non-zero and names the path.
- With an empty or unresolvable input set, the consumer does not report success.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A two-stage batch data conversion pipeline on shared storage | A reconstructed stage record with relative paths made stage 2 report 0 docs for six categories and exit 0 without writing output; absolute paths produced 3 records in two chunk files. Generalized details in [notes](stage-handoff-paths-not-cwd-relative.notes.md). |

## References

- [slurm-batch-job-result-verification](slurm-batch-job-result-verification.md) — verify the payload result and artifacts, not only the scheduler exit code
- [acceptance-check-receipt-requires-explicit-success](acceptance-check-receipt-requires-explicit-success.md) — an empty record set is not a success
- [derived-artifact-gate-non-vacuity](derived-artifact-gate-non-vacuity.md) — fail closed on an empty derived artifact
- [fix-flaky-glob-ordering](fix-flaky-glob-ordering.md) — cross-process partitions must derive from item identity, and coverage checks compare names rather than counts
