# Notes: Publish Anchor Files Fully Configured

Supporting evidence for [publish-anchor-files-fully-configured.md](publish-anchor-files-fully-configured.md).
These notes supply provenance and measurements. They do not define the rule.

## Provenance

- Session date: 2026-11-02.
- Source: a control-plane repository. Product names, internal paths, host names, issue and pull-request
  identifiers are withheld.
- Verification level: `verified-local`. The repair and its regression test were executed on the
  development host. The original race was observed only in a hosted CI runner.

## Observed failure

A concurrency test that starts the component many times against a fresh state directory failed in a
hosted CI job with:

```text
FAILED <concurrency test> - PermissionError: the visible publication lock changed during acquisition
pytest failed with exit code 1.
```

The job log contained no `FAILED` line in the trimmed failed-log view; only the full job log showed it.

## Call path

```text
test entry point                       -> ensure()
startup module: startup anchor         -> _startup_lock(...)
startup module: acquisition check      -> _require_locked_lock(...)
publication module: raise site         -> raise PermissionError(...)
```

The startup module imports only the inspection, publication, and validation helpers from the
publication module. It does not call the publication module's own acquire functions. An instrumented
run of the failing test recorded 0 calls to those acquire functions.

## Defect ordering

```text
old:
  fd = os.open(final, O_RDWR|O_CREAT|O_EXCL|O_CLOEXEC|O_NOFOLLOW, 0o600)
  os.fchown(fd, uid, gid)
  os.fchmod(fd, 0o600)
  os.fsync(fd)
  os.fsync(dir)          # name visible and partially configured before this point
```

The reader compares nine fields between `os.fstat(fd)` and `os.stat(name, dir_fd=..., follow_symlinks=False)`:

```text
st_dev, st_ino, st_mode, st_uid, st_gid, st_nlink, st_size, st_mtime_ns, st_ctime_ns
```

The identity tuple includes `st_ctime_ns`. A permission or ownership change that lands between the
reader's two calls updates `st_ctime_ns` on the inode, so both calls observe the same inode but
different tuples. That raises the observed message.

The message distinguishes the paths. A stale recorded plan state raises a different error, roughly
"the lock changed after the plan". The presence of the "visible ... changed during acquisition"
message is itself evidence that the reader's two current observations disagreed.

## Repair

```text
new:
  tmp = ".anchor-<random>.tmp"
  fd = os.open(tmp, O_RDWR|O_CREAT|O_EXCL|O_CLOEXEC|O_NOFOLLOW, 0o600)
  os.fchown(fd, uid, gid)
  os.fchmod(fd, 0o600)
  os.fsync(fd)
  rename_noreplace(dir, tmp, final)    # EEXIST -> FileExistsError
  os.fsync(dir)
  return fd                            # still refers to the published inode
```

The cleanup path closes the descriptor and unlinks the temporary on any exception. The two other
create sites in the same module had the same shape, used the same helper, and kept their own
fallbacks: the publication path converts the loss into its existing permission error, and the
reconciliation path opens the published entry.

## Measurements

| Check | Result |
| --- | --- |
| Single test in parallel on the development host, probe installed | 0 failures in 144 runs; probe logged no differing fields |
| Interleaved attempts on a local block filesystem, independent reviewer | 1 mismatch in 400 attempts |
| Same interleaved attempts on the shared network mount | 0 mismatches in 200 attempts |
| Descriptor and temporary-file leak probe across 50 lost create races | file-descriptor delta 0; no leftover temporary entries |
| New invariant test on the pre-fix revision | fails at the assertion that the final name is absent |
| New invariant test on the fixed revision | passes |
| Affected suites on the fixed revision | 204 passed, 14 skipped (environment-gated) |
| Lint and format checks on the changed files | pass |

The development host does not update `st_ctime_ns` on a permission change, so the race is not
observable there. The block-filesystem result confirms the mechanism; the hosted CI traceback is the
evidence that the race occurred in practice.

## Review correction

The first revision repaired the publication module's own acquire functions and added no test. An
independent review returned NO-GO with three findings:

