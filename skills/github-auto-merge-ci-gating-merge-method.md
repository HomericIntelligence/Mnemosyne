---
name: github-auto-merge-ci-gating-merge-method
description: >-
  Diagnose why a GitHub pull request does not merge when checks, reviews, merge methods,
  rulesets, classic protection, labels, signatures, or queue ownership disagree. Use before
  arming auto-merge or admitting a reviewed head to a repository-owned merge queue, when a
  merge command with an explicit method is rejected because the queue owns the method, when
  protocol ceremonies remain while a merge is already armed, when a decorative state
  label may be mistaken for a merge gate, when a label-gated workflow keeps failing
  after the label changed, when every check is green but the merge state stays
  `BLOCKED` because a checkless rule such as `required_signatures` rejects an
  unverified commit, when a reviewer must decide whether to set the GO label
  after a required check was claimed as a success before that check ran, or when
  an armed request waits with zero check runs because a trigger label that starts
  CI was never applied, when the required gate check itself concludes `cancelled` on the
  current head while every other check is green, when a policy classifier denies a merge or
  arming call and a general user approval does not clear the denial, or when a `CONFLICTING`
  head shows green `pull_request_target` checks because no `pull_request` workflow can start.
category: ci-cd
date: 2026-07-30
version: "2.15.0"
user-invocable: false
verification: verified-ci
license: BSD-3-Clause
tags: [auto-merge, github, ci-cd, merge-method, required-checks, rulesets, review-threads, current-head-checks, merge-queue, toctou, armed-merge-race, ceremony-ordering, label-gating, cancelled-leg, cancelled-gate-check, checkless-rule, required-signatures, commit-verification, claim-before-check, verdict-time-check-state, stale-check-claim, trigger-label, zero-check-runs, conflict-suppression, conflicting-head, mergeable-state, pull-request-workflow-start]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/github-auto-merge-ci-gating-merge-method.history"
history-cleanup-date: "2026-09-20"
---

# GitHub Auto-Merge: CI Gating, Branch Protection, and Merge Method

**Supporting cases:** [notes](./github-auto-merge-ci-gating-merge-method.notes.md)

**Superseded content:** [history](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/github-auto-merge-ci-gating-merge-method.history)

## Overview

`mergeable`, `mergeStateStatus`, check conclusions, review decisions, auto-merge state, and
branch policy answer different questions. Diagnose the current PR head across all layers before
changing state. Merge authority is separate from review approval: an exact GO can authorize a
review verdict without authorizing an actor to arm, disable, adopt, or replace auto-merge.

The general diagnostics and several blocker patterns are `verified-ci`. Queue interlock and some
repository-specific policy transitions are `verified-local`; their boundaries are in the notes.

## When to Use

- A PR is `CLEAN`/mergeable and checks look green, but auto-merge does not fire.
- A merge command rejects `--rebase` or `--squash`, or the repository allows one method only.
- A direct merge call is rejected with `Repository rule violations found` because the base
  branch requires the merge queue.
- A PR queued for merge shows a null `autoMergeRequest` and looks unarmed.
- A batch merge command reports success, but no PR reached the queue.
- A list response and a single-PR read report different merge state for the same PR.
- Required contexts never post, appear twice, or show an old failure beside a newer success.
- `mergeStateStatus=BLOCKED` with green CI and unresolved review threads may remain.
- Every check is green and the PR is mergeable, but the state stays `BLOCKED` or `UNKNOWN` because
  a checkless rule such as `required_signatures` fails on an unverified commit and emits no check
  run to point at.
- Rulesets and classic branch protection impose a stricter union than either UI view suggests.
- A new required workflow creates a bootstrap deadlock because the required context does not yet
  exist on the target branch.
- Commit identity/signing, DCO, or PR-vs-issue labels keep a policy gate red.
- A shared queue encounters an auto-merge request it does not own.
- The latest branch is clean locally but merge-result CI fails after main drifts.
- A required aggregate check fails because one upstream matrix leg was cancelled at a job or
  workflow timeout, while every other leg passed and auto-merge stays armed.
