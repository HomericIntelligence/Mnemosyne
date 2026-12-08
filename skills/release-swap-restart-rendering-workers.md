---
name: release-swap-restart-rendering-workers
description: "Restart long-lived deployment workers after a release-pointer swap before diagnosing their failures. Use when (1) a rollout flips the release pointer but a standing worker service keeps running from the previous installation, (2) child jobs a worker submits keep failing against the old installation even though the pointer moved, (3) a failed stage's completed artifact must be reused instead of re-fetched, or (4) a credential-lifecycle finish fails with an operation-changed error."
category: tooling
date: "2026-12-08"
version: "1.0.0"
user-invocable: false
tags: [release, deploy, worker, restart, pointer, symlink, staging, resume, credential]
---

# Release Swap: Restart the Workers That Render Child Jobs

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-08 |
| **Objective** | Make a release-pointer swap take effect for standing worker services, and reuse work a crashed stage left behind. |
| **Outcome** | Operational — swap/restart recipe and resume check documented. |

A deployment that selects its release through a pointer (a `current` style symlink or
a version record) has two layers that a pointer flip does not join:

1. The **pointer** — what a *newly started* process resolves.
2. The **running worker** — a long-lived service process that bound its
   installation, environment, and context at startup. It renders child jobs
   (staging scripts, verification steps, submissions) from that in-memory
   binding.

After the pointer moves, every child job the standing worker renders still
resolves the **previous installation**. The failure repeats until the worker
restarts. Reading the pointer again, re-running the failing child, or fixing
the child's arguments cannot help — the parent's binding is the problem.

## When to Use

- A rollout swapped the release pointer, but a standing worker service kept
  running across the swap.
- A child job of that worker fails with an error panel that names the
  **previous installation's** paths or registry — while the same command,
  run fresh from the new installation, works.
- The worker's configuration lives in memory (a bound context resolved once
  at startup), and a re-validation only re-checks identity consistency; it
  never reloads the release.
- A stage failed and the operator must decide whether to re-run it from
  scratch.

## Verified Workflow

### Quick Reference

```bash
# Which installation does the failing child job's error name?
# The error panel or refusal text embeds the resolved install path.
# If it names the previous install: restart the worker, do not patch the child.

# After the restart, confirm the new worker binds the current pointer:
squeue -u <service-principal> | grep <worker-job-name>
scontrol show job <new-id> | grep -i command   # expect the current install path
```

### Suggested Approach

1. **Confirm the child names the old install.** Child jobs inherit the
   parent worker's rendered environment (path, interpreter, context). A
   refusal whose text embeds the previous installation's registry or lib
   path is the signature of a stale parent binding, not a child bug.
2. **Flip the pointer first, then restart the worker.** The restart order
   matters: a worker relaunched before the pointer flip re-binds the old
   release and repeats the failure. Verify the pointer resolves to the new
   release (`readlink` the `current` symlink or read the version record)
   before any relaunch.
3. **Restart through the owner of the worker.** The keeper, operator, or
   supervisor that launched the worker owns its relaunch. A plain cancel is
   correct only when the owner relaunches automatically; otherwise start the
   worker from the current installation explicitly, with the same job shape
   (name, partition, account, log path) as the standing one.
4. **Before re-running a failed stage, check whether its artifact survived.**
   Failure cleanup is a live-process behavior: a worker that dies from a
   crash (out-of-memory, node loss) before its cleanup step leaves the
   staged artifact in place. A resume or verify path over the surviving
   artifact skips the expensive re-fetch. Re-fetch from scratch only when
   the artifact is absent or its seal does not verify.
5. **Re-bind identity evidence after the swap.** If the worker publishes
   records that carry install identity (digests, manifests), verify they
   match the new release after the restart.

### Sizing note for the restart

A worker that died mid-admission may have been under-sized for its largest
step. When relaunching manually, set an explicit memory reservation that
covers the biggest in-process operation (for example streaming and hashing a
multi-gigabyte artifact), so the restart does not die one step later.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Re-run the failing child job after flipping the pointer | Re-submitted the same stage while the standing worker was still up | The worker rendered the child from its in-memory binding of the previous installation; the child failed identically | The pointer flip alone changes nothing for a running process; restart the worker first |
| Patch the child job's arguments or selector form | Rewrote the rendered child invocation to reference the new installation directly | The parent re-renders every child from its bound context on the next claim; the patch did not survive | Fix the parent's binding (restart under the current pointer), not the rendered child |
| Re-fetch a staged artifact from scratch after a worker crash | Assumed a failed stage invalidates its download | The crash happened before the cleanup step, so the sealed artifact survived; the resume path verified it and skipped the re-fetch | Cleanup runs from a live process only; check for a surviving sealed artifact before re-doing hours of work |
| Trust a validation pass that imported the source tree | Reproduced the child's validation against the source checkout | The source tree and the built package carried different schema versions, so local validation disagreed with the packaged validation | Validate against the installed package the child will run, not the working tree |

## Results & Parameters

### Configuration

```yaml
release_pointer: <current-symlink or version record>
worker_job: <standing worker job name and id>
worker_binding: "resolved at process start; revalidate() checks identity, never reloads the release"
child_signature: "refusal text embeds the previous install's paths"
restart_order: [verify pointer -> cancel/start worker -> confirm job command names the current install]
resume_check: "sealed artifact present and digest-verified -> skip re-fetch"
memory_floor: "explicit reservation >= largest in-process artifact operation"
```

### Expected Output

- A restarted worker whose rendered child jobs resolve the current
  installation; the previously failing stage completes.
- A staged artifact reused through the resume path instead of a re-fetch.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An LLM-serving deployment with a symlinked release pointer and a standing pull/stage worker | A pointer swap left the worker bound to the retired install; its stage jobs kept refusing against the old registry, and three completed 626 GB-class downloads were discarded before the restart; the crash that followed preserved one sealed tree, which the resume path reused without a re-fetch | [notes.md](./release-swap-restart-rendering-workers.notes.md) |

## References

- [cutover-stop-previous-release-daemon](cutover-stop-previous-release-daemon.md) — stop the previous release's daemons through a release-pinned stop at cutover.
- [supervisor-restart-trigger-vanished-worker](supervisor-restart-trigger-vanished-worker.md) — make a supervisor relaunch workers whose job vanished, and recover their claims.
- [deployed-version-runbook-goal-feasibility](deployed-version-runbook-goal-feasibility.md) — check that an operator step can reach its terminal goal on the deployed release.
