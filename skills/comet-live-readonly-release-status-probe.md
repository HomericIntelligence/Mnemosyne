---
name: comet-live-readonly-release-status-probe
license: BSD-3-Clause
description: "Probe a live Comet deployment read-only and produce a green/orange/red status matrix for components and release stages. Use when: (1) validating a deployed Comet release without mutating cluster state, (2) building per-component health evidence for `comet` / `comet-admin` / `comet-service`, (3) deciding whether a live failure needs a new issue or a comment on an existing owner, (4) the environment mixes a public client with operator tooling and selector state can be poisoned, (5) the installed public client fails or writes an old file name, but the default branch already holds a fix: compare the deployed client build revision with the branch before you change code, (6) a deployed tree contains the fix, but live behavior still uses an old generated configuration artifact (bundle, port map, rendered script, or record): compare the live artifact generation with the producer, reissue through its owner, and restart the consumer, (7) a production admin sweep has mutation-gated leaves, deferred reads, or evidence writes and needs separate command-contract and release-health verdicts."
category: testing
date: 2026-10-22
version: "1.4.0"
user-invocable: false
verification: verified-local
tags: [comet, live-probe, read-only, status-matrix, deployment-context, sysexits, "401", "408", manifest-perms, issue-triage, stale-generated-artifact, live-configuration, reissue, consumer-restart, admin-sweep, mutation-boundary, coverage-accounting, evidence-writing]
---

# Comet Live Read-Only Release Status Probe

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-10-22 |
| **Objective** | Assess a live Comet release with read-only commands only, and deliver a per-component and per-release-stage green/orange/red matrix backed by captured evidence and issue cross-references. |
| **Outcome** | Operational. A full three-CLI probe plus release-stage review completed with zero mutations; two new issues filed, twelve existing issues enriched. |

The core discipline: separate the two selector worlds before you run anything.
The public client resolves its target from the gateway. The operator CLIs
resolve from a deployment-context path. Mixing the two environments — or a
stale context path — produces failures that look like product defects but are
probe defects.

A later production-admin preparation added a second discipline: classify the
effect of each exact invocation, and report command coverage separately from
release health. Only its two administrator access probes ran; the full sweep
stayed deferred.

## When to Use

Use this skill when one of these conditions applies:

- You must validate a deployed Comet release without changing cluster state
  (no submit, cancel, seal, activate, migrate, or serve paths).
- You need a green/orange/red matrix across `comet`, `comet-admin`,
  `comet-service`, and release stages, with evidence an issue author can use.
- The shell environment carries ambient Comet variables whose values may be
  stale (for example a `COMET_DEPLOYMENT_CONTEXT` that points at a retired
  release).
- A read-only sweep or validation tool in the same family refuses to start at all, rather than misrouting, when any reserved-prefix variable is set in the shell, even one unrelated to its own target.
- A production admin sweep includes mutation-gated leaves, reads that need exact inputs, or commands that create evidence records. You must define what the read-only boundary and full coverage mean before the run.
- A live gateway is available and you must classify 401/404/408 responses and
  designed nonzero exits as either defects or intended behavior.
- Findings may already have owning issues, and filing strategy (new issue vs
  evidence comment) matters.
- An installed public client shows a defect (a schema error on a record the
  gateway now publishes, or a credential or config file name that current code
  no longer uses) and the default branch may already contain the fix.
- A deployed tree contains the merged fix, but the live route or setting still
  uses an old generated configuration artifact (a bundle, port map, rendered
  script, or record) that predates the fix.

For review of CLI behavior without any cluster access, use
[comet-cli-offline-review-evidence-reporting](comet-cli-offline-review-evidence-reporting.md)
instead; it treats live probing as out of scope. For ordinary-user credential
failures found during a probe, the sibling skill
`comet-user-credential-lifecycle-diagnosis` covers the lifecycle classification.

## Verified Workflow

### Quick Reference

Three environment rules prevent the most common probe defects:

```bash
# 1. Public client: start from a clean selector environment.
env -u COMET_DEPLOYMENT_CONTEXT comet status

# 2. Operator CLIs: pass an explicit canonical context path (symlink-free).
CTX=$(readlink -f <operator-venv>/lib/python3.12/site-packages/comet/data/deployment/contexts/<deployment-id>.yaml)
comet-admin --deployment-context "$CTX" status

# 3. Manifest reads: copy the manifest tree into a private probe dir first.
install -d -m 0700 "$HOME/.comet-status-probe"
install -m 0600 /path/to/manifest "$HOME/.comet-status-probe/"
```

