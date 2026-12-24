# Shared-Storage Cleanup Candidate Triage — Notes

Privacy-safe evidence from the 2026-12-03 analysis.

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

## Limits

- The original triage did not exercise deletion. The later owner-approved pass did.
- Access-time evidence depends on the mount options. A `noatime` mount does not update atime.
- A process check shows only the current instant. A binary can be live between releases without an open file.
- A process can start after the path check. Rerun the check immediately before each destructive step when timing allows.
- The observing user can read the atime but cannot prove why another identity read the file. Treat recent access as a keep signal, not as a full consumer inventory.
