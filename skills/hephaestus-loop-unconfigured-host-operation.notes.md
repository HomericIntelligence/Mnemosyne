# Notes: Hephaestus Loop on an Unconfigured Host

Supporting evidence for `hephaestus-loop-unconfigured-host-operation.md`. All endpoints,
paths, and identifiers below use placeholders; substitute the site values. No tokens or
internal hostnames appear in this file.

## Gateway protocol facts (probed 2026-10-07 with curl, then through the CLI)

Endpoint: `<gateway-url>` (a self-hosted model gateway exposing an Anthropic Messages bridge).

| Probe | Result |
| ----- | ------ |
| `GET /v1/models` with `Authorization: Bearer <key>` | 200; catalog lists the served models |
| `POST /v1/messages` (anthropic-version header, Bearer) | 200; full Anthropic Messages reply |
| `Authorization` replaced by `x-api-key` on the same request | `{"error":"invalid or missing API key"}` |
| `POST /anthropic/v1/messages` | `{"detail":"Not Found"}` |
| `POST /v1/responses` | absent → codex CLI cannot use this gateway |
| Thinking model, first real call after idle | ~10 s to first content; cold/stopped deployment: no response in >60 s |

Consequence matrix for CLI configuration:

- `ANTHROPIC_AUTH_TOKEN` → claude sends Bearer → accepted.
- `ANTHROPIC_API_KEY` → claude sends `x-api-key` → rejected.
- codex 0.160.x → requires `/v1/responses` for the served models (`wire_api = "chat"`
  is rejected by the model layer; the CLI instructs `wire_api = "responses"`) → unusable
  here.

## Claude CLI auth surface (2.1.179 observed)

| Configuration | `auth status` exit | `auth status` body | `claude -p` result |
| ------------- | ------------------ | ------------------ | ------------------ |
| `env` block in `settings.json` only | 0 | `loggedIn:false` | `Not logged in · Please run /login` |
| No settings file; shim exports `ANTHROPIC_*` in process env | 0 | `loggedIn:true, authMethod:oauth_token` | prints the model reply |

Automation note: the pipeline builds agent child environments from an allowlist
(PATH/HOME/USER/LANG/…), so `export` on the launcher does not reach the agent. A wrapper
binary early on PATH (the shim) is the injection point that survives. The shim prepends
nothing to argv; automation adapters pass their own flags straight through.

## Run-by-run evidence (r1–r21)

| Run | Reached | Failure signature | Layer fixed next |
| --- | ------- | ----------------- | ---------------- |
| r1–r3 | intake validation | `gh` rejected: symlink escapes the extra path root | real gh directory (row 8) |
| r4–r7 | intake validation | run journal self-poisoning from a reused launch cwd | scratch launch cwd (row 6) |
| r8 | intake | `git worktree list --porcelain -z` unsupported by system git 2.34 | user-space git 2.56 early on PATH (row 7) |
| r9 | intake | dirty worktree after crashes | lane worktree removal + `build/` cleanup (row 11) |
| r9 | intake | legacy `.automation-state`/`.issue_implementer` outside the intake layout | moved, not deleted (row 10) |
| r10 | intake | repo-local git config referenced a missing excludes file | pruned stale local config (row 9) |
| r10–r11 | agent preflight | opencode v1 flags vs v2 CLI; codex Responses-API requirement; claude unauthenticated | backend settled on claude via shim (rows 1, 3, 4) |
| r11 | planner | `job failed: timeout` at the 1200 s default; retry resumed mid-run got killed | timeouts raised (row 12) |
| r12 | publish | planner resumed the timed-out session → `No response requested.` → "proposed plan is empty" → `state:plan-blocked` | transcript reset (row 14) |
| r13 | planner | resume again (reset flag did not cover the planner session) | stopped early; transcript archived instead |
| r14 | review | plan published, `plan verified; advancing`; reviewer spiraled into denied `Bash`, died with `reviewer error` | prompt overlay (row 13) |
| r15 | amend | reviewer NOGO in 5 min with verified code citations; amend resumed planner → turns degraded empty → blocked again | transcripts archived before relaunch; overlay kept |
| r16 | review | 28-min exhaustive review died verdict-less; resume continued but also ended without a verdict (~14 min) | overlay extended with bounded-inspection + mandatory-verdict text |
| r17 | review | bounded overlay worked for tool choice (86 calls, grep-dominant) but the session still died verdict-less at ~25 min; forensics showed bridge-truncated turns after thinking blocks plus client auto-continue ("Continue from where you left off.") | filed the gateway bridge bug; switched backend to opencode |
| r18 | preflight | `Agent 'opencode' is installed but not authenticated` — the v1 `providers list` auth probe does not exist in v2 | shim rewrite `providers list` → `auth list` (row 4) |
| r19–r20 | admission | `review-session-lost: reviewer tool or model changed` guard on the claude→opencode switch; guard published `state:plan-blocked`, next run seeded 0 items | `--reset-plan-review-session` + restore `state:needs-plan` (row 14) |
| r21 | **completed** | — | opencode + `comet/kimi-k3`: fast-forward verify, NOGO (round 1, revision 1), amend → revision 2, NOGO (round 2), amend → revision 3, **GO (round 3)**; sessions resumed across rounds without the degradation seen on the Anthropic-bridge client; 5 agent jobs, 0 reviewer errors, ~73 min wall |