### Suggested Approach

1. Define the mutation boundary in writing before the first command. List the
   forbidden verb classes (submit, cancel, seal, activate, migrate, serve,
   approve) and the allowed classes (status, show, list, validate, diff,
   whoami, smoke, chat). Note that `smoke` and `chat` do not mutate cluster
   state but do send inference traffic; include them only when the requester
   accepts that.
2. Locate the deployed components from the deployment root: the public client
   shim under `<deployment-root>/prod/client/current`, the operator venv under
   `<operator-root>/prod/venv/current`, and the deployment context file inside
   the operator venv's site-packages. Record the resolved release SHA; every
   later claim binds to it.
3. Establish selector hygiene per CLI:
   - Public client: run with `env -u COMET_DEPLOYMENT_CONTEXT`. An ambient
     value that points at a retired release poisons client resolution.
   - `comet-admin` and `comet-service`: pass `--deployment-context` with a
     canonical path from `readlink -f`. A path through the `current` symlink
     defeats guards that compare resolved locations, and some surfaces behave
     differently per level (a group-level `--help` can need a context where a
     leaf `--help` does not).
4. Run the read-only matrix per CLI and capture, for every command: the exact
   command line, exit code, elapsed time, and the saved raw output. Keep one
   session evidence directory with raw outputs, a results TSV, and one
   authoritative report file.
5. Handle privileged-artifact guards explicitly. `release show/validate/diff`
   refuse manifests that fail the 0700-directory / 0600-file privacy guard;
   stage copies under a private probe directory instead of relaxing the source
   tree or reading as the owner.
6. Classify live HTTP semantics before calling anything a defect:
   - `401`: authentication rejected. Distinguish a missing key from an
     un-admitted key (see the credential-lifecycle sibling skill); both print
     401.
   - `404`: route or pool unknown to this gateway generation; re-check naming
     against `comet status`.
   - `408` / timeouts: usually a pool that is offline or recycling, not a dead
     gateway; confirm gateway liveness with `comet status` live-count fields.
   - Exit codes 69 (`EX_UNAVAILABLE`) and 75 (`EX_TEMPFAIL`): designed CLI
     rejection contracts, not crashes. Record them as behavior, and only flag
     a defect when the contract is violated (for example raw tracebacks, or
     exit 0 on an operation that did not complete).
7. Expect runtime drift during the session. Pool live-counts change as
   replicas recycle. Timestamp each observation, and re-probe the specific
   value before you write a final claim that depends on it.
8. Score each component green (all read-only classes behave to contract),
   orange (degraded with a usable workaround), or red (a designed path fails).
   Score release stages the same way: tag/publish, cutover, serving health,
   and open follow-ups.
9. For every non-green finding, search the tracker before filing. When an
   owning issue exists, add a bounded evidence comment (command, exit, elapsed,
   key output) instead of opening a duplicate. File a new issue only for an
   unowned defect. Cross-link every matrix row to its issue or to the current
   release verification.

### Production Admin Sweep Boundary

Use this branch when a production administrator checklist covers a whole
command ledger rather than a small status matrix.

1. **Bind the plan to the live release and the authorized start signal.** Record
   the deployed client, canonical context, candidate, and release identity. Run
   only the authorized access probes before that signal. A successful status or
   key-list read proves administrator access; it does not prove the candidate or
   the whole lane is healthy.
2. **Classify the exact invocation, not only the command family.** Inspect its
   options, inputs, output paths, and documented effects before assigning it to
   the run:

   | Invocation class | Effect | Required disposition |
   | --- | --- | --- |
   | State read | Writes no serving state or evidence record | Run within the read-only boundary |
   | Evidence write | Creates a report, receipt, or plan but does not change desired serving state | Name the artifact and authorize it separately from a byte-for-byte read-only run |
   | Deferred read | Has no live effect but needs an exact manifest, operation, instance, report path, or other input | Supply the reviewed input or record a reasoned deferral |
   | Mutation-gated | Can change configuration, jobs, credentials, roles, releases, or another live record | Do not run in the production read-only phase; record `NOT RUN` |

   A leaf-level mutation flag can be present because only one option form has
   an effect. Check the actual argument vector and the source contract before
   using a no-flag read from that leaf. Do not infer that every invocation is
   safe from the leaf name. Conversely, a sweep labeled read-only can include
   an evidence write. Do not hide that write under the label.