1. The failing test never calls the repaired functions (0 calls).
2. The repair was therefore correct in shape but aimed at the wrong site.
3. No regression test guarded the invariant.

The second revision moved the repair to the startup create site, kept the shared helper, added the
invariant test, and returned GO.

## Cross-host metadata caution

Two hosts can report different metadata for the same logical operation. A zero local failure rate is
a property of the local filesystem and kernel, not of the code. Use the ordering argument and the
traceback, not the local pass rate, to decide whether a defect exists.

## Required group loss on replacement

Added 2026-12-23 from a private shared service deployment. Identifiers are
withheld.

A service-owned desired-state record had mode `0600`, the service account as
owner, and the configured administrator group. An operator script updated the
record with a temporary file, `chmod 0600`, and `os.replace`. The replacement
JSON parsed, and its owner and mode matched the record contract. Its `st_gid`
was the writer account's primary group, not the administrator group. The
service secure-state predicate required the service owner, exact mode `0600`,
and the exact administrator group. It skipped the record silently:

- the record status file stopped updating;
- the pool disappeared from the supervisor's pool list;
- the published model status reported an unknown state with zero live
  replicas, while the engine on its allocation continued to run;
- sibling records in the same directory kept the administrator group.

The cause was inode replacement. `os.replace` creates a new directory entry for
the temporary inode; it does not inherit the target file's group. The parent
directory did not have a setgid bit, so the temporary file kept the writer's
primary group.

Diagnosis and repair:

1. Compare `stat -c '%a %u %g'` of the replacement file with sibling records and
   with the required owner, mode, and group.
2. Run the reader's secure-state predicate against the directory. A failed
   predicate can exclude the record without a parse error.
3. Set the required group on the temporary file before the rename, or apply
   `os.chown(path, -1, required_gid)` to the replacement, then verify the mode
   and group.
4. Let the next service reconcile pass read the repaired record. Confirm that
   the record re-enters the status map and that the published status includes
   the pool. No service restart was needed.
5. Do not treat a successful JSON parse as proof that the service accepts the
   record.

Generalized evidence: the observed metadata difference was exactly the group
field between the replacement and its siblings; changing only that group made
the service accept the record on its next pass.

## Restrictive final mode after write

Added 2026-12-30 from a private shared utility repository. Identifiers are
withheld.

An atomic secure-write helper created a temporary file, applied the requested
final permissions with `fchmod`, closed the descriptor, and then reopened the
temporary file to write the content. With a writable final mode such as `0644`
or `0600`, the flow succeeded. With `0400`, the reopen for writing failed with
`PermissionError` because the final mode had already removed write permission.
The repair moves the permission change after the write handle closes. Setting
the mode by path at that point could apply it to a replacement at the same
temporary name. The separate scoped mode change therefore reopens the entry
through the bound parent directory and verifies its recorded identity and
single link before `fchmod`.

Repair:

1. Create temporary files with private `0600` permissions only. Remove the
   early permission parameter from temporary-file creation.
2. Write the content, flush, sync, and close the handle while the temporary
   file stays writable.
3. Apply the final mode in a separate scope operation after the write closes.
   Validate the mode range, close any remaining scope handles, reopen the
   entry through the bound parent directory without following symbolic links,
   verify the recorded device, inode, type, owner, and one link, then call
   `fchmod` on that descriptor. Refuse a replacement, symbolic link, or
   multiply linked path without changing its mode.
4. Publish the configured temporary file with the atomic rename.

Regression coverage:

| Check | Result |
| --- | --- |
| Secure write with `0400` final mode | Published content matches; mode is `0400` |
| Scoped mode change after writing | Mode is applied and survives publication |
| Mode change on a replaced path | Raises an identity error; the foreign file keeps its original mode and content |
| Focused I/O tests on the fixed revision | 736 passed |
| Documentation maintenance test | Passes |
| Lint, format, and type checks on changed files | Pass |

Generalized evidence: the permission stage must follow the content write, and
a path-based mode change must verify that the path still names the recorded
single-link regular file before it calls `fchmod`. Temporary names stay private
and writable at `0600` until the content is complete, so a restrictive final
mode cannot prevent the write and a permissive final mode cannot expose partial
content.
