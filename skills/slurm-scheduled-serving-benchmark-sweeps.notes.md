# Notes: Slurm-Scheduled Serving Benchmark Sweeps

Supporting detail for `slurm-scheduled-serving-benchmark-sweeps.md`. All
identifiers are generalized under the privacy rules.

## Provenance

- Consolidated on 2026-10-27 from an operating-constraints handoff inside an
  internal long-context serving benchmark campaign, and re-checked in a
  follow-up delivery session on the same date.
- The comma-form export failure cost two complete job batches. The failure
  signature was an application-level error in the payload log; the submission
  environment was only found missing after an in-job echo was added.
- The warmup/parser constraint was recorded after engine startup failures
  that went away only with the engine warmup-skip flag.
- The per-level file rule was validated across a queue preemption: levels
  with files survived, and the resume re-ran only the missing level.
- Re-verified on 2026-10-31 through 2026-11-01 in a second campaign on a
  different cluster. The transfer measurements below come from real job
  evidence there, not from scheduler documentation.

## Measured environment transfer (second cluster)

Each row was observed in a real job's log or environment:

- Inline comma and space forms of `sbatch --export`: `/proc/self/environ`
  inside the job step was empty; the payload gate failed on the first
  contract variable.
- `--export-file` with six `NAME=value` lines: only the first line became an
  environment variable. The remaining five lines appeared as literal text in
  the step's stdout, immediately above the gate failure, which looked like a
  correct contract echo until `/proc/self/environ` was checked.
- `--export=ALL` with the variables exported in the submitting shell: all
  values arrived.
- Derived per-variant scripts: six `printf %q` assignments inlined after the
  strict-mode line; the gate passed on every submission.

## Container boundary (second cluster)

A `srun --container-image` step did not inherit any batch-shell variable.
The working pattern:

```bash
# batch shell: pass the contract as positional arguments
srun --container-image=... bash payload.sh "$VARIANT_ID" "$GPUS" "$MEMFRAC"

# payload.sh: require positionals, then export for child processes
VARIANT_ID="${1:?submission arguments missing}"
export VARIANT_ID
```

The same campaign exposed a `set -u` hazard in that pattern: a function
called with fewer arguments than its signature reads failed on the bare `$2`.
Read optional positionals as `"${2:-}"` in every payload that uses strict
mode.

## Generated payload path (2026-12-25)

A 12-job benchmark batch was generated from per-variant scripts. The scripts
invoked `/scripts/run_chain.py` with `--root ""` and a bare wrapper path.
Every job failed within about one second of leaving the queue with the same
error text (`python3: can't open file '/scripts/run_chain.py'`). No result
artifact was produced and no real run started. The fix resolved the helper
path and the campaign root from the same shell variable in the batch script,
and the corrected jobs started immediately. Diagnosis required reading the
ladder-log error text, not the scheduler state: every job appeared live in
`squeue` for one second before the step died.

## Shared toolchain preflight and invalid cells (2026-12)

A follow-up exact-shape serving matrix used a shared benchmark checkout and
pinned client environments across variant jobs. Most failed cells could not
find the shared checkout. One other cell could not find its pinned benchmark
environment. The cells failed before request measurement and had no valid
result artifact. The second cause prevents one batch-wide label from replacing
per-cell log inspection.

These attempts were classified as infrastructure-invalid and excluded from
engine throughput and regression comparisons. Valid cells remained the only
performance evidence. Each invalid cell needs the same exact-shape rerun after
its dependency is restored and the preflight passes. Failed and rerun attempt
records stay separate.

The source evidence verifies the failure stages and classification. It does
not contain a completed matrix rerun after the new preflight rule. The rule is
therefore a preventive recommendation derived from the observed failures, not
a claim that the revised preflight has already completed a live matrix.

The preflight belongs in the real batch and container context. A submit-host
path check cannot prove the job mount, pinned interpreter, client import, entry
point, or configuration reads. One pilot must pass these checks and reach
engine startup before the full matrix starts.

## Watcher active-state false completion (2026-12-25)

A background shell watcher polled `sacct -j <id> --format=State` for each
job in a 15-job batch, trimmed the output into one string, and matched it
against the active-state pattern. Because `sacct` prints one line per step,
the parsed string never matched, so the loop exited with a single all-done
marker while all 15 jobs were in `RUNNING`. A new watcher filter on
`squeue -u "$USER" -h -o "%i %j"` matched the active-state condition for the
correct jobs. Lesson: per-step `sacct` output is not a job state, and a
false all-done marker outranks no real evidence.

