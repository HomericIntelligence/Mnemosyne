# Notes: Comet Live Read-Only Release Status Probe

Supporting evidence for `comet-live-readonly-release-status-probe.md`. The
main skill carries the decision rules; these notes carry the verified
session outcomes and the per-finding issue dispositions. Account names, host
names, and infrastructure paths are generalized on purpose.

## Verified session outcomes (2026-10-22, m2 production, release v0.2.3 / `69db2296`)

### Probe environment

- Public client: `<deployment-root>/prod/client/current/bin/comet`, a shim
  resolving into `client/versions/<release-sha>/`.
- Operator CLIs: from the operator venv at `<operator-root>/prod/venv/current`
  (a symlink to `releases/<release-sha>/`).
- Deployment context: inside the operator venv,
  `lib/python3.12/site-packages/comet/data/deployment/contexts/<deployment-id>.yaml`,
  canonicalized once with `readlink -f` and reused for the session.
- Ambient hazard: the operator shell inherited a stale
  `COMET_DEPLOYMENT_CONTEXT` pointing at a retired release tree under a
  different root. Public-client probes ran under
  `env -u COMET_DEPLOYMENT_CONTEXT`; operator probes used the explicit
  canonical flag.

### Component matrix results

| CLI | Result | Notes |
|-----|--------|-------|
| `comet` (public client) | GREEN | `status`, `endpoint`, `whoami`, `smoke`, `chat` all behaved to contract (smoke: HTTP 200 against a live pool; chat: 200 with empty assistant content — see LLM360/comet#2709 and the reasoning-shape corpus entry) |
| `comet-admin` | GREEN except two rows | `logs` RED — operation failed for an operator (LLM360/comet#2879, filed); `paths repair` ORANGE — one unreconciled historical operation remained listed |
| `comet-service` | GREEN except one row | group-level `--help` without a deployment context raised a traceback instead of help text (LLM360/comet#2878, filed) |
| Offline CLI suite | GREEN | the repository's offline CLI test module passed (197 passed, 1 skipped) in the source checkout |

### Release-stage results

| Stage | Result | Evidence |
|-------|--------|----------|
| Tag / publish | GREEN | release v0.2.3 tagged and published at `69db2296` |
| Cutover / serving | ORANGE | release serving, but `health: NOT HEALTHY` in the published status; viewer/database observations missing |
| Open follow-ups | ORANGE | mergeable release PR pending; model qualification and new-pool bring-up steps open (tracked in the release thread issues) |

### Designed-behavior findings recorded as non-defects

- Exit codes 69/75 on deliberately rejected paths are documented CLI
  contracts, not crashes.
- A group-level `--help` needing a context where leaf `--help` does not is a
  per-level surface difference; the defect is the raw traceback (LLM360/comet#2878),
  not the context requirement.
- Pool live-counts moved during the session (replicas recycling). Every claim
  in the final report uses the latest re-probed value.

## Filing strategy applied

Dedupe search before each filing; most defects were already owned.

- Two new issues filed: LLM360/comet#2878 (`comet-service` group `--help`
  traceback) and LLM360/comet#2879 (`comet-admin logs` failure).
- Evidence comments added to existing owners: LLM360/comet#2709 (empty chat
  content reproduced on the current release), LLM360/comet#2175,
  LLM360/comet#2837, LLM360/comet#2106 (canonical-context requirement
  confirmed), LLM360/comet#2829, LLM360/comet#2783 (still-failing viewer
  ingest evidence), LLM360/comet#2102 (client reachability resolved on the
  current published client).
- Each comment carries: exact command, exit code, elapsed time, and the
  bounded output — no transcripts, no environment dumps.

## Evidence-bundle layout used

One session directory containing: raw command outputs (`out*.txt`), a results
TSV per sweep, drafted issue/comment bodies (`issue-*.md`, `c-*.md`), the
canonical context path note, and one authoritative report file that every
matrix row cites. The report is the single source of truth; raw files are
supporting evidence. The session directory is scratch space; the durable
artifacts are the issues, comments, and this corpus entry.

## Privacy screening applied

- Account and host names generalized ("operator account", "public client").
- Deployment roots written as `<deployment-root>` / `<operator-root>`;
  `$COMET_ROOT`-style placeholders in the workflow.
- No API key material, credentials, or per-user paths.
- Issue references use the public tracker, consistent with corpus precedent.
- The release SHA identifies public source in the public repository.

## Stale live configuration artifact (2026-12-18)

- A live deployment ran a release tree that already contained the merged fix
  for distinct operator slot ports in the TLS bundle.
- The live TLS bundle generation had been issued before that fix and held only
  the default port without a per-slot mapping. Both slots used the default
  port; the standby slot had a stale endpoint and no remote listener.
- The deployed producer code returned two distinct ports for a new issuance.
  The owning service account reissued the bundle, kept the existing CA, and
  wrote a new generation with one port per slot.
- Restarting both slots published distinct ports on both endpoints. Independent
  TLSv1.3 verification from another host passed on both ports, and one
  non-owner administrator status command exited 0.
- The administrator account could not write the service-owned artifact tree
  and could not enter the service job. The repair boundary was the owning
  account; no code change was needed because the fix already applied to new
  issuances.

## Production admin-sweep boundary (2026-12-30)

### Scope and verified evidence

A production administrator prepared a comprehensive pre-gate checklist under an
explicit instruction not to run the full suite or change production before a
later live signal. Only two live checks ran:

- An administrator status read succeeded and returned healthy supervisor,
  ingest, key-authority, and operator-listener fields.
- A key-inventory read succeeded and returned non-secret account and expiration
  metadata. No key identifier or secret value entered this knowledge entry.

The status also returned a context-digest drift warning and a socket-pressure
warning. The preparation recorded both as findings instead of hiding them
behind the healthy fields. No full sweep, smoke test, release action, production
mutation, or pull-request write occurred.

### Source-contract findings that changed the checklist

Inspection of the command ledger and runbook added these decision branches:

- Production mutation mode is refused. Input-dependent reads and
  mutation-gated leaves therefore remain explicit deferrals or `NOT RUN`; they
  cannot support a full-ledger pass claim.
- A reviewed read-only mode included an inventory command that stores a private
  evidence receipt. It does not change desired serving state, but it is not a
  byte-for-byte read. The checklist names that evidence write instead of hiding
  it under a general read-only label.
- Some leaves are conservatively mutation-classified because an optional flag
  has an effect. Their no-flag read forms need an exact source and argument
  review before inclusion. Dynamic replica submission and publication options
  stayed excluded.
- The release-status command has a documented nonzero result for an unhealthy
  lane. The sweep can accept that result as a valid command contract, but the
  release health gate must reject it.
- Role-management smoke used identity, group, granted-level, and authenticated
  read evidence. User synchronization, role changes, and key rotation were not
  necessary and stayed outside the boundary.
- Recovered configuration drift required a comparison of effective config,
  runtime registration, release identity, and serving evidence. Administrator
  status alone did not prove recovery.

### Disposition and limits

Amend the canonical live read-only probe. It already owns live selector hygiene,
read-only evidence, and status matrices. The new material adds exact-invocation
classification, evidence-write disclosure, explicit coverage accounting, and a
second health verdict; it does not justify another canonical entry.

The full checklist was prepared but not executed. These notes do not claim a
full-suite pass, a healthy candidate release, a role change, or a production
repair. Account, host, model, release, issue, path, and key identifiers are
intentionally generalized or omitted.
