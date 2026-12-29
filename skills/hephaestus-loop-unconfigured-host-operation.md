---
name: hephaestus-loop-unconfigured-host-operation
description: "Bring up the Hephaestus plan/review issue loop on a host without prepared automation configuration. Use when: (1) hephaestus-plan-issues or hephaestus-implement-issue exits fast with intake, preflight, or agent errors on an unfamiliar machine, (2) the Claude CLI reports \"Not logged in\" against a self-hosted gateway after configuration, (3) planner or reviewer jobs die with timeout, a missing verdict, or empty output, (4) an interrupted run left the intake worktree dirty and the loop refuses to start, (5) intake rejects the checkout before any network call because its .git common directory is group-writable, (6) the implement lane stops with a source_workspace_terminal record asking for manual recovery although intake state is healthy, (7) implementation lanes fail with BLOCKED:first_publication_discovery_failed because the loop's own intake created the source-workspaces directory group-writable (mode 0775) under the launcher umask, (8) checkout preparation reports the repository-intake receipt and worktree registration do not match, (9) plan discovery fails with comment_journal_read_error, implementation_plan_scope_unavailable, or a zero-second GitHub throttle deadline, (10) the loop exits 0 with no work on an owner-qualified repository, (11) a fresh remote clone into a new projects directory times out on shared storage, (12) implementer jobs fail in seconds because the provider refuses free-tier models for this network, or (13) a --dry-run reports planning-routed items as poisoned for a missing captured full revision without any agent job, or (14) a multi-worker pass fails on repository lock files or with only a generic worker exit code, or (15) all provider probes report unauthenticated while the CLIs start, or (16) checkout preparation fails with repository_intake_in_use because another loop run holds the intake lease, or (17) every admitted item ends FAIL:athena_advise_failed:mnemosyne_binding on a dirty knowledge checkout with zero agent jobs."
category: tooling
date: 2026-12-29
version: "1.10.0"
user-invocable: false
verification: verified
tags:
  - hephaestus-automation
  - plan-review-loop
  - host-bring-up
  - claude-cli
  - codex-cli
  - opencode
  - gateway
  - anthropic-messages-api
  - path-shim
  - bearer-auth
  - intake-recovery
  - intake-receipt-registration
  - intake-git-mode
  - source-workspace-terminal
  - session-reset
  - prompt-overlay
  - thinking-model
  - timeout
  - umask
  - github-throttle
  - shared-storage
  - clone-timeout
  - projects-dir
  - provider-auth
  - free-tier
  - dry-run-poison
  - tilde-path
  - intake-lease
  - advise-binding
---

# Hephaestus Loop on an Unconfigured Host: Layered Host-Commons Repair

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-10-08 |
| **Objective** | Run `hephaestus-plan-issues` end to end (plan published, reviewer verdict, amend cycle entered) on a cluster host with no prepared automation backend, fixing only the host, never the automation codebase. |
| **Outcome** | Completed. After seven host layers were repaired in order and twenty-two host/session failures diagnosed by signature, the loop published a plan, passed three amend-cited review rounds, and recorded a **GO verdict** (`state:plan-go`, disposition `pass`); zero automation sources were patched. |
| **Verification** | verified-live: runs r1–r21 on one GitHub issue; the final run completed three review rounds on the opencode backend in ~73 minutes with five agent jobs and no reviewer errors. Later waves verified row-18 recovery. See [notes](hephaestus-loop-unconfigured-host-operation.notes.md). |

## When to Use

