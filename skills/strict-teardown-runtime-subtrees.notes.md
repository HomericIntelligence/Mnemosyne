# Notes: Strict Teardown and Runtime-Created Subtrees

Supporting evidence for `strict-teardown-runtime-subtrees`. The main skill
holds the rules. This file holds the privacy-safe context.

## Context

The evidence comes from a strict filesystem teardown for a bounded one-shot
validation run, and from the hermetic test suite of that lifecycle. All
identifiers are generalized.

## Failure shape

- A strict teardown helper validates a tree and removes only the entries it
  knows about. Before the fix, the helper refused any unexpected entry with a
  hard error at the teardown stage of the run.
- A long-running runtime component in the same tree created subdirectories
  during the run (lease metadata, history, slot files), so every bounded run
  reached the same hard error after the useful work completed.
- The failing signature was the teardown's own message, not the worker failure,
  which made the failure opaque: the run appeared to die with no useful reason
  even though the run had succeeded long before teardown.

## Diagnostic sequence that worked

1. Read the teardown helper and list the exact root entries it manages.
2. Search the runtime for the path helpers and stores that write beneath the
   tree. A single runtime component creates several subtrees on every pass even
   when one of its features is disabled.
3. Confirm the refusal happens as an unexpected-subdirectory error in the
   strict teardown, not in the run itself.
4. Fix the removal to validate the runtime-owned subtree entry, then remove its
   contents deepest first.
5. Confirm the two red tests fail before the fix and pass after it, and that
   the full module suite passes hermetically.

## Verification records

1. **Pre-fix (red):** the two lifecycle tests failed with the strict teardown's
   unexpected-subdirectory refusal, at the teardown stage.
2. **Post-fix (green):** the two red tests passed, and the full module suite
   passed hermetically. The two failing tests are the restore path;
   the cold-start path shares the same teardown helper but has no hermetic test
   with a real runtime-owned tree — record that limit and do not claim a
   cold-start verification.
3. **Host caveat:** one of the hosts could not execute the lifecycle tests
   (missing descriptor primitives on that host filesystem). The hermetic
   verification was performed on a Linux host with the full suite green.

## Recommended follow-ups

- If a cold-start lifecycle path shares the same removal helper, add a hermetic
  test that populates a real runtime-owned subtree and asserts the teardown
  removes it.
- If the tree gains other runtime-owned subtrees over time, re-enumerate
  creators before accepting any additional allowed root entry.
