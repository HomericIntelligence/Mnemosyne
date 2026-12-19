# Notes: resume-existing-release-run-not-apply

Supporting evidence for [resume-existing-release-run-not-apply](resume-existing-release-run-not-apply.md).
Project, host, repository, and run identifiers are omitted.

## Observed contract (2026-12)

- A multi-step release driver has a fresh-apply mode and a resume mode. Fresh apply with no run id allocates a new run record. Resume requires a valid run id and continues at the first step that is not done.
- A single-step recovery wrapper first passed the fresh-apply mode with a one-step selector. The driver created a new run record. The cutover guard required earlier guard steps (rollback material capture and migration) to be complete in the same run, so it refused. The original run record already held those completed steps.
- The publish continuation first passed fresh apply plus the publish consent flag. That path would create a new run record and repeat early rollback material capture on a lane that was already cut over.
- The fix required an explicit run id for the publish and single-step recovery subcommands. Without it, the wrapper exits with a usage error. The built driver command now always passes resume mode, the run id, and the action consent flag.
- Wrapper tests cover the missing-id usage refusal and the resumed command. The earlier test checked only the presence of the one-step selector, so it could not detect the wrong mode.
- Review of the final change confirmed that the publish path cannot start a new run or re-run early capture on a cut-over lane. All release checks passed.
- Limit: no live publish executed during this evidence. The behavior evidence is the driver code path, a probe on a fresh run record, wrapper tests, and review results.
