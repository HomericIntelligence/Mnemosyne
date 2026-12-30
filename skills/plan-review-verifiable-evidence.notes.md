# Notes on plan-review-verifiable-evidence

## Source task

This unit is derived from `$athena:issue-review` on the plan for the
Pyxis/Enroot qualification lane (issue #880) that I did in the adult
learning derivative at 2026-12-30. The durably observable outcome is the
grading of 8 acceptance criteria; the most useful general rule is the
E, G, X grading and the single-label verdict line.

## Why the chosen class beats the checker

Running the review I produced does not amount to proof of the variant.
The proof is that the E rows can only be graded against a file path,
the G rows need a named owner, and X stays X until an owner exists.

## Edge cases handled

- A plan with 0 E rows is not enough: verdict remains stacked because
  at least one G owner must bring evidence on schedule.
- A gate named but not named (`to be done`) is X.
- A `grep` substitute (ignoring lines) must not be taken as E, X.

## Reading notes for the next
- Reviewer examples +ine "One portfolio" on a line: run it with the
  obedience X when the review is asked to verify the map.
