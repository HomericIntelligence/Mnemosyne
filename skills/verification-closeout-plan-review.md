---
name: verification-closeout-plan-review
license: BSD-3-Clause
description: "Independently review a verification-and-closeout issue plan that claims an already-merged change satisfies the issue, then choose GO or NO-GO with base-bound evidence. Use when: (1) the plan has an empty-diff disposition and cites exact file and line claims as satisfied at a base commit; (2) the plan cites a red-checked regression test with local and hosted evidence; (3) the newest hosted run is broadly red and a disclosed unrelated node fails at the base; (4) the push-triggered CI profile excludes the tested module; (5) a reviewer must decide whether a disclosed pre-existing failure blocks the closeout or is an out-of-scope follow-up; (6) the plan claims a check or validation runs before a protected action and the statement order is the control; (7) a fresh push CI run at the exact base head is green while a newer wider run is red at an ancestor of the base with failures in unrelated modules; (8) the plan restores exact skipped test node IDs by removing temporary-exception manifest entries and cites hosted per-case passes inside scheduled runs whose whole-run conclusions are failure; (9) the reviewer host has no host-enforced execution boundary, or the plan excludes the red state through a cited tracker issue or policy document; (10) an issue-named test is absent at the base and the plan discloses its contract moved; (11) the declared selection fails at the base on an unrelated invariant owned by another open issue; (12) the plan discloses an owner decision to defer dedicated behavior tests and the covering fixtures execute empty target trees; or (13) the plan lists a sample of failing cases from a broad red run and claims no failing case touches the changed boundary; (14) the issue has no acceptance-criteria section and the plan maps the issue's own fix bullets as the operative requirements; (15) an earlier issue comment states a merge order or landing path that later events inverted; or (16) the plan credits a promotion or merge commit for a line whose authoring commit predates that merge on the default branch."
category: evaluation
date: 2026-12-29
version: "1.5.0"
user-invocable: false
tags: [issue-review, plan-review, verification-closeout, already-merged, empty-diff, base-commit, detached-worktree, red-check, mutation-probe, junit, per-case-outcome, ci-profile-absence, merge-provenance, preexisting-failure, out-of-scope, order-dependent-test, review-exchange, ordering-claim, statement-order, hosted-run-ancestry, worktree-ownership, zero-finding-go, quarantined-test-restoration, exception-manifest, skip-hook, hosted-only-verification, testcase-disjointness, cited-review-records, tracker-attribution, nonblocking-fyi, test-relocation, pickaxe, selection-failure, deferred-test-decision, coverage-fixture-shape, boundary-claim, failing-module-intersection, absent-acceptance-criteria, fix-bullet-map, stale-merge-order-comment, line-attribution, git-log-l, host-environment-cascade]
---

# Verification-and-Closeout Plan Review

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Prove a closeout plan's claims at the bound base, adjudicate its disclosed failures and anomalies, and deliver a GO or NO-GO verdict. |
| **Outcome** | Operational. Round-1 reviews verified base-bound citations and statement order, re-ran named tests, reproduced red proofs, read hosted per-case artifacts and run ancestry, checked merge/repair provenance, verified named-test relocations and disclosed selection failures, adjudicated a disclosed deferred-test decision and a sampled red-run boundary claim, mapped absent acceptance-criteria from issue fix bullets, adjudicated inverted stale merge-order comments and line-level attribution, classified host environment cascades, and delivered GO verdicts via the exchange helpers. |
| **Verification** | verified-local: hosted-only restoration (two nodes unskipped in four red runs), zero-diff mode control (33 passed), evidence-only profile review (removed named test verified by pickaxe; replacement pins 10 passed; `-k` selection 11 passed, one disclosed unrelated sentinel owned by an open issue), a closeout review with empty fixture trees (deferred-test decision nonblocking; sampled red run confirmed by failing-module intersection), and an empty-criteria closeout review (exact node 1 passed; host module cascade one environment permission-probe signature; both pull-request records and `git log -L` line attribution verified; GO with two FYI findings). |
| **Version** | 1.5.0, minor bump: adds empty acceptance-criteria fix-bullet mapping, stale merge-order comment adjudication, line-level attribution, and host environment-cascade classification (carries the 1.4.0 workflow). |

## When to Use

- An issue plan has a verification-and-closeout disposition: the requested change is already on the
  default branch, and the implementation scope is an empty diff.
- The plan claims requirements are "satisfied at base" with exact file, line, and range citations.
- The plan cites a regression test that is red-checked against unfixed code and green locally and in
  a hosted run.
