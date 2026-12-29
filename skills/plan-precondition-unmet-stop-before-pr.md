---
name: plan-precondition-unmet-stop-before-pr
description: "Stop before you open a pull request when an approved plan turns out to be an operator procedure with no code change, or when the artifact it modifies does not exist yet. Use at implementation start, after you read an approved plan and before you commit, to separate a missing precondition from a missing capability so you report the difference and do not manufacture scope. Also use when the plan's pass rule lists the expected fields of a generated record and you must learn offline whether the real function still produces exactly those fields. Also use when the last status on an operational issue says it is blocked on a defect in tooling owned by another repository, and a merged change in that tool may correct only some of the documented root causes. Also use when the plan names a command or module that a merged breaking change retired, an existing test locks that surface absent, and the documented successor already satisfies the requirement."
category: tooling
date: 2026-11-01
version: "1.3.0"
user-invocable: false
tags:
  - approved-plan
  - precondition
  - blocked-work
  - decision-needed
  - no-circular-justification
  - scope-discipline
  - operational-procedure
  - pass-rule-verification
  - computed-record-fields
  - inherited-blocker
  - external-tool-defect
  - partial-fix
  - root-cause-coverage
  - guarded-apply
  - live-state-readback
  - retired-target
  - breaking-change
  - successor-surface
  - absence-lock-test
  - migration-mapping
  - dry-run-evidence
---

# Stop Before a PR When a Plan's Preconditions Are Unmet

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-01 |
| **Objective** | Decide at implementation start whether an approved plan can produce a pull request, and report a genuine block instead of fabricating one. |
| **Outcome** | Operational. The rule separated a missing artifact from a missing capability, produced a precise block report, and prevented an empty pull request. |

An approved plan is authorization for its own steps. It is not evidence that
those steps can run now. Approved plans are written before the work starts, so
they can name artifacts that do not exist yet and steps that no session can
perform. Read the plan for two things before you change any file: does it
contain a step that changes this repository, and does each input that step
needs exist?

## When to Use

- You are told to implement an approved plan and open a pull request.
- The plan's steps are administrative, release, or operator commands that act on a named artifact such as a release draft, a manifest, or a deployment root.
- The plan says the work happens at a future point, such as after a cut, a release, or another issue's merge.
- The last status on an operational issue says it is blocked on a defect in tooling owned by another repository.
- A merged change landed in the tool repository after the failed run, and you must decide whether it lifts the block.
- The plan names a module, file, or command that does not exist at the dispatch commit, and a merged breaking change removed it.
- An existing test asserts that the retired command is absent from the installed entry points or the command surface.
- A migration table or release note maps the retired command to a successor command.
- The successor command may already contain the requested option, configuration field, and worker wiring.
- The issue's verification asks for a live end-to-end run, but that run would start an agent or change remote state.
- You must report a block and you want the report to name the real cause.

## Verified Workflow

### Quick Reference

```bash
# 1. Does the plan edit this repository at all?
grep -niE "no code change|code changes \(none\)|out of scope" <plan-file>

# 2. Does the artifact every step depends on exist right now?
test -s "<draft-or-manifest-path>" || echo "precondition unmet: artifact absent"

# 3. Is the capability absent, or only the artifact?
<probe the protected surface> || echo "capability probe: denied"

# 4. Is an inherited external-tool block corrected completely? (read-only)
gh issue view <blocker-record> --repo <tool-repo> --json state,closedByPullRequestsReferences,body
gh api "repos/<tool-repo>/commits?path=<tool-path>&per_page=10" \
  --jq '.[] | [.sha[0:8], .commit.committer.date, (.commit.message | split("\n")[0])]'

# 5. Is the absent target a deliberate retirement with a successor? (read-only)
git log --follow --oneline -- <absent-path> | head
git log --diff-filter=D --oneline -- <absent-path>
rg -n '<retired-command>' tests/ docs/ pyproject.toml

# 6. Does the successor already hold the requirement?
<successor-command> --help | rg '<option>'
<successor-command> <scoped-args> --<option> <value> --dry-run
```

