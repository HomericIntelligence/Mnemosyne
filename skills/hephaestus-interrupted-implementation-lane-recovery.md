---
name: hephaestus-interrupted-implementation-lane-recovery
license: BSD-3-Clause
description: "Recover a Hephaestus automation-loop item whose implementation stopped before first publication (job timeout, external signal, operator stop, a fail-closed host error at the writer boundary, or a commit-claim failure that leaves the worktree dirty). Use when: (1) the summary says RESUMABLE at implementation but the issue has no PR, (2) a relaunch dies at intake with `repository-intake requires a clean tracked tree`, (3) a relaunch dies with `BLOCKED:first_publication_discovery_failed`, (4) the implementation lane keeps changing after the loop exits, (5) an implementer job reached its timeout with forward progress, (6) a run fails closed with `host signing configuration unavailable`, `dirty_direct_claim_failed`, or an `initial implementation` record error after a relaunch, or (7) a run reports `FAIL:dirty_direct_claim_failed` after a long productive implement job and you must decide whether to adopt the preserved lane, or (8) a relaunch fails at the source-workspace writer with `source_workspace_recovery_receipt_invalid`, `source_workspace_legacy_unproven`, or `source_workspace_terminal` and the fail-closed chain ends in `creation_failure=writer_transition` after intake reconciliation, and operator source-workspace ownership evidence is required before relaunch, or (9) an implementer job reaches its full timeout with a clean lane, zero commits, and no model request in the agent server log."
category: tooling
date: 2026-12-04
version: "1.4.0"
user-invocable: false
verification: verified-live
tags:
  - hephaestus-automation
  - automation-loop
  - implementation-lane
  - first-publication
  - run-nonce
  - goal-continuation
  - dirty-direct-claim
  - zombie-session
  - intake-recovery
  - worktree
  - recovery
  - opencode
  - signing-config
  - dirty-direct-claim
  - rebase-flag
  - zero-progress-timeout
  - no-model-request
  - stalled-session
  - manual-probe
---

# Hephaestus Interrupted Implementation-Lane Recovery

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-13 |
| **Objective** | Recover an issue item that the automation loop interrupted during implementation, before any PR existed, so a fresh run converges instead of dying in intake, discovery, or at the rebase-writer boundary. |
| **Outcome** | Operational. With the lane work preserved, the zombie agent session interrupted, and the durable records disposed in the correct order, each fresh run re-entered implementation and ran to its next budget decision. A fail-closed host-error chain (signing, claim, record, history) also recovered in five runs, ending in a claimed implement job. |
| **Verification** | verified-live: five interrupted implementer jobs on one issue recovered across ~10 loop runs, plus a five-run fail-closed writer-boundary chain on a second issue; every signature below reproduced against the live intake. See [notes](hephaestus-interrupted-implementation-lane-recovery.notes.md). |

## When to Use

- The automation loop stopped an issue during implementation (job timeout, external signal,
  operator stop) and the issue has no PR yet.
- The summary says `RESUMABLE at implementation` and you must decide what the next run can reuse.
- A relaunch dies at intake with `repository-intake requires a clean tracked tree`
  (`FAIL:clone exhausted`), or with `BLOCKED:first_publication_discovery_failed` after a clean intake.
- Lane files keep changing, or a lane session stays in the agent-runtime active list, after the
  loop process exited — an implementer zombie session is writing between your recovery steps.
- An implementer job reached its timeout with verified forward progress and you must size the
  relaunch budget.
- An implementer job reached its full timeout with zero forward progress: the lane is clean, the
  lane head did not advance, and the agent server log shows no model request for the run.
- A first-publication discovery failure shows `pending rebase directory permissions are unsafe`
  or a lane self-poisons on its own agent state files.
- The loop dies at the rebase writer after plan-go with `FAIL:host signing configuration
  unavailable` — the writer needs a signing identity the host has not declared globally.
- You discarded the FAIL-preserved lane worktree with the summary's `git worktree remove --force`
  instruction while its lane receipt remains, and the next run dies in seconds with
  `FAIL:dirty_direct_claim_failed`.
