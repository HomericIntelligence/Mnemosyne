---
name: resume-existing-release-run-not-apply
license: BSD-3-Clause
description: "Continue an existing multi-step release run through its resume selector and run id. Use when: (1) a wrapper or operator continues a recorded run to a later step such as publish, repeat one step, or recovery, (2) a release driver has separate fresh-apply and resume modes, (3) a fresh apply on a cut-over lane can repeat early steps or start a new ledger without the completed guard steps, or (4) a command needs to choose between apply and resume."
category: ci-cd
date: 2026-12-19
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [release, resume, apply, run-id, ledger, publish, continuation, guard-step, wrapper]
---

# Resume an Existing Release Run, Do Not Start a Fresh Apply

**Supporting evidence:** [notes](./resume-existing-release-run-not-apply.notes.md)

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-19 |
| **Objective** | Continue a recorded multi-step release run without starting a new run record or repeating early steps. |
| **Outcome** | Operational. A continuation wrapper that used the fresh-apply mode started a new run record. Guard steps that already completed in the original run were absent, and a publish continuation could repeat early rollback material capture on a cut-over lane. Requiring the run id and emitting resume mode with the action consent flag fixed both paths. |

A release driver can offer two modes. Fresh apply starts a new run record when no run id is given. Resume continues an existing record at the first step that is not done. The mode is not an execution detail: it selects which history and which guards the step reads.

## When to Use

- A wrapper or operator continues a recorded release run to a later step, such as publish, single-step recovery, or the remaining steps after a stop.
- The driver has separate fresh-apply and resume options, or it creates a new run id when a mode is selected without a run id.
- A fresh apply on a lane that already completed steps can re-run early actions, such as rollback material capture, or can fail a guard because the new record has no completed guard steps.
- You must design or review a release wrapper that accepts a run id.

## Verified Workflow

### Quick Reference

```bash
# Continue the recorded run that holds the completed steps.
release-driver run --resume <run-id>

# Continue to an irreversible action: resume plus the action's consent flag.
release-driver publish --resume <run-id> --allow-publish

# Use fresh apply only to start a new run on purpose.
release-driver run --apply
```

The command names and flags above are schematic. The rule is to use the driver's resume selector with the existing run id, and to add any consent flag that the action requires.

### Suggested Approach

1. **Find the existing run record.** The stopped command or ledger names the run id. Confirm the record and its completed steps before you continue. Do not guess a run id.
2. **Select resume mode.** Pass the run id through the driver's resume option (for example, `--resume <run-id>`). Do not give the fresh-apply option in the same call. A new run record does not inherit the step states or guards of the old one.
3. **Keep consent separate from continuation.** A resume call continues the same record. When the continuation performs an irreversible action such as publication, pass the driver's explicit action consent flag. Resume alone must not imply that consent.
4. **Require the run id at the wrapper boundary.** For a publish or rerun subcommand, reject a missing run id with a usage error before the driver starts. Build the driver command from the resume option, the run id, and the action consent flag. Do not replace a missing run id with fresh apply.
5. **Verify the built command and the record.** Check that the wrapper prints the resume option and the existing run id, and that fresh apply is absent from that command. After execution, confirm that the original run record advanced and that earlier completed steps did not run again.
6. **Use fresh apply only for a deliberate new run.** If the lane already holds a cut-over or completed steps, a fresh apply can repeat early side effects and can refuse at guards that read the new ledger. Stop and resume the recorded run instead.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Single-step recovery with fresh apply | A wrapper passed the fresh-apply mode with a one-step selector. | Fresh apply created a new run record. The cutover guard read that new record and refused because earlier guard steps were not complete there. | Continue the recorded run that holds the completed guard steps. Pass the run id in resume mode. |
| Publish with fresh apply | The publish path passed the fresh-apply mode and the publish consent flag. | It would start a new run record and re-run early rollback material capture on a lane already cut over. | Require the run id for publish and send resume mode with the run id and publish consent. |
| Wrapper test checked only the step selector | The test asserted that the rerun selector was present, without checking the executing mode or run id. | The command looked correct in the test, but the driver either only printed a plan or refused at guards in a new run. | Assert the executing mode and run id in the wrapper command, plus the usage refusal when the run id is missing. |

## Results & Parameters

### Configuration

```yaml
continuation:
  mode: resume
  selector: "--resume <run-id>"
  consent: separate action flag when the step is irreversible
  conflict: do not pass the fresh-apply option in the same call
wrapper:
  require: explicit run id for publish and rerun subcommands
  missing_id: usage error before any driver call
  driver_argv: resume mode + run id + action consent flag
  tests: [missing-id refusal, resumed argv without fresh apply]
fresh_apply:
  use: only to start a new run intentionally
  effect: new run record; earlier completed steps and guards are absent; early side effects can repeat
```

### Expected Output

- A publish or continuation command without a run id exits with a usage error and changes nothing.
- The driver command names the existing run id in resume mode.
- The original run record advances at the pending step; completed steps do not run again.
- Fresh apply runs only when a new run is intended.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Shared-cluster multi-step release driver | Continuation wrapper for single-step recovery and publish, 2026-12 | Code path, review probes, and wrapper tests on a generalized release pipeline. The fresh-apply path created a new run record and missed earlier guards; the resume path continued the recorded run with the consent flag. No live publish ran for this lesson. See [notes](./resume-existing-release-run-not-apply.notes.md). |

## References

- [Checkpoint state machine resume](checkpoint-state-machine-resume.md): resume ordering and past-state guards in workflow code.
- [Immutable publish target must equal the live candidate](immutable-release-publish-target-live-candidate.md): guard the irreversible publish step before it creates an object.
- [Release context change: use the prior client before the cutover](release-context-change-prior-client-before-cutover.md): keep release step order and let typed verbs enforce preconditions.
