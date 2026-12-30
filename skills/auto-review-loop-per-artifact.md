---
name: auto-review-loop-per-artifact
license: BSD-3-Clause
description: "Use focused independent review for related artifacts and implementation changes whose citation, cross-reference, or acceptance-contract errors have significant downstream cost."
category: evaluation
date: 2026-05-12
version: "1.2.0"
user-invocable: false
verification: verified-local
tags: [review-loop, subagent, triage, convergence, divergence, confirmation-rereview, per-artifact-commit, audit, orchestration, acceptance-contract, requirements-verification]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/auto-review-loop-per-artifact.history"
history-cleanup-date: "2026-09-20"
---

# Auto Review Loop — Per Artifact

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-05-12 |
| **Objective** | Replace user-pause-for-review checkpoints with a subagent-driven write-review-fix-rereview-commit loop applied per artifact, so long-running multi-artifact tasks (research docs, issue bodies, design specs) self-correct without blocking on the user. |
| **Outcome** | Operational. 13 review-loop cycles ran across 7 artifacts in one session; each cycle caught real findings (multiple critical, dozens of high-confidence). Two critical findings were caught post-merge that prior reviewers had missed. Confirmation rounds also check the original acceptance contract, because a narrowed prior-finding list can approve a repaired head that still omits a requirement. |
| **Verification** | verified-local — review cycles caught findings in a private research session. Private project identifiers are omitted. |

## When to Use

- Producing a series of related markdown deliverables (research docs, issue bodies, design specs) where citation/cross-reference correctness matters and a downstream consumer will rely on the claims.
- Long-running task that would otherwise require many user interruptions for "is this OK?" — reserve user attention for decisions, not audits.
- Working with a project-specialized reviewer subagent that has WebFetch or other primary-source verification capability beyond what the orchestrator already has.
- Cost of a wrong artifact downstream is high (e.g., 25 GitHub issue bodies citing a fabricated paper, a published research note with an inverted inequality, a design doc whose pseudocode would propagate to implementation).
- Confirming a repaired revision after earlier review findings are resolved, especially when required checks are green and the caller wants an implementation verdict against an original issue or approved plan.

## When NOT to Use

- One-shot artifacts where review can happen at the end as a single human read-through.
- Code or implementation work where CI or type checking covers every acceptance requirement and no review is requested.
- Tasks where there's no specialized reviewer that adds signal beyond what the orchestrator already does — looping yields diminishing returns.

## Verified Workflow

### Quick Reference

The recorded helper below bounds one review attempt. Its `DIVERGED` result is a
signal to reassess the method, not a requirement to stop the user's task or ask
for permission to continue authorized work.

```python
def auto_review_loop(artifact_path, source_contract, reviewer_subagent, max_rounds=3):
    findings = None
    for round_n in range(1, max_rounds + 1):
        report = dispatch_reviewer(
            reviewer_subagent,
            artifact_path,
            source_contract=source_contract,
            prior_findings=findings if round_n > 1 else None,
        )
        if report.critical == 0 and report.contract_complete:
            commit(artifact_path, message=f"... ({round_n} review rounds)")
            log_worth_checking(report.worth_checking, "notes/review-followups.md")
            return CONVERGED
        # Triage and apply
        for f in report.critical:
            apply_fix(f)
        for f in report.high_confidence:
            if f.fix_is_unambiguous:
                apply_fix(f)
            else:
                add_assumption_marker(f.location)
        findings = report
    surface_to_user(findings)  # Diverged after max_rounds
    return DIVERGED
```

Confirmation re-review prompt template:

```text
Confirmation re-review of <artifact_path> at <reviewed_revision> after N fixes
from the prior round.

**Prior findings to verify:**
1. <Prior finding 1 description> — should now satisfy X. Verify.
2. <Prior finding 2 description> — should now satisfy Y. Verify.
...

**Original acceptance check (independent of the prior findings):**
Read <original request, issue, specification, or approved plan>. Map every
acceptance requirement to evidence at <reviewed_revision>. Report each
requirement that is absent, partial, or routed through the wrong path or entry
point. Do not limit the review to the prior findings.

**Verdict criteria:** all N prior items verify clean, every original acceptance
requirement has current-revision evidence, and no new errors are introduced.
CI success and prior-finding closure do not prove the acceptance mapping.

Report under <budget> words.
```

