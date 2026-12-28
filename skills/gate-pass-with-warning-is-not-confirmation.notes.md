# Notes: gate-pass-with-warning-is-not-confirmation

Supporting evidence for [gate-pass-with-warning-is-not-confirmation](gate-pass-with-warning-is-not-confirmation.md).
Project, host, repository, release, run, and model identifiers are omitted.

## Warning refresh case (2026-12)

- A multi-step release run reached a warn-only pre-tag gate step. The step state changed to `complete` and the command returned success.
- The gate event still recorded `degraded: true` and three warnings. Each warning named a required serving pool with no registered replica and no live public replica at that time.
- The run did not publish. Earlier side-effect steps remained complete.
- After the required pools became live and passed a full-path smoke probe, only the pre-tag gate step was repeated on the same run record. The invocation used resume mode with the existing run id and the single-step rerun selector for that gate.
- The new gate event recorded `degraded: false` and no warnings. The live manifest digest and final manifest digest matched in both gate events.
- No earlier completed step ran again, and the run still had no publication step or tag.
- The release run had a single-step rerun option in the driver. A gate step with an external side effect or no single-step selector needs its own procedure before it can use this refresh path.

## Why the rule generalizes

- Warn-only gates do not fail the run when an external dependency is not ready. The step state can say complete while the warning event names an unconfirmed requirement.
- A warning can become stale after the dependency recovers. A read-only or repeatable gate step can refresh its own evidence without repeating the side effects of earlier steps.
- Reusing the existing run record keeps the guard steps and provenance that the first run recorded. A fresh run can repeat early actions or lose those guards.
- Reading the new gate event, rather than only the step status or exit code, proves whether the warning cleared.

## Limits

- The evidence covers one shared-cluster multi-step release lane and a warn-only pre-tag gate that reads external readiness.
- It does not show that a gate with a mutation side effect is safe to repeat.
- The required serving state was already healthy before the refresh. The case does not show how to resolve an unhealthy dependency.
