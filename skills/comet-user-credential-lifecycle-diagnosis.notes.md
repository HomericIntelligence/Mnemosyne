# Notes: Comet User Credential Lifecycle Diagnosis

Supporting evidence for `comet-user-credential-lifecycle-diagnosis.md`. The
main skill carries the decision rules; these notes carry the verified session
evidence and the debug-script pattern. Account names, host names, and key
identifiers are generalized on purpose.

## Verified session evidence (2026-10-22, m2 production, release `69db2296`)

### Account A — ordinary test account, cluster GPU node

Environment: public client shim on `PATH` through `$COMET_ROOT`; no
operator-venv access needed.

Baseline and store:

- `comet status`, `comet endpoint`: exit 0, gateway up. Public reads healthy.
- `~/.config/comet/credentials`: mode 0600, mtime 16:59Z that day — a delivery
  had completed earlier.
- `comet whoami` at 18:39Z: HTTP 401 ("the server rejected authentication …
  allow time for key propagation"). ~100 minutes after the save, far beyond
  the ~60 s propagation window. Same minute, a staff account's older credential
  authenticated with 200. Classification: link 3 (admission) dead, consistent
  with LLM360/comet#2784 (key-cache database partition empty).

Request-key behavior:

- `comet request-key --wait 15` under `timeout 120`: exit 0 after 67 s,
  terminal line `Credential request state: pending.` (submit + reconcile +
  recovery waits stack beyond the nominal wait value).
- `--wait 1` under `timeout 90`: exit 0 after 11 s, same `pending`.
- A third run sampled at 25 s: `/proc/<pid>/wchan` = `hrtimer_nanosleep`;
  open fds only `/dev/null`, the captured output file, `/dev/urandom`. No
  network or filesystem descriptors. The wait is a local sleep-poll for a
  service result that never arrives.
- `strace -p` as the same uid: refused, `yama/ptrace_scope` blocks non-child
  attach. `py-spy`: not installed. `/proc` sampling was sufficient.

Rendezvous state (metadata only; contents are service-owned):

- `$COMET_ROOT/prod/credentials`: mode 0711 (`drwx--x--x`).
- `requests/`: mode 3733 (`drwx-ws-wt`), parent mtime same day — clients can
  publish and do.
- `deliveries/` parent mtime ~3 weeks old; `results/` parent mtime ~3 weeks
  old — the consume/deliver loop had not moved for weeks.
- Listing `requests/` as a non-owner: EACCES, expected on `--x` parents.
  The per-user request subdirectory did not exist from the account's view
  (ENOENT), consistent with requests being consumed-or-never-visible.

Classification: link 2 (fulfillment) dead — matching LLM360/comet#2874
(gateway launch omits `COMET_DB_DSN`; filed the same day) and
LLM360/comet#2157 (runtime template withholds the DSN by design). Combined
with the link-3 admission failure, self-service issuance was a dead end at two
links for this lane.

### Account B — staff account, login node

Environment: no `comet` on `PATH`; the absolute client shim path ran fine
(world-traversable client tree — this resolved the reachability concern in
LLM360/comet#2102 for the published client).

- `comet whoami`: 200 in 8 s — the saved credential worked (team-scoped,
  reported `is_service: true`; attribute worth an operator sanity check but
  not a blocker).
- `comet request-key --wait 15`: exit 1 after 9 s with an unhandled traceback:

```text
comet/cli/main.py:244 in request_key
comet/sdk/discovery.py:385 in prepare_key_request
comet/sdk/credential_publication.py:582 in prepare_key_request
PermissionError: credential lifecycle intent does not match saved credential
```

- The failing branch compares `key_id_of(saved_key)` with the durable
  lifecycle record's `key_id`; a valid-but-different saved credential (an
  older rotation artifact) dead-ends the prepare step. No rotate or repair
  command exists (LLM360/comet#2161). Commented on LLM360/comet#2868 with the
  distinction from that issue's 401-driven case: here the saved key is
  healthy, yet `request-key` still raises instead of reporting a no-op or a
  typed rotation path.

## Debug-script pattern (user-runnable, read-only)

Give the affected account a script with these sections. It writes one report
file to a writable temp dir. No secret value leaves the machine.

1. Identity and environment: `date`, `hostname`, `id`, `getent`-based primary
   gid vs `id -g` (request-key requires them to match), `umask`, relevant
   `COMET_*` variables with values masked.
2. Client build identity: resolved shim path, version output, dist location.
3. Public runtime reachability: `status.json`/`gateway.json` metadata,
   `comet endpoint`, `comet status` — each under `timeout`, with
   `[exit=N elapsed=Ts]` trailers.
4. Credential-store state, masked: `stat` of `~/.config/comet/credentials`;
   field allowlist for structure; `comet whoami` under timeout.
5. Rendezvous state: `stat`/`getfacl` of the credentials parents; listing
   attempts with the expected errno annotated; latest parent mtimes under
   `results`/`deliveries`.
6. The hang itself: `request-key --wait 15` and `--wait 1`, each under
   `timeout`, exit + elapsed recorded.
7. Where it blocks: start `request-key` in the background, after ~25 s print
   `/proc/<pid>/wchan`, `/proc/<pid>/status` state line, and `ls -l`
   `/proc/<pid>/fd`; try `py-spy dump`/`strace` only if available and
   permitted.
8. Filesystem latency probe: timed `stat` of the rendezvous dirs and the
   client shim; ~0 s excludes a mount stall as the hang cause.

Masking rules:

- Print `COMET_API_KEY=<set-masked>` only; never the value.
- Report only an allowlist of known non-secret metadata fields, for example
  each deployment profile's field names and credential class; never print
  values under `api_key` or another credential field. Schema 2 nests one
  profile under `deployments.<deployment-id>`, so the earlier single-level
  `jq` filter left nested `api_key` values visible on a synthetic fixture. A
  recursive `def mask` variant ended with `error: cannot allocate memory` in
  the verified session; use a recursive mask only after it passes a synthetic
  nested fixture, or use a bounded field allowlist.
- Never include key identifiers in reports or issues; describe vintages
  ("older key", "freshly delivered key") instead.

## Failure-mode to owner map (m2 lane, 2026-10-22)

| Link | Verified failure | Owning issues |
|------|------------------|---------------|
| Prepare + publish | `PermissionError: credential lifecycle intent does not match saved credential` at `credential_publication.py:582`; exit 1, no repair path | LLM360/comet#2868, LLM360/comet#2161 |
| Fulfillment | `pending` exit 0; `results`/`deliveries` parents untouched for weeks; local nanosleep polling | LLM360/comet#2874, LLM360/comet#2157 |
| Admission | saved key 401 at ~100 min; older keys authenticate | LLM360/comet#2784 |
| Admin fallback | no supported admin-side ordinary-user issuance | LLM360/comet#2162 |

## Verified session evidence addendum (2026-10-23, m2 production, same release family)

Context: the gateway process on the serving node died; the platform launched a
replacement gateway on a different node minutes later and repointed the client
endpoint manifest. Healthz on the new gateway was green and key-sync fresh;
the key-cache store was verified intact (row present, unrevoked, hash matches).

Probe evidence — transport trap:

- Hand-built curl probes sent the credential in an `x-api-key:` header against
  the recovered gateway: HTTP 401 (`invalid or missing API key`) in ~55 ms,
  four samples, despite the store carrying the key.
- The same minute, the client lane's own onboarding smoke (which sends
  `Authorization: Bearer <key>`) authenticated through the same front: HTTP
  200. `whoami` with the Bearer transport for the same credential: 200 in
  ~170 ms, returning the expected user.
- Chat completions with the Bearer transport: 200 (a large model returned
  slowly only because of a narrow replica pool and cold dispatch queue; a
  small model answered in ~7 s). Latency after recovery was a dispatch/queue
  property, not an auth property.
- Discarded hypothesis: compute-node clock skew. The publisher and the reader
  run on the gateway node's own clock, so any offset cancels between
  `published_at` and the age check; healthz never showed an authority error.
  Minutes of reasoning were spent there before the transport defect was found.

The incident produced two follow-ups in the project: a revocation-policy
issue (LLM360/comet#2923, implicit rotate/cancel revocation) and the
availability-half PR (LLM360/comet#2926, skip-unchanged publish /
last-known-good serving / 5-minute validation cadence). Routing in this addendum
matches the corpus precedent of recording public-tracker issue references.

Rule of thumb this evidence supports: before classifying link 3 (admission)
from a manual probe, run one control request with the exact transport the
server parses. A ~0 ms 401 for a store-verified credential is a probe defect.
Also read `whoami` latency: ~55 ms rejects happen before any lookup.

## Privacy screening applied

- Account names generalized to "an ordinary test account" / "a staff account".
- Host names removed ("cluster GPU node", "login node").
- No API key values, key identifiers, or per-user directory listings.
- Deployment paths reduced to `$COMET_ROOT`-relative form.
- Issue references use the public tracker, consistent with corpus precedent.
- The 2026-10-23 addendum generalizes host names and key identifiers the same
  way; latency figures and status codes are operational facts, not secrets.

## Addendum (2026-11-24): shared-profile swap incident

Evidence for the v1.3.0 recovery-branch strengthening and the new
failed-attempts row.

- Context: an admin dry run of the release pipeline on a non-production
  deployment needed an ordinary-user credential that matched the acting
  account. The account already held one, but the deployed scheme stored one
  key per cluster profile, and two deployments shared that profile.
- Action: a helper script replaced the `api_key` value of the shared cluster
  profile in `~/.config/comet/credentials` (with a 0600 backup of the old
  value) and did not restore it inside the test window.
- Effect: clients on the other deployment started failing with HTTP 401
  within the window; the acting account's own parity checks passed, which
  delayed the notice. A restore of the original value ended the failures.
- Recovery evidence: after the restore, an authenticated status call returned
  200 on the affected deployment; no server-side key state changed, so the
  store edit was the whole cause.
- Follow-up: a project issue now tracks a per-deployment credential scheme
  (records keyed by deployment, no cluster-level shared key value), so the
  swap class of failure becomes structurally impossible. Until that lands,
  the store is treated as read-only for tests: a test client runs with
  `HOME` pointed at a lane-local directory.
- Privacy screening applied: no account names, host names, key values, or
  key identifiers; deployment names generalized to "two deployments on one
  cluster"; the follow-up is referenced only as "a project issue" in the
  main skill, and here by its nature, not by number.

## Addendum (2026-11-26): restoration branches in one live recovery

Context: a saved key was rejected after a lifecycle outage. These observations
add decision value to the main entry. All details are generalized; no account,
host, path, key identifier, or issue number is recorded.

- Public read commands succeeded while authenticated calls failed. The
  key-state route answered `not_accepted` with HTTP 200. The key authority was
  available, and the presented key was absent from its accepted set.
- The lifecycle service had been down. Its start log showed a database
  credential connection failure, and its endpoint and heartbeat records were
  hours old. A database route check reported a loopback connection refusal.
  Opening the documented owner-only forward made the route check pass.
- A launch through the published wrapper succeeded after the route opened,
  but a dispatched admin operation still said the database credential was
  absent. The wrapper sourced the owner-only file and then stripped the
  credential from its process environment. Restarting the service directly
  with that credential exported made the dispatched operation work. The
  admin dry run then reported the holder as already working, so reconciliation
  was correctly not applied.
- Holder rotation with `--rotate` completed and acknowledged a new key. The
  published client failed at the no-replace rename with EINVAL on the shared
  filesystem. A current client with the observed-directory plus relative-rename
  fallback completed the request.
- The gateway still served an old snapshot. Its log showed a key-sync owner
  lease `PermissionError` and a path drift line naming the shared public root
  mode. Restoring the registered mode cleared the lease failure; the fresh
  snapshot was accepted, `whoami` returned 200, and key-state reported
  `active`. No gateway restart was needed.
- End-to-end checks after recovery: the installer completed with four declared
  and four served models, and one real model completion returned a known short
  answer. These checks prove admission and serving, not only a key-state answer.

Verification limits: these observations come from one live recovery. They do
not prove that every path-mode drift denies an owner lease, or that every
shared filesystem rejects a no-replace rename. Read the named log lines before
you act on either branch.

## Addendum (2026-12-17): setup message lagged self-service rotation

Evidence for the v1.5.0 recovery and masking corrections. No account, host,
cluster, deployment, path, or key identifier is recorded.

- A setup script stopped after the gateway answered HTTP 401 for a saved key
  that was about 30 days old. The key-state route answered `not_accepted`,
  public read commands succeeded, and the key authority and lifecycle service
  were healthy.
- The setup error directed the holder to ask an administrator for a key and
  run the login command. Login would re-import the same rejected key. With
  the holder's approval, rotation (`request-key --rotate --wait 420`)
  completed the register, acknowledge, and reconcile stages, reported the new
  key active, and returned a successful identity check. The setup script then
  completed and wrote its client plugin. No store edit or administrator
  issuance was needed.
- During read-only store inspection, a custom metadata walker passed through
  nested deployment profiles and printed credential values. The canonical
  store nests profiles under `deployments`; the documented single-level mask
  also leaves nested values visible on a synthetic fixture. Use a field
  allowlist or a recursive mask verified on nested data.
- Verification limit: these observations come from one live deployment. The
  administrator reconciliation and rotate-conflict branches were not
  exercised.

## Addendum (2026-12-29): key that worked before a gateway generation move

Evidence for the v1.6.0 wording and restoration-branch additions. No account,
host, cluster, deployment, path, or key identifier is recorded.

- A client provider failed with `invalid or missing API key`. Public reads and
  the new gateway generation were healthy (`key_sync: fresh`, authority
  available). A key-state probe with the holder's saved Bearer key returned
  `not_accepted`; the same gateway returned `active` for another holder's key,
  and a status call with that other key returned 200. An isolated client call
  with the other key completed with the expected answer.
- The affected holder's saved key had served client requests on the previous
  gateway generation. The gateway record then moved to a new generation at a
  new endpoint. Every post-move call with the saved key failed with HTTP 401.
  A key-state probe without a credential also returns `not_accepted`, so send
  the saved key with Bearer before using that answer as evidence.
- The stored lifecycle journal with the fixed name belonged to a different
  deployment and had an unfinished phase. The client leaves a journal owned by
  another deployment in place and uses the selected deployment's
  per-deployment journal. Holder rotation (`request-key --rotate --wait 420`)
  completed register, acknowledge, and reconcile, reported the new key active,
  returned a successful identity check (200), and key-state returned `active`.
  One isolated client run with the new key returned the expected short answer.
  No store edit or journal move was needed, and no long-lived client processes
  remained to reload.
- Verification limits: the previous gateway generation was no longer
  reachable, so its acceptance of the key is evidence from stored client
  outcomes, not a live probe. The authority-side reason that the key was absent
  from the new accepted set was not inspected.
- Privacy screening applied: no account names, host names, endpoints, cluster
  or deployment names, paths, or key identifiers are recorded.

## Addendum (2026-12-31): transient metadata denial and retained-request resume

Evidence for the v1.7.0 boundary and pending-resume rules. No account, host,
cluster, deployment, path, endpoint, or key identifier is recorded.

- A saved key existed. A rotation command with a bounded wait exited 1 at the
  publication boundary with `credential rendezvous object has unsafe metadata`
  and the generic action to run `comet-admin paths repair`. A status call with
  the old saved key then returned HTTP 401.
- Immediate read-only metadata checks of all four rendezvous directories
  matched the installed client's expected owner, group and mode. The client was
  not changed, and a retry did not repeat the metadata denial. The first
  failure could not be reproduced; no service-side log was captured to prove
  whether a concurrent object replacement, a deleted entry, or another
  transient metadata observation caused it.
- The retry submitted register and acknowledge stages and exited 0 with
  `Credential request state: pending.`. Repeating bare `request-key` with a
  shorter wait reconciled the same retained request, reported the new key
  active, and a status check returned 200 for the expected user. No second
  request and no second rotation were started, and no path metadata was
  changed.
- Verification limits: one live deployment and one request lifecycle. The
  observations do not prove that every `unsafe metadata` denial is transient,
  and they do not replace the requirement to check the parent metadata before
  an operator changes paths. Privacy screening applied: no account names,
  host names, deployment names, paths, or key identifiers are recorded.