### Detailed Steps

**1. Triage the reviewer's findings explicitly.** A reviewer typically returns three classes of finding; route each one differently:

- **Critical findings** → verify the evidence and correct confirmed defects. Recheck affected claims before reporting them as resolved.
- **High-confidence concerns** → fix if the fix is unambiguous (one obvious correction); otherwise mark `[ASSUMPTION — to validate]` at the location and move on.
- **"Worth checking" items** → log to `notes/review-followups.md`; do not block the commit.

Without explicit triage, every finding becomes ambiguous and either everything blocks (slow) or nothing blocks (drift). The triage rule is the load-bearing decision.

**2. Confirmation re-review names the prior findings and checks the original acceptance contract.** The re-review prompt is not generic ("review this file again"). It enumerates each finding from the prior round and asks the reviewer to confirm the fix. This anchors attention and produces auditable "verified item N" outputs. The finding list is not the full pass criterion. Also give the reviewer the original request, issue, specification, or approved plan. Require a mapping from each acceptance requirement to evidence at the reviewed revision. The earlier review can miss a requirement that its findings did not name. For a configuration or dispatch change, verify every named entry point and the selected path that uses the new value. Green checks and resolved prior findings do not prove that mapping.

**3. Convergence criterion: zero critical findings, verified prior fixes, complete original acceptance evidence, and no new criticals introduced by the fixes.** A common failure is the fix-pass introducing a new critical (e.g., over-correcting an arithmetic claim and breaking the next paragraph's cross-reference). Another failure is a confirmation pass that verifies only the prior list and approves an incomplete original contract. The convergence test requires both prior-finding closure and current-revision evidence for every original requirement.

**4. Reassess review that makes no progress.** Repeated findings suggest a need to inspect primary evidence, narrow the review, or change the approach. The example's three-round budget bounds that helper, not the overall task. Continue useful work; ask the user only when a material decision or missing authorization prevents progress.

**5. Prefer coherent commits.** Group related artifacts when that keeps a correction understandable; separate independent changes when useful.

**6. Reviewer is read-only.** The reviewer reports findings, doesn't apply them. The orchestrating session (Claude) decides which findings to apply and how. This separation prevents the reviewer from "helpfully" rewriting the artifact in unauthorized ways and keeps the audit trail clean.

**7. Per-artifact reports stay inline; cross-artifact swarm reports land on disk.** Per-artifact review-loop reports are tool-call outputs (consumed by the orchestrator, not committed — they would clutter the repo). Cross-artifact swarm reviews (e.g., "review all 5 scoping docs across 5 dimensions") DO write findings to `notes/review_NN_role.md` so future sessions can audit which review pass caught which finding.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Pause-for-user-review at every step | Plan §3.0 originally had "stop for user review" between LITERATURE/ALGORITHM/CHARTER passes | User explicitly redirected: "don't pause for review, just update the plan to run the review using sub-agents and integrate the feedback" | Manual review pauses don't scale; reviewer agents do. Reserve user time for decisions, not audits. |
| Skipping confirmation re-review on "small" fix | After applying 8 fixes to LITERATURE.md, started to skip re-review since fixes seemed mechanical | The merged reviewer found a new finding the prior reviewer missed (ASGE VGG11 vs ResNet18-CHx4 architecture-scoping). Skipping would have shipped the broken claim. | Always re-review after fixes; the new round may catch what the prior round missed because the fixes change the context the reviewer reads. |
| Generic re-review prompts | Tried "review this again" without naming prior findings | Reviewer re-derived the audit from scratch and missed confirmation of specific fixes | Re-review prompts must enumerate prior findings ("verify item 1: should now read X") so the reviewer's output is checkable against the fix list. |
| Defined the confirmation pass only by prior-finding closure | A repaired revision resolved every disclosed finding, and all required checks passed. The confirmation review verified that short list and approved the revision. | Two original acceptance requirements were still unmet: one stage selected the wrong provider path, and one named command-line entry point still exposed a removed option. The checks exercised existing tests and did not prove the missing scope. | Confirmation review must verify the prior findings and independently map every original acceptance requirement to current-revision evidence. Fixed findings and green checks do not prove scope completeness. |

## Results & Parameters

### Loop control parameters (recommended defaults)

| Parameter | Default | Notes |
|-----------|---------|-------|
| `max_rounds` | 3 | After 3 rounds with criticals remaining, escalate to user. Bounds runaway loops. |
| Convergence test | `report.critical == 0 AND report.contract_complete AND no new criticals introduced by prior fixes` | All clauses required. `contract_complete` means every original acceptance requirement has current-revision evidence. The "no new criticals" clause catches over-correction. |
| Divergence test | 3 review rounds with any critical findings remaining | Any critical, even if different ones each round, counts toward the 3. |
| Per-artifact commit | One commit per artifact | Colocates findings + fixes in `git log`; do not batch. |
| Reviewer permissions | Read-only | Orchestrator applies fixes. Prevents unauthorized rewrites and keeps audit trail clean. |

### Triage matrix (apply per finding)

| Finding class | Action | Blocks commit? |
|---------------|--------|----------------|
| Critical | Fix immediately, re-review | Yes |
| Missing or partial original acceptance requirement | Report as a blocking contract gap and re-review after correction | Yes |
| High-confidence + unambiguous fix | Fix immediately, re-review | No (folded into next round) |
| High-confidence + ambiguous fix | Mark `[ASSUMPTION — to validate]` at location | No |
| Worth-checking | Log to `notes/review-followups.md` | No |

### Confirmation re-review prompt (copy-paste)

```text
Confirmation re-review of <artifact_path> at <reviewed_revision> after N fixes
from the prior round.

**Prior findings to verify:**
1. <Prior finding 1 description> — should now satisfy X. Verify.
2. <Prior finding 2 description> — should now satisfy Y. Verify.
3. <Prior finding 3 description> — should now satisfy Z. Verify.

**Original acceptance check (independent of the prior findings):**
Read <original request, issue, specification, or approved plan>. Map every
acceptance requirement to evidence at <reviewed_revision>. Report each
requirement that is absent, partial, or routed through the wrong path or entry
point. Do not limit the review to the prior findings.

**Verdict criteria:** all N prior items verify clean, every original acceptance
requirement has current-revision evidence, and no new errors are introduced.
CI success and prior-finding closure do not prove the acceptance mapping.

Report under <budget> words.
```

### Loop pseudocode (copy-paste)

```python
def auto_review_loop(artifact_path, source_contract, reviewer_subagent, max_rounds=3):
    findings = None
    for round_n in range(1, max_rounds + 1):
        report = dispatch_reviewer(
            reviewer_subagent,
            artifact_path,
            source_contract=source_contract,
            prior_findings=findings if round_n > 1 else None,
        )
        if report.critical == 0 and report.contract_complete:
            commit(artifact_path,
                   message=f"... ({round_n} review rounds)")
            log_worth_checking(report.worth_checking,
                               "notes/review-followups.md")
            return CONVERGED
        for f in report.critical:
            apply_fix(f)
        for f in report.high_confidence:
            if f.fix_is_unambiguous:
                apply_fix(f)
            else:
                add_assumption_marker(f.location)
        findings = report
    # Diverged after max_rounds
    surface_to_user(findings)
    return DIVERGED
```

### Report-routing rules

| Report type | Destination | Rationale |
|-------------|-------------|-----------|
| Per-artifact review-loop report | Inline tool output (consumed by orchestrator) | Would clutter the repo; only orchestrator needs it |
| Cross-artifact swarm review report | `notes/review_NN_role.md` (committed) | Future sessions need to audit which review caught which finding |
| Worth-checking items | `notes/review-followups.md` (committed, append-only) | Surface backlog for future sessions; do not block current commit |

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Private research project | Repeated review of related documents and issue bodies caught findings missed by earlier reviewers | Private provenance retained outside the public example |
| An implementation review session | Fresh review of a repaired revision whose disclosed findings were resolved and required checks passed | The original acceptance check found two unmet requirements; see [notes.md](./auto-review-loop-per-artifact.notes.md). |