3. **Keep production mutation authorization closed.** Do not create a mutation
   record, add mutation flags, or use an external-resource claim to make the
   coverage look complete. Do not use a strict completeness gate as a pass
   condition when production forbids the missing cases. Report `PASS`, `FAIL`,
   `SKIP` with its reason, and `NOT RUN` separately. A deferral is not a pass,
   and a suite with deferred or mutation-gated cases is not full-ledger proof.
4. **Give command behavior and release health different verdicts.** A command
   contract passes when its exit code and output shape match the documented
   behavior, including a bounded designed refusal. Release health requires the
   actual health, identity, configuration, runtime, and serving evidence. For
   example, a release-status command can return its documented unhealthy exit
   and pass the CLI contract while the release gate remains blocked. A `SKIP`
   supplies no behavior evidence. A warn-only check leaves its named finding
   unconfirmed until that finding is resolved.
5. **Keep role-management smoke read-only.** Prove the operating-system group,
   the active identity, the server-granted level, and one authenticated admin
   read. Use key metadata only as supporting evidence and print no secret. Do
   not add or sync users, change a level, or rotate a key to test role
   management. Use a negative class-selection probe only when its documented
   precondition proves that it refuses before writing the local class record;
   read the granted level first and verify that the record did not change.
6. **Verify recovered configuration against live behavior.** For a component
   with previous engine or configuration drift, compare the final release
   identity, effective configuration, runtime registration, and real serving
   evidence. A healthy administrator status does not prove that a recovered
   engine mismatch is fixed. Do not run a repair, config sync, adoption, or
   restart to make the probe pass.
7. **Stop on an uncertain effect.** An unknown operation outcome or a
   service-recorded failure requires status reconciliation before any later
   mutation. Do not retry an uncertain effect to obtain a better verdict.

### Stale Published Client Check

Run this check before you edit code or file a defect for any symptom that comes
from the installed public client.

```bash
# Build revision of the installed client (its build manifest records it).
deployed=$(python3 -c 'import json,sys;print(json.load(open(sys.argv[1]))["source_sha"])' \
  <deployment-root>/<context>/client/current/client-manifest.json)
git fetch origin main
git rev-list --count "$deployed"..origin/main          # how far behind
git log origin/main --oneline -S'<symbol-or-literal>'   # when the fix landed
```

1. If the fix commit is newer than the deployed revision, the cause is a stale
   published client, not a code defect. Do not write a fix. The correct
   result is a client republish from the default branch.
2. Find why the republish did not happen. Read the log of the client publish
   step of the last release cut. Two causes recur: the publish step failed
   (a build input was not a git checkout, or a wheel projection removed data
   that the client imports at load time, so the post-build `--help` smoke test
   raised), or the step never ran (the in-script client publish is skipped when
   activation is deferred, so only the manual step publishes the client).
3. A failed client publish does not stop later release steps unless the
   release makes it a gate. Check that the tag, docs, and other later steps ran
   after a failed publish; report that gap as a release-process defect.
4. Before you open any fix for a named issue, run `git fetch` and search the
   default branch (`git log origin/main -S<symbol>`) and open pull requests
   for that issue. A fix may already have merged; a second one conflicts with
   it and gets closed.
5. After the republish, verify as a user that is not the service owner:
   `login`, `whoami`, `status`. The old client and new scripts can disagree on
   a file name until then. Copy the old file to the new name only as a stopgap,
   and repeat it after every old-client login.

### Stale Live Configuration Artifact Check

Run this check when the deployed tree contains the fix, but live behavior
still uses the old contract.

1. Read the live artifact, not only the release tree. Record its generation,
   timestamp, and content. Compare it with the output of the current producer.
   If the deployed revision contains the fix and the live artifact has the old
   shape, this is deployment lag in a generated artifact, not a code defect.
2. Find the producer and every consumer. A producer fix usually applies only
   when a new artifact is issued. A running consumer reads the artifact once at
   start and keeps that binding. Do not patch the consumer to accept both
   shapes when the supported path is to issue a new artifact.
3. Reissue through the owning account and supported path. The artifact
   directory may be owned by a service account or root that the probe account
   cannot write. Hand off the exact reissue command to that account; do not
   hand-edit the artifact. Preserve an existing identity (for example the CA)
   when the producer supports it.
