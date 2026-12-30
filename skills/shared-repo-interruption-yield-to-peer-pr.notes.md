# Notes: Inventory and Yield Interrupted Work When Parallel Sessions Share a Repository

Supporting evidence for `shared-repo-interruption-yield-to-peer-pr.md`. Generalized from a
verified-live campaign; identifiers are intentionally omitted.

## Campaign context

- Repository: a shared Python tooling repository. Actor sessions: two interactive agent sessions
  plus two automation loops, all working concurrently on one host over several days.
- Prepared work: a feature-removal change ("removal fold") assembled in a dedicated worktree:
  ~150 file deletions, ~20 file edits, one new seam module, two authored policy documents, and a
  drafted pull-request body plus two issue comments on disk.
- Interruption: a harness server restart killed all background processes, including a delegated
  verification run and the pending commit.

## Timeline evidence

1. Restart. Background shells died; the verification subagent later reported the worktree had
   vanished mid-run (its final batches were file-disappearance artifacts, not real failures).
2. Probe results after the restart:
   - `git worktree list`: the fold worktree and its source worktree were gone; a dozen new peer
     worktrees existed.
   - Default branch had advanced three merge commits, one of which *re-added* part of the content
     the fold removed (an automation-loop merge that ran while the session was down).
   - The fold branch survived, reset forward to the new base; no fold commit existed.
   - `git ls-tree -r origin/main | grep -c <feature-marker>`: the content targeted for removal
     was still present on the default branch (148 paths).
   - `gh pr list --state open`: one open peer pull request whose head branch contained the tip
     commit that removed the same content *again* (deduced from its tree: zero marker matches in
     the peer worktree's source and test trees), including the part the loop re-added.
   - The signature seam module was found inside the peer's integration worktree by
     `grep -rl <signature-string>`, not by pull-request title — the peer pull request's title
     named a different feature entirely.
   - `git stash list`: an entry labeled as preserved work from the fold worktree, created by the
     peer session before it removed the worktree.
3. Operator-confirmed dispositions:
   - Yield the removal track to the peer pull request (no competing pull request).
   - Safe-delete the orphaned fold branch: `git branch -d` succeeded because its tip was an
     ancestor of the default branch; git prints a merge warning but deletes.
   - Remove only the dead worktree path's generated content (~0.7 MB test cache).
   - Defer five queued salvage branches: the peer pull request rewrites the code they target,
     so rebasing before its merge means rebasing twice. Re-entry trigger: peer pull request
     merges; then each salvage gets an applicability check against the new tree.
   - Keep uncovered plan parts: policy documentation (blocks the automation loop from merging
     the same removed content again) and issue bookkeeping, re-scoped as a small follow-up pull
     request after the peer lands.
   - Annotate the drafted pull-request body and one drafted comment with a top-of-file
     superseded marker so a later session cannot post them against the retired vehicle.

## Contention symptom detail

- Symptom: a required commit-gate test suite (thousands of selected tests, ~10–11 minutes wall
  time on the host) died at ~26% progress with zero FAILED lines and no summary section.
- Cause: concurrent heavyweight suites from two sessions (a separate pre-commit verification
  suite plus a peer session's hook suite) on one host.
- Recovery: retry the same commit solo; the suite passed unchanged. No test edits were needed.
- Decision rule added to the main entry: a silent mid-run kill with zero FAILED lines on a shared
  host is scheduled for a serial retry, not for debugging. Do not burn investigation time on the
  suite itself.

## Object-database recovery fallback (not needed, verified shape)

Staged-but-uncommitted content from a force-removed worktree remains in the object database
until garbage collection prunes unreachable objects (default grace ~2 weeks). Recovery shape:

```bash
git fsck --unreachable 2>/dev/null | grep blob | head -400 > /tmp/unreach.txt
# for each candidate blob: git cat-file -p <sha> | grep -l <known-marker-string>
```

In this campaign the fallback was unnecessary because a 4.2 MB source-of-truth patch existed
outside the worktree and the peer's tree already contained the recovered content. Record it as
the last-resort path only.

## Why a new entry instead of an amendment

Three existing entries cover adjacent intents (see the main entry's References). Each covers
recovering or resuming one's *own* interrupted work (single-lane loop recovery, loop relaunch
salvage, stash recovery after a concurrent reset). None contains the peer-delivery decision
branch: audit delivered work first, and yield the track when a peer's pull request covers the
intent. The trigger (interruption plus parallel sessions plus an overlapping peer delivery),
the decision branch (yield versus resume), and the disposal rules are new. The
environment-pinning entry covers host test attribution; this entry only references it.

## Campaign evidence: an assigned drive target that was already merged

Supporting evidence for the version 1.1.0 addition. Generalized from a verified-live session;
identifiers are intentionally omitted.

- Context: several parallel automation waves worked one shared repository. An interrupted
  interactive session held one local worktree with a signed commit that implemented documented
  per-model value ceilings on selected configuration paths. The commit was never pushed.
- A restart directive assigned the session to adopt and drive a named sibling pull request
  (review rounds, green checks, merge automation) that automation had opened with the same
  intent while the session was down. The directive named a fallback: report and stop if the
  pull request had closed meanwhile.
- State probe: the pull-request view showed state MERGED and a merge timestamp that fell in
  the interruption window. The linked issue view showed CLOSED with a completed reason at the
  same timestamp. Only one pull request referenced the issue, so there was no sibling to
  reconcile.
- Equivalence: a whole-tree diff of the local branch against the fetched default branch was
  unreadable, because unrelated waves had advanced the default branch across dozens of files.
  The targeted checks decided the classification:
  - `git show origin/<default>:<context-file>` and a grep at the ceiling paths confirmed that
    each pinned value matched the local variant, including the value the merge directive had
    called out as the point of conflict with an earlier merged policy.
  - `git show --stat <merge-commit>` showed a broader scope (twenty-six files, including
    adjacent contexts and golden tests) that carried the same pinned values.
  - An attempted fetch of the merged head branch returned "couldn't find remote ref": the
    source branch had been deleted after the merge, another sign that the tree equality check
    was the wrong probe.
- Disposal: the local branch tip was not an ancestor of the default branch (its values landed
  through different commits), so the safe-delete form was not applicable. The worktree was
  clean. The branch stayed as an unpushed local backup with its tip recorded, per the
  directive.
- Outcome: no competing pull request, no review rounds on a merged head, no label changes on a
  completed issue. The assigned drive collapsed into a verified-closure report.

## Campaign evidence: a resume mandate whose open issue was already fully delivered

Supporting evidence for the version 1.2.0 addition. Generalized from a verified-live session;
identifiers are intentionally omitted.

- Context: a fleet of single-issue workers drove an issue-to-merge wave on one shared
  mono-repository. A worker's previous run died mid-drive (a fleet-wide provider outage). The
  relaunch directive ("resume your issue assignment") named one issue that carried an approved
  plan and the terminal plan-state label; the label had been exclusive for almost two weeks.
- Ownership probes passed: no open pull request named the issue, no assignee, no in-progress
  label, and no worker-naming activity in the recent window. On surface signals, work remained.
- The live audit disagreed. The issue timeline showed the plan had been approved days earlier,
  and that two pull requests — merged minutes apart a week before the resume, each saying
  "references" rather than a closing keyword — had delivered the plan's full scope in two lanes.
  The merge commits were ancestor-bound to the current default branch
  (`git merge-base --is-ancestor`). The default branch had since advanced further: a follow-on
  schema version had migrated parts of the contract the plan described, so even the plan's
  wording was partially stale.
- Terminal test, per the new branch: the issue's acceptance checklist (eight items) was
  enumerated and each item was verified against the current default-branch tip — zero residual
  environment reads in tracked sources, the contract document naming the file as the only
  source, the guarding tests registered in the fast CI tier, and the cross-issue record edit
  the plan required already present. The guarding test module (13 tests) ran green once inside
  the worker's own isolated worktree, which was then removed with its unpushed branch.
- Disposition: already-delivered report with the criteria reads, ancestor binds, and test
  result attached; closure recommended to the coordinator (the worker had no closing authority);
  one residual — a stale documentation claim owned by other lanes that had landed after the
  plan — was filed as a follow-up issue rather than folded in as a drive-by fix. Zero pull
  requests opened, zero labels changed, zero review rounds started.
- Decision value over the prior version: the named-pull-request terminal branch assumes the
  forge shows the delivery (merged state, closed issue). Here no surface signal showed it —
  open issue, approval label, gate-clear — and the correct terminal test was the acceptance
  enumeration plus ancestor binding plus guarding tests. A test-first delivery protocol made
  implementation doubly impossible: a failing test could not exist without manufacturing one,
  and an empty pull request cannot be opened. Both fabricate work, so "report and stop" is the
  only eligible disposition when the audit finds full delivery.

## Campaign evidence: a durable-learning duty yielded to a live sibling lane mid-publish

Supporting evidence for the version 1.3.0 addition. Generalized from a verified-live session;
identifiers are intentionally omitted.

- Context: a fleet ran many single-issue durable-learning ceremonies against one shared
  knowledge corpus over one day. Each ceremony used its own `skill/<slug>` branch and a lane
  worktree under the delivery checkout's `.worktrees/` directory, and the default branch
  received a steady stream of merges from sibling ceremonies.
- The ceremony's duplicate audit found no landed content for the intent at the synchronized
  default-tip revision and no open pull request touching the canonical artifact set. It did
  find a foreign worktree created minutes earlier on a matching slug, with the intended
  canonical file and its companion marked ` M` — but every content diff against the base was
  empty.
- The status lines were stat-level evidence, not liveness evidence: the owning session had
  written the files and then committed during the ceremony's own inspection window. The branch
  reflog located a signed commit with the same intent in its title and version line, landing
  between two of the ceremony's reads. `git ls-remote` minutes later showed the pushed branch;
  a repeated open-pull-request enumeration showed the sibling pull request with the same
  canonical paths in its file set.
- Coverage verification ran on the sibling's committed diff (`git show <their-commit> --
  <canonical-paths>`): it carried every decision branch the local session's evidence
  supported, plus two additional branches. With coverage verified, the ceremony yielded with
  zero writes — no branch, no commit, no adoption push — and reported the sibling's pull
  request as its learn outcome, in place of the durable write its mandate nominally demanded.
  The sibling lane stayed untouched throughout.
- Rule added: the invariant is exactly one canonical change per intent, not one branch per
  writer. A durable-delivery mandate is satisfied by a verified sibling publication. A
  missing-run or missing-pull-request surface at discovery time is not proof that a lane is
  dead; only reflog plus remote state plus a delayed re-read can show dead, parked, or live.

## Campaign evidence: resume through a long gap with a quoted provider error and superseded criteria

Supporting evidence for the version 1.4.0 addition. Generalized from a verified-live session;
identifiers are intentionally omitted.

- Context: an interactive session stopped during a restart while it waited on a plan-review
  dispatch. It stayed idle for more than two months. When a later turn ran during an
  infrastructure outage, the provider returned an HTTP 503 model-out-of-service error; the
  assistant row had empty content and the turn ended as failed.
- A recovery prompt from an outage coordinator then quoted that error text as "your previous
  turn stopped with" and asked to continue the interrupted task. The quoted text was an error
  payload from the failed turn. The last completed step was the plan-review dispatch before the
  gap, with no implementation commit.
- Evidence recovery: the active session store lacked the pre-failure messages after a database
  repair. A preserved pre-repair database copy held the full message stream. The failed turn
  appeared as an assistant row with empty content and a provider error field; the earlier turns
  carried the reasoning, tool calls, and the plan artifact.
- Workspace probes: `git worktree list` had no worktree for the planned branch, no local branch
  matched the task, and the scratch plan directory was gone. The shared checkout was detached
  at a different commit and carried an unrelated untracked file from another lane. It was left
  untouched.
- Forge probes: the issue was closed as completed about a month after the interruption. Every
  pull request that referenced the issue, in all states, showed merged release pull requests
  that delivered the changed configuration and validation rule. Two later merged changes
  retired one of the two originally required configurations and renamed the other; the renamed
  configuration still carried the intended behavior. The guard also accepted the new value.
- Disposition: verify the original criteria against the live default-branch tip, cite the
  closed issue and the merged pull requests, report the retired and renamed criteria with their
  superseding merges, and stop. Zero local writes, no recreated worktree, no competing pull
  request, no operational command from the quoted error text.
- Rule added: a quoted stopping text can be a provider error payload, not task progress. Also,
  an original criterion that fails on the current default branch can show intentional later
  supersession rather than partial delivery. Classify it from the later merge records. A long
  gap can also remove local work artifacts and leave a shared checkout owned by another lane;
  probe it read-only and leave it untouched.
