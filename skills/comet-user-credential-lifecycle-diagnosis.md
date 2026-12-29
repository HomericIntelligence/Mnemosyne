---
name: comet-user-credential-lifecycle-diagnosis
license: BSD-3-Clause
description: "Diagnose Comet ordinary-user credential lifecycle failures end to end with read-only checks. Use when: (1) `comet request-key` hangs or ends with `Credential request state: pending.`, (2) a saved credential gets HTTP 401 after the propagation window, (3) `request-key` ends with `PermissionError: credential lifecycle intent does not match saved credential`, (4) unauthenticated reads work for an account but every authenticated call fails, (5) an operator asks which subsystem owns a user-reported key problem, (6) a rotate request ends with `Credential request state: conflict.` and the saved key is unchanged, (7) child processes get HTTP 401 after a restart while older long-lived processes still work, (8) the intent-mismatch error appears after the account changed login node, (9) a register request leaves the queue and an empty result slot remains with no result and no error, or (10) a test plan wants to swap a field of a saved credential profile that several deployments share, or such a swap already broke another deployment's authentication, (11) a saved key reports `not_accepted` from the key-state route, (12) an acknowledged new key still gets 401 while the gateway serves an old key snapshot, (13) a lifecycle service starts but a dispatched admin operation reports that the database credential is absent, or (14) key publication fails on a shared filesystem that rejects `renameat2` with EINVAL."
category: debugging
date: 2026-10-22
version: "1.6.0"
user-invocable: false
verification: verified-local
tags: [comet, credentials, request-key, api-key, rendezvous, gateway, "401", hang-diagnosis, proc-sampling, privacy-masking, shared-credential-profile, per-deployment-credentials, home-isolation]
---

# Comet User Credential Lifecycle Diagnosis

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-10-22 |
| **Objective** | Classify which link of the Comet ordinary-user credential lifecycle failed, with read-only evidence, and route the evidence to the owning issue. |
| **Outcome** | Operational. Four links, four failure signatures, and one decision table classified two live account failures in one session. |

The ordinary-user credential lifecycle has four links. Each link has one durable
failure signature. Classify the broken link before you retry anything. Retries
reuse the input state, so a dead-end branch fails the same way every time.

| # | Link | Actor | Healthy terminal sign |
|---|------|-------|-----------------------|
| 1 | Prepare + publish | user client | CLI accepts or republishes the request and starts the watch |
| 2 | Fulfillment | credential service | request state becomes `registered` / delivered in the wait window |
| 3 | Admission | gateway key cache | `comet whoami` returns 200 within ~60 s of the save |
| 4 | Save + use | user client | stored credential authenticates API calls |

## When to Use

Use this skill when one of these conditions applies:

- `comet request-key` does not return, or returns `Credential request state:
  pending.` with exit code 0.
- `comet whoami` returns HTTP 401 and the saved credential is older than the
  propagation window (~60 s).
- `request-key` ends quickly with a traceback, for example `PermissionError:
  credential lifecycle intent does not match saved credential`.
- An account can run unauthenticated reads (`comet status`, `comet endpoint`)
  but no authenticated call succeeds.
- You must decide whether a reported hang is client polling, a blocked external
  resource, or a shared-filesystem mount stall.
- A test plan wants to replace a field of a saved credential profile to check
  client behavior, or a swap already broke authentication on another
  deployment that reads the same profile.

Do not use this skill for operator-side key administration defects
(`comet-admin keys ...`) or for offline CLI review without cluster access; see
[comet-cli-offline-review-evidence-reporting](comet-cli-offline-review-evidence-reporting.md)
for the offline case.

## Verified Workflow

### Quick Reference

Match the observed signature to the broken link, then check the named evidence:

