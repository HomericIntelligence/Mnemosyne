# Evidence Case

## Observed host behaviors

One review workflow ran many times against one forge host. The shared writer tried `PATCH` on the
issue-labels collection, received HTTP 404, and reported `delivery_failed` after the comment had
posted. Three repair behaviors appeared across the run:

1. A caller re-sent the same desired list with `PUT` on the same URL. The host accepted it and the
   label landed.
2. Another caller deleted the opposite verdict label, then added the new label with `POST` and a
   single `labels[]` form field.
3. A later caller reported that the shared writer's `PATCH` still returned 404 and again repaired
   the set with `PUT`.

In every case the gate that required the label turned green after the label actually landed, and
the gate's own failure before that was only the missing label.

## Read-back assertions

The set was checked against the label list after each write:

- the intended verdict label is present;
- the opposite verdict label is absent;
- unrelated labels that were present before are still present.

## Script change

The shared writer was changed to try `PATCH`, then `PUT` with the same payload, then
`DELETE` of the sibling followed by `POST` of the new label. Every error is kept in the error
record. A simulated host that refused `PATCH` and `PUT` produced `commented` and `labelled` with
the expected call sequence, and a normal host used only `PATCH`.

## Partial failure in the review-delivery helper (2026-12-30)

One review-delivery helper was run against one pull request. The comment write
succeeded; the label step failed. The helper reported the delivery as failed
even though the review comment was already on the PR.

Repair used in the session:

1. The comment was left in place; it was not re-posted.
2. The label was applied through the documented CLI surface (`gh pr edit
   <n> --add-label <label>`), which is a different API than the raw REST
   labels collection. The raw methods (`PATCH` on the collection, and the same
   call from the helper) both returned 404 while the GET on the same collection
   succeeded and returned the current list.
3. The result was verified by reading the labels back with `gh pr view`
   (`[.labels[].name]`) before the auto-merge was armed.

Two reusable details:

- A failed label step in a delivery helper is a delivery-channel failure, not a
  verdict failure. Do not re-post the comment; apply the label by hand and
  read the label state back.
- Read the installed script before trusting the record. The notes of the main
  skill claim the shared writer carries the fallback chain, but the installed
  script in this environment was PATCH-only. The fix may have landed elsewhere,
  not on the host that runs the script.