- The writer fails with `initial implementation record does not match` and, after you archive the
  stale start record, with `initial implementation history is unknown; use --rebase to continue`.
- The summary reports `FAIL:dirty_direct_claim_failed` after a long productive implement job, and
  you must decide whether to adopt, finish, or dispose the preserved lane.

## Core rule: a pre-PR implementation lane cannot resume across runs

Each `hephaestus-automation-loop` run generates a fresh `run_nonce = uuid.uuid4().hex`
(`coordinator_sources.py`). For a direct item with no existing PR, the coordinator derives the
item branch as `<issue>-auto-impl-direct-<run_nonce>` and durable records bind to it. The
first-publication pre-intent check compares that bound branch and fails closed with
`ValueError("The first-publication source branch changed.")`; the summary shows
`BLOCKED:first_publication_discovery_failed`.

Consequences:

- The summary disposition `RESUMABLE at implementation` is nominal for a pre-PR item. The loop
  preserves the lane and records, but no future run can bind to them.
- A clean lane with `HEAD` equal to the receipt revision is NOT enough; a new run always has a
  new nonce. Do not spend a run attempt to discover this.
- Renaming a branch or editing records to mimic the old nonce is out of bounds; the pre-intent
  path also checks start-identity and revision records.
- Once a PR exists for the issue, this rule does not apply: discovery binds by PR instead of by
  nonce branch. Use the branch-sync guidance in
  [hephaestus-automation-loop-branch-sync-drive-green](hephaestus-automation-loop-branch-sync-drive-green.md)
  for that case.

The same nonce binding surfaces differently when a run was stopped by a fail-closed host error
before the implementer wrote any commit. The fresh run cuts a new nonce branch and re-registers
the lane receipt (its generation advances), so the failure surfaces at the rebase writer —
`initial implementation record does not match` while a stale pending start record still names the
old nonce branch, then `initial implementation history is unknown; use --rebase to continue`
once that record is archived — and never reaches first-publication discovery. The writer boundary
is also where the host signing gate applies, before any writer work runs.

## Signature table: identify the block first

