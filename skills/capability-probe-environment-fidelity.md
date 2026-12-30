---
name: capability-probe-environment-fidelity
description: "A capability probe that builds its own minimal environment can fail for reasons unrelated to the capability it probes, and the code attributes that failure to the capability. Use when a probe-based skip or feature-disable names a capability the real environment may provide, when the probe's bind or environment set is narrower than the real invocation's, or when a skip reason must name the layer that actually failed."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [probe, capability-detection, sandbox, false-negative, environment-fidelity, misattribution, stderr, diagnostics]
---

# Capability Probe Environment Fidelity

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Make a capability probe trustworthy: its environment must match the real invocation, and its failure reason must name the layer that actually failed. |
| **Outcome** | Successful. A sandbox test module skipped at module level with a misleading namespace reason in every hosted CI environment. The probe bound a narrower environment than the real invocation, so the test binary could not find its dynamic loader. After the probe fix, the module ran and passed in local and hosted runs. |

A capability probe answers one question: is capability X available? A probe
that builds its own minimal environment can fail before it tests X. The code
then reports "X unavailable" and disables the feature. The real failure was in
the probe's own environment.

Two rules prevent this misattribution:

1. **Probe-environment fidelity.** The probe must exercise the same bind,
   mount, and environment shape as the real invocation. A probe narrower than
   the real call produces false negatives.
2. **Diagnostic preservation.** Capture the underlying tool's stderr and exit
   status. Put them in the skip or failure reason. A return-code-only probe
   conflates "capability absent" with "probe environment broken."

## When to Use

- A probe-based skip or feature-disable names a capability that the target
  environment may actually provide.
- A test module skips in every environment with a reason that names the
  probed capability, for example "cannot create user namespaces".
- A probe command binds, mounts, or sets less environment than the real
  invocation.
- You review code that converts a probe return code into an availability
  verdict without recording the tool's diagnostics.
- A capability fails in a probe but works in the real invocation path.

## Verified Workflow

### Quick Reference

```python
# Wrong: return-code-only probe. The tool's error is discarded, and the
# reason names the probed capability.
result = subprocess.run(probe_argv, capture_output=True, check=False)
if result.returncode != 0:
    pytest.skip("the tool cannot create namespaces")  # misattributed

# Right: mirror the real invocation's environment; keep the tool's error.
result = subprocess.run(probe_argv, capture_output=True, check=False)
if result.returncode != 0:
    detail = result.stderr.decode("utf-8", "replace").strip()
    pytest.skip(
        f"probe failed (rc={result.returncode}): {detail[:200] or 'no stderr'}"
    )
```

Rule: **a probe reason must name the layer that failed.** If the reason names
the probed capability, show the underlying tool error that supports it.

### Suggested Approach

1. When a probe failure disables a feature, read the underlying tool's error
   first. Rerun the probe command by hand with stderr visible. A return code
   alone does not say which layer failed.
2. Compare the probe's environment with the real invocation's: bind mounts,
   environment variables, interpreter, and working directory. The probe must
   supply everything the real call supplies. A dynamically linked test binary
   needs its loader path, for example /lib64 on many Linux systems, inside
   the probe sandbox. A probe that binds only the application tree omits the
   loader and fails with an exec error.
3. When the failure is in the probe's own environment, fix the probe, not the
   feature. Mirror the real invocation's bind shape.
4. Preserve bounded diagnostics in the skip or failure reason. Decode with
   replacement errors and cap the length, so the reason stays log-safe and
   report-safe.
5. Keep the fail-closed path. When the capability is genuinely absent, the
   skip remains correct; the diagnostics make the decision auditable.
6. Re-verify in the environment that previously failed. The module or feature
   must run, not only skip with a new reason.

Define completion by evidence: the probe environment matches the real
invocation, the reason carries the underlying tool error, and the guarded
feature runs in the environment that previously failed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Accept the skip reason at face value | Reviews and CI logs accepted "cannot create a user namespace" for a confinement module across several environments and review cycles | The reason named a layer, but no evidence supported it; the probe discarded the underlying tool error with a return-code-only check | A skip reason without the underlying tool error is a hypothesis. Preserve the error before you believe the reason |
| Probe with a minimal environment | The probe bound only the application tree and ran a small test binary | The binary is dynamically linked; its loader path was absent inside the probe sandbox, so exec failed before the probe tested the namespaces | Align the probe environment with the real invocation. A narrower probe fails for unrelated reasons |
| Treat a nonzero return code as the capability verdict | The probe returned False for any nonzero exit status | The exit status also covers probe-environment errors, loader errors, and argument errors | Capture stderr and exit details. Distinguish a probe-environment failure from a capability failure |

## Results & Parameters

### Configuration

```python
# Probe argv that mirrors the real invocation's bind shape. The example adds
# the loader symlinks that the real sandbox also creates.
probe = [
    sandbox_tool,
    "--unshare-user", "--unshare-pid", "--unshare-net",
    "--ro-bind", "/usr", "/usr",
    "--symlink", "usr/lib", "/lib",
    "--symlink", "usr/lib64", "/lib64",
    "--proc", "/proc",
    "--dev", "/dev",
    "/usr/bin/true",
]
```

- Keep the probe's namespace and bind options identical to the real
  invocation where they decide availability.
- Cap preserved diagnostics, for example 200 characters, and decode with
  `errors="replace"`.

### Expected Output

- A probe failure reason quotes the underlying tool error, so the reason names
  the failed layer.
- A genuine capability absence still skips or disables, fail-closed, with the
  tool error as evidence.
- The guarded feature runs in every environment that provides the capability.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python CI-verified test suite | A namespace confinement module skipped at module level in every hosted CI environment with a user-namespace reason. Root cause: the probe omitted the loader paths. After the fix, the module ran and passed locally and in a hosted run | [notes](capability-probe-environment-fidelity.notes.md) |

## References

- [Probe tool availability by invocation](sandbox-tool-availability-invocation-probe.md) — probe by invocation across every interface, not by inspection; a different failure mode
- [Typed-boundary cause diagnostic on exit](typed-boundary-cause-diagnostic-on-exit.md) — keep the initial cause when a boundary reports one fixed message; the same cause-preservation principle applies to probe reasons
