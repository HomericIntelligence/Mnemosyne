---
name: shared-storage-cleanup-candidate-triage
license: BSD-3-Clause
description: "Decide which data under a shared deployment root is removable without breaking the component that owns it. Use when: (1) a cleanup request asks which files under a shared storage root are unused, (2) a versioned directory looks stale because it is not the current pointer, (3) a toolchain cache or interpreter has no repository references, (4) an analysis proposes deletion but the executing identity cannot write the parent directory, (5) a cache tree holds the executable or current directory of a running process, or (6) the owner approves only part of a cleanup inventory."
category: tooling
date: "2026-12-03"
version: "1.1.0"
verification: verified-local
user-invocable: false
tags: [shared-storage, cleanup, retention, artifact-retirement, atime, permissions, rollback, deployment-root, process-activity, owner-scope]
---

# Shared-Storage Cleanup Candidate Triage

## Overview

| Field | Value |
| ------- | --------------- |
| **Date** | 2026-12-03 |
| **Objective** | Decide whether each candidate under a shared deployment root is unused, before any deletion. |
| **Outcome** | Operational. Triage rejected false candidates in a multi-gigabyte deployment root and produced keep, remove, and blocked rows. A later owner-approved cleanup pass deleted only the selected categories and kept a cache subtree that held the executable of a running process. The original triage did not exercise deletion. |

## When to Use

- A request asks which data under a shared deployment root can be removed.
- A versioned directory is not the current pointer, and it looks stale.
- A toolchain cache, interpreter, or binary has no repository references.
- A cache or tool directory contains an executable, interpreter, or working directory that a running process uses.
- An analysis proposes deletion, but the executing identity cannot write the parent directory.
- The owner approves only some categories from a cleanup inventory.

Do not use this skill for a repository file with a resolver fallback. Use
[layered-artifact-removal-verify-fallback-content](layered-artifact-removal-verify-fallback-content.md).
Do not use it to relocate a tree. Use
[slurm-shared-storage-artifact-relocation](slurm-shared-storage-artifact-relocation.md).

## Verified Workflow

### Quick Reference

```text
map owner and mode -> read the prune and retention contract -> find every live pointer
-> check access evidence -> check delete authority -> verdict table -> owner commands
```

Core rule: a repository search and a current-pointer check do not prove disuse.

### 1. Map the root to owners and permission boundaries

- Read the layout contract for the root. List the allowed entry names.
- Record the owner, group, and mode of each parent directory.
- Mark protected paths. They are not candidates, even when they look stale.
- Treat a denied subtree as unknown. Do not enumerate it.

### 2. Read the owning component's prune and retention contract

- Find the code or operator guide that writes the candidate directory.
- Record the exact retention rule. A common rule keeps the current version, the previous current version, and the N newest other versions.
- Every entry inside that window is a live rollback target. A manual delete removes recovery.
- Do not infer the rule from modification times alone. Read it.

### 3. Find every live pointer

- Follow symbolic links such as `current`.
- Read the status, gateway, manifest, and release records.
- A record that names an older revision keeps it live for migration, audit, or rollback.
- Re-read the records immediately before the verdict. A release can move a pointer while you analyze.

### 4. Check access evidence for toolchain, cache, and interpreter candidates

- On a `relatime` mount, an access time (atime) after the last modification shows a recent read.
- A repository search cannot see an explicit command-line input. An operator can pass a binary or an interpreter path as a required argument.
- Check running-process paths when the host permits it, not only open files. On Linux, inspect `/proc/*/exe`, `/proc/*/cwd`, and `/proc/*/fd/*` targets for each candidate.
- A process that executes a binary from a candidate subtree keeps the inode after the path is removed. The delete can exit 0 and report freed space, while the next spawn or plugin start fails. Treat a candidate subtree that contains a process executable or current directory as live.
- If one child cache is active, remove only the inactive sibling subtrees and report the kept child.
- Treat a recently read binary or interpreter as live, even when no source file names it.
- Treat a cache as regenerable only after you confirm that nothing reads or executes from it.

### 5. Check delete authority before you promise space

- To remove an entry, you need write and execute permission on its parent directory.
- If the parent is group read-only and you are not the owner, the owning service principal must run the removal.
- Do not use force, change modes, or borrow another identity to bypass this boundary.
- An empty directory needs the same parent permission.

### 6. Build the verdict table

Use one row for each candidate:

| Candidate | Size | Retention rule | Live pointer | Access evidence | Delete authority | Verdict |
| --------- | ---- | -------------- | ------------ | --------------- | ---------------- | ------- |
| `<path>` | `<n>` | `<rule>` | `<pointer>` | `<time>` | `<self>` | `keep` |

Use these verdicts:

- **keep**: the retention window, a live pointer, or recent access covers the entry.
- **remove**: no retention rule, no live pointer, no recent access, and the executing identity can write the parent.
- **blocked**: removable in principle, but only the owner can act. Give the exact command.
- **unverified**: a subtree or a record was unreadable. Do not treat it as absent.

### 7. Act only on the remove set

- Use explicit paths. Do not use globs for destructive commands.
- Do not expand the remove set beyond the owner's approved categories. When the inventory contains several large candidate groups, list their sizes and ask the owner to select the groups before deletion. Report every unapproved group as retained.
- Remove the smallest entry that satisfies the request. Prefer one command for each entry.
- Record the result.
- Report the blocked set with the owner command. State the space that the executing identity can and cannot reclaim.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| 1 | Treated "no repository references" as proof of disuse. | The entry was a required command-line input and had a recent access time. | A source search cannot see explicit operator inputs. Check access evidence. |
| 2 | Treated "not the current pointer" as stale. | The component retained the previous current and the N newest versions for rollback. | Read the retention contract. The current pointer is not the only live pointer. |
| 3 | Planned the deletion before checking parent modes. | The large candidates were in group read-only directories owned by a service principal, so the analysis could remove none of them. | Check delete authority first, and give owner commands for blocked items. |
| 4 | Used an earlier directory listing and status record. | A new release changed the current pointer and pruned one candidate during the analysis. | Re-read pointers and listings immediately before the verdict. |

## Results & Parameters

### Verdict record

```yaml
candidate: <absolute path>
size_bytes: <integer>
owner: <user:group>
parent_mode: <octal>
retention_rule: <rule text or none>
live_pointers: [<pointer>]
access_evidence: <atime or process or none>
process_paths: [<exe>, <cwd>, <open-fd>]
owner_scope: <approved-category or all-candidates>
delete_authority: <self or service-principal or none>
verdict: keep | remove | blocked | unverified
```

### Expected Output

- A keep, remove, and blocked table with one evidence row for each candidate.
- A report of process-path checks that kept active cache subtrees.
- A list of owner-approved categories and retained categories.
- The exact owner commands for blocked items.
- No deletion of a retention-window entry, a live-pointer target, or a recently read or executed input.
- A clear statement of the space that the executing identity can and cannot reclaim.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-lane deployment root | Read-only cleanup analysis | A retention window and access times rejected false candidates. The delete path was not exercised because the executing identity lacked parent write permission. See [notes](shared-storage-cleanup-candidate-triage.notes.md). |
| Shared home-storage cleanup pass | Owner-approved category cleanup; active cache executable retained | Approved categories deleted; active process executable subtree and unapproved categories stayed. See [notes](shared-storage-cleanup-candidate-triage.notes.md). |

## References

- [Agent authority and host permissions policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md)
- [Layered artifact removal](layered-artifact-removal-verify-fallback-content.md)
- [Shared-storage artifact relocation](slurm-shared-storage-artifact-relocation.md)