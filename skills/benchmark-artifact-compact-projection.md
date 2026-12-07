---
name: benchmark-artifact-compact-projection
description: "Use a bounded compact projection before you join, score, or render row-level evidence from large benchmark files. Use when report generation reads full completions or rollouts, selects contrasting examples, or otherwise needs per-row metadata, because retaining every complete row can exhaust memory and hide the records worth publishing."
category: evaluation
date: 2026-12-07
version: "1.0.0"
user-invocable: false
tags:
  - benchmarking
  - large-artifacts
  - memory-budgets
  - reports
  - jsonl
---
# Benchmark Artifact Compact Projection

## Overview

| Date | Objective | Outcome |
| --- | --- | --- |
| 2026-12-07 | Render row-level benchmark evidence without retaining complete large artifacts | Bounded ingestion, selection, and publication can complete under the available memory budget |

## When to Use

Use this pattern when a report generator must read row-level evidence from a large line-delimited artifact, selects quality deltas against a reference artifact, classifies failures, or publishes a small subset of examples.

Do not use a compact projection when readers require the complete source artifact, when rows are already small, or when selected evidence must remain byte-for-byte identical before a promotion decision. Keep the complete source for audit. Project a bounded, report-facing shape beside it.

## Verified Workflow

1. **Classify the required fields.** Separate identity and comparison keys (`task`, `doc_id` or equivalent, outcome), bounded render evidence (first or last prompt excerpt, clipped completion), and diagnostics needed for classification. Do not project full prompts or full outputs by default.

2. **Write a compact projection once.** Emit one small line-delimited record per retained source row. Bound strings to the largest excerpt the report can publish. Record parser, finish reason, usage, and rejected-item markers when the report needs them.

3. **Validate the projection.** Assert one projection row per retained source row and compare the key and outcome distributions against the full source or its authority record. Treat a nonzero mismatch as a failed staging gate.

4. **Stream the comparison.** Read the report artifact and its reference artifact line by line. Carry only lightweight tuples such as identity, outcome, class, and selection counts in the first pass. Do not retain complete prompts or outputs.

5. **Select before expansion.** Convert candidates into published evidence only after deterministic ranking picks the benchmark example, the requested win or regression class, or the failure-category example. Load any full source excerpts on demand or from the bounded projection.

6. **Share reference reads.** Cache the projection and the small metadata required for repeated comparisons. Do not load the same full reference artifact once per report or once per class.

7. **Validate the report, then promote it.** Re-read the compact projection for example integrity, absence of local absolute paths, preserved outcome counts, and agreement with the destination manifest. Publish the compact evidence file only if its selected records are the records the report actually rendered.

### Quick Reference

```text
full source (immutable)
  -> compact projection + validation
  -> streaming comparison and class counts
  -> deterministic selection
  -> bounded evidence rendering
  -> report gates
  -> promote report and selected evidence
```

Keep the full source and the compact projection distinct. Name the projection clearly. Do not overwrite either artifact as part of a normal regeneration.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Load complete rows for the first comparison | Parsed every complete prompt and output into memory while finding outcome deltas | Memory grew linearly with the largest benchmark file and the process was terminated before rendering | Keep only identity, outcome, class, and selection counters during discovery |
| Build a second full map for the reference artifact | Retained the report artifact and its reference artifact as complete-row maps | The required memory was the sum of both large artifacts plus copies made for rendering | Load one bounded projection per artifact and share it through a bounded cache |
| Rescan complete rows per failure class | Iterated the full file once for each classifier | CPU and memory churn scaled with classes rather than rows | Collect candidate identities and class counts in one streaming pass |
| Materialize all render records eagerly | Created full prompt, completion, and diagnostic evidence for every discriminating row before selection | The selected examples were only a small fraction of the allocation | Create full evidence records only for rows the deterministic selector chose |

## Results & Parameters

### Configuration

```text
projection_fields: identity, outcome, class, bounded_excerpt, finish_reason, usage
projection_bound: smallest excerpt sufficient for the published evidence
comparison: streaming line-by-line, bounded shared cache for the reference projection
selection: deterministic class order; prefer the requested regression or failure mode
validation: row-count parity, outcome-count parity, source-to-projection binding, report gates
```

### Expected Output

- The generator completes without materializing every source row.
- Every selected example resolves to the same identity and outcome in the full source.
- The report records what was compared and what the selector did not publish.
- No publication gate relies on an unbounded in-memory copy of a large source artifact.

## Edge Cases

- **The selected excerpt is too short.** Increase the bounded excerpt or expand only the chosen record from the full source. Do not enlarge the projection for every row.
- **The source cannot be restaged.** Build the compact projection from the complete artifact with a bounded reader and an explicit mismatch report; do not silently compare partial data.
- **The comparison is an intersection, not a symmetric join.** Record excluded rows and unmatched identities so a missing paired row is visible in the report.
- **The renderer needs a full completion.** Expand only that record and redact or scrub host-local paths before publishing.
- **A classifier is uncertain.** Preserve the base classifier output in diagnostics and choose a conservative display class; do not infer hidden causes from absent evidence.

## Verified On

- A large line-delimited benchmark artifact comparison in which full-row maps were replaced by a compact projection, streaming candidate selection, and on-demand evidence expansion.
- The same failure pattern in report generation where repeated reference-artifact copies were removed and the report completed under the available memory budget.

## References

- Keep complete source artifacts and compact projections under the consuming repository's established artifact and gate conventions.
- Keep selected examples bound to source identities and the report manifest.
- Use deterministic ordering so rerenders select the same worked example for the same evidence.
