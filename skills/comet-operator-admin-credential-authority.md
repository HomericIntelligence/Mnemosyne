---
name: comet-operator-admin-credential-authority
license: BSD-3-Clause
description: "Diagnose a Comet administrator command that the operator refuses at the credential check while the gateway accepts the same saved key. Use when: (1) `comet whoami` exits 0 but `comet-admin status` returns the single-credential refusal or an `unauthorized` administrator-context error, (2) a production deployment accepts an active administrator credential while a non-production lane refuses the same saved key, (3) a pending administrator record or key claim does not activate, (4) a saved key passes the gateway but the operator does not serve it, or (5) a gateway-valid key is not an administrator credential."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-live
tags: [comet, comet-admin, operator, administrator-credential, credential-authority, offline-keycache, keycache, gateway-admission, deployment-lane, unauthorized]
---

# Comet Operator Administrator Credential Authority

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Classify why a saved key authenticates to the gateway but `comet-admin` is refused by the operator, then recover through the lane's supported credential authority. |
| **Outcome** | Operational. A production lane accepted an active administrator credential and returned `comet-admin status` exit 0; a non-production lane accepted the same kind of gateway key in `whoami` but refused the operator context handshake until the lane-local offline credential path was identified. |

`comet whoami` tests gateway admission. `comet-admin` first sends an
`administrator.context` handshake to the operator, then sends the bound admin
request. A key can pass gateway admission and still fail operator
authentication because the two components use different credential
authorities on different lanes. A gateway-valid key is not proof of
administrator authority.

## When to Use

- `comet whoami` returns the expected user, but `comet-admin status` or another
  `comet-admin` command exits with the single-credential refusal or an
  `administrator.context` `unauthorized` error.
- A production deployment accepts an administrator credential while a
  non-production lane refuses the same saved key or the same key source.
- A saved key has a different source from the operator's served key set
  (database row versus offline row).
- A pending administrator credential record or `keys claim-administrator`
  request does not activate.
- You need to decide whether the failure is gateway admission, operator
  credential authority, administrator-level binding, or filesystem ownership.

Do not use this skill for an ordinary-user request-key lifecycle failure with a
401 at `whoami`; use
[comet-user-credential-lifecycle-diagnosis](comet-user-credential-lifecycle-diagnosis.md).
Do not use it for a stale published client or stale generated route artifact;
use
[comet-live-readonly-release-status-probe](comet-live-readonly-release-status-probe.md).

## Verified Workflow

### Quick Reference

Run each probe with the explicit deployment context and with ambient
`COMET_*` and `SLURM_*` variables cleared. Report only non-secret key IDs and
metadata.

```bash
# 1. Gateway admission: does the gateway accept the saved key?
comet --deployment-context <context> whoami

# 2. Operator credential handshake: does the operator accept it for admin?
comet-admin --deployment-context <context> status

# 3. Read lane and key source metadata without printing key material.
# Context lane: production uses database authority; non-production uses the
# lane-local filesystem key cache.
grep -E '^(lane|deployment_id):' <context>

# 4. Compare only metadata: state and non-secret key ID of the saved profile
# and the administrator record. Never print the key value.
```

Match the result before you change a credential:

| Observed result | Classification | Next check |
| --- | --- | --- |
| `whoami` 401 | Gateway admission failure | Use the ordinary-user credential lifecycle skill |
| `whoami` 200, `comet-admin` 401/single-credential refusal, or `administrator.context` `unauthorized` | Operator credential authority or administrator level | Read context lane, served key source, and administrator binding |
| `comet-admin` accepted on production but the same key rejected on a non-production lane | Lane authority split: database key versus offline filesystem key | Use a lane-local offline-issued key for the non-production lane |
| `keys claim-administrator` refuses with generic storage/enrollment refusal | Pending candidate or grant mismatch | Check pending record metadata and active grant externally; do not edit auth files |

### Suggested Approach

1. **Separate the two authentication boundaries.** Run `whoami` and
   `comet-admin status`. A `whoami` success proves only that the gateway
   admitted the key. The operator context handshake authenticates again from
   its own authority and checks the administrator level. The refusal is not a
   transport failure when the request returns an operator-side credential
   error.
2. **Read the deployment lane and the authority it selects.** Production lane
   selects the database credential authority. Non-production lanes select the
   offline filesystem authority backed by the lane-local key cache. The
   offline cache can contain database-source rows in its snapshot, but without
   a configured database admission epoch it serves only the offline rows for
   authentication. A gateway that reads a database row can therefore accept a
   key that the offline operator does not serve.
