---
name: ci-test-partition-new-modules
description: "Classify each new test module in the repository CI partition inventory in the same change, choose its tier by sibling-suite locality, and prove the partition locally with the runner's own loader. Also check that the tier a module lands in actually completes on a passing run, because a correctly classified module can still be untested. Use when: (1) a change adds a test module to a repo whose test runner requires an explicit partition of every discovered module, (2) every CI shard fails fast at configuration with an unclassified-modules partition error while lint, typecheck, and docs stay green, (3) you must decide which of several inventory lists a new module belongs to, (4) modules in a suite directory that the tiers never select fail a union invariant while the suites run through a separate runner, (5) a test fails locally with no explanation while report checks are green, (6) a larger profile (a promotion or nightly run) fails tests that the fast pull-request profile passed, and you must decide whether the failure is branch-specific, flaky, or already broken on the default branch, or (7) a change adds a test to an existing module that the fast pull-request profile does not select, and you must decide whether the new test runs at the merge gate."
category: ci-cd
date: 2026-10-26
version: "1.4.0"
user-invocable: false
verification: verified-ci
tags: [test-tier, module-partition, inventory-gate, unclassified-modules, fail-closed, shard-config-failure, sibling-locality, new-test-module, nontier-family, union-invariant, tier-coverage, unexecuted-module, aborted-shard, green-signal, promotion-profile, nightly-history, flaky-triage, existing-module, merge-gate-coverage, exclusive-partition, ci]
---

# Classify New Test Modules in the CI Partition Inventory

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-10-26 |
| **Objective** | Add new test modules without breaking a CI gate that must partition every discovered test module into explicit lists. |
| **Outcome** | Successful; the hosted run went green on all shards after each new module was classified in the same change. |
| **Verification** | verified-ci; the first hosted run failed every shard at configuration, the corrected run passed, and the change merged. |

Some CI profiles do not discover their test set at run time. They read an inventory
of explicit lists, for example a pull-request tier and a nightly tier, and require
the lists together to partition every discovered test module exactly: no module
unclassified, no listed module missing from the tree.

A change that adds a test module without adding its inventory row breaks that
partition. The failure signature is distinctive: every shard of the test job
fails in seconds at configuration, before any test runs, with an error of the
shape `... do not partition ... : unclassified modules: <paths>`; lint,
typecheck, docs, and other gates stay green.

A second shape exists for modules that the tiered profiles must never select,
for example integration or real-identity suites in their own directory that run
through a separate script or workflow. Their union invariant has the shape
`<tiered modules> ∪ <nontier families> == all discovered modules`. Only the
shard or job that executes the inventory test fails with a union error, while
the other shards pass. Do not add these modules to a tier list. Extend the
runner's module discovery to enumerate the new directory as a nontier family.

## When to Use

- A change adds a new test module at a root that a CI inventory partitions.
- The test job fails uniformly and fast across every shard with a configuration
  error that names unclassified modules, while every other check passes.
- You must choose which of several inventory lists (for example a pull-request
  tier or a nightly tier) a new module belongs to.
- A change adds a suite in a directory that the tiered profiles never select,
  and only one shard or one suite job fails a union invariant.
- A local pre-push check must prove the same partition the hosted runner enforces.
- A promotion or nightly profile fails tests while the fast profile on the
  default branch was green, and you must classify the failure before you
  report it as branch-specific or flaky.
- A change adds a test to an existing module that the fast pull-request
  profile does not select, and you must state whether the new test runs at the
  merge gate.

For the opposite gate shape, read the related entries: a changed-path gate
classifies the diff and keeps rows for deleted paths, and a frozen-set guard
pins a literal enumeration that a change edits directly. This entry covers the
tree-partition gate.

## Verified Workflow

### Quick Reference

```bash
# In the SAME change that adds the module:
# 1. Add its path to the inventory list of its nearest behavior sibling.
# 2. Prove the partition locally with the repository's own loader, not by eye:
python3 - <<'PY'   # adapt the import to the repository runner module
import the_runner
inv = the_runner.load_inventory(<tier inventory file>)
print(len(inv["pr_modules"]), len(inv["nightly_modules"]))
PY
# 3. Run the tests that cover the tier configuration itself:
<test runner> <ci workflow/tier test module> -k <tier or inventory filter>
```

### Suggested Approach

