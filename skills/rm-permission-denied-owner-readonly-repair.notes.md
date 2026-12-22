# Notes: rm-permission-denied-owner-readonly-repair

Session evidence, generalized. No internal paths, hostnames, project names, or account identifiers.

## Source operation

- Multi-terabyte cleanup of a personal scratch root on a parallel shared filesystem.
- First tier: 38,393 compiler-driver temp files (about 36 GB), 119 scratch directories (about 2.5 GB), and 88 read-only shared-object cache files (about 0.8 GB). About 39 GB freed.
- Second tier: archive-copy of three run trees, about 2.3 TB and 302,000 entries, to a group-shared area, then source deletion with a keep-filter that retained the newest run generation.

## Evidence for the failure modes

- `rm -rf` reported `Permission denied` on owner-owned entries. Observed modes: file `r--r--r--`, parent directory `dr-xr-xr-x`. Sources: container test fixtures with pinned read-only modes, and model-hub cache blobs and directories set read-only.
- The first pass chained three deletions with `&&`. The middle failure stopped the chain, and the final deletion never ran until re-issued separately.
- A final unfiltered shell glob removed three scratch directories younger than one day, after an age-filtered pass had kept them. This was not recoverable. The archive copy was not affected.

## Verification evidence

- Dual-side inventory after the archive copy: identical directory count, file count, symlink count, and byte sum for each tree, matching the transfer statistics.
- After mode repair and deletion: only the keep-filter matches remained, confirmed by a directory listing.
- A process-name scan confirmed no compiler or related process was running before the deletion started.

## Shell-cleanup amendment evidence (v1.1.0)

- Source operation: a build workspace of tens of gigabytes inside a shared artifact store, owned by the requesting user, with tens of thousands of private-mode files (owner-only files and directories, group-writable directories).
- First delete attempt failed on read-only files (`r--r--r--`) and read-only directories (`dr-xr-xr-x`), all owned by the requesting user; no foreign-owned entries existed in the tree (verified with `find TREE ! -user <user>`).
- After `chmod -R u+rwX` and a second `rm -rf`, every entry was gone. Only the empty top-level shell remained, in a restrictive private mode with the setgid bit.
- `rmdir` on the shell failed for the requesting user because the parent store directory is owned by the store's service account. The store owner ran the `rmdir`; a parent listing confirmed the shell was gone.

## Re-created leftover evidence (v1.2.0)

- Source operation: cleanup of old entries in a personal temp root on a parallel shared filesystem, with explicit cache and backup targets.
- The first bulk deletion returned nonzero after 125 top-level targets failed on owner-owned read-only directories (`dr-xr-xr-x`). A targeted owner-write repair on directories and one retry removed all 125 targets with exit code 0.
- During and after cleanup, a lock file and a compile cache directory appeared again with modification times newer than the cleanup start. They belonged to active processes. They were left in place and reported as skipped; they were not treated as failed deletions or deleted in another loop.
- Final verification found no remaining explicit targets and only those two recreated active paths. The live owner data remained intact.