- The plan discloses anomalies: a broad red nightly run, an unrelated failing node, a module absent
  from the push-triggered CI profile, or a merge that completed while an unrelated check was red.
- The plan claims that a guard, mode check, or validation runs before a protected action (for
  example, a refusal precedes a byte read or a temporary-file check precedes an atomic replace),
  so statement order is part of the claim.
- A fresh push CI run at the exact base head is green, and a newer wider (scheduled or nightly)
  run is red at a commit that is an ancestor of the base with failures in modules outside the
  plan scope.
- The issue restores exact skipped test node IDs by removing entries from a temporary exception
  manifest, and the plan claims that the merged repair already satisfies the restoration items.
- The reviewer host has no host-enforced execution boundary, so the issue's acceptance criterion
  must be verified from hosted CI artifacts.
- The only hosted evidence is per-case results inside scheduled test runs whose whole-run
  conclusions are failure from unrelated environment-sensitive suites, including failing siblings
  inside the same test module.
- The plan's scope exclusion rests on a cited tracker issue or policy document, or an open
  acceptance item names independent review records that the reviewer must confirm on the pull
  request.
- An issue acceptance criterion names a test absent at the base and the plan discloses its contract
  moved.
- The declared selection (module or `-k` filter) fails at the base on an unrelated invariant owned
  by another open issue.
- The plan discloses an owner decision to defer dedicated behavior tests, and the covering tests
  only parse the script or run fixtures whose target trees are empty.
- The plan lists a sample of failing cases from a broad red run and claims that no failing case
  touches the changed boundary.
- The issue body has no acceptance-criteria section, so the snapshot acceptance-criteria list is
  empty and the plan maps the issue's own fix bullets as the operative requirements.
- A plan discloses an earlier issue comment whose merge-order or landing-path claims later events
  inverted, and both pull-request records are available on the forge.
- The plan credits a promotion or merge-snapshot commit for a specific line whose authoring commit
  predates that merge on the default branch.
- The containing module fails broadly on the reviewer host while the exact behavior node passes and
  the hosted base CI is green.
- You are the independent reviewer in a structured issue-plan review exchange, and you must deliver
  GO or NO-GO.

Do not use this entry to review an unmerged implementation plan; use
[plan-review-strict-rubric-iteration](plan-review-strict-rubric-iteration.md). Use
[planning-check-already-shipped-before-planning](planning-check-already-shipped-before-planning.md)
when you write the closeout plan. Use
[pr-ci-failure-triage-preexisting-vs-introduced](pr-ci-failure-triage-preexisting-vs-introduced.md)
to classify one red check.

## Verified Workflow

### Quick Reference

```text
Base binding       plan base == current default-branch tip or its stated ancestor
Detached review    create a detached worktree at the exact base; never touch the shared checkout or an author evidence worktree
Line claims        read every cited path and range at the base and confirm the stated behavior and statement order
Re-execution       run the exact named test node, then the containing module, at the base
RED proof          remove only the cited minimal lines; confirm the expected failure; restore and prove an empty diff
Hosted evidence    read per-case outcomes from the newest scheduled nightly JUnit artifact; recompute totals; verify the artifact head is an ancestor of the base
Hosted currency    a green push run at the base head beside a red wider run at a base ancestor with unrelated failing modules: verify ancestry and disjointness; do not cite the red run
Profile absence    confirm the tested module is outside the push-triggered profile's module list; do not quote a count you did not collect
Merge provenance   merge commit is an ancestor of the base; read the check log that failed at merge
Closeout rule      a disclosed pre-existing failure does not block GO when all four conditions hold
Restored nodes     manifest entries absent at base; skip hook makes a listed node skipped, so a listed node cannot pass; require an unskipped PASS testcase per exact node
Testcase disjoint  a red whole run and a red module do not refute per-case pass; compare failing testcase IDs with the target node IDs
Repair provenance  repair merge ancestor of the base; changed files only on the test surface and the manifest, so production stays untouched
Cited review       read plan, implementation, and rebase-resolution GO records plus a terminal exchange GO from the pull request at the cited head
Tracker check      verify a cited tracker's live scope; a wrong attribution is non-blocking when the policy record supports the exclusion
Renamed test       absent issue-named test: pickaxe the name; removing commit explains move; run replacement pin
Selection failure  selection node fails on unrelated invariant owned by open issue: read assertion; keep GO, residual risk
Deferred test      read covering fixtures; empty target trees are not behavior coverage; accept a plan-recorded deferral as nonblocking when scope is review+merge, failure is loud at a stated gate, and a follow-up shape and owner gate are named
Sampled red run    full failed-node set -> failing modules -> search for the changed path and symbols; a partial sample is a nonblocking FYI when the boundary claim holds
Partial selection  time-boxed -k run: require a non-empty selection and selected + deselected == module total; report as partial evidence
Requirement map    an issue without an acceptance-criteria heading: map its fix bullets; record the empty list; invent no criterion
Stale comment      fetch both pull-request state records; a disclosed merge-order inversion is residual risk, not a finding
Line attribution   git log -L <line>,<line>:<path> <base> binds the authoring commit; a merge can only remove a duplicate
Host red cascade   sample the failing nodes; one environment signature is a limit, not a behavior defect
Exchange delivery  canonical snapshot, prepare-review, fresh snapshot, identical re-prepare, publish once, verify readback
```

