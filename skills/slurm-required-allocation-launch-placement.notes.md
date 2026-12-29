# Slurm Required Allocation Launch Placement — Supporting Notes

These notes hold privacy-safe evidence for the main entry. They do not add
rules.

## Observed case

The owner stated a cluster rule: job launches on the two clusters must run on
the allocation node (the `anode` node), not on a login node. The same rule
applies to launchers such as batch submit scripts and admin commands, and to
temporary loopback servers and their clients.

Checks on a login node:

- `squeue -h -u <user> --name=anode -t RUNNING -o "%i %t %M %N"` returned one
  RUNNING job for the user.
- `srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 --quiet hostname`
  printed the node that `squeue -j <job-id> -o "%N"` reported for the job. The
  login-node shell printed a different host name.
- `squeue --name=anode` matched running jobs for other accounts on the same
  cluster. `srun --jobid` attaches only to the job owner's allocation, so the
  lookup filters by user.
- In a non-interactive SSH command, `type anode` printed `not found`. A login
  shell resolved the helper from the user's local bin directory.
- On the other cluster, the user's `anode` job was PENDING with a partition
  configuration reason. The RUNNING lookup returned no row, so no allocation
  node existed for a launch at that time.

## Limits

- The verification checked the step host and the scheduler node. It did not
  submit a long-running job from the step.
- The `anode` helper is an owner tool, not part of the scheduler. Use
  `squeue` and `srun` directly in automation; the helper is for interactive
  attach and allocation start.