## User-site shadow inside a container (second cluster)

The home directory was mounted into the container. A three-release-old
user-site copy of a pydantic helper package under `$HOME` shadowed the
image's newer copy; the engine failed with `AttributeError` on a symbol that
the image's own package does define. Diagnosis required one CPU probe job:
print `module.__file__` inside the container and compare it with the image
path. The fix was payload-local: `PYTHONNOUSERSITE=1` plus a shared overlay
directory prepended to `PYTHONPATH` that carries the newer package. Newer
symbol presence was verified with `grep` on the staged overlay before the
next submission, not assumed from the version string: the PyPI release that
the image pinned did NOT contain the symbol; only a later release did.

## Environment gate pattern

```bash
# First statements of the batch script.
for var in CFG MODEL_PATH SEED LEVEL; do
  eval "val=\${$var:-}"
  if [ -z "$val" ]; then
    echo "MISSING SUBMISSION VARIABLE: $var" >&2
    exit 2
  fi
  echo "$var=$val"
done
```

The gate fails before any GPU is occupied, which keeps the error cheap on a
shared queue.

## Trailing-block parse

```bash
awk '/^###?$|^Serving Benchmark Result/{found=1} found{print}' "$f" | \
  tail -n 40
```

Per-level files from common serving harnesses end with a summary block and
carry no in-file concurrency marker. Take the level from the filename or the
submission record, never from file position.

## Report preemption evidence (2026-12)

- A serving benchmark report on a shared preemptible scheduler first listed
  the partition, QoS, job serialization, and a rule that a pending job is not
  a result. It did not state the requeue policy or whether a retained run was
  preempted.
- The repository benchmark report rule required queue and preemption
  conditions as separate items. Review rejected the report for the missing
  preemption evidence.
- Scheduler accounting for the job name over the campaign window recorded
  completed, failed, and cancelled terminal states, with no preempted or
  requeued state. A queue query showed no pending jobs. All retained runs
  completed.
- The corrected report added an explicit preemption and requeue row and an
  exclusion bullet. A fresh review returned GO.
- The report generator did not yet emit the newly added required elements.
  The review treated this as a reproducibility finding: a checked-in
  generator must emit every required report element added to the published
  page. The general rule is in
  [generated-artifacts-stale-after-input-change-pinned-regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md).


## Pinned-client contract (2026-12-11)

A sweep driver was written for a measured serving campaign. Its pinned client is an
inference benchmark module whose CLI is defined by an argument parser inside the
pinned checkout. The campaign plan cited two flags that the pinned parser never
accepts (a random-seed flag and a cache-flush flag). A harness built from that
list would exit at the parser, before the engine runs.

The pinned module was read first. Its parser exposes the flags it promises
(for example `--seed`) and has no cache-flush flag. The driver was written to pass
only those flags.

The plan also named an upstream engine-source anchor that appears nowhere in the
pinned checkout or in the invocation tool. That anchor could not be verified with
any read within the checkout. The driver records it as operator-supplied
(`not-provided(unverified)` when absent) and keeps it in the run record as an
unverified annotation, never as a verified fact.

A second finding: the driver writes per-replica evidence files and one aggregated
summary per level. The first draft applied the summary-structure predicate to the
per-replica file, which made every replica fail and the run exit before a level
completed. The fix checked each layer with a predicate built from its own schema:
the per-replica check parses the evidence file and requires a positive
output-throughput value; the summary check requires the marker, the per-replica
count, the per-node total, and a positive per-replica value inside each block.

## Boundary against existing entries

- Measurement hygiene (cache state, warmup samples, variance, baseline
  resolution): use `inference-benchmark-warmup-regime`. This entry covers
  only scheduler submission, engine startup, and artifact layout.
- Payload success verification after completion: use
  `slurm-batch-job-result-verification`. This entry covers the state claim
  before and during the run and defers to that entry after completion.
- Publication triage of the retained artifacts: use
  `benchmark-artifact-triage-pr-splitting`.
- Memory-fraction and engine-version comparisons: use
  `serving-memory-fraction-version-regression`. That entry excludes
  infrastructure failures from version rankings; this entry owns the scheduled
  sweep's shared-toolchain preflight and per-cell failure-stage record.
- Client or protocol errors after requests begin: use
  `cross-stack-serving-client-compatibility`. This entry's infrastructure-
  invalid class is for dependency failures before engine startup and request
  measurement.
