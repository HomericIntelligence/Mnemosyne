---
name: identity-exposure-check-stored-values
description: "Verify what a view shows about people from stored values, not field names. Use before you claim a page, API, export or log shows no user identity, or before you ask an owner to widen read access to it."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [privacy, access-control, identifiers, pii, review, test-oracle]
---

# Check stored values before you claim a view has no user identity

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Give an owner a true statement about who a view exposes before access to it widens. |
| **Outcome** | Operational. An independent review found names that a column-name search had missed, before the change merged. |

## When to Use

- You plan to show an operator page, API, export or log to more users.
- You write "this has no user data" in a question, plan, document or UI text.
- A test proves privacy by checking that a query or response lacks a field name.
- The view shows resource identifiers: job, replica, pod, host, path, queue or session names.

## Verified Workflow

### Quick Reference

A field named `replica`, `instance`, `job` or `path` can hold a username. Automation
often builds a resource name from its owner, for example `<prefix>-<owner>--<slot>`.

```sql
-- Count, do not print: how many displayed values carry an owner name?
SELECT count(*) AS shown,
       count(*) FILTER (WHERE value LIKE '<owner-prefix>%') AS with_owner
FROM (SELECT DISTINCT <displayed_column> AS value FROM <source>) AS v;
```

### Suggested Approach

1. List each string that the view renders or puts in a URL: labels, legends, table
   cells, filter values, link parameters and free-text fields.
2. Trace each identifier to the code that writes it. Look for a name built from a
   user, account, home directory or submitter.
3. Sample real values read-only when you can. Report counts, not names. If you
   cannot, say that the statement comes from code only.
4. Tell the owner the result in the access question itself. An approval given
   after a false "no user data" statement does not cover what the data holds.
5. Test the behaviour: seed an identifier that contains a name, read as the
   restricted role, and require that no output holds the name. Include filter
   values and links.
6. Mask at the source of the value, so filters compare the masked form too.
   Check other routes to the same owner (scheduler job ID, host, log link) and
   state what masking does not hide.

Also check free-text and manifest fields that become visible: they can hold paths
with other users' directory names, or secrets that an administrator wrote.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Search the queries | Searched the view's SQL for user and host column names | The name was inside a composed identifier | Field names do not show field content |
| Assert the SQL text | Required that the SQL not contain `username` | The test passed while the labels held names | Assert on rendered values with seeded names |

## Results & Parameters

| Parameter | Value |
| --------- | ----- |
| Evidence from stored values | Most displayed identifiers carried an owner name, although no query read a user column |
| Safe default when unsure | Hide the owner part from restricted roles, then ask the owner |
