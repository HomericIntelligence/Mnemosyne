---
name: rendered-artifact-paths-bind-at-runtime
license: BSD-3-Clause
description: "Bind the paths of a rendered long-running artifact at run time, and never bake an absolute path that a later phase moves. Use when: (1) an artifact rendered once runs across software upgrades and its steps are refused because a baked path is no longer present or registered; (2) the artifact writes or reads state in a directory whose name is derived after rendering (for example a fallback identity), so the render-time guess is wrong; (3) the entry point follows a stable current link while the baked context path does not; or (4) you must decide whether a daemon, supervisor, or step command binds its paths at render time or at run time."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [rendered-artifact, path-binding, runtime-binding, daemon, upgrade, stable-link, single-source-of-truth, re-registration]
---

# Rendered Artifacts Bind Paths at Run Time

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep a rendered, long-running artifact working across upgrades and derived identities, by binding its movable paths at run time. |
| **Outcome** | Operational. Two refusal signatures of one class (a baked registry path refused after a client upgrade; a missing state file in a derived holder directory) were removed by run-time binding. Verified by unit tests and code review. |

## When to Use

- A daemon, supervisor, or step command is rendered once and runs across software upgrades. After an upgrade, its steps are refused because a baked absolute path no longer exists, or the new reader does not recognize it.
- The artifact writes or reads a credential or state file in a directory whose name is decided after rendering (for example a fallback identity slug). The directory guessed at render time is not the directory the run uses.
- The artifact entry point resolves through a stable link (for example `<client>/current`) that the installer moves on upgrade, while a baked registry or context path points inside a version root that a later prune deletes.
- You review a renderer that writes absolute paths into a long-lived command, and you must choose render-time or run-time binding.

Do not use this entry when the failure is a stale working directory inherited from a deleted workspace. That case has its own entry:
[daemon-cwd-inheritance-breaks-later-jobs](daemon-cwd-inheritance-breaks-later-jobs.md).

## Verified Workflow

### Quick Reference

```text
A rendered, long-running artifact must not hold a path that a later phase moves.

  1. Entry point and registry: bake only the stable alias or the selector.
     Resolve the concrete path on every run. The entry point and its registry
     must resolve through the same alias.
  2. State directory: if its name is derived after rendering, bind the argument
     at launch from the artifact's own run-time state (its work directory).
     The writer and the reader of the state file share one source of truth.
  3. Validate shape at render time only (dangling flags, empty values).
     Never resolve a movable path at render time.
  4. A running daemon keeps the artifact it started with. Only a re-render or
     a re-submit adopts the new binding. State this in the acceptance criteria.
```

### Suggested Approach

1. **List every absolute path in the rendered command.** Ask for each path: can a later phase move it? An upgrade prunes a version root, or a name derived after rendering changes the directory. If yes, do not bake it.
2. **Bind movable paths at run time.** Resolve the entry point and its registry through the same stable alias on every run, so an upgrade cannot separate the two. When the directory identity is decided after rendering (for example a fallback holder slug), bind that argument at launch from the daemon's own work directory. The key writer and the key reader then share one directory by construction.
3. **Keep render-time validation to shape.** Reject a dangling option (for example a `--key-dir` flag with no value) or an empty value at render time, so a malformed command refuses one launch and does not stop a running component. Do not resolve a version-root path or a derived directory at render time.
4. **State the rollout limit.** A running daemon keeps the artifact its control job started with. A re-rendered artifact takes effect only after a re-register or a control-job re-submit. Write this limit into the acceptance criteria and into the compatibility record.
5. **Test the binding, not the constant.** Drive the rendered artifact through a fake process seam. Assert the bound argument list and that the state file lands in the bound directory. A test that pins a constant value does not fail when the binding is removed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Bake the resolved registry path at render time | The renderer wrote the absolute context path of the install that rendered it | After the client upgrade, the entry point followed the `current` link but the baked path did not. Every step was refused as not registered | Bake only the stable alias or the selector, and resolve on every run |
| Bake the render-time owner directory as the state directory | The renderer wrote the owner directory it guessed | The registration ran in a directory derived after rendering. The step read a directory the daemon never wrote and was refused for a missing state file | Bind the directory argument at launch from the daemon's own work directory |
| Retry the refused step | The refused step was retried unchanged | The refusal is deterministic. The retry reproduces it | Fix the binding, then re-render or re-submit. Do not retry a refused launch |

## Results & Parameters

### Configuration

```yaml
rendered_artifact_paths:
  entrypoint: stable alias, resolved on every run
  registry: same alias as the entrypoint, or the registered selector
  state_dir: bound at launch from the daemon's own work directory
  render_validation: shape only (dangling flags, empty values)
  rollout: running daemon keeps its artifact; re-submit adopts a new render
```

### Expected Output

- After an upgrade, an existing long-running artifact launches steps without a re-render.
- The state file is written to and read from the same directory by construction.
- A malformed command refuses one launch with a bounded message and stops no running component.
- A binding test fails when the binding is removed.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production donation and daemon system | Live incident, Dec 2026 | Two refusal signatures of one class: a baked registry path refused after a client upgrade, and a missing state file in a derived holder directory. Both were fixed by run-time binding. Verified by unit tests and code review, not yet by a production restart. See [notes](rendered-artifact-paths-bind-at-runtime.notes.md). |

## References

- [daemon-cwd-inheritance-breaks-later-jobs](daemon-cwd-inheritance-breaks-later-jobs.md) — a different branch: a stale working directory inherited from a deleted workspace.
- [stale-install-registry-mismatch](stale-install-registry-mismatch.md) — diagnosis of a registry refusal on a retained command.
