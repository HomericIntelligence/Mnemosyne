---
name: discovery-candidate-seed-from-config
description: "Enumerate a discovery tool's candidate paths from the authoritative per-instance configuration for every instance the discovery claims to cover, not from one hardcoded layout. Use when a discovery or probe silently skips instances whose layout differs, an empty or skipped candidate set appears while instances clearly exist, a tool reads hardcoded candidate paths for only one known layout, or an enumeration returns nothing for a subset of known instances."
category: tooling
date: 2026-12-09
version: "1.0.0"
user-invocable: false
tags: [discovery, probe, candidate-seed, instance-coverage, authoritative-config, silent-skip, layout]
---

# Seed Discovery Candidates from the Authoritative Config

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-09 |
| **Objective** | Make a discovery or probe cover every instance it claims to cover, so no instance is silently skipped. |
| **Outcome** | Operational. A probe that hardcoded one instance's layout silently skipped every instance with a different layout; the fix seeds candidates from the authoritative per-instance config and the discovery reports every expected instance. |

## When to Use

- A discovery, probe, or setup tool enumerates candidate record or file paths for a set of instances (nodes, clusters, environments, deployments) and the tool can return a partial or empty result without an error.
- Two or more instances publish the same artifact under different layouts or roots, and the tool's candidate list covers only one layout.
- A discovery report shows a skipped set or an empty candidate list for a subset of known instances, with no error.
- You are about to extend a discovery tool or write a new one, and the tool will enumerate instances, roots, or paths.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the authoritative per-instance config before writing the probe.
#    The config names the public root / layout for EVERY instance the tool claims to cover.
# 2. Seed the candidate paths from that config — one candidate set per instance,
#    not one hardcoded path for the first instance.
# 3. Verify against the real instances: the discovery must show every expected instance.
#    An empty or skipped subset is a defect in the probe, not evidence of absence.
```

### Suggested Approach

1. **Read the authoritative per-instance configuration first.** The authoritative source names the public root, layout, or record shape for every instance the tool claims to cover. The hardcoded path cannot be correct for an instance whose layout differs.
2. **Seed candidates from the configuration, not from a sample.** Use one candidate set per covered instance. Do not infer layout from one known instance when the configuration names a different layout for the next instance.
3. **Verify against the real instances.** Run the discovery and confirm that every expected instance appears in the output. Treat any skipped or missing instance as a probe defect and fix the tool; never accept the empty result as ground truth about the instances.
4. **If the authoritative configuration is unreachable, stop and report.** Do not guess a layout. State the missing configuration and the instance rows that could not be verified.

When the authoritative source is unavailable or an instance publishes a layout the tool does not support, report that limit and leave the affected rows unverified rather than claiming full coverage.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Probe candidates seeded from one known instance's layout (one shared-volume path), reused for every instance | The probe skipped every instance whose layout differed — the second cluster's expected rows never appeared and the discovery reported a partial or empty set with no error | Seed candidates from the authoritative per-instance config for every covered instance, not from one sample layout |
| 2 | The direct approach — seed from the authoritative config and verify — succeeded; no failing attempt occurred | N/A | No change was necessary |

## Results & Parameters

### Configuration

- **Seed rule (mandatory):** one candidate set per instance the tool claims to cover, drawn from the authoritative per-instance configuration.
- **Verification:** the discovery output must show every expected instance. A skipped or empty subset means the probe is wrong — fix the probe, not the instances.
- **Report rule:** when the authoritative source is missing or an instance is unsupported, state the limit and the unverified rows.

### Expected Output

- The discovery lists every expected instance (one row per covered instance), or stops with a clear message naming the missing configuration or row.
- The skipped-instance probe exits non-zero or prints every skipped row with its reason; it never reports an empty set as a success.
- The independent check confirms the discovery result against the live instances, not only the probe's own output.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| LLM360/comet laptop tunnel | PR #7291 — second-cluster gateway-record probe skipped every M1 row ("no readable record"); the fix seeds the lustrefs paths and every M1 row wires | [notes.md](discovery-candidate-seed-from-config.notes.md) |

## References

- [pr-enumeration-discovery-idempotency](pr-enumeration-discovery-idempotency.md) — idempotent enumeration; an empty result is not ground truth about an absent set; distinguish a partial enumeration from an empty one.
- [shared-predicate-gate-discovery-parity](shared-predicate-gate-discovery-parity.md) — parity between the count and enumeration paths so one predicate cannot disagree with itself.
