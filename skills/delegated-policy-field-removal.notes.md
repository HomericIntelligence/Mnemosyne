# Delegated Policy Field Removal — notes

Supporting evidence for [delegated-policy-field-removal.md](delegated-policy-field-removal.md).
Repository, project, model, path, host, and issue identifiers are generalized.

## Source evidence (2026-12-22)

A batch model-serving control plane removed one optional minimum host-driver policy
field from its strict configuration model because the serving image owns driver
compatibility. The change removed:

- the policy model class, field, and merge assignment from source;
- the render-time minimum-driver warning and launch-time container GPU probe command;
- the probe module, its test file, and its tier entry;
- the probe blocks from replica and donor launch templates;
- declarations from thirteen checked-in configuration files;
- the retired field from a helper launcher's JSON output;
- the generated JSON schema entry (66 lines removed);
- the now-unused version parser helper;
- stale driver-policy text in docs.

The main removal commit changed 27 files, with 975 deletions and 20 insertions. A
follow-up commit added negative tests and cleanup artifacts found by independent
review. The change was squash-merged after hosted CI passed.

## Observed cleanup gaps

Independent review found items that the first commit missed:

1. A profile field comment still described render-time rejection and launch-probe
   fallback although the field then served process-snapshot identity only.
2. Two documentation pages still stated the old driver floor.
3. Twelve deleted test keys remained in the test-duration map.
4. Four dated benchmark records still carried the old field. Each received a
   retirement note instead of an edit to the captured values.
5. No test proved that strict authoring rejects the removed field, and no rendered
   script assertion proved the probe block was absent. Both were added.
6. A pinned runtime-contract digest test changed after the field removal. The
   expected digest was recomputed through the production helper and updated.

## Retained-behavior fixture branch (2026-12-30)

A focused green run of a runtime policy test suite reported one failure and 17
passes. The failing retained-behavior test called a shared config fixture
helper with a retired maximum field as an override. The helper wrote the
document and then called the strict authoring loader. The strict model rejected
the retired field with `extra_forbidden` during setup, before the runtime
behavior assertion ran.

The test intent was to prove that current runtime budget logic ignores a legacy
maximum field from a predecessor record. The repair kept the strict authoring
helper for the current record. It then added the retired field to the raw
document and loaded that document with the tolerant runtime reader. The strict
authoring rejection stayed in a separate test. This branch adds the failure
mode, the helper-versus-runtime loader choice, and the retained-behavior
fixture pattern to the removal workflow.

## Decision branches

- Keep the adjacent observed host-version field because process-snapshot identity
  reads it. Update its comment and keep its tests.
- Keep dated benchmark records unchanged except for a retirement note.
- Delete the policy field instead of keeping ignored metadata.
- Remove the probe block instead of retaining a warning fallback.

## Validation and limits

- Focused configuration, engine-variant, and slim-config tests passed: 714 passed.
- Schema exporter output matched the model output.
- Environment-surface, lint, format, and whitespace checks passed.
- Hosted CI passed on the merged head; all fourteen test shards, lint, typecheck,
  integration, and the required gates succeeded.
- Local runs occurred on a non-target host. Unrelated shell-integration tests failed
  there on host-specific filesystem, process, and shell behavior. Hosted Linux CI
  passed those tests.
- The independent review was read-only and found no remaining issues on the second
  pass.

## Duplicate and open-PR check

Merged corpus candidates checked: `planning-removal-scope-all-expressers`,
`gate-bypass-enumerate-every-enforcement-path`,
`retired-config-key-silent-drop-resurrection`,
`testing-retired-lever-inertness-guard`,
`descriptor-digest-readmission-additive-fields`,
`generated-artifacts-stale-after-input-change-pinned-regeneration`,
`testing-stale-assertions-after-config-channel-migration`, and
`inference-image-cuda-runtime-fit`. None covers retiring a configuration policy
field and every enforcement layer after ownership transfer.

Open-PR review checked every open pull request that changes flat skill files. The
closest candidates were a configuration-entry removal identifier sweep, a CI gate
removal cadence rule, a deployment configuration drift audit, and a runtime
driver-fit amendment. None shares this intent.

Disposition: create one entry with supporting notes.

## Amendment discovery (2026-12-30)

Merged corpus candidates checked: `retired-config-key-silent-drop-resurrection`,
`tdd-workflow-and-test-coverage-expansion`, `testing-stale-assertions-after-config-channel-migration`,
`strict-pre-check-breaks-unstubbed-fixtures`, `testing-retired-lever-inertness-guard`, and
`tolerant-reader-cross-version-records`. None owns the retained-behavior fixture branch for a
retired configuration field loaded through a strict authoring helper. Open pull requests checked
for changes to this entry and for related strict-validator, validation-error, fixture, and
retired-field intents. None changes this entry or covers the same intent. Local corpus comparison
used the recorded checkout revision; remote freshness of the local checkout was unverified.

Disposition: amend this canonical entry and its notes.