1. Identify the gate shape before you choose a rule. A tree-partition gate
   requires the classified set to equal the discovered modules: an added module
   needs a row, and a removed module must lose its row. This is the opposite of
   a changed-path (diff) gate, where a deleted path keeps its classification
   row. Do not reuse a diff-gate rule on a partition gate.
2. Decide whether the tiered profiles select the new module. A module the
   profiles never select, for example an integration or real-identity suite
   that runs through a separate runner, must not get a tier row: the list
   identity invariants reject modules outside the tiered roots, and the tiers
   would run the suite without its required environment. Instead, extend the
   runner's module discovery to enumerate the suite directory as a nontier
   family so the union invariant closes. Document the nontier semantics in the
   discovery contract. A family addition outside the tiered roots changes no
   pinned root count.
3. Classify by sibling-suite locality. Place the new module in the same list as
   the existing module whose runtime cost and dependencies it most resembles,
   for example the suite it extends. Look up that sibling's list instead of
   reasoning from the new module alone. When the local ordering is thematic or
   alphabetical, insert the row next to the sibling so later readers find it
   with its family.
4. Keep the inventory edit in the same change as the new modules. The gate runs
   inside the test job, so a follow-up fix arrives only after every shard of
   the merged-queued change has already failed.
5. Prove the partition locally before push. Run the repository own inventory
   loader or validator, the same code the runner uses, and the tests that cover
   the tier configuration. Reading the lists does not prove the partition; the
   loader checks both directions (unclassified and stale modules) and is cheap.
6. Recognize the blast-radius signature on hosted CI. Uniform sub-minute shard
   failures with all other check families green point at job configuration,
   not at test behavior. Read one shard log first instead of re-running tests.
   Attribute each failing check family separately: when several families are
   red, a lane-caused invariant failure can hide behind foreign breakage with
   the same red badge. The union error text names its own missing modules.
7. Do not stop at classification. A row proves the partition, not that the
   module executes. A module in a tier that report checks do not run is
   unguarded between the tier's runs, and a tier shard that aborts partway
   leaves its later modules untested. Before you trust green, prove the module
   ran: select the tier's own runner for its shard and confirm the module's
   node IDs appear in the collected or reported set. A JUnit case count that is
   far below the shard's expected count is the signal that the shard stopped
   early and its remaining modules never ran.
8. Triage a larger-profile failure from the tier configuration, not from the
   fast profile. When a promotion or nightly run fails tests that the
   pull-request profile passed, first read the tier configuration and record
   which profiles select each failing test. If the fast profile does not
   select the test, its green result is no evidence. Then read the latest
   default-branch run of a profile that does select the test, for example the
   scheduled nightly run. If that run fails on the same tests, the failure is
   already on the default branch: fix it there and do not label it flaky or
   specific to the promotion branch. Call a failure branch-specific only after
   a default-branch run of the same profile passed the same tests at a
   comparable commit. Do not say that a test "passes on the default branch"
   until you have named the run and the profile that executed it.
9. Check the tier of the module path before you claim merge-gate coverage for
   a new test. Adding a test to an existing module does not change the
   inventory, so no partition gate fires and the fast test job can be green
   without running the new test. Confirm that the module path is in the fast
   tier list, not only that discovery classifies it. The tier lists are an
   exclusive partition: the loader rejects a module in both lists, and a move
   out of the heavy tier removes the module from that tier's selection.
   Measure the module's runtime before you propose the move. When the move is
   not viable, record the merge-gate coverage limit and put the new test in a
   module that the fast profile selects, or accept heavy-tier-only coverage
   explicitly. Do not report the new test as a merge-gate regression guard.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Fix the inventory after the source change merges | Pushed the new modules and the green local suites, planning to adjust CI data later | Every hosted shard failed at configuration with `unclassified modules`; merge was blocked while lint, typecheck, docs, and policy checks all passed | The partition gate runs inside the test job configuration stage; the inventory rows must land in the same change as the modules |