| # | Signature | Cause | Action |
| --- | --------- | ----- | ------ |
| 1 | Lane files change after the run summary prints; `<agent-api>/session/active` lists a session whose directory ends with the lane name | The implementer agent session outlives its job (timeout and external signal both reproduce) and keeps writing into the lane | Interrupt that session with `POST /api/session/<id>/interrupt`; confirm it leaves the active list. Never kill the shared agent serve daemon; other runs share it. Filter sessions by lane directory, never by recency alone |
| 1b | The writer session is absent from the process list, but lane files change and session records show recent turns — or show goal-tool calls (`get_goal`, `update_goal_plan`) | A session attached to an open goal resumes itself through goal auto-continuation; no external runner process is required, so a process-name search finds nothing and the writer looks dead | Do not interrupt it. Classify it as an active writer, confirm its commits, and adopt its preserved lane (signature 9). Only an unproductive or conflicting goal-bound writer gets interrupted |
| 2 | Relaunch dies fast at intake: `FAIL:clone exhausted ... repository-intake requires a clean tracked tree; preserve the tracked changes in <lane>, then commit or stash them` | Intake scans every registered worktree fail-closed; one dirty lane aborts the run before issue processing | Clean the lane (step P3) and relaunch |
| 3 | Relaunch dies with `BLOCKED:first_publication_discovery_failed` after a clean intake | Stale durable records from the interrupted run bind the old nonce; the new run's nonce differs | Full record disposition (step P4), then relaunch |
| 4 | Discovery fails with `pending rebase directory permissions are unsafe` | The clone common dir (`.git`) or the source-workspaces state dir is group-writable; ownership checks require owner-only write | `chmod 755` the clone common dir and the source-workspaces dir |
| 5 | Discovery fails after lane creation because a `git status` inside the lane shows its own state files | The run's state dir (`DEFAULT_STATE_DIR`, for example `build/`) can be created inside the lane and self-poison the cleanliness check | Add the state path (for example `/build/`) to the clone common dir `info/exclude` |
| 6 | Run dies at the rebase writer after plan-go: `FAIL:host signing configuration unavailable`, right after lane creation | The pipeline builds the writer's controlled signing environment from `git config --global` only; a repo-local identity is invisible, and any missing key, non-`ssh` `gpg.format`, or invalid key path fails closed before writer work | Declare `user.name`, `user.email`, `gpg.format=ssh`, and `user.signingkey` in the host-global git config. The key must be an absolute, non-symlink, regular file whose mode has no group/other write bits, and it must sign without a passphrase prompt. The general headless setup recipe lives in [git-commit-signing-failures-and-setup](git-commit-signing-failures-and-setup.md) |
| 7 | Relaunch dies in seconds with `FAIL:dirty_direct_claim_failed` at `claim_dirty_direct_continuation` | The previous FAIL was handled with only the summary's discard instruction (`git worktree remove --force` on the preserved lane); the lane receipt still records the path, and the claim probe's `git status` on the missing path raises | Restore a clean worktree at the exact receipt path, on the receipt branch, at the receipt revision; the probe then reports not-applicable and a fresh lane forms. Otherwise dispose the worktree AND its records together. Never remove the worktree alone |
| 8 | Writer fails with `initial implementation record does not match`; after the stale pending record is archived, it fails with `initial implementation history is unknown; use --rebase to continue` | The fresh run cut a new nonce branch and advanced the receipt generation, while `*-implementation-start.pending.json` still names the previous run's branch and base revision; the writer compares identity fields fail-closed | Archive only the stale start records that still bind the old nonce (`<issue>-implementation-start.pending.json` and, if present, `<issue>-implementation-start.reservation.json`); keep the fresh-generation `<issue>-impl.json` receipt; relaunch with `--rebase` — the flag the error names — so the writer records a start on the current generation |
| 9 | The summary reports `FAIL:dirty_direct_claim_failed` with `dirty direct pending scope changed`, after the implementer ran far longer than the default budget and left a dirty lane | The consume step re-validates the plan's pending scope against the dirty lane; a writer edit outside the plan's allowed paths changes that scope, so the claim fails closed and no commit is made | Do not relaunch to re-earn the same work. Review the dirty diff against the plan, confirm the files match it, commit the preserved work as a signed checkpoint, and continue the remaining plan steps yourself. Record each out-of-scope file as a deviation in the PR body |
| 10 | Relaunch fails at the source-workspace writer after intake reconciliation with `source_workspace_recovery_receipt_invalid`, `source_workspace_legacy_unproven`, or `source_workspace_terminal`, ending in `creation_failure=writer_transition` | Intake was reconciled (for example, a missing detached intake worktree was restored at the recorded receipt revision) but the source-workspace state still fails closed before writer work | Preserve the intake worktree, the source-workspace records, and operator source-workspace ownership evidence; complete source-workspace ownership recovery before relaunch. Do not delete receipts or force state past a fail-closed source-workspace gate |
| 11 | An implementer job runs to its full timeout and exits with a clean lane and no commit; the agent server log for the run shows the process start and shutdown but no session creation, model request, message, or tool call; a manual one-line prompt in the same lane answers immediately | The spawned session never reached the model. This is not a budget shortfall: more wall-clock time cannot produce work. Gateway congestion, an admission wait, or an agent-runtime stall can produce the same empty window | Do not raise `--implementer-timeout`. Prove the model path with a manual prompt in the lane, then implement the approved plan directly, or dispose the lane and its records and relaunch. A relaunch can repeat the stall; the manual prompt is the evidence that the model itself is healthy |

## Verified Workflow

### Quick reference: disposition sequence

