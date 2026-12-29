---
name: planning-pr-bound-requirement-satisfaction
description: "Decide whether a requirement is already satisfied and prove which pull request delivered it when an issue binds delivery to a pull request candidate or a stacked branch. Use when an issue names a bound starting candidate inside a pull request, when the subject subsystem exists only on the pull request branch or its base branch, when the issue reserves default-branch integration to another record, or when evidence must attribute a commit to a pull request on a squash-merged or stacked branch."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
license: BSD-3-Clause
verification: verified-local
tags:
  - planning
  - pr-bound-requirement
  - bound-starting-candidate
  - stacked-branch
  - default-branch-absence
  - satisfaction-binding
  - commit-attribution
  - squash-merge
  - ancestry
  - already-shipped
  - issue-plan
  - closeout
  - delivery-split
---

# Planning: PR-Bound Requirement Satisfaction

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a requirement is already satisfied and prove which pull request delivered it, when the issue binds delivery to a pull request candidate or a stacked branch. |
| **Outcome** | Successful. An amendment issue bound to a pull request on a stacked branch was already implemented in that pull request after its bound starting candidate and before merge. The plan recorded the satisfied state with zero code change and stopped for independent review. |

An issue can bind a requirement to one pull request candidate instead of the default branch: it names a bound starting candidate, says the correction owns a path inside that pull request, and reserves default-branch integration to a different record. The subject subsystem can be absent from the default branch, or present there only at an earlier stage. On that layout, the default branch cannot decide satisfaction, and subsystem absence from the default branch is not residual work. Decide satisfaction at the pull request's merged head and the branch that carries it. Prove commit-to-pull-request attribution by ancestry.

## When to Use

- An issue names a bound starting candidate commit inside a pull request, or says the change owns one path inside that pull request.
- The subject subsystem or cited code region exists only on the pull request branch or its base branch, often a stacked branch, or exists on the default branch only at an earlier stage without the subject subsystem.
- The issue reserves default-branch integration to another umbrella record.
- A planning exchange or an honest-resolution request asks you to plan an issue that may already be satisfied, and the default branch cannot prove it either way.
- You will write an evidence sentence that attributes a commit or a behavior to a pull request on a squash-merged or stacked branch.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the delivery vehicle: merge state, base branch, merged head, body.
gh pr view <number> --json state,mergedAt,baseRefName,headRefOid,body
gh pr list --head <base-branch> --state all --json number,state,baseRefName

# 2. Prove the bound candidate and correction commits sit in the pull request.
git merge-base --is-ancestor <bound-candidate> <pr-merged-head> && echo "candidate in PR"
git merge-base --is-ancestor <correction-commit> <pr-merged-head> && echo "correction in PR"
git log --oneline --follow -- <cited-path>

