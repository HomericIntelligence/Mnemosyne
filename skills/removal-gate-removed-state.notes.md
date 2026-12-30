# Notes: removal-gate-removed-state

Privacy-safe supporting evidence. Organization, product, model, path, and issue
identifiers are generalized.

## Source engagement

A documentation-only change recorded an inventory of runtime overlay mounts,
candidate images, and a test matrix for a campaign that had not started. The
page stated removal gates for three overlay pools but omitted one multi-mount
pool. Review also flagged that the gate named live-image runs that appeared to
include the overlay mount. The matrix showed the production overlay list and
the tested image digest, but it had no column for the tested mount state.

## Evidence and fix

- Prepared test configurations from the campaign harness showed that the runs
  named by the gate had removed the test mount list. The generated scheduler
  commands contained only the weights mount. The ambiguity came from the
  documentation table, not the test configuration.
- The page was changed to add an explicit tested-mount column, label the
  production baseline column, and state that controls keep the production
  mount while candidate runs remove it.
- The removal gate was restated in terms of component-absent runs on the live
  base, with additional no-mount runs required on the new base when the change
  moves images.
- The omitted multi-mount component got a gate that requires its no-mount run,
  a rule that the mount set is removed together, and a keep-all fallback with
  a recorded missing-file list when the run fails.
- No live removal run was executed in this session. Validation was limited to
  a strict documentation build, table checks, and diff checks.

## Disposition and duplicate check

Merged corpus candidates checked: `evidence-gated-record-retirement`,
`workaround-demolition-wave-strategy`, `fleet-model-smoke-validation`,
`containerized-serving-smoke-verification`,
`before-after-comparison-baseline-validation`,
`testing-retired-lever-inertness-guard`,
`layered-artifact-removal-verify-fallback-content`, and
`derived-artifact-gate-non-vacuity`. None covers a removal gate that must run
the component-absent state, with an explicit tested-state matrix column and
control-run exclusion. Open-PR review inspected titles and changed flat skill
files for the first 200 open pull requests and diff-inspected related removal,
test-matrix, and evidence-gate candidates. None targets this intent. The
open-PR list is limited to 200 entries, so later open pull requests were not
checked. Disposition: `create` one entry with notes.