- Auto-merge is already armed, protocol ceremonies (a final review record, thread resolution) remain, and you must order them.
- A decorative state label shows a non-mergeable verdict while the armed merge stays pending, and you must decide whether that label gates the merge.
- A verdict comment reports a required check as a success, but that run started after the comment, and the GO label decision depends on which result is real.
- An armed request stays open with merge state `UNKNOWN` or `BLOCKED` and the head has no check runs at all because a trigger label that starts CI was never applied.
- Every check on the head is green or skipped, but the required label gate's newest run concluded `cancelled`, and the merge state stays `BLOCKED`.
- A PR is `CONFLICTING`, every check that did run is green, but the expected CI workflow never started because GitHub suppresses `pull_request` workflows on a conflicting head.

## Verified Workflow

1. **Capture the reviewed head.** Record PR state, head OID, base, labels, review decision,
   `mergeable`, `mergeStateStatus`, `autoMergeRequest`, and the repository merge-method flags.
2. **Inspect current-head checks.** Query check runs for the recorded OID and group by exact name.
   Compare only the latest completed run per required context. A status rollup may retain stale
   failures or cancelled duplicates.
3. **Resolve the policy union.** Inspect both repository rulesets and classic branch protection:
   required contexts, strict/current-head behavior, approval counts, dismissal rules, signed
   commits, conversation resolution, and allowed merge methods. The stricter applicable rule wins.
   Classify each rule as **check-emitting** or **checkless**. A checkless rule has no context and
   emits no check run, so no rollup or check query can show that it is unsatisfied.
4. **Check non-CI blockers.** List unresolved review threads, missing human approvals, draft state,
   merge conflicts, required labels, commit signature/DCO failures, and required environments.
5. **Distinguish missing from failing.** If a required context never runs because of events or
   path filters, waiting cannot fix it. Correct the workflow/check-name contract or stage a safe
   policy transition after the context exists on the target branch. A `CONFLICTING` head is a
   distinct missing-event cause: GitHub starts no `pull_request` workflow at all, so only
   `pull_request_target` checks report. Resolve the conflict, then confirm a run starts on the
   new head.
6. **Respect ownership.** If another actor has an auto-merge request, a shared queue must not
   enable, disable, adopt, replace, or poll it as its own. GitHub exposes no conditional disable
   token that proves ownership across a race.
7. **Revalidate immediately before mutation.** Require `OPEN`, the expected head OID, unchanged
   policy, current checks, and any queue interlock. Apply state only within explicit authority.
8. **Verify the mutation.** Read back the auto-merge request or merge result, confirm the expected
   method/head, and continue monitoring current-head gates. On a queue-protected base, a null
   `autoMergeRequest` does not mean the arm failed; check `mergeQueueEntry` instead.

### Read-only snapshot

```bash
gh pr view <PR> --json state,isDraft,headRefOid,baseRefName,mergeable,mergeStateStatus,reviewDecision,autoMergeRequest,labels,statusCheckRollup
gh api repos/<OWNER>/<REPO> --jq '{allow_squash_merge,allow_merge_commit,allow_rebase_merge,allow_auto_merge}'
gh api repos/<OWNER>/<REPO>/rulesets
gh api repos/<OWNER>/<REPO>/branches/<BASE>/protection
gh api repos/<OWNER>/<REPO>/commits/<HEAD>/check-runs
```

List review threads via GraphQL and treat every unresolved thread as a blocker when conversation
resolution is required. An outdated thread (its diff line has changed) still blocks until it is
resolved. A thread blocks merge even with a passing review verdict and green checks. When every
required context has a current success run and the state stays `BLOCKED`, check threads before you
rerun stale failed or cancelled duplicates: reruns did not change the state in that case. The
acting agent owns the closure and needs no owner approval: verify each finding
against the current head, reply with one line of evidence (the fixing commit, or the reason the
finding no longer applies), and resolve the thread; then refresh because merge state may briefly
become `UNKNOWN`.

