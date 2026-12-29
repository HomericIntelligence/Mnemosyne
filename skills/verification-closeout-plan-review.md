---
name: verification-closeout-plan-review
license: BSD-3-Clause
description: "Independently review a verification-and-closeout issue plan that claims an already-merged change satisfies the issue, then choose GO or NO-GO with base-bound evidence. Use when: (1) the plan has an empty-diff disposition and cites exact file and line claims as satisfied at a base commit; (2) the plan cites a red-checked regression test with local and hosted evidence; (3) the newest hosted run is broadly red and a disclosed unrelated node fails at the base; (4) the push-triggered CI profile excludes the tested module; or (5) a reviewer must decide whether a disclosed pre-existing failure blocks the closeout or is an out-of-scope follow-up."
category: evaluation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [issue-review, plan-review, verification-closeout, already-merged, empty-diff, base-commit, detached-worktree, red-check, mutation-probe, junit, per-case-outcome, ci-profile-absence, merge-provenance, preexisting-failure, out-of-scope, order-dependent-test, review-exchange]
---

# Verification-and-Closeout Plan Review

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Prove a verification-and-closeout plan's claims independently at the base it binds, adjudicate its disclosed pre-existing failures, and deliver a defensible GO or NO-GO verdict. |
| **Outcome** | Operational. One independent round-1 review re-verified every cited line, re-ran the named test node and module at the base, reproduced the RED claim, read the newest nightly JUnit per-case outcomes, proved module absence from the push-triggered profile, checked merge provenance and merge-time checks, and delivered GO with zero findings after adjudicating one disclosed pre-existing failure as an out-of-scope follow-up. |

## When to Use

- An issue plan has a verification-and-closeout disposition: the requested change is already on the
  default branch, and the implementation scope is an empty diff.
- The plan claims requirements are "satisfied at base" with exact file, line, and range citations.
- The plan cites a regression test that is red-checked against unfixed code and green locally and in
  a hosted run.
- The plan discloses anomalies: a broad red nightly run, an unrelated failing node, a module absent
  from the push-triggered CI profile, or a merge that completed while an unrelated check was red.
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
Detached review    create a detached worktree at the exact base; never touch the shared checkout
Line claims        read every cited path and range at the base and confirm the stated behavior
Re-execution       run the exact named test node, then the containing module, at the base
RED proof          remove only the cited minimal lines; confirm the expected failure; restore and prove an empty diff
Hosted evidence    read per-case outcomes from the newest scheduled nightly JUnit artifact; recompute totals; verify the artifact head is an ancestor of the base
Profile absence    confirm the tested module is outside the push-triggered profile's module list; do not quote a count you did not collect
Merge provenance   merge commit is an ancestor of the base; read the check log that failed at merge
Closeout rule      a disclosed pre-existing failure does not block GO when all four conditions hold
Exchange delivery  canonical snapshot, prepare-review, fresh snapshot, identical re-prepare, publish once, verify readback
```

### Suggested Approach

1. **Bind the immutable base.** Confirm that the plan base commit equals the current
   default-branch head or is the ancestor the plan states. Record which one holds. Do not accept a
   branch name or an issue snapshot as the base.

2. **Verify every cited line claim at the base.** Create a detached worktree at that exact commit.
   Read each cited path and range and confirm the behavior the claim describes, including that a
   new skip or filter follows the existing precedent inside the same function. Leave the shared
   checkout untouched, and remove the detached worktree after the checks.

3. **Re-execute the exact evidence commands.** Run the exact test node named by the plan, then the
   containing module, from the detached worktree. Record the command, the result line, and every
   failure signature. Do not report an unexecuted command as verified. When a test needs filesystem
   metadata support that the shared storage rejects, point the runner temporary directory at a
   local filesystem that supports the operation, or report the exact error as a limit.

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
   compare them with the claim.

6. **Verify profile absence structurally.** Find which test profile the push-triggered workflow
   runs, the module lists of that profile, and the shard count in its matrix. Confirm that the
   tested module sits outside that profile (for example in a nightly-only list). Do not claim an
   exact test total for the profile unless you collected it; state that count as unverified and
   keep the structural evidence.

7. **Verify merge provenance and merge-time checks.** Confirm that the cited merge commit exists,
   matches the cited merge, and is an ancestor of the base. Fetch the check runs at the merged head
   and read the log of each failed check to confirm the disclosed failing node and its unrelated
   scope. A merge that completed with an unrelated red check is disclosed history, not by itself a
   closeout blocker.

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

9. **Deliver the review in the exchange format.** Build the issue snapshot only with the canonical
   snapshot producer. Run the installed exchange helpers as scripts by absolute path from a
   working directory that contains no helper copies; a copied sibling module can shadow a helper
   import and produce a false malformed-carrier diagnostic. State the architecture decision first
   for a no-change plan: aligned, no new module, interface, or dependency, and the existing
   precedent it follows, so no design record is needed. Then give the requirement map with the
   evidence for each requirement, findings, test-quality coverage, the not-applicable sections
   with reasons, and residual risks. Prepare the review, take a fresh snapshot, prepare the same
   event again, require an identical precondition and operation, publish only the prepared
   operation, and verify the publication readback.

### Unavailable or limited evidence

- Hosted artifact missing or expired: classify that hosted claim as unverified and report the gap.
- Test cannot run on the current storage: move the runner temporary directory to a supported
  filesystem or report the limit with the exact error.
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
Profile absence:
  read the push workflow's profile name, module lists, and shard matrix
Merge provenance:
  git merge-base --is-ancestor <merge-commit> <plan-base>
  gh api repos/<owner>/<repo>/commits/<head>/check-runs
  gh run view --job <job-id> --repo <owner>/<repo> --log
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
- Residual risks and evidence limits, including each count not recollected.
- A verified publication receipt when the review comment is published.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Private repository | One round-1 issue-plan review of a verification-and-closeout plan for an already-merged change | Base-bound line verification, RED reproduction, nightly JUnit per-case read, profile absence check, merge provenance check; verdict GO with zero findings (`verified-local`) |

## References

- [planning-check-already-shipped-before-planning.md](planning-check-already-shipped-before-planning.md) — planner-side route to a verification-and-closeout plan.
- [plan-review-strict-rubric-iteration.md](plan-review-strict-rubric-iteration.md) — general plan review and cited-locator proof.
- [probe-mutation-restore-verification.md](probe-mutation-restore-verification.md) — mutation probe and restore proof.
- [pr-ci-failure-triage-preexisting-vs-introduced.md](pr-ci-failure-triage-preexisting-vs-introduced.md) — pre-existing versus introduced classification and profile-selection evidence.
- [verification-evidence-audit.md](verification-evidence-audit.md) — evidence channel audit for completion claims.
