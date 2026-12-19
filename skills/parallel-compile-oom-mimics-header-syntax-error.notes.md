# Notes: Parallel Compile OOM Mimics a System Header Syntax Error

## Evidence recorded 2026-10-18 on a shared GPU cluster

### Environment

- Toolchain: nvcc from CUDA 12.8.1; host compiler g++ 11.4.0 (Ubuntu 22.04.5);
  libstdc++-11-dev 11.4.0-1ubuntu1~22.04.3; CMake 3.31.8; public CMake project
  built with `-DGGML_CUDA=ON`, `CMAKE_CUDA_ARCHITECTURES=90`.
- Failed job: 32 CPUs, `--mem=96G`, build command
  `cmake --build build -j "$(nproc)" --target llama-server`.

### Failure output (system-header parse errors)

```text
/usr/include/c++/11/tr1/bessel_function.tcc(492): error: closing brace of template definition not found
/usr/include/c++/11/tr1/bessel_function.tcc(511): error: identifier "re" is undefined
At end of source: error: expected a ";"
At end of source: error: expected a "}"
4 errors detected in the compilation of "...fattn-mma-f16-instance-ncols1_1-ncols2_32.cu"
```

Only this translation unit failed; other files kept compiling. The job ended at 5m40s
with a failed build target.

### Isolation measurements

- Exact compile flags were taken from the CMake build tree (`CUDA_DEFINES`,
  `CUDA_FLAGS`, and `includes_CUDA.rsp`).
- Login-host single-unit compile with CUDA 12.8.1 and g++-11: exit 0, object file
  657544 bytes.
- Compute-host single-unit probe (one-GPU batch job, different host): exit 0,
  13.6 s wall time, object file 657544 bytes.
- Header checksum `/usr/include/c++/11/tr1/bessel_function.tcc`:
  md5 `79c7b722cf8e5135a96d12e1a660393b` on both tested hosts.
  Package version `libstdc++-11-dev:amd64 11.4.0-1ubuntu1~22.04.3` on both.
  The failed job's host header was not re-read after the fact.

### Fix and result

- Changed the job memory to 128G and the build command to
  `cmake --build build -j 16 --target llama-server`. The toolchain modules,
  source revision, and CMake configuration stayed the same.
- Rebuild ended with scheduler state `COMPLETED` in 8m39s and produced the
  executable plus shared ggml libraries.

### Limits

- The failed job's cgroup `memory.events` `oom_kill` counter was not captured before
  the job ended. The memory-cgroup OOM attribution is inferred from the single-unit
  success with identical inputs, the arithmetic of 32 compiler instances against a
  96 GiB limit, public reports of 7-11 GiB peak for a heavy `cicc` instance, and the
  success of the bounded rebuild.
- A transient host-specific fault cannot be excluded from the retained evidence.
