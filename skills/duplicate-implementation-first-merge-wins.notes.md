# Duplicate Implementation: First Merge Wins — Supporting Notes

Bi-lane context, privacy-safe:

- Two pull requests implement one milestone issue. The accepted lane merges first, the
  duplicate stays open, and the local lane is in a final validation window.
- Two lanes that share a base commit can diverge in substance: different recording floors,
  different module constant names, different field names, different validation strictness,
  different worker-evidence hooks. The acceptance criterion binds on substance, not on the
  diff.
- In one accepted lane, the recording pipeline derives one short recording floor from a
  constant. The accepted main deliberately removes zero-duration acceptance: a light node
  keeps its real cost; a flat estimate would hide it, so the planner reader rejects zero
  durations. The duplicate lane wrote zero-second floors — a behavior the accepted main
  rejects. A textual-similarity merge of the duplicate is incompatible with that reader.
- Verified the remote reality before any closing action: the remote branch head, the
  pull request state, and the files the pull request claimed. A pipeline terminal verdict
  alone does not show whether the push landed.
- The accepted main's reality was verified by substance greps on the post-merge main
  (removed fields and functions gone from their old homes, new behavior present with its
  new names, docs page present, merged pull request's check rollup green).
- Loop-created lanes under a run directory are run-scoped durable state: the branch and
  worktree are kept for the owner, not deleted as disposable lane artifacts. A
  closed-without-merge pull request keeps its worktree until the owner decides.
- Evidence recorded after supersession: close with a pointer, capture timing and merge
  identifiers, post the final disposition on the work item's coordination thread, and only
  then remove the worktree and branch of your own lane.
