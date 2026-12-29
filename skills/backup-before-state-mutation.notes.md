# Notes: backup-before-state-mutation

Privacy-safe supporting evidence. Hostnames, paths, account names, product
names, and internal identifiers are intentionally generalized.

## Origin

Mid-operation, while an agent was preparing a credential revocation against a
shared production database, the owning user interjected: "don't make any
changes to the database without backing it up first." The rule was adopted on
the spot as a standing gate and a procedure had to be engineered immediately —
the mutation could not proceed without it.

## Environment facts that shaped the procedure

- Datastore volume ~0.4 TB; table-size inspection showed the top tables were
  append-only telemetry (one table alone ~150 GB). The mutable domain —
  accounts, credentials/entitlements, registry, desired-state — was ~70 tables
  each small enough to dump in seconds.
- The platform's native dump client was not installed on the access nodes and
  installing system packages was out of scope; the application's own client
  library exposed `COPY <table> TO STDOUT (FORMAT csv, HEADER)`, which is
  restore-friendly per-table and needs no new dependencies.
- Access nodes could reach the datastore only through a network shim; all
  backup traffic flowed through the same route as the application.

## Procedure used (generalized)

1. Enumerate tables below a size threshold (e.g. 64 MiB total relation size)
   in the mutable schema; record tables above the threshold as `excluded_by_size`.
2. For each included table: `COPY` to per-table gzip CSV via the application
   client library (binary-mode writer — a text-mode writer crashed the first
   run on a type mismatch; see Failed Attempts in the main skill).
3. Per-table live `count(*)` recorded; snapshot directory mode 0700; each dump
   file 0600.
4. Manifest (JSON): created timestamp, purpose, size threshold, per-table
   `{rows, file}`, excluded table list.
5. Restore README in the snapshot directory: one `psql \copy <table> FROM
   '<file>' WITH (FORMAT csv, HEADER true)` skeleton per table.
6. Verification before mutating: `gzip -t` on spot files, CSV row counts vs
   live counts (parity confirmed for the two most sensitive tables), then the
   mutation (an audited single-row revocation) proceeded. The snapshot was not
   needed for a revert that day, but the same gate now precedes every
   mutation.

## Numbers (representative)

- 71 tables dumped, 23 excluded by the size threshold (all telemetry history).
- Most sensitive tables: entitlements ~85 rows, accounts ~36 rows — total dump
  wall time under a minute.
- First snapshot attempt failed partway (writer mode bug); the whole attempt
  directory was removed and the snapshot rerun from scratch rather than
  resumed into the same directory.

## Design notes

- Coupling record: the operations log entry for each mutation names the
  snapshot timestamp; the manifest names the intended mutation. Either side is
  discoverable from the other.
- Exclusions are explicit, not silent: "we did not back up telemetry" is a
  recorded decision, not an accident, and it is safe only because telemetry is
  never in a credential/configuration mutation path. Any mutation whose effect
  surface touches history tables would void that justification.
- Restore executability is tested cheaply (format + counts), not by actually
  restoring into production; a fuller restore drill belongs in scheduled
  maintenance, not in the pre-mutation gate.

## Added evidence: claimed copy did not cover the originals

A space-cleanup request listed several large directories for deletion and said
one set of agent session logs was "already in the shared archive". The archive
held a per-machine tree organised by year, month and day, and a second
directory of hash-named trace files. Checks that were run, in order:

- A search for one original filename in the archive found no match.
- Sampling 20 originals by filename found 0 matches.
- Listing the archive's date folders showed months 03-06; the originals were
  from months 08-09, so the archive did not cover them.
- A content search for session identifiers across the hash-named directory
  (about 97 GB) timed out, so it was neither a positive nor a negative result.

Outcome: all rebuildable items (image build output, dataset cache, old release
and proof directories, a merged worktree, old job folders) were deleted; the
unconfirmed originals (about 8 GB) were kept and the user was asked for the
real copy location. The home directory fell from about 230 GB to 68 GB.
The large delete ran as a background job with a log file and an end marker.

## Duplicate cache copy evidence

