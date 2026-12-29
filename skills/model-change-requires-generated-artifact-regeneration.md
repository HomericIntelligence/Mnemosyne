---
name: model-change-requires-generated-artifact-regeneration
description: "A repository that commits generated artifacts derived from source models (JSON schemas exported from models, typed clients, generated doc tables) carries a stale artifact the moment a model field changes. Regenerate and run the exporter's check mode before delivery. Use when: (1) adding, renaming, or removing a field on a model that feeds an exporter, (2) a CI check of generated outputs fails after a model change, (3) planning the delivery steps for a public model change."
category: ci-cd
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [generated-artifact, schema-export, model-change, ci-check, delivery-step, pydantic, stale-artifact, regeneration]
---

# Model Change Requires Generated Artifact Regeneration

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Deliver a model change together with every generated artifact it produces. |
| **Outcome** | Operational. One field was added to a public status model; the repository's CI "check generated schema outputs" step failed because the committed schema was stale. The exporter regenerated it, the check mode passed, and a companion commit carried the artifact. The model change itself was correct; the delivery lacked the regeneration step. |

## When to Use

- You add, rename, or remove a field on a model that feeds a committed generated artifact (a schema exporter, a typed-client generator, a documentation-table generator).
- A CI check of generated outputs fails after a model change.
- You plan the delivery steps for a public model change in a repository that commits generated artifacts.

Do not use this entry for: repositories that generate the artifact at build time and never commit it (no stale surface); artifacts whose generator runs inside the same CI job that consumes it; or schema design questions (what the schema should contain).

## Verified Workflow

### Quick Reference

```bash
# 1. Locate the generation surface before editing: the exporter and the committed artifacts.
grep -rn -iE "schema|export|generated" .github/workflows/ | grep -i check
# 2. Make the model change, then regenerate.
python scripts/<exporter>.py
# 3. Run the check mode locally, before the push — not after CI catches it.
python scripts/<exporter>.py --check    # must exit 0
# 4. Commit the regenerated artifacts in the same delivery as the model change.
git add <artifact paths> && git commit -S -s -m "chore(schema): regenerate ..."
```

### Suggested Approach

1. Locate the generation surface before you edit: grep the CI workflows for the generated-output check, then read the exporter to learn which committed paths it writes.
2. Treat every committed artifact as part of the delivery surface. The model change and the regenerated artifacts ship together, so the review sees the full consequence of the field.
3. Run the exporter's check mode locally before the push. A CI failure and a local check failure carry the same signal; the local run costs seconds, the CI round costs the whole pipeline.
4. Diff the regenerated artifacts. An extra hunk beyond your field means the exporter version drifted from the committed artifacts — a generator change, not your field — and belongs in its own decision, not smuggled in with yours.
5. When several artifacts derive from one model, regenerate all of them; a partial regeneration leaves a mixed generation that later runs re-stale.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Deliver the model change without regenerating | Added one field to a public status model and opened the pull request with source and test changes only | The repository's CI "check generated schema outputs" step failed: the committed JSON schema was stale, and the delivery needed a companion regeneration commit | Committed generated artifacts are part of the delivery surface. Running the exporter's check mode before the push converts a failed CI round into a clean delivery |

## Results & Parameters

### Configuration

No runtime configuration. The copyable decision rows:

```text
repository commits generated artifacts -> artifacts are delivery surface
model field added/renamed/removed      -> regenerate before delivery
exporter check mode                    -> run locally before the push
artifact diff exceeds expected scope   -> generator drift; decide separately
multiple artifacts from one model      -> regenerate all of them together
```

### Expected Output

- The CI generated-output check passes in the first round.
- The pull request diff shows the source change, the tests, and the regenerated artifacts together.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference platform | Public status model field addition, December 2026 | One additive field on the public status model; the CI schema-output check failed on the stale committed schema; the exporter regenerated exactly one artifact (a six-line property block), the check mode passed, and a companion commit carried the artifact. See [notes](model-change-requires-generated-artifact-regeneration.notes.md). |