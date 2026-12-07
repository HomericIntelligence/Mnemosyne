---
name: stale-install-registry-mismatch
description: "Diagnose and recover a late stage or migration job whose expensive step succeeded but whose registry-identity check failed with a per-install registry refusal. Use when a long-running stage or migration job has downloaded, copied, or synced its target and then fails at an identity, registry, or context-validation step with a 'not registered in this installation' refusal."
category: debugging
date: 2026-12-07
version: "1.0.0"
user-invocable: false
tags: [stale-install, registry, identity-validation, stage, recovery, deployment]
---

# Stale-Install Registry Mismatch

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Decide why a late stage or migration job fails after its expensive step succeeded, and which installation to use to finish it. |
| **Outcome** | Operational. One observed failure: a stage command refused at an identity step after a large download completed, because the retained invocation named a context that the owning installation's registry no longer lists. |
| **Verification** | observed-local: the failure text and the registry path named in the refusal were read directly from the stage log and the failure record; no live rerun was done. |

## When to Use

- A long-running stage, pull, or migration job has completed its expensive step (a large download, a copy, a sync) and then fails at a registry, identity, or context-validation step.
- The failure text says the received identity is not registered in the registry of the installation that owns the context.
- The registry path named in the failure points inside an older installation directory rather than the live one.
- The retained script or invocation for the job pins an install or context that is no longer the live installation, and the job aborts with a refusal instead of a progress error.

## Verified Workflow

### Quick Reference

```text
1. Read the refusal text. The registry path and the identity it names are the evidence.
2. Identify the installation that owns the registry path named in the refusal. Compare it with the live installation.
3. Confirm which installation owns the context (the live endpoint record, the running service process, or the service's own launch command).
4. Re-run the stage or seal command with the live installation's CLI and its own context.
5. Do not edit the retained invocation, the registry file, or a context path to force the old install to pass.
6. Confirm what the worker already did to the partial destination before re-running the expensive step.
```

### Suggested Approach

1. Read the refusal text. A registry refusal names the registry path and the identity it rejects. That is the self-describing witness: the path tells you which installation owns the context. Do not treat the refusal as a reason to retry the same invocation.
2. Identify the stale install. The registry path points inside a versioned install or release directory. That install is stale: it is no longer the installation the live service uses.
3. Confirm the live installation. Find the service that the live endpoint record or the running service process names, and read its launch command. The live install owns the context.
4. Run the stage with the live install. Use the live installation's CLI with the context that the live install owns. Re-running the same stale invocation cannot succeed: the registry is data of one installation, so the invocation is wrong for that install, not for the world.
5. Check the partial destination. A failed stage can have its partial destination removed by the worker. Confirm what remains before re-running the expensive step. Do not assume the download succeeded in place.

### Why the stale install refuses

The registry is data of one installation, not a shared global registry. A stale install's command reads only that install's registry. The context that was current at the old install is not in that registry, so the command refuses even when the context file and the install both look valid.

Patching the retained script, the registry file, or a context path to make the old install pass only masks the mismatch and hides the real recovery. The fix is the live install's command with its own context.

### Failure mode

A late stage failure with a registry refusal is an identity-validation failure, not a content failure. The expensive step may have already completed. A worker can remove the partial destination after a failed stage. The first symptom is the refusal; the missing or removed destination is the second.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | No failed approach was executed inside this session. The observed refusal is recorded as evidence, not a live failed attempt. | The session did not safely reproduce the approach further without re-running the whole stage. | State the limit honestly: do not claim that patch-or-retry was tried. The rule is to run the live install's command and confirm the destination before re-running. |

## Results & Parameters

### Configuration

No configuration is required. This lesson changes diagnosis, not parameters.

### Expected Output

- A stage command run with the live install exits 0, or fails on a named reason that is not the stale-install refusal.
- The partial destination is re-created or re-validated before the next step depends on it.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-lane deployment root | A stage job that aborted at an identity step after its download completed | The failure text and the partial-destination removal were read directly from the stage log. See [notes](stale-install-registry-mismatch.notes.md). |

## References

- [Python multi-environment install consolidation](python-multi-env-install-consolidation.md)
- [Registry load: isolate faults, skip and warn, keep refusals scoped](registry-load-isolate-faults-skip-warn.md)