### Suggested Approach

1. **Bind the immutable base.** Confirm that the plan base commit equals the current
   default-branch head or is the ancestor the plan states. Record which one holds. Do not accept a
   branch name or an issue snapshot as the base.

2. **Verify every cited line claim at the base.** Create a detached worktree at that exact commit.
   Read each cited path and range and confirm the behavior the claim describes, including that a
   new skip or filter follows the existing precedent inside the same function. When the claim is
   an ordering claim (for example, a mode check precedes a byte read, or a temporary-file check
   precedes an atomic replace), read both statement positions in the cited ranges and confirm the
   refusing branch raises before the protected action executes; finding both symbols does not
   prove the order. Leave the shared checkout and any author or evidence worktree untouched, and
   remove only your own detached worktree after the checks.

3. **Re-execute the exact evidence commands.** Run the exact test node named by the plan, then the
   containing module, from the detached worktree. Record the command, the result line, and every
   failure signature. Do not report an unexecuted command as verified. When a test needs filesystem
   metadata support that the shared storage rejects, point the runner temporary directory at a
   local filesystem that supports the operation, or report the exact error as a limit. When the
   review task time-boxes the run, select the key covering nodes with a name filter, require a
   non-empty selection, reconcile selected plus deselected with the module total, and report the
   run as partial evidence; complete-module results stay planner and CI evidence. When the
   containing module fails broadly on the reviewer host while the exact node passes and the hosted
   base CI is green, sample the failing nodes and classify the failure signatures. One
   host-environment permission probe repeated across the module is an environment limit, not a
   behavior defect: treat the hosted base check runs as the module-level authority, record the
   local failure count, and keep the exact node result as the local behavior proof.

4. **Reproduce the RED claim with a bounded mutation probe.** Remove only the minimal cited lines
   that produce the behavior, run the exact node, and confirm the expected failure and its message,
   including any path the error should name. Restore the file from Git, prove `git diff HEAD` is
   empty, and compare the restored file with a pre-mutation backup. See
   [probe-mutation-restore-verification](probe-mutation-restore-verification.md) for restore-proof
   details. Remove the scratch state after the proof.

5. **Read hosted per-case outcomes from the artifact.** Download the newest scheduled nightly JUnit
   artifact (or the cited run artifact). Recompute the total test and failure counts. Look up the
   target node by name and confirm its pass or fail outcome. Look up each disclosed failing node
   and confirm its failure signature. Verify that the artifact source commit is contained in the
   base. A missing or expired artifact is an unverified gap; do not turn it into a pass. If the
   plan states a failure exclusion, extract the failed test nodes from the artifact or job log and
   compare them with the claim. When the plan relies on target nodes that pass inside a red run,
   compare the failed testcase set with the target node IDs at testcase granularity, not module
   granularity; see the restored-node route below. When a fresh push CI run at the exact base head
   is green and the newest wider run is red, confirm with
   `git merge-base --is-ancestor <run-head> <base>` that the
   wider run head is an ancestor of the base, and read its failed-node list to confirm the failing
   modules are outside the plan scope. That run predates the base and is not load-bearing: do not
   cite it as evidence, and do not raise a finding that the plan does not make it green. Record
   the green base push result (for example, zero failed jobs) as the fresh hosted evidence.

6. **Verify profile absence structurally.** Find which test profile the push-triggered workflow
   runs, the module lists of that profile, and the shard count in its matrix. Confirm that the
   tested module sits outside that profile (for example in a nightly-only list). Do not claim an
   exact test total for the profile unless you collected it; state that count as unverified and
   keep the structural evidence.