| Signature | Broken link | First check |
|-----------|-------------|-------------|
| Fast exit 1, traceback at prepare time (for example `PermissionError: credential lifecycle intent does not match saved credential`) | Link 1, prepare + publish | The traceback frame; the saved-credential state (`whoami` can still pass with a different saved key) |
| The same intent-mismatch traceback, but the saved file did not change and the account moved to another login node or the mount was remounted | Link 1, journal binding | Compare the journal's stored device, inode and digest with the file now: an equal inode and digest with a different device number is a binding defect, not a changed credential (step 4a) |
| Register request leaves the queue, an empty (0-byte) result slot appears, `request-key` waits, no error anywhere | Link 2, fulfillment (post-admission failure) | The service admits the request before its database step and swallows the failure; read the service's per-request failure line, or run its fulfilment routine once from a node with a working database route (step 6a) |
| Exit 0 with `Credential request state: pending.` after stacked waits | Link 2, fulfillment | Rendezvous `results`/`deliveries` parent mtimes; fulfillment dependency (database DSN) in the service launch environment |
| Persistent HTTP 401 on `whoami` beyond the propagation window while older keys authenticate | Link 3, admission | Credential file mtime vs window; operator-side key-cache/key-sync state |
| A hand-built probe (curl and similar) 401s a credential that client tooling authenticates in the same minute | None — probe harness defect | Confirm the exact transport the server parses: the gateway front reads only the `Authorization: Bearer <key>` header; another credential header (for example `x-api-key:`) is not read and yields an instant 401 indistinguishable from credential rejection |
| Fast exit 1 with the intent-mismatch error, and the stored journal digest and inode equal the current file | Link 1, durable record binds a device number that changed with the node | Compare the journal fields with current `stat` and digest. Only the device number differs: node change, not a file edit. See the cross-host identity entry for the fix and for the missing abandon verb. |
| Rotate ends with `conflict`; the saved key gets 401; an older key still gets 200 | Link 2, the server holds an active key that was never acknowledged through the lifecycle | A rotate needs an acknowledged prior key, so it can never succeed. Use the supported recovery below. Do not retry. |
| New child processes get 401 while long-lived ones work | Spawn-time key resolution | See the spawn-time branch below. |
| Key-state reports `not_accepted` and the key authority is available | Link 3, admission, not revocation or sync lag | The saved key is absent from the accepted set, even if an earlier gateway generation accepted it. Check holder scope. If the lifecycle service is healthy, rotate the holder key with `--rotate` |
| A new key is acknowledged but the gateway still 401s and its snapshot age grows | Link 3, gateway snapshot refresh | Read the key-sync owner-lease refusal and the path-policy drift line for the shared public root |
| A lifecycle service starts, but a dispatched admin operation says the database credential is absent | Service spawn environment | A launcher that strips the credential from its environment can still pass startup validation that reads an owner-only file; restart the service with the credential exported |
| After a release, a credential that worked gets 401 on every model while pool status shows all pools serving | Stale or unpropagated client credential, not an outage | Do not read "all pools serving plus every request 401" as an outage. Check key age against the propagation window (new keys take minutes). Prove serving with pool status plus one chat that uses a fresh key. |
| Mount-stall-looking hang (no output, long elapsed) | None of the above yet | Time `stat` on the rendezvous dirs and the client shim; ~0 s excludes a mount stall |

### Suggested Approach

Run these steps in order. Each step is read-only and supplies the input for the
next decision.

1. Confirm the public read surface from the same host: `comet status` and
   `comet endpoint`. If these fail, the cause is client, network, or context
   selection, not the credential lifecycle. Fix that first.
2. Establish the credential-store state without reading secret values. Run
   `stat ~/.config/comet/credentials` and record existence, mode (expect 0600),
   and mtime. A recent mtime means a delivery completed recently. If the JSON
   structure matters, report only known metadata fields or mask nested
   deployment profiles recursively; never print key values. A single-level mask
   can leave nested values visible; see the notes for a safe example.
3. Run `comet whoami` once, under a timeout. Interpret the result:
   - `200` with the expected user: the lifecycle is healthy. Stop.
   - `401` with a file older than ~60 s: link 3 (admission) failed.
     Re-running `comet login` does not repair admission; it re-imports the same
     rejected key.
   - For any manual `curl`-style probe behind this classification, first
     confirm the probe uses the exact transport the server parses (the gateway
     front reads only `Authorization: Bearer <key>`). Another header produces
     a ~0 ms 401 that never reaches the key store and is indistinguishable
     from a rejected credential — an instant failure that outruns a store
     lookup is probe-defect evidence, not admission evidence. Do not chase
     clock skew for a same-host publisher/validator pair either: one shared
     clock cancels the offset on both sides.
   - No credentials file: no delivery has completed. Go to step 4.
