# Notes: shared-fs-group-directory-provisioning

Supporting evidence for the main skill. Generalized; product, environment, and account names removed.

## Session evidence (2026-10-21)

Trigger: provision a shared team directory for model artifacts on a multi-petabyte
shared cluster share.

Commands and observations (names generalized):

- `id -nG` showed the current user already in the team group.
- `getent group TEAM_GROUP` showed the team group record with member list.
- `mkdir -p PATH && chgrp TEAM_GROUP PATH && chmod 2775 PATH` succeeded.
- `ls -ld PATH` reported `drwxrwsr-x` owned by the team group.
- Capacity question: `df -h` on the mount reported a multi-PB total with a few
  hundred TB available. `quota -s` printed nothing and `repquota` was not
  installed. `stat -f PATH` reported the mount type as a FUSE/virtiofs share.
  Conclusion: the directory has no separate capacity; a per-tree limit requires
  storage-side enforcement.

## Session evidence (planning, 2026-11)

Trigger: an owner decision required a derived per-user source root below the
administrative root, so several users stage inputs in one parent that also holds
private service records.

- The parent already held private record directories with mode `0700` owned by
  the service account. The mode check for the parent demanded `0700` and owner
  equality, so every user-written parent would fail the same check.
- An established pattern in the same product used mode `3733` for
  many-writer parents that one service account reads.
- The declared path manifest needed a user-name token. The candidate token had
  to exclude the private record prefix and the dot-prefixed temporary names,
  because the matcher refuses two patterns that match one path.
- The entry mode below the shared parent was chosen as `2750` (setgid, group
  execute) so the service group reads the entry and other users get no
  traversal.
- Status: plan only. No implementation or test run produced the permissions
  evidence for this branch.

## Reusable checks

```bash
df -h PATH      # human-readable total/used/available for the mount
stat -f PATH    # filesystem type, total/free blocks, inode counts
ls -ld PATH     # mode, owner, group of the directory
stat -c '%a %U %G %n' PATH  # exact octal mode for a mode check
```

## Boundaries

- POSIX quota tools are meaningful only on filesystems that track quotas. A
  FUSE-backed share may not implement them. Absence of output is not proof that
  a storage-side policy does not exist.
- Setgid covers group inheritance only. Mode inheritance follows each writer's
  umask.
- The sticky bit stops deletion and rename by other users. It does not stop
  reading. Directory read permission controls name visibility.
- The many-user parent evidence is from planning against an existing mode check
  and manifest validator. Confirm the modes on the target filesystem before you
  rely on them.

## Repair-executor amendment evidence (v1.2.0)

- Source operation: a multi-terabyte shared model and image store whose service-owned
  entries had drifted from the declared mode. Thousands of directories and hundreds of
  files were not world-readable, and a few were not traversable.
- A group member (a member of the store's group, but not the entry owner) ran `chmod`
  on a foreign-owned entry and received `Operation not permitted`. No passwordless
  administrator access existed on the store host.
- The owning service account executed the repair on a cluster node where it can run
  commands: `chmod` on the store top, then `find`-scoped repairs (directories to the
  declared setgid mode, files with an add-read repair), setgid bits preserved.
- Verification: `find` over both trees counted zero service-owned entries without the
  intended access after the repair; `ls -ld` confirmed the tops. User-owned scratch
  entries in the same trees were deliberately left private.

## Exact-mode seal amendment evidence (v1.4.0)

- Source operation: a shared artifact publication store sealed its image directory
  at mode `0555`. During publication the script opened the directory to active
  mode `2755` with setgid, then restored the sealed mode.
- Observation: `chmod 0555` alone left the setgid bit set on the platform that
  ran the publication tests. The directory read back with `stat -c '%a'` as
  `2555`, not `555`, so the exact-mode seal check refused publication even when
  every other step succeeded.
- Repair: the restore path runs `chmod g-s` on the directory before `chmod 0555`,
  and then verifies the exact octal mode `555`. The publication tests passed
  after the explicit clear.
- Limit: the exact mode behavior can vary by platform, kernel, or filesystem.
  Do not assume a numeric `chmod` clears a special bit that an active mode set.
  Verify `stat -c '%a'` on the target system before you rely on the restore.

## Shell-vs-Python exact-mode restore evidence (v1.4.1)

- Source operation: the same sealed-store publication path, with the restore
  implemented in both shell and Python. The shell restore opened the directory
  with `chmod 2755` and restored with `chmod 0555`; the Python restore used
  `os.chmod(path, 0o0555)`.
- Recorded observation: on the target platform, the shell numeric mode kept the
  setgid bit, so `stat -c '%a'` read `2555` even after `chmod 0555`. The Python
  call read back exactly `555` and needed no separate `g-s` step. Both restores
  needed the `stat -c '%a'` read-back to confirm the exact mode.
- Limit: `stat -c '%a'` semantics should be re-confirmed on every new target
  filesystem or platform. Do not assume a numeric `chmod` clears a special bit
  on any platform; verify on the target system.
