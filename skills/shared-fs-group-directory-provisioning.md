---
name: shared-fs-group-directory-provisioning
description: "Provision the right shared-filesystem directory mode, and place user-owned entries below it correctly. Use when: (1) a team needs a shared drop area on a cluster or shared filesystem, (2) ownership or write failures occur for group members, (3) the service account must read files that another user wrote, (4) per-user entries share one parent with service-private records, (5) a declared path manifest or an inventory check must accept the new entries, (6) you must size available capacity before team use, (7) a name-adding workaround (symlink or hard link) for a missing shared artifact fails because the directory is read-only, (8) an admission check requires read-only file modes (for example 444 or 555) and the files arrived with writable modes, or (9) you restore a sealed shared directory from an active setgid mode (for example 2755 to 555) and an exact-mode check sees a leftover setgid bit."
category: tooling
date: 2026-10-21
version: "1.4.1"
user-invocable: false
tags: [posix, permissions, setgid, sticky, group, shared-storage, provisioning, umask, quota, per-user, path-manifest, identity-encapsulation, mode-restore]
---

# Shared-Filesystem Directory Provisioning

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-21 |
| **Objective** | Select the correct shared directory mode for one writer relationship, and give the consumer path to each user-owned entry. |
| **Outcome** | Operational. Mode `2775` served one team group. Mode `3733` served many users who write one parent that a service account reads. Mode `2750` served one user's entry that the service group reads. |

## When to Use

- Create a shared area for a team or service group on a shared filesystem.
- Group members report permission denied or wrong-group files in a shared area.
- A service account cannot read files that users write, or it reads a file that another user must not overwrite.
- Several users stage entries in one parent that also holds service-private records.
- A declared path manifest, attestation, or repair tool must accept the new entries.
- A group member who is not the entry owner must repair modes or ownership of existing entries, and the change fails.
- Answer a capacity question for a directory before large artifacts move in.
- A workaround must add a name to a shared artifact directory, or an admission check rejects file modes.
- A script opens a sealed shared directory at a setgid active mode (for example `2755`) and restores the sealed mode (for example `0555`), but the exact-mode check reads a leftover setgid bit (`2555`).

## Verified Workflow

### Quick Reference

Select the mode from the writer and reader relationship. Do not copy one mode to a different relationship:

| Writers | Reader | Parent mode | Entry mode | Purpose |
| --- | --- | --- | --- | --- |
| One team group | That group | `2775` (`2770` for team-only) | umask `002` | Group-writable team area |
| Many users | One service account | `3733` (setgid + sticky + write/execute) | `2750` or `750`, owner is the user | Per-user drop area |
| Any | Any | A mode that hides the parent | — | Isolation of one user's entries |

Verify each step:

```bash
getent group TEAM_GROUP        # the group exists
id -nG                         # the current user is a member
install -d -m 2775 PATH        # team area, or -m 3733 for a many-user parent
install -d -m 2750 PARENT/USER # one user's entry below a 3733 parent
ls -ld PATH PARENT/USER        # expect drwxrwsr-x, or drwxrws-wt, or drwxr-s---
```

### Suggested Approach

