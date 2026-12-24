---
name: cgroup-page-cache-growth-diagnosis
license: BSD-3-Clause
description: "Explain and bound a monotonically growing file-cache or page-cache memory metric for a job or cgroup, and release clean file cache when shared memory pressure causes OOM kills. Use when: (1) a dashboard shows file cache growing with uptime, (2) you must state whether growth is benign and what makes it reduce, (3) you suspect an application cache leak, (4) a shared job cgroup reaches memory.max or OOM-kills co-located processes during a large read-only file load, or (5) you need to drop named file cache without host root."
category: debugging
date: 2026-12-21
version: "1.1.0"
user-invocable: false
verification: verified-local
tags:
  - cgroup
  - page-cache
  - file-cache
  - memory-accounting
  - monitoring
  - grafana
  - memory-leak
  - slurm
  - fadvise
  - drop-caches
  - oom-kill
  - shared-cgroup
  - read-only-files
---

# Cgroup Page-Cache Growth Diagnosis

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-21 |
| **Objective** | Decide whether a growing file-cache metric for a job or service is a defect, state its bound and relief mechanism, and release named file cache when shared cgroup pressure causes OOM kills. |
| **Outcome** | Successful. The metric was traced from the dashboard panel to the cgroup v2 `memory.stat` `file` counter of the job. The growth was reclaimable kernel page cache charged to the job, not an application cache. A second verified case used per-file `posix_fadvise(POSIX_FADV_DONTNEED)` during a large read-only load to release charged file cache when a node-wide drop was not permitted. |
| **Verification** | verified-local on a shared batch-scheduled cluster with cgroup v2 and dashboard-backed job rollups. |

## When to Use

- A monitoring dashboard shows a memory series named `file cache` (or page cache) for a long-lived job or service. The series grows with uptime and does not come down on its own.
- A person asks why the cache is so large, whether it has an upper bound, and how it reduces.
- You suspect an application-managed cache, but a search for `filecache`, cache directories, or eviction settings finds no such component.
- You must decide whether the observation is benign or a case of internal growth that needs investigation.
- A shared job cgroup reaches `memory.max` or its `memory.events` `oom_kill` count rises during or after a large read-only file load (for example model weights or a checkpoint), and co-located worker processes are killed.
- You must release clean page cache for named files from inside the job or container because `/proc/sys/vm/drop_caches` is not writable.
- `Cached` in `/proc/meminfo` or `memory.stat` `file` stays high while `Shmem` or mlocked pools are large, and you must separate reclaimable file cache from shared pools.

Do not use this entry for these intents:

- Application-level caches that an application must evict itself, for example an in-process LRU or the prefix KV cache of an inference engine.
- GPU or accelerator memory growth.

## Verified Workflow

### Quick Reference

Trace the metric to its kernel source before you diagnose:

```bash
# 1. In the dashboard definition, find the series and its query column.
grep -n '"File cache"' <dashboard>.json
#    -> the panel query shows a rollup column, for example memory_file_bytes.

# 2. In the collector source, resolve that column to its kernel counter.
grep -rn 'memory_file_bytes' <collector-source>
#    -> typically: stat.get("file") from the job cgroup memory.stat (cgroup v2).

# 3. On the node, read the job cgroup directly. Get the path from /proc/<pid>/cgroup.
grep -E '^(file|anon|shmem|sock|slab) ' /sys/fs/cgroup/<job-cgroup>/memory.stat
cat /sys/fs/cgroup/<job-cgroup>/memory.current /sys/fs/cgroup/<job-cgroup>/memory.max
cat /sys/fs/cgroup/<job-cgroup>/memory.events
```

To release clean page cache for named readable files from inside the job, without host root:

```python
import os
for path in ("<read-only-file-1>", "<read-only-file-2>"):
    fd = os.open(path, os.O_RDONLY)
    try:
        os.posix_fadvise(fd, 0, 0, os.POSIX_FADV_DONTNEED)
    finally:
        os.close(fd)
```

Decision rule: `file` is page cache that the kernel charged to the cgroup by first touch.
On cgroup v2, `file` includes `tmpfs` and shared memory. Reclaimable file cache is
`file - shmem`, not raw `file`. Only `memory.max` bounds the total, as one component of
`memory.current`. Clean file pages reduce when the kernel reclaims them because anonymous
memory, shared pools, or host pressure needs the space.