```bash
# P1. Interrupt the surviving implementer session (signature 1), then verify:
POST /api/session/<lane-session-id>/interrupt
GET  /api/session/active            # confirm the lane session is gone

# P2. Preserve the interrupted work. Preferred: a signed WIP commit on the lane's
#     nonce branch; the retained branch keeps the commit reachable after lane removal.
git -C <lane> add -A && git -C <lane> commit -s -m "wip: interrupted implementer round"
#    Fallback for small remnants: a stash survives worktree removal (refs/stash lives
#    in the common dir).
git -C <lane> stash push -u -m "interrupted implementer round"

# P3. Leave the lane pristine for intake:
git -C <lane> status --porcelain    # must print nothing

# P4. Archive, then remove the durable records in
#     <clone-common-dir>/hephaestus-source-workspaces/ :
#       <issue>-impl.json                      (receipt)
#       <issue>-implementation-start.json
#       <issue>-implementation-start.pending.json
#       <issue>-implementation-start.reservation.json
#       pending-rebases/<issue>*
#       <issue>-impl-terminal.json             (only if present)
#     Move them to an archive directory; never delete them.

# P5. Remove the lane worktree:
git -C <clone> worktree remove --force <lane>

# P5-variant (lane worktree was already discarded; receipts kept — signature 7):
#     Restore the lane at its receipt identity FIRST:
git -C <clone> worktree add --force <lane-path> <receipt-branch>   # branch pinned at receipt revision

# P4-variant (zero-commit FAIL lane; the fresh run already advanced the receipt
#             generation — signature 8): archive ONLY the stale start records that
#             still bind the old nonce:
#       <issue>-implementation-start.pending.json
#       <issue>-implementation-start.reservation.json   (if present)
#     Keep the fresh <issue>-impl.json receipt, then relaunch with --rebase.

# P6. Probe GitHub GraphQL budget with a real call before relaunch:
gh label list --limit 1 --json name --jq '.[0].name' -R <user>/<repo>
#     (the REST rate_limit endpoint reports a GraphQL remainder that the enforcement
#      counters do not honor; only a real query is authoritative)

# P7. Relaunch the loop for the issue. Expect this sequence:
#     intake OK -> lane created -> discovery OK -> rebase writer -> implement job claimed
```

### Suggested approach

1. Classify the item first: does a PR exist for the issue? If yes, follow the PR-bound branch-sync
   guidance instead; the nonce rule applies only to the pre-publication window.
2. Handle the zombie session BEFORE any stash, commit, or disposal step. A live implementer keeps
   writing between your steps and re-poisons the lane. First classify it: a **goal-bound** session is
   an active writer that is still delivering, not a zombie (signature 1b). Interrupt only a writer
   that is unproductive, contradicts the plan, or competes with your own edits.
3. Never author into a lane that an active writer owns. Two writers on one tree overwrite each
   other's files and diverge on interfaces. Confirm ownership by mtime sampling and session records,
   then either supervise passively or adopt the lane after the writer stops committing.
4. Size the relaunch budget from evidence, not from the failure alone. When the interrupted
   implementer made verified forward progress at its deadline (transcript activity plus changed
   files), the constraint is budget, not correctness: raise `-implementer-timeout` and retry.
   The ~1200 s default is far too small for a thinking model on a large issue; doubling per
   observed timeout with progress is a workable rule.
   A timeout with **zero** progress is not a budget case. If the lane is clean and the agent server
   log has no model request for the run, do not double the budget; diagnose the empty session
   window and implement from the approved plan (signature 11).
5. Keep every interrupted round's preservation commit on its nonce branch. The stale branches are
   harmless, and each round's work stays reachable for review or cherry-pick.
6. Never patch the automation source to "fix" resumability. The nonce binding is an intentional
   fail-closed identity guard; the operator-side disposition exists because resume is not offered.
7. Handle a host signing FAIL (signature 6) before any state work: the controlled writer
   environment reads the host-global git config exclusively, so declaring the identity at repo
   level changes nothing for the loop.
8. Treat lane disposal as all-or-nothing across the worktree and its durable records (signature
   7): remove both, or keep both. A receipt that references a deleted path is poison, not state.
9. Let the run name its own recovery flag: when the writer error ends with `use --rebase to
   continue` (signature 8), relaunch with `--rebase` rather than guessing at record surgery.