7. **Verify merge provenance and merge-time checks.** Confirm that the cited merge commit exists,
   matches the cited merge, and is an ancestor of the base. Fetch the check runs at the merged head
   and read the log of each failed check to confirm the disclosed failing node and its unrelated
   scope. A merge that completed with an unrelated red check is disclosed history, not by itself a
   closeout blocker. When the plan credits the merge for a specific line, not only for the presence
   of the file, bind that line with `git log -L <line>,<line>:<path> <base>`. A promotion or
   merge-snapshot commit can touch the file only to remove a branch-side duplicate and keep the line
   the default branch already had; `git merge-base --is-ancestor <blamed-commit> <merge>^1` proves
   the line predated the merge. A true end state with an imprecise attribution is a non-blocking FYI
   finding that names the authoring commit, not a blocker.

8. **Adjudicate disclosed pre-existing failures with one closeout rule.** A disclosed pre-existing
   failure does not block GO when all of these conditions hold:

   - the failure reproduces at the base, independent of the merged change;
   - the hosted artifact records the same failure signature;
   - the plan never cites the failure as green, and its module pass criterion names the exact
     pre-existing failure set;
   - the issue's own problem statement does not cover the failure.

   Record the failure as an out-of-scope follow-up and a residual risk. Do not raise a required
   finding that asks an empty-diff plan to repair unrelated debt. If the failing node passes in
   isolation and fails in module context, record that order dependence as a separate
   failure-analysis concern; it strengthens the follow-up routing and does not change the verdict.

9. **Verify a disclosed test relocation with the pickaxe.** When an issue criterion names a test
   absent at the base, confirm the absence and run `git log -S '<test-name>' -- <test-path>`. The
   removing commit must be the change that satisfied the issue or explain the move. Read the
   replacement test or pins at the base, re-run them green, and accept the criterion only with
   this evidence.

10. **Adjudicate a disclosed unrelated failure in the declared selection.** When the selection
    fails at the base on one node and the plan names another issue as owner, read the failing
    assertion. If its invariant is disjoint from the requirement and the owning issue is open
    with matching scope, record residual risk with exact counts and keep GO; do not ask the plan
    to fix another owner's test; do not report all-pass.

11. **Adjudicate a disclosed deferred-test decision.** Read the covering fixtures first: a parse
    or syntax check, a wiring assertion, and an end-to-end runner whose fake tool creates no target
    tree run the changed loops over empty match sets. Green module totals on those fixtures are not
    behavior coverage; state the real shape. Accept the deferral without a required finding when:
    every issue requirement is verified present at the base and the issue scopes review and merge
    only; a regression fails loudly at a stated operational gate; the plan records the gap, the
    actual coverage, and a concrete follow-up shape; and the plan names the decision owner and
    gate. Record a nonblocking suggestion and residual risk, keep GO, and route the decision to
    that gate. Do not ask an empty-diff closeout plan to author tests.

12. **Verify a boundary claim when the plan samples a broad red run.** Collect the full failed-node
    set from the job log or artifact, derive the failing module set, and search those modules for
    the changed path, symbol, or terms. Confirm that the covering modules are absent from the
    failed set. A plan that names a few cases while the run fails in many modules has not misstated
    the boundary when no failing module touches it. Record the census difference as a nonblocking
    FYI, not a required finding; do not ask the plan to make the whole run green when its scope
    does not depend on it.

13. **Map requirements without inventing criteria, and adjudicate stale merge-order records.** When
    the issue body has no acceptance-criteria heading, the snapshot acceptance-criteria list is
    empty: confirm the absence in the body, map the issue's own fix bullets as the operative
    requirements to plan steps and gates, and state the empty list in the review requirement map.
    Do not invent acceptance criteria and do not raise a coverage gap for an absent heading. When a
    plan discloses an earlier issue comment whose merge-order or landing-path claims later events
    inverted (for example, a comment names one pull request the single landing copy and says another
    will not merge), fetch both pull-request records (`state`, `mergedAt`, `mergeCommit`,
    `closedAt`) and the closing comment. Confirm each claim from the forge data: the merged pull
    request is an ancestor of the base, and the other closed unmerged as superseded. A disclosed
    inversion does not block GO when the requirement landed; record the stale comment as a residual
    risk that the closeout comment must correct. For a follow-up item the issue asks to consider,
    confirm from the forge whether it is an open issue rather than a pull request, and record it as
    out of scope.

