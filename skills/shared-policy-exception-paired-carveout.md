---
name: shared-policy-exception-paired-carveout
description: "Amend a workflow rule that must exceed a shared policy default by co-editing the workflow contract and the shared policy in one change, with a bounded carve-out that keeps the default for other workflows. Use when: (1) a request lets one workflow do an action that a shared policy forbids or treats as unauthorized by default, (2) the rule text exists in an installed harness copy and in a versioned source repository, or (3) an exception in one workflow file would contradict an unchanged prohibition in a general policy document."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - policy-amendment
  - carve-out
  - shared-policy
  - workflow-contract
  - exception-scope
  - installed-copy
  - single-source-of-truth
  - rule-ownership
---

# Pair a workflow exception with a bounded carve-out in the shared policy

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Change what one workflow can do without leaving a contradiction between its contract and the shared policy that governs every workflow. |
| **Outcome** | successful — the workflow contract and the shared policy were amended in one change; the source-repository change merged, and the installed harness copy showed the new rule after a sync. |

## When to Use

- A request makes one workflow perform an action that a shared policy document forbids by default or treats as not authorized.
- The rule text exists in an installed harness copy and in a versioned source checkout.
- A new exception in one workflow file would contradict an unchanged prohibition in a general policy document.
- Other workflows must keep the original default after the change.

## Verified Workflow

### Quick Reference

```bash
# 1. Find every copy of the rule sentence: installed tree, source skills, and source policy docs.
grep -rn "<rule phrase>" <installed-skills-tree> <source-checkout>/skills <source-checkout>/docs
# 2. In one branch from the source checkout, edit the workflow contract and the shared policy together.
# 3. After publication, sync the installed copy from the source and confirm the new sentence.
grep -n "<new-sentence-fragment>" <installed-skills-tree>/<workflow>/SKILL.md
```

### Suggested Approach

1. **Find every owner of the rule sentence.** The file named in the request is not the only copy. Search the installed harness tree, the source repository's workflow files, and its shared policy documents for the rule phrase.
2. **Edit the source repository, not the installed copy.** The installed harness path holds deployed copies: plain files with no version control and no documentation tree. A durable edit goes to the source checkout from an isolated worktree and reaches other hosts only through a PR. Use the installed copy only as a deployment target.
3. **Put the bounded permission in the workflow contract.** State the permission as checkable conditions: who owns the artifact, which state must be verified before the action, and which state must be empty.
4. **Add the conditional carve-out to the shared policy in the same change.** Keep the original default sentence for all other workflows, and add one sentence that names the condition under which a workflow may act. For example, a policy line that said "do not treat ordinary delivery as a cleanup request" gains a sentence that a workflow declaring post-delivery cleanup can remove its own invocation-created worktree after verified remote delivery, provided the worktree is clean and fully integrated, and keeps the default for other deliveries.
5. **Leave peer workflows on the default.** When sibling workflows restate the rule with their own authority rules, change only the workflows in scope and let their contracts keep governing them.
6. **Sync the installed copy after publication.** Copy the changed file from the source to the installed harness path, or install the plugin update, and confirm the sentence with a grep. Report that the installed copy now matches the source.
7. **Apply the new rule to the current session when its conditions hold.** After remote delivery, remove only the worktree that satisfies every stated condition, with non-forced removal and without deleting branches.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | --------------- | -------------- |
| Looking for the rule owner only beside the installed workflow file | Checked for a sibling policy docs directory under the installed harness tree and ran version-control queries in that tree. | The installed tree is a deployed copy: it has no repository metadata and no documentation tree, so the general policy sentence was not there. | Resolve the source repository checkout first; grep the source skills and policy docs for the rule sentence before editing. |

## Results & Parameters

### Configuration

| Artifact | Change |
| -------- | ------ |
| Workflow contract in the source checkout | Add the bounded permission as checkable conditions; preserve the prior guards. |
| Shared policy document in the source checkout | Add one conditional carve-out sentence; keep the default sentence for other workflows. |
| Installed harness copy | Sync from the source after publication; verify the changed text with grep. |

### Expected Output

- One PR changes the workflow contract and the shared policy together.
- Workflows outside the scope keep the original default behavior.
- A grep of the installed copy shows the new rule text after the sync.

## Verified On

| Project | Context | Details |
| -------- | --------- | --------- |
| Workflow-skill source repository and its installed harness copy | Policy amendment that allowed a delivery workflow to remove its own worktree after a verified PR | [notes](shared-policy-exception-paired-carveout.notes.md) |

## References

- Related: [skill-teaching-stale-practices-contradicting-canonical-docs](skill-teaching-stale-practices-contradicting-canonical-docs.md) (reconciling a skill that contradicts canonical repository guidance)
- Related: [tooling-athena-installed-plugin-missing-helper-fallback](tooling-athena-installed-plugin-missing-helper-fallback.md) (installed tree versus trusted source checkout for helper resolution)
