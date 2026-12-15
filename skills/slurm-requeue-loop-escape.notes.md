# Notes: slurm-requeue-loop-escape

Supporting detail for [slurm-requeue-loop-escape.md](./slurm-requeue-loop-escape.md).

## Source case

- A single-node GPU job needed about 2 to 3 hours of contiguous runtime: container setup,
  model load, and a set of profiling cells.
- The job ran on a low-priority preemptible partition with `--requeue`. It was preempted
  and resubmitted repeatedly. One overnight attempt received about 3 h 13 min before
  preemption; later attempts received windows of 9 to 14 minutes.
- The payload had no checkpoint or resume. Each restart repeated container setup and began
  again at the first cell. There were 14 attempt directories; none had a completed record.
- The job log ended each attempt with a `CANCELLED ... DUE TO PREEMPTION` message.

## Waiting gap observed

- The session watcher polled `squeue -h -j <job-id>` in a loop and exited when the output
  was empty. A requeued job never leaves `squeue` (it returns to `PENDING`), so the watcher
  never exited.
- The coordinator's scheduler watch skipped jobs that were still in the queue, so it did
  not fire either.
- `sacct -j <job-id>` showed a single current-state row (`PENDING`) rather than a terminal
  row.

## Override probe and move

- Probe: a minimal batch script with `#SBATCH --partition=<old>` was submitted as
  `sbatch --partition=<new>`. `scontrol show job` showed `Partition=<new>`; the probe was
  cancelled immediately.
- Replacement: resubmitted the same payload with the command-line partition override, the
  same account, and the same input option; verified `Partition=<new>` with
  `scontrol show job`; cancelled the old job; stopped the old watcher.
- Result: the replacement completed in 2 h 48 min 48 s with exit code 0 on the new
  partition; the record was written to the issue and the docs page.

## Limits

- One cluster and one payload only. Partition names, priority tiers, and account grants
  are site-specific.
- The runtime and window values are observations, not a general threshold: compare the
  payload's own minimum runtime with the observed windows.
