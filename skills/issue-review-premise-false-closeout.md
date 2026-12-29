---
name: issue-review-premise-false-closeout
description: "Independently review an issue plan whose disposition is a premise-false closeout at the base commit before returning a GO. Use when a plan claims the reported defect never existed on the default branch, lives only on a preservation branch, cites base-commit line ranges and existing behaviors, re-executes some test nodes, names one residual test-coverage gap, and cites hosted CI and scheduled runs plus closing-link and future-port guard notes."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-review
  - plan-review
  - premise-false
  - never-valid
  - closeout
  - base-commit
  - git-pickaxe
  - branch-provenance
  - deployed-ref
  - detached-worktree
  - test-reexecution
  - coverage-gap
  - scheduled-run
  - review-exchange
  - closes-language
  - guard-note
---

# Issue Review: Premise-False Closeout Plan

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Return a defensible GO or NO-GO on an issue plan that closes the issue as premise-false at the base commit, by independent re-derivation of every proof the plan cites. |
| **Outcome** | Successful. One independent round-1 review re-derived a premise-false closeout plan at its base commit, re-executed the claimed test nodes, confirmed the residual coverage gap, verified the hosted-run evidence, and delivered a GO with no required findings. |

An issue filed during an incident can describe code that exists only in a preserved working state or
an off-default branch. A plan can then close the issue as a verified closeout: the defect is absent
from the default branch, the required behaviors already hold there, and one residual test ask
remains. Treat the plan's evidence section as a claim set. Re-run each proof at the exact base
commit before the verdict.

## When to Use

- You are the independent reviewer of an issue plan whose disposition is verified closeout: the
  plan says the reported defect never existed on the default branch, or is already satisfied there.
- The issue was filed against a preserved working state or another branch, during an incident, and
  the plan says the defective code lives only on a preservation branch.
- The plan cites a base commit with an ancestry check; a pickaxe search across all refs; a branch
  pull request state; a deployed-release ref check; exact line ranges inside an existing function;
  a local test execution record; a claimed coverage gap; a CI run and a scheduled nightly run; an
  acceptance-criteria map; and a closing-link or future-port guard note.
- You must decide whether a closing keyword and an advisory guard note are justified for an
  incident-origin issue whose defect exists only off the default branch.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the base and prove its relation to the default branch.
git fetch origin main
git rev-parse origin/main
git merge-base --is-ancestor <base-sha> origin/main && echo ancestor

# 2. Prove the never-on-default claim for both premise tokens.
git log --all --oneline -S '<api-token>' -- <cited-path>
git log --all --oneline -S '<attr-token>' -- <cited-path>
git branch -a --contains <hit-sha>                 # the branch that owns the hit
git merge-base --is-ancestor <hit-sha> origin/main && echo LANDED || echo NOT-ON-MAIN
gh pr view <branch-pr> --json state,title --jq '"\(.state) \(.title)"'

# 3. Check the named deployed-release ref at the cited path.
git show <release-sha>:<cited-path> | grep -c '<api-token>\|<attr-token>'

# 4. Check the base file and read the cited line ranges.
git show <base-sha>:<cited-path> | grep -n '<api-token>\|<attr-token>' || echo no-match
git show <base-sha>:<cited-path> | sed -n '<start>,<end>p'

# 5. Re-execute the plan's exact test nodes in a detached worktree at the base.
git worktree add --detach <scratch-wt> <base-sha>
chmod 0700 <tmp-dir>
TMPDIR=<tmp-dir> bash -c 'umask 022 && cd <scratch-wt> && <test-runner> <node>...'
git worktree remove --force <scratch-wt>

# 6. Confirm the claimed coverage gap in the test tree at the base.
git grep -n '<validator-symbol>\|<error-text>' <base-sha> -- tests/