14. **Deliver the review in the exchange format.** Build the issue snapshot only with the canonical
   snapshot producer. Run the installed exchange helpers as scripts by absolute path from a
   working directory that contains no helper copies; a copied sibling module can shadow a helper
   import and produce a false malformed-carrier diagnostic. State the architecture decision first
   for a no-change plan: aligned, no new module, interface, or dependency, and the existing
   precedent it follows, so no design record is needed. Then give the requirement map with the
   evidence for each requirement, findings, test-quality coverage, the not-applicable sections
   with reasons, and residual risks. Prepare the review, take a fresh snapshot, prepare the same
   event again, require an identical precondition and operation, publish only the prepared
   operation, and verify the publication readback. For a round-1 assessment with no findings, send
   an empty `scope` list so the event inherits the versioned plan's declared targets. The prepared
   state then reaches `complete` with verdict GO and next action `finalize`. Stop after the
   verified readback; do not finalize the issue, change labels, or edit the issue body.

### Restored quarantined-test evidence (hosted-only route)

Use this route when the issue restores exact skipped test node IDs by removing entries from a
temporary exception manifest, the repair is already merged, and the reviewer host has no
host-enforced execution boundary. Report local execution as not applicable with the reason. Verify
the issue's own acceptance criterion from immutable hosted artifacts.

1. **Bind the repair and the manifest removal at the base.** Confirm that the merged repair commit
   is an ancestor of the plan base. Read its changed-file list: a test-only repair that changes
   only the test surface and the exception manifest shows that production controls did not
   change. Read the pre-merge test module at the merge parent to see which definitions moved, and
   read the base files to confirm that the restored cases exist at the cited lines with no skip or
   quarantine marker and that the helper module keeps the real operations. Confirm that the
   exception manifest at the base holds no target node ID, and that the test-tier inventory still
   selects the module for the scheduled profile.
2. **Apply the skip-hook rule.** Read the exception-collection hook. When it marks listed nodes as
   skipped, a listed case cannot report a pass. The proof that a restored node ran is a JUnit
   `<testcase>` for that exact node with no `failure`, `error`, or `skipped` child. A `skipped`
   child, a missing testcase, or a green job conclusion alone is not a passing result for a
   restored node; this directly supports an issue rule that a skip is not a passing result.
3. **Read per-case results across several scheduled runs.** Download the JUnit artifact for each
   cited run. Confirm that the artifact source record equals the run head, and that each run head
   is an ancestor of the base. Look up each target node by name and record its outcome and
   duration. Do not reproduce a count you did not collect; recheck the cited runs and the count
   you state.
4. **Adjudicate a red whole-run conclusion at testcase granularity.** When every examined run
   concludes failure, group the failed and errored testcases by module and confirm that no target
   node occurs in the failing set. Sibling failures inside the same module do not refute the
   per-case pass: check disjointness at testcase granularity. When the issue requires only the
   restored cases to pass in hosted CI, the unrelated red is an out-of-scope residual risk and
   does not block GO. Do not cite the red run as a green gate claim, and do not treat a run that
   is red only outside the target nodes as unverified evidence.
5. **Verify cited review records on the pull request.** When an open acceptance item names an
   independent plan review, implementation review, rebase-resolution review, or review-exchange
   verdict, read the cited pull request body, review records, and terminal exchange carrier.
   Confirm each cited verdict, the reviewed head, and that a terminal bounded exchange reached GO
   at the recorded head. Do not accept the plan summary as the record.
6. **Check a cited tracker attribution, and do not inflate it.** When the plan excludes the red
   state by naming a tracker issue and a policy document, open the live tracker issue. When the
   tracker owns a different remediation and the policy document records the state, the substantive
   scope exclusion still holds: record one non-blocking FYI finding for the imprecise attribution
   and keep GO. Raise a required finding only when the exclusion itself lacks supporting evidence.

### Unavailable or limited evidence

- Hosted artifact missing or expired: classify that hosted claim as unverified and report the gap.
- Test cannot run on the current storage: move the runner temporary directory to a supported
  filesystem or report the limit with the exact error.
- Local execution boundary unavailable: when the issue's acceptance criterion names hosted CI
  results, verify each restored node from immutable hosted artifacts through the hosted-only
  route and report local execution as not applicable; do not call the hosted evidence unavailable.
- Broad red run has no readable job log or artifact: report the boundary claim as unverified and
  name the missing log; do not accept the plan's sample as a census.
- Host module run fails with one repeated environment signature while hosted base CI is green: keep
  the exact node result, report the local failure count as an environment limit, and do not raise a
  behavior finding.
