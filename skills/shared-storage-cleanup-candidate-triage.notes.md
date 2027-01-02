# Shared-Storage Cleanup Candidate Triage — Notes

Privacy-safe evidence from the cleanup analyses.

## Case evidence

- The root held three deployment lanes. The user excluded one benchmark tree, one development lane, and one notes directory from removal.
- The production client directory held the current version, the previous current version, and three older versions.
- The operator guide said the installer prunes that directory. It keeps the new current version, the previous current version, and the 3 newest other versions by directory modification time.
- The set on disk matched the rule exactly. A manual delete would have removed rollback targets.
- A release changed the current pointer during the analysis. The install also pruned one older version that an earlier listing still showed. The earlier listing became stale.
- Two top-level toolchain trees had no repository references:
  - one held a package-manager binary, read the previous day;
  - one held an interpreter, read less than two hours before the check.
- The installer required both paths as explicit command-line arguments. The installer did not read one of these locations by itself. Recent access was the decisive evidence.
- The root and the version parent directories were group read-only for the analyzing user. A service principal owned them. Removal required that owner.
- The empty directories were zero bytes. Their removal also needed write permission on the parent.

## Probe commands

```bash
# Access evidence (relatime mount)
stat -c '%n atime=%x mtime=%y' <candidate>

# Parent permission and owner
ls -ld <parent>

# Every symbolic link in the root, to find live pointers
find <root> -maxdepth 4 -type l -printf '%p -> %l\n'

# Open files of running processes, when the host permits it
lsof +D <candidate>

# Process executable, current directory, and open path targets
for p in /proc/[0-9]*; do
  for f in exe cwd; do
    target=$(readlink "$p/$f" 2>/dev/null) &&
      printf '%s\t%s\t%s\n' "${p#/proc/}" "$f" "$target"
  done
  for fd in "$p"/fd/*; do
    target=$(readlink "$fd" 2>/dev/null) &&
      printf '%s\t%s\t%s\n' "${p#/proc/}" "$fd" "$target"
  done
done | grep -F '<candidate-root>'

# Stop a search when it is slow, and read the finished output later
grep -rn <pattern> <repository> > <output-file> 2>&1 &
```

## Verified deletion pass (v1.1.0)

- Source operation: a home-directory cleanup on shared storage. The owner selected categories from a size-and-path inventory; unapproved categories stayed in place.
- A running-process path check found a live background helper whose executable was inside a cache subtree. That subtree was kept, while the owner-approved sibling caches were removed.
- The process `exe` path identified the active executable. Repository references and ordinary file-read checks had not identified it as a live consumer.
- The deletion path was exercised for the approved categories. Final verification showed that the active cache subtree and every unapproved candidate remained.
- A cleanup report recorded the selected paths, commands, errors, and retained items.

## Scheduler, local-edits, and quota evidence pass (v1.2.0)

- Source operation: an owner-approved deletion of old model build directories, run outputs, logs, and temporary build trees under a quota-limited shared home directory.
- The check host was a login node. A process scan of the login node showed no match. Running scheduler jobs existed on other nodes, so the pass read each live job's work directory and submit command. No job named a candidate path. Candidate directories also had no recent modification time.
- Two temporary version-control checkouts held uncommitted modifications. The pass saved each diff and the modified file to a backup directory outside the candidate paths before deletion, then confirmed that the backup existed.
- The deletion ran as one background command with a log line at the start and end of each target. It completed without error. Each target was confirmed absent afterwards.
- The quota decrease after the pass was larger than the size of the deleted set. Other cleanup processes were active on the same storage and freed other data at the same time. The report named the concurrent space change and did not assign the full decrease to this pass.
- Size measurement of large shared trees was slow. The pass used long timeouts and background commands for these measurements.

Probe commands:

```bash
# Live scheduler jobs and their work directories
squeue -u <user> -o '%i %Z %j'
scontrol show job <id> | grep -E '^   (WorkDir|Command)='

# Local edits in a candidate checkout, saved outside the delete target
git -C <candidate> status --porcelain
git -C <candidate> diff > <backup>/checkout.diff

# Per-target deletion record
rm -rf -- <exact-path> && echo "done <path> $(date -u +%FT%TZ)"
```

## Limits

- The original triage did not exercise deletion. The later owner-approved passes did.
- Access-time evidence depends on the mount options. A `noatime` mount does not update atime.
- A process check shows only the current instant. A binary can be live between releases without an open file.
- A process can start after the path check. Rerun the check immediately before each destructive step when timing allows.
- Scheduler job metadata shows the current work directory and submit command. A job can still reach a candidate path through a script, mount, or child process. Treat the check as one evidence source, not a full consumer inventory.
- A job that starts after the scheduler check can still use a path. Rerun the check immediately before deletion when timing allows.
- The observing user can read the atime but cannot prove why another identity read the file. Treat recent access as a keep signal, not as a full consumer inventory.

## Write-failure diagnosis and recovery-copy pass (v1.3.0)

- Source operation: writes to a quota-limited home tree failed while the mount reported ample free space. The client had no command that reads the directory limit.
- Logged errors named lock files and status files. Later small writes to the same trees succeeded.
- A retained image build workspace was the largest single item. Its final image was shorter than the size in its superblock. The owning job had failed during the copy, with no space error in its log.
- The workspace was first reported as probably left over, from the date of its top directory. Newer files showed that an active effort had used it that day. The logs and small records were saved before removal.
- Old database copies were opened read-only and immutable. A few row identifiers existed only in the copies. Some of those rows were on damaged pages and could not be exported.
- Another actor removed some approved directories before the pass reached them. The report said that they were already absent.
- The size scan reached its time limit on one tree. Per-tree output files kept the results of the other trees.

```bash
# Declared size and real size of a SquashFS image
python3 -I -c 'import os,struct,sys; p=sys.argv[1]; h=open(p,"rb").read(48); print(struct.unpack_from("<Q",h,40)[0], os.path.getsize(p))' <image>

# Newest file time in a candidate
find <candidate> -type f -printf '%TY-%Tm-%Td %TH:%TM %p\n' | sort | tail -3
```

## Scope-boundary and file-count quota pass (v1.4.0)

- Source operation: an owner-approved cleanup of several large build, run, and temporary trees across two shared home directories.
- The owner named several trees and asked to remove all data related to one component. A bounded name scan found related paths in hidden, temporary, project, and service trees outside the component's main directory. The pass listed the extra paths and got scope confirmation before deletion.
- One candidate directory contained a symbolic link to a large tree outside the candidate. Deleting the candidate removed the link only. The target stayed, and the report named it as retained without counting its bytes as reclaimed.
- Both hosts passed a process-path check before deletion. The parent directories were writable by the executing identity. Every approved target was removed with an explicit path, and the verification found no remaining target.
- One filesystem reported both a byte quota and a file count. The report recorded both before and after. Both byte use and file count decreased.
