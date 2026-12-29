# Notes: Local Revocation Durable Across Refresh

Privacy-safe supporting evidence for
[local-revocation-durable-across-refresh](local-revocation-durable-across-refresh.md).

## Source shape

- Independent read-only implementation review of one commit against its base
  commit in a credential and auth repository.
- The commit extended a versioned offline key-cache snapshot with a durable set
  of locally revoked key IDs and wired the set into load, refresh, publish,
  recovery, and validation paths.
- The review inspected the parser, the state-install function, each writer path,
  the primary validation entry, the migration predicates, and the behavior tests.

## Verified design details

- Snapshot state carries the local revocation set as an immutable set. An absent
  optional field in an old snapshot parses as an empty set.
- The database partition parser changed from exact-set equality to a bounded
  range: the four required fields must be present, and only one optional fifth
  field is allowed.
- The optional list is checked for string type, key-ID pattern, and uniqueness.
  A failure raises one bounded error that does not contain secret text.
- The single state-install function filters revoked IDs out of the installed row
  map. The primary validation entry denies the ID before entry lookup.
- Every writer path was checked to carry the set forward: both refresh publish
  paths, offline publish, recovery republish, legacy-to-v3 upgrade, and local
  revoke.
- The authoritative tombstone path was checked: after a local revocation,
  publishing a snapshot without the row places the ID in tombstones.

## Verification evidence

- The listed cache, admin revocation, admission, publication, expiration, and
  provenance test files passed in the reviewed worktree (388 passed) with an
  explicit POSIX temporary base directory.
- The named candidate tests that the review brief predicted would fail as
  pre-existing passed at the base commit in a detached throwaway worktree under
  the same explicit temporary base directory (8 CAS and 2 provenance nodes
  passed).
- Database-marker regression tests were pending hosted execution because the
  container runtime was unavailable on the review host.

## Limits

- The review did not execute mutation variants of the rejected alternatives.
  The failure causes in the main file are reasoned from the code paths and the
  behavior tests.
- No hosted CI result was observed in the review session (verified-local).