Final review evidence on the completed loop: the GO iteration verified all prior findings as
fixed in the artifact (not merely acknowledged), ran security/dependency/docs sweeps, scored
every rubric dimension A, and recorded exactly one minor finding (a one-line transition note
for live deployments pointing at pre-change client manifests). The final plan carries per-AC
committed test names and an implementation order with red-first steps.

## Run-by-run evidence (r22–r24, 2026-10-21, opencode backend, issue wave of 26)

Same multi-issue repository as r1–r21; a full issue wave (`--issues` with 26 explicit
numbers) driven by `hephaestus-automation-loop`. Each run is one edit, one launch, one new
signature, and matches the layered model: the first three failures all stopped inside the
repo/checkout-preparation stage before any agent call.

| Run | Reached | Failure signature | Layer fixed next |
| --- | ------- | ----------------- | ---------------- |
| r22 | agent preflight | `RuntimeError: Agent 'opencode' is installed but not authenticated. Run \`opencode providers login\` (environment keys also work) before running automation.` — the translating shim directory was not on PATH, so the adapter's v1 `providers list` probe hit the raw v2 CLI | shim directory first on PATH (row 4); through the shim, the mapped `auth list` exits 0 and the probe passes |
| r22 | repository checkout preparation (attempt 1/2 ×2, then `FAIL:clone exhausted after 2 attempts`) | `required GitHub executable is unavailable; pass --gh-extra-path-root ROOT when ROOT/bin/gh is the intended installation` — gh is a real binary user-installed at `<home>/.local/bin/gh`, absent from system locations | `--gh-extra-path-root <home>/.local` (row 8) |
| r23 | checkout preparation (attempt 1/2 ×2, then FAIL) | `repository-intake Git common directory permissions are unsafe: <repo>/.git (mode 0775); run: chmod 755 <repo>/.git, or re-clone with umask 022, then rerun. A mode of 0755 is enough for the intake check.` | `chmod 755 <repo>/.git` (row 16); `stat -c '%a'` confirmed 0755, intake preparation then completed |
| r24 | intake completed (`isolated intake preparation completed`); per-issue planning began | advise disabled per `--no-advise`; still, planning and implementation jobs died under `SourceWorkspaceError: source workspace registration changed`; log shows `Failed to list worktrees: Command '['git', 'worktree', 'list', '--porcelain', '-z']' returned non-zero exit status 129` | Standalone check: system git 2.34.1 answers `git worktree list --porcelain -z` with `error: unknown switch 'z'` (row 7). The host had no newer git; the run stopped there |

Two operating notes from the wave shape:

- Prep stages for the wave ran serially with no host churn; all 26 intake lanes shared one
  prepared intake (`Queue stages: repo,planning,plan_review,implementation,pr_review,merge_wait`).
- The summary's `planning finished` + `FAIL:...`/`BLOCKED:...` dispositions are routing words;
  the diagnosis lives at the stage-boundary log lines quoted above. With explicit `--issues`,
  a drained selection skips discovery re-seed, so nothing downstream runs after an exhausted
  checkout-preparation failure.

Key positive evidence:

- r15 review artifacts (intake state `plan-review/artifacts/<cycle>/0000.txt`): the reviewer
  verified plan claims against specific file lines, confirmed accurate ones, and returned
  a NOGO with two major and two moderate findings, all code-cited. This proves the full
  chain works when the layers hold.
