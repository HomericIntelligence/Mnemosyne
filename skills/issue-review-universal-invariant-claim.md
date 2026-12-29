---
name: issue-review-universal-invariant-claim
license: BSD-3-Clause
description: "Verify an issue plan's universal file-population claim and its cited invariant test at the bound base before accepting an existing-coverage premise. Use when: (1) a plan says every matched configuration file, context, or entry declares a field, (2) the plan cites a named invariant test as coverage that already exists at the base, (3) the plan proposes only residual behavior tests while the mechanism and its invariant are claimed green, (4) a reviewer must decide whether the newest scheduled run of the cited test makes the coverage claim true, or (5) the plan states the target test module runs in the pull-request gate."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - issue-review
  - plan-review
  - universal-claim
  - invariant-test
  - existing-coverage
  - glob-enumeration
  - test-tier
  - nightly-run
  - stale-green
  - base-commit
  - merge-gate-coverage
---

# Issue Review: Verify a Universal Invariant Claim and Its Cited Test

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a plan's universal claim over a globbed file population and its cited invariant test are true at the bound base, before accepting an existing-coverage premise. |
| **Outcome** | Operational. An independent issue-plan review enumerated the globbed set at the bound base, found one sibling file without the declared field, confirmed the cited invariant test failed in the newest scheduled run, checked the module's tier, and published a round-1 NO-GO with required accuracy findings. |
| **Verification** | verified-local; base-tree reads at the bound commit and read-only hosted run reads. No implementation or test run is claimed. |

An issue plan can say the mechanism already merged and that only residual behavior tests
remain. Its evidence block then cites "existing coverage": a named invariant test and a
statement that every file of a kind declares a field. Those two claims are checkable facts,
not a premise. A sibling file registered after the field arrived can lack the declaration,
and the invariant test that globs the directory then fails. The fast pull-request gate stays
green when the test module sits in the scheduled (nightly) tier list.

## When to Use

- A plan states a universal property over a globbed file population: "every context declares
  `<field>`", "all files in `<dir>` set `<option>`", or "each entry carries `<key>`".
- The plan cites a named invariant test as "coverage that exists at the base" and proposes
  only residual behavior tests.
- The plan states that the target test module runs in the pull-request gate.
- You must decide whether the newest completed scheduled run of the cited test confirms or
  refutes the plan's existing-coverage premise.
- A plan review needs to tell a required accuracy finding from an out-of-scope red nightly
  observation.

## Verified Workflow

### Quick Reference

```bash
# 1. Enumerate the population at the bound base. Do not use the plan's count.
git ls-tree --name-only <base> <dir>/
git show <base>:<path> | grep -n "<field>"

# 2. Read the cited invariant test's selector and assertion at the base.
git show <base>:<test-file> | grep -n -A10 "def <invariant-test>"

# 3. Read the target module's tier from the partition inventory at the base.
git show <base>:<tier-inventory> | awk '/^[a-z_]+:/{k=$0} /<module-path>/{print k, NR": "$0}'

# 4. List the newest completed scheduled runs of the default branch.
gh run list --repo <owner>/<repo> --workflow <nightly-workflow> --limit 5 \
  --json databaseId,conclusion,createdAt,headSha

# 5. Read the failing set of the newest run for the cited test name.
gh run view --repo <owner>/<repo> --job <job-id> --log | grep -E "FAILED|ERROR|AssertionError"
```

### Suggested Approach

1. **Bind the plan's base and its claimed population.** Take the base commit the plan binds.
   Identify the directory and name glob that the universal claim and the cited invariant test
   use. Treat the plan's count ("this file and the N other files") as a hint, not the set.
2. **Enumerate the globbed set at the base.** List every file that matches the same pattern
   at the base commit, then read each member's declaration with `git show <base>:<path>`. A
   sibling registered before the field existed can lack the declaration. If one member lacks
   it, the universal claim is false even when the field and most files are correct.
