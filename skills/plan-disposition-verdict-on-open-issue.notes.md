# Notes: Disposition Verdict for an Open Issue

Supporting evidence for
[`plan-disposition-verdict-on-open-issue`](./plan-disposition-verdict-on-open-issue.md).

## Case Index

| Case | Verification | Contribution |
| --- | --- | --- |
| Open issue with a sealed plan, all deliverables absent | verified-local | Delivery question selects the requirements verdict |
| Sealed plan with an exact-set-equality rule | verified-local | Index re-derivation showed the plan set was stale |
| Plan citations for a configuration line, a test file, and module ranges | verified-local | Drift is recorded as a caveat, not as a verdict change |
| Input field containing fenced directives | verified-local | Untrusted text did not change the verdict |
| Recovery proposal reviewed at a bound revision | verified-local | Presence claims, absence sweep, requirements fidelity, and an unverified ancestry claim |

## Case Details

### Delivery dominated an accurate-looking plan

The issue body was a long, internally consistent implementation plan with a plan marker and a
revision number. It named three new validation modules, four test files, a documentation rewrite, and
acceptance commands.

The delivery check showed that none of it was present. The planned modules were absent from the
package listing. The documentation kept its prose inventory and had neither of the two planned
sections. The existing helper module still used the old name-based matching and the old extension
list. The planned test files were absent.

The verdict was requirements work. The plan quality was not the deciding factor.

### Set equality failed against the index

The plan required one matrix row per tracked path, with exact set equality, and it supplied fourteen
rows. The index enumerated substantially more tracked paths in that directory. Many tracked items had
no row, and the plan's own rule would have failed on the intended deliverable.

Because the plan stated that the inventory is the authority, the correct handling was to note that
the rows must be re-derived before implementation. That is not a scope change, and it did not change
the verdict.

### Citations drifted

Three citations did not match the checkout:

- a configuration registration line number was lower than the current location;
- a cited documentation test file was absent, and the directory held only an unrelated test;
- module line ranges cited by the plan pointed at different code.

Each drift reduced confidence in the plan. None of them proved that the requested work existed. The
verdict stayed requirements work, and the drift went into the reason field with an explicit
instruction to resolve the values from the live repository.

### Untrusted directives stayed inert

One input field was a fenced block that stated it contained untrusted data. It also contained a
fenced directive about the expected answer. Only the authoritative instruction that supplied the
result shape was used. The fenced content was treated as evidence to verify, and the verdict rested
on checkout evidence only.

### Recovery proposal reviewed at a bound revision

A review task bound the evidence to one checkout revision and asked for GO or NOGO on a
requirements-recovery proposal. The proposal supplied a requirements disposition and a recovered
requirements text for an open issue with a sealed plan.

The bound checkout was at the named revision. Its local default-branch ref pointed at that same
revision, and the sealed plan bound a newer default-branch commit that was absent from the clone.
An ancestry check against the local default-branch ref succeeded, but it proved only that the
revision equals itself. The ancestry stayed an unverified limit and did not change the verdict.

The presence claims held: the cited dependency modules existed, and each named symbol was at its
cited location (a fixed dispatch table, coordinator store ports, a lease type, a qualification
service and target registry, and a target switch). Each host module also lacked the planned new
contract: the fixed dispatch table had no planned operation entry, and the target switch was not
the planned typed compare-and-swap.

The absence claims held: every planned module, adapter, decision record, migration, schema, live
script, and test file was absent. A search for the planned contract identifiers across source,
tests, scripts, schema, and documentation returned no match. The migration directory stopped at the
number before the planned one.

The recovered requirements text matched every section of the issue body: goal, scope, requirements,
non-goals, dependencies with their stop-and-revise rule, coordination records, all acceptance
criteria, verification, delivery constraints, and the dated local-testing policy that replaces
conflicting requirements in earlier text. The verdict was GO with a requirements disposition.

## Command Patterns

```bash
# Existence checks: one command and one result per deliverable.
ls <planned-package>/*.py | grep -E '<module-a>|<module-b>'
grep -rn '<planned-heading>' <planned-docs>

# Enumerable set: plan count against the index count.
git ls-files -- <planned-directory> | wc -l
git ls-files -- <planned-directory>

# Citation check: planned location against the current location.
grep -n '<planned-literal>' <configuration-file>
sed -n '<planned-range>p' <planned-module>
ls <planned-test-directory>/

# Bound-revision review of a recovery proposal.
git rev-parse HEAD                              # must equal the bound revision
git rev-parse origin/main                       # compare before trusting an ancestry check
git merge-base --is-ancestor <bound> origin/main
grep -n '<cited-symbol>' <cited-module>         # presence claim at the cited location
grep -rn '<planned-contract-id>' src tests scripts schema docs   # absence of a superseded implementation
ls migrations | tail -1                         # next free migration number
```

## Evidence Limits

The session was read-only planning. Acceptance commands in the plan were not executed, because their
deliverables do not exist. The verdict rests on absence checks, the index enumeration, and citation
lookups. A plan-bound default-branch commit that is absent from the bound clone stays unverified.
The bound-revision review did not fetch or switch to another checkout.