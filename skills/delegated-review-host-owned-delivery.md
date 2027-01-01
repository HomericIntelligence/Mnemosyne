---
name: delegated-review-host-owned-delivery
license: BSD-3-Clause
description: "Make a delegated read-only review prompt, contract, or shared policy return findings and a verdict to the host, and leave publication, labels, thread decisions, and merge with the host. Use when: (1) a read-only reviewer reports that it cannot review because its prompt tells it to publish, resolve threads, apply labels, or merge, (2) a host-owned automation prompt inherits an interactive mode or human-approval gate from a shared contract, (3) a shared review skill or authority policy says a review request is read-only without naming who delivers it, or (4) a prompt references an interactive workflow or write action that a read-only job cannot execute."
category: tooling
date: 2027-01-01
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - delegated-review
  - read-only
  - host-owned
  - review-contract
  - prompt-authoring
  - verdict
  - publication
  - labels
  - thread-decisions
  - merge
  - automation
  - authority
  - mode-selection
  - approval-gate
---

# Delegated Review: Host-Owned Delivery

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2027-01-01 |
| **Objective** | Make a delegated read-only review return findings and a verdict to the host while the host owns delivery, and keep host-owned automation out of interactive approval gates. |
| **Outcome** | Operational. Applied to read-only review and planning prompts, shared policy text, and a host-owned automation entry rule in a shared contract. Prompt contract tests passed and write-capable flows kept delivery. |
| **Verification** | verified-local. Prompt rendering and contract tests in the source workstream passed; no controlled comparison across harnesses was run. |

A read-only reviewer cannot publish a review, resolve a thread, apply a label, or control merge. A prompt that gives these actions to the reviewer asks for work that the tool scope forbids. The reviewer can stop or report that it cannot review, and the stage gets no verdict. Keep the review output and the delivery actions in separate owners.

## When to Use

- A read-only reviewer reports that it cannot review because its prompt tells it to publish, reply to threads, apply labels, or merge.
- A prompt for a read-only job invokes a shared interactive review skill or a workflow that needs forge writes.
- A host-owned automation prompt inherits an interactive mode or a human-approval gate from a shared instruction contract.
- A shared review skill or authority policy says that review is read-only but does not name who publishes, labels, resolves threads, or merges.
- You rewrite review prompts and must keep older prompt overlays or callers renderable.

## Verified Workflow

### Quick Reference

```text
Delegated read-only reviewer:
  inspect -> findings + structured verdict -> return to host
  no publish, no thread reply or resolve, no label, no merge, no source edit

Host:
  receives verdict -> publishes, labels, decides threads, controls merge

Authorized delivery owner without a host owner:
  may keep publication, thread decisions, labels, and merge

Host-owned automation contract:
  check the host-owned automation exemption before interactive mode selection
  do not require human approval that the job prompt does not require
```

### Suggested Approach

1. **Name the review boundary and the delivery owner.** State in the prompt or contract that the delegated review is read-only. Name the output as findings plus a verdict returned to the caller or host. State that the host owns publication, labels, thread decisions, and merge. A delegated review never publishes, replies, resolves, labels, or calls a merge operation. It does not edit source files or run shell commands when the job is read-only.
2. **Make read-only review prompts self-contained.** Replace an instruction to invoke an interactive review skill with the review criteria, evidence requirements, and output contract directly in the prompt. Keep the rubric independent of a skill reference. Remove references to workflows and tools that require write capability. Give the reviewer a structured output shape, such as a JSON object with inline findings and a verdict, so the host can consume the result without a second conversion.
3. **Remove host actions instead of adding a sandbox fallback.** A read-only prompt that keeps publish, thread, label, or merge commands and says "skip these steps if the sandbox blocks them" still assigns host actions to the reviewer. The reviewer must discover the boundary from a tool failure. Remove the commands and state the host ownership directly.
4. **Keep write prompts and authorized delivery separate.** A write-capable prompt or workflow that is the authorized delivery owner can still keep thread replies, thread resolution, labels, and auto-merge. Do not remove host delivery from the host; move delivery out of read-only prompts into the host step. When a clarification step would apply a label, request a structured verdict instead and let the host apply the label.
5. **Put the ownership statement in the canonical authority policy.** A statement that "analysis, review, or planning stays read-only" is incomplete. Add that analysis, review, or planning alone does not authorize source edits, that a delegated review returns its report and verdict to the coordinator or host, and that the host or authorized coordinator owns publication, labels, thread decisions, and merge. Link shared skills and prompts to this policy instead of copying the authority text into each file.
6. **Exempt host-owned automation prompts before mode selection.** In a shared core or host contract, check for a host-owned automation job prompt before selecting an interactive mode or an approval path. For such a prompt, follow the job prompt and the repository agent guide, do not select an interactive collaboration mode, and do not stop for human approval that the job prompt does not require. State that the host owns Git operations, publication, labels, thread decisions, and merge.
7. **Test the rendered contract across variants and overlays.** Add focused tests for rendered read-only prompts that assert the absence of publish, thread-resolution, label, and merge instructions and the presence of the findings and verdict return. Assert that host-owned write prompts keep host delivery and that plan or clarification prompts request a structured verdict. Keep older prompt overlay variables renderable until all overlays are updated, and test an older overlay. Test rendered prompt content and behavior, not prose style alone.

