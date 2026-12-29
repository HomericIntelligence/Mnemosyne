# Notes: planning-verify-claimed-absent-control-before-enforcing

## Source case (generalized)

- **Date:** 2026-12-29.
- **Context:** An issue reported that a database migration set trailed the deployed release
  and that nothing in the promotion process records, requires, or detects schema state.
  The issue cited a decision record (no schema dimension) and an application helper.
- **What the plan and round-1 review missed:** a deployment script contained a fail-closed
  gate that compared the applied migration set with the deployed release set and refused a
  deployment on any mismatch. The script also applied pending migrations during deployment
  and recorded a set hash in the deployment record.
- **Timeline:** the drifted state started about six weeks before the observation; the script
  gate was introduced about two weeks before the observation; the issue was observed after
  both. The gate was present at filing, but its trigger (a deployment) never ran against
  that host in the window, so the drift stayed visible.
- **Correction:** the round-2 plan revision replaced the "unbuilt gate" framing with an
  enforcement split (existing deployment-time gate, new inter-deployment staleness alert,
  new operator check command) and recorded cluster-side activation gating as future work.
  The round-2 review corrected its own round-1 evidence on the record.

## Verification commands exercised

```bash
# Locate enforcement scripts not cited by the issue
git ls-files | grep -E '\.sh$'
git grep -nE 'migrat|refus|return 1|SystemExit' -- '*.sh'

# Date the introducing commit
git log --follow --format='%h %ad %s' --date=short -- <script-path>
git log -1 --format='%h %ad %s' --date=short -S '<condition>' -- <script-path>

# Read the gate body and its caller order
sed -n '<start>,<end>p' <script-path>
```

## Evaluation result

- Gate existence alone did not satisfy the requirement: the issue's remaining asks
  (trigger-independent detection and an operator surface) were still live.
- Adding a second check at the same trigger would have duplicated the existing fail-closed
  path and left the inter-deployment window uncovered.
- The useful artifact was the trigger-coverage map, not a new gate.
