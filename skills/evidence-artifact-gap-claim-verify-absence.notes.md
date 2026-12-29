# Notes: Evidence Artifact Gap Claims Need Positive Proof of Absence

## Source pattern

- Context: an implementation plan reported hosted-CI evidence for a restored test case and added a limit
  line stating that two scheduled nightly runs had no evidence artifact. The plan was published and
  entered review.
- A reviewer re-queried the forge REST API for each run's artifacts, found both artifacts present with
  `expired=false` and a future expiry time, downloaded the archives, and read the test report XML. The
  report showed the exact case passed in both runs. The review recorded a required minor finding
  (NO-GO round 1); the author re-queried by artifact identity, confirmed the results, replaced the gap
  claim with the full passing inventory, and the round-2 review returned GO.
- Root cause of the false claim: the original shell loop called a repository API listing for each run
  inside command substitution, suppressed stderr (`2>/dev/null`), ignored the exit status, and
  converted empty output into "no artifact". The listing call failed for those two runs while it
  succeeded for others, so only the two affected runs became false gap claims.

## Commands (placeholders)

```bash
# Fragile: empty stdout from a failed call is indistinguishable from absence
art=$(gh api repos/<owner>/<repo>/actions/runs/<run-id>/artifacts --jq '...' 2>/dev/null)

# Positive lookup by identity; read explicit status and retention fields
gh api repos/<owner>/<repo>/actions/artifacts/<artifact-id> \
  --jq '{id, name, expired, created_at, expires_at}'

# Inspect content only after the lookup succeeds
gh api repos/<owner>/<repo>/actions/artifacts/<artifact-id>/zip > artifact.zip
unzip -q artifact.zip -d artifact-dir   # e.g., a JUnit XML test report
```

## Facts that change the decision

- GitHub Actions artifacts are created at run time and kept for a configurable retention window
  (default 90 days). An artifact within the window reports `expired=false` even when the run is weeks
  old; the record carries `created_at` and `expires_at`.
- An artifact list endpoint returns the items plus pagination or count metadata. A filtered, capped,
  or failed read can omit a row without the row being absent.
- Per-case CI results are inside the downloaded archive. In a JUnit XML report, a passing case is a
  `<testcase>` with no failure, error, or skipped child element; the `time` attribute gives the
  duration.
- A loop over several runs must keep each iteration's exit status and stderr. One transient API failure
  must mark that run unverified, not absent, and must not produce a published gap claim.

## Verification of this lesson's own evidence

- The re-query and archive download occurred during a plan-review exchange; the corrected plan was
  verified by exact readback of the updated comment body digest.
- Limits: the source is one plan-review exchange. The rule generalizes to any retained artifact behind
  a query API; the specific endpoint names are examples, not requirements.
