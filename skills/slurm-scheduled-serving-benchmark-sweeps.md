---
name: slurm-scheduled-serving-benchmark-sweeps
description: "Run resumable LLM serving benchmark sweeps on shared preemptible Slurm queues. Use for submission or container environment loss, warmup/parser conflicts, preemption and scheduler state, queue evidence in reports, unchecked payload paths or watchers, pinned-client CLI and pin verification, shared-toolchain preflight, and classification of cells that fail before measurement."
category: tooling
date: 2026-12-30
version: "1.4.0"
user-invocable: false
tags:
  - slurm
  - sbatch
  - benchmarking
  - serving
  - preemption
  - environment-contract
  - container-boundary
  - warmup
  - result-artifacts
  - scheduler-evidence
  - report-publication
  - pinned-client
  - toolchain-preflight
  - failure-classification
---

# Slurm-Scheduled Serving Benchmark Sweeps

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-27 |
| **Objective** | Make every job in a serving-benchmark sweep start with its full environment, keep results resumable per concurrency level, and let state claims come only from scheduler and artifact evidence. |
| **Outcome** | Operational. Two complete job batches were lost to the export syntax failure below; each remaining constraint was recorded at the failure it prevents. Sweeps that used these constraints completed across queue preemptions with every completed level retained. Re-verified on a second cluster: inline `--export` propagated nothing there, `--export-file` set only the first file line, and only inlined assignments plus positional arguments across the container boundary gave the payload its full contract. A later benchmark report review found that partition and Quality-of-Service (QoS) settings do not state preemption conditions; the report also needs scheduler terminal-state evidence. A pinned benchmark client was then invoked through a harness whose CLI was read from the pinned source, so the harness passes only the flags the pinned client accepts, and the run record claims only the pins that the checkout can verify. A follow-up sweep exposed absent shared benchmark dependencies before measurement; those cells were excluded as infrastructure-invalid attempts, not counted as engine regressions. |

## When to Use

- A sweep job's environment is transferred with `sbatch --export` or
  `--export-file`, or inlined in a generated job script.
- A container step launched with Slurm's container plugin must receive the
  contract, or an import in the container breaks against a shadowing
  user-site package under `$HOME`.
- A benchmark engine is launched with a reasoning or structured-output parser while the engine's warmup request is enabled.
- A sweep is scheduled on a low-priority preemptible partition that runs behind production work.
- A lost measurement would force a full variant to run again because several levels write one file.
- You are about to say that a job is queued, running, or complete without reading scheduler state or a result file.
- A benchmark report contract requires queue and preemption conditions, and the draft lists partition or QoS settings without the requeue policy or scheduler outcome.
- A generated batch of per-variant scripts invokes a helper from a path that was never checked in a real job, or a watcher must report active state.
- A sweep driver invokes a pinned benchmark client and must pass the flags that the client
  actually accepts.
- A sweep run record names a pin that cannot be verified inside the checkout.
- A sweep shares a benchmark checkout, pinned client environment, or configuration tree across jobs, and that dependency can be absent in the job context.
- Cells failed before request measurement, and a report could mistake missing shared dependencies for slow or broken engine variants.

## The Submission Contract

`sbatch` environment transfer is site-specific. Measured behavior on two
clusters:

| Form | Measured result |
| ------ | ------ |
| Comma list `--export=A=1,B=2` | Silently dropped every underscore-named variable. |
| Inline space form `--export="ALL A=1 B=2"` | Propagated nothing; `/proc/self/environ` was empty. |
| `--export-file=FILE` | Set only the first line of the file. The remaining lines leaked into the step's stdout as literal text, which mimics a correct echo log. |
| `--export=ALL`, variables exported in the submitting shell | Propagated correctly. |
| Assignments inlined in a generated job script | Always reliable. |

Do not select a form from documentation. Generate a derived job script per
variant with the assignments inlined in the script body, and keep an
echo-and-require gate as the first statements of the job:

