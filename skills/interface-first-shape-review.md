---
name: interface-first-shape-review
description: "Review an interface-first repository by checking interface-shape coherence before process quality. Use when the deliverable is a public interface surface (skeleton, interface-only, or API-first repo), when an accessor hands out a const reference to an interface whose methods mutate, or when a comment promises a capability the surface cannot provide."
category: tooling
date: 2026-12-16
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - interface-review
  - repo-review
  - api-design
  - const-correctness
  - namespace
  - skeleton
  - shape-consistency
---

# Interface-First Shape Review

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-16 |
| **Objective** | Grade an interface-first repository on the coherence of its public interface surface before weighting build, lint, and documentation quality. |
| **Outcome** | Successful — a review of a C++20 interface skeleton found three shape defects while the build, lint gate, and docs all passed. The verdict stayed NO-GO until the surface was repaired. |
| **Verification** | verified-local — the checks ran in a live review session. Each defect was confirmed against the interface source. |

## When to Use

- The repository states that its deliverable is an interface skeleton or API
  surface: pure-virtual interfaces, abstract base classes, and factories, with
  behavior deferred.
- A review must decide whether the surface is coherent enough to implement
  from.
- An accessor hands out a const reference to a type whose methods mutate.
- A comment or doc promises a capability ("extended in place", "the worker
  pulls from this") that the interface surface cannot provide.
- A library-shaped include tree declares its types in the global namespace.
- Process quality is high (build, lint, docs pass) and you are weighing a
  verdict. Shape defects do not cancel.

## Verified Workflow

### Quick Reference

Run three shape checks on every public surface before you grade process
quality:

1. **Handed-out mutability.** For each accessor that returns a reference to
   another interface, list that interface's methods and their const-ness. A
   const reference to a purely mutating interface is a defect: no method can
   be called through it.
2. **Stated intent vs capability.** For each comment that describes how a
   surface is used, find the method that provides that capability. No
   capability, defect.
3. **Boundary.** Types in a library-shaped include tree carry the project
   namespace. Global-namespace public types in a library layout are a boundary
   defect.

Verdict rule: shape defects are cheap to fix before implementation and
expensive after. Process quality does not offset them. Report the two verdict
inputs separately.

### Suggested Approach

1. Run the repository's own gates (build, lint) and record results as
   process-quality evidence. Keep this evidence separate from shape findings.
2. Enumerate the public surface: every type, every accessor, every factory.
3. Apply the three checks. For each handed-out reference, compare the
   accessor's const-ness to the handed-out type's method const-ness.
4. Distinguish data shapes from behavior shapes. Handing out const references
   is correct for data shapes (all-const getters over a value) and wrong for
   behavior shapes (mutating operations such as a queue). Audit each reference
   against the handed-out type's own method const-ness, not the wording of a
   stated convention.
5. Check the repository's stated conventions for internal contradiction. A
   convention that is right for one class of type and wrong for another is a
   finding, not a pass.
6. Write each finding as: observed defect, impact on implementation, mechanical
   fix. Keep fixes mechanical (const-ness, a mutator, a namespace) so they
   stay cheap.
7. Grade the verdict. Shape defects without repair hold the verdict at NO-GO
   even when process quality is high. State the repair path so the verdict is
   actionable.

When a check cannot run (for example, no compiler available), report the limit
and continue the remaining checks.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Graded the skeleton on process quality: build, lint gate, docs, and conventions all verified passing. | Passing gates say nothing about surface coherence. The surface still contradicted its own comments and handed out unreachable references. | Process quality and shape coherence are separate verdict inputs. Passing gates do not offset shape defects. |
| Attempt 2 | Applied the repo's "hand out nested shapes as const references" convention to every accessor. | The convention is right for data shapes (all-const getters) and wrong for behavior shapes (a mutating queue). | Audit a handed-out reference against the handed-out type's own method const-ness, not the convention's wording. |

## Results & Parameters

### Configuration

```yaml
shape_checks:
  handed_out_mutability: "const reference to a purely mutating interface = defect"
  stated_intent_vs_capability: "comment capability without a providing method = defect"
  boundary: "global-namespace public types in a library layout = defect"
verdict_rule: "shape defects are not offset by process quality; report both separately"
fix_cost: "mechanical now (const-ness, mutator, namespace); expensive after implementation"
```

### Expected Output

- Findings that each state the observed defect, the impact, and the mechanical
  fix.
- A verdict that separates shape coherence from process quality.
- An evidence list: what was run, what was not, and each limit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized C++20 interface skeleton | High-level repo-review session, 2026-12 | Three shape defects found while build, lint, and docs passed. Repair prompts were produced from the findings. |

## References

- [code-quality-audit-principles](code-quality-audit-principles.md) — decision
  rules for audit artifacts. That entry supplies decision rules, not review
  rubrics. This entry supplies the shape checks for interface-first repos. Use
  it with the repo-review workflow for the full audit.