4. Restart or move every consumer of the artifact, then verify live behavior
   from another host. Check every slot or endpoint, not only the active one.
   Require explicit success for each endpoint, transport verification, and one
   accepted admin command from the non-owner account.

### Degraded Conditions

- No `py-spy` / `strace` permissions for a suspected hang: use
  `/proc/<pid>/wchan` and the fd list; timed `stat` excludes mount stalls.
- Operator-only paths block unprivileged accounts: probe what the account can
  reach and record the permission boundary as the finding, not as a probe
  failure.
- `comet status` unreachable: fall back to the published `status.json` /
  `gateway.json` metadata (mtime and contents) as the liveness signal, and
  mark dependent probe rows as not run, not red.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Admin probe without explicit context | `comet-admin status` with no `--deployment-context` | Resolution failed: the CLI had no deployment binding in that environment | Operator CLIs need an explicit context flag; do not rely on ambient state |
| Client probe with ambient context | `comet smoke` with a stale `COMET_DEPLOYMENT_CONTEXT` inherited from the operator shell | Client resolution followed a retired release path and failed until the variable was unset | Public-client runs start from `env -u COMET_DEPLOYMENT_CONTEXT`; keep the two selector worlds separate |
| Manifest read from a plain copy | Copied a release manifest into a shared temp dir and ran `release show` | The privacy guard refused: manifests require 0700 directories and 0600 files | Stage probe copies with `install -d -m 0700` / `install -m 0600`; never relax the source |
| Context path through `current` symlink | Passed `--deployment-context` under the `.../current/...` symlink | Path-sensitive behavior resolved inconsistently until the canonical path was used | Canonicalize with `readlink -f` once, store it, reuse it for the whole session |
| Fixing the client code for a stale install | Wrote a fix for a client schema error and an old credential file name | The default branch already had both fixes; the installed client was many commits behind because its publish step had failed. The new pull request conflicted with the merged fix and was closed | Compare the deployed build revision with the default branch first; search the branch and open pull requests for the issue before you write code |
| Local test run with a short Slurm limit | Ran the related tests with a 20-minute `srun` limit | The limit expired while `srun` waited for a busy node, so no test ran | Use a limit of 90 minutes or more for a queued CPU-node run |
| Stripped-tree import check with an empty data dir | Pointed the packaged data directory at an empty folder to prove the client imports without control-only data | An unrelated required directory was also missing, so the import failed for the wrong reason | The fake data dir keeps every directory that the client ships and omits only the control-only one |
| Sweep tool with leftover prefix variables | Ran a sibling read-only sweep tool in the same operator shell after an unrelated probe left several reserved-prefix variables set | The tool refused outright: "takes no environment configuration", naming every leftover variable | Before each strict read-only tool in this family, unset every reserved-prefix variable, not only the one the current probe cares about |
| Context file path instead of its name | Passed the deployment-context YAML file path to a sibling tool's `--deployment-context` flag | The tool rejected it: "is not a registered deployment context" | Some tools in the family take the registered context name, not a path to its file; check the flag's own help before reusing a path from another tool |
| Reading 408 as a gateway outage | Classified pool request timeouts as a gateway defect in an early matrix draft | `comet status` showed the gateway up with zero live replicas in that pool; the 408 was designed tempfail semantics | Check gateway liveness and per-pool live counts before classifying any timeout |
| Assumed the release install applied a generated-config fix | Checked only that the deployed tree contained the merged producer fix and reported the route fixed | The live configuration artifact was issued before the fix and had no per-slot port mapping; both slots fell back to the same port and the standby had no route | Compare the live artifact generation and schema with the producer before you claim the fix is live; reissue the artifact through the account that owns it, restart consumers, and verify each slot |
| Tried to repair a stale artifact from the admin account | Requested the change without checking artifact ownership; the artifact tree was owned by the service account and not writable by the administrator account | A code patch does not rewrite an existing artifact, and a permission-denied write cannot repair it | Use the documented producer command as the owning account; if the artifact predates the fix, issue a new generation and restart consumers |
| Classified a production sweep by command-family labels | Treated every leaf in the reviewed read-only mode as byte-for-byte read-only | One allowed case created a private inventory receipt, while some mutation-classified leaves had safe no-option reads | Classify the exact argument vector and its artifacts; disclose evidence writes separately from serving-state reads |
| Used one verdict for CLI behavior and release health | A documented unhealthy status exit was compatible with the sweep contract but could not pass the release health gate | The two checks answered different questions and required different verdicts | Record command-contract success and release health independently; never translate a designed unhealthy response into a healthy lane |
| Called a planned sweep full coverage before execution | Input-dependent reads and production mutations were deferred, so those cases supplied no behavior evidence | The planned full checklist was not a full-ledger pass, and a strict completeness flag would fail the expected deferrals | Publish the pass, failure, deferral, and not-run accounting with the exact unexecuted scope |

