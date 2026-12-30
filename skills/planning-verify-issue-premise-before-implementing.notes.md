# Premise Checks: Notes

## 3.9.0 — the issue's own citations are premises

Source evidence: a read-only session that classified one feature issue. The session had to
answer "is this a requirements issue, a tracker, or obsolete?" from repository evidence.

What the cited-path check found:

- The issue asked for an update to a named operations page. The path did not exist. The
  repository kept only a differently named inventory page and a release-operations
  directory. Writing the named page would have created an unowned document.
- The issue cited a decision-record path and referenced that record as the direction to
  follow. A merged documentation closeout had removed the whole decision-record store.
  The policy text that the issue depended on still lived in a code docstring and in
  component pages, so the rule was usable, but only after the citation was re-anchored.
- The issue also asked for two related issues to be closed. Forge state was outside the
  session's evidence, so the disposition kept that ask live and named the uncertainty
  instead of reporting it done.

What the session also had to separate:

- One part of the requested behavior was already delivered and verifiable in the tree:
  an absent manifest produced a warning and the work continued.
- Another part was still fail-closed at a different production call site, so the issue
  was not obsolete. Checking one delivered branch is not enough to close a multi-site
  conversion; each cited gate needs its own current check.

Rule applied: grep every cited path in one pass, date each absence, re-anchor the
deliverable to the current owner, and state the re-anchoring in the reason.

## 3.5.0 — a collect-all report cannot use a validating reader

Source evidence: a plan review of a deployment-install issue. The plan promised one
report that lists every metadata mismatch below a deployment root, and named the
module's existing open helpers as the reader.

Observed in the reviewed source (generalized):

- The leaf reader took an expected mode parameter, and the plan read that parameter as
  "no mode check". The body still checked the owner, the expected group, and the node
  type, and raised before it returned any value.
- The directory reader raised a not-found or not-a-directory error for an absent or
  replaced item, which are exactly the states the report had to list.
- One premise row said an absent fixed directory "already reports cleanly". That held
  only for the write path, which creates the directory. It did not hold for the
  collecting pass, which must report absence as a row.
- The plan then contradicted itself: one section said an absent item is not reported,
  and another said every item reports presence.

Repair that the reviewer accepted: one local read loop that opens each path component
with `O_RDONLY | O_NOFOLLOW | O_DIRECTORY` from a retained directory descriptor, then
calls `fstat`. It returns presence, owner, group, mode, and type without enforcing any
of them. The plan records this as the only non-validating reader for the report, so the
validation owner stays single.

## 3.5.0 — policy facts the plan must read

Outcome classification applied: `already_fixed_on_branch` with deployment currency as the
remaining action.

## 2026-10: Prescribed-fallback close on an overtaken plan (v3.6.0 source case)

A minor documentation-consistency issue planned eight one-line edits to a frozen
decision-record store. Its plan carried a verified baseline, a review GO, and one
gating condition plus a matching fallback: the store was frozen pending a retirement
epic, and the plan prescribed that if the retirement's closeout deletes the store
first, the implementer records the verified findings on the owning record and closes
the issue as subsumed.

During the dwell, the closeout change merged and deleted the entire store directory
(78 files), closing the retirement epic. At dispatch the anchor sweep found:

1. `git ls-files <store-dir>` returned zero tracked files; the store guard test no
   longer named the store.
2. `git log --full-history --oneline -- <store-dir>` dated the removal to the
   closeout change, and its PR body carried a deliberate deletion inventory.
3. The owning epic issue was closed seconds after the closeout merged.

Because the GO'd plan itself prescribed the disposition for this exact trigger, the
implementer executed the fallback instead of re-planning:

1. Re-verified the plan's baseline findings at the plan's own commit
   (`git grep -l '^Status:' <plan-sha> -- '<store-dir>/*.md'` returned the same six
   files; `git show <plan-sha>:<store-dir>/index.md` re-read the cited rows).
