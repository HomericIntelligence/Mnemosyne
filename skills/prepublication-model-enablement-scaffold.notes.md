# prepublication-model-enablement-scaffold — Evidence Notes

Privacy-safe supporting evidence for the main skill. Repository, vendor, model,
cluster, host, issue, and pull-request identifiers are generalized.

## Source context

An inference-serving control plane needed a newly announced model enabled
across two production lanes before the vendor published checkpoint weights or
an engine implementation. The announcement gave a context window, native input
modalities, and reasoning effort levels. It did not give a checkpoint
repository, immutable revision, checkpoint manifest, architecture class, or
measured capacity. The pinned engine source registered only earlier family
members.

The owner directed an assumption-based scaffold so that the rest of the
configuration and operator surfaces would be ready when weights arrived. The
owner accepted a single-node 8-GPU tensor/expert-parallel shape, precedent
recipe flags, parsers, environment, graph bounds, an existing standard serving
image, a KV-cache dtype, memory settings, and per-cluster weight staging
destinations. These values were assumptions, not validation results.

## What the scaffold changed

- One model recipe with the assumed topology, flags, environment, image digest,
  interpreter layout, and per-cluster weights staging paths.
- No checkpoint repository, immutable revision, checkpoint manifest, or
  context-manifest row, because no public checkpoint existed.
- One floor-0 model-defaults file per lane. Production kept cluster global
  routing; other lanes used their existing configured policy. No protected
  floor, floor order, or gateway placement was added.
- One request-time guard extension for legacy multi-image request payloads. It
  rejects only the named payload shape and does not stop or degrade a running
  component.
- An operator guide with assumptions, enabled surfaces, non-claims, refusal
  behavior, and ordered steps for source pinning, manifest generation, release
  seeding, pull adoption or manual staging, load, and measurement.
- Regenerated profile facts that list the model at floor `0` with the ceiling
  derived from configured slots.
- Focused tests for absent-weight load refusal, unpinned inventory
  classification, pull adoption before and after a source pin, an older-release
  reader of the seeded files, the request-time guard, recipe/render behavior,
  and the golden launch digest.

The scaffold did not claim FP8 weights from a KV-cache dtype, a verified context
ceiling, image or video behavior, capacity, engine support, or qualification.
It declared no reasoning metadata for discovery until self-hosted behavior is
verified.

## Refusal behavior verified

- With the staged weights path absent, load refused with `not_installed` and
  named the missing path.
- With the source repository and revision unset, inventory reported
  `not_stageable` with no immutable source, and staging refused the unpinned
  recipe.
- Pull adoption refused the unpinned recipe. A temporary copy with a matching
  repository and full revision was adopted, which proved the precondition
  rather than a permanent block.
- An older-release config reader parsed the new seeded files without
  degradation. Floor `0` starts no replica.

## Review findings and repairs

The first independent review returned no-go for three items, all repaired:

1. The branch predated a schema retirement that removed a copied recipe field.
   The branch was rebased on current main and the retired field was removed from
   the recipe and guide.
2. A recipe comment claimed the remote-code trust flag applied to a verified
   checkpoint binding. No binding is checked, so the comment was corrected to
   state the actual trust boundary.
3. The guide omitted explicit non-claims for the announced context ceiling and
   input modalities. Both non-claims were added.

A later review noted that local validation named an earlier commit after a
test-only head update. The pull-request record was corrected to name the local
validation commit, the exact merged head, and Linux CI results for the merged
head. A final review of the updated head returned go.

## Validation evidence and limits

Focused local checks covered recipe selection, render, generated profile facts,
context-manifest validation, golden digest, load eligibility, zero-floor
inventory, pull adoption, previous-release mixed-generation reading, protected
floor checks, config validation, strict docs build, lint, format, and diff
whitespace. One unrelated test failed only because the local host lacked a
platform-specific filesystem syscall; the request-guard tests also failed
fixture setup on that local host because it lacked another platform facility.

Linux CI on the merged head passed all 14 test shards plus lint, typecheck,
build, integration, schema/model, security, and summary gates. The local
platform failures did not occur there.

## Evidence limits

- No live shared paths, staged image, staged weights, or real engine launch
  were available for this scaffold.
- The vendor checkpoint repository state was checked by absence only.
- The scaffold is an operational configuration record, not engine-support,
  capacity, or qualification evidence.
- The related policy and future-activation work stayed in separate issues;
  this lesson records only the prepublication scaffold pattern.

## Correction: retired checkpoint seal step (2026-12-30)

An agent-instruction task diff for the serving control plane recorded two
facts about its image build flow: the apply flow now uses a temporary
workspace that it removes when it finishes, and the flow writes no checkpoint
seal.

The seal fact matches a retirement recorded in the deployment's own history:
the platform removed its seal, verification, rebind, and model qualification
commands, and model and replica use now writes automatic provenance logs
without a seal. The owning documentation states that no checkpoint seal runs
and that retired sealing and qualification machinery must not be restored.

The main entry carried the retired step in two places: workflow step 8 and the
`remaining_activation_steps` list both said "stage and seal the checkpoint."
Both now say "stage the checkpoint," and the Failed Attempts table records the
correction and the check that prevents it: confirm the current command surface
before you list a seal step.

Scope limits:

- The task evidence proved only the seal retirement. The entry also mentions
  qualification as an owner-decision step ("qualify and set a floor only by
  owner decision"). That wording was left unchanged because the task evidence
  does not cover it; it is flagged for owner review before any future
  amendment.
- The workspace-lifecycle half of the same task diff is already covered by the
  sibling entry
  [Slurm multi-stage workspace lifecycle](slurm-multi-stage-workspace-lifecycle.md);
  no change was needed there.
