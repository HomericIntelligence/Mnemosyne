# Evidence notes: serving-set-unavailable-means-gateway-outage

Supporting evidence for [serving-set-unavailable-means-gateway-outage](serving-set-unavailable-means-gateway-outage.md). Repository, organization, issue, and host identifiers are withheld per the learn privacy rules.

## Context

- Issue-automation loop, PR-review panel, in an isolated checkout of the target repository. The review panel was configured with no explicit model, so the panel job invoked the agent CLI with no model flag and the CLI used its configured default model.
- The default model was down or unavailable at the time of the run. The CLI session record shows a long chain of HTTP 503 events with code `serving_set_unavailable` and the message `the current serving set is unavailable; retry shortly`, each with a short retry delay.

## Failure sequence (observed during the run)

1. The first review panel job started and the session record began with a tool-use turn.
2. Several minutes later the CLI emitted 503 serving-set-unavailable events in a row and retried.
3. The CLI continued longer than the initial turn had spanned, produced a turn result, but the review job failed with rc=1.
4. The loop's budget and circuit breaker opened; the item was marked failed with `no review found` and the pull request was routed back to implementation.
5. The pipeline summary showed the item finished with the failure and zero review verdicts.

## Recovery path that worked

- The same agent CLI invoked with an explicit healthy model produced the expected short answer on the same CLI.
- After the outage window closed, a direct bounded completion request with an explicit healthy model returned the expected answer.

## What did not work

- Re-running the same invocation (panel without an explicit model). It re-ran the same default model and re-failed the same way.
- Reading the health route or the model list as a proof of recovery. Both routes answered while the inference path was unavailable.

## Verification summary (privacy-safe)

- Evidence spans the session record, the loop summary, and a post-recovery completion probe, all on the same agent CLI.
- No external file contents or credentials were copied into these notes.
