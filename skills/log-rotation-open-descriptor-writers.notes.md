# Notes: log-rotation-open-descriptor-writers

Supporting evidence for the main entry. One session, one reviewed change.

## Observed change

- A service log tree had no rotation or retention. One live log grew to about 1 GB in
  about one day.
- The rotation config used `daily`, `maxsize`, `rotate`, `maxage`, `compress`, `dateext`
  with hour precision, `copytruncate`, `missingok`, and `notifempty`. It ran from the
  service account's user crontab with a state file under the log root.
- A path-policy manifest gained four rotated-name rows for the service log families. The
  live-name rows stayed unchanged.
- The live writers open their logs through descriptors held for the job lifetime. The
  launcher chain has no reopen signal.

## Verification performed

- Debug parse: `logrotate -d -s <state> <config>` returned 0. The only warning line was
  logrotate's debug-mode banner.
- Test suite for the changed path, monitor, and diagnostics modules: 330 passed, 1 skipped
  (a quarantined test unrelated to the change).
- Generated schema check: exit 0. Lint and format checks: clean.
- Reader tests: a monitor sample on an incomplete live file returned zeros and ignored a
  rotated sibling archive; the diagnostics selector printed live content and omitted a
  rotated archive's content.
- Disjointness walkthrough: the live pattern with a model token could not absorb the
  rotated tail `-YYYYMMDDHH` because its trailing literal `.log` was not at the end of the
  candidate name. The model token class included the `-` separator, so the prose claim that
  the token excluded the separator was wrong. The full-match anchor kept the rows
  disjoint. Code inspection showed the dispatcher raises a permission error for multiple
  static matches; the test suite covers the single-match classification.
- Writer coverage: search found path-helper call sites for several log trees, and a deploy
  script wrote top-level log names. The config had a pattern for each site. Patterns for
  trees with no writer found by search stayed in place and are harmless under `missingok`.

## Limits

- No forced rotation ran on a rehearsal tree in the reviewing session. Archive names, modes,
  and ownership after a real rotation remain an operator rehearsal step.
- The rotation-config dry run ran against a host with no matching logs, so it proved syntax
  and not runtime behavior.