A permission-classifier denial of an action is not a repository rule that a human must approve it.
Do not bypass the denial and do not invent an approval requirement. Retry only through the normal
authorized path, and read the repository and user instructions to learn what is really required.
The denial reason can state the authorization that the action needs. When the reason requires the
user to name the gated action, a general reply such as "approved" or "continue" does not clear the
denial, and the same command is denied again. Report the denial reason verbatim, give the user the
exact command to run, and continue independent work. The denial clears on a user approval that
names the action, or when the user runs that command. Do not repeat the call to test a vague
approval.

### Merge-method and check rules

- Detect allowed methods from repository settings; never hardcode a personal preference.
- Classify each label into one of three classes before you reason about it: policy-required (blocks
  merge), decorative/state (does not block), or trigger (starts CI). A missing trigger label means
  the head has zero check runs; no result exists and none will appear while the label is absent.
  Apply a trigger label only within explicit authority, then verify that a run starts on the
  current head before you read any result.
- A required check is identified by its exact posted name, not workflow filename or guessed job ID.
- `strict_required_status_checks_policy=false` can allow a prior-SHA success; if current-head
  validation is intended, require the strict/current-head policy explicitly.
- When a check is rerun, select the newest run for the PR head by timestamp/ID. Do not call a stale
  red entry an active failure.
- If CI tests the synthetic merge result, reproduce by integrating current main and running the
  exact job command. A clean branch-only run is not equivalent.

### Cancelled-leg blocker on an armed merge

A required aggregate check can fail because one upstream matrix leg was cancelled, not because
content broke. The signature: every completed leg is green, one leg is `cancelled`, and the
aggregate failure message names the cancelled leg (for example `required job did not succeed:
<leg> ('cancelled')`). The usual cause is a job or workflow timeout after a runner hang.

Classify before you act:

1. List the tests the cancelled leg owns. If none of them touch the change surface, the cancel
   is probably environmental.
2. Read the same leg's duration on a recent green run at a nearby head. A leg that completes in
   minutes there did not hang for hours because of a change outside its surface.
3. If both checks agree, rerun only the failed and cancelled jobs:
   `gh run rerun <run-id> --failed`. An armed auto-merge fires when the leg returns green.
4. If the leg owns changed tests or the comparator is inconclusive, treat the failure as real
   and debug the hang as a content problem.

Do not rebase, push, or disable the armed request to clear this blocker: none of them repairs
a cancelled leg, and a push discards the reviewed head.

### Label-gated workflow after a label change

A re-run uses the same commit and original event payload, but the gate can obtain labels from
another source. Inspect the workflow before you select recovery:

- **Event-payload gate:** expressions such as `github.event.pull_request.labels` read the frozen
  payload. A re-run replays the old label set and reports the old decision. Require a successful
  run that the `labeled` event created after the label mutation on the same head. The failing
  step's `env` block can confirm the superseded labels.
- **Live-label query:** a step that calls `gh pr view <PR> --json labels`, the REST API, or
  GraphQL reads current pull-request labels when the re-run executes. After you confirm the
  current labels and same head OID, `gh run rerun <run-id> --failed` can clear the old failure
  without a source change or another label event.

Classify a label-gate failure before you touch content:

1. Group runs by exact required name and head. An older failure beside a newer success on that
   head is historical, not the current check result.
2. Read the workflow and failing log. Do not infer the label source from the gate name or an old
   failure. Select a fresh label-event run for a payload gate or a same-head re-run for a
   live-label query.
3. Verify current labels, exact-head check runs, and required pull-request checks after recovery.
   A run on an old head is never evidence for a new head.
4. Arm auto-merge only within your authority after the required checks pass. Do not push, rebase,
   or edit a label only to force an event when a valid same-head run can supply the evidence.

A draft pull request cannot receive the state label, so a gate that needs the label does not start. Mark the pull request ready first.

