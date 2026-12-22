---
name: serving-variant-validation-evidence
description: "Bind each serving-variant validation record to the production-resolved launch and the behavior that the job measured. Use when: (1) a validation matrix covers configured cookbook or recipe views across clusters and engines, (2) validation code builds a launch spec from configuration and compares it with the launched process or rendered script, (3) a launcher can replace a fixed port or environment value at run time, (4) an active-speculation cell needs measured acceptance instead of a launch or smoke pass, or (5) a configuration view changes after its validation job ran."
category: evaluation
date: 2026-12-22
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [serving, validation, launch-parity, applied-argv, validation-matrix, speculative-decoding, acceptance, record-binding, config-view, port-substitution]
---

# Serving Variant Validation Evidence Binding

**Supporting details:** [notes](./serving-variant-validation-evidence.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Make each serving-variant validation record prove the production-resolved view that launched and the runtime behavior that the job measured. |
| **Outcome** | Operational. A multi-cluster, multi-engine validation matrix was corrected after review: records bind production-resolved specs to applied launch fields, name port substitutions, carry measured acceptance for active-speculation cells, and limit claims to the validation-time view. |
| **Verification** | verified-local from the completed validation campaign and reviewer findings; raw cluster artifacts remain outside this entry. |

A launch or smoke pass proves that a view booted and answered bounded requests.
It does not prove that a different configuration view ran, that an applied
launch equals the rendered launch, or that active speculation achieved its
expected acceptance. Each claim needs evidence from the launch and from the
same run that supports it.

## When to Use

- A validation matrix covers configured serving views across clusters, engines, hardware profiles, or release contexts.
- Validation code derives a launch specification from a cookbook, recipe, manifest, or environment file.
- A live launcher can select a free port, generate credentials, or add launcher-owned arguments or environment values.
- A validation cell enables speculative decoding, and the report says the cell passed.
- A configuration view changes after the validation job ran, for example when a limitation is removed or a flag is restored.
- A validation record repeats the same scope statement in a record field, a report table, and adjacent prose.

Do not use this entry to choose an operating point or rank serving profiles.
Use [serving-benchmark-evidence-profile-validity](serving-benchmark-evidence-profile-validity.md)
for profile evidence and A/B attribution, and
[service-validation-fresh-isolated-allocation](service-validation-fresh-isolated-allocation.md)
for isolated allocation and teardown evidence.

## Verified Workflow

### Quick Reference

| Question | Rule |
| -------- | ---- |
| Which view is validated? | Resolve it through the production config resolver and engine adapter or renderer. Do not parse raw configuration in validation code. |
| What launched? | Record spec and applied argv and environment, spec and applied port, port-assignment mode, exact-match flags, and named launcher differences. |
| Did a runtime substitution occur? | Compare after replacing only the documented substitution. Set exact match to false and state why. |
| What did the run prove? | Launch and smoke prove boot. Active speculation needs measured acceptance from the same benchmark window. |
| How is a grouped mean audited? | Store each group's sample count or weight and verify the weighted mean against the stored overall value. |
| Configuration changed later? | Keep the old record scoped to its validation-time view. Add a dated note and separate evidence for the new view. |

### Suggested Approach

1. **Generate the launch specification from production code.** Resolve the
   selected cluster and engine through the production cookbook or recipe
   resolver, then call the production engine adapter and launch renderer.
   Validation code must not parse raw configuration to reconstruct flags,
   defaults, or environment values. Add a focused test that compares the
   validation helper with both the adapter command and the production render.
   Account explicitly for launcher-only differences such as a port lease,
   credential injection, wrapper arguments, or launcher-owned environment.

2. **Store the specification and the applied launch as separate fields.**
   Keep `spec_argv`, `spec_env`, `spec_port`, `applied_argv`, `applied_env`,
   and `applied_port`. In the `applied_*` fields, use what the launched
   process received, not a copy of the specification. Record the
   port-assignment mode and exact-match booleans. Keep a rendered projection
   that names each launcher difference. When the engine publishes its
   effective arguments at startup, record checks for the flags that change
   throughput or correctness.

3. **Name every permitted substitution.** A validation launcher on a shared
   node can select a free port when the specification port is occupied. A
   production launcher can add credentials or launcher-owned environment.
   Compare the specification with the applied launch after replacing only the
   documented substitution. Set the exact-match flag to false when any value
   differs. Record both ports, the assignment mode, and the reason. Do not
   write that the applied command matched the specification or that the run
   used a fixed port when a substitution occurred.

4. **Measure what the claim names.** For every cell that runs with active
   speculation, measure acceptance in the same benchmark window as the
   reported throughput. Record the measurement source, window, formula,
   overall value, and per-engine or per-rank values. Use an engine counter
   delta, decode-batch log entries, or another direct engine record. A launch
   check, chat probe, render check, or smoke pass does not establish
   acceptance. When the validation-time view omits speculation, record
   acceptance as not applicable with the validation-time reason. Do not
   replace it with a reference value from another run.

5. **Make each grouped mean reproducible.** When the overall acceptance is
   collected from per-engine or per-rank values, store each group's sample
   count or weight with its mean. Verify that the weighted mean of the groups
   equals the overall value. An unweighted average of group means is not the
   overall mean when group counts differ, and a reviewer cannot audit the
   overall value without the weights.

6. **Scope the claim to the validation-time view.** Store the configuration
   identity and the resolved view that the job used. If a later change
   restores omitted flags, changes defaults, or selects another engine view,
   do not rewrite the earlier result as if it used the new view. Add a dated
   note that names the validation-time view, states what the job covers, and
   points to separate evidence for the later view. A new view needs its own
   validation before a report claims coverage for it.

7. **Reconcile repeated fields before review.** The same scope statement can
   live in a record note, a qualification field, a report bullet, a table,
   and a limit section. Search for the old wording and update every copy.
   Check that a negative claim such as "not applicable" also names the exact
   view and reason.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Parse raw configuration for the validation spec | Reconstructed flags and environment from the cookbook or recipe file in validation code. | The production resolver and launcher add defaults, adapter values, or launcher-owned fields that the raw view does not show. | Resolve through production code and compare with both the adapter and the production render. |
| Claim exact argv parity with a free-port substitution | Compared the specification port with the applied port as if both were fixed. | The launcher selected another port because the specification port was occupied, so the commands differed. | Record spec and applied ports, name the assignment mode and reason, normalize only that token, and set exact match to false. |
| Treat a smoke pass as speculation validation | Marked every configured cell validated after launch, chat, render, and smoke checks, without acceptance. | The checks prove boot and protocol behavior; they do not show that draft tokens were accepted at the expected length. | Measure acceptance in the benchmark window for every active-speculation cell, or mark it not applicable when that view omitted speculation. |
| Summarize per-rank means without counts | Stored only the per-rank means and an overall mean. | The unweighted mean of the group means differed from the logged overall mean, so the overall value could not be reproduced. | Store per-group sample counts or weights and verify the weighted total. |
| Describe an old run with the current configuration view | Used the current shared view, which later restored flags, to describe a job that ran while a cluster-limited view omitted them. | The old job did not exercise the later view, and its acceptance could not be inferred from another job. | Keep the old record bound to its validation-time view and cite separate evidence for the later view. |
| Update one scope note and leave a sibling field stale | Corrected the report and record note but left a qualification field with the old omission text. | A reviewer found conflicting scope statements in the same record. | Search for repeated scope wording and update every field, table, and prose copy. |

## Results & Parameters

### Configuration

```yaml
validation_record:
  view_binding:
    resolver: production_cookbook_or_recipe_resolver
    renderer: production_launch_renderer
    config_sha256: <exact-config-file-sha256>
    image_sha256: <image-digest>
    validation_time_view: <resolved-flags-and-cluster-view>
  launch:
    fields:
      - spec_argv
      - spec_env
      - spec_port
      - applied_argv
      - applied_env
      - applied_port
      - port_assignment
      - rendered_projection
    port_assignment: [fixed-spec-port, free-port-at-launch]
    exact_match: false_when_any_value_differs
    allowed_differences: [dynamic-port, credential-env, launcher-owned-env, wrapper]
    engine_effective_args: check_key_flags_from_startup_record
  acceptance:
    measured_cells: every_cell_with_active_speculation
    sources: [engine-counter-delta, decode-batch-log-lines]
    window: same_as_reported_benchmark
    fields: [source, window, formula, overall, per_engine_or_rank, per_group_counts]
    omitted_speculation: not_applicable_with_validation_time_reason
  claim_scope:
    binding: validation_time_resolved_view
    later_config_change: keep_old_record_add_dated_note_and_separate_evidence
```

### Expected Output

- One validation record per cell or a matrix with one record per cell, each bound to the production-resolved view and the applied launch.
- A launch section that lets a reviewer compare the specification with the applied argv, environment, port, and named launcher differences.
- Acceptance fields for every active-speculation cell, with source, window, formula, overall value, per-group values, and weights.
- An explicit not-applicable reason for a cell whose validation-time view omitted speculation.
- Report prose and record fields that state the same validation-time scope and do not claim a later configuration view without new evidence.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Internal serving platform | Multi-cluster, multi-engine validation matrix and follow-up records | Generalized evidence is in [notes](./serving-variant-validation-evidence.notes.md). |
