---
name: liza-mas-pipeline-agent-supervision
description: "Supervise a liza-mas pipeline when role agents run as CLI background processes: re-register each phase's roles before they are needed, observe the blackboard instead of agent logs, cross checkpoints with resume, and expect autonomous follow-on tasks. Use when a liza phase stalls, a submitted task gets no reviewer, or an agent process exits while the pipeline is unfinished."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - liza
  - multi-agent
  - pipeline
  - supervision
  - agent-lifecycle
  - blackboard
  - human-gate
---

# Liza MAS Pipeline Agent Supervision

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Drive a liza-mas pipeline (for example plan, then code, then integration) to completion when every role agent is a CLI background process. |
| **Outcome** | Successful. A three-task pipeline completed with reviewer verdicts after the operator re-launched one retired role agent and observed the blackboard instead of agent logs. |

## When to Use

- You run liza-mas with `liza agent <role> --cli <cli>` background processes instead of `liza tui` or a headless watcher.
- A phase finished, but the next task stays unclaimed or sits in review with no reviewer.
- An agent process exits with code 0 while the pipeline is unfinished.
- You must decide what to monitor during a liza run, or how to cross a transition that reports a checkpoint.

## Verified Workflow

### Quick Reference

```text
Agent exits 0 mid-run  = idle retirement, not a failure.
Before each phase      = "liza status" (AGENTS section); re-launch roles the phase needs.
During a phase         = watch "liza get <task> --json" or .liza/state.yaml, not console logs.
Checkpoint or gate     = "liza resume"; agents do not cross it themselves.
After the last task    = re-check "liza status"; the orchestrator can commission new tasks.
```

### Suggested Approach

1. Treat an agent exit as lifecycle, not failure. A liza role agent that holds no task retires after roughly ten idle minutes. Nothing replaces it unless a TUI or a headless watcher runs. Exit code 0 with an unfinished pipeline means the role is gone. Check the AGENTS section of `liza status` before each phase, and re-launch the role the next phase needs. In the verified run, a re-launched reviewer claimed the submitted task within about 30 seconds.
2. Observe the blackboard, not the console. Task status lives in `.liza/state.yaml` and in `liza get <task> --json`. Console logs are event streams; they show what an agent does, but they are not the source of truth. Judge progress by the task status transitions, for example `IMPLEMENTING_CODE` to `CODE_TO_REVIEW` to `REVIEWING_CODE` to `MERGED`. A long time in one status is not a stall; check the agent's recent activity before you intervene.
3. Cross human gates explicitly. Some transitions, and the end of a sprint, park the system at a checkpoint that reports "agents paused". The pipeline does not advance until a human runs `liza resume`. Do not wait for agents to cross a gate.
4. Expect autonomous follow-on work. After the last implementation task merges, the orchestrator can commission further tasks, such as an integration-analysis task, without a prompt. Re-check `liza status` for new claimable tasks before you conclude the run.
5. Read the verdict metrics from the run record. Sprint metrics accumulate the verdict count, approvals, rejections, and approval rate in `.liza/state.yaml`. These metrics are the evaluation output. Console output is not.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| One reviewer agent across both review phases | The plan reviewer was left running after its task merged, on the assumption that it would review the code phase later | The agent retired about ten minutes after its last task, and nothing replaced it. The coding phase then had no reviewer until the operator re-launched it | Re-launch each role at the phase boundary where it becomes needed. Do not assume one agent spans phases |
| The run ends when the last code task merges | The operator treated the merged implementation as the end of the run | The orchestrator commissioned an integration-analysis task on its own, and the sprint kept moving | Re-check `liza status` after every merge; the pipeline can extend itself |

## Results & Parameters

### Configuration

```text
Launch    "liza agent <role> --cli <cli>", one background process per role needed now.
Check     "liza status" before each phase; re-launch retired roles.
Observe   "liza get <task> --json" for task status; .liza/state.yaml for metrics.
Gate      "liza resume" for checkpointed transitions and the sprint end.
Retire    an agent exits 0 after about ten idle minutes; an agent that still
          holds a task stays registered.
```

### Expected Output

- Every phase task reaches a terminal state with a recorded reviewer verdict.
- Sprint metrics show the verdict count, approvals, and approval rate.
- No task stays unclaimed because its role retired.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A local sandbox project, evaluating a public multi-agent tool | Three-task pipeline (plan, code, integration) with CLI-launched agents | Full run completed: 3 verdicts, 3 approvals, 100 percent approval rate. One reviewer re-launched mid-run after idle retirement. See [notes](liza-mas-pipeline-agent-supervision.notes.md) for the evidence. |

## References

- [External Orchestration Tool Adoption](external-orchestration-tool-adoption.md) — the preparation steps before the first run against a repository.
- [Parallel Agent Myrmidon Swarm Orchestration](parallel-agent-myrmidon-swarm-orchestration.md) — stale task-claim recovery in a related multi-agent setup.