4. Run `comet request-key` with a bounded wait under `timeout` (for example
   `--wait 15` under a 120 s timeout, then `--wait 1` to time the recovery
   path). Record the exit code, the elapsed time, and the terminal line:
   - Fast exit 1 with a prepare-time traceback: link 1 dead end. Collect the
     frame. Do not retry; the same state produces the same branch.
   - Exit 0 with `Credential request state: pending.`: link 1 published, link 2
     did not complete. Treat exit 0 on `pending` as a designed-behavior trap:
     scripts see success while no credential can arrive.
   - `registered`/delivered: healthy; verify with `whoami` after the window.
4a. For an intent-mismatch error, decide whether the credential changed or only
   the filesystem identity changed. A shared network or virtual filesystem can
   report a different device number for the same file on another node. A
   journal that binds the device number then never matches again, and no client
   verb can abandon it. Compare device, inode and digest from the journal and
   from the file, with the digest masked. Equal inode and digest with a
   different device number prove the binding defect. The durable fix binds the
   inode and digest only. A client patch that compares the generation without
   the device number frees every affected journal at once. Moving one journal
   aside is a hand edit of the store, and it does not help the next account.
5. If the process is still running, prove that the wait is local polling and
   not a blocked resource. Sample `/proc/<pid>/wchan` and list
   `/proc/<pid>/fd`. `hrtimer_nanosleep` with file descriptors only to
   `/dev/null`, the output file, and `/dev/urandom` means a local sleep-poll
   for a service result that is not being written. Rule out a mount stall
   separately: `stat` of the rendezvous directories and of the client shim
   completes in ~0 s on a healthy mount.
6. Assess service-side liveness through the rendezvous parent directories with
   `stat` only. Group-writable sticky parents (mode `3733`,
   `drwx-ws-wt`) mean clients can publish. `results`/`deliveries` parent mtimes
   that are weeks old mean the consume/deliver loop is not moving. Listing a
   `--x` parent fails with EACCES by design; ENOENT for the per-user request
   subdirectory means the request never created an object. Check only your own
   artifacts and parent metadata; the contents are service-owned.
6a. When fulfilment runs but no result appears, split the failure into its
   stages. First prove the database route with a read-only probe: connect, then
   look up the requester's user row by name. A requester who is in the
   operating-system account database but has no row in the user table is
   refused with a "central user is unavailable" class error. Provision the row
   on the first request (team of ordinary users; the administrator flag only
   for members of the administrator groups), and give an administrator a verb
   that adds a user who is not in the account database. Then run the service's
   own fulfilment routine once from a node with a working route, with exception
   logging. The counters and the per-request reasons show which requests fail
   and why. An empty result slot, with the request file gone, means an earlier
   admission consumed the request. That request cannot complete; the user must
   submit a new one. Do not infer success from a removed journal or an
   unchanged stored key: confirm that the key id is in the gateway's key
   snapshot and that a status-only check returns 200.
7. Do not reproduce the failure under another person's account. Give the
   affected account a read-only debug script that self-collects: identity and
   group state, client build identity, public read results, masked store state,
   rendezvous metadata, bounded `request-key` runs with exit codes and elapsed
   times, `/proc` sampling, and mount-latency probes. The script writes a
   report file and masks every credential value. The notes contain the section
   list and the masking rules.
8. Route the classified link to its owning issue. Search for duplicates first;
   add evidence comments to existing owners. Known owners on the m2 lane
   (2026-10): fulfillment disabled because the gateway launch omits the
   database DSN — LLM360/comet#2874 and LLM360/comet#2157; admission blocked
   because the key-cache database partition stays empty — LLM360/comet#2784;
   prepare-time lifecycle-record dead ends and missing rotation —
   LLM360/comet#2868 and LLM360/comet#2161; no admin-side path to issue an
   ordinary-user credential — LLM360/comet#2162.

### Official recovery branches