```bash
# submit.sh: derive a per-variant script, then submit it.
sed -n '1,/^set -uo pipefail$/p' sweep.sbatch >  "$tmp"
printf 'VARIANT_ID=%q\nGPUS=%q\n' "$id" "$gpus"   >> "$tmp"
sed -n '/^set -uo pipefail$/,$p' sweep.sbatch | tail -n +2 >> "$tmp"
sbatch "$tmp"

# Immediately after the strict-mode line in every job:
echo "VARIANT_ID=${VARIANT_ID:?submission contract missing}"
echo "GPUS=${GPUS:?submission contract missing}"
```

The gate turns silent environment loss into an immediate, legible failure at
the start of the job instead of a lost batch. The stdout leak of
`--export-file` makes the gate mandatory: a log that shows the values is not
proof that they became variables.

## Generated-Script Payload Paths

A derived job script must resolve the helper and config it invokes from the
campaign root, never from a bare or hard-coded path that happens to look
valid. A payload path that is absent fails the whole batch identically, one
second after each job leaves the queue: the job appears live in the scheduler,
the step dies, and every job fails in the same way with the same error text.

Gate this with the same pattern as the contract gate: echo the resolved
helper path, refuse to continue on absence, then submit and verify at least
one generated job passes startup before relying on the batch.

```bash
python3 "$ROOT/scripts/payload.py" --root "$ROOT" ...   # paths from the campaign root
echo "helper=$ROOT/scripts/payload.py" >&2                 # resolved path, echoed
test -x "$ROOT/scripts/payload.py" || { echo "missing payload" >&2; exit 2; }
```

A single checked job is an early warning, not a guarantee; it proves the
script resolves, not that the engine starts. Submit early and keep the batch
small until the first job passes its startup stage.

## Pinned-Client Contract

A harness that invokes a pinned benchmark client must read the client's contract
from the pinned source, never from a wrapper's invocation shape or from an
earlier plan. The pinned client's argument parser is the source of truth for the
flags the harness passes.

1. **Read the pinned CLI before writing the invocation.** Open the pinned client's
   module in the pinned checkout and read its argument parser. Pass only the flags
   the parser accepts. A flag that never appears in the parser — an invented
   parameter, or a flag cited by an older plan or by the invocation tool rather
   than by the client itself — makes the first level exit at the parser, before the
   engine runs. If the pinned shape differs from the plan, stop and correct the
   harness or the plan. Do not guess.
2. **Verify only what the checkout can verify.** Check the pinned revisions with
   `git rev-parse HEAD`, a `git submodule status` read, and `git status --porcelain`.
   A pin the checkout cannot corroborate — an upstream anchor constant that appears
   nowhere in the checkout or in the invocation tool — is not a verified value.
   Record it as operator-supplied or unverified (for example
   `not-provided(unverified)`) in the run record, and never write it into a config
   or job script as a verified fact. A verification that did not run must not be claimed.
3. **Check each artifact layer with its own structure predicate.** A sweep driver
   writes more than one artifact layer: per-replica evidence files and one aggregated
   summary per level. The per-replica check and the summary check are different
   structures. A per-replica file that a summary predicate rejects is not a failure
   of the run; a summary predicate that accepts a per-replica file is a false pass.
   Build the predicate for each layer from its own schema and use it only for that layer.

## Shared Toolchain Preflight And Cell Classification

A resolved payload can still lack a shared benchmark checkout, pinned client
environment, or configuration tree in the job context. Before the full matrix,
use the cheapest allocation that reproduces the real batch, mount, interpreter,
and container context. A submit-host path check is insufficient.

Prove checkout presence and its expected revision when verifiable; apply the
Pinned-Client Contract to unverifiable pins. Prove the client import and entry
point and every shared configuration read. Gate the matrix on one pilot that
passes these checks and reaches engine startup.

Classify each cell from its first failing stage and its measurement artifact:

| Evidence | Classification | Action |
| -------- | -------------- | ------ |
| A dependency is absent or cannot be imported before engine startup, and no exact-shape result exists | Infrastructure-invalid attempt | Preserve the log, exclude the cell from engine rankings, restore the dependency, repeat the preflight, and rerun the exact cell |
| The toolchain gate passed, then the engine rejected its configuration, hit a runtime resource failure, or crashed | Engine or configuration failure | Record the failure separately from measured throughput and diagnose that variant |
| The exact request shape completed and the required result artifact passed validation | Measured result | Include it in the comparison with its configuration and attempt identity |

