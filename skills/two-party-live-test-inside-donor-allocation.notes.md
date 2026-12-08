# Notes: two-party-live-test-inside-donor-allocation

## Source

One live-validation session on a shared GPU cluster (2026-12-04 through 2026-12-07).
The gate was a two-user NCCL `all_reduce` between two parties, each holding one
exclusive 8-GPU node through a service-issued control job. All identifiers,
hostnames, addresses, image paths, and account names are generalized here.

## Timeline evidence

- A 1 h donor allocation expired before the peer rank connected; no reduction ran.
- A 2 h donor allocation expired while the peer rank was still waiting; the peer
  step was cancelled at the time limit.
- A 4 h donor allocation was purged before it started.
- An 8 h donor allocation queued behind a scheduler group cap (order of a few
  hundred nodes and ~1.5k GPUs group-wide); a waiter polled the job state every
  minute. The peer job on a different QOS was unaffected by that cap.
- Re-register attempts with a changed duration were refused while the lost
  registration still held the control-job name; deregistering the lost
  registration unblocked the next register.

## Runtime evidence

- Host interpreter on the donor node: CPU-only build, `cuda.is_available()` False,
  `device_count()` 0.
- Same node, inside the site container image via
  `srun --jobid=<job> --exact --overlap --nodes=1 --ntasks=1 -w <node>
  --gres=gpu:1 --cpus-per-task=4 --mem=32G --container-image=<site image>`:
  CUDA True, `device_count()` 1 per step.
- Container runtime: the scheduler's container spank plugin (Pyxis-style
  `--container-image` / `--container-mounts`) was present; `singularity` was not
  installed on the nodes; `enroot` 3.5.0.
- Node address discovery: `hostname -I` returned the site fabric address first;
  the documented interface carried a /32 address. That address is the
  `MASTER_ADDR` the peer uses.

## Test payload

Inline base64 `python -c` string; both parties shared no writable path:

```python
import torch, torch.distributed as dist
dist.init_process_group("nccl", init_method="env://")
rank, world = dist.get_rank(), dist.get_world_size()
torch.cuda.set_device(0)
t = torch.ones(1, device="cuda") * (rank + 1)
dist.all_reduce(t, op=dist.ReduceOp.SUM)
print(f"rank={rank} world={world} sum={t.item()}", flush=True)
dist.destroy_process_group()
```

Pass condition: both ranks print `sum=3.0` (world of 2), not merely exit 0.

## Related entries

- `lease-clock-starts-at-work-start`: why the allocation walltime starts at job
  start and how lost registrations revive.
- `agent-shell-inherits-scheduler-allocation`: clear inherited `SLURM_*`
  variables before launching a step into a named job.
- `cross-swarm-slurm-resource-collision`: diagnose a group-cap queue with the
  scheduler's own accounting before assuming a documented limit.
