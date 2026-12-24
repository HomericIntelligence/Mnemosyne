---
name: wire-capability-probe-before-config-registration
license: BSD-3-Clause
description: "Probe a deployed service's wire capability with minimal live requests before an installer writes client configuration that depends on it, and hold the last known-good form when the probe is unsupported or inconclusive. Use when: (1) an installer or refresh writes references in a new wire form that the current source supports, (2) a deployment record's version or source fields would decide what the serving binary supports, (3) the deployed endpoint answers a not-found error for the new form while the old form still answers, (4) a fallback mode must flip automatically after the deployment upgrades, (5) the conclusive unsupported outcome and the inconclusive outcome select the same fallback mode, and the final message must not report a definite rejection for an inconclusive probe, (6) a not-found-class fallback is a normal state and must not emit a warning, (7) a discovery or listing result would decide whether to replace a working fallback, or (8) a provider-wide compatibility setting applies to several model classes."
category: tooling
date: 2026-12-23
version: "1.3.0"
user-invocable: false
verification: verified-live
tags: [installer, deployment-record, version-skew, capability-probe, adaptive-registration, fallback, wire-compatibility, refresh, model-serving, diagnostics, inconclusive, silent-fallback, consumer-proof, compatibility-matrix]
---

# Wire-Capability Probe Before Config Registration

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-23 |
| **Objective** | Stop an installer from registering client references or behavior that the deployed service or consumer cannot prove. |
| **Outcome** | Successful — the installers probe the live endpoint, prove the consumer applies the intended behavior, gate provider-wide settings across affected model classes, select the reference form from a decision table, hold the safe form when the probe is inconclusive, and keep the conclusive unsupported fallback silent. |

## When to Use

- An installer, generator, or refresh writes client configuration that references a service capability in a new wire form: a reference prefix, a route, a field, or a flag.
- The current source tree supports the new form, and you are about to conclude that the deployed binary supports it too.
- A deployment record, manifest, or registry names a version or a source revision, and you would trust that field to learn what the serving binary runs.
- The deployed endpoint answers a not-found-class error for the new form while the old form still answers.
- A conclusive unsupported result and an inconclusive result select the same fallback mode, and you must decide which outcome warns and what the final summary says.
- You design a fallback mode and need decision rules for supported, unsupported, and inconclusive probes.
- The probe only shows a discovered item or a parsed configuration, and you consider that proof that the consumer applies the intended behavior.
- A provider-wide compatibility setting affects more than one model class, and you plan to remove a working fallback after a single-class check.

## Verified Workflow

### Quick Reference

```text
Treat a deployment record's identity fields as provenance of the record
producer, not of the serving binary.

One minimal request per form, on a target the deployment serves in the old
form, decides the mode. Inconclusive means the old form plus a warning.
Re-probe on every refresh.

Both the conclusive unsupported outcome and every inconclusive outcome
select the old form. Record the probe outcome separately from the selected
mode. The conclusive unsupported fallback is normal and silent: do not warn
and do not repeat a rejection claim in the final summary. Warn only for an
inconclusive probe, and name the failed evidence.

A listing proves discovery only. Run one representative operation and inspect
the emitted request or result before replacing a working fallback. Probe each
affected model class live before a provider-wide setting removes the fallback.
```

Decision table:

| Old form | New form | Mode to register |
| --------- | --------- | ----------------- |
| answers   | answers   | new form |
| answers   | not-found-class error | old form (normal, silent fallback) |
| answers   | 5xx, timeout, auth failure, cold target, redirect | old form, warn (inconclusive) |
| no answer | any answer | old form, warn (inconclusive) |

### Suggested Approach

1. Name the capability and its two forms: the old form that shipped releases
   already serve, and the new form that the current source supports.
2. Pick a probe target that the deployment demonstrably serves in the old
   form. A live-pool or serving-set status source names one. Never probe a
   starting, stopped, or unknown target; a cold target makes the probe
   inconclusive.
3. Send the minimal request in the old form first. Require a success status.
   Without that baseline, the probe cannot blame the form.
4. Send the same minimal request in the new form. A success status selects
   the new form. A not-found-class error selects the old form as a normal,
   silent fallback. Any other result is inconclusive; select the old form and
   warn. Record the outcome as supported, unsupported, or inconclusive. Keep
   it separate from the selected mode.
5. Write the configuration in the decided mode. Keep the full inventory in
   both modes: the mode changes the reference form, not the registered set.
   Do not derive the final message from the mode alone. The unsupported and
   inconclusive outcomes both select the old form, but only the inconclusive
   outcome warns.
6. Bake the decided mode into every background component that rewrites the
   same configuration (a monitor, a refresher, a scheduler). A background
   component must not re-probe or rewrite forms on its own, or it flips the
   configuration back between user runs.
7. Re-probe on every refresh, and again when the record moves the endpoint.
   When support appears, the refresh flips the mode without a code change.
8. When a mismatch surprises you, capture the deployed error text and search
   the current source tree for it. Error text that does not exist in the
   source is evidence that the serving binary predates the source you read.
   A record's version field or source digest can describe the component that
   wrote the record, not the component that serves the requests.
9. While the gap is open, restore the live configuration to the last
   known-good form first, then ship the probe. Do not leave live inference
   broken while a fix is in review.
10. Print the selected mode and the registered reference form. The conclusive
    unsupported outcome is a normal fallback: do not emit a warning and do not
    repeat a rejection claim in the final summary. An inconclusive outcome
    warns and names the failed evidence.