- Running `hephaestus-plan-issues` or `hephaestus-implement-issue` on a machine without operator configuration; runs exit within seconds or minutes with intake, preflight, or agent-launch errors.
- The Claude CLI answers `Not logged in · Please run /login` against a self-hosted gateway although credentials are configured, or `claude auth status` exits 0 with `loggedIn` false.
- Choosing an agent backend (claude, codex, opencode, pi) when the host CLI stack or gateway protocol does not match what the adapter emits.
- Planner or reviewer jobs fail with `job failed: timeout`, end without a verdict (`reviewer error`), or return empty output after resume.
- A killed or crashed run left the intake worktree dirty and the next run refuses to start.
- Checkout preparation fails before any network call: the target repository's `.git` common directory permissions are unsafe (mode 0775) and ask for `chmod 755`.
- Implementation lanes fail closed minutes after intake completes: `first-publication discovery failed: The pending rebase directory permissions are unsafe ... (mode 0775)`, the summary shows `BLOCKED:first_publication_discovery_failed`, and the named directory is one the loop created.
- Checkout preparation fails with `repository-intake receipt and worktree registration do not match`; the receipt names an intake worktree absent from disk and Git registration.
- An unattended multi-worker pass fails items on repository lock files, times out on the initial repository copy, or reports only a generic worker exit code.
- Plan discovery fails with `comment_journal_read_error`, `implementation_plan_scope_unavailable`, or `Command 'GitHub throttle deadline' timed out after 0 seconds`, although the GitHub account quota is healthy.
- Every provider probe reports unauthenticated while each CLI starts: a literal tilde PATH entry hides the binaries from discovery.
- Checkout preparation fails both clone attempts with `repository_intake_in_use`; another loop run holds the intake lease on this checkout.
- Every admitted item fails `FAIL:athena_advise_failed:mnemosyne_binding` with `dirty Mnemosyne checkout`; zero agent jobs run.

## Verified Workflow

### Quick Reference

Repair host-commons in this dependency order; diagnose by signature, fix the host, rerun, and take the next signature from the log:

```text
L1 agent backend   CLI can authenticate and print-answer through the gateway
L2 launch cwd      scratch directory; run journals are cwd-relative
L3 tool versions   git >= 2.36, real gh binary, no stale repo git config
L4 intake state    reconcile legacy state; clean lane worktrees after crashes
L5 run budgets     planner/reviewer timeouts sized for thinking-model latency
L6 prompt contract overlay sets tool scope, bounded inspection, mandatory verdict
L7 session reset   archive the transcript to force create-mode on degradation
```

### Layer table: signature, cause, fix