10. When intake rejects a **state directory** once you have normalized permissions, check the gate
    before changing the mode again. Ownership gates differ per object class: a clone common dir
    needs owner-write through a shared group (`0755`), while a private state parent, state dir, and
    receipt must be owner-only (`0700`/`0600`). Blanket normalization in one direction fails the
    other class. Read the gate condition in the package source before each `chmod`.

11. When the writer fails at the source-workspace layer after intake reconciliation, treat the source-workspace ledger and the intake path as the recovery boundary: preserve both, restore a missing detached intake worktree at the recorded receipt revision when intact, and obtain operator source-workspace ownership evidence for the transition before relaunch. Relaunch only after the source-workspace writer transition completes; never delete receipts or force state past a fail-closed source-workspace gate.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Immediate relaunch after an operator stop | New run while the lane still held zombie-written paths | Intake died with `FAIL:clone` (signature 2) before any issue work | Clean every registered worktree before relaunch |
| Clean-lane resume attempt | Lane stashed, `HEAD` equal to the receipt revision, records retained | Died at `BLOCKED:first_publication_discovery_failed` (signature 3) | The nonce binding defeats resume even in the cleanest lane state; dispose the records |
| WIP commit without record disposal | Lane content committed, lane and records retained | Next run died again in first-publication pre-intent | Preservation is not enough; the durable records must move out of the state dir |
| Waiting out a zombie session | Expected the implementer session to end after the loop exited | The session stayed active and kept writing; it only stopped on an explicit interrupt call | An agent job timeout does not stop the underlying model session; interrupt it by API |
| Trusting the REST budget probe | `gh api rate_limit` reported large GraphQL remainder during a contention window | Enforcement-side GraphQL calls were rejected; probes that matter failed | Probe the budget with a real GraphQL call (signature in P6); REST remainder is stale under multi-run contention |
| Relaunch with repo-local signing identity only | The identity and SSH key were configured repo-locally on the host | The writer's controlled env is built from `git config --global` only; the run died at the rebase writer with `host signing configuration unavailable` after plan-go (signature 6) | Declare the signing identity host-globally before any loop run that can reach implementation |
| Discard half of the disposition after a FAIL | Followed only the summary's `git worktree remove --force` discard hint; receipts stayed in the state dir | The next run's claim probe raised on the missing path and died in seconds with `dirty_direct_claim_failed` (signature 7) | Remove the worktree and its records together, or keep both; restore a discarded worktree at the receipt identity before relaunch |
| Rerun without the named flag after archiving records | Archived the stale pending start record and relaunched unchanged | The writer failed with `initial implementation history is unknown; use --rebase to continue` (signature 8) | The error text names the recovery flag; rerun with `--rebase` instead of further record surgery |
| Raised the implementer timeout after a zero-edit timeout | The first no-edit run ended at its default budget; the relaunch used a doubled budget and an explicit `--implementer-timeout` | The second run produced no edits and consumed the full hour; the agent server log held only the process start and the shutdown, and a manual prompt in the same lane answered in under one second | A no-progress timeout is not a budget problem. Prove whether the session reached the model before you spend another run (signature 11) |

| Treated a goal-bound writer as a zombie by process name | Searched the process list for the writer by name and session id; found nothing, concluded the writer was dead, and adopted the lane by writing files into it | The writer was alive under goal auto-continuation and kept editing the same files; my drafts were overwritten mid-step and the interfaces diverged | Sample lane mtimes and session records instead of searching processes; adopt only after the writer stops committing (signature 1b) |
| Recreated a missing intake worktree after a source-workspace writer FAIL | Restored the detached intake worktree at the recorded receipt revision after intake reconciliation, then relaunched | The run still failed at the source-workspace writer with `source_workspace_recovery_receipt_invalid` / `source_workspace_legacy_unproven` / `source_workspace_terminal` and `creation_failure=writer_transition` | Intake restore is necessary but not sufficient; source-workspace ownership recovery is required before the writer can proceed |
| Normalized every intake directory to one mode | Applied a blanket `chmod 755` to make the group-writable gate pass | The next gate required an owner-only private state dir and receipt, so the run failed again in seconds | Read each gate's condition and set the mode per object class (step 10) |

