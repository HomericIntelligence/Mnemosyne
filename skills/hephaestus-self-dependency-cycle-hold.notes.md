# Hephaestus Self-Dependency Cycle Hold — Notes

Supporting evidence for
[hephaestus-self-dependency-cycle-hold](hephaestus-self-dependency-cycle-hold.md).
The main file holds the rules. This file holds the observed run and its limits.

## Source evidence

- Context: one explicit-selection automation-loop wave over the child issues of a
  tracking issue on a shared host, four workers, self-hosted model gateway.
- One selected item produced the dependency resolver line
  `Cycle detected: [<n>, <n>]` every few seconds for the full observed window in
  two live runs. The admission module also logged
  `dependency cycle among implementation-queue issues [<n>] — keeping input order`
  at the same cadence.
- A `--dry-run` over the same selection reported for this item
  `FAIL:[dry-run] would wait 1.0s: dependency #<n> is still open`. Sibling items
  showed stage outcomes in the same summary (fail-back paths for approved-plan
  items, resumable planning for others).
- In the observed live windows the item never received an implementation
  workspace; the worktree inventory at run stop listed lanes for sibling items
  only. Sibling items were admitted and got implement jobs.
- The observed pair names the same issue on both sides, so the item's own
  dependency set contains the item.

## Limits

- The source of the self-edge was not determined within the observation window.
  The repair checks both sources the admission gate reads: the native tracker
  blocked-by relation, and the issue-body dependency parse.
- The self-edge removal and the resulting admission were not replayed during the
  observed session.
- A later read of the tracker relation API showed no remaining self-edge for the
  item; the item was closed after the observed window.
- Evidence comes from one host and one campaign; treat the tick cadence and wait
  value as observations, not required parameters.
- Local paths, host names, repository names, issue numbers, and model names are
  intentionally omitted from this record.