A missing result alone does not prove infrastructure failure. Read each cell's
first error and record its stage and dependency; cells in one batch can fail for
different reasons. Keep failed and rerun attempts separate, and never mix their
metrics.

## The Container Boundary

A container step launched with Slurm's container plugin (for example Pyxis or
enroot) does not inherit the batch shell's variables. Pass the contract to
the in-container payload as positional arguments, then export them inside:

```bash
srun --container-image=... bash payload.sh "$VARIANT_ID" "$GPUS"
# payload.sh: VARIANT_ID="${1:?submission arguments missing}"; export VARIANT_ID
```

Treat `$HOME` differently from the container image: the home directory is
usually mounted, so a stale user-site package there can shadow a package in
the image and break engine imports with attribute errors on symbols that the
image's packages do not reference. Harden the payload with
`PYTHONNOUSERSITE=1` and prepend a controlled overlay directory to
`PYTHONPATH` when an import in the payload must be pinned.

## Warmup And Parsers

An engine warmup sends one empty or generic prompt before the server accepts
traffic. A configured reasoning parser can reject that prompt and stop the
engine at startup. When a reasoning parser is set, disable the engine warmup
with its skip flag, for example `--skip-server-warmup`. This is engine
operability, not the measurement-hygiene cause in
[inference-benchmark-warmup-regime](inference-benchmark-warmup-regime.md):
that entry covers warmup state that contaminates measurements; this case is
an engine that never reaches the measurement.

Cache-state hygiene applies with the same decision rule per sweep level:
give each concurrency level a distinct prompt seed and clear the prefix cache
(for example `--flush-cache`), or higher levels measure cache hits on the
first level's prompt and the TTFT values are fiction. Use the canonical
warmup-regime entry for the full rule; do not copy it here.

## Preemption-Tolerant Result Layout

Write one result file per concurrency level. Encode the level in the file
identity, because the per-level output of common harnesses carries no
in-file level marker: parse the trailing result block of each file (for
example the block that follows a `Serving Benchmark Result` header) and take
the level from the filename or submission record.

A preemptible low-priority queue typically runs one job at a time behind
production replicas, with a minutes-class model load on each launch.
Preemption mid-sweep then costs exactly one level, not the whole variant.
Do not buffer the whole sweep in one file.

## Report Queue And Preemption Conditions

Some benchmark report contracts require queue and preemption conditions as
separate items. Partition and QoS settings state queue placement only. They do
not state the requeue policy or whether a preemption occurred.

For a benchmark report, record all of these items:

- the requeue policy, including when the batch wrapper does not pass
  `--no-requeue`;
- terminal state counts from `sacct` for the job name and campaign window,
  including `COMPLETED`, `FAILED`, and `CANCELLED`, and whether any
  `PREEMPTED` or `REQUEUED` state occurred;
- that each retained run completed; and
- that no job for the campaign remains pending.

A statement that a `PENDING` job is not a result does not replace preemption
conditions. If a generator writes the report page, confirm that the generator
emits these items and that a clean regeneration keeps them. Use
[generated-artifacts-stale-after-input-change-pinned-regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md)
for generator reproducibility.

## State Claims Only From Evidence

Before you describe a job's state, run `sacct` and read one output file. An
assertion like "queued" without either is a guess, and automation that
consumes the guess inherits it. For completed jobs, treat scheduler
State/ExitCode as an availability signal only and verify the payload exit
record and required artifacts per
[slurm-batch-job-result-verification](slurm-batch-job-result-verification.md).

Poll active state with `squeue -u "$USER" -h -o "%i %j"` filtered to the
campaign job IDs, and never derive active state from `sacct` output:
`sacct` prints one line per step, so parsing it into a single state string
yields a false "all done" while every job is still running.

## Verified Workflow

### Quick Reference

