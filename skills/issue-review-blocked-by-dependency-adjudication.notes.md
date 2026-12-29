# Notes: Issue-Review Blocked-By Dependency Adjudication

Supporting detail for
[issue-review-blocked-by-dependency-adjudication.md](issue-review-blocked-by-dependency-adjudication.md).
The main skill holds the decision rule; these notes hold the source-session evidence.

## Source session summary

- Independent round-1 plan review in a multi-issue documentation epic.
- The plan bound a base commit and declared a documentation-only scope of two paths.
- Two acceptance criteria referenced artifacts absent at the bound base:
  - the canonical component-architecture template; and
  - the architecture structural test.
- The issue body itself named both artifacts in its requirements, and its dependency section
  declared "Blocked by" the blocker issue.
- The blocker issue:
  - was open;
  - listed the template as deliverable 1 and the structural test as deliverable 12;
  - declared itself blocked by nothing and the blocker of the rest of the issue group;
  - used a different plan format than the review pipeline of the reviewed issue;
  - carried a non-ready plan-stage verdict in that other pipeline.

## Checks performed (read-only at the bound base)

```bash
# 1. Base ancestry and tip check.
git merge-base --is-ancestor <base> origin/main

# 2. Absence proof at the bound base commit for each cited artifact.
git cat-file -e <base>:<template-path> || echo ABSENT
git cat-file -e <base>:<test-path>    || echo ABSENT

# 3. Cited source section boundaries at the bound base commit.
git show <base>:<layout-document> | awk 'NR>=<start> && NR<=<end>'

# 4. Cited decision-record files and titles at the bound base commit.
git ls-tree -r --name-only <base> -- <decision-record-dir>

# 5. Issue-side dependency verification.
gh issue view <blocker> --json number,title,state,labels -q '.number, .title, .state'
gh issue view <blocker> --json body -q .body | grep -E 'deliverable|Blocked by|Blocks'
```

Results:

- The base commit was an ancestor of the default branch and was its tip at review time.
- Both cited artifacts were absent at the base.
- The blocker issue delivered both artifacts and matched the plan's dependency direction.
- Creating the artifacts in the reviewed plan would duplicate the blocker's owned deliverables and
  break the wave ownership split. The recorded dependency was accepted as legitimate.
- Verdict: round-1 GO with coverage complete and no required findings. The live blocker state was
  recorded as a nonblocking note.

## Review-exchange mechanics used

```text
canonical snapshot producer -> inspect (ready, prepare_review)
read-only base verification -> prepare-review (reviewer assessment, round 1)
fresh snapshot -> identical re-prepare (same precondition and operation digest)
publish create -> verify-publication (verified)
```

## Limits

- The source session is one documentation-only plan review. The rule generalizes because the
  failure mode, the ownership test, and the verdict branch do not depend on the document type.
- The blocker pipeline format in the source session was foreign to the reviewed issue's exchange.
  The lesson records that state as a nonblocking note, not as a verdict blocker.