Use the product's own recovery path first. Read the client's recovery message and the operator runbook before you design anything. When the owner requires the supported path, a workaround is out of scope.

- **Rotate refused as a conflict.** The registered key is an older key, and the saved key was never registered. Ask an administrator to issue a replacement key through the supported reconcile or create command. The administrator delivers it as a file (mode 0600, readable only by the holder). The holder runs the client login command, which replaces the saved key and clears the unfinished request. After the key works, delete the staged file. Never post a key in a discussion, issue, or log.
- **Do not hand-edit the store.** Do not restore an older key from a backup tar, and do not swap a shared profile for a test. One cluster profile can serve several deployments, so a swap changes every deployment on it. Even a swap that keeps the old value in a backup is not a safe test: between the swap and the restore, every process that reads the store picks up the test key, and clients on the other deployments fail with 401 until the restore. Run a test client with a separate home directory (`HOME` pointed at a lane-local path) so its store never touches the shared one. Backups made by the onboarding script are for the owner to use, not a repair path. The durable fix is a per-deployment credential record, so one deployment's key never replaces another's; track the project's own issue for that schema change.
- **Spawn-time key resolution.** A long-lived child server caches the key it read at spawn. A new child resolves the key from the home-directory store at spawn, because an approved-environment allowlist strips the key variable from children. So restarting a loop with a fresh environment does not help, and the first sign is that the oldest servers still work until they idle out. A lane-local synthetic home that holds a copy of the still-valid key is a mitigation for one lane; it is not a cure. The cure is a registered key in the real store.
- **Verify completion with a status-only call.** A missing journal file and an unchanged stored key do not prove that a rotation finished. Send one request with the stored key to the gateway and read only the HTTP code. 200 proves it; 401 means the registration did not complete.

### Restoration branches

These branches apply after the broken link is classified. They decide which repair to attempt.

- **`not_accepted` is an admission state, not a revocation.** A key-state route that reports `not_accepted` while the key authority is available means the presented key is absent from the accepted set. Send the Bearer credential; an unauthenticated probe also returns `not_accepted`. It is distinct from `active`, `revoked`, `expired`, and authority-unavailable answers. Re-importing the same key cannot repair it. A setup diagnostic can still direct administrator issuance and login; it can lag the client, and login cannot repair admission. If the lifecycle service is healthy, holder rotation with `--rotate` treats an unknown prior key as advisory and activates a fresh key; verify `active`, `whoami` 200, and one real model request. A fixed-name lifecycle journal owned by another deployment does not block the selected deployment; the client leaves it and uses its own journal, so do not move it.
- **Check holder scope before administrator reconciliation.** Reconciliation targets holders that have no accepted key. When the holder already has other accepted keys, a reconcile dry run reports the holder as working and issues nothing. Use the holder's own rotation path after the lifecycle service can fulfil requests. Do not repeat the reconcile with different filters.
- **Dead saved key and no working administrator path: register a first key by the self-service route.** Use this only when read-only evidence shows the saved key is unusable: key-state says `not_accepted`, the saved key's grace as a superseded key has ended, and the holder has newer keys that the saved store does not contain. Out-of-band rotations by another process cause this state. Rotate needs a valid saved key, login re-imports the same key, and an administrator credential that the authority also refuses cannot issue a replacement. A bare `request-key` registers a first key when no key is saved. So copy the saved store to a private backup, move the dead file aside, and run the bare request under a bounded wait. Check for `active` and for `whoami` 200. The new file holds only the requested deployment, so merge the other deployments' entries back from the backup. Keep the backup private until the holder confirms, then delete it. Other holders of the old key must load the new one. Use the administrator recovery above when it works, and get the holder's approval first.
- **Restore the service environment before retrying a dispatched operation.** A service that starts through a wrapper which strips the owner-only database credential from its process environment can pass startup checks that read the credential file directly, yet refuse an admin operation dispatched into that process. Restart the service with the credential exported in its environment. Retrying the operation without that restart produces the same refusal.
- **A stale serving snapshot can be a path-policy denial.** When the authority publishes a fresh snapshot but the gateway still serves an old one, read the owner-lease refusal and the path drift line before you restart the gateway. A shared public root whose mode differs from its registered policy denies the lease; restore the registered mode. The gateway then accepts the published snapshot and key admissions recover without a gateway restart.
- **Rotate a client key only with the owner's approval.** A key can be shared by several agents, scripts or users, and a rotation replaces it for all of them. Name the action when you ask. After a rotation, tell every holder to load the new key.
- **Shared filesystems may reject `renameat2(RENAME_NOREPLACE)` with EINVAL.** Key publication then fails at the no-replace rename even with a healthy service. Use a client that implements the documented fallback: observe the destination with a directory descriptor and perform a relative rename. An older installed client can make a healthy lifecycle look broken.