```bash
# submit host: derive one script per variant, then submit (no env plumbing)
printf 'VARIANT_ID=%q\nGPUS=%q\n' "$id" "$gpus" >> "$tmp"   # after strict-mode line
grep -m1 "^VARIANT_ID=" logs/<id>.out                      # batch-shell contract echoed
srun --container-image=... bash payload.sh "$VARIANT_ID" "$GPUS"  # container boundary
grep -m1 "== contract ==" logs/<id>.out                    # in-container contract echoed
grep -c "Serving Benchmark Result" results/<lvl>.out       # one trailing block per level file
sacct -j <id> --format=JobID,State,ExitCode                # before any state claim
sacct --name=<job-name> --starttime=<start> --endtime=<end> \
  --format=JobID,State,ExitCode -P                         # terminal states for report preemption evidence
squeue -u "$USER" -h -o "%i %j" | grep -wE "<id>"            # active-state check, filtered by job id
```

### Suggested Approach

1. Generate a derived job script per variant with the contract assignments
   inlined after the strict-mode line. Keep an echo-and-require gate as the
   first statements; stop the job on absence. Do not rely on any
   `sbatch --export` form or on `--export-file` without measuring the
   transfer in a real job first.
2. Cross the container boundary with positional arguments to the in-container
   payload; re-export inside. Set `PYTHONNOUSERSITE=1` and, when an import
   must be pinned, prepend a controlled overlay directory to `PYTHONPATH`.
3. Read the pinned client's argument parser from the pinned checkout before
   writing the invocation. Pass only the flags the parser accepts. Verify the
   verifiable pins and record the unverifiable ones as operator-supplied. Check
   each artifact layer with its own predicate.
4. Preflight the shared benchmark checkout, pinned client import and entry
   point, and configuration reads in the real job context. Start the full
   matrix only after one pilot passes the gate and reaches engine startup.
5. Disable engine warmup whenever a reasoning or structured-output parser is
   configured. Record the skip flag in the run record.
6. Give each concurrency level a distinct seed and clear engine caches, per
   the warmup-regime entry.
7. Emit one result file per level with the level in the filename. Parse the
   trailing result block; never infer the level from inside the file.
8. Record the first failing stage and measurement validity for every failed
   cell. Exclude infrastructure-invalid attempts from engine rankings, keep
   their evidence, and rerun only those exact cells after dependency recovery.
9. Budget for preemption: one active job behind production work, long load
   time, and resumes that re-run only the levels with no artifact.
10. State each job's position only from `sacct` and artifact reads. Apply the
    payload-verification rule after completion.
11. For a benchmark report, state the queue and preemption conditions
    separately. Record the requeue policy, scheduler terminal-state counts for
    the campaign window, whether any `PREEMPTED` or `REQUEUED` state occurred,
    retained run completion, and no pending jobs. A queue-placement row alone
    does not satisfy the preemption condition.
