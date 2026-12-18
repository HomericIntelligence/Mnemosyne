---
name: external-orchestration-tool-adoption
description: "Map the proposed tool to the workflow layers it must own, then verify placement and enumerate the interaction surface before you run an external agent-orchestration tool against a repository. Use when an external tool (not an internal component) would replace, run, or supply patterns to work in an existing repository, including a proposal to use it instead of the current workflow."
category: tooling
date: 2026-12-04
version: "1.1.0"
user-invocable: false
tags: [external-tool, orchestration, adoption, placement, guardrails, evaluation, layer-mapping, capacity-decision]
---

# External Orchestration Tool Adoption

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-04 |
| **Objective** | Decide which capacity an external agent-orchestration tool can hold in an existing repository workflow, whether it can run against the repository, and what must be in place before the first run. |
| **Outcome** | Successful. An evaluation was prepared: the tool's write surface, input contract, and global-vs-local effects were enumerated and recorded. No run was executed. |

## When to Use

- An external agent-orchestration tool (a tool that takes a goal, decomposes it into tasks, and runs doer/reviewer agents over the target repository) would run against a repository that the tool does not own.
- An issue, goal, or plan asks to implement work in an existing repository with established conventions and policy, and the tool is proposed as the runner.
- The tool's own documentation presents the target repository as a compatible host without confirming the repository's own rules.
- A proposal says to use an external tool instead of the current workflow, and the decision needs a capacity outcome: replace, embed, borrow patterns, or reject.

## Verified Workflow

### Quick Reference

```text
Layer-map the claim -> capacity decision (replace | embed | borrow patterns | reject)
-> placement (owner) -> write inventory (global vs repo-local) -> repo policy copied
into guardrails -> gitignore check -> explicit dependency setup -> goal document
(not a tracker issue) -> one active goal per repository -> operator owns PRs
```

### Suggested Approach

1. Layer-map the replacement claim first. Split the work into the layers it spans. Name the agent runtime layer, which runs the agents that do the work. Name the delivery state-machine layer, which the repository owns: tracker issues, review gates, merge gates, branch protection, and cleanup. Enumerate the tool's documented integration surface and map each layer to an owner. A tool that owns no layer the workflow requires is not a replacement for the workflow. Record one capacity decision first: replace, embed, borrow patterns, or reject. The remaining steps apply only to replace and embed decisions. Check implementation-language fit and CI-platform fit in the same step. A tool whose language does not match the repository, or whose CI does not cover the developer platform, moves the decision toward embed or borrow patterns.
2. Confirm placement first. An external tool is not carried by the host distribution. Ask the repository owner to record where the tool and its configuration belong: repo-local, machine-global, or rejected. A plan approval proves that the work is correct. It does not prove that placement is authorized.
3. Inventory the tool's writes. List what the tool writes, and where, before the first run.

   - Machine-global state (shared across repositories on the host): contracts, skills, instruction paths, hooks. Record that these are global, before running.
   - Repo-local state (created or rewritten inside the repository): a state directory, frozen config, guardrails, invariants, hook files, and a worktree area. List each and mark whether it persists as state or is a template.
4. Check what the tool's agents actually enforce. Tool contracts enforce the tool's own discipline, not the repository's stated rules. Copy the repository's own policy — worktree isolation, no locks on shared storage, environment-variable and configuration rules, writing standard, git operations, sign-off and PR rules — into the tool's guardrails or invariants. Do not assume the tool reads the repository's own agent-instructions file.
5. Check gitignore behavior. The tool writes settings, hooks, or state files in the repository. If the repository ignores that file, the file will not propagate to other checkouts or to CI. Decide explicitly whether that is acceptable.
6. Check dependency-setup detection. Worktree auto-setup detection covers package.json-style layouts. A repository without a detected package manifest gets no automatic install in each worktree. Pass the appropriate explicit post-worktree setup command (for example an environment-sync command), or confirm that dependencies are not needed.
7. Check the input contract. Many orchestration tools take a goal document, not a tracker issue. There is no tracker-to-task bridge unless the tool declares one. Convert each issue to a goal document before the run, or record an explicit batch decision. A repository typically supports one active goal at a time.
8. Check who owns publishing. The tool manages local git state — task branches, worktrees, an integration branch. The operator owns publishing commits, opening pull requests, choosing PR bases, and closing issues.
9. Record the decision. Write the placement authority, the write inventory, the policy-copy step, and the input-to-goal conversion into the run record or the plan.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Assume the tool reads the target repository's policy and issue tracker | The evaluation stage assumed that an orchestration tool imports the repository's tracker issues and that its agents enforce the repository's stated rules | The tool's input is a goal document. Its agents enforce the tool's own contract, not the repository's agent-instructions file. No tracker bridge exists unless the tool declares one | Enumerate the input contract and the write surface in the evaluation, and copy the repository policy into the guardrails explicitly |
| Assume the current release line is years old and current to the request | The evaluation first treated an older release line as the current reference for the "even wave" items | The tool released newer versions, and those even-wave items were already shipped in the older line. The unshipped question is the current release, not the historical one | Check the current release before the plan. Confirm whether the requested items are still unshipped before proposing an adoption |
| Read an "instead of" proposal as an adoption-readiness question | The evaluation jumped to placement, write inventory, and guardrail copy for a tool proposed to replace the workflow | The tool owned the agent-runtime layer but no layer of the repository's delivery state machine. Its integrations covered models, tools, memory, channels, and tracing, with no tracker, pull-request, or merge-gate integration | Layer-map the claim and record a capacity decision before adoption preparation. An unowned required layer changes the disposition to embed, borrow patterns, or reject |

## Results & Parameters

### Configuration

```text
Capacity         layer-map first: replace, embed, borrow patterns, or reject.
                 Preparation applies only to replace and embed decisions.
Placement        owner-confirmed before any run; approval is evidence, not placement authority.
Input            goal document, not a tracker issue; convert each issue deliberately.
Worktrees        explicit dependency setup when the layout is not auto-detected.
Guardrails       repository policy copied in; the tool contract does not carry it.
Output           one run per goal; publishing and PR are operator-owned.
```

### Expected Output

- A recorded capacity decision with its layer map.
- A recorded placement decision with the owner as the authority.
- A written inventory of the tool's writes, split into global and repo-local.
- A guardrails file that carries the repository's own policy.
- A goal document per issue, or an explicit batch decision recorded.
- The operator owns PRs, issue closure, and merges.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A private Python/uv-based infrastructure repository | Evaluation of a public external multi-agent orchestration tool against an existing repository | Preparation only; the tool was never run. Manual verification of the tool's documented behavior and the repository's own rules. |
| A private Python infrastructure repository | Layer-map evaluation of a proposal to run a public agent-orchestration framework instead of the current workflow | Preparation only; no run was executed. The capacity decision moved to borrow patterns or a bounded pilot. |

## References

- [Verify placement authority before you implement external material](verify-placement-authority-before-implementing-external-material.md)
- [Third-party contribution: follow the target repository's rules](third-party-contribution-follow-target-repo-rules.md)
- [External codebase pattern integration](external-codebase-pattern-integration.md)
