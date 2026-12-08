---
name: typer-group-selector-placement
license: BSD-3-Clause
description: "Pass a group-level selector BEFORE the subcommand, and the leaf again with the same value, so the group callback and the leaf stay bound to one context. A trailing selector placed AFTER the subcommand is consumed by the leaf command only; the group callback keeps its default — the most-protected environment — and silently binds the protected environment. Use when a service CLI's Typer/Click group callback resolves the active environment or deployment from a selector whose default is the most-protected environment (for example production), while a `--selector` flag placed after the subcommand is consumed by the leaf command only; when auditing scripts or runbooks that pass a single selector to a group-and-subcommand CLI; or when a check's output must be trusted only after the binding it reports is confirmed."
category: architecture
date: 2026-12-07
version: "1.0.0"
user-invocable: false
tags: [typer, click, cli, group-callback, selector, subcommand, default-protected, option-placement, binding, environment-escape]
---

# Typer Group Selector Placement

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Keep a group callback's default-protected selector from silently binding a protected environment when the selector is placed after the subcommand. |
| **Outcome** | A documented trap and four mitigations. The CLI is invoked with the selector at both layers — before the subcommand and after it — with one literal value, the reported binding is read before the result is trusted, and the failure mode is refused visibly instead of silently passing. |

The core rule: **a flag placed after a subcommand is consumed by the leaf command only.** A Typer/Click
group callback runs before the subcommand is parsed, and it resolves the active context — deployments,
environments, or accounts — from a selector flag whose default is the most-protected environment. A
single trailing `--selector value` passed to the leaf command leaves the group callback holding the
default. The command then binds the protected environment instead of the named one: it reads the
protected record, crashes on its own errors, or reports the wrong context with no visible symptom.

This is a different failure mode from the help-path trap (state resolution crashing `--help`): the
selector itself is the hazard — the CLI accepts the flag at the wrong layer and silently binds the
wrong context.

## When to Use

- A Typer/Click service CLI groups its subcommands under a group callback that resolves the active
  environment or deployment from a selector flag whose default is the most-protected environment
  (for example production).
- A script or runbook passes `mycli <group> <leaf> --environment <value>` — the leaf consumes the
  flag while the group callback keeps its default.
- A check or status report must be trusted only after the bound context is confirmed — before a
  result is used for a report, an authority decision, or an attestation.
- A selector's literal values are known per layer (friendly labels are not canonical; canonical values
  are the dispatch keys) and must stay identical at both layers.

## Verified Workflow

### Quick Reference

```text
WRONG  mycli <group> <leaf> --environment <value>
       # the leaf consumes the flag; the group callback keeps its protected default
RIGHT  mycli --environment <value> <group> <leaf> --environment <value>
       # the group callback and the leaf both bind the named context
       (or pass one absolute deployment-context path to the group and let the leaf derive its context from it)
VERIFY the binding the command reports before trusting any check or status result
```

### Suggested Approach

1. **Confirm the binding surface.** The group callback resolves the active context via the selector
   flag, and the leaf commands both accept and consume the same flag. Read the CLI's real dispatch
   path (the group callback and the leaf command's own options) — never infer the binding from the
   flag spelling.
2. **Bind at both layers.** Pass the selector BEFORE the subcommand (the group callback consumes it)
   AND after it (the leaf consumes it), with the same literal value both times. Never pass a single
   trailing selector and assume the group callback saw it.
3. **Report the binding, then read it.** Prefer commands that echo the bound context in their output
   (or produce a status record naming it). Before trusting a check, read the printed or published
   binding — the flag you passed is not evidence of the context that was used.
4. **Verify the literal values.** The group callback and the leaf must both accept the same literal
   value (friendly labels such as `development` are not canonical keys; the dispatch keys such as
   `dev`, `main`, `prod` are). A mismatched literal fails differently per layer — the group callback
   refuses or falls back to the default while the leaf consumes the label — and the difference is
   silent unless the binding is read.
5. **Replicate before trusting.** Where a crash is suspected, run a probe that binds the same context
   directly (the same registry, the same context path). A probe that binds the context succeeds
   proves the command failure is the placement trap, not a defect in the environment.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Pass a single trailing selector to a group-and-subcommand CLI (`mycli <group> <leaf> --environment <value>`) | The leaf consumes the flag; the group callback keeps its production default, so the command binds the protected environment. | The command reads the protected environment's records and crashes on its own errors (or silently reports the wrong context) with no trace of the intended value. | Pass the selector at both layers with the same literal value — before the subcommand and after it — and verify the reported binding before trusting the result. |
| Pass a friendly label as the selector value (`--environment development`) | The leaf consumes the label and the group callback refuses or keeps its default; the command then mis-binds or fails at the wrong layer. | The dispatch keys are the canonical values (for example `dev`, `main`, `prod`); labels are not accepted by every layer. | Use canonical literal values at both layers; a mismatch fails visibly rather than silently binding the default. |
| Trust the result of a read-only check because the selector was passed | The binding may be the production default, not the intended context, so the result is an artifact of the wrong environment. | The check's outcome is not evidence of a healthy intended context. | Read the binding the command reports; do not infer it from the flag you passed. |

## Results & Parameters

```yaml
selector_placement:
  group_callback_layer: BEFORE the subcommand (the group callback consumes it)
  leaf_layer: AFTER the subcommand (the leaf consumes it)
  same_literal_value: true
  single_trailing_flag: never
  reported_binding_read: true
verification:
  probe_binds_context_directly: true
  mismatch_is_visible: true
```

### Expected Output

- The command that reports the bound context shows the named context, not the protected default,
  in every invocation path (group help, leaf help, real operations).
- A check whose binding is not confirmed is treated as evidence-free; a corrected invocation that
  reads the reported binding produces a result the operator can trust or reject on its own terms.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Typer/Click service CLI (Typer 0.20.x, Click 8.4.x, Python 3.12) | Offline replication probe of the group/leaf split on 2026-12-07; no live environment access | The named context was bound explicitly through the same registry and path the CLI reads — the binding succeeded with no crash — while the single-trailing-selector invocation failed with the protected environment's own records, proving the failure belongs to the flag placement, not the environment. |

## References

- [typer-group-help-without-state-resolution](typer-group-help-without-state-resolution.md): the
  help-path trap (the group callback runs before the subcommand parses the arguments and crashes
  `--help` when it resolves state) — a different failure mode from the selector-placement trap.
- [cli-adapter-implementation](cli-adapter-implementation.md): keeping a CLI thin over its library
  logic, so the binding is owned once rather than twice.
