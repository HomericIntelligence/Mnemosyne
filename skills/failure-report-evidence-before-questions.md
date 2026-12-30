---
name: failure-report-evidence-before-questions
license: BSD-3-Clause
description: "Gather local read-only evidence before asking a reporter to classify a vague failure report. Use when a user says a service, component, or data store is broken and asks for a repair without a component, symptom, or error record; when a report repeats an earlier failure; or when a question was cancelled and the user sends continue."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: unverified
tags: [failure-report, triage, read-only, clarifying-question, local-evidence, diagnosis, continuation]
---

# Local Evidence Before Clarifying a Failure Report

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Start useful read-only diagnosis from a vague failure report before you ask the reporter to supply facts that the environment can answer. |
| **Outcome** | Prevention rule from one observed failure. A vague repair report was met with a diagnostic menu and a later refusal to act; no evidence was collected. |
| **Verification** | unverified. The rule is not yet validated by a successful repair case. |

## When to Use

- A user reports that a database, service, component, or process is broken and asks you to fix it, but gives no component, symptom, or error record.
- A report repeats a failure ("again") without naming the failure class or evidence.
- You can inspect local status, logs, runbooks, or service state read-only.
- A clarification question was cancelled, timed out, or remained unanswered, and a later message says continue.

## Verified Workflow

### Quick Reference

```text
Vague failure report -> list the missing facts
Read-only pass       -> runbook, status, logs, live checks, recent changes
Single failure bound -> continue the repair within existing authority, or report the bound defect
Multiple candidates  -> ask one question that includes the facts you checked
Cancelled question   -> continue independent read-only work; do not repeat the question
```

### Suggested Approach

1. **Treat the report as a trigger for evidence, not a request to classify.** Note what the message leaves open: component, symptom, start time, recent change, and the error record. A missing symptom stops diagnosis, not read-only inspection.
2. **Use the matching runbook first.** If an existing skill or runbook covers the reported failure class (for example, data store corruption or service unavailability), start its read-only checks. Do not ask the reporter to select among facts that the runbook can test.
3. **Run a bounded read-only evidence pass.** Select checks that apply to the named system: service status and health, recent logs or error records near the report time, the runbook's live state checks, version or process mismatch, and recent changes or prior incident records. Do not restart, repair, overwrite, or delete before the failure class is bound. Preserve failure evidence.
4. **Bind or narrow the failure from the evidence.** If one failure class is supported and the user request already authorizes the repair, continue with the matching runbook. Do not ask again for permission that the request already gives. If the evidence shows several live candidates, report them in one line and ask the single question that separates them, quoting the facts you checked.
5. **Ask only for facts local evidence cannot supply.** These are the reporter's intent when several environments match, a fact from the reporter's environment, or a missing authorization. Put the checked facts in the question so the reporter does not repeat diagnosis. Ask one focused question.
6. **Continue after a cancelled or unanswered question.** A cancelled question is not an answer and not a blocker to read-only work. On continue, do not send the same question again. Continue independent evidence checks. If the report stays materially ambiguous after those checks, state what you checked and ask only the missing fact.
7. **Finish with evidence or a bounded request.** Report the bound failure class, the evidence, and the repair result, or name the single missing decision. Do not reply that you cannot act while read-only evidence work is still available.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Ask a diagnostic menu first | Asked the reporter to select the affected store and the symptom before any local check. | The interaction was cancelled with no evidence collected and no repair made. | Local read-only evidence comes before asking the reporter to classify the failure. |
| Repeat the request after continue | Replied that the task could not proceed and repeated the need for classification. | Continuation does not answer a question; the task stayed stalled and independent read-only work was not done. | Continue independent read-only work while a pending question stays scoped. |
| Treat a vague report as no authority | Treated the missing symptom as a blocker even though read-only inspection and a matching runbook were available. | A vague report blocks diagnosis, not investigation of existing local state. | Start the read-only evidence pass and use the report to narrow it. |

## Results & Parameters

### Configuration

```text
Report names component and symptom        -> verify locally; run matching runbook
Report is vague; evidence binds one class -> continue repair within existing authority
Report is vague; several live candidates  -> ask one question with checked facts
Question cancelled or unanswered          -> continue read-only work; do not resend
Missing authorization only                -> ask one question for the decision, not diagnosis
```

### Expected Output

- A read-only evidence record: checks run, results, and the failure class bound or the live candidates found.
- A repair continuation or a report of the bound defect when evidence and authority allow.
- One focused question only for a fact or decision that local evidence cannot supply.
- No repeated clarification question after cancellation or continuation.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private agent session (identifiers withheld) | A vague repair report with no component or symptom | See [notes](failure-report-evidence-before-questions.notes.md). |

## References

- [Service-down report triage](service-down-report-triage.md) — read-only classification when the report is about service availability.
- [Diagnose before fixing stale blocker claims](debugging-diagnose-before-fixing-stale-blocker-claims.md) — verify inherited failure claims against active state.
- [Preserve asynchronous user decisions](async-user-decision-continuity.md) — keep one pending question across continuation.
