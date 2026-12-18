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
