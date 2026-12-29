# Notes: slurm-unitless-mem-request-oom-kills

Privacy-safe supporting evidence from the source session (2026-12).

## Source task

A user ran a Slurm allocation wrapper that submits a batch job, holds a tmux
session inside the job, and attaches with `srun --overlap`. Inside the session,
an interactive agent CLI kept getting killed. The user did not have shell
history for the wrapper commands, so the request values were recovered from
accounting.

## Observed evidence

- `sacct -u <user> --format=JobID,JobName,ReqMem,ReqCPUS,State,Submit` listed
  three wrapper jobs:
  - 24 CPUs, ReqMem 48M, state OUT_OF_MEMORY.
  - 24 CPUs, ReqMem 48M, state CANCELLED after the user stopped it.
  - 32 CPUs, ReqMem 64M, state RUNNING but unusable for the workload.
- `sacct -j <job> -o JobID,ReqMem,MaxRSS,State,ExitCode` showed the killed
  batch step at 27-33 MB MaxRSS with exit code 0:125 (OUT_OF_MEMORY).
- The job output file recorded:
  `error: Detected 7 oom_kill events in StepId=<job>.batch. Some of the step
  tasks have been OOM Killed.`
- Pattern: ReqMem equals 2 MB per CPU in every failed job (24 -> 48M,
  32 -> 64M). This matches a wrapper that scales memory with the CPU count and
  passes a bare number to `sbatch --mem`.
- Control test: a batch job with `--mem 16G --cpus-per-task 4` ran the same
  agent CLI to completion. `/usr/bin/time -v` reported a Maximum resident set
  size of 306236 kbytes. A non-interactive single-message CLI invocation needed
  only a few hundred MB, so the wrapper's own default (8G) would have been
  sufficient.

## Verification limits

- The exact wrapper command line was not recoverable from shell history, so
  the "scaled per-CPU number without a unit" mechanism is inferred from the
  ReqMem-to-CPU ratio pattern, not read from a command record.
- The cluster's `sbatch` man page was checked locally: `--mem=<size>[units]`
  states "Default units are mebibytes. Different units can be specified using
  the suffix [K|M|G|T]."

## Diagnostic command set (reusable)

```bash
sacct -u <user> --format=JobID,JobName,ReqMem,ReqCPUS,State,Submit -S <date>
sacct -j <jobid> -o JobID,ReqMem,MaxRSS,State,ExitCode
grep -i oom <job-output-file>
scontrol show job <jobid> | grep -E 'ReqTRES|NumCPUs'
/usr/bin/time -v <command>
```
