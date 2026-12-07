---
name: two-party-live-test-inside-donor-allocation
license: BSD-3-Clause
description: "Run a live two-party validation across two time-limited batch allocations without either side expiring first. Use when: (1) a two-rank or two-node live gate needs one rank in each party's allocation, (2) one side's allocation is scarce and its walltime starts at job start, (3) the test needs an accelerator or a runtime the login node lacks, or (4) a lost registration still owns the control-job name and blocks a re-register."
category: tooling
date: 2026-12-07
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [slurm, srun, pyxis, container-image, nccl, distributed-test, live-validation, allocation-walltime, donor, rank-coordination, control-job, qos-cap]
---

# Two-Party Live Test Inside a Donor Allocation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Complete a live two-party gate before either time-limited allocation expires, and run the test with the runtime that the allocation provides. |
| **Outcome** | Operational. The scarce side starts its rank the moment its allocation begins and the peer joins on demand. The test runs inside the allocation with the site container image, because the host runtime lacks the accelerator stack. |

## When to Use

- Two parties must each hold one time-limited batch allocation, and the test needs one rank in each.
- One side's allocation is scarce (a group cap or a long queue) and its walltime starts at job start, so any wait burns the budget.
- The test needs GPUs or libraries that the login node does not have, but the site's container image does.
- A registration that lost its worker still owns the control-job name, and a re-register with different content is refused.

## Verified Workflow

### Quick Reference

```bash
# Donor side: start rank 0 the moment the allocation starts; never wait for the peer.
srun --jobid=<donor-job> --exact --overlap --nodes=1 --ntasks=1 \
     -w <donor-node> --gres=gpu:1 --cpus-per-task=4 --mem=32G \
     --container-image=<site-engine-image> \
     env MASTER_ADDR=<donor-eth0-ip> MASTER_PORT=5000 RANK=0 WORLD_SIZE=2 \
     python -c '<inline test payload>'

# Peer side: join on demand with the donor's address; the donor holds rank 0 open.
env MASTER_ADDR=<donor-eth0-ip> MASTER_PORT=5000 RANK=1 WORLD_SIZE=2 \
    python -c '<inline test payload>'
```

### Suggested Approach

1. Give the scarce side rank 0 and start it immediately at allocation start. A waiting peer costs nothing; a waiting allocation burns walltime. Reverse the roles when the peer holds the scarce allocation.
2. Run the test inside the allocation, not on the login node. A step in the allocation can request the accelerator and the site image with `srun --jobid=<allocation> --exact --overlap --gres=gpu:1 --container-image=<image>`. Check the runtime inside the image: the host interpreter can lack CUDA while the image has it.
3. Keep the payload inline (a base64 `python -c` string) when the two parties share no writable path. The payload must print its pass condition from every rank, not only exit 0; for an `all_reduce`, print the reduced value on each rank.
4. Expect a lost or drained registration to still own the control-job name. A re-register with different content is refused until the stale registration is deregistered. Either keep the donated shape or deregister first, then register.
5. Treat a group-cap queue as normal. Arm a waiter on the donor job, and start rank 0 the moment it leaves the queue. A peer job on another account or QOS is unaffected by that cap.
6. Confirm the node address that the allocation actually bound (`hostname -I`, then the interface the site documents), and use that address as `MASTER_ADDR`. Do not reuse an address from a previous allocation.

## Results & Parameters

### Configuration

- `srun --jobid=<allocation> --exact --overlap --nodes=1 --ntasks=1 -w <node> --gres=gpu:1 --cpus-per-task=4 --mem=32G --container-image=<site image>`: run one rank inside a batch allocation that the job already owns.
- `MASTER_ADDR`: the address of the node that holds rank 0, read from that node after the allocation starts. `MASTER_PORT`: a free port, for example 5000. `RANK` and `WORLD_SIZE`: fixed by the test plan.
- The payload is an inline base64 `python -c` string, so both sides run identical code without a shared writable path.

### Expected Output

- The scarce side starts its rank immediately when the allocation starts, before the peer joins.
- Both ranks print the pass condition; for an `all_reduce`, each rank prints the reduced value (for example `sum=3.0` with two ranks).
- The runtime check inside the image reports the accelerator stack, a CUDA build with one visible device per step; the host interpreter reports none.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Wait for the peer before starting rank 0 | The donor rank waited for the remote rank before connecting. | The 1 h allocation expired first; no reduction ran. | Start the scarce side immediately; let the peer join later. |
| Run the test with the host interpreter | The rank script ran with the node's system Python. | The host build had no CUDA and saw zero devices. | Run inside the site container image; the image had CUDA and one visible device per step. |
| Re-register over a lost registration with a longer duration | A new register reused the control-job name with different content. | The service refused it because the live registration still held that name. | Deregister the lost registration first, then register with the new shape. |
