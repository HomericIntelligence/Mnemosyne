# Credential Store Canonical Reader Rule — Notes

Privacy-safe evidence for `credential-store-canonical-reader-rule.md`. Account
names, hosts, and identifiers are generalized on purpose.

## Case evidence (2026-12-09, ordinary-user enrollment path)

### The misclassified failure

- An ordinary account whose only credential store was a retired legacy file
  was reported "existing credentials: yes" by the enrollment script.
- The actual client reads only the canonical credentials file, so it sent no
  HTTP request at all. The failure surfaced as an identity/lane issue — not
  as the real store state.
- Correction is canonical-only reads: the enrollment script, the public
  client command, the setup scripts, the batch helper, and the validation
  module all read only the canonical file. The migration tool — which moves a
  legacy store into the canonical file — remains the sole reader of the
  retired legacy file.

### The rebase replay trap

- After a rebase, the conflict resolution kept the legacy read while the
  migration commit removed the `CRED_V2` variable. The saved-key query path
  crashed at runtime instead of reporting the state of the canonical file.
- The fix rewrote the query to canonical-only; the full flow was re-verified
  (syntax, unit tests, read path) rather than trusting a single edited hunk.
- The rebased test that asserted the retired `yes` vocabulary also failed and
  was updated to the current vocabulary.

## Decision points and their evidence

- Scope: only readers that touch the canonical file are in scope. The
  migration tool is out of scope (it must keep reading the legacy file); so
  are the client's migration-hint strings and the docs migration note — they
  describe the tool, not a read.
- Config: the canonical path is the one the client already reads; explicit
  `--credentials-file` resolution is unchanged; the fail-closed path (absent
  or unreadable canonical file) must report no saved key.
- Tests: a legacy-only store must not report "existing credentials"; an
  absent/unreadable canonical file must fail closed; both-files-exist selects
  the canonical file.

## Limits

- The reader rule is canonical-only for the store; the migration tool's own
  contract (idempotence, in-place move, never prints keys) is unchanged.
- The notes carry no account names, hosts, keys, or identifiers.
