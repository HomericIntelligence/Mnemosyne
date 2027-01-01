# Notes: Over-Budget Changed Test Triage

Supporting detail for the isolation, check, and classification rules in the main skill.

## Mechanism (privacy-safe summary)

- A CI budget job reads execution evidence (per-test node identifiers, measured seconds, and the resolved integration marker state and reason for each) and classifies **changed tests only** — tests whose definitions are in the diff against the base reference. Under the default (non-strict) mode, tests not in scope are reported as non-failing.
- A stricter mode requires a complete evidence record; an absent record is a failure, not a pass.
- A changed test that exceeds the threshold **without a valid integration marker** fails the check.
- A separate report mode publishes every over-budget and borderline test for advisory review (nightly), and does not fail the build.
- The evidence plugin requires exactly one integration marker with a non-empty string `reason`; a marker state other than "valid" counts as not exempt. In the observed checker, the reason was not parsed for a duration: markers without a measured duration passed. Keep the measured duration in the reason for the author's decision record, and confirm the local validator's rules before relying on a missing field to fail.

## Module-context widening

- The changed-test classifier does not compare test bodies only. It also digests every module-level node that is not a test definition: imports, constants, fixtures, and helper functions. It compares the digest list between the base and the head.
- When one of those nodes differs, the classifier sets the whole module to changed. Every test in the module then enters the budget check, including tests whose bodies did not change.
- Consequence for the fixed set: a pull request that deletes one test helper can change the status of every test in a large module. The budget job then fails on all over-budget tests that lack a marker, not on the helper deletion itself.
- A module-level marker is not a shortcut. The evidence plugin counts the integration markers that apply to each test and accepts exactly one. A module-level marker plus an existing per-test marker gives two markers, and the recorded state is invalid. The check then fails even though a marker exists.
- Measured case: a module of subprocess tests with a 2.000 s threshold. Deleting the module helpers made 68 test definitions changed; 39 were over budget and 33 had no marker. A module-level marker produced 15 invalid duplicate states. Per-test markers on the 33 unmarked tests produced a passing check: 66 changed definitions after one more deletion, 133 observed records, 0 missing, 0 violations.

## Shared fixture setup attribution

- The measured duration of a test is the sum of its setup, call, and teardown phases. A module- or session-scoped fixture runs setup once, so its setup duration appears in the setup phase of the first test that requests the fixture in that run.
- The first consumer can exceed the threshold while its test body is fast. In an observed case, the setup phase of a module-scoped fixture that built a real repository history took about 2.3 s and caused an unmarked changed test to fail the budget.
- When several changed tests share the fixture, selection order, sharding, and filtered runs decide which consumer is first. A later run can charge another changed consumer.
- Measured case: a module-level helper deletion made every test in one module changed. Three tests used one module-scoped fixture whose setup built the real repository history. One test already had a marker. The failing run named one unmarked test at 2.30 s. Marking the remaining two consumers gave every changed consumer a valid single marker, and the budget check passed.

## Parametrized definitions and marker scope

- A changed test definition matches every selected node ID equal to the definition name or starting with `<definition>[`. For a parametrized test, all parameter cases therefore share one changed definition.
- The integration marker is declared on the test function. One marker applies to every parameter node; there is no way to mark one parameter case alone. When one case exceeds the threshold, mark the function once and expect all sibling cases to report the same marker.
- Node durations vary near the threshold. One CI run named one over-budget node in a changed parametrized definition. After that definition was marked, a later run named several other over-budget parameter nodes in other changed definitions. Per-definition markers made every node valid and the budget check passed.
- Group the reported node IDs by definition name before editing. Review every changed parametrized definition in the budget report instead of editing the single node named by the first failure.

## Cross-run variance diagnosis

- Per-test durations include host and runner load. One run can shift uniformly across unrelated modules, and definitions that sit near the threshold cross the line in that run.
- Measured case: one run failed the budget with three unmarked violations at 2.21 s, 2.23 s, and 2.70 s against a 2.0 s threshold. The violations named definitions in two unrelated modules. A comparison run of the same suite showed sixteen changed violations ranging from 2.01 to 3.74 s across seven modules. The suite-wide shift between the runs was about 0.3 to 1.1 s, uniform across modules. The tests had not changed cost; the runner had.
- Diagnostic rule: compare the named durations with a comparison run. A uniform shift across unrelated modules is runner variance. A spike localized to one definition, with its module siblings stable, is a real cost change.
- Recovery after a variance attribution: apply the normal classification to the named tests and to the near-threshold tests in the same pass. In the measured case, four more changed tests sat at 1.83 to 1.98 s, below the threshold, in the same environment. Seven tests drove real infrastructure, such as a threaded socket server, real key pairs, a database preparation CLI, a host bridge, and a full request schema. Per-test markers with measured durations passed the check.
- A variance failure does not license raising the threshold, suppressing the check, or marking a test that is not over budget.

## Verification recipe

1. Run the module with the execution-evidence plugin and write a manifest.
2. Run the budget check with the base reference, the manifest, and the configured threshold.
3. Require: status `passed`; changed definition count equal to the module's test count; missing count 0; violation count 0.
4. Confirm that each over-budget test and each changed consumer of a production-path shared fixture has exactly one marker. A helper that lists the tests and their marker counts is enough; do not add a test that asserts marker text.

## Markers and classification

- When the changed set is one definition, mark the specific test definition named by the check. Do not mark neighboring separate tests. If the measured time is a shared fixture setup, also apply the shared-fixture rule below.
- For a parametrized definition, mark the function once. All parameter nodes carry that marker because the marker is attached to the function, not to a node.
- When a module-level node changed, the changed set is the module. Mark the unmarked over-budget tests in that module and keep the existing reasons. Include every unmarked changed consumer of a production-path shared fixture in that module.
- When several changed tests share a module- or session-scoped fixture whose setup genuinely exercises the production path, mark every unmarked changed consumer. The setup time is recorded on the first consumer, so any consumer can be the failing test in a later selection or shard. Do not mark unrelated tests in that module.
- The reason string should carry at least: the measured duration and the production-path reason. Long or vague reasons do not help the author or reviewer make the decision.
- Do not use the marker as an exemption from the suite; a marked test is still executed and must still pass.

## Boundary rules

- Do not raise the threshold, weaken the threshold, or suppress the check. The gate exists to surface real slow tests.
- Do not mark a test whose slowdown is caused by a defect in the test or the code. Fix the defect, or report it.
- Do not fabricate measurements. If the duration is not reproducible locally, record the measured value reported by the CI check and say that the local re-measure was not performed.
- Do not add a marker to a test that already has one, and do not combine a module-level marker with per-test markers.
- Do not mark unrelated tests; mark the named test or the changed consumers of a production-path shared fixture that carries the setup cost.

## Cross-reference

- A related concern is a test that is correct but genuinely slow because of the production path it exercises; that is the intended marking case. The marker is not a blanket exemption.