| # | Signature in the log or CLI | Cause | Host fix |
| - | --------------------------- | ----- | -------- |
| 1 | claude `-p` prints `Not logged in · Please run /login`; `auth status` exits 0 but `loggedIn:false` | The CLI (2.1.x observed) gates print mode on `ANTHROPIC_*` in the **process environment**; the `env` block of `settings.json` satisfies `auth status` only | Run the CLI through a PATH **shim** that exports `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` before `exec`. Read the token from a 0600 key file **at run time**; never write it into the shim. Automation builders strip `ANTHROPIC_*` from children, so a launcher export survives only inside a wrapper binary |
| 2 | Gateway answers `invalid or missing API key` | Token was sent as `x-api-key`; the gateway accepts Bearer only | Use `ANTHROPIC_AUTH_TOKEN` (sent as `Authorization: Bearer`), never `ANTHROPIC_API_KEY` (sent as `x-api-key`). Probe with `curl` before involving the CLI |
| 3 | codex exits after provider setup: chat-only endpoint, or asks for the Responses API | codex (0.160.x) requires `/v1/responses` for the served models; the gateway exposes `/v1/messages` only | Do not select codex for a Messages-only gateway. Probe `POST /v1/responses`; a 404 settles the backend choice without adapter debugging |
| 4 | opencode preflight fails; emitted flags absent from `opencode --help`; or auth probe reports `installed but not authenticated`; or every backend reports `unauthenticated` while each CLI starts | (a) old revisions: v1 adapter against a v2 CLI that removed `--dir`, `--variant`, `--pure`, `providers list`; (b) current: `--agent opencode` probes the removed `providers list`; (c) a literal tilde PATH entry (quoted startup-file tilde leaves `~/.opencode/bin` literal) hides the binary from `shutil.which`, so discovery drops both opencode lanes before any probe | (a) Old revisions: an `opencode` PATH shim that **translates argv** (mapping in notes); v2's stdin prompt and `--format json` stream stay parser-compatible. (b) Current revisions: select `--agent opencode2`, the native v2 lane (`opencode --version`, `--model provider/model[#effort]`); no shim. (c) Export an expanded PATH in the launcher (`$HOME/...` per tilde entry), repair the startup-file quoting, and confirm with `which <cli>` plus a byte-exact PATH dump (`tr` + `cat -A`). |
| 5 | First agent call hangs >60 s with no error; catalog lists the model | Deployment is served but cold or stopped | Probe each candidate model with a short prompt, small `max_tokens`, and a timeout (45–60 s) **before** choosing it. A listing in `GET /v1/models` does not imply the deployment answers |
| 6 | Intake validation fails and the run journal shows self-referential paths | Run journals are relative to the launch cwd; launching from a reused directory lets one run poison the next run's validation | Always launch from an empty scratch directory dedicated to the loop |
| 7 | Intake or worktree step errors on `worktree list` output (`error: unknown switch 'z'`, exit 129 on 2.34.1); or worktree steps fail as `SourceWorkspaceError: source workspace registration changed`. On current pipeline-era code the same cause shows only as `worktree job failed: source_workspace_terminal`, `FAIL:source_workspace_recovery_receipt_invalid ... creation_failure=writer_transition`, and a durable `<checkout>/.git/hephaestus-source-workspaces/<issue>-impl-terminal.json` record with `outcome: manual_recovery_required` | System git too old for `git worktree list --porcelain -z` (needs >= 2.36); the registration check cannot enumerate worktrees and misreads a valid receipt. The masked variant omits the inner `CalledProcessError` (exit 129), so its generic cause text points to state repair, not the toolchain | Put a newer git early on PATH (a package-manager env is enough); confirm `git worktree list --porcelain -z` exits 0 before each launch. Worktree enumeration resolves `git` through the launcher PATH, so a newer git in a trusted discovery root does not help; its bin directory must lead PATH |
| 8 | `gh` rejected despite `--gh-extra-path-root`; or checkout preparation reports `required GitHub executable is unavailable; pass --gh-extra-path-root ROOT when ROOT/bin/gh is the intended installation` | gh is user-installed outside the system locations, or only a symlink is offered: real binaries only, and a symlink that escapes the extra root is refused | Resolve symlinks and point the extra path root at the directory that holds the real binary (for example the parent of a user-installed `bin/gh`) |
| 9 | Intake validation fails before any network call; repo-local git config references missing files | Stale repository config (`core.excludesFile`, hooks paths) survives checkouts | Inspect `git config --local --list` on the target checkout; remove entries that point at nonexistent paths |
| 10 | Next run refuses to start: `legacy/conflicting state requires manual reconciliation` | Intake state names (`.automation-state`, `.issue_implementer`) exist outside the intake layout | **Move** the durable state into the intake destination worktree; never delete it |
| 11 | After a kill or crash, intake validation reports a dirty worktree | Lane worktrees and `build/` artifacts remain inside the intake worktree | Recover: record `git status` for evidence, `git worktree remove --force` for nested lane worktrees, delete the intake worktree's `build/`; confirm the receipt revision is unchanged |
| 12 | Planner fails `job failed: timeout` at the default budget | Default planner timeout (~1200 s) is too small for a thinking model with ~10 s per request and multi-minute thinking turns | Raise `--planner-timeout` (5400 s observed) and `--reviewer-timeout` (3600 s) for thinking models |
| 13 | Reviewer ends with `reviewer error`; transcript shows many denied `Bash` calls, or exhaustive full-file Reads, and no verdict | The review sandbox allows only `Read,Glob,Grep`; a model that ignores denial feedback spirals, and exhaustive inspection can die without a verdict | Add a `--prompt-dir` overlay: (a) a tool contract (name allowed tools, require continuing after a denial), (b) bounded inspection (grep before full reads, stop at ~40 calls), (c) a mandatory final verdict line. The overlay shadows one template; other prompts fall through |
| 14 | After resume, the session answers with empty turns or the synthetic line `No response requested.`; `stop_reason:stop_sequence`; or the run stops with `review-session-lost: reviewer tool or model changed; reset the review session` | Long resumed conversations can degrade through an Anthropic-Messages bridge gateway; create-mode sessions stay healthy. The review journal refuses to reuse a session across a backend or model switch | Degradation: archive the session transcript JSONL (in the CLI's per-cwd project store); the adapter resumes by transcript presence and creates a fresh session when it is missing. Tool-change guard: pass `--reset-plan-review-session` and restore `state:needs-plan` if the guard also published `state:plan-blocked`; the next run starts a fresh cycle |
| 15 | Pipeline summary shows `blocked` with "The proposed plan is empty" right after an amend | The amend produced unchanged or empty text; publication requires a change | Find the cause upstream (usually signature 13 or 14); move the issue label back to `state:needs-plan` as the blocked comment instructs, and rerun |
| 16 | Checkout preparation fails before any network call: `repository-intake Git common directory permissions are unsafe: <path>/.git (mode 0775); run: chmod 755 <path>/.git, or re-clone with umask 022, then rerun` | The target checkout's `.git` carries group-write bits (for example a clone made under umask 0002); intake accepts no mode wider than 0755 | Run `chmod 755 <path>/.git` on the target checkout; 0755 passes the intake check. Re-clone under umask 022 for a durable fix. This repairs the target checkout only; never patch the intake source |
| 17 | Implementation lanes fail closed just after intake completes: `first publication discovery failed for issue <n>: ValueError("The pending rebase directory permissions are unsafe: <projects-dir>/<repo>/.git/hephaestus-source-workspaces (mode 0775)")`, the summary records `BLOCKED:first_publication_discovery_failed`, and intake can also warn that the source-workspaces directory is group-writable | The launcher ran under umask 002, so the loop's intake created the source-workspaces directory with group-write bits; first-publication discovery accepts no mode wider than 0755 | Prevention: launch under `umask 022` (set it in the launch script), so intake creates mode-0755 directories. Mid-run recovery: run `chmod 755` or `chmod go-w` on the named directory and each group-writable parent the intake warns about; the mode holds for the rest of the run and blocked lanes can run again. Row 16 repairs an existing checkout; this row repairs a loop-created directory |
| 18 | Checkout preparation exhausts its clone attempts before any agent job: `repository-intake receipt and worktree registration do not match` | The receipt names an intake worktree absent from disk and `git worktree list --porcelain`; receipt and Git registration no longer describe the same intake | For a new run with no unique worker state, record the receipt and registration evidence, inspect active loop item scopes to prevent duplicate work, and launch with a new empty `--projects-dir`. Preserve the stale receipt and shared Git state; do not edit receipts, prune state, or patch automation. If an interrupted run has unique worker output, salvage it first |
| 19 | Plan discovery ends with `comment_journal_read_error` or `implementation_plan_scope_unavailable`; the inner error is `Command 'GitHub throttle deadline' timed out after 0 seconds`; account quota remains healthy | A local cross-process token bucket can be empty while account quota is healthy; the caller deadline expires before the refill rate supplies a token. This does not prove account throttling or a shared-filesystem lock wait | Inspect the effective rate, burst, bucket tokens, and caller deadline. Reproduce with an isolated node-local bucket before changing account quota. Size the shared rate and burst to the intended budget and worker count. Do not relocate agent-wide `TMPDIR` without tracing its sandbox consumers. If the production bucket uses `flock` on shared storage, record a separate state-owner defect; a rate change does not make that lock safe |
| 20 | The loop ends with exit code 0 and no work: `GitHub returned HTTP 404 for <owner>/<owner>/<repo>`, issue labels and PRs unchanged | `--repos` takes **bare** repository names and resolves the owner separately (`--org`, or the detected current owner). An owner-qualified `owner/repo` is prefixed again, so the repository check fails; the CLI still exits 0 | Pass `--org <owner> --repos <repo> --projects-dir <parent-of-checkout>`. Judge a run by the log tail and label, PR, and issue changes, not the exit code. A rate-limit stop (`HTTP 403 API rate limit exceeded`) also exits 0 after partial work: read the reset time with `gh api rate_limit` and re-run only after it, not in a loop |
| 21 | Checkout preparation ends with `clone exhausted after 2 attempts: timeout` or `checkout preparation failed: timeout`; `Subprocess timed out`; no agent jobs start | A fresh clone of a large repository on shared storage can exceed a timeout even when a direct fetch against the same remote is fast. Two budgets apply: the remote clone obeys `--clone-timeout`, but the initial isolated-intake copy obeys `--network-timeout` | Keep the new scratch run root, but preseed `<projects-dir>/<repo>` from an existing local checkout (`git clone --shared --branch <default-branch> <existing-checkout> <projects-dir>/<repo>`), set `origin` to the canonical remote URL, and fetch the default branch. Launch the loop; the repo stage finds the checkout, runs `prepare isolated intake`, and binds the fetched default-branch SHA. Keep the source checkout available for the shared-object clone; do not alter or delete existing worktrees. Set both `--clone-timeout` and `--network-timeout`: the preseed removes only the remote clone |
| 22 | Implementer jobs fail in seconds: `agent_error: opencode2_fatal_error_event: provider.auth ... free models aren't available from your current network ... abusive traffic from this IP address`; items end `FAIL:implement_exhausted` while gateway-model roles keep working | Provider access-policy refusal of its hosted free-tier models for this host's network address; not quota or a loop credential fault | Pin every role model and the base `--model` (auxiliary or unspecified steps) to a gateway-serving model; relaunch. Retrying the free-tier model only spends budget. Fast failures leave pre-PR implementation lanes: do the lane-recovery record disposition before relaunch |
| 23 | `--dry-run` reports planning-routed items as `FAIL:poisoned: planning source requires a captured full revision`; planning items with that revision in durable state show `RESUMABLE`; no agent job ran | Dry-run acknowledges job requests without running job-completion handlers, so the repo stage never captures the default-branch revision the planning guard requires; the coordinator exception path marks the item `poisoned: <exception>`. Simulation artifact, not durable damage | No host fix. Read this poison line as dry-run-only: a live run's repo-stage checkout job captures the revision before the planner job is built. Do not move labels or archive records; rerun without `--dry-run` |
| 24 | Worker jobs fail or wait on lock files of one shared repository metadata directory | All workers contend for the same repository metadata lock files | Give the pass an isolated checkout (a projects directory with its own clone) and lower `--max-workers` |
| 25 | A worker job fails with only a generic non-zero exit (`job failed: rc=1`), and the log gives no cause | A provider usage limit can appear only in that worker's log or session transcript | Read the worker log or transcript before you diagnose code; for a usage limit, stop the pass and relaunch after the reset |
| 26 | Checkout preparation fails both clone attempts: `repository_intake_in_use: another automation run holds the repository-intake lease`; summary shows `FAIL:clone exhausted after 2 attempts`, zero agent jobs | The intake lease is exclusive per repository Git common directory for the full run; a second run on the same checkout fails as clone failure | Wait for the active run on this checkout to finish, then rerun. Do not delete the lock file or overlap runs on the same checkout; a separate clone has its own lease |
| 27 | Every admitted item ends `FAIL:athena_advise_failed:mnemosyne_binding` within two minutes with `advise failed: mnemosyne_binding: dirty Mnemosyne checkout`; `agent jobs: 0` | The default advise step binds the shared knowledge checkout read-only; the binding refuses tracked modifications (another session's unfinished amend), and an advise failure is item-fatal, not a skip | Run `git status --porcelain` in the knowledge checkout; preserve foreign edits (no reset, stash, or discard). Relaunch with `--no-advise`. Before the rerun, remove any preserved lane worktree with zero unpublished commits and zero dirty paths. Re-enable advise after the checkout is clean |

### Suggested approach

1. Prove the CLI-to-model path **before** the loop: catalog probe, one `max_tokens=10` liveness probe per candidate model, shim `auth status`, and a print-mode round trip. A failure here makes every later pipeline error ambiguous.
2. Launch from the scratch cwd with the shim directory and newer toolchain early on PATH. Keep the exact command in a rerun script; each layer fix is one edit, one launch, one new signature.
3. Read failures at the stage boundary that printed them; the summary disposition (`blocked`, `fail`, `resumable`) is routing, not diagnosis. When the only artifact is a durable terminal record with generic cause text, add a temporary traceback log to the worker's terminal catch, rerun once to name the real inner error, then remove it.
4. When an agent session misbehaves, inspect its transcript JSONL (thinking blocks and `stop_reason` expose what the summary hides); empty turns, denial spirals, and synthetic replies have different layer fixes in the table.
5. Keep the loop's invariants: never edit automation source, never delete intake state, never weaken a review sandbox for a model, and never put a token where another user or a commit can read it.
6. For a zero-second GitHub throttle deadline, inspect the local bucket before account quota. Treat shared-storage `flock` as a separate risk unless wait evidence proves it caused the timeout. Make agent temporary-file sharing and machine-versus-account budget scope explicit before moving throttle state. Follow [shared-fs-hang-diagnosis-from-allocation](shared-fs-hang-diagnosis-from-allocation.md) for the shared-storage lock prohibition.

### If a step is unavailable

- No newer git: install a user-space package env; do not patch call sites.
- No writable shim location on PATH: use any directory and prefix PATH in the launch script; the shim works from an absolute path.
- Gateway down or cold on every model: stop; a loop run cannot fix serving. Record the probe evidence.

## Failed Attempts

Rows that only restate a layer-table row (1, 3, 4, 5, 12, 13, 14, 21) are in the [notes](hephaestus-loop-unconfigured-host-operation.notes.md).

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| State repair for a masked toolchain failure | `impl-terminal.json` records (`manual_recovery_required`) read as intake corruption; tidy and receipt cleanup across repeated runs | Every rerun failed at the same point: the record's generic cause text hides the inner `CalledProcessError` (exit 129 from `worktree list -z`); the state was never at fault | Instrument the worker's terminal catch to surface the inner error before changing any state; the repair stays the row-7 PATH fix |
| Retry with stale intake registration | Let checkout preparation retry with an unchanged receipt whose named worktree and registration were absent | Clone retries did not restore the missing worktree or registration; no agent job started | For a new run without unique worker state, preserve the stale state and use a fresh isolated projects directory (row 18) |
| Account quota or blanket temporary-directory change for a throttle timeout | Blamed GitHub account quota, or proposed moving all agent temporary state off shared storage | Healthy account quota and an isolated-bucket reproduction identified bucket starvation. A blanket move can break parent/agent temporary sharing and does not define the machine-versus-account budget | Measure the bucket, rate, and deadline first; repair throttle state placement as a separate owner and lock-boundary problem (row 19) |
| Launch the loop on an epic's child issues before listing open PRs | Started a one-pass loop on an epic's children without searching open PRs that already close them | Another lane had opened one PR that closed the epic and all children and had armed auto-merge; the loop could only duplicate it | Before a launch, run `gh pr list --state all --search "<issue> in:body"` and check open PR closing keywords; if one PR covers the scope, drive it to green and merge instead of a second lane |

## Results & Parameters

### Configuration

```bash
# Launch contract that survived all seventeen iterations
cd <empty-scratch-dir>
umask 022  # row 17: a launcher umask of 002 makes intake-created directories 0775
PATH=<shim-dir>:<newer-git-dir>:$PATH hephaestus-plan-issues \
  --repos <repo> --issues <n> \
  --agent claude --model <probed-model> \
  --planner-timeout 5400 --reviewer-timeout 3600 \
  --prompt-dir <overlay-dir> \
  --gh-extra-path-root <real-gh-dir> \
  --log-file <run>.log -v
```

```sh
# Shim shape (mode 0700); the token never enters shim text
#!/bin/sh
export ANTHROPIC_BASE_URL="<gateway-url>"
export ANTHROPIC_AUTH_TOKEN="$(cat \"$HOME/<key-dir>/api-key\")"
exec /absolute/path/to/claude "$@"
```

### Expected Output

- First successful gate sequence in the log: preflight passes, `claude invoke: agent=planner ... mode=create`, then `publishing plan revision` and `plan verified; advancing`.
- A completed review prints a verdict (`NOGO verdict (round 1/3)` or a GO), and a NOGO starts the amend cycle (`requesting amend job`).
- The issue shows exactly one plan comment and one review comment; repeated runs fast-forward (`plan comment already exists; fast-forward to VERIFY`) instead of replanning.
- A row-18 recovery logs `isolated intake preparation completed` and then enters the requested stages.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Hephaestus plan/review loop + comet | One issue driven through publish, NOGO with verified code citations, and amend start on a fresh host (2026-10-07) | [notes.md](hephaestus-loop-unconfigured-host-operation.notes.md) |
| Hephaestus automation loop | 50-issue wave on a shared-filesystem host, launcher umask 002; row-17 recovery verified live (2026-10-28) | [notes.md](hephaestus-loop-unconfigured-host-operation.notes.md) |
| Hephaestus automation loop | Planning/review wave with a stale intake receipt and absent worktree registration; a fresh isolated projects directory passed intake (2026-11-20) | [notes.md](hephaestus-loop-unconfigured-host-operation.notes.md) |
| Hephaestus automation loop | Multi-worker issue wave on a shared-filesystem host; row-19 bucket diagnosis and controlled rate probe (2026-11-21) | [notes.md](hephaestus-loop-unconfigured-host-operation.notes.md) |
| Hephaestus automation loop | Shared-filesystem host; fresh remote clone timed out twice, then a local shared-object preseed completed intake and entered work (2026-12-18) | [notes.md](hephaestus-loop-unconfigured-host-operation.notes.md) |
| Hephaestus automation loop | Advise binding failed all 8 items on a dirty knowledge checkout; a `--no-advise` relaunch entered agent work (2026-11-04) | [notes.md](hephaestus-loop-unconfigured-host-operation.notes.md) |

## References

- [automation-agent-tool-scopes-least-privilege](automation-agent-tool-scopes-least-privilege.md) — provider-side tool availability mechanics (`--allowedTools` vs `--tools`, `--bare`); this skill adds the model-compliance failure mode and the prompt-overlay mitigation.
- [tooling-claude-cli-keep-prompts-off-argv](tooling-claude-cli-keep-prompts-off-argv.md) — claude CLI stdin prompt transport and session create/resume mechanics behind row 14.
- [automation-loop-log-driven-layered-debug](automation-loop-log-driven-layered-debug.md) — the debugging methodology for layered loop failures; use it together with the per-signature table here.
- [automation-plan-review-journal-bounded-liveness](automation-plan-review-journal-bounded-liveness.md) — why repeated runs fast-forward instead of replanning, and why an unchanged amend publication self-blocks.
- [address-review-preexisting-unrelated-precommit-failure](address-review-preexisting-unrelated-precommit-failure.md) — classify trust-check or loopback hook failures as host debt (archive baseline).