Treat a hit on the first command as a stop signal. Treat an absent artifact as
a reason to report the block, not a reason to create a stand-in. Do not use the
active or apply command to test whether an inherited block is lifted. Treat an
absent target that a merged breaking change retired as a supersession, not as
a missing precondition. Do not re-create the retired surface.

### Suggested Approach

1. **Classify the plan before you touch a file.** Read the objective, the
   out-of-scope list, and every acceptance criterion. If no step edits tracked
   files, the plan is an operational procedure. A branch from that plan holds
   no change, so a pull request would be empty or invented. State this plainly
   and do not invent a code step to justify the branch.

2. **Name the load-bearing input and test that it exists.** Most operational
   plans depend on one artifact: a draft, a manifest, a staged image, a
   permission. Find it in the plan text, then check it with a read-only
   command. Use `test -s`, `ls`, a tag lookup, or a search of the tree. A plan
   that says "after the draft is created" is not executable while the draft is
   absent, even though the plan is approved.

2a. **Re-verify an inherited external-tool block before you repeat it.** When
   the last status says the work is blocked on a defect in tooling owned by
   another repository, treat that status as a premise. Read the blocker record
   state and its closing pull-request references. List the merged commits that
   touch the tool path since the failed-run revision. Do not use the blocker
   record state alone in either direction: a record can stay open after a
   partial or full correction lands without a closing reference, and a merged
   commit on the tool path can correct only one cause. Read the root-cause list
   in the blocker record and map each cause to the merged change:

   - `complete`: every named cause has a merged correction. The block can lift
     when the other preconditions also hold.
   - `partial`: one or more causes have no merged correction. The block stands.
   - `none`: no merged change touches a cause. The block stands.

   Do not run the fail-closed active or apply command as a probe of whether the
   block is lifted. If a partial correction satisfies the remaining evidence
   gate, the command performs the live write; if it does not, the retry repeats
   the known failure. Use only the command's dry-run mode and live read-only
   readback as probes. Record the governed state that still differs from the
   desired baseline and the exact remaining transition, so the operator
   receives the residual work.

2b. **Distinguish a deliberate retirement from a missing artifact.** When the
   plan's target does not exist, date the absence with `git log --follow` and
   `git log --diff-filter=D`. Read the removing change and its release policy.
   When the removing change is a breaking change that states removed commands
   have no compatibility path, or an existing test asserts that the retired
   command is absent from the installed entry points, do not re-create the
   surface. A re-created command or option fails the absence test and
   contradicts the merged decision.

   Find the documented successor. A migration table or release note usually
   maps the old command to a new one. Verify the successor against the
   requirement, not against the plan text. Check that the shared parser
   registers the option, that the configuration builder carries the value to
   the coordinator, and that the coordinator passes it to the production
   worker pool. Check the existing tests for propagation, invalid-input
   rejection, and worker resolution. If those tests already cover the
   contract, they are the guard. Do not add duplicate tests.

   When the contract already holds, the disposition is closeout, not a block
   report. Make no file edits. Run the focused existing tests. Record the
   removing change, the absence-lock test, the migration mapping, and the
   covering tests. Recommend that the owner close the issue as already
   satisfied by the successor.

   When the issue's acceptance criteria asks for a live end-to-end run, use
   bounded evidence instead. Run the successor command in dry-run mode.
   Confirm that dry-run mode cannot submit agent jobs, for example from the
   coordinator assertion or the command contract. Probe the
   trusted-executable resolver directly with and without the explicit root:
   the host default must return no result when the host copy is outside the
   trusted locations, and the explicit root must resolve `ROOT/bin/<tool>`.
   Run the real command with an invalid root and confirm exit status 2 at
   parse time, before any remote operation. State plainly that the
   non-dry-run run was not executed, and why: it would start an agent review
   or change remote state.

3. **Probe the capability separately from the artifact.** An access denial
   proves a missing capability. A missing file proves a missing precondition.
   These are different findings with different owners. Do not report one as
   the other. Confirm a denial with one direct read-only probe and record its
   exact message and timestamp.