- Planning fast-forward: once a plan comment exists, later runs log
  `plan comment already exists; fast-forward to VERIFY` and reuse it.

## Degradation forensics (signatures 13 and 14)

Transcript JSONL located in the CLI's per-cwd project store
(`~/.claude/projects/<cwd-slug>/<session-id>.jsonl`).

- Denied-tool spiral: `tool_result` events with `is_error:true`,
  "Permission to use Bash has been denied because Claude Code is running in don't ask
  mode." The stage's error classification is "reviewer error", which the pipeline reports
  only when the final output has no GO/NOGO/BLOCKED verdict.
- Exhaustive review death: 151 inspection calls (Read 60, Grep 79, Glob 12) in 28.5 min,
  then the session ended mid-narration ("Continuing verification with parallel checks.")
  with no verdict. Bounded-inspection guidance in the overlay targets this branch.
- Resume degradation: assistant events with empty text and `stop_reason: stop_sequence`;
  in one resumed session the model's own thinking recorded
  "My turns keep coming back empty without executing tool calls." In another, the resumed
  turn was the synthetic line "No response requested." (model field `<synthetic>`).
  Freshly created sessions in the same windows completed 5–19 min of real work.
- The adapter creates vs resumes by transcript presence (`create = not transcript.is_file()`);
  the session id itself is deterministic per (repo, issue, agent, model). Archiving → next
  call logs `mode=create`; resume of a missing id is handled as a lost session
  ("review-session-lost") and a new cycle starts.

## Intake crash-recovery script (shape)

```bash
#!/bin/sh
# compact clean-intake: preserve evidence, then reset the intake worktree
cd <intake-worktree>
git status --porcelain | tee /tmp/intake-dirt.log
git worktree list --porcelain | awk '/^worktree .*(auto-|issue-)/{print $2}' \
  | while read -r wt; do git worktree remove --force "$wt"; done
[ -d build ] && rm -rf build
git worktree prune
echo "intake clean at $(git rev-parse HEAD)"
```

Confirm afterwards that the intake receipt revision did not move; a clean repair keeps it.

## opencode v1→v2 shim translation (the working `opencode` shim)

```text
drop  --dir <path> / --dir=<path>   v2 anchors the project at the process cwd
drop  --variant <v> / --variant=<v> v2 uses provider/model#variant inline
drop  --pure                        v2's --agent plan keeps edit denial
map   providers list -> auth list   v1 auth probe; v2 semantic twin (exit 0)
keep  everything else verbatim      run, --format json, --model, --session, --agent
```

Verified before loop use: stdin prompt accepted, `--format json` JSONL stream matches the
v1-era adapter parser (`type:"text"`, `part.text`, `sessionID`), default build agent
permits workspace writes headless (file write executed without extra flags), `--agent plan`
runs clean, and `--session <ses_id>` continues or creates.

## Overlay template insertion (review prompt)

Shadow `planning/plan_loop_review.j2` in `--prompt-dir` with the stock template plus:

```text
# Tool contract

Your available tools are Read, Glob, and Grep only. Bash and all write
capabilities are disabled for this review. ... If a tool call is denied, do not
stop, ... continue the review with the allowed tools. ...

# Bounded inspection

Inspect only what the rubric scores. Prefer targeted Grep over full-file Reads ...
If you have made about forty inspection tool calls, stop immediately and write
the verdict ... Your final message must contain the complete verdict ... a turn
that ends with narration instead of the verdict is a failed review.
```

All other templates fall through to the packaged defaults; the planner is unaffected.

## Review outcome on the worked issue (substance)

Round 1 NOGO (revision 1) verified against source: one plan decision claimed a
documentation-level change was sufficient, but the source hard-codes the removed binary
in four places (manifest `_REQUIRED` set, launcher module map, entry-point mode set,
launcher-hash loop) — every publish would fail. Grade card: Requirements C+,
Completeness B, Concreteness C, Risk C, Verification B+, Handoff C+. Spot-checks of the
cited lines confirmed the reviewer was accurate on every sampled claim.

## Run evidence (r25, 2026-10-25, masked row-7 variant with single-variable repair)

Same multi-issue wave repository as r22–r24, some days later, queue-pipeline runs with the
opencode backend. The row-7 cause (system git 2.34.1) was present again, but the current
pipeline-era code hid it completely.

Masked signature anatomy:

