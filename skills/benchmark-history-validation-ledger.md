---
name: benchmark-history-validation-ledger
description: "Build and validate a complete accepted-optimization history from experiment records. Use when: (1) campaign records contain many accepted, promoted, retained, and checkpoint entries, (2) a curated benchmark set covers only one lineage or a small subset, (3) accepted records must become reproducible benchmark targets with exact source and build metadata, (4) historical sources may have moved, been superseded, or exist only at recorded revision identifiers, or (5) a trajectory must identify the actual naive baseline instead of a later reproduction baseline."
category: tooling
date: 2026-12-18
version: "1.1.0"
user-invocable: false
tags: [benchmark, history, ledger, validation, reproducibility, provenance, source-recovery, deduplication]
---

# Benchmark History Validation Ledger

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Account for every accepted optimization state before presenting a benchmark history as complete, and separate reproduced benchmarks from source-available and source-unavailable cases. |
| **Outcome** | Operational. A record-level inventory exposed that a narrow curated chain represented only a small subset of accepted campaign records and that a later curated baseline had been mislabeled as the naive starting point. Grouping aliases, resolving source evidence, and anchoring the trajectory to the integrated baseline produced an auditable ledger and prevented unreproduced history or a reduced speedup from being reported as complete. |

## When to Use

Use this skill when all or most of these conditions apply:

- A benchmark or optimization campaign has many trial, confirmation, promotion, acceptance, checkpoint, diagnostic, and rejection records.
- A report or benchmark set currently includes only the final chain or one experimental lineage.
- Records use free-text decision fields and status fields that contain many overlapping labels.
- Accepted records must map to exact source snapshots, patch sequences, or revision identifiers before a rebuild is possible.
- The requested deliverable claims every passing case, every optimization, or a complete progression.
- A chart or narrative calls an early implementation "naive", compares its latency with the final implementation, or mixes integrated, accepted-champion, and later reproduction baselines.

Do not use this skill to select the winning implementation for production. Use the benchmark and evidence-validity skills after the history scope is accounted for.

## Verified Workflow

### Quick Reference

```text
anchor the trajectory at the evidenced integrated baseline
-> inventory all records
-> classify by structured fields, not decision prose
-> group promotion aliases into canonical accepted cases
-> resolve exact source evidence for every canonical case
-> mark reproduced only after strict build and rerun under the recorded gate
-> report validated, source-available, and source-unavailable totals separately
```

### Suggested Approach

1. **Set the completeness boundary before selecting examples.**

   Decide whether the deliverable covers one final lineage or every accepted case in the campaign. When the request says every passing case or mentions the full history, do not substitute the shortest chain that has convenient snapshots. State the selected boundary in the report and in the ledger.

2. **Anchor the trajectory to the actual baseline before computing a speedup.**

   Locate the earliest integrated baseline in primary campaign records, not only the first benchmark in the curated final chain. Record its measurement protocol and source revision. Keep integrated naive baselines, accepted-champion baselines, and later reproduction baselines as distinct states. Do not call a later curated or stricter-contract baseline "naive" when an earlier integrated baseline exists. If the measurement protocol or model contract changes, label that boundary instead of presenting the trajectory as one directly comparable series. Compute the headline ratio from the evidenced baseline to the final measurement and state the protocol difference when it limits the comparison.

3. **Inventory all record stores, not only the curated report directory.**

   Search structured records, attempt notes, historical result files, source snapshots, and patch archives. Record both the total record count and the accepted-record count. Do not use keyword presence as the acceptance classifier: rejected decisions often contain words such as "retain" or "keep current".

4. **Classify with structured fields and a small controlled vocabulary.**

   Use explicit status values and acceptance fields when present. Otherwise inspect the decision body and record the rule used. Keep these classes distinct:

   - canonical accepted optimization;
   - alias of an accepted optimization;
   - accepted baseline or checkpoint;
   - superseded accepted state;
   - qualification or diagnostic record;
   - rejected performance, correctness, static, or runtime-failure record.

5. **Deduplicate aliases without losing record coverage.**

   Group trial, confirmation, promotion-review, and qualification records that refer to the same candidate revision, source identity, or campaign root into one canonical case. Keep every original record path in an alias list. Do not collapse two materially different source states merely because they share a title or mechanism family.

6. **Resolve source evidence before promising reproduction.**

   For each canonical accepted case, try exact source evidence in this order:

   1. a bundled source closure with hashes;
   2. a recorded revision whose object still exists in the local repository history;
   3. a recorded patch or patch chain applied to a known parent, followed by hash verification;
   4. a preserved root artifact directory that contains source;
   5. otherwise mark the case `source_unavailable`.

   Check historical revision availability with a read-only object query before declaring source lost. The presence of a commit object does not prove the old build system still accepts the current host wrapper; record that integration remains pending rather than claiming reproduction.

