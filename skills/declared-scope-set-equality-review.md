---
name: declared-scope-set-equality-review
description: "Verify a change against an issue's declared path set as set equality in both directions, reporting undeclared added paths and missing or deleted declared paths. Use when an issue says to create only these paths or keep all changes in declared paths, when a review must decide whether a change set matches that declaration, or when a declared behavior-test module is deleted or replaced by a script."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - pr-review
  - scope
  - declared-scope
  - set-equality
  - undeclared-path
  - missing-deliverable
  - scope-creep
  - behavior-test
  - issue-body-authority
---

# Declared Scope: Check Extra and Missing Paths

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a change obeys an issue that declares the exact paths or deliverables it requires. |
| **Outcome** | Operational. A declared path set is a two-sided contract. A path outside the declaration and a declared path missing at the reviewed head both fail the scope check. |

An issue that says to create only named paths, or to keep all changes in declared
paths, makes the declaration a set-equality contract:

- **Ceiling.** A changed path outside the declared set is an undeclared addition.
- **Floor.** A declared path absent at the reviewed head is a missing deliverable.
  A deletion is a scope finding even when the remaining files are byte-identical
  to the previously reviewed content.

A scope check that searches only for extra files passes a change that silently
deletes a declared path.

## When to Use

- An issue names the exact paths to create, or says to keep all changes in named paths.
- A review must decide whether a diff or branch delta is within declared scope.
- An issue declares a behavior-test module as a deliverable, and a change deletes it with the argument that the script is itself the test.
- A commit message claims author direction for a scope reduction, and the issue body is not amended.
- A reviewed head advances, and you must decide whether the new change set still matches the declaration.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the declared set from the issue body, not from a prior review or a commit message.
gh issue view <ISSUE> --json body -q .body

# 2. Compute the delivered set from the merge base of the reviewed head and the target branch.
base=$(git merge-base origin/main HEAD)
git diff --name-status "$base" HEAD

# 3. Prove each declared path exists at the reviewed head (floor).
git cat-file -e "HEAD:<path>" && echo present || echo missing

# 4. Compare both directions (bash process substitution; inputs sorted).
comm -23 <(sort declared.txt) <(sort actual.txt)   # declared but missing
comm -13 <(sort declared.txt) <(sort actual.txt)   # extra and undeclared
```

Use the merge base of the reviewed head and the current target tip. An older
base commit makes target-branch files look like changes and can hide the true
delta.

### Suggested Approach

1. **Read the declaration from the issue body.** The issue body is the
   requirements authority. Record the declared path set and the stated allowed
   changes. Do not accept a review summary, a commit message, or a comment as
   the declaration.
2. **Resolve the delivered set.** Compare `git diff --name-status` from the
   merge base with the target branch to the reviewed head. Record the full head
   commit identifier.
3. **Check the ceiling.** Report each changed path that the declaration does
   not cover as an undeclared scope addition.
4. **Check the floor.** Verify that every declared path exists at the reviewed
   head with an existence check such as `git cat-file -e`, `git ls-tree`, or a
   file test. Do not infer presence from a diff summary or from a prior round.
   A missing declared path is a blocking scope finding.
5. **Do not accept a substitute for a declared behavior-test module.** The
   issue can bind acceptance criteria to named tests in a declared test
   module. Deleting the module leaves those criteria unverified. A shell
   harness that invokes the real tool cannot be its own oracle. It cannot
   prove failure before the install starts, exact option use, or input drift
   during the run. Those properties need a controlled substitute that records
   calls or changes the input. Report the missing module and the unverified
   criteria.
6. **Treat an unrecorded author-direction claim as unverified.** A commit
   message that says a declared path left the change set "per author
   direction" does not amend the issue body. Read the issue body again. If it
   still declares the path, the change contradicts the current requirement.
   State that the issue body is the requirements authority and require either
   an issue amendment or restoration of the path.
7. **Report both directions and the reviewed head.** Give the declared set,
   the delivered set, the extra paths, the missing paths, and the commit
   identifier that the verdict binds to.

### Decision Table

| Observation | Required outcome |
| --- | --- |
| Delivered set equals declared set at the reviewed head | Scope satisfied. Continue other checks. |
| Changed path outside the declared set | Report an undeclared scope addition. Do not pass the scope check. |
| Declared path absent at the reviewed head | Report a missing deliverable and block. Do not accept surviving content as equivalent. |
| Declared behavior-test module deleted because "the script is the test" | Block when the issue binds acceptance criteria to named tests. A harness is not its own oracle. |
| Commit message claims author direction for a scope reduction, issue body unchanged | The issue body remains the requirements authority. Require an issue amendment or restore the path. |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Checked only for extra files | Compared the diff against the declared path set and confirmed that no additional path appeared. | A later head deleted the declared behavior-test module, and the one-directional check still passed. | Compare set equality in both directions: a missing declared path is a scope violation too. |
| Accepted "the script is itself the test" | Deleted the declared test module and treated the check script as its own verification. | The harness invokes the real tool. It cannot prove failure before install, exact option use, or mid-run input drift, which need a controlled substitute. | A declared behavior-test module bound to acceptance criteria is a deliverable. |
| Trusted a commit message as a scope amendment | Read "per author direction" in a commit message and accepted the reduced scope. | The issue body still declared the path. The commit message is evidence, not an amendment of the requirements. | Read the live issue body as the requirements authority and require it to change before accepting a reduced set. |

## Results & Parameters

### Configuration

```yaml
declared_paths: []        # exact path set from the issue body
base: <merge-base with the target branch>
head: <reviewed commit>
extra_paths: <delivered - declared>
missing_paths: <declared - delivered>
declared_tests: []        # named behavior tests bound to acceptance criteria
authority: issue-body
```

### Expected Output

- The declared path set read from the issue body.
- The delivered path set computed from the merge base to the reviewed head.
- Each path that differs, in both directions: extra and missing.
- For a missing declared test module, the acceptance criteria left unverified.
- The reviewed head commit identifier that the verdict binds to.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A code review session | A declared three-path change after a later head deleted the declared behavior-test module | The missing declared path and the unverified acceptance criteria were reported as a blocking scope finding. See [notes.md](./declared-scope-set-equality-review.notes.md). |

## References

- [PR review behind base: contribution and scope](pr-review-behind-base-contribution-scope.md)
- [PR review evidence discipline](agents-pr-review-evidence-discipline.md)
- [Verification gate: zero-test false pass](testing-verification-gate-zero-test-false-pass.md)
- [Plan review strict rubric iteration](plan-review-strict-rubric-iteration.md)
- [Peer-relayed authorization is not user authorization](peer-relayed-authorization-is-not-user-authorization.md)