- Pipeline summary: `FAIL:source_workspace_recovery_receipt_invalid: Preserve all state.
  Obtain valid ownership evidence before retry through the source manager.
  creation_failure=writer_transition`
- Stage warning: `worktree job failed: source_workspace_terminal`
- Durable record per attempt: `<checkout>/.git/hephaestus-source-workspaces/<issue>-impl-terminal.json`
  with `outcome: manual_recovery_required`. The record's cause/action text is a generic
  capture; the true inner exception is not in the record or the run log (`exc.__cause__`
  is dropped two layers up).
- Forensics hint: each failed attempt also reserved a new remote branch
  `<issue>-auto-impl-direct-<digest>` at the then-current base. Several digests on one
  issue therefore mean repeated masked-failure attempts, not distinct causes.

Diagnosis method: temporarily add `logger.exception` (exception traceback) to the worktree
worker's terminal catch and rerun once. The instrumentation printed
`subprocess.CalledProcessError: Command '['git', 'worktree', 'list', '--porcelain', '-z']'
returned non-zero exit status 129`, which names the row-7 cause. Revert the instrumentation
immediately after the run.

Repair verification (single variable): the identical launch with the host wrapper's
`<wrapper-bin>` prepended to PATH created the implement worktree and launched the implement
job; three consecutive runs without the prepend had failed before any agent call. Empirical
floor on this host: git 2.34.1 answers `error: unknown switch 'z'` (exit 129), git 2.56
completes the same subcommand. The exact upstream version that introduced `-z` was not
re-verified; the row-7 working floor (>= 2.36) stands.

Wrapper trap: a private newer-git wrapper existed in an allowlisted discovery root (through
the intended local patch) and its binary worked, but every launch without `<wrapper-bin>`
on PATH still bound the system git. The worktree enumeration resolves `git` through the
inherited PATH, so discovery registration alone is not enough.

## Run evidence (2026-10-28 50-issue wave, row-17 umask branch)

A 50-issue wave (`--issues` with 50 explicit numbers) ran from a prepared loop-host checkout
with an isolated projects directory on a shared filesystem. The launcher process inherited
umask 002 from its parent.

- Intake preparation completed. Within three minutes, seven implementation lanes blocked
  fail-closed at first-publication discovery:
  `The pending rebase directory permissions are unsafe: <projects-dir>/<repo>/.git/hephaestus-source-workspaces (mode 0775)`.
  The summary recorded `BLOCKED:first_publication_discovery_failed` for each lane. Intake had
  also warned that the source-workspaces directory of the intake clone was group-writable.
- Verified mid-run recovery: a one-shot `chmod go-w` on the intake directory tree that the
  check names (`<projects-dir>/<repo>`, its `.git`, and `.git/hephaestus-source-workspaces`),
  applied a few minutes after intake completed. No lane hit the failure again during the
  remaining ten-plus hours of the wave. Lanes that reached implementation later passed
  discovery; they then failed on an unrelated rebase-policy defect.
- Prevention derived, not verified live in this wave: launch with `umask 022` so `mkdir`
  produces mode-0755 directories from the start (0777 masked with ~002 gives 0775, which
  explains the failure). The chmod recovery is the verified part of this row.
- Trigger boundary against row 16: row 16 rejects a pre-existing group-writable `.git`
  common directory from a foreign clone; this row rejects a directory that the loop's own
  intake just created. The 0755 floor is the same. The owner and the durable prevention
  differ.

## Run evidence (2026-11-20 planning/review wave, row-18 receipt mismatch)

A new planning/review wave stopped during repository checkout preparation. Two clone
attempts failed with `repository-intake receipt and worktree registration do not match`;
the summary recorded no agent jobs.

- The intake receipt named a worktree path that was absent from disk. The same path was
  absent from `git worktree list --porcelain`. This distinguished the failure from a
  present dirty worktree and from an unsafe directory mode.
- Diagnosis did not change the receipt, the worktree registration, or automation source.
- Before relaunch, inspection of active loop scopes found overlapping explicit items. The
  new wave used only the remaining items and left the existing loops unchanged.
- A launch with a new empty isolated `<projects-dir>` completed isolated intake
  preparation and entered planning and plan review. The stale shared intake state remained
  untouched.

Evidence boundary: this was a new run with no unique worker output. It verifies the fresh
projects-directory recovery, not receipt deletion or reconstruction. An interrupted run
with unique worker output requires output salvage before a new run root is selected.