A space cleanup found one canonical dataset cache and several per-run copies under a temporary root. The copies had the same data file size and the same index digest. Each copy had a different inode and a link count of 1. No process used the copies as a current directory, open file, or memory map. No scheduler job referenced them. No file in the copies had changed in the previous two hours. Five copies were deleted. The canonical cache remained. One large duplicate from an earlier report was already gone when checked. Recheck each target before deletion.

The first age gate used `find -mtime +1`, but its log said "modified within 24 hours". Entries that were 43 to 47 hours old were skipped because `-mtime +1` means older than 48 hours. The gate changed to `-mtime +0` for more than 24 hours. A later pass removed the remaining verified copies.

Limit: this evidence covers rebuildable cache copies. Do not use it to delete the only copy of unique data. Verify the canonical copy before deletion, and keep any active or recent copy.

## Canonical store migration with a lagging pin

A shared artifact store for a serving platform was moving to a new root. The
deployment store configuration named the new root as the canonical model store.
Consumer manifests for the existing artifacts still pinned the legacy root for
compatibility, so both roots were active.

- The new copy and the legacy copy had equal manifest identity: the same
  upstream source repository and revision, the same content identifier, the
  same file count (92), and the same total size.
- The new copy had no current consumer bindings. The legacy copy had earlier
  bindings and was the live pin.
- The initial analysis called the new copy redundant because the legacy copy
  was still present and byte-identical. The user corrected that conclusion: the
  new root is the intended main store, so the consumer pin is the stale part.
- The correct next step was a tracked consumer-pin change. Neither copy was
  deleted. Removal of the legacy copy belongs to a later change after the pin
  moves and verification passes.

A third artifact at a consumer-pinned path contained a small placeholder
payload and a synthetic manifest. Size-based triage would call it junk. The
shipped consumer manifest pinned the path, so the artifact was kept and the
content gap was reported.

Limit: one store tree was not readable by the agent identity (permission
denied), so no delete decision used an unverified comparison. A duplicate
verification needs read access to both copies.

## Service-private configuration reference missed by a readable scan

A shared artifact store on a large shared filesystem held serving images and
model trees. A cleanup moved three image files that a scan declared
unreferenced into a second store root, and deleted one verified duplicate.

The scan searched the repository configuration, the deployed configuration
files, the public projection, and operational scripts for each artifact name.
It found no reference to one moved image.

After the move, the owner re-created that image name in the source store as a
symbolic link to a kept, byte-identical image. The live consumer was a serving
component whose configuration record was readable only by the service account
in a private deployment state directory. That record was not part of any scan
surface. Restart and rollback of the serving component need the name at the
old path.

The next cleanup run stopped on the re-created name because the file existed
in both stores and the script treated that state as a conflict. This stop was
the correct safety behavior. The owner confirmed that production needs the
name and that it must not move. The script changed to report the link target,
warn when the name is missing, and leave the name out of every move and
reference-scan check.

The moved file stayed in the destination store as a redundant copy. The
owner kept the re-created link as the compatibility name.

Limit: a scan of readable trees cannot prove that a name is unused when the
consumer reads a service-private record. Ask the owner or an authorized
service-account check before a move when the consumer surface includes
private records. An owner statement or a re-created reference is
authoritative.

## Rollback journal records a failed backup as a creation

A private incremental file-synchronization path prepared rollback entries before
it copied existing destination files. One sentinel meant "the operation created
this path; recovery can remove it." The implementation wrote that sentinel before
it checked the pre-mutation inventory and before it attempted the backup.

A fault-injection probe made the backup of an existing file fail. Error recovery
read the sentinel and removed the original file even though the mutation had not
changed it. The probe supplied the failure evidence; a successful merge test did
not exercise this branch.

The fix reads absence or presence from the pre-mutation destination inventory. It
uses the create sentinel only for an absent path. For an existing path, it adds
the restore entry only after the backup copy succeeds. A failed backup therefore
leaves no recovery entry for that path.

The regression repeats the injected backup failure and asserts that the original
content remains. The focused test and an independent source re-review passed after
the fix. No live-host execution is claimed.

Scope: this evidence covers local per-file backup and rollback. It does not prove
that a multi-file mutation is atomic or that a remote store is durable.
