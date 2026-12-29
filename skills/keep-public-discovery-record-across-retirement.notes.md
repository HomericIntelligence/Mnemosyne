# Keep the Public Discovery Record Across Retirement — Notes

Supporting evidence for the main skill. Source details are generalized. No
internal identifiers, paths, or issue references are stored here.

## Source of the lesson

- A serving platform cutover withdrew a public gateway record when the old
  generation retired. The successor published its own record only after it
  started. During the gap, record-reading clients lost the endpoint: a key
  script fell back to a sibling status file, monitors kept stale caches, and
  new sessions failed until the record returned.
- The fix kept the record published at retirement. The successor replaced it
  atomically through its normal publication. A new withdrawal removed only the
  stale status record of the same generation, guarded by a generation check and
  by a directory-existence check.

## Verification

- Behavior test: a reader thread polls the public record across retirement and
  successor publication. It asserts that the record is never missing and that
  both generations are observed.
- Guard test: retirement without a public projection moves only the retained
  receipt and does not raise. Without the guard, the same call raises a
  permission error from the directory open.
- Local runs on a macOS workstation with a local-only shim for a Linux-only
  fixture function. The targeted retirement tests passed. The full front-door
  suite passed except for two pre-existing Linux-only failures that reproduce
  identically on the base revision.
- Two independent review rounds in fresh contexts: the first returned
  GO-WITH-FOLLOW-UPS with no blocker, the second confirmed the final head GO.
  The follow-up (removal of an orphaned withdrawal API whose cleanup touches
  unrelated test infrastructure) was tracked as a separate issue.

## Limits

- The review rounds were read-only. They did not execute tests. Test-pass
  evidence comes from the recorded local runs.
- Inside the previous-release window, the old retirement code still withdraws
  the record, so a gap can still appear until every generation is updated.