7. **Use one validation state per canonical case.**

   Keep the states explicit:

   - `reproduced`: strict build passed and the recorded validation and timing protocol ran and matched the required outcome;
   - `source_available_not_yet_benchmarked`: exact source exists but has no validated target yet;
   - `source_unavailable`: no exact source can be recovered;
   - `build_failure`, `token_mismatch`, or `timing_mismatch`: rebuilt but did not reproduce.

   Record the original acceptance gate per lineage. Do not relabel an old-contract acceptance as passing a newer stricter contract.

8. **Make the report state both the validated subset and the whole inventory.**

   List the fully reproduced benchmarks with exact results. Give a summary table with total canonical accepted cases, reproduced count, source-available pending count, and source-unavailable count. Link the machine-readable ledger. If source-available cases remain unbenchmarked, say so in the opening summary, not only in an appendix.

9. **Preserve only durable deliverables.**

   Keep final benchmark results, exact validation metadata, curated reports, and the ledger. Remove raw logs, qualification receipts, intermediate attempts, and attestation bundles unless they are the only source evidence needed for source recovery. Preserve every accepted case in the ledger even when its source is unavailable.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Present a curated final chain as the complete history | Built reproducible benchmarks for the accepted states in one strict lineage and called the set complete | The campaign records contained many additional accepted states in earlier lineages and promotion-only records | Set the completeness boundary first and inventory all record stores |
| Treat a later reproduction baseline as the naive starting point | Presented only the strict-chain baseline and its smaller speedup | The integrated baseline in the primary record was orders of magnitude slower, so the trajectory understated both the starting cost and the number of accepted changes | Anchor the ratio to the integrated baseline, label the later reproduction baseline separately, and show all canonical accepted cases |
| Classify acceptance with substring search | Searched decision text for words such as retain, accept, or promote | Many rejected records say to retain the previous implementation, producing false accepted cases | Use structured acceptance fields and inspect ambiguous records |
| Count every promotion review as a separate optimization | Treated trial, confirmation, review, and promotion records as distinct cases | The same source state appeared several times across workflow records | Deduplicate by source identity or campaign root and retain aliases |
| Declare historical sources gone because snapshots were absent | Marked old accepted records unavailable when no saved source directory matched | Recorded revision identifiers still existed in the local Git object history | Check revision objects and patch chains before marking source unavailable |
| Mark source-available cases as validated | Built a ledger that listed recoverable sources without compiling or rerunning them | Source availability is not reproduction, and old kernels can need a legacy harness | Keep source-available and reproduced as separate states |

## Results & Parameters

### Configuration

```yaml
record_classes:
  - canonical_accepted
  - alias
  - accepted_baseline
  - accepted_superseded
  - diagnostic_or_qualification
  - rejected
trajectory_baseline:
  anchor: earliest_integrated_baseline_in_primary_records
  keep_distinct:
    - integrated_naive_baseline
    - accepted_champion_baseline
    - later_reproduction_baseline
  require:
    - source_revision
    - measurement_protocol
    - protocol_or_contract_boundary_labels
source_resolution_order:
  - bundled_snapshot
  - git_revision_object
  - verified_patch_chain
  - root_source_artifact
  - source_unavailable
validation_states:
  - reproduced
  - source_available_not_yet_benchmarked
  - source_unavailable
  - build_failure
  - token_mismatch
  - timing_mismatch
report_required_totals:
  - total_canonical_accepted
  - reproduced
  - source_available_not_yet_benchmarked
  - source_unavailable
```

### Expected Output

- A machine-readable ledger with one entry per canonical accepted case and an alias list for duplicate records.
- Explicit counts for every classification and validation state.
- Reproduced benchmark targets with per-target source, toolchain, compile options, final result, and validation outcome.
- A report that separates the validated subset from the full accepted history and names pending or unavailable cases.
- A trajectory that uses the earliest evidenced integrated baseline for the speedup ratio, labels later reproduction baselines separately, and does not hide protocol or contract changes.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A closed kernel-optimization campaign | Curation of accepted optimization records into reproducible benchmarks and reports | A narrow final-chain benchmark set was expanded into a full accepted-record ledger; source evidence was recovered from snapshots, revision objects, patches, and preserved artifacts. See [notes](benchmark-history-validation-ledger.notes.md). |
| An optimization-history presentation | Baseline and trajectory correction after a curated baseline was mistaken for the naive starting point | Primary campaign records exposed an earlier integrated baseline and the complete accepted-case inventory. The corrected presentation used that baseline, labeled the later reproduction baseline separately, and included every canonical accepted case without inventing measurements for source-unavailable cases. See [notes](benchmark-history-validation-ledger.notes.md). |

## References

- [Benchmark artifact triage and PR splitting](benchmark-artifact-triage-pr-splitting.md)
- [Experiment evidence store consolidation](experiment-evidence-store-consolidation.md)
- [Inference benchmark warmup regime](inference-benchmark-warmup-regime.md)
- [Serving benchmark evidence profile validity](serving-benchmark-evidence-profile-validity.md)
