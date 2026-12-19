---
name: parallel-compile-oom-mimics-header-syntax-error
license: BSD-3-Clause
description: "Diagnose false syntax errors in installed C++ headers during a parallel CUDA/nvcc build that runs under a scheduler or container memory limit. Use when: (1) a build fails in a template-heavy translation unit with parse errors inside a standard library header, (2) the same translation unit compiles alone with identical flags and headers, (3) the build launches one compiler per CPU under a fixed memory budget."
category: debugging
date: 2026-12-18
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - nvcc
  - cuda
  - compiler
  - parallel-build
  - cgroup
  - memory
  - oom
  - slurm
  - false-syntax-error
  - translation-unit
---

# Parallel Compile OOM Mimics a System Header Syntax Error

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Identify a resource-bound parallel compiler failure instead of a toolchain or header defect, then rebuild with a bounded compiler count. |
| **Outcome** | Operational. One translation unit failed inside an installed C++ header with syntax errors under a 32-way parallel build in a 96 GiB job. The same unit compiled alone with the same compiler, flags, and header bytes in about 14 s. The rebuild with 16 parallel compilers and 128 GiB completed. The failed job's `memory.events` was not captured, so the kill attribution is inferred from the single-unit pass and the memory arithmetic. |

## When to Use

- A parallel CUDA/C++ build fails with parse errors in an installed system or standard library header, for example `/usr/include/c++/.../tr1/bessel_function.tcc`: "closing brace of template definition not found" or "expected a ;".
- The errors appear in a template-heavy translation unit (CUDA kernel template instances, heavy generic code), while other files compile without errors.
- The build runs in a memory-limited batch job, container, or cgroup, and it uses `-j` equal to the CPU count.
- You must choose between a compiler/header version mismatch, a source defect, and a resource kill.
- The same file compiles cleanly when built alone, or on a different host with the same compiler and header versions.

## Verified Workflow

### Quick Reference

```bash
# 1. Get the exact compile flags from the build system (for CMake: flags.make
#    and the includes response file) and compile ONE failing unit alone.
nvcc <exact flags from the build> -c <failing-tu>.cu -o /tmp/tu.o
# Exit 0 and an object file -> the code and toolchain accept the input alone.

# 2. Compare the installed headers across hosts before blaming them.
md5sum /usr/include/c++/<ver>/tr1/bessel_function.tcc
dpkg -l 2>/dev/null | grep libstdc++-<ver>-dev   # or the platform equivalent

# 3. Bound compiler concurrency by the job memory limit and rerun.
cmake --build build -j 16 --target <target>      # e.g. 16 at 128 GiB, not 32 at 96 GiB
```

### Suggested Approach

1. Copy the compile line for the failing translation unit from the build tree. Include the response file with include paths and defines. Do not simplify the flags; a reduced command can hide the real input.
2. Compile that unit alone on the same toolchain as the job. A clean compile changes the hypothesis: the source, flags, and headers are valid without the parallel load.
3. Rule out header or toolchain skew before you change versions. Compare the header checksum and the compiler package version between the login host, a compute host, and the failed job's host when that host is known. In the observed case both tested hosts had the same header checksum and package version.
4. If the unit passes alone, measure the concurrency against the memory limit. A CUDA device front end (`cicc`) can use several GiB for one template-heavy unit, and peak values of 7-11 GiB are reported for large template code. `-j $(nproc)` with a fixed `--mem` can start more front ends than the cgroup allows.
5. Do not use `$(nproc)` as the build width in a batch job. Set an explicit `-j` that fits the job memory limit (for example, 4-6 GiB per compiler instance), or raise the job memory limit when the queue allows it.
6. Rerun the full build and keep the compile log. Success must include the previously failing unit and the final artifact.
7. If the job has already ended, read the kernel evidence when the platform kept it: a nonzero `oom_kill` counter in the job cgroup `memory.events`. Without that counter, state the kill as the inferred cause and keep the single-unit pass as the separating evidence.

Supporting commands, measurements, and the limit note are in [notes](parallel-compile-oom-mimics-header-syntax-error.notes.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | -------------- | --------------- |
| 1 | Read the standard-library error as a host-compiler mismatch and looked for a newer G++ to pair with nvcc. | The compiler and header package were the same versions that compiled the exact unit alone. The apparent defect was not in the header. | A syntax error inside a known-good installed header is not proof of a header defect. Isolate the unit first. |
| 2 | Treated the login-host single-unit compile as proof the full build was fine. | A single unit has no concurrent memory load; the full build still failed while many nvcc instances parsed template-heavy units. | Single-unit success separates the source from the execution context. It does not make the full build safe. |
| 3 | Launched `-j "$(nproc)"` (32 compilers) inside a 96 GiB job memory limit. | The compiler front ends exceeded the job memory budget during parsing and the build failed in a system header. | Cap parallel compiler count against the memory limit, not the CPU count. |

## Results & Parameters

### Configuration

```yaml
failed_build:
  parallel_compilers: 32     # derived from nproc
  job_memory: 96 GiB
  failing_input: CUDA template-instance translation unit
  reported_error: >-
    /usr/include/c++/11/tr1/bessel_function.tcc(492): error: closing brace of
    template definition not found ... 4 errors detected in the compilation of
    fattn-mma-f16-instance-ncols1_1-ncols2_32.cu

single_unit_probe:
  result: exit 0
  wall_time: about 14 s
  object_bytes: 657544
  header_md5_match_between_hosts: true

fixed_build:
  parallel_compilers: 16
  job_memory: 128 GiB
  result: COMPLETED
  elapsed: 00:08:39
```

### Expected Output

- A single-unit compile returns exit 0 and produces a nonempty object file while the full parallel build fails in a system header.
- The bounded rebuild completes the target and all shared libraries on the same toolchain and source revision.
- An `oom_kill` increment in the job cgroup memory events confirms the kill when the platform keeps that counter.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Shared GPU cluster | Single-GPU Slurm build job with CUDA 12.8.1 and GCC 11.4 on Ubuntu 22.04; 2026-10 | Build failed with system-header syntax errors at 32 compilers and 96 GiB; the same unit compiled alone in about 14 s; rebuild with 16 compilers and 128 GiB completed in 8m39s. See [notes](parallel-compile-oom-mimics-header-syntax-error.notes.md). |

## References

- [NVIDIA nvcc documentation](https://docs.nvidia.com/cuda/archive/12.8.1/cuda-compiler-driver-nvcc): host compiler and code-generation options.
- [cgroup-memory-limit-mimics-infinite-loop-hang.md](cgroup-memory-limit-mimics-infinite-loop-hang.md): a related memory-limited step with a hang instead of a false parse error.
- [slurm-step-memory-does-not-inherit-job-mem.md](slurm-step-memory-does-not-inherit-job-mem.md): job and step memory limits that bound parallel work.
- [slurm-memcg-oom-kills-cross-filesystem-copy.md](slurm-memcg-oom-kills-cross-filesystem-copy.md): another cgroup OOM signature in a Slurm job.