4. **Check that the plan's own citations still hold.** Approved plans carry
   `file:line` references and constants. Verify the load-bearing ones: the
   digest or value the steps use, and the file that holds the mechanism. Note
   that documentation reorganizations move or delete cited paths while the
   code paths stay valid. Record stale citations so the operator can correct
   them, but do not treat a stale doc reference as a block when the mechanism
   is intact.

5. **Use the existing test as the positive evidence.** When the plan reuses a
   function, run the tests for that function. A passing suite proves the
   mechanism the operator will use works, and it shows no new test is needed.
   That is useful evidence to hand over and it is not a code change.

6. **Re-derive the plan's pass rule with the real function, not from the
   plan text.** A pass rule that lists the fields a generated record may
   change is a prediction. Run the product's own generator, if its inputs
   are readable, against the last published artifact and the current source
   tree. Diff the two records. If a field appears or changes that the pass
   rule does not list, report it as a plan defect. Do not widen the rule
   yourself and do not assume the added field is unwanted: the renderer may
   compare it at launch. Put the measured table in the block report and ask
   whether the operator should accept the new fields or a plan revision
   should update the rule.

7. **Reconcile conflicting plan comments explicitly.** If several comments
   change the plan, use the latest only when it says it revises the earlier
   one. When the latest comment neither revises nor withdraws the plan but
   describes different commands, report the conflict and both readings. Do not
   pick a winner by recency alone.

8. **Report the block once, then stop.** Put the classification, the absent
   artifact, the denial probe, the verified evidence, the pass-rule diff, and
   the stale citations in one comment. Offer concrete options so the owner can
   choose: defer to the real execution point, revise the plan, or name a
   different deliverable. This is a report, not a request for one field.
   Finish the turn.

9. **Confirm the negative state.** Prove you made no write: the working tree
   is clean, no commit was created, no branch was pushed, and no approval
   label was set. Report the head identifier so the reader can confirm nothing
   moved.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The direct approach was successful. Read-only classification and a single block report needed no repair. | N/A | No change was necessary. |
| Guarded live apply with an unsatisfied tool evidence gate | The scoped tool ran an active apply and stopped before mutation with an evidence-verification mismatch. | The verifier in the tool rejected valid evidence. The block was in the tool, not in the governed state. | Do not bypass the guard with a manual write and do not repeat the active apply as a probe. Verify that merged tool changes cover every documented root cause first. |
| Merged tool change treated as the full blocker fix | One merged change touched the tool path after the blocked run, but the blocker record stayed open. | The change corrected only one cause. The other documented cause had no merged correction, so the guarded apply could still fail at that gate. | Map each documented root cause to a merged correction. One merged change on the tool path is not a complete fix. |
| Re-create the retired module or command so the plan steps can run | The plan named a module that a merged breaking change deleted. The documented successor already contained the requested option. | A re-created surface fails the test that locks the retired command absent and contradicts the breaking-change policy. It also duplicates the successor. | Date the absence and read the removing change before you edit. Check the migration mapping and the successor contract first. |
| Stop at "the file does not exist" and report a block | The target path had no files, so the session prepared a missing-precondition report. | The requirement already held on the successor, and existing tests pinned the contract. The block report sent the owner to resolve a non-blocker. | Verify the successor's option, configuration threading, worker wiring, and tests before you classify the plan as blocked. |
| Run the full live review command to satisfy the verification text | The issue asked for a scoped live command that reaches the review stage. | The live command starts an agent review and can change remote state. Dry-run mode never submits jobs. | Use the successor dry-run, a direct resolver probe with and without the explicit root, and an invalid-root parse rejection. Report that the live run was not executed. |

## Results & Parameters

### Configuration

