---
name: github-issue-label-write-method-fallback
description: >-
  Apply a verdict or gate label when the GitHub issue-labels endpoint rejects `PATCH` with
  HTTP 404 or another error. Use after a review or gate decision when the label write fails,
  when a required label check stays red because the label never landed, when a host accepts only
  one HTTP method on the labels collection, or when two opposite verdict labels must not coexist.
category: tooling
date: 2026-12-17
version: "1.0.0"
user-invocable: false
tags:
  - github
  - labels
  - gh-api
  - http-method
  - http-404
  - verdict-label
  - gate
---

# GitHub Issue-Label Write Method Fallback

## Overview

| Field | Value |
| ------- | -------- |
| **Date** | 2026-12-17 |
| **Objective** | Land one verdict label on an issue or pull request when the documented label write fails. |
| **Outcome** | Successful. Three hosts accepted different methods for the same label set. |

A required label check reads the label list. It does not read the HTTP method that wrote the
list. When one method fails with 404 or another refusal, another method can still set the same
label. Verify by reading the labels back.

## When to Use

- A review or gate decision needs one label and the label write command fails.
- A required "label present" status check stays red after a label write that reported success.
- A host accepts only one of `PATCH`, `PUT`, or `POST` on `repos/<owner>/<repo>/issues/<n>/labels`.
- Two opposite verdict labels exist and exactly one must remain.

## Verified Workflow

### Quick Reference

Read the current labels, then try the methods in order:

```bash
gh api repos/<owner>/<repo>/issues/<n>/labels --jq '.[].name'
# 1. replace the list with PATCH (documented form)
gh api --method PATCH repos/<owner>/<repo>/issues/<n>/labels --input payload.json
# 2. replace the list with PUT (same payload)
gh api --method PUT repos/<owner>/<repo>/issues/<n>/labels --input payload.json
# 3. remove the opposite verdict label, then add the new one
gh api --method DELETE "repos/<owner>/<repo>/issues/<n>/labels/<sibling>"
gh api --method POST repos/<owner>/<repo>/issues/<n>/labels -f 'labels[]=<label>'
# verify: exactly one verdict label is present
gh api repos/<owner>/<repo>/issues/<n>/labels --jq '.[].name'
```

`payload.json` holds `{"labels":[...already present names..., "<new label>"]}` with the opposite
verdict label removed.

### Suggested Approach

1. Read the labels first and build the desired list: keep every unrelated label, drop the opposite
   verdict label, add the new one.
2. Send `PATCH` with the desired list. On success, skip the rest.
3. On failure, record the first error verbatim, then send `PUT` with the same payload.
4. If `PUT` also fails, `DELETE` the opposite verdict label (URL-encode the colon in `state:...`),
   then `POST` the new label. Treat a missing opposite label as success for the delete step.
5. Read the labels back and assert the result: the new label is present, the opposite is absent,
   and unrelated labels are unchanged. Do not report success from an exit code alone.
6. If a script performs the label write, give it this order as the fallback chain and keep every
   failure in its error record. A fixed fallback removes the per-caller hand repair.
7. If all three methods fail, report the exact errors and the read-back list. A 404 on one method
   does not prove the token lacks label access; test another method before you conclude that.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Treat the 404 as a missing label scope | Stop after `PATCH` returned 404 and report a permission gap | Another method on the same endpoint accepted the same payload with the same token | Test the other methods before you blame the token |
| Add the new label without removing the opposite | `POST` the new verdict label only | Both verdict labels then gate on or mislead readers | Build the desired list and remove the sibling first |
| Trust the exit code | Report the label applied from the command result | A method can return success without the intended set; or the wrong endpoint form returns a list | Read the labels back and assert the set |
| Apply the label by hand in a review script only | Each caller invents its own workaround | Later callers repeat the failure; some flip the label on a failed write | Put the fallback chain in the shared writer |

## Results & Parameters

| Parameter | Meaning | Guidance |
| --------- | ------- | -------- |
| `sibling` | The opposite verdict label | Remove it in `PUT` payloads and in the `DELETE` step |
| URL encoding | `state:implementation-go` in a URL path | Percent-encode `:` as `%3A` |
| Read-back | `gh api .../labels --jq '.[].name'` | Required before reporting success |
| Fallback order | `PATCH` then `PUT` then `DELETE`+`POST` | Stop at the first success; keep all errors |

## Supporting Detail

See [notes](./github-issue-label-write-method-fallback.notes.md) for the three observed host
behaviors and the read-back assertions that caught each failure.
