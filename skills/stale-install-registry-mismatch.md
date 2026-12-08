---
name: stale-install-registry-mismatch
description: "Diagnose and recover a stage or launch command that refuses with a per-install registry refusal. Use when a stage, pull, or migration job fails at a registry, identity, or context-validation step with a 'not registered in this installation' refusal — or when the job dies immediately at CLI startup with exit 2 because its selector is the wrong form for the current CLI."
category: debugging
date: 2026-12-07
version: "1.1.0"
user-invocable: false
tags: [stale-install, registry, selector, identity-validation, stage, recovery, deployment]
---

# Stale-Install Registry Mismatch

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Decide why a stage or launch command fails with a registry refusal, and which command to run to finish it. |
| **Outcome** | Operational. Two observed failures with the same refusal class: a late stage failure after a large download completed (stale install), and a 9-second CLI startup failure (wrong selector form). Both were recovered by choosing the right command, not by patching the command or the registry. |
| **Verification** | observed-local: both failure texts and the registry paths named in the refusals were read directly from the stage logs; no live rerun was done. |

## When to Use

- A stage, pull, or migration job fails at a registry, identity, or context-validation step with a "not registered" refusal, and the failure text is the only witness.
- A stage command dies immediately at CLI startup (high exit code, exit 2, or equivalent) with a registry-identity refusal.
- The command is a rendered, retained, or automation-launched invocation pinned to an install or context that is no longer the live installation.
- The registry path named in the failure is the key evidence, and the identity it names is not enough to tell the two sub-causes apart on its own.

## Verified Workflow

### Quick Reference

```text
1. Read the refusal text. The registry path named is the evidence, not the failure wording.
2. Check the registry path in the refusal:
   - It points inside an older install or release directory → stale install (branch 1).
   - It is the live installation's registry and the file exists there → selector-form mismatch (branch 2).
3. Confirm which installation owns the context (the live endpoint record, the running service process, or the service's own launch command).
4. Branch 1 recovery: re-run the stage with the live installation's CLI and its own context.
5. Branch 2 recovery: fix the command's selector form for the current CLI — pass the exact registered absolute path or the rendered-job selector, never a bare deployment id as the path-selector argument.
6. Do not edit the retained invocation, the registry file, or a context path to force the old command to pass.
7. Confirm what the worker already did to the partial destination before re-running the expensive step.
```

### Suggested Approach

1. Read the refusal. A registry refusal names the registry path and the identity it rejects. That path is the self-describing witness: it tells you which install owns the registry. Do not treat the refusal as a reason to retry the same command.
2. Branch 1 — stale install. The registry path points inside a versioned install or release directory. That install is stale: it is no longer the installation the live service uses. The context file might be valid and the install might look current, but the registry it reads does not list the context, so the command refuses. Run the current installation's CLI with its own context. Re-running the stale invocation cannot succeed: the registry is data of one installation.
3. Branch 2 — selector-form mismatch. The registry path is the current install's registry, and the file it names is present there. The refusal is still a refusal, but the command's selector is the wrong form. Check what the current CLI accepts for the deployment selector: the exact registered absolute path, a lane shorthand, or a rendered-job deployment id. A bare deployment id passed as the path-selector argument is rejected as "not a registered deployment context" even when the file exists, and even when the registry lists it. Fix the selector in the command; do not patch the registry.
4. Confirm the live installation. Find the service the live endpoint record or the running service process names, and read its launch command. The live install owns the context.
5. Check the partial destination. A failed stage can have its partial destination removed by the worker. Confirm what remains before re-running the expensive step. Do not assume the download succeeded in place.

### Why the refusals happen

The registry is data of one installation, not a shared global registry. A stale install's command reads only that install's registry: the context that was current at the old install is not in that registry. A current install's command refuses a selector the CLI does not define, even when the file and registry are valid for that install.

Patching the retained script, the registry file, or the selector to make the command pass only masks the mismatch and hides the real recovery. The fix is the right command shape for the live installation.

### Failure mode

A stage command fails either late (after the expensive step completed — stale install) or immediately (at CLI startup — selector-form mismatch). The expensive step may have already completed. A worker can remove the partial destination after a failed stage. The first symptom is the refusal; the missing or removed destination is the second.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | No failed approach was executed inside this session. The observed refusals are recorded as evidence, not live failed attempts. | The session did not safely reproduce the approaches further without re-running the whole stage. | State the limit honestly: do not claim that patch-or-retry was tried. Run the right command for the right branch and confirm the destination before re-running the expensive step. |

## Results & Parameters

### Configuration

No configuration is required. This lesson changes diagnosis, not parameters.

### Expected Output

- Branch 1: a stage command run with the live install exits 0, or fails on a named reason that is not the stale-install refusal.
- Branch 2: the selector form is corrected, and the command exits 0 or fails on a named reason that is not the selector-form refusal.
- The partial destination is re-created or re-validated before the next step depends on it.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-lane deployment root | A late stage failure after its download completed; a 9-second CLI startup failure at a selector-form mismatch | Both failure texts and the registry paths named in the refusals were read directly from the stage and worker logs. See [notes](stale-install-registry-mismatch.notes.md). |

## References

- [Python multi-environment install consolidation](python-multi-env-install-consolidation.md)
- [Registry load: isolate faults, skip and warn, keep refusals scoped](registry-load-isolate-faults-skip-warn.md)
