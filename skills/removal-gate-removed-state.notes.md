# Notes: removal-gate-removed-state

Privacy-safe supporting evidence. Organization, product, model, path, and issue
identifiers are generalized.

## Source engagement

A documentation-only review of a runtime-overlay candidate-image test page
found three defects:

- The removal gate for two pools named live-image runs whose test
  configuration kept the overlay mount installed, so the gate could never
  exercise the removed state. The candidate runs designed to prove removal
  were not submitted.
- The test matrix showed the production overlay list and the tested image
  digest, but it had no column for the tested mount state, so a reader had
  to infer whether a run removed the mount.
- One multi-mount pool had no removal gate.

The review was read-only. The page and the cookbook evidence were not
changed, no test ran, and no build was executed.

## Evidence and fix

- The page's removal-gate section named live-image runs 1, 2a, and 4, whose
  tested configuration kept the overlay mount, and omitted the
  component-absent runs designed to retire the mount. The removal gate for the
  other pool correctly named its no-mount run. Verified against the page's
  test matrix and the cookbook mount declarations.
- The matrix showed the production overlay list and the tested image digest
  but no tested-state column, and the removal section named no gate for the
  multi-mount pool.
- No gate was passed and no run was started. The page changes are pending in
  the PR under review.
- Validation was read-only inspection: the page's matrix, gate, and cookbook
  and contract-test citations were checked against the repository. No build,
  test run, scheduler command, or live removal run was executed.

## Disposition and duplicate check

Merged corpus candidates checked: `evidence-gated-record-retirement`,
`workaround-demolition-wave-strategy`, `fleet-model-smoke-validation`,
`containerized-serving-smoke-verification`,
`before-after-comparison-baseline-validation`,
`testing-retired-lever-inertness-guard`,
`layered-artifact-removal-verify-fallback-content`, and
`derived-artifact-gate-non-vacuity`. None covers a removal gate that must run
the component-absent state, with an explicit tested-state matrix column and
control-run exclusion. Open-PR listing inspected all 200 listed open pull requests by title and
changed flat skill files. Only two touch removal-adjacent targets
(#4774 on a policy-field-removal skill, #4730 on a deprecated-API
removal-plan review), and neither covers this intent; both are distinct. No
open PR targets this intent except this PR itself. The tool returned exactly
200 entries at the limit, so later open pull requests beyond the tool's
listing were not checked. Disposition: amend this entry (existing PR #4868) with the corrected evidence and duplicate-check record; do not create a second entry for the same intent.
