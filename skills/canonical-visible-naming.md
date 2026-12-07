---
name: canonical-visible-naming
description: "Preserve the canonical upstream spelling of a named entity on every user- and filesystem-visible surface when a derivation grammar mangles it, and place operational guarantees (for example 'registered but always zero') into the source the runtime resolves from, not into a declaration block that cannot express them."
category: architecture
date: "2026-12-04"
version: "1.0.0"
user-invocable: false
tags: [naming, canonical-name, slug, visible-surface, rename, alias, frozen-history, bound-resolution, deployment-boundary]
---

# Canonical visible naming: preserve upstream spelling; place guarantees at the resolution source

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-04 |
| **Objective** | Keep the canonical upstream spelling of a named entity on every user- and filesystem-visible surface, and place operational guarantees in the source the running system resolves from. |
| **Outcome** | Successful: both invariants enforced, derivation rule repaired before any rename so new derivations do not reintroduce the drift, renamed entity serves under the canonical spelling with the historical spelling kept alive through the alias layer and frozen records. |

## When to Use

- A derivation grammar (slugifier, id builder) collapses characters that the canonical upstream identity uses, so user-facing labels and filesystem names diverge from the authority (a version dot becomes a version hyphen).
- The same entity appears in the canonical spelling and in the mangled spelling across the repository.
- A requested outcome cannot be expressed in the validator-facing declaration (for example a declared bound schema rejects the requested value) although the runtime resolves the value from a different source.
- A rename sweep must cross resources that include frozen point-in-time history (migrations, seed projections, snapshot documents).
- Alias layers exist that keep old spellings live; a rename must not silently break them.

## Verified Workflow

### Quick Reference

1. Fix the derivation rule so it keeps the characters the canonical form uses, with guards for the newly allowed characters (`..` and a leading or trailing dot fail closed).
2. Sweep forward-facing surfaces only: source files, text fixtures, documentation, scripts, configuration. Keep migrations, seed projections, and snapshot documents in the historical spelling.
3. Keep the declared validator shape with a nominal face value and state the real guarantee at the source the runtime resolves from; comment the delegation on both sides.
4. Keep the old spelling resolvable through persistence layers (alias tables, filesystem symlinks) while the fleet moves.
5. Verify with the derivation unit tests first, then the full suite after the CI job matrix is explicitly armed; header checks ignore skipping groups and report the stale zero-second failures of the pre-arm run.

### Suggested Approach

- Separate the two grammars: the authority (what a user says and what a hub serves) and the derivation (what plumbing stores). The authority is canonical on every visible surface; the derivation stays internal.
- Inventory the working tree at its current revision before building a rename list; a checkout that drifts from the default branch lies about both file presence and content.
- Sweep whole tokens, not partial patterns, so a name segment cannot clip a different name.
- Split frozen-history assertions: tests that parse a frozen artifact and assert its rows keep the historical spelling. In the verified case two test files of this kind surfaced; reverting their blind sweep restored the protection they encode.
- When a request exceeds what a validator-facing block can express, do not bend the validator to the request. Keep the declared field at its minimum-legal face value, write the real guarantee into the resolution source, and comment both sides with a forward reference to the other.
- The guarantee holds only where the runtime resolves the bound. With bounded capacity resolution, the declared block is the bind site. With unbounded capacity resolution (the default why production lanes stay declared-but-unbounded), the recipe and lane sections are the bind site. Identify the branch before choosing where to pin.
- After the rename, grep residuals: exactly zero holds of the historical spelling on forward surfaces, one live spelling in frozen artifacts plus the alias and symbol layers.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Sweep-and-pray | One global replace across the whole tree. | Historical assertion tests inverted, and rename inventories built from stale checkouts targeted files that no longer exist or names that no longer hold the old value; the feature set drifted silently between branch and merge. | Sweep whole tokens on forward-facing surfaces only, and keep frozen artifacts in the historical spelling. |
| Bending the validator | Lowered a schema minimum so the requirement became legible in the declaration block. | The unblocked runtime never reads that block on unbound lanes, so the guarantee took no effect at all. | Keep the declared field at its minimum-legal face value and write the real guarantee at the resolution source. |
| Expressing the bound in the declaration | Tried to carry the guarantee in the declaration while both schema limits stood. | A declared bound cannot be below one, and a declaration cannot omit its bounds, so the declaration could not express the request. | Do not bend the validator; delegate to the layer that resolves the value and reference it from both sides. |

## Results & Parameters

### Configuration

- Derivation grammar: keeps the characters the canonical form uses, with guards for the newly allowed characters (`..` and a leading or trailing dot fail closed).
- Rename scope: forward-facing surfaces only — source files, text fixtures, documentation, scripts, configuration. Migrations, seed projections, and snapshot documents keep the historical spelling.
- Alias layer: keeps the old spelling resolvable through persistence layers (alias tables, filesystem symlinks) while the fleet moves.

### Expected Output

- The authority spelling is canonical on every user- and filesystem-visible surface; the derived spelling stays internal to plumbing.
- The operational guarantee holds at the source the runtime resolves the bound from, not in a declaration block the runtime does not read.
- Residual check after the sweep: zero occurrences of the historical spelling on forward surfaces, one live spelling in frozen artifacts plus the alias and symbol layers.

## Notes

Supporting detail, series counts, and the verification account live in [canonical-visible-naming.notes.md](./canonical-visible-naming.notes.md).