- No acceptance-criteria heading in the issue body: the snapshot list is empty; map the issue fix
  bullets and record the empty list as the requirement boundary.
- Exchange helper unavailable: preserve the prepared input and report the capability gap; do not
  hand-build a snapshot or edit a carrier.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Accept or reject the plan from its prose | Trusted the plan's pasted line references and command results | The reviewer's task is to prove the claims; re-reading found the exact behavior and the module failure set, and exposed a failure that passed alone but failed in module context | Bind the base, read every cited range, and re-execute the exact node and module in a detached worktree |
| Treat a disclosed pre-existing red node as a required finding | Asked the empty-diff plan to address an unrelated failing test | The failure exists at the base independent of the merged change, the hosted run confirms the same signature, and the issue scope excludes it; the finding would expand scope into another owner's debt | Apply the four-condition closeout rule; record the failure as a residual risk and out-of-scope follow-up |
| Run the metadata-dependent test only from shared storage | The test's filesystem metadata operation is unsupported on the shared mount and surfaced as an environment error | Point the runner temporary directory at a local filesystem that supports the operation, or report the exact error as a limit |
| Treat a green push-triggered CI run as hosted coverage | The push workflow runs a profile whose module list excludes the tested module, so the green run executed no node from it | Verify the profile's module lists and shard matrix structurally; cite the nightly JUnit per-case outcome as the hosted evidence |
| Copy exchange helper scripts into the working directory | A same-named sibling module copy shadowed the installed helper module and a strict carrier parser reported a false malformed-carrier diagnostic | Invoke the installed helpers as scripts by absolute path from a working directory with no helper copies |
| Quote the plan's profile test total without collecting it | Repeated an aggregate count that was not independently measured | Separate the structural absence proof from the uncollected aggregate; report the aggregate as a limit |
| Treat a red scheduled run as a failed closeout | Every examined scheduled run concluded failure, so the plan's hosted-evidence claim looked unproven | The target nodes passed in each JUnit artifact; the failing set was disjoint, including fourteen sibling failures in the same module | Adjudicate red runs at testcase granularity; red outside the target nodes is an out-of-scope residual risk |
| Judge redness at module granularity | Read the module-level failure summary and saw the target module among the failing modules | The module had unrelated failing cases in the same artifact while both target nodes passed | Parse the testcase for each exact node and compare the failed node set with the target node IDs |
| Accept a green aggregate conclusion as restored-node proof | Used a successful job or workflow conclusion as evidence that the restored nodes passed | A quarantined listed node is marked skipped and can never report a pass; a conclusion covers only the selected, unskipped set | Require an unskipped PASS testcase for each exact node |
| Trust the plan's review-record summary | Repeated the plan's claimed independent review verdicts without reading the pull request | The records exist, but a plan summary is not the record; the review had to bind each verdict to its head and terminal state | Read the pull request body, review records, and terminal exchange carrier at the cited head |
| Repeat a cited tracker attribution without checking it | Accepted the plan's statement that one tracker owned the red state | The live tracker owned a different remediation; the policy document recorded the red state | Keep GO when the exclusion evidence stands and record one non-blocking FYI for the wrong attribution |
| Fail on a removed issue-named test, or trust the move from prose | Raised a finding on the stale name, or accepted the relocation claim | Removing commit was the satisfying change; replacement pins pass at base | Pickaxe the name; require the removing commit to explain the move; re-run the replacement test |
| Blame the selection's one failure, or call it all-pass | Asked the plan to fix the failing assertion, or ignored it | Its assertion compared a different invariant and an open owner issue covered it | Read the assertion; when disjoint and owned, record residual risk with exact counts |
| Demand dedicated tests on a no-diff closeout plan | Raised a required finding that the merged change lacked a direct behavior test | The issue scoped review and merge only; the finding invented an acceptance criterion and the regression failure is loud at a stated gate | Verify the coverage shape; accept a plan-recorded deferral with a named owner gate as a nonblocking follow-up |
| Read green module totals as behavior coverage | Accepted the pass totals as proof that the changed behavior is pinned | The covering fixture created no target trees, so the changed loops ran over empty match sets; only parse and wiring contracts were asserted | Read the fixture shape before you claim behavior coverage |
| Treat a sampled failing-case list as a false boundary claim | Challenged the plan because its list named a few cases while the run's log had far more across many modules | The operative claim that no failing case touched the changed boundary was true under failing-module intersection | Verify the boundary claim; record the census difference as a nonblocking note |
| Demand acceptance criteria the issue never stated | Asked the plan to name acceptance criteria absent from the issue body | The issue had no acceptance-criteria heading, so the snapshot list was empty; the plan correctly mapped the issue's own fix bullets | Map the stated fix bullets, state the empty list, and invent no criterion |
| Trust a stale comment's merge-order claim | Repeated the earlier comment that named one pull request the single landing copy and said another would not merge | The forge records showed the opposite in both directions: the other pull request had merged and the named copy closed unmerged as superseded | Fetch both pull-request state records; a disclosed inversion is residual risk for the closeout, not a finding |
| Attribute a surviving line to the promotion merge | Accepted the plan's sentence that the promotion merge carried a cited line into the default branch | `git log -L` bound the surviving line to an earlier commit already on the default branch; the merge had only removed a duplicate | Bind a line-pinned attribution with `git log -L` and first-parent ancestry; record imprecise attribution as a non-blocking FYI |
| Call the host module cascade a behavior defect | Treated the reviewer host's broad module failures as a contradiction of the plan | Every sampled failure was the same host-environment permission probe; the exact node passed locally and hosted base CI was green | Classify the failure signatures; hosted base CI is the module-level authority; report the environment sensitivity as a note |

