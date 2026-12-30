# Supporting evidence: failure-report-evidence-before-questions

## Source observation

A user message reported that a data store was "broken again" and asked for a
repair. The message named no component, symptom, error record, or start time.

The agent did not inspect local service status, logs, runbooks, or live state.
Instead, it sent a structured question with two multiple-choice items: which
data store was affected and what the symptom was. The interaction was
cancelled before the user answered.

A later user message said "continue". The agent replied that it could not act
without the missing classification and repeated the request. It did not run
independent read-only checks. No repair occurred.

## Reusable change

The source adds one decision branch that general rules did not make explicit:
for an imprecise failure report, run a bounded read-only evidence pass first.
Ask the reporter only for facts or authority that local evidence cannot supply.
A cancelled question does not stop that read-only pass, and it is not an
answer.

Related entries cover parts of this decision:

- `service-down-report-triage` covers read-only classification of a service
  availability report, not an arbitrary repair request.
- `debugging-absence-of-evidence-verify-with-authority` covers false
  conclusions from missing evidence, not the order of evidence collection and
  questions.
- `async-user-decision-continuity` covers preserving a pending decision across
  continuation, not the local evidence pass that can proceed while it is
  pending.
- `skill-advisor-task-routing` states that a question waits for material
  ambiguity, without the failure-report local evidence procedure.

## Verification limit

This is a prevention rule observed from one failed interaction. It has not
been validated by a later successful repair case. No identifiers, paths,
hostnames, credentials, or other sensitive details are included.
