# Stale-Install Registry Mismatch — Notes

Privacy-safe evidence from the 2026-12-07 stage-failure investigation.

## Case evidence

- A stage job pinned an install directory in its retained script. The stage completed its large download, printed a success marker, and then the stage's identity/registry step refused.
- The refusal named a registry path inside the stale install's own release directory, and it said the received context was not registered there. It also said the registry is data of one installation and that a different installation owns the context.
- The registry path and the context name in the refusal, not the failure wording, were the decisive evidence. The stale install was identified by comparing the named registry directory with the live installation's directory.
- The stage failed after the download succeeded. The worker then removed the partial destination and marked the pull incomplete with cause `stage`.
- A related diagnostic artifact: the operator's logs command maps a component selector to a single log directory. For a stage job whose log lives in a different directory, the command refuses with a missing-file error that looks like the root cause. Check the actual log directory for the job kind before diagnosing.

## Limits

- One observed failure. The rule is not yet verified by a live re-run of the stage.
- No retry or patch of the old install was attempted, so the rejected approaches in the main skill are rules, not reproduced failures.
