---
name: testing-verify-covering-test-before-deleting-flaky-test
description: "Check that another test really covers the same production code before you delete a flaky or slow test as redundant. Use when a test fails on a tight timeout in CI, you plan to delete it, and the justification is that a similarly named sibling test covers the same cleanup, error, or shutdown path."
category: testing
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags:
  - flaky-test
  - test-deletion
  - redundant-coverage
  - caller-trace
  - timeout
---

# Verify the Covering Test Before Deleting a Flaky Test

## Overview

A test with a tight timeout fails now and then in CI. Deleting it is a valid
choice when the owner decides the cost of the flake is higher than the value
of the check. The written reason for the deletion must be true. A sibling test
with a near-identical name often exercises a different module, so "covered
elsewhere" is a claim that needs evidence. An independent reviewer found this
mistake in a deletion that was already written up as redundant.

## When to Use

- A test failed on a short `wait_for`, `join`, or sleep bound in CI, and the
  same test passes every time in a local repeat run.
- You plan to delete it, and the issue or pull request text says another test
  covers the same path.
- Two tests share a name pattern, such as `service_closes_listener` and
  `shadow_closes_listener`, and live in sibling files.

## Verified Workflow

### Quick Reference

```bash
# Which tests reach the production function that the doomed test calls?
grep -rn '<production_function_or_class>' tests/
# Which production module does the claimed cover test import and call?
grep -n '^from\|^import\|<production_function>' <claimed_cover_test_file>
```

### Suggested Approach

1. Name the production function or branch that the flaky test reaches, for
   example a cleanup branch that runs after a failed publish.
2. Search `tests/` for every caller of that function. Do this before you write
   any justification.
3. Open the claimed covering test. Confirm that it imports and calls the same
   production function. A test of a different module is not a cover, even when
   the setup and assertions look the same.
4. Decide:
   - **Another test reaches the same code:** delete, and cite that test.
   - **No other test reaches it:** if the owner still wants the deletion, say
     so in the issue and the pull request. State that coverage of that branch
     is lost. Offer a rewrite without the tight timeout as a later option.
5. Ask for an independent review of the deletion text, not only of the diff.
   The reviewer should re-run the caller search.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Trust the sibling name | Wrote "the shadow test covers the same path" from the matching test names | The shadow test called a different module; the deleted test was the only caller of the service cleanup branch | Search callers of the production function before you claim a cover |
| Treat a green local repeat run as proof of low value | Ran the test 20 times locally with no failure | Passing locally says the test is flaky in CI, not that its path is covered elsewhere | Flakiness and redundancy are separate questions |

## Results & Parameters

The caller search takes one command. The deletion stayed, because the owner
chose it, and the pull request text was corrected to name the lost coverage.

## Verified On

One deletion of a timeout-bound listener-cleanup test in a service test file,
reviewed by a fresh-context agent.

## References

- [coverage-timing-safe-test-reduction](coverage-timing-safe-test-reduction.md):
  the measured proof of no coverage loss when coverage tooling causes the
  timing change.
