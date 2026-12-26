---
name: verify-access-level-via-operator-audit
license: BSD-3-Clause
description: "Verify that another operating-system account can use its own personal credential at a changed access level, without reading the credential store or impersonating the account. Use when: (1) an administrator changed one account's access level and you must prove an authenticated read works with that account's own credential, (2) the service binds a personal key to the calling operating-system user, (3) the target credential store is owner-only, (4) a read-only check must not change credentials or access levels, or (5) the live deployment changed release after the access-level change."
category: testing
date: 2026-12-26
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [verification, access-level, personal-credential, operator-audit, read-only, os-bound-identity, release-bound-evidence]
---

# Verify Another User's Access Level via the Operator Audit Journal

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-26 |
| **Objective** | Prove that a named operating-system account can use its own personal credential at a changed access level, with read-only evidence and no credential disclosure. |
| **Outcome** | Operational. The operator audit journal proved successful single-credential reads by the target account before and after a release upgrade. No access level changed during verification. |

A stored access-level row is not proof that the target account can authenticate.
The service accepts the credential only when the credential owner matches the
calling operating-system user. An owner-only credential store prevents another
account from reading it. The authoritative proof is a completed read operation
in the operator audit journal for that target account and live release.

## When to Use

- An administrator changed one account's access level, and you must verify that
  the account can use its own credential for a read that requires that level.
- The service binds a personal key to the calling operating-system user, so the
  verifying account cannot use the target key from its own session.
- The target credential store is owned by the target account with private
  directory and file modes.
- The request prohibits access-level changes and requires a non-secret result.
- The live deployment changed release between the level change and the
  verification.

Do not use this skill to change an access level or to repair a broken credential.
Use the credential lifecycle or key administration procedure for that outcome.

## Verified Workflow

### Quick Reference

```text
Proof entry in the operator audit journal:
  actor matches the target operating-system account
  peer identity matches the target account
  authority = single
  phase = completed
  ok = true
  error_code = null
  action = a read operation that requires the requested access level
  runtime source or release identity matches the live deployment

Read-only command for the target account to run in its own session:
<admin-cli> --deployment-context <canonical-context> status
```

### Suggested Approach

1. **Define the claim and the boundary.** Record the target account, the
   deployment, the required access level, the allowed read-only actions, and
   the prohibition on access-level changes. Do not use a write action as a test.
2. **Do not read the target credential or impersonate the target account.** Do
   not open the target credential store, set `HOME` to its directory, or try
   `su` or `sudo` to gain its identity. The private modes deny access, and the
   service also binds the key owner to the calling operating-system user. A key
   used from the wrong operating-system account fails even when the key text is
   valid.
3. **Bind the proof to the deployment and release.** Read the active release
   record and find the operator audit journal locations for the active and
   previous slots. Include dated journal files and the current rolling journal.
   Record the source or release identity from each matching audit entry. If the
   deployment upgraded after the level change, check the old release for the
   change evidence and the current live release for the live result.
4. **Require a completed action with the required authority.** Select entries
   that match the target account, its peer identity, the target deployment, and
   `authority=single`. Require `phase=completed`, `ok=true`, and
   `error_code=null`. The action must be a read operation that the service
   allows only at the requested level, such as a status read or a read-only key
   or release query. A completed context handshake is not proof of the action.
   An `accepted` entry is not completion. If the audit shows `authority=pair`,
   it proves the old two-credential path, not the new single-credential level.
5. **Correlate non-secret key metadata.** With your own allowed read surface,
   confirm that the target account has one or more live key rows and no expired
   or revoked state that contradicts the claim. Do not print key material. This
   read is a supporting check only; it does not replace the target account's
   completed authenticated action.
6. **Handle missing evidence without inference.** If no matching completed
   action entry exists, report the result as unverified. Give the target account
   the exact read-only command to run in its own session, then read the journal
   again. Do not infer success from the stored access-level row, the context
   handshake, an old release, or your own credential.
7. **Report the non-secret result.** State the exact command form, target
   account, `authority`, `phase`, `ok`, `error_code`, completion time, and
   release identity. State that no access-level change occurred.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ---------------- |
| Read the target credential store or point `HOME` at it | Tried to obtain the target key from its owner-only directory | The directory and file modes deny access, and the store checks its owner | Do not read another account's credential store; use authoritative audit evidence |
| Run the target command through `su` or `sudo` | Tried to execute the read as the target operating-system user | The verifier lacks that authority, and the attempt was refused | Do not impersonate the target account; give the command to its owner instead |
| Trust the stored access-level row or a direct database query | Read the bound level from the database path | The row shows stored state, not a successful client authentication, and a direct route can be unavailable from the verifier node | Pair the row with a completed authenticated action by the target account |
| Count the context handshake as proof | Treated a completed `administrator.context` entry as the read result | The handshake negotiates identity and level; it does not prove the requested action ran | Require a completed action entry with the required level |
| Use the verifier's own admin read as proof | Ran a read-only admin command with the verifier's credential and reported it as the target result | The actor was the verifier, not the target account | The actor and authority fields must match the target account |
| Check only the old release after an upgrade | Used audit evidence from the release that was live at the level change | The deployment had moved to a newer release, so the evidence was stale for current live behavior | Verify the current live release and record both results when both exist |

## Results & Parameters

### Configuration

```yaml
verification_claim:
  target_account: "<target os account>"
  deployment: "<registered deployment>"
  required_level: administrator
  allowed_actions:
    - status-read
    - key-list-read
    - release-read
proof_entry:
  actor: "<target os account>"
  peer_identity: "<target os uid>"
  authority: single
  phase: completed
  ok: true
  error_code: null
  release_binding: "<source or release id of live deployment>"
forbidden:
  - read_target_credential_store
  - impersonate_target_account
  - change_access_level
```

### Expected Output

- One completed audit entry matches the target account, target deployment,
  `authority=single`, and an action that requires the requested level.
- The result names the release identity and completion time, with no key
  material or credential value.
- An absent or incomplete entry produces an `unverified` result and one exact
  read-only command for the target account.
- No access level changes during verification.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Shared inference deployment | Live production deployment, one account access-level change, later release upgrade | The target account completed read-only admin status and key-list operations with `authority=single` on the old release and the current release. See [notes](verify-access-level-via-operator-audit.notes.md). |

## References

- [Host-bound admin CLI, service-owner local inputs, and audit phases](host-bound-admin-cli-overlap-step-release-tree.md) — separate API authority from local service-owned file access, and read audit completion fields
- [Verification evidence audit](verification-evidence-audit.md) — match a claim to evidence that applies to the tested revision
- [Absence of evidence is not completion proof](debugging-absence-of-evidence-verify-with-authority.md) — query the authority instead of inferring success from indirect artifacts
