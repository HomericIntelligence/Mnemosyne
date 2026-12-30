# Notes: Preserve Callers When a Fallback Becomes Opt-In

Supporting evidence for [fallback-default-opt-in-caller-audit](fallback-default-opt-in-caller-audit.md), generalized from an independent implementation review session on 2026-12-30. Repository names, file paths, issue identifiers, and account details are omitted.

## Source shape

A shared worktree helper created a detached checkout from a branch name. Its merge-base implementation tried the short branch name and, after a failure, created the checkout from the resolved base branch. A downstream worker later synchronized the checkout to the exact remote pull-request head or to a pull-request reference.

A repair added a resolver for a remote-tracking branch reference and a new Boolean option for the fallback. The deterministic review lane passed the option so its new missing-reference path could use the fallback. The legacy isolated-review caller omitted the option. The change description said non-review callers still failed hard, but the merge-base helper used the fallback for every caller.

## Reproduction and review finding

The independent reviewer read the merge-base implementation and called the public worktree creation method with `isolated=True` and no source-lane argument. A real Git fixture built a fresh clone that had only the remote-tracking branch and no local branch. The old short-name checkout failed with exit 128 and an invalid-reference message.

The new default re-raised that failure. The failure occurred before the later worker synchronization, so the legacy caller had no fallback checkout to synchronize. The new tests passed because they exercised only the deterministic source lane and passed the new option.

The reviewer published a blocking finding with the reproduction and requested either an explicit opt-in at the legacy caller or preservation of the previous default fallback. The repair passed the fallback option only at the legacy caller and added a real Git regression that omitted the source-lane argument.

## Test-discrimination correction

A separate review thread found that the shared fixture created the remote branch at the same commit as the base branch. The checkout head then equaled both possible results, so a fallback checkout could satisfy the head assertion. The deterministic tests depended on a log-string assertion to prove path selection.

The repair advanced the remote branch by one commit before cloning. The legacy test asserts the base checkout, and the deterministic tests assert the distinct remote-branch checkout. The final focused selection passed 123 tests. Static checks, the lock check, and the required check suite also passed on the repaired revision.

## Privacy and evidence limits

This note contains no repository names, internal paths, issue identifiers, credentials, or personal data. The evidence comes from local real-process repository fixtures and focused checks. The complete repository suite and a live fork or network review were not run.

The read-only and write-mode dependency resolver reported that the local knowledge checkout could not be refreshed because its revision was not an ancestor of the upstream revision. The delivery base was verified directly: `origin/main` and the remote branch tip matched the selected base commit before work began and again before publication.