2. Recorded the findings and the per-ask discharge map (all asks discharged by the
   deletion; two of the issue's four claims had already been refuted at plan time)
   as a comment on the closed owning record.
3. Closed the issue as subsumed with the trigger evidence in the closing comment.

Cost: zero source edits, no PR, no new review round. The verdict attached to the
reviewed prescription plus fresh trigger evidence. Without the prescribed-fallback
branch, the same dispatch would have produced either a blocked report or a re-plan
round spent authorizing a zero-work close.

Observed pattern:

- A path-policy table set an exact mode for some entries and left the field unset for
  others. The plan attributed the mode tuple to the entries that had no policy mode.
- The publisher module held the only mode authority for the unset entries.
- Several entries shared a group rule that resolved to an administrator group, not to
  the running user's primary group.

Rule applied: name one authority per expected value, and state which entries have no
policy rule. A test built on an unset policy field encodes a value that no owner states.

## 3.5.0 — report order against the protected stage

Observed pattern: the caller staged dependencies before it called the authorize step,
and the new report lived inside the final publisher. The report therefore arrived after
the expensive stage, which is the serial-discovery cost the issue reported. Repair:
a cheap read-only preview with the same field names in the caller before staging, with
the publisher check kept as the authority for identity.

## 2026-11: Converted checks need a per-check load path (v3.7.0 source case)

A review of a plan that converted many configuration checks from fatal raises
to logged warnings found one structural defect. The plan named a single post-load
validation pass behind the loader of the main settings model. Most listed checks
did not belong to that model. They hung off nested models of a second, larger
record type, and those records have their own loader and their own production
call sites (a supervisor and a validation module).

Effects the review named:

- The listed checks could not run through the chosen hook in production: no
  raise, no drift event. The conversion would have removed them silently.
- The plan named a fair-share validator family as converted, but only
  test modules construct that family; the live surface is a different model
  owned by another work stream. A hook on the main loader can never fire for it.

The revision split the conversion by load root, gave the second loader its own
optional log directory and standard-error fallback, and stated the disposition
of the family with no production load path. The review also required each
behavior test to load through the real loader rather than a private helper.

## 2026-11: Correct the doc anchors, then dispose per ask (v3.8.0 source case)

A planning probe for a "warn instead of fail closed" issue checked four kinds of
anchor against the tree before it proposed any file:

- Source sites. Two of the three named refusal sites still refused; one already
  warned under an existing drift mechanism. The plan reused that mechanism and
  forbade a second warning framework.
- The named documentation page. It does not exist as a tracked file. The page is
  retired and survives only as a section ledger in another document. The plan
  replaced the target with the owning release-operations pages and named the one
  ledger row that still points to the retired path.
- The named decision record. It has no file. The decision survives only as prose
  references from component pages. The plan cited those pages and did not treat
  the missing record as proof that the direction is wrong.
- The mechanism the issue asked to build. A merged change had already removed the
  last acceptance gate of that kind. The plan read the issue's "one acceptance
  path" as one warning shape over the existing seal record, not as new approval
  storage.

The disposition was not "obsolete". Part of the behavior already shipped, one
named site still refused, an opt-in flag still gated the warning, and the actor
that closed the superseded issues was a forge action that the tree cannot prove.
The prompt output enumerated the criteria that already held and the criteria that
remained. The prompt output also stated the two stale issue facts as uncertain
rather than restating them.

Rule applied: date a zero-match anchor for source sites, but for a documentation
page or decision record that the store retirement removed, name the owning page
that absorbed the content and plan against it. Then dispose per ask, not per
issue.

## 3.10.0 — a local load-path patch is not durable (source case)

Source evidence: a planning hand-off for a consumer issue whose code lives in a
separate repository. Before the plan, three premises were re-checked:

- All four named target pull requests were already merged. The alternate acceptance
  form (report each block with its cause) applied, and no delivery run was needed.
- The consumer-side supersession patch was closed without a merge. The owner fix was
  an open pull request in the owning repository.
- A local install had been patched by hand and reported active the day before. The
  installed copy held none of the change: a later sync from the owning repository
  replaced it. The installed digest equalled the owning default branch.

Rules the case supports:

1. Report an installed or deployed copy's state from a digest check against the
   required owning revision, never from an earlier report. Do not hand-apply a
   patch to the load path as the durable route.
2. A closed supersession patch in the consumer, plus an open owner fix, leaves the
   plan with a tracking action, not a code action in the consumer.
3. An accepted alternate acceptance form discharges the delivery criterion by
   evidence, not by a mock run.

## 2026-11: A usable-plan verdict needs more than premise truth (v3.9.0 source case)

Source evidence: a read-only request to state in one line whether a release-plan
file was a usable implementation plan. The file cited verified premise rows
(merged pull requests, absent scripts, untracked inputs), one residue pattern, and
one command per acceptance criterion, so every premise check passed.

The read found four defects that the premise checks cannot see (generalized):

- One instruction deleted a cited line range. A later instruction kept a
  sub-range of that range and gave no replacement text, so the stop rule would
  have been deleted and then edited as if it still existed.
- The file carried two header and revision blocks. The content had a preamble
  sentence before the second header, which shows a concatenation rather than an
  intentional revision.
- An unresolved item left the edit authority for another record open after the
  plan required that edit, so the implementation order could not start on a
  deterministic step.
- One item only said to update a state line, with no target text.

The verdict was `not usable`, with the four items named, and the answer stayed at
the requested one-line form plus a short justification. Rule applied: a plan file
is judged for execution, not only for premise truth; an edit that voids a cited
range, a structural duplicate, an unowned required action, and an unnamed change
each block use.

## 2026-11: Per-ask triage then vehicle selection (v3.9.0 source case)

Source: one planning session on an open bug issue in a fast-moving repository.
The issue body listed six asks. The issue was still open after the primary defect
was repaired.

Discharge map measured against the default-branch tip:

- A merged CI-repair change had already updated the five stale test assertions
  (found by `git log --oneline <merge-commit>..origin/main -- <test files>`),
  removed the dead selector write, and threaded an explicit selector into the
  rendered calls that the issue cited.
- One documentation example and one error-wrapper call site were still open; no
  default-branch commit after the merge touched either file.
- A merged CI repair also rewrote the selection page the issue flagged.

Vehicle selection: the repository had an open PR whose body closed the same
issue. Reading its diff (`git diff --stat origin/main...<branch>`) showed the
code fix, the documentation fix, and the dead-write removal, but no test pinned
the new precedence and no wrapper around the failing call. Reading its merge base
(`git merge-base`) showed the branch was cut before the CI repair, and its test
shards failed in the same modules that repair had touched. The plan therefore
reused the open PR: rebase, add the missing test and the wrapper, rebind checks.

Limitations: planning only. The disposition was not implemented or merged in this
session, so the rule is recorded as unverified and the example is illustrative.

## 2026-11: A retired documentation target is a relocation, not a void (v3.9.0 source case)

A documentation issue named a top-level runbook page. The issue was filed one day
before a merged documentation program deleted that page and moved its content onto
owner component pages. The anchor sweep at planning time found the page absent from
the tree, and the void branches returned either "close as subsumed" or "re-plan" with
no home for the content.

The remaining decision two void branches did not carry:

- The reported gap was content, not a location. A search of the surviving page tree
  found that no page described the procedure. A retired location does not retire a
  missing procedure.
- The replacement structure publishes a page registry that names the owning page for
  each subject. The plan selected the owner from that registry, not from the retired
  page's heading.
- A prior delivery branch against the retired page stayed open. A merge or a rebase
  of that branch restores the retired page. The plan supersedes that branch with a
  replacement pull request on the owning page and records the supersede reason.
- Page contracts bound the insertion. A test parses a fixed-form table header from
  the target page, so the new section avoided that header shape and kept the existing
  rows unchanged.

Result: the plan kept the issue as the work record, named the owning page, and stated
the relocation gap as residual scope. No page was re-created, and no issue was closed
as subsumed.

## 3.18.0 — plan-citation freshness at review time

Source evidence: a plan review of a release close-out issue in a fast-moving
repository. The plan carried a premise table with one check per issue row, and a
proposed verdict of GO.

What the review checked and found (generalized):

- Every change target held. Each cited file, line range, and missing-artifact claim
  matched the tracked tree, and the merge-state claims matched the forge.
- Two claims in the plan's own premise table were wrong. The table said a residue
  pattern matched 34 lines across a file of a stated length; a re-run returned 32
  lines in a longer file. The table also called one tag "the only remote tag" when
  the remote carried many tags. The conclusion the plan drew from both claims still
  held.
- Neither error changed the edit list or the disposition. Both were recorded as
  non-blocking blemishes with the correct values, and the verdict stayed GO.

Decision value that this case adds:

- The failing branch is not "the plan is wrong". It is "the review re-ran the
  author's commands". A count claim and a "the only such value" claim are cheap to
  re-run and cheap to get wrong.
- A wrong non-scoping claim must not be silently dropped: an implementer who anchors
  an edit on a wrong count edits an incomplete surface.
- A wrong non-scoping claim must not be upgraded to a blocker either: that turns a
  disclosure into a re-plan round for a plan whose selected change is sound.

## v3.9.0 evidence: clause ledger, authority conflict, paired commits (2026-11-07)

Source: one planning session on an issue that was deferred and replanned. The issue cited
four later issues. Two merged commits names its own issue id in the subject line, so the
issue id itself was a valid search key.

Findings, in a generic form:

1. A commit that cites the issue id discharged two of six named clauses: one script that
   called a CLI verb without its required positional argument, and one refusal message
   that named only the accepted values and not the observed one. The other four clauses
   stayed live, and the primary ask stayed open. A later, broadened design record kept
   the issue as an input.
2. A second commit in the same area relaxed one admission check and kept another refusal
   fatal. Read alone, the pair looks inconsistent. Read as a classification, it is the
   rule: one identity class is informational and one is enforced. The residual work is then
   to apply that classification to the gates the first commit did not cover, not to pick
   one of the two commit behaviors.
3. The issue's own proposal said to replace an allowlist refusal with a warning. The live
   decision record listed authentication and permissions as the classes that stay
   enforced. The plan kept the refusal and adopted only the proposal's clause about the
   message content.

Checklist that produced the finding:

```bash
git log --oneline --all --grep='#<issue>' -5          # the issue id as a search key
git log --oneline --all --grep='#<cited>' -5          # each cited issue
gh issue view <issue> --json state,labels,comments    # deferral and planner comments
git show <sha> -- <files>                             # clause-by-clause discharge
```

Limit: no implementation outcome follows from this session. The lesson records the
planning decision support only.

## 3.15.0 — a claimed installed-tree apply does not survive a re-provision

Source evidence: a planning pass for an issue whose body still described four pull requests as
blocked on a delivery helper. The helper is not source in the planning repository; it is a script
in an installed skill tree outside version control.

Observed sequence (generalized):

1. An early comment claimed the fix was applied by hand into the installed tree, with named backup
   files beside each patched script.
2. A later planning pass read the same installed script and found no trace of the change: the
   marker strings were absent, no backup files existed, and every script in the tree carried one
   modification time, minutes before the reading. The install had been re-provisioned from source
   and the manual apply was gone.
3. The durable change lived in an open source pull request. Its required checks failed on the
   branch head and passed on the default branch, so the failure was branch-introduced and belonged
   to the source lane.
4. The issue's stated blocker was already discharged: every named pull request was merged, two of
   them by the owner with a non-approval state label still applied. The remaining work was evidence
   collection and a closeout, not helper code.

Commands that produced the disposition:

```bash
grep -c -i '<change-marker>' <installed-script>        # 0 -> change absent
ls <installed-scripts>/*.bak-*                          # none -> no backup of the apply
stat -c '%y %n' <installed-scripts>/*                   # one time -> whole tree replaced
gh pr view <n> --json state,mergedAt                    # merged -> premise discharged
gh api repos/<org>/<repo>/commits/<default>/check-runs  # green on default, red on head -> introduced
```

Disposition: residual-only plan. Zero source changes in the planning repository, no in-tree patch,
no re-creation of the closed patch pull request. The plan named the source pull request as the
dependency and the installed-tree re-verify as the acceptance check.

Limit: the apply and the re-provision were observed only through file state, not through an install
log, so the re-provision is dated by modification time.

## Retrieval note

This file is a companion and is not part of normal retrieval. Keep rules in the main
entry.

## v3.19.0 — cross-session evidence sweep (2026-11-23)

Source: a model-fleet qualification session. The tracker and repository record showed no
run evidence for six registered workloads, so the session demanded fresh minimal-probe
runs per workload. A completed sibling session had already brought every workload live
through fleet autoscale and run full scored task dispatches against live replicas —
warmup probes returned success codes and each dispatch completed with full-length,
stop-terminated outputs, scored on a 13-item rubric, with raw response and log artifacts
in a scratch work directory. The user pointed at that session; recovery from the local
session store plus the scratch artifacts confirmed the stronger evidence, the weaker bar
was withdrawn, and the tracker closed as owner-validated. One workload still lacked a
production window for capacity reasons, recorded on the capacity tracker, and did not
block the close.

Lesson: search where sibling work leaves its evidence (session store by work-domain
title keywords; scratch report/response/log artifacts) before requiring a re-run, then
rank strength — stronger current-identity-bound evidence supersedes the weaker bar.

Verification: verified-local — the sweep found the sibling session by a two-word title
keyword, its message stream supplied the dispatch log and final report path, and the
scratch artifacts (per-model response records, dispatch log, report) confirmed each
claim before the close.

This file is a companion and is not part of normal retrieval.

## v3.21.0 — conversation draft versus published plan comment

Source evidence: an implementation handoff for a defect issue in a multi-session
repository. A planning session drafted a plan in conversation. The user then said to
implement that plan. During the handoff, another actor published a different reviewed
plan comment on the issue and applied the plan-verdict label. The implementation session
did not re-read the issue comments or label before changing code. Its first PR followed
the conversation draft, which chose the opposite retirement behavior from the published
plan, and the implementation review returned NO-GO. The follow-up commit and tests
realigned to the published plan; a fresh review returned GO and the PR merged.

Rule applied: fetch the issue's current plan comment and verdict label at implementation
handoff and again before PR publication when another actor can publish concurrently.
Compare the decisions with the handoff text. A conversation draft is not the issued plan;
the published plan comment controls when the two differ.

Limit: read-only knowledge capture from the session record and pull-request history. No
private identifiers are retained in this entry.

## v3.22.0 — premise confined to a preserved-work branch (2026-12-29)

Source evidence: one planning session for a defect record filed during an incident. The
issue body claimed the defect was present on the default branch and in a named deployed
release. The file the issue cited existed at the base commit, but no line in it used the
attribute the issue named, and no call site used the helper signature the issue assumed.

Checks and results (generalized):

- The premise token had zero matches in the cited file and in the repository tree at the
  base commit.
- `git log --all --oneline -S '<token>' -- <file>` returned exactly one commit, dated before
  the issue, on a branch held by an open pull request marked "do not merge" that preserved
  uncommitted incident bring-up fixes for later porting.
- The named deployed release commit also had zero occurrences of the premise token.
- The base commit already carried the issue's required behaviors. Four existing test nodes
  covering the withdrawal round trip, the absent-record return value, the generation guard,
  and a parametrized lock case passed at the base commit in a detached worktree.
- Triage of the issue's test list found one uncovered bullet: a stored record that belongs to
  another owner must be preserved rather than withdrawn. The production code enforced a
  stronger whole-identity check, but no test called the withdrawal function with a mismatched
  record. The plan added one residual behavior test (tamper one schema-valid identity field,
  assert the refusal exception and that the record file remains) and kept the rest as a
  verified closeout with a port-guard note for the future port.
- The reviewed plan then received a reviewer GO and stopped for finalization.

Limits: the local test run covered the four cited nodes only; full-suite green at the base
came from a hosted CI run bound to the exact base commit. The review round was not performed
by the author session.

## v3.23.0 — issue-body plan prose versus carrier inspection (2026-12-29)

Source evidence: a planning-author session on a CI-timing issue whose body carried
Requirement, Evidence, Reviewed plan, and Acceptance sections and claimed an independent
plan review GO. The issue had zero comments. The carrier inspection reported no plan and
no review, and routed to initial plan preparation. The body-proposed mechanism had merged
in a separate change shortly after the issue was created; that change referenced the
issue without a closing keyword, so the issue stayed open. At the recorded base commit
the mechanism was present, and a hosted run of the base commit showed every shard below
the time limit with wide margin when the full step wall time was measured. The session
wrote the canonical round-1 plan for the residual acceptance only: bind the recorded base
commit, record hosted per-shard step evidence, inspect per-case report phases, remediate
only on proven breach (split an over-budget case with assertions preserved, refresh
source-bound scheduling weights from a new hosted run, re-prove the partition tests), and
guard the unchanged behaviors. A fresh-snapshot re-prepare produced the same operation,
and publication readback verified.

Rule applied: carrier inspection owns plan and review artifact identity. Plan text and
verdict prose inside the issue body are requirements claims to verify at the base
commit, not an artifact and not a review event. When the mechanism already merged, the
canonical plan covers residual measured acceptance evidence and conditional remediation.

Limit: one planning-author session. No over-budget shard or case was observed, so the
remediation branch was planned but not executed. No private identifiers are retained.

## v3.24.0 — closed-unmerged gate and successor-owned re-plan (2026-12-29)

Source evidence: one implementation dispatch of a reviewed plan for an umbrella
qualification issue. The dispatch directed realignment when the plan and the current tree
conflict.

Checks and results (generalized):

- The plan named a dependency pull request as a merge gate. The pull request was `CLOSED`
  on the day after the plan review, with no merge.
- The plan target test module was absent. `git log --full-history` dated its removal to an
  owner-approved repository change that removed the workflow-contract test modules across
  the repository, with the recorded reason that a wrong workflow fails when it runs. The
  private-ancestor behavior tests from the plan had existed in that module before removal.
- The plan target documentation page was absent. History dated its removal to a later
  documentation reorganization.
- The cited workflow file had a different blob identity at the dispatch head. Its current
  form used namespaced sandbox isolation, a runner-owned execution directory below the
  system temporary directory, and a staged source clone verified against the source
  commit. The plan mechanism (runner-owned accessible execution directory plus staged,
  verified source) had merged through three pull requests: the first merged on the day
  the plan was reviewed, before the plan was finalized.
- A hosted run on the recorded source and workflow commits proved the restricted process
  started and ran the package runner, and reported terminal test counts with zero
  collection blocker. The remaining failure classes were split to an open child issue and
  a successor umbrella issue; one child issue closed.
- The open successor issue stated that it followed the prior issue and preserved its
  reviewed history, and it held its own approved plan. An open child issue stated that
  the parent issue remains the umbrella for the qualification work.
- Per-required-result disposition: the start-directory ask, the private-directory and
  isolation asks, and the exact-command ask were delivered by merged pull requests; the
  behavior-test ask was delivered and then retired with the removed module; the start and
  runner-execution proof came from the hosted run; the repeated hosted acceptance was
  owned by the successor family.
- Disposition: one evidence-backed realignment record posted as an issue comment, zero
  source changes, no pull request, no new re-plan round, issue kept open as the umbrella.
  A later main run failed on a different guard class that belongs to the open successor
  lane; the record named the gap and filed no duplicate issue.

Rule applied: a closed-unmerged dependency gate voids the plan permanently. When an open
successor issue already holds the re-plan and the parent is named as the umbrella, the
dispatch disposition is a zero-work realignment record, not implementation, not a new
re-plan round, and not closeout.

Limit: one realignment dispatch. The main-branch validation gap was recorded from the
existing run history only; no new hosted run was dispatched. No private identifiers are
retained.

## v3.25.0 — re-dispatch re-verifies a published realignment record (2026-12-30)

Source evidence: a second implementation dispatch for the same umbrella issue after the
zero-work realignment record from v3.24.0 was already published. The dispatch text still
carried the older approved plan and directed realignment when the plan and tree conflict.

Checks and results (generalized):

- The issue comment thread held a newer published plan revision, a plan-review comment,
  and the published realignment record from the earlier dispatch.
- The record's head was older than the current default-branch head. A history query for
  the record head to the current head found no commit that touched any cited target path.
- The named dependency pull request was still closed with no merge, the task branch had
  no pull request, the successor issue stayed open with its approved plan, and the child
  issue state matched the record.
- The anchor files stayed absent: the test module and documentation page were still
  removed, and the cited workflow file still used the replacement architecture.

Rule applied: the realignment record is write-once. The later dispatch verifies the
published record against the current head and adds no second record, no source change,
and no pull request when nothing relevant changed.

Limit: one re-dispatch. The default branch moved only by unrelated commits between the
record head and the dispatch head. No private identifiers are retained.

## v3.26.0 — a negative ancestry probe in a shallow checkout is inconclusive (2026-12-30)

Source evidence: one implementation dispatch that verified a reviewed plan's claim that a
long-merged prerequisite pull request had landed on the default branch.

Observation (generalized):

- The plan bound a minimum base commit from the merge of that prerequisite. The local
  checkout was shallow: `git rev-parse --is-shallow-repository` returned `true`, the
  retained `origin/main` window held far fewer commits than the project history, and its
  oldest retained commit postdated the prerequisite merge.
- `git merge-base --is-ancestor <merge-sha> origin/main` returned exit 1 for the merge
  commit that the forge pull-request record reported as `MERGED` with that exact
  `mergeCommit`. A bare reading of that exit code suggested a rewritten default branch or
  a false forge merge record.
- The oldest retained commit exposed the shallow boundary. The forge pull-request record
  (`gh pr view <n> --json state,mergeCommit`) supplied the merge authority, and the plan's
  bound blobs were checked at the bound base commit, where they matched.
- The ancestry probe was recorded as inconclusive because of the shallow boundary, not as
  evidence that the merge failed.

Rule applied: interpret a negative `git merge-base --is-ancestor` result only after you
check `git rev-parse --is-shallow-repository` and the oldest retained commit. When the
candidate predates that boundary, record the limit and use the forge merge state and
merge-commit object. Do not conclude that the default branch was rewritten or that the
merge record is false.

Limit: one dispatch, read-only. No de-shallowing fetch was attempted on the shared
checkout. No private identifiers are retained.

## v3.27.0 — the named mechanism must surface the classified states (2026-12-30)

Source evidence: one plan review of a monitoring change that promised classified dependency
readiness (missing, unreadable, rejected, unreachable) and an operator readiness record.

Observation (generalized):

- The plan reused the canonical credential reader for its classification table. The reader
  wrapped a missing file and every descriptor-check failure into one wrapped error, so the
  planned states could not be observed through the named mechanism.
- The flow's primary path answered from a control-style route without the credential. The
  planned shared probe followed control-first precedence, so the readiness record would read
  healthy with the credential absent; the issue's core acceptance criterion (a missing
  dependency visible as an unambiguous status) could not be met as written.
- The same collapse reached the CLI provisioning gate: one error type would make a genuinely
  missing file indistinguishable from an unreadable one, so an initial-creation branch could
  overwrite a malformed credential.

Rule applied: when a plan classifies states or records a readiness status, verify that the
named mechanism surfaces the distinct states and that the record is computed independently of
a production path that bypasses the dependency. Record the mechanism, the canonical identity,
and the test that proves the record fires when the bypassing path succeeds.

Limit: one plan review round, read-only; no implementation was performed. No private
identifiers are retained.