1. Decide the writer set first. One group that shares work needs `2775` with umask `002`. Many users who each own their files, and one service account that reads them, need a parent that is group-writable, group-executable, not group-readable, and sticky. Mode `3733` gives that parent.
2. Bind the group before a write. `getent group` shows the record. `id -nG` shows the current group list. If the user is not a member, request an administrator action. Do not work around the group.
3. Use setgid for inheritance. The setgid bit makes each new file and subdirectory inherit the parent group. The service account then reads user files without a per-user group. `chmod g+s` adds the bit to an existing directory. A recursive setgid repair applies to directories only, for example `find PATH -type d -exec chmod g+s {} +`.
4. Use the sticky bit when many users write one parent. The sticky bit lets a user remove or rename only its own entries. The service account cannot replace another user's entry. Add it together with setgid: mode `3733` shows as `drwx-ws-wt`.
5. Choose the entry mode from the reader. An entry that the service group must read takes `2750` (`drwxr-s---`), so other users get no traversal. An entry that only its owner uses takes `0750`. Do not use `0700`; the service account then cannot traverse it.
6. Check the identity of the reader against the mode. The sticky bit stops deletion, not reading. A parent that ordinary users can list reveals the names of other users' entries. Use group-write plus group-execute without group-read (`rwx-wx` style) when names must stay private.
7. Keep service-private records out of the shared parent. A private record directory below the same parent keeps mode `0700` and its own owner. Only the parent changes mode. Change the mode check that runs for the parent, not the one for the private records.
8. Update the declared path manifest and the inventory or attestation tool together with the mode. Use one component token for a user name in a glob-style manifest, not a pattern that also matches the private record names. A token that cannot overlap another pattern prevents an ambiguous-policy refusal. The token must also refuse a name that starts a segment with a dot, `.intake*`, or `../`.
9. Verify with `ls -ld` and with the tool that consumes the path. Expect `drwxrwsr-x` for `2775`, `drwxrws-wt` for `3733`, and `drwxr-s---` for `2750`.
10. Run mode repairs as the entry owner. On cluster filesystems, a group member with write access still cannot change the mode or owner of an entry that another account owns: the change tool returns `Operation not permitted` (`EPERM`). Plan the bulk repair to run as the owning service account, or an administrator, on a host where that account can run commands. Verify with `stat -c '%a %U %G %n'` on one entry after the repair.
10. For a capacity question, inspect the mount, not the directory. `df -h PATH` and `stat -f PATH` show mount capacity. A directory has no size limit of its own unless the filesystem enforces tree or user quotas.

11. Treat a read-only shared directory as a decision, not a fault. Before you propose a link or copy that adds a name, run `stat -c '%a %U %G' DIR` and test write permission for the acting account. If the directory is read-only, someone probably made it so on purpose. Do not `chmod` it. Ask the owner for the name, or use a path that you may write.
12. Verify a "done" claim before you relay it. A peer or a tool can report a link or mode change as complete while the command failed. Read the result directly (`readlink`, `stat`) and relay only what you read.
13. Fix a file-mode admission failure on the files, not on the directory. When admission requires read-only modes and older tooling published writable files, use one of two paths: an owner-approved mode change on those files, or a re-pull through the supported path that publishes the required mode. Hard-linked names share one inode, so one mode change covers every name. A file that several pools share needs owner approval before the mode change, because it affects every pool that reads it.
14. Clear special bits before an exact mode restore. When you open a sealed shared directory at an active mode that sets a special bit (for example `2755` with setgid), do not rely on a numeric `chmod 0555` alone to remove it. Run `chmod g-s DIR` first, then `chmod 0555 DIR`. On some filesystems or platforms the numeric mode keeps the setgid bit, so the restored directory reads back as `2555` and an exact-mode check refuses it. Read the exact octal mode back (`stat -c '%a' DIR`) and do not treat the directory as sealed until it matches the recorded mode.

The restore path differs by interpreter. A shell-driven restore that opened the directory with a four-digit `chmod 2755` (setgid) keeps the special bit on a numeric `chmod 0555` restore; it needs `chmod g-s DIR` first. A Python-driven restore does not: `os.chmod(path, 0o0555)` replaces the full mode and clears the setgid bit without a separate `g-s` step. Verify `stat -c '%a' DIR` on the target system before you rely on either path.

Keep these failure modes in view:

- A default umask of `022` removes group write from new files and group execute from new directories. Members use umask `002` for shared work, or repair with `chmod g+w`. The setgid bit sets the group, not the mode.
- A copied tree does not always keep the setgid bit or the group. `cp -a` and `cp -p` keep modes. A plain `cp` uses the umask for the mode.
- Group changes do not reach existing sessions. Start a new session or run `newgrp TEAM_GROUP`.
- A mode check that demands `0700` and owner equality on the shared parent rejects every user-written parent. Update that check with the mode change.
- A path manifest that lists only service-owned names refuses the new user entries, and an ambiguous match stops the attestation. Change the manifest in the same change.
- Expecting a group member to repair foreign-owned entries. Group write lets members create and remove their own entries. It does not allow `chmod` or `chown` on an entry that another account owns; that fails with `Operation not permitted`. Only the entry owner or an administrator can change modes.
- A numeric `chmod` after an active setgid mode can keep the setgid bit. Restore with `chmod g-s` before the exact numeric mode, then read back the exact octal mode. In a Python restore, `os.chmod(path, 0o0555)` clears the special bit without the `g-s` step.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Setgid alone for many users | Used `2775` for a parent that many users and one service account share. | The group write lets one user delete or rename another user's entry. Group read also reveals the names of other users' entries. | Add the sticky bit for many writers. Use `3733` to hide the names without stopping the service account. |
| Entry mode `0700` | Gave each user a private entry below a group-writable parent. | The service account is not the entry owner, so it cannot traverse the entry, and every read fails. | Use group-execute for the reader: `2750` with the service group. |
| Manifest unchanged | Changed the directory mode but kept the manifest patterns for service-owned names only. | The attestation and repair path classified the new entries as unknown or ambiguous and refused the tree. | Update the manifest, the token, and the mode check in one change. |
| Group member ran the bulk mode repair | A group member tried to make thousands of foreign-owned entries world-readable. | Every `chmod` on an entry owned by the service account returned `Operation not permitted`; nothing changed. | Run the repair as the owning service account, or an administrator, and verify a sample entry afterward. |
| Link workaround in a read-only directory | Tried to add a name for a missing shared artifact, and a peer reported it done. | The directory was read-only, so the command failed. The report did not match the state. | Check mode and write permission first. Verify with `readlink` or `stat` before you relay. Never `chmod` a directory that was made read-only on purpose. |
| Directory mode change for an admission failure | Considered loosening or tightening the directory to pass admission. | The check reads file modes, not the directory mode. | Change the files (owner-approved) or re-pull through the supported path. |
| Restore a sealed mode with numeric chmod alone | Opened a sealed directory at mode `2755` with setgid, then restored `0555` and required exact `555`. | The setgid bit remained, so the directory read back as `2555` and the exact-mode check refused every publication. | Clear the special bit with `chmod g-s` before `chmod 0555`, then read back `stat -c '%a' DIR`. |

## Results & Parameters

### Configuration

```yaml
team_area:
  mode: 0o2775            # 0o2770 for team-only access
  umask: 0o002
many_user_parent:
  mode: 0o3733            # setgid + sticky + write/execute
  entry_mode: 0o2750      # owner is the user, group is the service group
service_private_child:
  mode: 0o700
repair_executor:
  who: entry-owner-or-administrator  # a group member cannot chmod foreign-owned entries
sealed_mode_restore:
  active_mode: 0o2755                # setgid active mode
  sealed_mode: 0o0555                # exact target, no special bit
  clear_special_bit: "chmod g-s DIR" # shell restore: before the numeric mode
  python_restore: "os.chmod(path, 0o0555)"  # replaces the full mode; no g-s step
  verify: "stat -c '%a' DIR"         # expect 555, not 2555
```

### Expected Output

- `ls -ld` reports `drwxrwsr-x` for the team area, `drwxrws-wt` for the many-user parent, and `drwxr-s---` for one user entry.
- New files and subdirectories inherit the parent group.
- A user cannot delete or rename another user's entry.
- The service account reads every user entry that uses the group-execute mode.
- The attestation or inventory tool accepts the new entries without an ambiguity error.
- A restored sealed directory reads back the exact recorded octal mode (for example `555`), with no leftover setgid bit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized shared-storage deployments | Team artifact directory provisioned with mode `2775`. Capacity question answered from the mount, which had no visible per-user quota tooling. | See [notes.md](shared-fs-group-directory-provisioning.notes.md). |
| Anonymized service deployment | Many-user staging parent changed to mode `3733`, with private record directories kept at mode `0700` and the path manifest updated in the same change. | See [notes.md](shared-fs-group-directory-provisioning.notes.md). |
| Anonymized multi-terabyte artifact store | A group member could not `chmod` service-owned entries (`Operation not permitted`); the owning service account ran `find`-scoped mode repairs over the store and made every service-owned entry world-readable. | See [notes.md](shared-fs-group-directory-provisioning.notes.md). |
| Anonymized shared artifact publication store | A sealed store opened at mode `2755` with setgid, then restored with numeric `chmod 0555`, read back as `2555`; clearing the special bit with `chmod g-s` before the restore produced the verified exact mode `555`. | See [notes.md](shared-fs-group-directory-provisioning.notes.md). |

## References

- [GNU coreutils: Directory Setuid and Setgid](https://www.gnu.org/software/coreutils/manual/html_node/Directory-Setuid-and-Setgid.html)
- [POSIX.1-2017: Sticky bit on directories](https://pubs.opengroup.org/onlinepubs/9699919799/)
- [Related skill](slurm-shared-storage-artifact-relocation.md) for moving large artifact trees into such a directory.