| Read the lists instead of running the loader | Compared the two inventory sections by eye after adding rows | An eye-level read cannot check the reverse direction (a stale row for a missing module) and cannot confirm the lists still partition the tree | Run the runner's own loader locally; it validates both directions at once and costs seconds |
| Copy a changed-path gate rule onto the partition | Considered keeping rows for removed modules, as a diff-classification gate requires for deletions | A tree-partition gate rejects a row for a missing module as stale (`unknown modules`), the opposite deletion rule | Identify the universe the gate classifies first: tree (additions need rows, removals lose rows) versus diff (deletions keep rows) |
| Classify a nontier suite into a tier list | Considered adding the modules of a new suite directory to a pull-request or nightly list to close a union invariant | The list identity invariants require the lists to equal the tiered root modules, so non-root rows break the invariant they were supposed to repair; the tiers would also run suites that need a separate runner environment | Close the union at discovery: name the suite directory as a nontier family in the runner; keep tier lists root-only |
| Attribute every red check to one known cause | Assigned an inventory-invariant failure in one shard to the same foreign typecheck breakage that reddened neighboring gates | The union error named unregistered suite modules, a lane-caused first cause that earlier full runs had masked behind the foreign failures | Attribute each failing check family on its own error text; repair the lane-caused family and report the foreign one separately |
| Trust a green report job as proof the module ran | Treated a passing pull-request test job as evidence that every change-covering module executed | The module was correctly classified in the heavier tier, so no partition gate fired; the pull-request profile never selected it, and the heavier tier's shard aborted partway before reaching it | Confirm the module's node IDs appear in the tier's collected or reported set; a green job only proves the profile it ran, not that the module executed |
| Call a promotion failure branch-specific | Said the failing tests passed on the default branch because its pull-request profile was green | The tier configuration placed the tests only in the nightly and promotion tiers, so the fast profile never ran them; a refactor had broken them, and the default-branch nightly run had failed on the same tests for several days | Read the tier configuration and the latest default-branch run of the profile that selects the test before you call a failure flaky or branch-specific |
| Repair the visible failure and stop there | Fixed the reported failure in one module and closed the issue, assuming the rest of that module was covered | Other failures in the same module had already reached the default branch under green report checks, for the same reason | When a red is found in a module that report checks skip, run that module locally at once to find its other failures before you report |
| Add a heavy-tier module to the fast list so the new test runs on pull requests | Listed the module in both tier lists | The loader rejects overlapping lists and requires the two lists to partition all root modules | The tier lists are an exclusive partition. A module gets fast-tier coverage only by a move, which removes heavy-tier selection and adds the module's full runtime to each pull request |

## Results & Parameters

### Configuration

```yaml
# Inventory shape this rule covers (names vary by repository):
version: 1
pr_modules:
  - tests/test_<sibling>.py
  - tests/test_<new>.py        # same change as the module
nightly_modules:
  - tests/test_<heavy sibling>.py
```

### Expected Output

- The local loader validates the file and reports both list counts.
- The tier-covering tests pass.
- The hosted test job starts shard execution instead of failing at
  configuration; the remaining check families keep their earlier results.
- For a nontier family, the discovery returns the suite modules beside the
  tiered modules, the union invariant closes with no inventory edit, and only
  the suite's own runner selects the suites.
- For a tier-coverage check, the module's node IDs appear in the tier runner's
  collected set, and the shard's reported case count matches its expected
  count. A reported count far below the expected count means the shard stopped
  and its later modules never ran.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A Python monorepo with a tiered module inventory | Five new test modules; first hosted run failed all shards at configuration, corrected run green and merged | Measured case and classification counts in [notes](ci-test-partition-new-modules.notes.md) |
| A Python monorepo with tiered root lists plus suite directories on separate runners | Six suite modules in a new directory; one shard and the suite job failed the union invariant; a discovery fix passed the tier tests locally, and the hosted run went green and merged | Second measured case in [notes](ci-test-partition-new-modules.notes.md) |
| A Python monorepo with a report tier and a heavier tier | One already-classified module failed locally while the report job was green; the heavier tier's shard aborted partway below its expected count; three separate failures in that module had reached the default branch | Third measured case in [notes](ci-test-partition-new-modules.notes.md) |
| A Python monorepo with a fast pull-request tier and heavier nightly and promotion tiers | A promotion pull request failed three tests that a refactor had broken; the fast profile never selected them, and the default-branch nightly run had failed on them for days | The fix went to the default branch; the promotion was not the cause |
| A Python monorepo with a fast pull-request tier and a heavy nightly tier | A tests-only pull request added one test to a module already in the heavy tier; the fast profile stayed green and never ran the new test; the full module took about 46 minutes with many pre-existing environment failures | Fourth measured case in [notes](ci-test-partition-new-modules.notes.md) |

## Related Entries

- [changed-path-gate-deletion-classification](changed-path-gate-deletion-classification.md) — the diff-classification gate with the opposite deletion rule
- [planning-frozen-registry-guard-co-update](planning-frozen-registry-guard-co-update.md) — co-updating a pinned enumeration that a frozen-set guard asserts