3. **Identify the key source without exposing it.** Report only the key ID and
   credential class from the saved profile. Compare it with the live row
   source and the operator's served set through read-only status or operator
   metadata. Do not copy a production database key onto a non-production lane
   and expect the operator to accept it. The supported non-production path is
   a lane-local offline key created and delivered by the owning service
   account.
4. **Check administrator-level binding.** An ordinary-user key authenticates
   as administrator only when the authority binds it to the administrator
   level or an active legacy grant applies. A pending administrator record is
   not active and is ignored in single-credential mode. A claim requires the
   pending candidate key ID to match the active enrollment grant; a grant that
   already claims another key causes a generic refusal. Do not delete or edit
   auth files by hand. Report the non-secret key IDs and state so the owning
   account can repair the grant or stage a new key.
5. **Use the supported recovery path for the lane.**
   - On the production lane, use the active deployment administrator
     credential together with the accepted ordinary-user key. Verify `whoami`
     and then `comet-admin status` from a non-owner host.
   - On a non-production lane, ask the owning service account to create a new
     offline ordinary-user key with the documented lane flow and deliver the
     staged file through a secure handoff. Install it with `comet login`,
     remove the handoff file, then verify `whoami` and `comet-admin status`.
   - If key issuance or handoff is owned by another account, request it through
     the service-owner channel. Do not attempt to write the service-owned
     artifact or credential root from the administrator account.
6. **Verify with the right exit semantics.** A successful `comet-admin status`
   exits 0 and shows operator host, active slot, and remote listener state.
   A later read-only release-status command can exit nonzero for reported
   lane health or freshness; that is not an authentication refusal. Record the
   command, exit code, key ID (non-secret), and the operator or gateway error
   phase.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Used `whoami` success as proof of administrator authentication | Installed a gateway-accepted database key into the non-production profile and ran `comet-admin status` | The gateway returned the user, but the offline operator context handshake returned `unauthorized` because that authority serves the lane-local offline key, not the database row | Separate gateway admission from operator credential authority before you change a key |
| Called `keys claim-administrator` with a pending administrator record | Ran the supported claim command against the pending record | The pending candidate key ID did not match the enrollment grant's claimed key, so the command returned a generic credential/enrollment refusal | Check non-secret key IDs and grant state first; ask the owning account to repair it, never hand-edit auth files |
| Tried to repair the credential from the administrator account | Attempted to stage or write the service-owned credential/artifact root from the non-owner account | The root was service-account-owned and not writable, and the owning account had to perform the reissue/handoff | Use the service-owner path for lane-local credential issuance and secure delivery |
| Treated a release-status nonzero exit after successful admin auth as a credential failure | Read the release-status report exit code as another login failure | The command had authenticated and returned a health/freshness report; the nonzero code came from lane health, not the operator credential check | Classify by the operator error phase and command output, not only by exit status |

## Results & Parameters

### Configuration

```yaml
probes:
  gateway: "comet --deployment-context <context> whoami"
  operator: "comet-admin --deployment-context <context> status"
  context: "explicit absolute deployment context path"
  environment: "COMET_* and SLURM_* cleared"
authority_by_lane:
  production: "database credential authority"
  non_production: "offline filesystem key cache; offline-issued key required"
admin_binding:
  ordinary_key: "requires administrator-level binding or active legacy grant"
  pending_record: "not active; ignored in single-credential mode"
recovery:
  production: "active deployment administrator credential plus accepted ordinary key"
  non_production: "owning service account stages an offline ordinary key; secure handoff; login; verify"
reporting:
  allowed: "command, exit code, non-secret key ID, credential class, state, error phase"
  forbidden: "key values, tokens, or secret material in logs, issues, or chat"
```

### Expected Output

- Production verification: `whoami` exits 0 for the named user; `comet-admin status` exits 0 and shows operator host, active slot, and `remote_listener` state `ok`.
- Non-production verification: `whoami` and `comet-admin status` exit 0 only after the lane-local offline key is installed; the gateway-only key path remains refused until then.
- A refusal names the credential boundary clearly: gateway admission, operator context authority, administrator binding, or filesystem ownership.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Managed deployment with production and non-production lanes | Live operator credential checks from a second host, 2026-12 | Production admin status exited 0 with its active administrator credential; a non-production gateway accepted a database key while the offline operator refused it until the lane-local offline path was identified. See [notes.md](comet-operator-admin-credential-authority.notes.md). |

## References

- [comet-user-credential-lifecycle-diagnosis](comet-user-credential-lifecycle-diagnosis.md) — ordinary-user request-key lifecycle failures and 401 classification
- [comet-live-readonly-release-status-probe](comet-live-readonly-release-status-probe.md) — live read-only deployment probes and stale artifact checks
- [credential-change-older-strict-readers](credential-change-older-strict-readers.md) — credential-level compatibility across releases