## Run evidence (2026-11-21 multi-worker wave, row-19 throttle branch)

Several plan-discovery lanes ended with `comment_journal_read_error` and
`implementation_plan_scope_unavailable`. Their inner error was
`Command 'GitHub throttle deadline' timed out after 0 seconds`. Account core and GraphQL
quotas remained healthy. The launcher explicitly configured a shared rate of 0.2 tokens per
second with four workers, and the persisted bucket was almost empty.

A controlled probe used the installed throttle implementation, an isolated node-local
bucket with zero initial tokens, and a two-second deadline:

- At 0.2 tokens per second, acquisition raised `TimeoutExpired` after 2.000 seconds. One
  refill requires five seconds at this rate.
- At 0.694444 tokens per second, acquisition succeeded after 1.441 seconds. This rate is
  approximately half of a 5000-request hourly budget.
- The launcher rate and burst were then set explicitly. Shell syntax and static checks
  passed. A complete issue wave was not rerun, so this evidence verifies the throttle
  behavior, not end-to-end recovery.

The same implementation stores its cross-process bucket below `TMPDIR` and guards updates
with `fcntl.flock`. The host's configured temporary directory was on shared storage. This
is a separate lock-boundary risk: the probe did not measure lock waits, and the zero-second
deadline evidence does not prove that `flock` caused the observed timeouts. Configured
bucket starvation is sufficient to explain those timeouts.

The agent-wide temporary directory was not moved. A sandbox wrapper used that directory for
parent/agent temporary-file sharing, so relocation needs a separate consumer and budget-
scope analysis. A node-local bucket was suitable for the isolated probe, not automatically
for independent production agents that must share one account budget. The shared-storage
lock defect requires a state-owner repair; the launcher rate change does not repair it.

## Run evidence (2026-12-18 host launch, fresh-clone timeout and local preseed)

A loop launch with a new empty `<projects-dir>` on a shared filesystem failed during
checkout preparation before any agent job ran. The log showed `clone <owner>/<repo>`,
`Subprocess timed out`, `checkout preparation failed: timeout`, a retry, another
timeout, and the summary `FAIL:clone exhausted after 2 attempts: timeout clone=2`
after 444.5 s.

A direct fetch against the same remote from an existing local checkout completed in
about 2 s. The remote and authentication were healthy; the fresh clone wrote the
large repository through shared storage.

The recovery used the same fresh run root but a preseeded projects directory:

1. Create `<projects-dir>/<repo>` with a local shared-object clone from an existing
   clean local checkout (`git clone --shared --branch <default-branch> ...`). The
   measured copy took about 13 s.
2. Set `origin` to the canonical remote URL and fetch the default branch.
3. Launch the loop with that `--projects-dir` and the explicit issue scope. The repo
   stage found the existing checkout, ran `prepare isolated intake`, logged
   `isolated intake preparation completed` in about 10 s, and started work.

The existing checkout and its registered worktrees were not modified or deleted. The
shared-object clone depends on the source object store, so keep that source checkout
available for the run. A longer timeout on a fresh remote clone was not verified as a
recovery path.

## Run evidence (2026-10-18 wave: provider free-tier access refusal)

- A wave used a gateway-served model for the planner and reviewer roles and a
  provider-hosted free-tier model for the implementer role. The first implementer
  jobs failed within seconds of worktree creation with
  `agent_error: opencode2_fatal_error_event: provider.auth ... free models aren't
  available from your current network ... abusive traffic from this IP address`.
  The circuit breaker logged a non-service exception and did not trip.
- Items lost implementation attempts; the affected group ended
  `FAIL:implement_exhausted` while planner and reviewer jobs on the gateway model
  kept running. A second loop on the same host with the same implementer model
  logged the same signature.
- Pinning the implementer model and the base `--model` to the gateway-served
  model removed the signature; implementer jobs then started normally. The
  fast-failed attempts had created pre-PR implementation lanes and durable
  records; a relaunch needs the lane-recovery record disposition first.

## Dry-run evidence (planning poison is a simulation artifact)

- A `--dry-run` over the same issue set reported each planning-routed item that
  had no captured default-branch revision in durable state as
  `FAIL:poisoned: planning source requires a captured full revision`. Planning
  items whose durable payload already held a captured revision showed
  `RESUMABLE at planning`.