### Suggested Approach

1. Identify what the series counts. A dashboard label is product vocabulary, not kernel
   semantics. Follow the chain: label -> query column -> collector field -> kernel
   counter. On cgroup v2 job rollups, a label of `file cache` or `page cache` maps to
   `memory.stat` `file` in almost all cases.
2. Explain the growth drivers. The kernel charges a cached page to the cgroup whose
   process touched the file first. A long-lived job that reads state, records, and model
   or configuration data accumulates charge. The dominant monotonic driver is the job's
   own log files: each appended byte passes through the page cache and stays charged to
   the job. Large read-only files such as model weights or checkpoints also charge the
   cgroup by first touch. The kernel keeps clean pages while free memory exists. This
   growth is the use of spare memory, not a leak until the cgroup limit is near.
3. State the bound. There is no dedicated file-cache limit. `file` is one component of
   `memory.current`, and `memory.max` bounds the total. The job's scheduler memory
   request (for example the `--mem` directive of a batch allocation) usually sets this
   value. When a cgroup holds several worker processes, all of their anonymous, shared,
   mlocked, and file charges share the same limit. The OOM killer can kill any process
   in the cgroup, not only the process that read the files. Report the actual value of
   `memory.max` to the requester.
4. State the relief mechanism. Clean page cache is the first reclaim victim when the
   allocation comes near `memory.max` or when the host has memory pressure. Dirty pages
   become reclaimable after writeback. Deletion or truncation of the charged files (log
   rotation with cleanup) frees the pages at the next eviction. A job restart starts a
   fresh cgroup; the old charges move to the parent cgroup and are reclaimed when the
   files are deleted or no longer referenced. To force reclaim without a restart on
   cgroup v2, write a byte count to `memory.reclaim` of the job cgroup when permitted.
   A node-wide `drop_caches` write is a blunt instrument that needs host privilege and
   is often denied inside a container or job step. When the cache comes from named
   readable files, open each file read-only and call
   `posix_fadvise(fd, 0, 0, POSIX_FADV_DONTNEED)` from inside the allocation. This needs
   no host root and drops only the clean pages of those files. Repeat it during a long
   load because later reads charge new pages. See
   [engine-prefault-numa-page-cache-stall](engine-prefault-numa-page-cache-stall.md) for
   the same relief on a NUMA pre-fault stall.
5. Measure file cache separately from shared memory. In cgroup v2 `memory.stat`, `file`
   includes `tmpfs` and shared memory; subtract `shmem` to get reclaimable file cache.
   In `/proc/meminfo`, when `Cached` includes `Shmem`, subtract `Shmem` to see the
   file-cache change. `fadvise` does not free anonymous pages, mlocked memory,
   shared-memory pools (`Shmem`), or dirty pages. Confirm the change with `file - shmem`
   and check that `memory.events` `oom_kill` stops increasing.
6. Give the decision boundary. Treat the growth as benign when `oom` and `oom_kill` in
   `memory.events` stay at zero, anonymous and shared pools stay stable, and traffic or
   a deployment explains the file-read or log-write rate. Investigate when OOM events
   increase, when anonymous, shared, socket, or slab memory grows with request pressure,
   or when the file cache leaves little headroom under `memory.max`. When `oom_kill`
   rises while `file - shmem` is large, release named file cache with `fadvise` and
   re-check `memory.events` and `memory.current` before you change engine memory flags
   or restart workers. If `file - shmem` stays low and OOM kills continue, the cause is
   non-reclaimable memory or an undersized limit.
7. Do not prescribe an application cache-eviction setting, a cache-size configuration, or
   a periodic restart as the fix for a cgroup `file` charge. None exists because no
   application cache is involved. Change an identified driver only when investigation
   shows one, for example an unjustified log verbosity.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Searched the service source for the application cache behind the metric: `filecache`, `file_cache`, cache-directory variables, and eviction settings. | No application cache existed for the series. The only matches were unrelated vendor patches. | A dashboard label that names a cache need not map to any application component. Resolve the series to its collector field and its kernel counter first. |