### Cancelled gate check on the head

A required gate run can end `cancelled` on the current head — for example, cancelled by a
concurrent label operation or a run-management race. The signature: every other check on the
head is green or skipped, the required gate's newest run is `cancelled`, and the merge state
stays `BLOCKED`. No completed gate run exists on the head, so neither recovery above applies:
an event-payload gate has no failed job set that a rerun can select, and an old-head run is
never evidence.

A pass/skip filter over the check list hides a cancelled conclusion. Query the head directly:

```bash
gh api repos/<OWNER>/<REPO>/commits/<HEAD>/check-runs \
  --jq '.check_runs[] | select(.conclusion != "success" and .conclusion != "skipped" and .conclusion != "neutral" and .conclusion != null) | {name, status, conclusion}'
```

Repair by re-firing the gate's event: remove the trigger or policy label, confirm the removal,
then re-add it. The fresh `labeled` event starts a new run on the same head with the current
label set. This recovery is label-source-agnostic — it works for an event-payload gate and for
a live-label query — which makes it the safe choice when the gate's label source is unknown or
a rerun cannot supply the evidence. Verify that the new gate run on the head concludes
`success` before you read the merge state again. The label cycle also restarts the normal CI
workflows on that head.

Do not use this repair when a completed gate run already exists on the head and only its
verdict is stale: the event-payload/live-label classification above governs that case.

CI checks out the pull request head, not a merge with the base. If the base branch merged a new CI script after the branch point, the head lacks that script and lint fails. Merge the base branch into the head. That push moves the head and voids an earlier GO, so review the new head again.

### Queue ownership and direct review

GitHub's enable-auto-merge mutation can include an expected head, but disable-auto-merge has no
equivalent ownership nonce. Reading `autoMergeRequest` later cannot prove which actor owns it.
Therefore a shared queue fails closed whenever `autoMergeRequest` is non-null. It may perform a
separately authorized conditional normal merge against the reviewed head, but must not disturb
the external request.

An exact review GO establishes the requested verdict on the reviewed OID. Before any merge action,
separately prove merge authority, current head identity, required checks, human review count, and
queue/auto-merge ownership.

### Repository-forced queue admission

On a queue-protected base, direct merge mutations are structurally rejected. The REST
`PUT /repos/<OWNER>/<REPO>/pulls/<N>/merge` call returns HTTP 405 with
`Repository rule violations found: Changes must be made through the merge queue`. Use
`gh pr merge <N>`: the CLI detects the queue policy and enqueues the PR. Its output
`The merge strategy for <BASE> is set by the merge queue` is informational, not an error.
A repeated `gh pr merge <N>` prints `already queued to merge`; read it as a hint only, because it
was seen for a PR whose `mergeQueueEntry` was null. Confirm with the query below. If the entry is
null, enqueue directly with the GraphQL `enqueuePullRequest` mutation (`pullRequestId`,
`expectedHeadOid`). A transient server error on the mutation is safe to repeat. Poll `gh api repos/<OWNER>/<REPO>/pulls/<N>` until `merged_at` is non-null, and
treat the merge-group run for the base as the merge validation evidence.

Verify the admission through `mergeQueueEntry`, not `autoMergeRequest`:

```bash
gh api graphql -f query='
query($n:Int!){repository(owner:"<OWNER>",name:"<REPO>"){
  pullRequest(number:$n){mergeStateStatus mergeQueueEntry{state position}}}}' -F n=<PR>
```

GitHub leaves `autoMergeRequest` null for a PR that a queue owns. A null value therefore looks
like a failed arm. A `mergeQueueEntry` with a state and position proves the admission. Use
`--auto` alone. The queue supplies the method, so a method flag adds only the informational
strategy message. The flag is `--auto`; `--auto-merge` is rejected as an unknown flag. Read merge
state per PR with `gh pr view`. A list response can report `BLOCKED` for a PR that a single-PR
read reports as `CLEAN`.

