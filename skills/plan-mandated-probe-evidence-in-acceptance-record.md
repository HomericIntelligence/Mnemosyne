---
name: plan-mandated-probe-evidence-in-acceptance-record
description: "Verify that a delivered acceptance record contains the probe evidence that a plan makes mandatory. Use when an approved plan's decision table selects an evidence-only outcome (for example, a probe cannot run because of missing allocation or access, so the deliverable is the recorded command and error with no code change), and a terminal acceptance or coverage-complete record summarizes the delivery without that evidence."
category: tooling
date: 2026-12-29
version: "1.0.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-local
tags:
  - code-review
  - planning
  - probe-evidence
  - acceptance-record
  - decision-table
  - coverage-claim
  - required-finding
  - review-evidence
---

# Plan-Mandated Probe Evidence in the Acceptance Record

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Confirm that an acceptance record carries every probe result that an approved plan makes binding evidence, and treat a missing result as a required review finding. |
| **Outcome** | Successful. A review found that the retained terminal acceptance record claimed complete coverage without the probe command and error that the plan's decision table required. The code change matched the no-change branch, and the missing evidence was the required review finding. |

A plan decision table can make recorded probe evidence the deliverable. For
example, a fallback row can say: when the probe cannot run, record the exact
command and the error in the pull request, and make no code change. The
deliverable of that row is then the evidence itself. A code diff that matches
the no-change branch does not satisfy the row. The acceptance record must
contain the recorded probe result too.

An acceptance record that declares complete coverage is a claim, not evidence.
Compare the plan's mandated probe list with the delivered evidence, and report
a gap as a required finding.

## When to Use

- An approved plan or its decision table names verification probes as binding evidence for the delivery.
- A plan row selects an evidence-only outcome, such as "the probe cannot run", whose deliverable is a recorded command and error, with no code change.
- A terminal acceptance record, coverage-complete declaration, or pull-request delivery summary says the work is complete.
- A reviewer must decide whether a missing probe record is a required finding when the code change itself is correct.

Do not use this entry to review the behavior of the code change. Use
[template-render-variant-review](template-render-variant-review.md) or the
applicable code-review skill for that. This entry covers the comparison between
the plan's evidence requirement and the delivered record.

## Verified Workflow

### Quick Reference

```text
1. Extract binding evidence from the plan:
   for each decision-table row and probe: exact command, expected output or error, record field.
2. Check the delivered acceptance records for each item:
   command present? output or error present? selected row stated? no-change files unchanged?
3. A missing item on a coverage-complete record -> required finding (NO-GO or hold), not a nit.
4. Re-verify each probe claim read-only:
   installed tool version options; access to the named path; unchanged files.
   claim true  -> evidence-record gap
   claim false -> substantive defect
5. Record the plan requirement, the record gap, and the probe output in the review.
```

### Suggested Approach

1. **Extract the plan's mandated evidence.** Read the approved plan and its
   decision table for each probe that gates acceptance. For each row, list the
   exact deliverable: the probe command, the observation or error to record,
   and the record location. A row whose deliverable is recorded output makes
   the evidence itself the requirement.
2. **Read the delivered acceptance records.** Check each record the delivery
   cites: the pull-request body, the terminal acceptance or coverage-complete
   record, and linked run output. A row label, a status word, or a
   complete-coverage flag without the required command and error does not
   satisfy an evidence-only row.
3. **Report a missing mandated result as a required finding.** State the plan
   requirement, the required item, and where it is absent from the record. Do
   not downgrade the finding because the code is correct. In an evidence-only
   row, an unchanged code path is the expected result.
4. **Check the no-change branch separately.** When the row says make no change
   to a named file, recipe, or configuration, confirm that the reviewed diff
   leaves it unchanged at the reviewed head. Report code conformance and
   evidence completeness as two results.
5. **Re-verify the probe fact read-only.** Repeat or query what the probe
   claims: the installed tool version's option list, the permission boundary
   or access result of the named path, or the unchanged file. This separates a
   record gap (the fact is true and the record omits it) from a substantive
   defect (the fact is false). Use only read-only checks.
6. **Route a post-merge finding.** When the change already merged with a prior
   terminal acceptance record, do not post a duplicate terminal record. Record
   the finding on the open issue that owns the remaining scope. See
   [pr-review-carrier-prepublication-enumeration](pr-review-carrier-prepublication-enumeration.md).
7. **Keep the review evidence.** Keep the plan citation, the record excerpt
   with the gap, and each probe command and output. State each probe that
   could not be re-verified and its limit.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Accepted a decision-table row label or a coverage-complete flag as proof that the row required nothing more. | The row deliverable was the recorded probe command and error, not a code change. The record named the row and declared complete coverage but contained no probe output. | In an evidence-only row, the evidence is the deliverable. Check the record for the command and the error. |
| 2 | Judged the fallback row from the code diff alone. | The diff correctly left the named recipe unchanged, so the code matched the row. The evidence requirement stayed unmet because the record omitted the probe command and error. | Report code conformance and evidence completeness separately. A correct no-change diff does not prove the evidence deliverable. |
| 3 | Treated a complete-coverage declaration as an audit result. | It is a claim made by the delivery record. It did not list the plan's mandated probes or their outputs. | Compare the plan's probe list against the records. A claim is not the evidence. |
| 4 | Inferred the probe fact from source code or general documentation. | Option availability and path access depend on the installed version and the live permission boundary. | Re-verify the probe fact read-only with the installed tool and the named path. |

## Results & Parameters

### Configuration

```yaml
acceptance_evidence_check:
  plan_items:
    - row: <decision-table row>
      required_command: <exact probe command>
      required_observation: <output or error to record>
      required_location: <record field or section>
      no_change_paths: [<paths the row says not to change>]
  record_checks:
    - coverage_claim: present | absent
    - required_command: present | absent
    - required_observation: present | absent
  probe_reverification: read-only
  finding_classification:
    claim_true: evidence-record-gap
    claim_false: substantive-defect
```

### Expected Output

- A row-by-row list that shows each mandated probe item and whether the acceptance record contains it.
- A required finding for each missing mandated item, with the plan citation and the record gap.
- A separate result for the no-change branch.
- The read-only re-verification output for each probe claim, or the stated limit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A job-scheduler launch system | Independent review of a delivered change whose plan selected an evidence-only fallback row. The terminal acceptance record declared complete coverage without the required probe command and error. | See [notes.md](../skills/plan-mandated-probe-evidence-in-acceptance-record.notes.md). |

## References

- [Template Render-Variant Review](template-render-variant-review.md)
- [PR Review Evidence Discipline](agents-pr-review-evidence-discipline.md)
- [Verification: Evidence Audit for Claims](verification-evidence-audit.md)
- [PR Review Carrier Prepublication Enumeration](pr-review-carrier-prepublication-enumeration.md)
- [Blocked Probe: Pinned Evidence Substitution](blocked-probe-pinned-evidence-substitution.md)
- [Acceptance Check Receipt Requires Explicit Success](acceptance-check-receipt-requires-explicit-success.md)