## Results & Parameters

### Configuration

Probe skeleton that produced the verified matrix:

```yaml
session_evidence_dir: "<session-dir>"     # raw outputs, results TSV, one report
selectors:
  public_client: "env -u COMET_DEPLOYMENT_CONTEXT <client-shim>"
  operator_clis: "--deployment-context $(readlink -f <context-yaml>)"
boundary:
  forbidden: [submit, cancel, seal, activate, migrate, serve, approve]
  allowed: [status, show, list, validate, diff, whoami, smoke, chat]
manifest_guard:
  probe_dir_mode: "0700"
  manifest_mode: "0600"
scoring:
  green: "all read-only classes behave to contract"
  orange: "degraded with a usable workaround"
  red: "a designed path fails (traceback, refusal, wrong terminal state)"
drift_control: "timestamp every observation; re-probe values a final claim needs"
production_admin_sweep:
  invocation_classes: [state_read, evidence_write, deferred_read, mutation_gated]
  command_contract: "exact argv, exit code, bounded output, and documented refusal shape"
  release_health: "release identity, effective config, runtime registration, and serving evidence"
  coverage: "PASS, FAIL, reasoned SKIP, and NOT RUN stay separate; skips are not passes"
  role_smoke: "group + active identity + granted level + authenticated admin read; no role mutation"
  uncertain_effect: "stop and reconcile status; never retry blindly"
```

### Expected Output

- One results matrix per CLI (green/orange/red per command class) and one per
  release stage, each row bound to saved raw evidence.
- Zero commands from the forbidden list executed; the boundary is checkable
  from the captured command log.
- Every non-green row terminates in a new issue or an evidence comment on an
  existing owner, with the link recorded in the matrix.
- A production admin sweep also has an invocation-effect ledger and separate
  command-contract and release-health verdicts. It names each evidence write,
  deferred input, and mutation-gated case without claiming unexecuted coverage.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| LLM360/comet | m2 production, release v0.2.3 / `69db2296`, 2026-10-22, operator account; client / admin / service matrix plus release-stage review | [notes.md](comet-live-readonly-release-status-probe.notes.md) |
| Managed production deployment | Pre-gate administrator checklist preparation, 2026-12 | Two read-only administrator access probes succeeded. The larger sweep was classified but deliberately did not run. See [notes.md](comet-live-readonly-release-status-probe.notes.md). |

## References

- [LLM360/comet#2878 — `comet-service` group `--help` traceback without a context](https://github.com/LLM360/comet/issues/2878)
- [LLM360/comet#2879 — `comet-admin logs` fails for an operator](https://github.com/LLM360/comet/issues/2879)
- [LLM360/comet#2709 — public client misreports reasoning-consumed responses as gateway errors](https://github.com/LLM360/comet/issues/2709)
- [LLM360/comet#2106 — `--deployment-context` rejects documented `current/` paths; selector friction](https://github.com/LLM360/comet/issues/2106)
- [LLM360/comet#2783 — viewer ingest service cannot authenticate after lane credential rotation; ingest routes 500](https://github.com/LLM360/comet/issues/2783)
- [comet-cli-offline-review-evidence-reporting](comet-cli-offline-review-evidence-reporting.md) — offline counterpart; dedupe and evidence-comment discipline
- [debugging-openai-chat-null-content-reasoning-shape](debugging-openai-chat-null-content-reasoning-shape.md) — the empty-content finding's existing diagnosis
- [gate-pass-with-warning-is-not-confirmation](gate-pass-with-warning-is-not-confirmation.md) — a warn-only gate does not confirm the feature named by its warning
- [verify-access-level-via-operator-audit](verify-access-level-via-operator-audit.md) — read-only proof of an account's authenticated access level