# 7. Verify the cited CI run and self-check the latest scheduled run.
gh run view <ci-run> --json conclusion,headSha,workflowName,createdAt
gh run view <nightly-run> --json workflowName,workflowDatabaseId,headSha,event,conclusion
gh run list --workflow <workflow-id> --limit 5 --json databaseId,event,headSha,createdAt
```

### Suggested Approach

1. **Re-derive the proofs; do not re-read them.** The plan's evidence list is a claim set, and the
   plan author's local execution record is their run, not yours. Run each cited command yourself at
   the exact base commit. Record which plan claim each result supports.

2. **Prove the base identity.** Confirm the base commit equals `origin/main`, or is its ancestor
   when the plan claims only ancestry. A stale or non-ancestor base rejects the closeout premise.

3. **Prove the never-on-default claim for every premise token.** Grep the base file for each token
   from the issue text: the API identifier and the attribute access. Zero matches supports the
   claim at the base. Then pickaxe all refs with `git log --all -S <token> -- <path>`:
   - An empty pickaxe result over `--all` proves the token never existed in that path's history.
   - A non-empty result does not prove the code landed. Check `git merge-base --is-ancestor <hit>
     origin/main` and name the owning branch with `git branch -a --contains <hit>`. Read that
     branch's pull-request state and title when a pull request exists. A hit reachable only from a
     preservation branch whose pull request is open and marked "do not merge" supports the
     closeout premise.
   Repeat the check at the deployed-release ref the issue named:
   `git show <release-sha>:<path> | grep -c '<tokens>'`. The issue's claims about the default branch
   and the release ref can be wrong in the same way; verify both.

4. **Read the cited lines and their execution order.** Print the full cited range from the base
   commit. Verify each line number, keyword argument, validator definition, and derived-field
   property. Then verify the order that makes a behavior claim true: a record-preservation claim
   needs the validator to raise before the removal call; a generation claim needs the guard to
   return before the removal. Read the whole function, not only the matched lines. Check remaining
   occurrences of the issue's token elsewhere in the base tree; they can read a different, private
   record type that declares the field. Confirm that declaration before accepting them as
   unrelated.

5. **Re-execute the claimed test nodes yourself.** Create a detached worktree at the base commit.
   Use a private temporary directory (mode 0700) and `umask 022` so mode-sensitive tests see the
   expected directory permissions. Run the exact node identifiers the plan names. Read the
   collected result: a parametrized node produces one case per parameter, so compare the collected
   and passed total with the plan's number. Remove the worktree after the run.

6. **Confirm a claimed coverage gap before accepting a test-only plan.** Use `git grep` over the
   test tree at the base for the validator symbol and the exact error text. Zero matches supports
   "no test exercises this path." Read any nearby test that looks similar: a preservation test for
   a different function (for example a locked withdrawal path) does not cover the gap. Verify the
   proposed new test is constructible and behavior-first: it must build a schema-valid record with
   a changed identity field, make the published read-only file writable (for example `chmod 0644`)
   before the rewrite, assert the refusal (`pytest.raises(ValueError)`), and assert the record is
   preserved with the changed content. Confirm the existing mechanism validates the whole identity,
   not one field.

7. **Self-check the hosted evidence.** Confirm the cited CI run's `headSha` equals the base and its
   conclusion is success. For a scheduled nightly run that the plan calls the latest and red on an
   older head: resolve the workflow id from the cited run, list that workflow's recent runs, and
   confirm the cited run is the latest scheduled one. Confirm its `headSha` differs from the base;
   then its failure is not evidence about the base. Read the failed job names and claim ownership
   ties only when the referenced record exists. Do not treat a red run on a different head as a
   blocker, and do not accept a run name in place of the run list.

8. **Adjudicate closing language and guard notes.**
   - A closing keyword (`Closes #N`) is acceptable when the required behaviors hold at the base,
     the pull request supplies the one remaining test ask, and the off-branch defect stays tracked
     by an open issue. It is a completion statement for the issue's asks, not a claim that the
     preserved branch was repaired on the default branch.
   - A guard note ("any future port of the preserved branch must replace the invalid access before
     merge") is sufficient for this issue when the port is tracked by an open issue, the source
     branch pull request is marked "do not merge", and the plan changes no production code. It is
     advisory prose for the other issue's review, not an enforceable gate here.
   - Refer the general closing-link rule to [gh-create-pr-linked](./gh-create-pr-linked.md) instead
     of restating it.

9. **Apply the review-exchange contract.** Use the canonical snapshot producer and exchange
   helpers. Publish only the prepared comment and verify the readback. A separate review context
   that did not write the plan carries the independence requirement; see
   [review-exchange-role-independence](./review-exchange-role-independence.md). Record these N/A
   sections: no production change means migration, rollout, and rollback do not apply; no
   architecture change means no design record is required; a one-file test change means no extra
   change-surface checks apply. State residual risks, such as the off-branch defect returning if
   the future port misses the guard, with their mitigations. Return GO with zero required findings
   when every proof holds; otherwise raise a required finding naming the wrong claim and the
   corrected evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read the issue's location claims as fact | Trusted the issue body that named line numbers on the default branch and a named release as affected | Both premise tokens had zero matches at the default-branch base and at the named release ref | Grep both tokens at the base and at the named release ref yourself |
| Re-read the plan's evidence section for the verdict | Quoted the plan's cited commands and its local test record | The record was the planner's own run; a reviewer that does not repeat it cannot catch a wrong claim | Re-run the evidence commands and the exact test nodes at the base commit |
| Treated a pickaxe hit as proof the code landed | Saw `git log --all -S` return a commit and assumed the default branch was affected | The hit was reachable only from a preservation branch, not from the default branch | Check reachability with `git merge-base --is-ancestor` and name the owning branch and pull request |
| Accepted a nearby preservation test as covering the gap | Found a test that checks record preservation under an error and marked the test ask covered | That test exercised a different, locked withdrawal function, not the mismatch path of the function under review | Grep for the validator symbol and the error text, then read the tested function name |
| Dismissed the cited nightly by its run id alone | Trusted the plan that the named run was the most recent and about another area | A later schedule changes the answer; the head and the failed jobs must be read | Resolve the workflow id, list recent runs, confirm the latest scheduled run and its head SHA |

## Results & Parameters

| Check | Required evidence |
| --------- | ------------------ |
| Never on default branch | Zero matches at base for every premise token; pickaxe over `--all` hits only non-ancestor refs; owning branch named with pull request state |
| Named release is clean | `git show <release>:<path>` has zero matches for the tokens |
| Required behavior holds | Cited lines and guard order read from the base commit |
| Claimed test record | Exact node IDs re-executed in a detached worktree at the base; collected case count matches; worktree removed |
| Residual coverage gap | Test-tree grep for the validator symbol and error text finds no cover; similar tests exercise a different function |
| Closing keyword | Required behaviors satisfied at base plus the residual-test pull request; off-branch port tracked by an open issue |
| Guard note | Advisory statement plus tracked port issue plus a do-not-merge pull request on the source branch |

### Configuration

```bash
git fetch origin main && git rev-parse origin/main
git merge-base --is-ancestor <base> origin/main && echo ancestor
git log --all --oneline -S '<token>' -- <path>
git branch -a --contains <hit> && git merge-base --is-ancestor <hit> origin/main || echo NOT-ON-MAIN
git show <release>:<path> | grep -c '<token>'
git worktree add --detach <scratch-wt> <base>
git worktree remove --force <scratch-wt>
gh run list --workflow <id> --limit 5 --json databaseId,event,headSha
```

### Expected Output

- A verdict with one re-derived evidence row per plan claim, each bound to the base commit.
- A list of N/A sections and residual risks.
- GO with zero required findings when every proof holds; a required finding per wrong claim that
  changes the disposition.

## Verified On

| Project | Context | Details |
| --------- | ------------------ | ----------------- |
| A Python service repository | Independent round-1 issue-plan review, premise-false closeout plan | Five required behaviors verified at the base, four test nodes re-executed (six collected cases passed), one residual test gap confirmed, latest scheduled run rechecked. See [notes](./issue-review-premise-false-closeout.notes.md). |

## References

- [verify-audit-issue-reproduces-before-fixing](verify-audit-issue-reproduces-before-fixing.md) — phantom versus removed classification, pickaxe, and ancestry commands.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — plan-time premise verification and plan-claim re-run.
- [stale-plan-already-resolved](stale-plan-already-resolved.md) — checks for an already-satisfied premise.
- [automation-moot-issue-regression-guard-pattern](automation-moot-issue-regression-guard-pattern.md) — regression guard for an already-satisfied invariant.
- [review-exchange-role-independence](review-exchange-role-independence.md) — independent reviewer context.
- [gh-create-pr-linked](gh-create-pr-linked.md) — closing-link decisions.