If a shared prompt cannot be changed in the same operation, keep the read-only reviewer read-only and report the missing host delivery step. Do not add write actions to a read-only contract to work around an absent host step.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Interactive review skill invoked by a read-only reviewer | The prompt told the reviewer to run a shared review workflow that posted the review, replied to and resolved threads, applied labels, and armed or disabled merge | The read-only job could not run the write actions and reported that it could not review; the stage stalled without a verdict | Put the review criteria and verdict output in the prompt; remove write actions from read-only prompts; return findings and the verdict to the host |
| Write steps with a sandbox fallback | The read-only prompt kept thread and merge commands and added a fallback that skipped them when the CLI was unavailable | The prompt still assigned host actions to the reviewer and made the boundary depend on a tool failure | Remove host-only commands from read-only prompts and state host ownership directly |
| Read-only policy without a delivery owner | The shared policy said that review requests remain read-only but did not name who publishes, labels, resolves threads, or merges | The reviewer could stop after the report or try to publish from a read-only context; the delivery owner was ambiguous | Name the host or authorized coordinator as owner of publication, labels, thread decisions, and merge |
| Host-owned automation prompt passed through the interactive gate | The shared contract selected an interactive mode and human-approval gates because it did not check for host-owned automation first | The host-owned job could stop for approval that its job prompt did not require | Add the host-owned automation exemption before mode selection and state that the host owns delivery and merge |
| Prompt rewrite broke older overlays | A prompt variable that older reviewer overlays referenced was removed without a compatibility path | Older overlays could no longer render the review prompt | Keep referenced variables compatible until every overlay is updated, and render-test an older overlay |

## Results & Parameters

### Configuration

```yaml
reviewer_boundary:
  source_edits: forbidden
  publish: host
  labels: host
  thread_decisions: host
  merge: host
  shell: forbidden
reviewer_output:
  findings: inline list with defect and expected behavior
  verdict: structured object, for example JSON
  publication_fields: none
write_owner_prompt:
  thread_replies: host
  thread_resolution: host
  labels: host
  auto_merge: host
shared_contract:
  host_owned_automation_exemption: before mode selection
  human_approval: only when the job prompt requires it
  authority_statement: analysis, review, or planning alone does not authorize source edits
verification:
  read_only_prompts: assert no publish, thread, label, or merge directions
  write_prompts: assert host-owned delivery remains
  overlays: render with older overlay references
  verdict_shape: parse the structured verdict returned to the host
```

### Expected Output

- A read-only reviewer returns findings and a structured verdict without a publication attempt.
- The host receives the verdict and performs publication, labels, thread decisions, and merge.
- A host-owned automation job does not stop for interactive mode selection or human approval that its job prompt does not require.
- Older prompt overlays still render, and write-capable flows keep delivery.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Anonymized multi-repository workstream | 2026-12: read-only review, planning, and shared policy prompts updated; host-owned automation entry rule added; prompt contract tests passed; write-capable flows kept delivery | Generalized evidence in [notes](delegated-review-host-owned-delivery.notes.md) |

## References

- [Coordinator-owned terminal review lanes](coordinator-owned-terminal-review-lanes.md): launch ownership, hand-back output, and blocked-reviewer authority; this entry covers prompt and policy authoring for delegated read-only reviewers.
- [Automation agent tool scopes: least privilege](automation-agent-tool-scopes-least-privilege.md): enforcement of read-only tool availability; this entry makes the prompt and ownership match that scope.
- [Review author and reviewer role separation](review-author-reviewer-role-separation.md): separation of author answers and reviewer verdicts; this entry keeps delivery with the host.