- Source inspection: the dry-run path logs `[dry-run] would submit ...` and
  routes the step outcome without running the job-completion handler. The
  repo-stage job-completion handler is what writes the captured default-branch
  revision; the planning stage guard raises when the planner job request is
  built without that revision, and the coordinator exception path finishes the
  item as `poisoned: <exception>`.
- The next live run completed repo intake preparation first; no planning item
  showed this poison and the same items entered planning normally. No labels or
  durable records were changed for these items.

## Failed-attempt rows that restate the layer table

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| opencode backend | Existing adapter against the installed v2 CLI | Adapter emits v1-only flags (`--dir`, `--variant`, `--pure`) and a removed auth subcommand (`providers list`) | Translate argv at a PATH shim; v2's stdin prompt and `--format json` stream are parser-compatible with the v1-era adapter (row 4) |
| codex backend | `wire_api = "chat"` in codex config | codex 0.160.x hard-requires the Responses API for the served models | Probe `/v1/responses` before configuring codex (row 3) |
| `settings.json` auth for claude | Endpoint and token in the user settings `env` block | `auth status` exits 0 with `loggedIn:false`; print mode stays gated | Only the process environment authorizes print mode (row 1) |
| Cold model as planner | Listed model selected without a liveness probe | First real call hung >60 s | Catalog membership is not liveness (row 5) |
| Default timeouts | Planner at the 1200 s default with a thinking model | `job failed: timeout` mid-plan | Size agent budgets to the model's latency (row 12) |
| Resume without reset | Loop retried a timed-out planner session in place | Resumed turn answered the synthetic `No response requested.`; the parsed plan was empty and the loop self-blocked | Archive the transcript to force create-mode (row 14) |
| Review without a prompt contract | Stock review prompt, read-only tool scope | Reviewer spiraled into denied `Bash` calls and died with `reviewer error` | Add the tool contract and bounded inspection through the overlay (row 13) |
| Fresh remote clone into a new projects directory on shared storage | Let checkout preparation retry the remote clone after `Subprocess timed out` | Both attempts timed out before any agent job; a direct fetch from an existing checkout completed in seconds | Preseed the new projects directory from a local shared-object clone, set its origin to the canonical remote, and let intake bind the fetched default-branch SHA (row 21) |

## Run evidence (unattended multi-worker passes, environment failures)

- Many workers contended on the lock files of one shared repository metadata
  directory. An isolated checkout and fewer workers are the remedy.
- The initial repository copy timed out on a network filesystem. Source
  inspection of the installed release (0.14.1) shows that the job that prepares
  the isolated intake takes the network budget, and the job that clones takes
  the clone budget.
- A provider usage limit showed only as a generic non-zero job exit in the loop
  log. The limit text was in the worker's session transcript.
- Two related findings added no new rule. A system git below the minimum is
  layer row 7. A re-run that makes new per-run branch names and opens a second
  pull request is the failed attempt that lists open pull requests before a
  launch.

## Provider discovery behind literal tilde PATH and native opencode2 (row 4, v1.9.0 evidence)

### Discovery failure forensics (2026-10-08)

Host PATH, dumped byte-exact (`printf '%s' "$PATH" | tr ':' '\n' | cat -A`), held the
entry twice among its elements:

```text
28:~/.opencode/bin$
31:~/.opencode/bin$
```

The tilde characters are literal in PATH: a startup file quoted them, so login-time
tilde expansion never ran. Lookup divergence on the same shell:

| Probe | Result |
| ----- | ------ |
| `command -v opencode` | printed the expanded binary path |
| `which opencode` | exit 1 (not found) |
| `timeout 5 opencode --version` | exit 127, "No such file or directory" |
| `/absolute/path/to/opencode --version` | `opencode v2.0.24`, exit 0 |
| `shutil.which("opencode")` inside `uv run`, launcher PATH unmodified | `None` |

