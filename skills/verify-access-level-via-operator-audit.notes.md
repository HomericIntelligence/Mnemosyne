# Notes: Verify Another User's Access Level via the Operator Audit Journal

Supporting evidence for `verify-access-level-via-operator-audit.md`. Account
names, host names, operating-system identifiers, key identifiers, paths, and
release identifiers are generalized on purpose.

## Verified session evidence

### Context and boundary

- A live production deployment held one access-level change for a target
  operating-system account. A request asked for proof that the target account
  could use its own credential for read-only administrator operations.
- The verification boundary prohibited access-level changes and credential
  disclosure.
- The target credential store was owned by the target account with mode `0700`
  on the directory and `0600` on the credential file. The verifier account
  could not read it.
- The operator service binds a personal credential to the calling
  operating-system user. A read from the verifier account therefore could not
  prove the target account's credential.

### Evidence collected

- The target account's credential store was not read. Attempts to use another
  operating-system identity were refused.
- A direct database route from the verifier node was unavailable. A stored
  access-level row alone would show policy state, not successful
  authentication.
- Read-only commands from the verifier account confirmed the deployment read
  surface and the live key metadata. They did not count as proof for the target
  account.
- The operator audit journal for the old live release contained matching
  completed entries for the target account:
  - `authority=single`
  - peer identity matched the target account
  - `phase=completed`
  - `ok=true`
  - `error_code=null`
  - a status read action after a completed context handshake
- After the deployment moved to a newer release, the active operator journal
  contained the same target account with completed status reads and a read-only
  key-list command, again with `authority=single`, `ok=true`, and
  `error_code=null`.
- The audit entries recorded the source and release identity. The old and new
  release evidence showed the same account level before and after the upgrade.
- A read-only key-list result showed the target account's live key row. No key
  value was printed.
- The verification ended with a non-secret evidence summary and no access-level
  changes.

### Decision value added

- A completed context handshake does not prove the read action. Require the
  action completion entry.
- The `authority` field distinguishes the single-credential path from the old
  two-credential path.
- When a deployment changes release after a level change, bind the evidence to
  the release identity and verify the current live release.
- A stored database value, your own admin credential, or a key metadata row
  cannot replace the target account's completed authenticated action.

## Failed paths observed

1. Reading the target credential store failed with permission denied because of
   owner-only modes.
2. Changing the operating-system identity failed because the verifier had no
   such authority.
3. A direct database connection failed because the service-local route was not
   available from the verifier node.
4. A read with the verifier's own admin credential succeeded, but its actor was
   the verifier and did not prove the target result.
5. Evidence from the old release alone did not prove behavior on the current
   live release.

## Privacy screening applied

- Removed account names, host names, and operating-system identifiers.
- Removed key identifiers, credential values, and token material.
- Removed internal directory paths, deployment identifiers, release versions,
  and commit identifiers.
- Removed organization and product names.
- Kept only the generalized decision rule and privacy-safe evidence shape.
