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

# Stop a search when it is slow, and read the finished output later
grep -rn <pattern> <repository> > <output-file> 2>&1 &
```

## Limits

- The delete path was not exercised. The skill records triage evidence, not deletion evidence.
- Access-time evidence depends on the mount options. A `noatime` mount does not update atime.
- A process check shows only the current instant. A binary can be live between releases without an open file.
- The observing user can read the atime but cannot prove why another identity read the file. Treat recent access as a keep signal, not as a full consumer inventory.