## Results & Parameters

### Configuration

```text
Base verification:
  git fetch origin
  git rev-parse origin/<default-branch>
  git merge-base --is-ancestor <plan-base> origin/<default-branch>
Detached verification worktree:
  git worktree add --detach <scratch>/base-wt <plan-base>
  # read cited ranges; run exact node and module; mutate/restore for the RED proof
  git diff --quiet HEAD                           # restore proof: exit 0
  git worktree remove <scratch>/base-wt --force   # cleanup
Hosted evidence:
  download the newest scheduled nightly JUnit artifact
  parse <testcase> elements by name for pass/fail and failure text
  git merge-base --is-ancestor <artifact-head> <plan-base>
Hosted currency:
  git merge-base --is-ancestor <wider-run-head> <plan-base>    # exit 0 = predates the base
  # failed-node list modules must be disjoint from the plan scope
Ordering claim:
  read both cited ranges at <plan-base>; confirm the refusal raises before the protected action
Profile absence:
  read the push workflow's profile name, module lists, and shard matrix
Merge provenance:
  git merge-base --is-ancestor <merge-commit> <plan-base>
  gh api repos/<owner>/<repo>/commits/<head>/check-runs
  gh run view --job <job-id> --repo <owner>/<repo> --log
Restored-node hosted evidence:
  git merge-base --is-ancestor <repair-merge> <plan-base>
  git diff --name-only <repair-merge>^1 <repair-merge>      # test surface and manifest only
  git show <plan-base>:<exception-manifest> | grep -Fn '<node-id>'   # empty = removed
  # per cited run: artifact source record == run head; run head ancestor of base
  # JUnit: <testcase name="<node>"> with zero failure, error, or skipped children
  # failing testcase set disjoint from target node IDs (testcase granularity)
  # cited review records: pull-request body, review records, terminal exchange carrier at cited head
Relocated test: git log -S '<test-name>' -- <test-path>   # removing commit matches satisfying change
  git show <plan-base>:<test-path> | grep -n '<test-name>' || echo absent
  <runner> '<replacement-node>'                           # green pin count
Selection failure: read assertion at <plan-base>; gh issue view <owner-issue> --json state,title
Deferred-test decision:
  read covering fixtures; confirm changed loops have target input, not empty match sets
  accept deferral when: issue scope = review and merge; loud failure at a stated gate;
    plan records gap, follow-up shape, and a named owner gate
Boundary claim:
  gh api repos/<owner>/<repo>/actions/jobs/<job-id>/logs > job.log
  grep -oE 'FAILED [^ ]+' job.log | sort -u     # full failed-node set; intersect failing modules with the changed path
Time-boxed selection:
  run key covering nodes with a -k expression; require a non-empty selection and
  selected + deselected == module total; report as partial evidence
Requirement mapping:
  confirm the issue body has no acceptance-criteria heading
  map the issue fix bullets to plan steps and gates; record the empty list
Stale comment verification:
  gh pr view <a> --json state,mergedAt,mergeCommit,closedAt
  gh pr view <b> --json state,mergedAt,mergeCommit,closedAt
Line attribution:
  git log -L <line>,<line>:<path> <plan-base>
  git merge-base --is-ancestor <blamed-commit> <merge>^1   # exit 0 = line predates the merge
Host module cascade:
  run the containing module at the base; sample failing nodes and group the failure signatures
Exchange:
  python3 <installed-skill>/scripts/mk_issue_snapshot.py --repo <owner>/<repo> --number <issue> > snapshot.json
  python3 <installed-skill>/scripts/issue_exchange.py inspect snapshot.json
  python3 <installed-skill>/scripts/issue_exchange.py prepare-review request.json > prepared.json
  # fresh snapshot; identical re-prepare; publish the exact operation; then:
  python3 <installed-skill>/scripts/issue_exchange.py verify-publication verify.json
```