```yaml
# What to record for a block report
block_kind: missing_precondition | missing_capability | conflicting_plan | plan_pass_rule_mismatch | inherited_external_blocker | retired_target_superseded
load_bearing_input: "<path or artifact the plan modifies>"
input_exists: false
probe_command: "<read-only check>"
probe_result: "<exact message>"
plan_edits_repository: false
verified_evidence:
  - "<test suite that proves the reused mechanism works>"
  - "<constants that still match the tree>"
pass_rule_check:
  generator: "<function the operator command calls>"
  inputs:
    - "<last published artifact, read-only>"
    - "<current source tree>"
  declared_fields: ["<fields the plan's pass rule allows to change>"]
  measured_fields: ["<fields that actually changed>"]
  undeclared_fields: ["<fields that changed but the rule does not list>"]
stale_citations: []

# What to record for an inherited external-tool block report
inherited_blocker_check:
  blocker_record: "<defect record in the tool repository>"
  blocker_state: open | closed
  closing_references: ["<closing pull request or none>"]
  tool_commits_since_failed_run: ["<commit and title>"]
  root_causes:
    - cause: "<root cause named in the blocker record>"
      fix: "<merged commit or none>"
      status: complete | partial | none
  decision: still_blocked | unblocked
  residual_transition:
    - "<governed field that still differs from the desired baseline>"

# What to record for a retired target with a satisfied successor
retired_target_check:
  absent_path: "<module, file, or command named by the plan>"
  removing_change: "<merged breaking change that deleted the target>"
  compatibility_policy: "<no compatibility path for removed commands>"
  absence_lock_test: "<test that asserts the retired surface is absent>"
  migration_mapping: "<old command -> successor command>"
  successor_contract:
    parser_option: true
    configuration_field: true
    worker_wiring: true
    existing_tests: ["<propagation test>", "<invalid-input test>", "<worker-resolution test>"]
  bounded_evidence:
    dry_run_command: "<successor dry-run command and result>"
    resolver_without_root: "<result: none>"
    resolver_with_root: "<result: ROOT/bin/tool>"
    invalid_root_exit: 2
  live_run_not_executed: "<what was not run and why>"
  disposition: closeout_recommended
```

### Expected Output

- One classification: operational procedure, or code change.
- One existence result for the load-bearing input.
- One capability probe result with its exact message.
- One pass-rule result: the fields the rule allows, the fields that actually change, and the undeclared fields.
- For an inherited external-tool block: one root-cause coverage result, one decision, and the residual live-state transition.
- For a retired target with a satisfied successor: one removing change, one absence-lock test, one migration mapping, one successor contract check, bounded evidence, and a closeout-recommended report.
- One clarification comment with concrete options for the owner.
- A clean working tree with no commit, no push, and no label change.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Not applicable | General tooling rule. Repository-specific evidence is withheld. | Worked on one approved operational plan whose draft artifact did not exist. |
| Not applicable | General tooling rule. Repository-specific evidence is withheld. | A second approved operational plan declared that only derived identity fields may change. The real generator also added three provenance fields, because a source change added the values. The report named the mismatch and asked for either acceptance or a plan revision. See [notes](plan-precondition-unmet-stop-before-pr.notes.md). |
| Not applicable | General tooling rule. Repository-specific evidence is withheld. | A third approved operational plan was recorded as blocked on a tooling defect in another repository. The defect record stayed open, and one merged tool change corrected only one of two documented causes. Read-only live readback showed one governed field unchanged. The report named the partial fix, the open cause, and the exact remaining transition; no write occurred. See [notes](plan-precondition-unmet-stop-before-pr.notes.md). |
| Not applicable | General tooling rule. Repository-specific evidence is withheld. | An approved plan named a module retired by a merged breaking change. An existing test locked the retired command absent. The documented successor already exposed the validated option with configuration, worker wiring, and regression tests. The session made no edits, ran the existing tests and a successor dry-run with an explicit external executable root, and recommended closeout. See [notes](plan-precondition-unmet-stop-before-pr.notes.md). |

## References

- [Blocked Probe: Pinned Evidence Substitution](blocked-probe-pinned-evidence-substitution.md) — use when a substitute path can still settle the facts; this entry covers the case where none can.
- [Verify Issue Premise Before Implementing](verify-issue-premise-against-code-before-planning.md) — check the premise before planning; this entry checks executability at implementation start.
- [Live Hotfix Content-Addressed Identity Rotation](live-hotfix-content-addressed-identity-rotation.md) — computes new digests with the system's own functions for a live write; step 6 of this entry uses the same function to test a plan's pass rule before any write.