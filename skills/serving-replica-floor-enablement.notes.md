# serving-replica-floor-enablement — Evidence Notes

Privacy-safe supporting evidence for the main skill. Repository, organization,
model, issue, and pull-request identifiers are generalized per the privacy rules.

## Source Context

A production model-serving control plane stored each model's replica floor in
two layers: a per-model recipe with per-cluster overrides, and a deployment
policy with a slot cost and autoscale bounds for every allowed model. A change
set the default floors for model diversity: one warm replica for several model
families and two replicas for the family that carried most traffic.

## Evidence Chain Behind the Decision Rules

- **Runtime authority.** The deployment policy was unbounded, so the runtime
  resolver returned the per-cluster recipe floor. The policy floor was inert at
  runtime. The mandatory-cost check read the larger of the policy and recipe
  floors. A repository test allowed the policy floor to be zero or the recipe
  floor, but not a third value.
- **Pool existence.** The supervisor iterated only pools that had a
  desired-state record. A floor did not create that record. The live status
  showed several pools at zero replicas even though their recipe floors were
  above zero, which showed that a floor is a property of an enabled pool, not a
  start trigger.
- **Start path.** The on-demand load path rejected a model whose resolved floor
  was above zero with a protected-tier code and changed no state. A zero-floor
  model used the same path to create the pool and a time-bounded hold. The load
  path was therefore not a substitute for the operator pool start after a
  floor increase.
- **Sealed record.** The pool runtime contract hashed the resolved recipe,
  including the floor. The change rotated the records for the models whose
  floors changed. The existing release-prep re-authoring issues covered only
  some of the rotated records. A follow-up was necessary for the uncovered
  model.
- **Capacity check.** The grant check charged every declared recipe floor,
  including pools with no desired record. Its reported footprint was much
  larger than the sum of the policy floors, and much larger than the recorded
  scheduler grant. The supervisor caught the shortfall as a warning and started
  anyway. The exact counts are withheld.
- **Identity rotation.** The deployment-policy edit changed the deployment
  context identity. Requests and holds bound to the old identity need reissue.

## Review Corrections

The first plan said that the on-demand load path would become a protected
base-tier request. The source showed that it is refused. The first plan also
did not state that a floor does not create a pool. An independent source review
found both gaps and withheld a GO until the plan and the change description
stated the refusal code and the one-time operator start. The corrected head
passed a second review.

## Validation Record

- Targeted capacity, configuration, and deployment-context test modules:
  passed. The exact command and count are withheld because they identify the
  source repository.
- Autoscale capacity check: passed against the deployment node budget.
- Scheduler-grant capacity check: reported a pre-existing shortfall as a
  warning, not a refusal.
- Pull-request CI: all required checks passed. No failure was caused by the
  floor change.
- The live operator tree was not writable from the working account, so the
  source change could not apply the live floors. The change ships in the next
  release, with the one-time operator pool start for the pools that had no
  desired-state record.

## Provenance

Lesson extracted at the end of a floor-policy change on 2026-11-10. The change
merged with full CI. The source repositories, model names, issue numbers, and
fleet counts are withheld; the decision rules and the failure modes are the
durable content.

## Amendment 2026-12-17: Selected engine variant and incidental test fixtures

A follow-up zero-floor change hit two gaps that the original entry did not
cover.

- **Selected engine variant.** The model recipe declared a base engine and one
  variant. The variant carried its own top-level floor and complete per-cluster
  overrides. An unbounded deployment selected the variant through
  a cluster pin. The variant cluster recipe replaced the base cluster recipe,
  so editing the base cluster floor and the deployment policy to zero left the
  resolved runtime floor above zero. The change set the variant floor to zero
  and verified every resolved engine view.
- **Incidental test fixtures.** Three unrelated capacity-warning tests in two
  modules named the demoted model. They did not assert the production floor;
  they used the model's positive recipe floor to make a capacity warning fire.
  When the floor became zero, the warning disappeared and the tests failed. The
  tests were changed to use a different model with a positive recipe floor or a
  bounded test policy that declared the floor. The protected-floor list test and
  comments also changed.

Validation for the amendment: focused tests passed after the fixture updates
(the exact command and count are withheld because they identify the source
repository); the full CI run passed on the final head, including lint,
typecheck, documentation generation, capacity checks, and all test shards.

## Amendment 2026-12-19: Recipe slot cost across checked-in contexts

