# Agent Shell Inherits Its Scheduler Allocation — Supporting Notes

These notes hold privacy-safe evidence for the main entry. They do not add
rules.

## Observed case

A long-lived interactive allocation hosted an agent shell. The shell started
a managed build command. Near the end of the build, the command invoked a
probe script that ran:

```text
srun --account=... --qos=... --partition=... -N1 --gres=gpu:8 ... <container command>
```

The controller did not create a new GPU job. It tried to create a step in the
long-lived host allocation and returned:

```text
srun: error: Unable to create step for job <host-job-id>: Invalid generic resource (gres) specification
```

The build treated the probe failure as an image rejection even though the
probe command never ran.

## Checks

- The shell environment contained the full set of `SLURM_*` variables for the
  host allocation.
- A scheduler test request after removing all exported `SLURM_*` and `SRUN_*`
  variables except the controller pointer named a new job ID and the requested
  partition and node.
- The resource request (`--gres=gpu:8`) was valid. The inherited allocation
  context was the cause of the failure.

## Limits

- The observed run used a request for eight GPUs from a CPU allocation. The
  failure is a scheduler step-creation error, not an image or GPU-driver test
  result.
- Clearing the environment changes only the launch context. It does not grant
  capacity or prove the requested node is free.