Consequence in the runtime: auto-detect found `claude` and `codex`, never considered
`opencode`/`opencode2`, and raised "Supported agent backends are installed but none are
authenticated". Explicit `--agent opencode2` failed the same `shutil.which` gate first
("not installed on PATH"). The in-repo repair expands a leading tilde per PATH entry at
the approved parent environment boundary and routes provider CLI discovery through the
same normalized value that provider subprocesses receive (Hephaestus issue #3375,
PR #3376; in review when this note was written). Host-side equivalent that works on
unpatched revisions: export an expanded PATH in the launcher.

### Native opencode2 lane (verified against v2.0.24)

With only the expanded PATH (no argv shim anywhere on PATH):

- Preflight resolved `--agent opencode2` through the `opencode --version` probe and accepted
  `--model <provider>/<model>` (a self-hosted gateway provider and model).
- `run_opencode2_text` (read-only plan-agent sandbox, cwd `$HOME`, 120 s timeout) returned
  the fenced short reply on the first try; command shape `opencode run --format json
  --model <provider>/<model> --agent plan`.
- The same preflight then passed a worktree-cleanup CLI (`--cleanup-stale-worktrees`) with
  a user-space git 2.56 early on PATH; system git was 2.34 on that host class (row 7 fix,
  same package-manager env pattern).

### Hook trust-check classes (wide mode floor family, local commit hooks)

A commit hook's shared fast-test selection (~12 min) failed on files the change never
touched. The same failure set reproduced on a pristine `git archive` copy of the base
revision (technique in `address-review-preexisting-unrelated-precommit-failure`):

```text
38 failed, 3876 passed, 6 skipped, 26 errors
  41x runtime_attachment_program_untrusted   <- interpreter presents mode 0775
  22x invalid_worker_journal_lock            <- lock/state files present mode 0664 (umask 0002)
   1x readiness assertion bound to [::1]     <- host has no IPv6 loopback
```

Diagnostics: `stat -c '%a' "$(readlink -f "$(command -v python3)")"`, `stat -c '%a'` on the
lock/state files named by the failures, `ip -6 addr show lo`, `umask`. All three classes
are host-environment debt; none overlap a scoped product diff. The changed files' focused
suites, lint, format, and type check were green on the same head.

## Run evidence (overlapping loop run, intake lease contention, row 26)

- One pass stopped in the repository stage before any agent job. Each of its
  two clone attempts logged:
  `checkout preparation failed: repository_intake_in_use: another automation
  run holds the repository-intake lease; wait for the active automation run
  to finish and retry`, then `clone failed (attempt 1/2); retrying`.
  The summary recorded
  `FAIL:clone exhausted after 2 attempts: repository_intake_in_use: ...`,
  `clone=2`, `agent jobs: 0`, wall 18.6 s.
- The lease belongs to another loop run on the same intake checkout, not to a
  repository defect. The message itself names the wait-and-retry action.
- Source inspection of the installed release (0.12.0): `RepoIntakeManager`
  uses a non-blocking exclusive `flock` sentinel at
  `<git-common-dir>/hephaestus-repository-intake.run.lock`. The worker pool
  acquires one lease per Git common directory and keeps it for the full run;
  it releases the lease when the coordinator exits. The refusal raises
  `RepoIntakeInUseError`, which `_git_prepare_intake` returns as a failed job.
  The repository stage maps that result to its clone-failure budget (2), not
  to the contention-retry path used for `lock_timeout`.
- Recovery: find the live loop process for that checkout and wait for it to
  finish, then rerun. Stop an unwanted duplicate loop process rather than
  deleting the lock file: the sentinel is an in-use `flock` inode, and
  unlinking it breaks mutual exclusion. A different clone has a different Git
  common directory and its own lease; the clone-scoped launch guard in
  `hephaestus-random-model-draw-launch-safety` applies that boundary.

## Advise binding evidence (dirty shared knowledge checkout, row 27)

- An explicit 8-issue selection was launched on the Hephaestus automation
  loop with pinned role models, default advise enabled, and a fresh intake
  clone. Every admitted item finished in about 100 to 120 seconds with
  `FAIL:athena_advise_failed:mnemosyne_binding`; the warning read
  `advise failed: mnemosyne_binding: dirty Mnemosyne checkout`; `agent jobs: 0`.
  Items already at `state:needs-plan` kept it; entries without a state label
  gained `state:needs-plan`. The implementation-routed item kept a preserved
  lane worktree.
- `git status --porcelain` in the shared knowledge checkout listed two
  modified tracked files (one main skill and its notes companion) from another
  session's unfinished amend. The checkout was clean earlier the same day.
  The binding fails closed on a dirty checkout, and an advise failure is
  item-fatal instead of a skip.
- Recovery used: keep the foreign edits (no reset, stash, or discard); remove
  the preserved lane worktree whose branch had zero unpublished commits and
  zero dirty paths; relaunch with `--no-advise` and the same issue list.
  A later run the same day with `--no-advise` reached planning and
  implementation agent jobs. Re-enable advise after the checkout is clean.
