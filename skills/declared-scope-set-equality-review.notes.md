# declared-scope-set-equality-review — supporting notes

These notes hold supporting evidence for
[declared-scope-set-equality-review.md](./declared-scope-set-equality-review.md).
They are not part of normal retrieval.

## Source sequence

1. An issue declared exactly three paths to create: a shell check script, a
   Python smoke-check script, and a behavior-test module. Its acceptance
   criteria table bound criteria to named behavior tests in that module.
2. An earlier review round found undeclared paths added beside the declared
   set and returned a blocking scope finding. The author removed the
   undeclared paths.
3. A later head merged the target branch and added a commit that removed the
   declared behavior-test module and a policy file that the target branch had
   already removed. The commit message recorded the removal as "per author
   direction" and argued that the check itself is the test.
4. The issue body was not amended. It still declared all three paths and the
   acceptance criteria.
5. The delivered set recomputed from the merge base with the target branch
   contained the two scripts and two deployment inventory lines. The declared
   test module was absent at the reviewed head.
6. The surviving scripts were byte-identical to the earlier reviewed revision,
   so a content comparison alone would not show the missing path.
7. A repository search found no test and no caller for the new scripts.

## Verification commands and results

- `git cat-file -e <reviewed-head>:<declared-path>` reported the declared test
  module as absent.
- `git diff --name-status <merge-base> HEAD` gave the exact delivered set.
- A sorted set comparison in both directions reported the missing path and
  showed no undeclared addition.
- A fresh read of the issue body showed the declaration unchanged.

## Why the substitute did not satisfy the criteria

The shell script invokes the real tool. It cannot prove that a stale input
fails before the install starts, that an exact option is used, or that an input
change during the run fails. The acceptance criteria needed a controlled
substitute that records calls or mutates the input.
