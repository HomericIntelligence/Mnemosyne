# Supporting evidence: review-exchange-issue-marker-conflict

Privacy-safe session details for [review-exchange-issue-marker-conflict.md](review-exchange-issue-marker-conflict.md).
Project, repository, path, issue, and comment identifiers are withheld.

## Source shape (2026-12-29)

A resumed independent issue-plan review built a fresh canonical snapshot and ran the exchange
inspection. The issue had four comments:

1. A plan comment with the plan marker line and no author-event carrier (a later revision).
2. An older review comment with the review marker line, a reviewed-plan source-token line, and a
   review-exchange state carrier from a superseded plan state.
3. A newer review comment with the review marker line only and no carrier.
4. A non-artifact decision comment with no marker.

The issue also carried a verdict label that disagreed with the newer review comment. The label is not
artifact identity; the inspection result and marker census are the evidence.

## Inspection result

```json
{
  "status": "withheld",
  "next_action": "human_decision",
  "plan": null,
  "review": null,
  "state_sha256": null,
  "diagnostics": [
    {
      "code": "marker_conflict",
      "message": "The issue contains multiple canonical planning markers."
    }
  ]
}
```

The helper refuses the snapshot when the plan-comment count is greater than one, the review-comment
count is greater than one, or one comment holds both role markers.

## Read-only recovery probes

Two synthetic snapshots copied the live snapshot and removed one comment each. The same exchange
helper inspected each copy:

| Snapshot change | Result |
| ------- | ------- |
| Remove the older carrier-bearing review comment | `status=ready`, `next_action=prepare_review`, no diagnostic |
| Remove the newer marker-only review comment | `status=withheld`, diagnostic `review_drift` ("The review carrier does not bind the current issue state."), `next_action=human_decision` |
| Remove both review markers | `status=ready`, `next_action=prepare_review` |

The probes confirm that a marker-only plan comment plus a marker-only review comment is an
unversioned plan-and-review pair that the reviewer adopts with an explicit legacy import, and that the
old carrier cannot bind the newer plan and issue state.

## Write boundary

No forge write occurred in this session. The conflicting comments were preserved. The verdict label
was left unchanged.
