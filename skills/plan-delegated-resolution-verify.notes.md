# Notes: Plan Delegated Resolution and Workaround Verification

Supporting evidence for `plan-delegated-resolution-verify.md`. Repository names, project names,
issue identifiers, file paths, symbol names, and host details are withheld. Use the generalized
shapes only.

## Source case

One independent, read-only plan review. The plan stated that it lands after a sibling plan and
declared two acceptance criteria resolved or obsolete because of that dependency:

1. A criterion asked for one shared helper that rejects a filesystem feature, with a single
   documented opt-in for a platform that cannot answer the check. The sibling plan deletes every
   instance of that check instead.
2. A test criterion asked for identical behavior on two simulated platform conditions. The plan
   declared the condition half obsolete because the sibling plan deletes the call that could
   raise that condition.

The plan also named an operator command as the interim workaround for the broken path.

## What the review verified

| Claim | Evidence at the review base | Result |
| --- | --- | --- |
| The sibling issue authorizes the deletion that resolves the first criterion | The sibling issue's own acceptance criterion requires that no check and no related environment variable remains in the codebase. It also names the helper. | Deletion is an authorized requirement, not an invented resolution |
| The sibling plan removes every instance of the check | The sibling plan's step named the helper definition and three call sites. A tree search confirmed each named call site exists in the module that the criterion concerns. | No instance remains on the criterion path |
| The obsolete test half tests a dead path | No other module reads the platform list attribute for that check after the sibling step; the only call that raises the condition is the deleted helper. | The half is obsolete; the plan declared the deviation for ratification |
| The named workaround covers the broken path | The command handler has an offline issuance branch, but a guard refuses every non-service credential and points the caller to the interactive request command. The broken path serves the ordinary-user class. | The workaround is partial; it does not cover the broken class |
| The plan's prose description of the surviving checks is accurate | The two surviving checks have separate clause lists. They share only the identity-comparison helper, not one validator. The step text correctly calls them two hand-rolled clause lists. | Non-blocking note; the normative requirement map is correct |

## Decision branches the entry keeps

1. **Deletion can discharge a consolidation-and-opt-in criterion.** Verify the sibling issue's
   acceptance criteria first. Verify that the sibling plan names every call site. If no instance
   remains, the drift concern behind the criterion holds with zero instances. A reviewer who demands
   the helper writes dead code that the dependency then deletes.
2. **The resolution is conditional.** The plan must declare the dependency order and the review
   must record the condition. This is not an unconditional pass on the criteria.
3. **An obsolete test half needs an explicit disposition.** Confirm that the raised path is gone
   and that the plan declares the deviation. A declared deviation is not silent closure.
4. **A workaround claim needs the guard for the affected class.** A branch or option symbol in the
   handler is not proof. Read the guard that decides whether the affected class reaches the branch.
5. **Grade against the normative requirement map and the code.** Rationale prose can mislabel a
   criterion or overstate shared structure. A rationale defect is non-blocking if the normative map
   and the code support the same verdict.

## Verification limits

- Read-only plan review. No implementation ran, no tests ran, and the dependency plan was not yet
  landed. The resolution of the criterion rests on the dependency plan and issue text, not on a
  merged change.
- Duplicate and open-pull-request discovery followed the learn workflow at a synchronized
  default-branch commit. The local knowledge checkout had an unpushed commit, so the delivery
  worktree started from the verified remote default-branch head and the local corpus comparison was
  a limit.

## Related entries

- `plan-review-strict-rubric-iteration` owns the requirements-map, locator, and amendment rebinding
  checks. This entry adds the delegated-claim branches.
- `planning-removal-scope-all-expressers` covers planning a removal across all expressers. This
  entry covers a reviewer accepting a sibling plan's removal as an acceptance-criterion resolution.
- `planning-verify-issue-premise-before-implementing` covers premise verification and the
  overtaken-by-events disposition. This entry covers a deliberate dependency contract that is
  declared in advance.
- `deprecated-api-removal-plan-review` covers operator-facing removal plans. This entry covers a
  claimed interim workaround in any plan.