12. Before publication, pass the retained artifacts through the triage rules in
    [benchmark-artifact-triage-pr-splitting](benchmark-artifact-triage-pr-splitting.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Comma-form `--export` lists | Submitted sweep batches with a comma-separated export list | The scheduler silently dropped every underscore-named variable, and two complete batches ran without their configuration | Inline the assignments in a generated script and make the job echo and require each contract variable |
| Inline space-form `--export` | Submitted with `--export="ALL A=1 B=2"` after the comma failure | The form propagated nothing; `/proc/self/environ` inside the job was empty | Inline export forms are not trustworthy on every site; measure the transfer with the gate |
| `--export-file` with one line per variable | Put the six contract variables in a file, one per line | Only the first line became a variable; the other five lines leaked into the step's stdout and looked like a correct echo log | A log that shows the values is not proof they became variables; require the gate to pass, not the values to appear |
| Variables passed to a container step | Exported the contract in the batch shell, then `srun --container-image` | The container payload did not inherit the batch shell's variables; the payload gate failed inside the container | Pass positional arguments through the container boundary and export them inside the payload |
| Container imports with a mounted home directory | Launched the engine in a container with `$HOME` mounted | A stale user-site package under `$HOME` shadowed the image's package; the engine failed on a symbol that the image's own packages do not use | Set `PYTHONNOUSERSITE=1` in the payload; pin imports with a controlled `PYTHONPATH` overlay |
| Engine warmup with a reasoning parser | Left engine warmup enabled after configuring a reasoning parser | The warmup prompt was empty, the parser rejected it, and the engine failed during startup | Pass the engine warmup-skip flag whenever a reasoning parser is set |
| One seed for every concurrency level | Reused the level-1 seed and cache state for levels 2, 4, and 8 | The later levels were served from the first level's prefix cache, so their TTFT values measured cache hits, not cold prefill | Distinct seed plus cache flush per level; the rule and its measurement cases live in the warmup-regime entry |
| One result file per variant | Wrote all levels of a variant to one file | A preemption discarded every level completed in that run, not one level | One file per level; a preemption costs one level and resumes skip completed levels |
| State claims from memory | Described jobs as queued or complete without reading them | The claim disagreed with the scheduler and the artifacts | Read `sacct` and one output file before any state claim |
| Queue settings only in a published report | Listed partition and QoS and stated that pending jobs are not results, but omitted the requeue policy and scheduler preemption outcome | A repository benchmark report rule required queue and preemption conditions as separate items, so review rejected the report | Record requeue policy, scheduler terminal-state counts, absence of `PREEMPTED` or `REQUEUED` state, completed retained runs, and no pending jobs |
| Generated scripts invoking a bare helper path | A batch of per-variant scripts passed `/scripts/payload.py` and an empty `--root`; every job failed identically about one second after leaving the queue | Every job produced the same `python3: can't open file` error and the batch looked live until the step died | Resolve the helper and config from the campaign root; echo the resolved path; refuse to continue on absence; submit and verify one job passes startup before trusting the batch |
| Trust shared benchmark dependencies without a job-context preflight | Launched a follow-up matrix that used a shared client checkout and pinned environments without proving them in each execution context | Cells failed before request measurement when the shared checkout or a pinned environment was absent | Check checkout presence and any verifiable revision, client import and entry point, and configuration reads in the real job context; gate the matrix on one pilot |
| Count pre-measurement dependency failures as engine results | Treated cells with no shared toolchain and no result artifact as failed or slow engine variants | The cells supplied no engine measurement, and one cell had a different dependency cause from the others | Read the first failing stage per cell; exclude infrastructure-invalid attempts from rankings and rerun them after restoration |
| Active-state watcher parsing per-step `sacct` | A background watcher parsed `sacct -j <id>` output into one state string and concluded a batch was done while every job was still running | The watcher printed an all-done marker for a batch that had just started; a confident completion claim replaced the real active state | Filter `squeue` output by job ID; treat per-step `sacct` lines as per-step evidence only, never as one job state |
| Harness built from a wrapper's invocation shape | A sweep harness passed a random-seed flag and a cache-flush flag that the pinned client never accepts | The first level exited at the client's argument parser, before the engine started, and the plan was never run | Read the pinned client's argument parser from the pinned checkout; pass only the flags it accepts |
| Harness claiming an unverifiable pin as verified | The harness required an upstream anchor that appears nowhere in the checkout or in the invocation tool, and wrote it into the run record as a verified fact | The run record claimed a verification that could not be performed | Verify the pins the checkout can verify; record the rest as operator-supplied (for example `not-provided(unverified)`) and never claim them |
| Per-replica check reused as the summary check | The driver's summary-structure predicate (marker, per-replica count, per-node throughput) was applied to the raw per-replica result file | Every replica failed the check and the run exited before a level completed | Check each artifact layer with its own structure predicate built from its own schema |

## Results & Parameters

### Configuration

```yaml
export_form: inline_assignments       # measured: export forms are site-specific; a generated script always works
environment_gate: echo-and-require    # first job statements echo and require each contract variable
container_boundary: positional_args   # container steps do not inherit the batch shell; re-export inside
python_env: PYTHONNOUSERSITE=1        # a mounted $HOME can shadow container packages; pin with PYTHONPATH overlay
warmup_skip_when_reasoning_parser: true
flush_cache: true
distinct_seed_per_concurrency_level: true
result_artifact: one_file_per_level
level_identity: filename_or_submission_record   # files carry no in-file marker
parse: trailing result block          # e.g. after a serving-result header
preemption_budget:
  active_jobs: one behind production work
  model_load: minutes class
  loss_per_preemption: one level
state_evidence: [sacct, one_output_file_per_claim]
payload_path_gate: echo-and-require-resolved-root
shared_toolchain_gate:
  context: actual_batch_and_container
  checks: [checkout_presence, verifiable_revision, client_import, client_entry_point, readable_configs]
  matrix_start: after_pilot_reaches_engine_startup
cell_classification:
  record: [first_failing_stage, dependency, measurement_validity, attempt]
  infrastructure_invalid: exclude_from_engine_ranking_and_rerun_exact_cell
  engine_or_configuration_failure: diagnose_variant_without_throughput_rank
  measured_result: require_exact_shape_and_valid_artifact
state_poll: squeue-filtered-by-job-id
report_preemption_evidence:
  policy: requeue flag or absence of --no-requeue
  terminal_states: [COMPLETED, FAILED, CANCELLED, PREEMPTED, REQUEUED]
  window: job name and campaign date range
  retained_runs_completed: true
  pending_jobs: none
  queue_fields_alone_sufficient: false
pinned_client:
  cli_source: pinned_module_parser      # read at authoring time; never a wrapper's shape or an older plan
  verifiable_pins: [head, submodule, clean_tree]
  unverifiable_pins: operator_supplied  # recorded explicitly, e.g. not-provided(unverified)
  per_layer_predicates: true            # per-replica and summary layers checked separately
```

### Expected Output

- One parseable result file per completed level, each with a trailing result
  block and the level in its identity.
- A sweep resume that re-runs only levels without an artifact.
- A state record where every claim cites a `sacct` line or a named artifact.
- A pilot record that proves the shared toolchain in the real job context, plus
  a per-cell failure-stage and measurement-validity record for failed cells.
- An engine ranking that contains measured results only, with infrastructure-
  invalid attempts preserved for exact-cell reruns after dependency recovery.
- A benchmark report that states queue and preemption conditions with scheduler
  terminal-state counts, not only partition and QoS.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal inference-serving benchmark campaign on a shared preemptible Slurm cluster | Multi-concurrency serving sweep behind production replicas | Two job batches were lost to the comma-form export; the warmup/parser conflict blocked engine startup until the skip flag; per-level files retained every completed level across a preemption. |
| Second internal serving sweep on a different shared Slurm cluster, 2026-10-31..11-01 | 14-variant sweep launched through container steps | Inline `--export` propagated nothing (`/proc/self/environ` empty); `--export-file` set only the first line and leaked the rest to stdout; a container step dropped the batch shell's variables; a stale user-site package under `$HOME` shadowed the image's package. The pilot variant then ran to completion under the derived-script, positional-argument, and python-env constraints above. Project, model, host, queue, job, and issue identifiers are withheld under the privacy rules. See [notes.md](../skills/slurm-scheduled-serving-benchmark-sweeps.notes.md). |
| Internal serving benchmark report publication | Shared low-priority Slurm sweep with a report-contract review | The first report stated partition, QoS, serialization, and a pending-job caveat but omitted the requeue policy and scheduler preemption outcome. A repository benchmark page rule required queue and preemption conditions separately. The corrected report added the requeue policy, scheduler terminal-state counts, absence of `PREEMPTED` or `REQUEUED` state, completed retained runs, and no pending jobs. |
| Internal follow-up serving benchmark sweep | Multi-variant exact-shape matrix with a shared benchmark checkout and pinned client environments | Several cells failed before measurement when the shared checkout was unavailable; one cell had a different missing pinned environment. Their logs and absent result artifacts marked them infrastructure-invalid, so they were excluded from engine rankings. The classification is verified; a complete rerun after the new preflight rule was not part of the captured evidence. See [notes](slurm-scheduled-serving-benchmark-sweeps.notes.md). |

## References

- [Inference Benchmark Warmup Regime](inference-benchmark-warmup-regime.md)
- [Slurm Batch Job Result Verification](slurm-batch-job-result-verification.md)
- [Benchmark Artifact Triage and PR Splitting](benchmark-artifact-triage-pr-splitting.md)
- [Checked-in generated artifact regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md)
- [Serving benchmark evidence profile validity](serving-benchmark-evidence-profile-validity.md) — use measured-shape evidence for engine comparisons.
- [Cross-stack serving client compatibility](cross-stack-serving-client-compatibility.md) — classify client and protocol errors after requests begin.