## Results & Parameters

### Configuration

- Budget escalation on observed timeout-with-progress: `--implementer-timeout 5400 -> 7200 -> 14400`;
  plumb the same reasoning through `--planner-timeout 5400` / `--reviewer-timeout 3600` for thinking models.

### Host-global signing declaration (signature 6)

```text
git config --global user.name '<name>'
git config --global user.email '<numeric-id>+<login>@users.noreply.github.com'
git config --global gpg.format ssh
git config --global user.signingkey <absolute key path>
```

The pipeline validates the declared identity: `gpg.format` must equal `ssh`, and `user.signingkey`
must resolve to an absolute, non-symlink, regular file whose mode contains no group or other write
bits. The key must complete signing without a passphrase prompt; a headless writer cannot answer
one. The pipeline injects `commit.gpgsign=true` and a trusted `gpg.ssh.program` per job.

### `--rebase` recovery flag (signature 8)

`--rebase` re-bases each selected issue worktree against the base-branch head and continues the
queue. Use it when the writer reports unknown initial history; it pairs with archiving stale
nonce-bound start records, not with deleting lane receipts.

### Zero-progress timeout check (signature 11)

```bash
# The lane must be clean and its head unchanged.
git -C <lane> status --porcelain
git -C <lane> rev-parse HEAD

# The run window in the agent server log must contain no session or model event.
grep -E "session|model|message|tool" <agent-server-log> | grep "<run-window-marker>"

# Prove the model path in the same lane.
timeout 180 <agent-cli> run --model <provider/model> "Reply with exactly: OK"
```

An immediate `OK` excludes a model outage. An empty log window confirms that the spawned session
never reached the model. Do not relaunch the same job unchanged.

### Expected Output

- A disposed item's next run prints, in order: intake preparation, worktree creation,
  `discover_pending_rebase`, rebase writer, advise job, implement job — with no intake or
  discovery failure.
- The implementer now has a full fresh budget; an item that made progress before should reach
  commit+push or a verdict before the raised timeout.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Hephaestus automation loop + one target repository | One issue recovered through five interrupted implementer rounds (two job timeouts, two external signals, one operator stop) | [notes.md](hephaestus-interrupted-implementation-lane-recovery.notes.md) |
| Hephaestus automation loop + one target repository | A second issue recovered from a five-run fail-closed chain: signing gate, discarded-worktree claim failure, stale start record, unknown history, then a claimed implement job | [notes.md](hephaestus-interrupted-implementation-lane-recovery.notes.md) |

| Hephaestus automation loop + one target repository | A third issue reached a merged PR after the run reported `FAIL:dirty_direct_claim_failed`; the preserved lane was adopted, and the goal-bound writer was found to be still delivering in the same tree | [notes.md](hephaestus-interrupted-implementation-lane-recovery.notes.md) |
| Hephaestus automation loop + one target repository | Two issues each spent a full implementer timeout with a clean lane, zero commits, and an agent server log window that held only process start and shutdown; a manual prompt in the same lane answered in about one second, and one item was implemented directly from its approved plan | [notes.md](hephaestus-interrupted-implementation-lane-recovery.notes.md) |

## References

- [hephaestus-loop-unconfigured-host-operation](hephaestus-loop-unconfigured-host-operation.md) —
  layered host repair and intake-cleanliness recovery after crashes; this skill adds the
  implementation-stage nonce binding, the zombie-session interrupt, and the record disposition.
- [hephaestus-automation-loop-branch-sync-drive-green](hephaestus-automation-loop-branch-sync-drive-green.md) —
  branch/worktree inspection and PR-bound recovery once publication has occurred.
- [automation-loop-log-driven-layered-debug](automation-loop-log-driven-layered-debug.md) — the
  log-signature-at-stage-boundary methodology used to isolate each signature above.
- [git-commit-signing-failures-and-setup](git-commit-signing-failures-and-setup.md) — the general
  headless SSH signing setup and failure catalog that signature 6 cross-references; this skill adds
  only the loop-specific host-global gate.