| Attempt 2 | Looked for the upper bound and eviction policy of the cache in the service configuration and job templates. | No bound or policy existed there. Nothing in the repository wrote a reclaim control. | For a cgroup `file` charge, the effective bound is the job cgroup `memory.max`, and the relief is kernel reclaim. The service configuration surface is the wrong place to look. |
| Attempt 3 | Classified the monotonic growth itself as a leak that needs a restart or a code fix. | The counter only records pages the kernel kept while memory was free. The series drops again when pressure arrives, so the growth has a benign kernel explanation. | Test the kernel-accounting hypothesis before the leak hypothesis. OOM counters and the anonymous-memory trend, not the file-cache trend, decide the verdict. |
| Attempt 4 | Wrote `1` to `/proc/sys/vm/drop_caches` from inside the job to clear the cache. | The write returned `Permission denied`; the node-wide sysctl write needs host privilege that the container or job step does not have. | Use per-file `posix_fadvise(DONTNEED)` from inside the allocation for named readable files. |
| Attempt 5 | Compared raw `/proc/meminfo` `Cached` before and after a cache drop and concluded the drop had no effect. | `Cached` included long-lived `Shmem` and mlocked shared pools, so the shared-pool value hid the reclaimable file-cache reduction. | Subtract `Shmem` from `Cached`, and `shmem` from cgroup `file`, when you measure file cache. |

## Results & Parameters

### Configuration

Cgroup v2 files of the job cgroup to read:

```text
memory.stat        # file, anon, shmem, sock, slab (or slab_reclaimable + slab_unreclaimable)
memory.current     # current total charge
memory.max         # the effective bound for the job
memory.events      # oom, oom_kill counters; the real pressure signal
memory.reclaim     # write-only: requested targeted reclaim in bytes
```

Counter meanings:

- `file`: page cache, charged to the first-toucher cgroup. Includes `tmpfs` and shared
  memory on cgroup v2. Reclaimable file cache is `file - shmem`.
- `shmem`: shared memory and `tmpfs` pages. Not released by `fadvise`.
- `anon`: process heap and stacks. Not reclaimable. The leak signal.
- `sock`: kernel memory for network sockets. Grows with request pressure.
- `slab`: kernel object memory, partly reclaimable.

Targeted page-cache relief:

```yaml
page_cache_pressure_relief:
  detect: "memory.events oom_kill rise; memory.current near memory.max; large file - shmem"
  targeted_drop: "posix_fadvise(fd, 0, 0, POSIX_FADV_DONTNEED) on named readable files from inside the job"
  repeat: "during long reads because later pages are charged again"
  verify: "cgroup memory.stat file - shmem; /proc/meminfo Cached - Shmem when Cached includes Shmem; memory.events oom_kill"
  does_not_free: [anonymous, mlocked, shmem_or_tmpfs_pools, dirty_pages]
  host_root_alternatives: [memory.reclaim, drop_caches]
```

### Expected Output

- A verdict in one line: benign page-cache charge, or internal growth, with the counter
  evidence for each verdict.
- The bound: the value of `memory.max` for the job, and the share of `memory.current`
  that `file` holds.
- The relief statement: automatic kernel reclaim, plus the concrete manual options
  (file deletion or rotation with cleanup, `memory.reclaim`, or a planned restart) and a
  condition for each.
- The watch items: `memory.events` OOM counters, the trend of `anon`, `shmem`, `sock`,
  and `slab`, and the file-read or log-write rate compared with traffic.
- For the pressure case, `file - shmem` decreases after targeted `fadvise`, `oom_kill`
  stops increasing, and shared or anonymous pools stay unchanged.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A batch-scheduled inference-serving control plane on a shared cluster | Operator question about a dashboard `File cache` series that grew on a long-lived gateway-role job | See [notes](cgroup-page-cache-growth-diagnosis.notes.md). |
| A shared batch-scheduled inference cluster with cgroup v2 | Two co-located serving engines reached the cgroup limit during a large read-only checkpoint load; per-file `POSIX_FADV_DONTNEED` from inside the job released the excess file cache while a node-wide `drop_caches` write was denied | See [notes](cgroup-page-cache-growth-diagnosis.notes.md). |

## References

- [The kernel documentation: Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [slurm-job-content-attribution](slurm-job-content-attribution.md)
- [Engine pre-fault stall from NUMA page cache](engine-prefault-numa-page-cache-stall.md)
- [Slurm memcg OOM kills cross-filesystem copy](slurm-memcg-oom-kills-cross-filesystem-copy.md)