# 3. Read requirement evidence at the delivery tree, not the default branch.
git show <pr-merged-head>:<cited-path>
git show <stack-tip>:<cited-path>
git ls-tree <default-branch-base> <cited-path>
```

### Suggested Approach

1. **Bind the delivery vehicle before any satisfaction check.** Read the pull request with `gh pr view`: state, merge time, base branch, head object ID, and body. Read the pull request list for the branch it merged into (`gh pr list --head <base-branch> --state all`) to learn whether the vehicle reaches the default branch. Record the merge commit and the branch tip. A merged pull request on a stacked base branch is a delivery vehicle even when no pull request exists toward the default branch.

2. **Prove candidate-to-head topology.** The bound starting candidate can predate the correction. Test the candidate and each candidate correction commit with `git merge-base --is-ancestor <commit> <pr-merged-head>`. When the candidate is an ancestor of the merged head, the correction could land inside the pull request. Read the pull request body for its requirement mapping, hosted evidence record, and review record.

3. **Find the delivery tree.** Use the pull request's merged head and the branch tree that contains it. When the cited file exists on the default branch, check whether the cited subsystem exists there at all (`git ls-tree`, content search). A file at an earlier stage is not a partial satisfaction; the default branch is simply not the subject tree.

4. **Decide default-branch absence.** Absence from the default branch is not remaining work only when all three facts hold:
   - the subject subsystem never existed on the default branch;
   - the issue reserves default-branch integration to another record;
   - the branch carrying the delivery has no pull request toward the default branch.
   State each fact in the plan. Do not propose a default-branch change, a port, or a rebase of the stacked branch for this issue.

5. **Map each requirement bullet to delivered evidence.** For each bullet, cite the function or line range and the behavior-first test in the pull request's merged tree, or in the branch tip that contains it. Read the exact files with `git show <tree>:<path>`. Bind the whole plan to one common evidence base; name both the default-branch base and the delivery tree in the evidence-base section.

6. **Attribute commits by ancestry, not by branch memory.** Before you write that commit X delivered behavior Y in pull request N, run `git merge-base --is-ancestor <commit> <pr-merged-head>`. Under squash merges the original commit is not an ancestor of the merged branch; content enters through the squash commit. In a stacked chain, one commit's content can reach the branch tip through a sibling pull request's squash, and the sibling can add a supplementary line of the requirement. When the ancestry test fails for the named pull request, find which squash carries the content with branch containment (`git branch -a --contains <commit>`) or a tree comparison, and name the delivery split: owning pull request for the core behavior, sibling pull request for the supplementary behavior. Keep the satisfaction claim accurate. Never attribute the sibling pull request's content to the owning pull request.

7. **Shape the governed-exchange plan.** When the exchange requires a canonical plan and forbids issue-state changes, publish one plan with zero code change:
   - declare only the issue's named scope targets; keep the required nonempty scope, and do not add conditional CI-record targets when no code change is proposed;
   - include the resolved state, the evidence base, the requirement-to-delivery mapping, the validation record, and the residual steps: independent review of the evidence, then authoritative issue closure;
   - in the validation record, separate hosted evidence recorded by the delivery from local runs; name repository validation commands for later verification and never claim a command passed unless it ran;
   - record unresolved boundaries: umbrella integration stays with its owning record; later reintroduction of removed behavior needs a new issue;
   - prepare the plan, re-prepare against a fresh snapshot, require an identical precondition and operation, publish the exact create, verify the readback, and stop for the reviewer role.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Decide satisfaction at the default branch | Checked the cited path on the default branch; the path existed there from an earlier pull request but held only an earlier-stage decoder, not the subject subsystem | The subsystem lived only on the stacked delivery branch; the default-branch check could conclude "absent, plan a change" against a tree that never held the subject | Bind satisfaction to the pull request's merged head and the branch that carries it; record that default-branch absence is not remaining work under the three stated facts |
| Attribute a commit to the owning pull request by branch | Cited a commit as delivered in the issue's pull request because its content appeared at the branch tip | `git merge-base --is-ancestor <commit> <pr-merged-head>` failed; the commit landed through a sibling pull request's squash in the same stack, and review filed a non-blocking attribution finding | Test ancestry against the pull request's merged head before writing the attribution; name the delivery split when a sibling squashed pull request carried the content |
| Declare conditional CI-record targets in a zero-change plan | Considered declaring conditional inventory targets because the issue named them | With no code change the conditional targets do not activate; extra declared targets enlarge exchange scope without work | Declare only the issue's named change targets and state in the visible plan why the conditional targets are not declared |

## Results & Parameters

### Configuration

```bash
# Delivery vehicle binding
gh pr view <number> --json state,mergedAt,baseRefName,headRefOid,body
gh pr list --head <base-branch> --state all --json number,state,baseRefName

# Topology and attribution proof
git merge-base --is-ancestor <bound-candidate> <pr-merged-head>
git merge-base --is-ancestor <correction-commit> <pr-merged-head>
git branch -a --contains <commit>

# Exact-tree evidence
git show <pr-merged-head>:<path>
git show <stack-tip>:<path>
git ls-tree <default-branch-base> <path>
```

| Decision | Required evidence |
| --------- | ------------------ |
| Requirement satisfied at the delivery vehicle | Issue binds the pull request candidate; candidate is an ancestor of the merged head; each bullet maps to code and a behavior-first test in the merged tree; pull request body records the requirement mapping and hosted evidence |
| Default-branch absence is not remaining work | Subsystem never existed on the default branch; issue reserves default-branch integration to another record; the carrying branch has no pull request toward the default branch |
| Commit is delivered by pull request N | `git merge-base --is-ancestor <commit> <N merged head>` succeeds, or the squash that carries the content is named |
| Sibling pull request delivered part of the requirement | The commit fails the ancestry test against the owning pull request; branch containment or tree comparison names the sibling squash; the delivery split is stated |
| Zero-change exchange plan is complete | Issue-named scope targets declared; requirement mapping and validation record present; residual steps name review and authoritative closure; planned publication verifies by exact readback |

### Expected Output

- A plan that states the resolved state with zero code change, names the delivery vehicle and the default-branch base, and maps every requirement bullet to exact delivered code and tests.
- Evidence sentences that attribute each commit to the pull request whose merged head contains it, with any sibling-pull-request delivery split named.
- A verification record of the commands run, with hosted evidence separated from local runs.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A public repository | One read-only planning exchange for an already-satisfied amendment bound to a pull request on a stacked branch | Bound candidate was an ancestor of the merged head; correction commits landed in the pull request; subsystem absent from the default branch; no pull request led from the carrying branch to the default branch; independent review returned GO with one non-blocking attribution finding. See [notes](../skills/planning-pr-bound-requirement-satisfaction.notes.md). |

## References

- [planning-check-already-shipped-before-planning](planning-check-already-shipped-before-planning.md) — default-branch already-shipped checks and evidence boundaries.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — premise verification and bound-vehicle selection.
- [merged-content-verify](merged-content-verify.md) — merged content proof by ancestry and file markers.
- [git-branch-state-triage-and-recovery](git-branch-state-triage-and-recovery.md) — squash-merge branch classification and containment.
- [git-stacked-prs-rebase-merge-worktree-orchestration](git-stacked-prs-rebase-merge-worktree-orchestration.md) — stacked pull request mechanics.