When a queued PR leaves the queue without merging, read the removal reason from its timeline
(`timelineItems(itemTypes:[REMOVED_FROM_MERGE_QUEUE_EVENT]){... on RemovedFromMergeQueueEvent{reason}}`)
and the failing job of its merge-group run. If one infrastructure error, such as a package download
returning HTTP 503, failed the whole group, every entry in that group is removed together. Queue
the same head again and confirm with `mergeQueueEntry`. If the same PR is removed again with a
rule reason (for example `branch_protection_failure`) while its peers merge, stop re-queueing:
the cause belongs to that PR, so diagnose it or replace the PR.

`gh pr merge --squash` on a queue-protected base without `--auto` prints
`The merge strategy for <BASE> is set by the merge queue` and exits with a non-zero status. That
message is the queue signal for the direct form too. Do not read the non-zero exit as a policy
failure, and do not try another method flag. Repeat the command with `--auto`. The second call
prints `already queued to merge` when the first call changed nothing, and the PR state stays
`OPEN` until the queue merges it.

### Queue-admission wedge during a GitHub-side degradation

The admission flow above assumes a healthy queue back-end. During a forge-side incident it is
not, and the failure is silent. The signature: every required check reports `SUCCESS`,
`mergeable` is `MERGEABLE`, auto-merge is armed, and yet no `gh-readonly-queue/...` branch is ever
created. The `mergeQueueEntry` stays `null` for hours, and a freshly triggered required-checks run
sits `queued` with zero jobs, or dies at startup, for hours.

Check the enrollment directly before you touch anything else:

```bash
gh api graphql -f query='
query($n:Int!){repository(owner:"<OWNER>",name:"<REPO>"){
  pullRequest(number:$n){mergeQueueEntry{state position}}}}' -F n=<N>
gh api graphql -f query='
query{repository(owner:"<OWNER>",name:"<REPO>"){
  mergeQueue(branch:"<BASE>"){entries{totalCount}}}}'
```

A `null` entry with `totalCount: 0` on the base queue, with a green rollup, is an admission
failure. It is not a repository misconfiguration and not a race you can win. Corroborate it with
the incident's job-level symptoms before you classify it: jobs created with zero attempts, dynamic
scan workflows failing at startup, or artifact upload/finalize requests answered with HTML instead
of JSON.

Remediations that do not create admission — do not cycle them repeatedly:

- Closing and reopening the pull request to retrigger events.
- Disabling and re-enabling auto-merge.
- Dispatching the affected workflow manually and expecting the arm to pick it up.
- Cancelling or re-running the zombie required-checks run. The rerun, cancel, and force-cancel
  endpoints return mutually contradictory errors ("already running", "completed", "not been queued
  yet") for the same run. Treat the run as unmanaged, not fixable.
- Direct merge. The ruleset rejects it, and there is no bypass actor to appeal to.

The required gate passing tells you nothing about admission. The queue admits the pull request
when the back-end recovers. Gate your next action on `mergeQueueEntry` becoming non-null (position
1), not on the auto-merge request alone. If the stall is incident-linked and urgent, hand an
evidence packet (zero-attempt jobs, incident timestamps, the read APIs) to a maintainer for a
provider support ticket; otherwise wait for the back-end.

The same family appears on tag-triggered release runs: every required job passes and the run sits
at `waiting` while the release and publish jobs never start. Their blocker is the release
environment's named required reviewer. The run clears only when that person approves the deployment
in the UI. It is not a failed gate, and it must not be "fixed" by re-running, editing the workflow,
or re-cutting the tag.

Non-obvious boundary: a green rollup never implies enrollment. The enrollment evidence is the queue
entry itself, not any check conclusion.

### Ordering against an armed merge

An armed auto-merge fires as soon as the last gate clears. It does not wait for
remaining protocol steps. When ceremonies remain:

- Deliver each remaining record before you clear the final gate. For example,
  publish the terminal review before you resolve the last foreign thread.
- Or disarm, complete the ceremonies, and re-arm.
- Do not schedule ceremony work after the gate that the armed merge watches.

Treat decorative state labels as non-gating unless a ruleset or protection rule
requires them. An armed merge does not wait for them, and their presence or
absence does not block the merge. Only labels that policy requires are blockers
(see the PR-vs-issue label blocker below). Check the policy union before you
read any label as a gate.

### Checkless rules block without a red check

A ruleset can require a property that GitHub evaluates itself and never reports as a check
context. `required_signatures` is the common case: the rule carries no `parameters` and no
context, and it fails the merge on every commit whose signature the forge cannot verify.

The symptom is a merge state that stays `BLOCKED` or `UNKNOWN` while every check conclusion is
`SUCCESS`. Do not treat that combination as a flaky rollup or a pending mergeability
calculation. Check the two properties directly:

```bash
# A checkless rule has null parameters and no context.
gh api repos/<OWNER>/<REPO>/rules/branches/<BASE> \
  --jq '.[] | select(.type=="required_signatures") | .parameters'
# Confirm no check run represents the rule.
gh api repos/<OWNER>/<REPO>/commits/<HEAD>/check-runs \
  --jq '[.check_runs[].name] | map(select(test("sig|sign";"i")))'
# Verify the commit itself, not the local signing configuration.
gh api repos/<OWNER>/<REPO>/commits/<HEAD> --jq '.commit.verification'
```

An empty `parameters`, an empty name match, and `verified: false` together identify the blocker.
Read `verification.reason` before the repair, because the reason selects the rewrite:

- `unsigned`: no signature exists. Re-sign the unchanged head.
- `no_user`: the signature verifies against a key that the account registered, but the committer
  email is not attributable to a forge account. A re-sign alone preserves the committer identity,
  so reset the author and committer to the account's verified identity in the same amend, then
  sign. A valid key fingerprint does not clear the rule while the reason is `no_user`.

A signed rewrite does not change file content. Do not wait for a check to turn green, because
no check exists to turn green.

### Common blockers

- **Unresolved threads:** all checks green but conversation-resolution policy blocks merge.
- **PR-vs-issue label:** policy reads pull-request labels; applying the same label to the linked
  issue does not satisfy it.
- **Signature/DCO:** author, committer, signing key, and trailer policy disagree; verify the commit,
  not only local configuration.
- **Conflicting head suppresses CI:** a `CONFLICTING` PR starts no `pull_request` workflow. Only
  `pull_request_target` checks report, so a green gate, label, or provenance check is not test
  evidence. Resolve the conflict, then verify a run starts on the new head.
- **Checkless signature rule:** `required_signatures` blocks an unverified commit with no check
  run and no context. A fully green rollup does not satisfy it.
- **Bootstrap:** a PR cannot satisfy a newly required context that is not emitted by the target
  branch. Land the workflow first, observe the exact context, then require it.
- **Advisory gate:** move advisory diagnostics outside the required aggregate rather than weakening
  the required gate's meaning.
- **Truncated automation:** an empty review-thread result is not success unless logs reached the
  tool's explicit analysis-complete marker.
- **Cancelled matrix leg:** an upstream leg cancelled at a timeout fails the required aggregate
  although content is green. Classify leg ownership and comparator timing, then rerun failed
  jobs only.
- **Label-gate recovery:** an event-payload gate replays the old labels on re-run and needs a
  fresh label-event run on the same head. A live-label query can re-evaluate current labels on a
  same-head re-run. Inspect the workflow and select the newest run for each exact required name.
- **Claim before check:** a verdict comment can report a required check as a success while that
  run has not started. The claim then describes no result. Read the check results before you
  accept the claim or act on the label. Compare the run `created_at` with the comment `createdAt`.
  A run that started after the comment cannot support it. When the result is a failure, record
  that failure in the verdict comment. When a prior lane already set the GO label against a
  verdict that is not a clean GO, or against checks that did not pass at that head, report the
  unmet conditions to the owner. Do not remove the label unless the task authorizes removal.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Treat `mergeable=true` as merge-ready | Treat `mergeable=true` as merge-ready | Policy, review, checks, or threads may still block | Inspect every layer on the current head |
| Trust the status rollup at face value | Trust the status rollup at face value | It can contain stale and duplicate runs | Group exact names and select latest per head |
| Wait for a required check that never triggers | Wait for a required check that never triggers | No check event will ever post | Repair event/path/name wiring or stage policy |
| Hardcode `--rebase` or `--squash` | Hardcode `--rebase` or `--squash` | Repository settings can forbid it | Detect allowed merge methods first |
| Resolve a review thread without a reply | Resolve a review thread without a reply | Evidence and reviewer context are lost | Reply with the fix, then resolve and refresh |
| Put the GO label on the linked issue | Put the GO label on the linked issue | PR policy reads PR labels | Mutate and verify the pull request label |
| Disable an external auto-merge request | Disable an external auto-merge request | No conditional disable proves ownership | Shared queue fails closed and stands down |
| Direct merge on a queue-only base | Called the REST merge mutation against a merge-queue repository | The repository rule rejects every direct merge method with HTTP 405 | `gh pr merge <N>` detects the queue policy and enqueues; confirm with `already queued` |
| Read a queued PR as unarmed | Armed auto-merge, read back `autoMergeRequest`, saw null, and re-armed | A queue-owned PR leaves `autoMergeRequest` null by design | Verify with `mergeQueueEntry` state and position, not `autoMergeRequest` |
| Batch-arm with the wrong flag | Looped `gh pr merge --auto-merge` and piped the output | `--auto-merge` is not a flag; the piped error hid every failed call | Use `--auto` and confirm each PR reached the queue |
| Read a green rollup as "nothing left blocks" | Saw 24 `SUCCESS` conclusions with no failing context and concluded the merge state was stale | The blocker was `required_signatures`, a checkless rule with null parameters. No check run existed to fail, so the rollup was correct and irrelevant | Enumerate the ruleset rules and classify each as check-emitting or checkless before you trust a green rollup |
| Re-enqueue without changing the head | Called `gh pr merge --auto` again on the same unverified head | The queue refused admission and the command exited without a message, so a retry only masked the cause | When enqueue is silently refused on a green PR, verify the commit signature rather than re-arming |
| Re-sign an unattributable commit | Re-signed the head with the registered key and pushed | The reason was `no_user`: the committer email was not attributable to the account, and the re-sign preserved it | Read `verification.reason`; for `no_user`, reset the author and committer to the account's verified identity before signing |
| Call empty review output clean | Call empty review output clean | The tool may have truncated before analysis | Require its completion marker |
| Debug content for a red required check | Read the armed merge's failing required check as a content regression and started a diff investigation | The aggregate check failed only because one matrix leg hung to the workflow timeout and was cancelled; the leg owned no changed tests and ran in minutes at nearby heads | Match the gate message's cancelled leg to the change surface and a comparator run; rerun failed jobs only |
| Clear the final gate before the terminal record | Resolved the last foreign thread while the terminal review publication still pended under an armed merge | The armed merge fired within minutes of the gate clearing and landed before the ceremony completed | Deliver remaining records before the final gate clears, or disarm and re-arm |
| Read a decorative state label as a merge gate | Expected a non-mergeable state label to hold an armed merge | The label was not policy-required; the armed merge stayed pending and ignored it | Check the policy union for label requirements; gate on reviews, threads, and checks |
| Re-run an event-payload label gate | Applied the required label, then ran `gh run rerun <run-id> --failed` on the pre-label run | The re-run replayed the original event payload, so the gate step read the superseded label set from `env` and failed again | For a payload gate, require success from the run whose `created_at` follows the label mutation; do not apply this rule to a gate that queries live labels |
| Accept a verdict's check claim of success | A reviewer comment reported `Required check: success` and a lane set the GO label. The check run started after the comment and concluded `failure` | The claim had no result behind it. Two lanes reviewed one head, so the GO decision rested on a claim, not on the check result | Read the check results at the head, compare their `created_at` with the comment `createdAt`, and state the real result. Report unmet label conditions to the owner |
| Wait on an armed request with no check runs | Auto-merge was armed and left overnight; merge state stayed `UNKNOWN` for more than a day; the head had zero check runs | No workflow had started, because the trigger label that gates CI was never applied. Waiting could not produce a run, and no failing check existed to diagnose | Classify labels as policy, decorative, or trigger; when a trigger label is absent, apply it within authority and verify a run starts on the current head |
| Wait on a cancelled gate check | Every check on the head was green or skipped except the required label gate, whose newest run was `cancelled`; the merge state stayed `BLOCKED` | A cancelled run never completes, so waiting produces nothing and a failed-job rerun has no completed gate run to repair | Remove and re-add the label to fire a fresh `labeled` event; verify the new gate run on the same head concludes `success` |
| Read a green `pull_request_target` check as test evidence | Saw the gate and provenance checks pass and treated the head as reviewed while the PR was `CONFLICTING` | No `pull_request` workflow had started, so no test ran. Only `pull_request_target` checks report on a conflicting head | Check `mergeable` first; resolve the conflict, then require the CI workflow to start on the new head |
| Read a general approval as clearing a denied merge | The policy layer denied a bulk merge arming call; the user then replied "approved" and the general instruction "continue" | Neither reply named the merging action, which the denial reason required, so the same call would be denied again | Read the denial reason as the authorization requirement; ask for an approval that names the action, or give the user the exact command to run |

## Results & Parameters

| Parameter | Rule |
| --- | --- |
| Identity | Repository, PR number, base, and reviewed head OID |
| Check selection | Exact required name; newest run on current head |
| Protection | Union of applicable rulesets and classic protection |
| Review | Required count plus unresolved-thread policy |
| Merge method | One enabled by target repository settings |
| Auto-merge ownership | Non-null external request makes shared queue stand down |
| Queued-PR readback | `autoMergeRequest` null is expected under queue ownership; use `mergeQueueEntry` |
| Arming flag | `--auto` only; the queue sets the method and `--auto-merge` is invalid |
| Mutation precondition | PR open, head unchanged, gates current, authority explicit |
| Bootstrap ordering | Emit context on target branch before requiring it |
| Ceremony ordering | Deliver remaining records before the final gate clears, or disarm and re-arm |
| Cancelled-leg recovery | Classify by leg ownership plus comparator timing; rerun failed jobs only; do not push or rebase |
| Label gating | Only policy-required labels block; decorative state labels do not |
| Trigger labels | Start CI. An absent trigger label yields zero check runs, not zero results; apply it within authority and verify a run starts on the current head |
| Label-gate recovery | Inspect whether the gate reads event labels or queries live labels. Use a fresh label-event run for the payload case; use a same-head rerun for the live-query case after confirming current labels and head. Never substitute an old-head run |
| Cancelled gate check | No completed gate run exists on the head, so rerun and wait cannot repair it. Remove and re-add the label to fire a fresh `labeled` event; source-agnostic recovery when the gate's label source is unknown |
| Conflict suppression | A `CONFLICTING` head starts no `pull_request` workflow; `pull_request_target` checks can still pass. Resolve the conflict and require a run on the new head before you trust green |
| Verdict check claim | Accept a required-check result only from a run whose `created_at` precedes the verdict comment; a later run cannot support the claim |
| Label authority | Set the GO label only on a clean GO with passing required checks at the reviewed head; report an unmet condition instead of removing a foreign label |
| Verification | Read back request/result and continue current-head monitoring |

The successful outcome is either a precisely identified blocker with a safe remediation, an
auto-merge request armed by its authorized sole owner, or a conditional merge/queue admission tied
to the reviewed OID. Project-specific state machines and command transcripts are in the notes.
