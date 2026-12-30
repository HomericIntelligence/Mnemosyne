# Capability Probe Environment Fidelity — Notes

Privacy-safe supporting evidence for the main skill. Source: a CI
infrastructure session in late 2026. Internal repository names, issue
identifiers, and host paths are removed.

## Failure mechanism

The guarded test module probed a namespace sandbox tool with a minimal bind
set:

```text
sandbox_tool --unshare-user --unshare-pid --unshare-net
    --ro-bind /usr /usr --proc /proc --dev /dev /usr/bin/true
```

The probe checked only the return code. On every host it failed, and the
module recorded "cannot create a user namespace in this environment".

The real cause was the dynamic loader:

- The test binary (`/usr/bin/true`) is dynamically linked.
- Its interpreter path (`/lib64/ld-linux-x86-64.so.2` on x86-64 Linux) was
  not inside the probe sandbox. The probe bound `/usr` only, and the host
  `/lib` and `/lib64` entries are symlinks into `/usr` on usrmerged systems.
- `execvp` returned ENOENT for the binary, the probe returned a nonzero
  status, and the module attributed the failure to user namespaces.

The real sandbox invocation bound the loader paths: it created `/lib` and
`/lib64` symlinks into the bound `/usr` tree. The probe did not.

## Verification evidence

Local reproduction on a host that permits unprivileged user namespaces:

- Probe as originally written: failed with `execvp ... No such file or
  directory`, exit status 1. User-namespace creation had already succeeded;
  the failure was the exec step.
- Same probe plus the loader symlinks: exit status 0.
- Guarded module after the fix: 4 tests passed locally; slowest test 0.17 s.
- Hosted CI run after the fix: the bare-host step reported the passing
  test-case count for the module (4 cases). Before the fix, the same step
  reported a module-level skip in every environment.

The fix pattern applied to the module:

1. Mirror the real sandbox's loader symlinks in the probe.
2. Decode the probe's stderr with replacement errors and include a bounded
   excerpt in the skip reason.
3. Keep the module-level skip fail-closed: a probe failure still skips, and
   the reason now names the real error.

## Why detection took several review cycles

- The skip reason named a plausible layer ("user namespaces"), and every
  environment reproduced the same reason, which read as environmental truth.
- The probe captured stderr but discarded it, so no artifact contained the
  real error.
- The first root-cause step that worked: rerun the probe command by hand with
  stderr visible. The exec error appeared immediately.

## Generalization limits

- Evidence comes from one tool family (namespace sandboxes with bind mounts)
  and one language ecosystem (Python test modules with module-level skips).
- The two rules generalize to any probe that constructs its own environment:
  capability probes, health checks, and availability gates.
- A probe that inherits the real invocation's environment by construction
  (same argv builder) does not need the fidelity rule, but still benefits
  from diagnostic preservation.