11. Prove the capability through the consumer. A model list that contains a
    probe item proves parsing and discovery only. Run one representative
    operation against the probe endpoint, inspect the emitted request or final
    result, and require the intended behavior. If the behavior is absent,
    select the fallback mode even when discovery succeeded.
12. Gate a provider-wide compatibility flag across each affected model class
    with live requests before you remove the working fallback. One passing
    class does not prove a setting that applies to every class. If a required
    class is unavailable or fails, keep the fallback.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Trusted the deployment record's version and source fields to conclude that the serving binary supported the new reference form | The fields described the record producer; the serving binary ran an older release; every request in the new form answered a not-found error on every route | Verify the capability with a live request. Treat record identity fields as producer provenance only |
| 2 | Registered the new form unconditionally, because the current source canonicalizes it at request time | Live requests failed for every client; the deployed error text did not exist anywhere in the source tree | Absent error text in the source is evidence of an older deployed binary. Probe before you write |
| 3 | Left the live client configuration on the new form while the gap was open, and planned to fix it in a follow-up change | Live inference broke for the whole gap window; a restore to the previous configuration became an extra emergency step | Restore the last known-good configuration first. Ship the adaptive probe second |
| 4 | Keyed the final summary text only on the selected mode | The conclusive unsupported outcome and every inconclusive outcome select the old form; an inconclusive probe printed a definite rejection and contradicted its own warning | Store the probe outcome separately. Keep the conclusive unsupported outcome silent. Print a distinct warning with the failed evidence only for an inconclusive probe |
| 5 | Emitted a warning and repeated a rejection line in the final summary for every conclusive not-found-class fallback | The deployed service that predates the new reference form is a normal state; the warning appeared on every install run and reported a problem while the old form worked | Treat the conclusive unsupported fallback as normal and silent. Reserve warnings for inconclusive probes |
| 6 | Accepted discovery of a probe model in a listing as proof that the consumer applied the declared default behavior | The listing proved parsing only. The default behavior could be read and still not emitted. Review rejected the claim until a representative operation showed the expected request field | Run one representative operation and inspect the emitted effect before replacing the fallback |
| 7 | Removed the working fallback for a provider-wide compatibility setting after checking only a reasoning-required model | The setting applied to every model, including a non-reasoning class that could reject the extra field | Probe each affected model class live and keep the fallback until all required classes pass |

## Results & Parameters

### Configuration

Probe request shape:

```text
target    one model or route the deployment serves in the old form
form-old  the reference form shipped releases serve
form-new  the reference form the current source supports
request   minimal authenticated request; smallest possible body; short timeout
baseline  form-old must answer success; otherwise the probe is inconclusive
```

Mode rules:

```text
supported      form-new answers success            -> register form-new; report acceptance
unsupported    form-new answers not-found-class
               while form-old answers success      -> register form-old; silent normal fallback
inconclusive   any other result                    -> register form-old; warn and name the failed evidence
outcome        record supported, unsupported, or inconclusive separately from the mode
re-probe       every refresh and endpoint move     -> flip when supported
consumer-proof listing is insufficient             -> run one operation; inspect request/result
scope-proof    provider-wide setting                -> live check each affected model class
```

### Expected Output

- The installer prints the decided mode and the registered reference form.
- The conclusive unsupported outcome is silent: no warning and no rejection
  claim in the final summary.
- The inconclusive outcome warns and names the failed evidence. It selects the
  old form and does not claim a rejection.
- Re-probing on refresh flips the old form to the new form when the deployment
  accepts it. The normal fallback needs no per-run message.
- The background components honor the baked mode between user runs.
- Native mode is selected only after one representative operation proves that
  the consumer applies the intended behavior.
- A provider-wide compatibility setting has live passing evidence from each
  affected model class before the working fallback is removed.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A model-serving platform | Client installer rewrite with a new provider-qualified reference form | The deployment record named a current source revision, but the serving binary predated the canonicalization; two independent live probe passes confirmed the gap. Evidence in [notes](wire-capability-probe-before-config-registration.notes.md) |
| A model-serving platform (follow-up review) | Review of the same installers after the probe shipped | The final text keyed only on the selected mode. Because both the unsupported and inconclusive outcomes select the old form, an inconclusive probe printed a definite rejection. Evidence in [notes](wire-capability-probe-before-config-registration.notes.md) |
| A model-serving client installer | Removal of the expected not-found warning | The installer now treats the not-found prefix probe as a normal bare-id fallback with no warning or summary rejection line; inconclusive probes still warn. Evidence in [notes](wire-capability-probe-before-config-registration.notes.md) |
| A model-serving client installer | Native discovery with a default-behavior claim and a provider-wide compatibility setting | A listing-only probe did not prove the default behavior. A representative completion against a loopback gateway confirmed the emitted field, and live requests passed on both the reasoning-required and non-reasoning model classes before the fallback was removed. Evidence in [notes](wire-capability-probe-before-config-registration.notes.md) |

## References

- [Deployed-version runbook goal feasibility](deployed-version-runbook-goal-feasibility.md) — read the deployed ref before you publish version-keyed directions
- [Release embedded-script capability guard](release-embedded-script-capability-guard.md) — guard embedded-script calls against older fleet releases
- [Comet live read-only release status probe](comet-live-readonly-release-status-probe.md) — read-only status evidence from a live deployment
