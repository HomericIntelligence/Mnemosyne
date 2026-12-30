---
name: restricted-role-alert-view-grants-and-projection
license: BSD-3-Clause
description: "Design or repair SQL status views for restricted-reader alert lanes and operator tools. Use when a frequent alert tick queries a full status view, when a restricted read-only role queries an ungranted base table or helper, when a view error becomes silent unknown alert state, or when status predicates disagree about completed lifecycle states."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [sql-view, restricted-role, read-only, grants, alert-lane, projection, postgresql, status-view, lifecycle-state]
---

# Restricted-Role Alert View Grants and Projection

**Supporting details:** [notes](./restricted-role-alert-view-grants-and-projection.notes.md)

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Give each SQL status view one consumer contract: a cheap, granted projection for frequent alert ticks, a complete view for operators, and one completed-state rule shared by every predicate. |
| **Outcome** | Operational. Review fixes split an alert projection from an operator view, moved a policy-table drift query behind a granted view, added role grants, tested the exact consumer queries under the restricted role, and aligned completed-state predicates. |

A view can pass unit tests and fail in production for two reasons. The restricted reader role has no grant on a directly queried base table or helper function. Or every alert tick runs expensive operator-only aggregates. A consumer error handler that converts failure to `unknown` hides the first problem.

## When to Use

- A frequent alert or monitor lane queries a SQL status view that also feeds an on-demand operator command.
- The status view computes per-row bounds, recursive size totals, default-partition counts, action aggregates, or dry-run joins that the alert lane does not use.
- A consumer under a restricted read-only role queries a base catalog or policy table directly.
- A view or helper function has a grant for one restricted role, but not for another role that runs the same query.
- A status view marks a terminal lifecycle state as pending or incomplete while other code accepts it as completed.
- A view query failure becomes bounded `unknown` lane state, so the alert never fires.

Do not use this rule for a one-shot migration read that has no recurring consumer. For preview-role provisioning and rollback flags, use [dedicated-preview-read-role-rollback-flags](dedicated-preview-read-role-rollback-flags.md).

## Verified Workflow

### Quick Reference

```sql
-- Cheap projection for the alert lane: only fields that feed alert checks.
CREATE OR REPLACE VIEW alert_status AS
SELECT policy.object_name,
       policy.classification,
       policy.budget_bytes,
       lag.watermark_seconds,
       runs.last_success_at,
       runs.last_failure_at
FROM policy
LEFT JOIN lag ON lag.object_name = policy.object_name
LEFT JOIN runs ON runs.object_name = policy.object_name;

-- Keep expensive bounds, size totals, and action totals in operator_status.
GRANT SELECT ON alert_status TO restricted_reader;
GRANT EXECUTE ON FUNCTION cheap_helper(text) TO restricted_reader;
```

```sql
-- Test the exact consumer query under the restricted role on a real database.
SET ROLE restricted_reader;
SELECT * FROM alert_status ORDER BY object_name;
SELECT object_name FROM inventory_drift ORDER BY object_name;
RESET ROLE;
```

### Suggested Approach

1. **List the consumers and their fields.** Name each read path, its cadence, its role, and every column it uses. An alert tick usually needs lag, last success, last failure, budget, horizon, oldest sample, and drift. An operator view also needs newest bounds, per-partition size totals, default-partition counts, dry-run state, and reclaimed totals.
2. **Split the alert projection from the operator view.** Create a separate view with only the alert fields. Leave expensive fields in the operator view. When the alert still needs an expensive measure, use a narrower helper (for example, oldest sample only), and restrict size work to rows whose budget requires it.
3. **Put every restricted-role read behind a granted view.** Do not let the alert consumer query a base policy or catalog table directly. Grant `SELECT` on every view the role reads, and grant `EXECUTE` on each `SECURITY DEFINER` helper function. Update both the migration grant block and any separate grant-refresh script. When a direct base-table query must remain, grant read access to that table and test it under the role.
4. **Use one completed-state rule in every predicate.** When a lifecycle has more than one completed state (for example, partitioned and legacy-dropped), every `CASE`, refusal reason, and alert check must accept the full completed set. Apply `NOT IN (<completed states>)` or one shared predicate instead of comparing against one state. Search for all copies before you change one.
5. **Test the consumer path under the role on real PostgreSQL.** Create the roles before migrations, apply all migrations to an empty database, then run the exact consumer query under `SET ROLE`. Test a positive row and a drift or missing-object condition. Assert that each role can read the alert view and drift view. A mock connection cannot show a missing grant, view-owner execution, or role error.
6. **Check documentation against observed output.** State which view each consumer reads, which alerts exist, what the CLI prints, and what one dry run or execute action writes. Do not claim that the CLI prints an alert or that execute writes one action row per candidate.
7. **Record the coverage limit.** If the real database is unavailable locally, state that the role test is CI-owned. Do not treat unit mocks as proof of grants or projection cost.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Granted only the status view and helper functions | Added view `SELECT` and function `EXECUTE` grants for the restricted roles | A drift query still read a base policy table directly. The role lacked read access, the lane error handler swallowed the failure, and drift alerts stayed in `unknown` | Move every restricted-role read behind a granted view or grant the base table. Test the exact consumer query under the role |
| Reused the full operator status view in the alert lane | Pointed the frequent alert query at the operator view | Every tick evaluated min/max bounds, recursive size totals, default-partition counts, and run/action joins | Split a cheap alert projection from the full operator view and leave operator-only fields out |
| Checked one completed state in the view | Compared the lifecycle status with only the partitioned state | The dropped state still showed as pending and added an incomplete refusal | Use the full completed-state set in every view and consumer predicate |
| Verified with a mock database connection | Added a unit test that returned canned rows | The mock could not show missing grants, helper execution, or role errors | Run the consumer query under `SET ROLE` on real PostgreSQL and keep that test in CI |
| Described maintenance writes as one row per candidate for all modes | Wrote one growth rule for dry run and execute | Dry run writes one action row per candidate. Execute writes one action row for the action it tries, plus a recovery row | Describe each mode from the code path that writes its records |

## Results & Parameters

### Configuration

```text
operator status view  -> all bounds, size, reclaim, dry-run, and action totals; on demand
alert status view     -> lag, last success/failure, budgets, oldest sample, horizon, drift; frequent
drift view            -> one row for each unregistered or invalid object; frequent
grants                -> SELECT on consumed views; EXECUTE on called helpers
direct base query     -> move behind a granted view, or grant SELECT and add a role test
```

### Expected Output

- The frequent alert lane reads only the cheap view under the restricted role.
- The drift view returns unregistered rows under the restricted role and fires the drift alert.
- Every completed lifecycle state shows as complete in the status view and refusal list.
- Expensive operator-only measures do not appear in the alert projection.
- Real-database role tests pass for each restricted reader role.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Database-backed telemetry retention service | Review fixes for a partitioned raw-retention lifecycle | Focused unit tests passed. Real-database role and view tests were added and skipped locally because the pinned PostgreSQL service was unavailable. See [notes](./restricted-role-alert-view-grants-and-projection.notes.md). |

## References

- [Dedicated preview read role and rollback flags](dedicated-preview-read-role-rollback-flags.md)
- [Validate cold cutover lifecycle state](validate-cold-cutover-lifecycle-state.md)
- [Doc claim drift liveness and provenance gate](doc-claim-drift-liveness-and-provenance-gate.md)