3. **Read the cited test's assertion at the base.** When the invariant test iterates the glob
   and asserts the property on every match, a missing sibling makes the test fail on that
   file. Record the test name and the exact assertion.
4. **Check the cited test in the newest scheduled run.** Test existence in the tree and a
   green fast pull-request gate do not prove the invariant holds. The test module may be in
   the scheduled (nightly) tier that the fast gate never selects. List the newest completed
   scheduled runs of the default branch and read the failing job's log for the test name and
   its assertion message. A newest run that fails on that test makes the cited coverage
   stale red, not green.
5. **Read the tier inventory before repeating a merge-gate coverage claim.** Find the target
   module in the partition inventory and record whether it is in the fast pull-request list
   or the scheduled list. If it is in the scheduled list, the pull-request gate does not run
   the new tests; state the merge-gate coverage limit instead of claiming pull-request
   coverage.
6. **Dispose in the review.** A false universal claim or a cited invariant test that the
   plan presents as existing green coverage is a required finding (stale evidence). Give the
   enumerated set, the missing sibling, the run identity, the failing test, and the
   assertion. Ask the plan to correct its coverage premise. A red scheduled run on surfaces
   the plan does not claim, or that the issue does not require, is residual risk only and
   must not expand scope.
7. **Bind citation anchors to the base.** Re-check the plan's line citations at the base
   commit. A stale line number whose symbol is unambiguous is a nit, not a blocker.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Trusted the plan's file count | Accepted the plan's list of the declaring files as the full population | A later-registered sibling matched the same glob and lacked the declared field | Enumerate the globbed set at the bound base; the plan's count is not the population |
| Treated the test's existence as green coverage | Cited the invariant test and its range from the plan without reading a run | The test existed in the tree but failed in the newest scheduled run on the missing sibling | Look up the newest scheduled run for the cited test; existence is not a passing result |
| Assumed the fast gate runs the module | Repeated the plan's statement that pull-request CI runs the module | The module sat in the scheduled tier list, so the fast gate never selected it | Read the test-tier inventory before claiming merge-gate coverage |
| Raised a line-number drift as a blocker | Made a stale line citation a required finding | The cited symbols were present and unambiguous; the drift did not change the decision | Keep line-number drift a nit when the symbol and claim are correct; bind anchors at the base |
| Treated every red nightly test as a finding | Planned to reject the plan for all failures in the newest scheduled run | Most failures were on surfaces the plan did not claim and the issue did not require | Tie the finding to a plan claim; record out-of-scope redness as residual risk only |

## Results & Parameters

### Configuration

```yaml
universal_claim_check:
  base: "<declared base commit>"
  population_glob: "<dir>/<prefix>*.yaml"
  invariant_test: "<test name>"
  tier_inventory: "<inventory file>"
  newest_run_query: "newest completed scheduled runs for the default branch"
  disposition:
    missing_member_or_red_cited_test: "required finding; stale coverage claim"
    out_of_scope_red_surface: "residual risk only; no scope growth"
    module_outside_fast_tier: "state the merge-gate coverage limit"
    stale_line_number_unambiguous_symbol: "nit"
```

### Expected Output

- The enumerated file set at the base and the missing member, or confirmation that every
  member declares the field.
- The newest scheduled run identity and the cited test's result from the job log.
- The target module's tier placement.
- A review finding or residual-risk entry that matches the evidence.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Python service monorepo with a tiered test inventory | Independent issue-plan review, round 1 in a bounded plan exchange; a residual tests plan cited an invariant test as existing coverage and claimed every configuration context declares an allow list | Generalized evidence in [notes](issue-review-universal-invariant-claim.notes.md). |

## References

- [ci-test-partition-new-modules](ci-test-partition-new-modules.md) — tier inventory, merge-gate coverage, and merges that the fast profile never selects.
- [verification-evidence-audit](verification-evidence-audit.md) — evidence rules for passing-check and CI claims.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — verify plan premises and populations against the authoritative source.
- [stale-plan-already-resolved](stale-plan-already-resolved.md) — decide whether an earlier claim already holds at the current revision.
