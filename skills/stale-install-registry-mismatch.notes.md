# Stale-Install Registry Mismatch — Notes

Privacy-safe evidence from the stage-failure investigations.

## Case evidence

- A stage job pinned an install directory in its retained script. The stage completed its large download, printed a success marker, and then the stage's identity/registry step refused with a registry path inside the stale install's own release directory. The registry path and the context name in the refusal, not the failure wording, were the decisive evidence.
- A stage launch command died immediately (about 9 seconds, exit 2) with a CLI startup refusal. The refusal named the current install's registry directory, and the file it named was present there. The command passed a bare deployment id as the path-selector argument, which the current CLI rejects even when the file and registry are valid. The renderer emits a rendered-job selector for the in-job seal/verify lines, never a bare deployment id as a path selector.
- A late stage failure can have its partial destination removed by the worker. Confirm the destination state before re-running the expensive step.
- A related diagnostic artifact: the operator's logs command maps a component selector to a single log directory. For a stage job whose log lives in a different directory, the command refuses with a missing-file error that looks like the root cause. Check the actual log directory for the job kind before diagnosing.

## Limits

- One observed late failure and one observed startup failure. The rule is not yet verified by a live re-run of the stage.
- No retry or patch of either branch was attempted, so the rejected approaches in the main skill are rules, not reproduced failures.
