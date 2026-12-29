# Notes: liza-mas-pipeline-agent-supervision

Privacy-safe supporting evidence. Provenance: a local end-to-end run of a
public multi-agent orchestration tool (liza-mas v0.10.0) in a sandbox project.
Host details, local paths, session identifiers, and process identifiers are
removed.

## Observed agent lifecycle

| Observation | Evidence |
| ----------- | -------- |
| A role agent that holds no task exits with code 0 after roughly ten idle minutes | The code reviewer exited after its plan task merged; the pipeline had no reviewer until the operator re-launched it |
| An agent that holds an active task stays registered | The coder and the orchestrator kept heartbeats while their tasks ran |
| A re-launched reviewer claims a submitted task quickly | The reviewer claimed the coding task within about 30 seconds of the coder's submission |

## Task state sequences observed

| Phase | Transitions |
| ----- | ----------- |
| Plan | `CODE_PLANNING` → `REVIEWING_CODING_PLAN` → `MERGED` |
| Code | `DRAFT_CODE` → `IMPLEMENTING_CODE` → `CODE_TO_REVIEW` → `REVIEWING_CODE` → `MERGED` |
| Integration | `ANALYZING_INTEGRATION` → `REVIEWING_INTEGRATION_ANALYSIS` → `INTEGRATION_ANALYSIS_CLEAN` |

The integration pair has a distinct clean terminal state for runs with no
cross-task issues.

## Gates and autonomy

- The sprint parked at `CHECKPOINT` with the message "agents paused; run
  `liza resume`". `liza resume` moved the sprint to `COMPLETED`.
- The plan-to-code transition is a human gate. The pipeline does not advance
  until a human resumes.
- After the coding merge, the orchestrator commissioned an
  integration-analysis task without a prompt.

## Cost and friction data

- One small coding task took about 20 minutes wall clock, including contract
  ceremony before implementation started.
- The full run launched eight agent processes across seven roles; the code
  reviewer was launched twice after idle retirement.
- The plan agent logged four failed submit attempts (`INVALID_INPUT`) before
  a clean submit-for-review. The tool records agent friction as data.
- Each task worked in its own git worktree. Approved work merged into an
  integration branch.
- Verdict metrics at completion: 3 verdicts, 3 approvals, 0 rejections,
  100 percent approval rate, 0 review cycles.