### Degraded Conditions

- `py-spy` absent and `strace` attach refused (`yama/ptrace_scope=1` blocks
  non-child attach for the same uid): use `/proc/<pid>/wchan` and the fd list.
  They give the same hang-vs-poll signal.
- Service-owned directory contents not listable: use parent mtimes and the
  caller's own artifacts only. Parent mtimes still show whether the service
  loop is alive.
- No credentials file at all: skip admission checks; classify from the
  `request-key` terminal line directly.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Wait longer, retry `request-key` after `pending` | Repeated bounded `request-key` runs on an account whose fulfillment was disabled | Every run republished and re-polled, then printed `pending` with exit 0; no error, no progress | Classify from the exit code plus terminal state string, not from retry behavior; exit 0 hides the failure from scripts |
| Re-run `comet login` to repair a persistent 401 | Re-imported the saved credential against a gateway that never admitted it | The admission link had failed upstream, so the identical key stayed rejected; the "allow time for key propagation" message stayed true forever | Check key age against the propagation window first; a 401 beyond the window is an admission-side defect, not an import problem |
| Attach `strace` / `py-spy` to the hanging process | `strace -p` as the same uid, then `py-spy` dump | Kernel `yama/ptrace_scope=1` refused the non-child attach; `py-spy` was not installed | Sample `/proc/<pid>/wchan` and `/proc/<pid>/fd` instead; `nanosleep` with no external fds proves a local poll loop |
| Recursive masked `jq` dump of the credentials file | `jq` with a recursive `def mask` over every nested value | The filter ended with `error: cannot allocate memory`, no output | Use a bounded recursive mask or a field allowlist; a single-level mask leaves nested per-deployment key values visible |
| Read the raw traceback as a transient or a user error | Retried `request-key` after `PermissionError: credential lifecycle intent does not match saved credential` | The prepare branch reads durable state (lifecycle record vs saved credential), so every retry raised the same exception at the same frame | A prepare-time `PermissionError` is a durable dead end; check `whoami` with the existing credential to separate "dead end, key still valid" from "no working key" |
| Restart the work loops with a fresh environment | Relaunched loops so children would pick up the new key from the environment. | Children get an allowlisted environment without the key variable and read the store at spawn, so they read the same rejected key. | Check where a child resolves its key before you restart anything. |
| Rerun the onboarding script after a conflict | Ran the script again, expecting the rotate to pass. | The server holds an active unacknowledged key, so every rotate returns `conflict`. Each run only adds a backup file. | A conflict is a state problem on the server. Use the administrator recovery. |
| Trusted a curl 401 as post-recovery admission evidence | Sent the credential in an `x-api-key:` header to a healthy recovered gateway; repeated instant `401 invalid or missing API key` for a key `whoami` accepted minutes later | The front parses only the `Authorization: Bearer` header; the unparsed header is rejected identically for healthy and unhealthy keys, so the probe consumed diagnosis time after recovery had already succeeded | Read the server's extraction code before a hand-built probe; a ~0 ms 401 means no lookup ran |

