---
name: engine-prefault-numa-page-cache-stall
license: BSD-3-Clause
description: "Diagnose and relieve a serving engine whose startup stalls after weights load because ranks on one NUMA node cannot pre-fault a large host-memory table. Use when: (1) only some ranks never log the pre-fault completion line, (2) those ranks spin at 100% CPU for a long time, (3) the node is shared and its file cache is large, or (4) a fresh node starts the same job in minutes."
category: debugging
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags: [numa, page-cache, prefault, huge-pages, engine-startup, shared-node, fadvise, diagnosis]
---

# Engine Pre-Fault Stall From NUMA Page Cache

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Find why a serving engine stalls after weights load, and free the memory without root. |
| **Outcome** | Operational. Dropping the file cache of the big read-only files from inside the job let the pre-fault finish. |

## When to Use

- The engine pre-faults a host-memory table of tens of GB per rank (often with huge pages) on the NUMA node of the rank.
- Only the ranks pinned to one NUMA node never log the pre-fault completion line. Other ranks continue.
- Those ranks use 100% CPU for an hour or more.
- The node is shared. Free memory on that NUMA node is mostly page cache from other jobs.
- A fresh node starts the same job in minutes.

## Verified Workflow

### Quick Reference

```bash
# Per-NUMA free memory and cache (run in an overlapping step in the job).
numastat -m | grep -E 'MemFree|FilePages'
grep -E 'MemFree|^Cached|HugePages_' /proc/meminfo
ps -eo pid,etimes,pcpu,args --sort=-pcpu | head      # which ranks are CPU-bound
# Drop cache of big read-only files, no root (Python):
#   fd = os.open(path, os.O_RDONLY); os.posix_fadvise(fd, 0, 0, os.POSIX_FADV_DONTNEED)
```

### Suggested Approach

1. Check per-NUMA free memory and the CPU-bound ranks before you change anything else. Map each stalled rank to its NUMA node.
2. If the stalled node has little free memory and a large file cache, run `posix_fadvise(DONTNEED)` on the model weight files and the container image files from inside the job. This is read-only in effect and needs no root.
3. Watch for the pre-fault completion line on the stalled ranks.
4. Durable fix class: reserve or place the table per NUMA node, or document the free-memory requirement for shared nodes.
5. If the cache drop does not help, a different cause applies. Then test flags and cache variables.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Change engine flags or JIT-cache variables first | Retried with one variable changed. | These were not the cause. The retry cost 30 minutes. | Check per-NUMA free memory first. |

## Results & Parameters

```yaml
symptom: some_ranks_never_log_prefault_done, 100pct_cpu
check: per_numa_free_memory_and_file_cache
relief: posix_fadvise_dontneed_on_large_readonly_files
needs_root: false
durable_fix: per_numa_reservation_or_documented_free_memory_requirement
```

## References

- [Cgroup page-cache growth diagnosis](cgroup-page-cache-growth-diagnosis.md)
- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md)
