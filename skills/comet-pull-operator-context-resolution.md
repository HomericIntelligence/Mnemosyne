---
name: comet-pull-operator-context-resolution
license: BSD-3-Clause
description: "Register a model with `comet pull` in an operator environment: pass the registered deployment-context path (not a checkout copy) and check the slug the source will derive before you submit. Use when (1) you are registering a model from a checkpoint directory or a remote registry repo with the operator CLI, (2) the default production lane does not resolve in your shell, or (3) a pull submits but the stage step fails."
category: tooling
date: 2026-12-08
version: "1.0.0"
user-invocable: false
tags: [comet, pull, deployment-context, slug, operator-cli, registration]
---

# Comet Pull: Operator Context Resolution and Slug Derivation

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-08 |
| **Objective** | Register a model through the operator CLI without submitting a doomed or wrong-named pull. |
| **Outcome** | Operational. The pull path is documented end to end; the selector failure mode is recorded. Full end-to-end pull execution was not completed in the source session. |

## When to Use

- You are about to run an operator `comet pull` (or any operator mutation command that resolves a deployment context) in a shell where the default production lane does not resolve.
- A pull submitted quickly but the stage step fails, and you suspect the environment rather than the model.
- You are about to pull a variant cookbook that shares an already-registered checkpoint, or a source whose basename differs from the model name you want to register.

## Verified Workflow

### Quick Reference

```bash
# The ONLY reliable selector: the registered context file, by canonical path.
# The global flag precedes the subcommand.
comet --deployment-context "$(readlink -f <registered-context-yaml>)" pull <source>

# Status and other read-only operator commands take the same flag.
comet --deployment-context "$(readlink -f <registered-context-yaml>)" status
```

The registered context path lives under the operator install (server-side site-packages), the same family used by read-only operator CLIs. Do not pass a checkout copy of a deployment-context YAML: a checkout copy is not a registered context and is rejected. Do not rely on the default `prod` lane; it does not resolve in a normal operator environment.

### Suggested Approach

1. Check whether the source will become a model you actually want. Derive the slug before you submit:
   - Checkpoint directory: the slug is the directory basename, lowercased, with non `[a-z0-9.]` characters collapsed to `-`.
   - Remote registry repo: the slug is the repository basename, with the same normalization.
   If the derived slug will not be the model name you want to register, do not submit. A variant cookbook (for example a `-vllm` revision family) that shares an already-registered checkpoint cannot be pulled as a distinct model; the pull registers the checkpoint's slug, not the variant's.
2. Resolve the registered context explicitly. Use the registered context file under the operator install, canonicalized once with `readlink -f` and reused for the session. A checkout copy is not registered and is refused. The default lane resolves to nothing and produces a stage-stage failure, not a CLI refusal.
3. Check two refusal classes before you submit:
   - Legacy destination: if the legacy model store already contains the derived slug, the pull is refused with a legacy-destination refusal. This is an admin action, not a selector failure: do not move or delete the legacy destination; report it.
   - Destination exists: an already-registered destination at the same name is a terminal refusal; do not submit again.
4. Submit with `--deployment-context`. A pull that submits cleanly but fails later is almost always a selector problem, not a model problem: the stage job fails with a canonical-absolute-path error for `weights_path`, because the resolved context could not supply a canonical weights location. Do not re-run blindly; fix the context first.
5. Verify after submission. Do not re-submit against a busy worker or against the default context. Poll the pull status for the definitive verdict (incomplete, rejected, or complete); do not conclude a failure from an early "pending" or from a stage log that is missing.

### Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------ | -------------- | ------------- | -------------- |
| Default `prod` context on a pull | `comet pull <source>` with no `--deployment-context` in an operator shell | The CLI reported the default image check skipped and no lane resolved; every pull then died in the stage step with a `weights_path` canonical-absolute-path error | Register the pull with the registered context path passed as a global flag before the subcommand; a successful submission is not a success criterion |
| Checkout copy as `--deployment-context` | Passed a repo-side copy of the context YAML to the operator CLI | The CLI rejected it: the path is not a registered deployment context | Use the registered context file under the operator install, canonicalized once; a checkout copy is never a registered context |
| Variant cookbook pulled as a distinct model | Pulling the shared checkpoint directory of a `-vllm` variant cookbook, expecting a distinct variant registration | The derived slug is the checkpoint's basename, not the variant's; the pull would either register the wrong slug or be refused | Pull only sources whose derived slug is the model you want; leave variant cookbooks to an admin decision |
| Pull where an admin destination already exists | Submitted a pull for a model whose legacy destination exists | Refused by the legacy-destination check | Read the refusal, report it, and let the admin decide; never move the legacy destination |

## Results & Parameters

### Configuration

```yaml
selector:
  context: "$(readlink -f <registered-context-yaml>)"   # global flag, before the subcommand
  flag_placement: "comet --deployment-context <path> <subcommand>"
slug_derivation:
  checkpoint_dir: "basename, lowercased, non [a-z0-9.] collapsed to '-'"
  remote_repo: "repository basename, same normalization"
enforcement:
  legacy_destination_refusal: "admin action; never move or delete the legacy destination"
  destination_exists_refusal: "terminal; do not resubmit"
  stage_weights_path_error: "selector defect, not a model defect; fix the context first"
```

### Expected Output

- The pull submits and its stage step completes, with the model registered at floor zero under the derived slug.
- A wrong-named or refused pull never enters the queue silently; the derived slug and the refusal classes are checked up front.
- A stage failure with a `weights_path` canonical-absolute-path error is treated as a selector defect and fixed at the context, not the model.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| LLM360/comet | operator shell, no default `prod` lane resolution, 2026-12-07; a full pull sweep that surfaced the selector failure and the slug-derivation hazard | See [notes.md](comet-pull-operator-context-resolution.notes.md). End-to-end pull completion was not achieved in the source session. |

## References

- [comet-live-readonly-release-status-probe](comet-live-readonly-release-status-probe.md) — the selector-hygiene family for read-only operator probing; use this entry for the mutation pull path.
- [comet-cli-offline-review-evidence-reporting](comet-cli-offline-review-evidence-reporting.md) — offline counterpart for operator CLI evidence reporting.