A follow-up engine-shape change for a small group of models hit a gap that
the original entry did not cover. The recipes moved to a new engine and a new
parallelism, which changed the per-replica slot cost. The production lanes
were already consistent after an upstream floor change, so the checked-in
non-production contexts kept the old slot cost. The capacity check failed in
CI across the non-production lanes. The change updated the per-replica slot
cost in every checked-in context that declared the models and reconciled the
tests that pinned the old exact cost: two capacity-warning tests that used the
model's cost as an incidental fixture and one service test that named a model
dropped from the contexts. No runtime change was needed; only declarations
and tests moved.

Validation for the amendment: focused capacity, deployment-context and
paths tests passed after the fix (the exact commands and counts are withheld
because they identify the source repository); the full CI run passed on the
final head of the change, including capacity checks and all test shards.

## Amendment 2026-12-22: Deployed-tree floor residue

A release retired two pools from the deployment policy and already carried
their new floor value in the release-tree recipes. The deployed config-tree
copies still carried the old floor in the cluster block, so the supervisor
kept a floor-1 pool for each retired model, reported `floor_breach` with no
pending job, and refused every replica issuance with a missing-artifact
error. The flat deployment-policy value was already correct; only the
deployed recipe cluster block was stale.

The first repair attempt used the typed config set on the cluster key. The
surface refused it because the model settings schema is flat; cluster blocks
live in the recipe, not in the settings. The second attempt set the flat
setting and re-pinned. The pin re-resolved, but the floor stayed 1: the
supervisor materializes the pinned recipe and resolves the launch view from
it, so the cluster block wins. The effective repair re-seeded the recipe
from the release tree with the typed config sync, then re-pinned the pool
with the typed adopt-config. On the next supervisor pass both pools
reported `tiers: {floor: 0}` and `state=off`, and the issuance refusals
stopped (the grouped refusal count stayed stable, with no new line).

Validation for the amendment: the typed commands ran against the live
operator surface and each recorded an operation result; the floor change
was read from the supervisor public status record (freshness under 10
seconds) and from the per-pool status records. The lesson was generalized
before delivery: no cluster, model, path, hostname, repository name, or
issue ID appears in the main entry or this note.

## Amendment 2026-12-22: Model-setting floor ownership and explicit scope

A configuration ownership migration moved the per-model replica floor and
runtime settings from a deployment policy section into seeded model settings
and shared per-lane defaults with per-cluster overlays. The migration exposed
four coupled gaps:

- **One floor rule across consumers.** Some consumers used
  `max(explicit, recipe)`, some let a recipe-only model inherit a positive recipe
  floor, and some treated an absent deployment context as production on a
  fallback cluster name. The change introduced one resolver: production lane
  only, explicit model setting including zero overrides the recipe default, an
  unset configured model inherits the recipe floor, a recipe-only model has
  floor zero, and an absent context or lane reports no protected floor.
  Capacity validation, runtime bounded views, operator notes, pool-record
  retention, scale floors, and supervisor fallbacks now call the same rule.
- **Release-owned sync keys only.** Reconciliation compared every model-setting
  key even when the release default omitted it, so an administrator-only
  per-cluster setting looked changed and could be overwritten. Reconcile now
  compares only keys present in the release default, and sync preserves an
  administrator-only key and its administrator origin.
- **Pin replacement after sync.** Pin adoption used release defaults instead of
  the current synced model file, so an administrator-only setting vanished from
  the replaced pin. A later change also found that when the model write was
  refused, pin adoption fell back to a sparse default model object and replaced
  the pin. Pin adoption now uses current configured settings, falls back to
  release defaults only so the floor refusal still runs, and keeps the prior
  pin on a refused write.
- **Writer and reader agreement.** The same migration verified that release
  authoring reads staged model defaults with the cluster overlay before seeding
  and that a retired per-model profile map accepted by an admin writer cannot be
  silently discarded by the reader; non-empty retired writes are refused and
  retired model names are rejected in both neutral and legacy map keys.

Validation for the amendment: focused local tests covered explicit zero
override, unset fallback, recipe-only zero, non-production and absent-context
zero, administrator-only settings across sync and pin replacement, and a
refused model write that keeps the prior pin. All required hosted checks
passed. Exact commands, counts, repository names, model names, and issue
identifiers are withheld because they identify the source repository.