| Moved the stuck journal aside by hand | Renamed one account's pending journal, then retried | It freed one account only, it is a hand edit of the store that a pass rule can forbid, and the next login-node change recreated the failure | Fix the binding in the client (inode and digest only); keep a hand edit as the last resort and record it |
| Read a removed journal as a completed registration | A peer inferred success because the journal was gone and the stored key prefix was unchanged | The key id was still absent from the gateway key snapshot and the status check returned 401 | Only the key snapshot and a status-only check prove registration |
| Swapped a shared profile's key for a test | Replaced the key value of one cluster profile in the shared store, meaning to restore the old value after the test | The same profile served two deployments; between the swap and the restore, clients on the other deployment failed with 401, and the incident needed a revert and a follow-up issue | Never change any field of a profile that another deployment reads, not even briefly with a backup. Point the test client at a separate home directory instead. |
| Ran a shell command to repair a user's store from the agent session | The agent session ran a user's `mv` through its command prefix | The command ran as the agent's own account and checked the wrong home directory | A command prefix runs as the session account; a repair in another account's home needs that account's own terminal |
| Applied administrator reconciliation for a rejected key | Ran reconcile with a user filter while the holder had other accepted keys | Reconcile targets holders with no accepted key, so it reported no target and issued nothing | Inspect the dry-run holder states first; use holder rotation when the holder is already working |
| Retried a dispatched admin operation after a service restart | The launcher stripped the database credential from the service process environment | Startup validation read the owner-only file, but the dispatched operation resolved the credential from the process environment | Restart the service with the credential exported before retrying the operation |
| Restarted the gateway to refresh a stale key snapshot | A mode drift on the shared public root denied the key-sync owner lease | The gateway would have accepted the fresh snapshot after the registered mode was restored; a restart adds serving disruption without fixing the denial | Read the owner-lease refusal and path drift line first; repair the declared mode |

## Results & Parameters

### Configuration

Environment and limits used for the verified runs:

```yaml
environment:
  COMET_ROOT: "<deployment public client root>"   # supplies the client shim on PATH
  COMET_API_KEY: unset-or-masked                  # probes must not print it
timeouts:
  whoami: 45 s
  request-key wait: "--wait 15 under timeout 120 s; then --wait 1 under timeout 90 s"
sampling:
  hang_proof: "/proc/<pid>/wchan and ls -l /proc/<pid>/fd, ~25 s after start"
  mount_stall_exclusion: "time stat on rendezvous dirs and client shim; expect ~0 s"
masking:
  credential_values: "field allowlist or recursive mask over nested deployment profiles; never print key material"
```

### Expected Output

A successful diagnosis ends in exactly one terminal classification:

| Classification | Terminal evidence | Owning link |
|----------------|-------------------|-------------|
| Prepare/publish dead end | exit 1 traceback frame at prepare time | Link 1 |
| Fulfillment dead | exit 0 + `pending`; `results`/`deliveries` parent mtimes old | Link 2 |
| Admission dead | 401 on `whoami` beyond the window; comparison key of an older vintage authenticates | Link 3 |
| Not-accepted key | key-state `not_accepted`; key absent from the accepted set while the key authority is available | Link 3 |
| Stale snapshot serving | acknowledged key absent from the served snapshot; owner-lease refusal and path drift line present | Link 3 |
| Lifecycle healthy | `whoami` 200 with the expected user | None (stop) |

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| LLM360/comet | m2 production deployment, release `69db2296`, 2026-10-22; two accounts (an ordinary test account, a staff account) | [notes.md](comet-user-credential-lifecycle-diagnosis.notes.md) |

## References

- [LLM360/comet#2874 — fulfillment disabled when the gateway launch omits the database DSN](https://github.com/LLM360/comet/issues/2874)
- [LLM360/comet#2157 — runtime template withholds the DSN the credential lifecycle requires](https://github.com/LLM360/comet/issues/2157)
- [LLM360/comet#2784 — proxy key sync never completes; key cache holds no database rows](https://github.com/LLM360/comet/issues/2784)
- [LLM360/comet#2868 — stale/conflicting saved credential dead-ends in a PermissionError traceback](https://github.com/LLM360/comet/issues/2868)
- [LLM360/comet#2161 — request-key demands a rotation no CLI command can perform](https://github.com/LLM360/comet/issues/2161)
- [LLM360/comet#2162 — no supported admin-side ordinary-user credential issuance](https://github.com/LLM360/comet/issues/2162)
- [comet-cli-offline-review-evidence-reporting](comet-cli-offline-review-evidence-reporting.md) — offline CLI review counterpart