### Expected Output

- One verdict: GO or NO-GO.
- One evidence line for each requirement: exact command or artifact, result, and failure signature.
- One adjudication of each disclosed anomaly against the closeout rule.
- One statement-order result for each ordering claim.
- One hosted-run currency adjudication when a red wider run exists beside a green base head.
- One unskipped hosted PASS result for each restored node, with artifact source and base ancestry.
- One testcase-granularity disjointness result for each red artifact the plan cites.
- One disposition for a cited tracker attribution: non-blocking FYI or required finding.
- Relocation result per absent issue-named test: removing commit and green run.
- Selection-failure adjudication with exact passed and failed counts.
- One adjudication of each disclosed deferred-test decision and of the actual coverage shape.
- One boundary-claim result: the full failing-module set intersected with the changed path or
  symbols.
- One requirement map that states the empty acceptance-criteria list and the mapped fix bullets when
  the issue has no heading.
- One forge-record adjudication for each stale merge-order or landing-path claim.
- One line attribution result for each line-pinned provenance claim.
- Residual risks and evidence limits, including each count not recollected.
- A verified publication receipt when the review comment is published.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Private repository | One round-1 issue-plan review of a verification-and-closeout plan for an already-merged change | Base-bound line verification, RED reproduction, nightly JUnit per-case read, profile absence check, merge provenance check; verdict GO with zero findings (`verified-local`) |
| Private repository | One round-1 issue-plan review of a zero-diff closeout plan for an existing owner-only mode control | Statement-order proof at the base (refusal before read; re-check before atomic replace), re-execution of the named refusal node and module (33 passed), base push CI green with a red wider run at a base ancestor and disjoint failing modules, zero-finding GO published and verified (`verified-local`) |
| Private repository | One round-1 issue-plan review of an evidence plan for restored quarantined tests, with no local execution boundary | Four scheduled runs concluded failure from unrelated environment-sensitive suites; both restored nodes passed unskipped in every JUnit artifact at ancestor heads; repair merge touched only the test surface and the manifest; cited review records and terminal exchange GO verified; GO with one FYI finding on an imprecise tracker attribution (`verified-local`) |
| Private repository | Round-1 review of an evidence-only closeout plan for an already-satisfied profile; the issue named a removed test | Named test absent at base, removed by the satisfying commit; replacement pins 10 passed; `-k` selection 11 passed with one disclosed unrelated sentinel owned by an open issue; zero-finding GO published and verified (`verified-local`) |
| Private repository | One round-1 closeout review of an already-merged normalization with no direct behavior test | Base-bound line verification, merge ancestry, non-empty time-boxed selections reconciled with module totals, broad red run checked by failing-module intersection, plan-recorded test deferral accepted as nonblocking (`verified-local`) |
| Private repository | One round-1 review of a zero-diff closeout plan with an absent acceptance-criteria heading, an inverted stale merge-order comment, and a line-attributed promotion merge | Every cited range confirmed at the base; exact behavior node passed and host module cascade classified as one environment permission-probe signature; both pull-request state records and line-level attribution verified; empty list mapped from issue fix bullets; GO with two FYI findings (`verified-local`) |

## References

- [planning-check-already-shipped-before-planning.md](planning-check-already-shipped-before-planning.md) — planner-side route to a verification-and-closeout plan.
- [plan-review-strict-rubric-iteration.md](plan-review-strict-rubric-iteration.md) — general plan review and cited-locator proof.
- [probe-mutation-restore-verification.md](probe-mutation-restore-verification.md) — mutation probe and restore proof.
- [pr-ci-failure-triage-preexisting-vs-introduced.md](pr-ci-failure-triage-preexisting-vs-introduced.md) — pre-existing versus introduced classification and profile-selection evidence.
- [verification-evidence-audit.md](verification-evidence-audit.md) — evidence channel audit for completion claims.
