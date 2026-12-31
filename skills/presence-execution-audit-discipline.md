---
name: presence-execution-audit-discipline
description: "Run a read-only presence and execution audit of a documented component. Use when you must decide whether a documented component is present on a machine or ran, a bare-identifier sweep would produce false positives (animal/adjective names inside other words, heap siftUp/siftDown, the word 'number'), app-wide execution or network logs do not name the component, an available installer does not match the runtime artifact, a session-store hit has uncertain investigator provenance, or a zero-hit sweep must be validated before it is reported as absence."
category: testing
date: 2026-12-30
version: "1.3.0"
user-invocable: false
tags:
  - presence-audit
  - static-detection
  - execution-evidence
  - false-positive-hygiene
  - session-store-provenance
  - read-only
---

# Presence and Execution Discipline for a Static Detection Audit

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Decide, from read-only evidence, whether a documented component is present on a machine or ran, and state which evidence supports that decision. |
| **Outcome** | Operational. A bounded read-only sweep produced an explicit verdict and an honest limits list: no component was counted from a bare substring, and historical OS residue was kept separate from live installation. |

## When to Use

- A documented list of identifiers exists for a known component (telemetry, fingerprinting, or integration code described in public research), and you must decide whether that component is present on a machine.
- A quick grep for the component names returns many hits, and some of them are ordinary words inside component names (animal/adjective pairs such as "umber" inside "number", "glistening" inside an instrument name, "sift" inside a heap procedure like siftUp or siftDown).
- An audit tool's session store or command log contains a documented identifier, and you must classify its evidence domain and investigator provenance.
- You must separate three evidence tiers that are often conflated: the code is present, a local scheduling or cache artifact exists, and a log shows outbound network activity for that component.
- OS logs show that the application ran and made network requests, and you must decide whether those records show that the specific component ran.
- An available installer or archive does not match the executable identity recorded for the historical runtime.
- You have OS-level residue (for example a system preference or Spotlight record that references an application's bundle identifier) and must decide whether it means the application is installed now.
- You are leaving the evidence behind and must report what could not be checked.

## Verified Workflow

### Quick Reference

```text
1. Inventory live install state first: OS, app bundle path, CLI on PATH, package-manager state.
2. Bind code presence to the artifact identity. If the recorded runtime
   identity does not match an available installer or package, the running
   bundle is unavailable; do not use the available artifact as its evidence.
3. Sweep for each full identifier with context. Count only context-confirmed hits.
   Do not count session-store hits as target-native evidence. Call them
   investigator-generated only when record-level evidence ties them to this audit;
   otherwise report their provenance as unverified.
4. Validate a zero-hit sweep before reporting absence: run a control query for
   content the target must contain, and capture the scanner's true exit status
   with errors visible. Otherwise report the scan as inconclusive, not the
   component as absent.
5. Report three tiers separately: (a) code present, (b) scheduling/cache artifact,
   (c) logged component-specific outbound network activity. Code present is not
   proof it ran. App-wide process and network records are not tier (c).
6. Treat OS-level residue (system preference or Spotlight to a bundle ID) as
   historical presence, not installation. Live presence is the bundle/PATH/cache.
7. Bound the "not present" verdict. Report the sweep scope and limits with it.
```

### Suggested Approach

1. **Establish the live install state before any sweep.** Read the OS version, the app binary path, the CLI on `PATH`, and package-manager or bundle state. A bundle that does not exist is the first concrete absent signal. Do not infer presence or installation from other artifacts before this check. If the detection checklist names paths for a different operating system, map each check to the host platform's equivalent and report the mapping; absence of a path that cannot exist on the host is not an absence signal.

2. **Bind available artifacts to the runtime that ran.** Read executable identity records from OS diagnostics (path, version, and hash where present). Compare them with each available installer, archive, or package. If the identity does not match, the historical runtime bundle is unavailable. Report code presence only for the artifacts you inspected and mark the historical runtime unconfirmed. Do not use a newer or older installer as evidence for the build that ran. Compare version numbers only within the same version scheme.

3. **Sweep with full-context verification.** For each documented identifier, search the bundles, archive listings, config files, logs, caches, and session traces. For each hit, print the surrounding context. Count only hits that confirm the full identifier or the real artifact (a `.bin`/`.asar` with a meaningful name, a genuine timestamp key). Any bare-substring hit is a candidate to disconfirm, not a component. Documentation-only mentions and quoted prompt text are not code hits. A hit in the audit tool's session store, shell-capture log, prompt transcript, or command record belongs to the investigator's evidence domain, not the target's code, cache, or network evidence tiers. Do not count the store itself as target-native evidence in those tiers. Do not call the hit self-generated merely because the store belongs to the audit tool or contains the audit's search terms. Require record-level evidence that ties the hit to the current audit, such as a unique prompt or command marker in the same record or a verified session identifier. A marker elsewhere in the database is not sufficient. If the hit lacks that link, or the store's record boundaries are not established, report "session-store hit; investigator provenance unverified." This classification supports neither target presence nor target absence.

4. **Validate a zero-hit sweep before you report absence.** A zero-hit result is a true negative only when the search method demonstrably works on the target. Run a control query for content the target must contain — a string any build of the same artifact class includes — against the same target and scope, and confirm it is found. Capture the scanner's true exit status with errors visible: a pipe to `head`, `tail`, or a pager masks the scanner's status, and suppressed stderr hides scan errors. If the control query misses, the target's content is not in the searched form, or the scan errored, the zeros are inconclusive. Report the scanner limitation and keep the component's status unconfirmed. Do not report "not present" from an unvalidated scan.

5. **Keep the three evidence tiers separate.** (a) Code present: a context-confirmed identifier hit in an application bundle, archive, or installed package. (b) Scheduling/cache artifact: a timestamp or marker written only when the component was scheduled or ran, such as a `.next` entry in a cache. (c) Logged component-specific outbound network activity: a record that names the component, its unique executable or artifact, its dedicated endpoint or channel, or its dedicated helper. A process launch or outbound flow recorded only for the application or a generic helper is application-level evidence. It shows that the container ran, not that the component ran. Do not count it as tier (c). Code present is not proof it ran. Never collapse these tiers into one "present" verdict.

6. **Treat OS-level residue as historical presence, never as installation.** System preferences, shell profile-like records, and Spotlight indexing that reference an application's bundle identifier show that the application was installed at some point. The live-presence test is the bundle path, the binary on `PATH`, and the application's cache and data directories. If those are absent, the verdict is "not present" even when residue remains.

7. **Bound the "not present" claim with an explicit scope list.** A zero-hit result is a result over the sweep's declared scope. Report what was searched (bundles and archives, configs, logs, caches, session traces, application data directories) and what was not (a full-disk scan, network traffic, encrypted files you may not decrypt). A zero-hit claim that omits its scope is a stronger claim than the evidence supports.

8. **Report honestly and ship the limits with the verdict.** State tier (a), (b), and (c) with confidence, separate from the OS residue, and close with the list of items that could not be checked and why. Put generic application execution or network evidence in its own application-level line; do not attribute it to the component. If the runtime artifact is unavailable, state that the historical bundle could not be inspected. If you found residue but no live presence, say "historical presence, not currently installed". Do not say "it installed and ran" from a system file.

### Failure Shapes to Recognize

- A bare animal/adjective grep returns dozens of hits, all inside ordinary words; the analyst counts them as evidence and reports a phantom component.
- A system preference referencing a bundle identifier is quoted as proof that the app is installed; the bundle is absent.
- A "no component found" verdict is delivered without any scope, so a reader assumes a full-disk scan.
- An app that once ran leaves its system preferences and Spotlight references behind; a later audit mistakes them for a live install.
- A generic application process launch or outbound connection is counted as proof that a specific component ran.
- An installer or archive with a different executable identity than the historical runtime is treated as the code that ran.
- A zero-hit sweep is reported as proof of absence, but the scanner could not have matched the target's encoded form, or it errored while its exit status was masked by a pipe.
- An audit-tool session-store hit is called self-generated from its path alone, but no record-linked evidence verifies that provenance.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Count bare substrings from a session-trace dump (dozens of "umber" hits) | Assumed the hits were evidence of a component | Every hit was inside the word "number" (condition number, line number), and the trap was word-internal | Print context and confirm the full identifier before counting |
| Rely on OS-level residue as proof of installation | Quoted system preferences, a Spotlight record, and a Finder key referencing a bundle identifier as "installed" | The bundle was absent, the CLI absent, the cache absent, and the spotlight index returned no app | Live presence is the bundle/PATH/cache, not the system reference |
| Report zero hits as a negative verdict without a scope | Let the "not present" claim imply a full scan | The sweep covered standard application and user-data locations, excluded network traffic, and excluded encrypted files; the claim was broader than the evidence | Bound the verdict; report exactly what was searched and what was not |
| Treat app-level logs and an available installer as component evidence | Used historical process and network records plus available installer archives as proof that the component's build ran | The logs named only the application and generic outbound activity; the recorded runtime executable identity did not match any available installer, so the artifact that ran was not in scope | Require component-named records for execution and network tiers, and match executable identity before you analyze an available installer as the runtime artifact |
| Report absence from zero identifier hits without validating the search | Trusted identifier-only zeros over a large compiled binary and multi-gigabyte state trees | The exit status read after a pipe to `head` was the pager's, suppressed stderr hid scan errors, and a target whose content is not in searchable form would have produced the same zeros | Validate negatives: a control query for content the target must contain, plus the scanner's true exit status with errors visible, before any absence verdict |
| Call a session-store hit self-generated from its path | Classified exact identifier hits in the audit tool's session store as current-audit contamination without an independent provenance check | A unique current-prompt marker was absent, and the store could contain earlier sessions; the path did not prove who wrote the matching records | Do not count the store as target-native evidence. Claim investigator provenance only with record-linked current-audit evidence; otherwise report it as unverified |

## Results & Parameters

### Configuration

```yaml
static_detection_audit:
  install_state_first: bundle-path | binary-on-PATH | package-manager
  runtime_identity: recorded-hash-or-version matches available-artifact  # else runtime unavailable
  identifier_sweep: full-identifier-with-context      # never bare substring
  session_store_provenance: record-linked-current-audit-evidence-required  # else unverified
  evidence_tiers:
    code_present: identifier hit in bundle, archive, or installed package
    scheduling_cache_artifact: timestamp or marker written by the scheduler
    logged_network_activity: component-named log record; app-wide flow is not component evidence
  historical_residue: system-preference or Spotlight reference to a bundle ID
  attribution: component-specific records only
  negative_sweep_validation: control-query-found + true-exit-status-visible  # else inconclusive, not absent
  verdict_bound: sweep-scope-and-limits-reported
```

### Expected Output

- A verdict per component: present / present-but-unconfirmed / not present, with the bundle/binary path or "absent" as the live-presence test, and a separate "historical runtime unconfirmed" item when the runtime artifact cannot be matched.
- Three evidence tiers reported separately, each with a confidence level.
- Application-level execution or network records reported separately from component-specific evidence.
- An explicit list of items that could not be checked and why: network traffic, encrypted files, full-disk scans, and logs whose source paths are redacted.
- Zero false-positive hits counted as real component hits.
- Each session-store classification names its investigator evidence domain and marks investigator provenance as independently verified or unverified.
- A zero-hit result carries its scan-validation evidence (control query found; true exit status clean), or it is reported as inconclusive with the scanner limitation named.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal read-only audit session | A static-detection presence/execution sweep, 2026-12-30 | Validated locally: the corpus validator ran over the flat skill files. The sweep required no new network traffic and no decryption; the app data was absent, so the scheduling/cache tier could not be exercised on a live install. The historical runtime executable did not match the inspected installers, so the runtime artifact was unavailable. |
| An internal read-only audit session | A static-detection sweep over compiled native binaries and multi-gigabyte state trees on shared storage, 2026-12-31 | Validated locally: control-query and true-exit-status checks preceded every absence verdict; the sweep covered binaries, configs, logs, caches, and session traces, and the target binary was never executed. No new network traffic was generated. |
| An internal read-only audit session | Session-store false-positive classification, 2026-12-31 | An independent current-audit marker did not support a path-based self-generation claim. The report corrected the provenance to unverified and did not count the investigator's store as target-native evidence. |

## References

- [Absence of evidence is not completion proof](debugging-absence-of-evidence-verify-with-authority.md) — verify a missing artifact with the authority or the document that owns it before you conclude the absence.
- [Audit: orphan source sweep to find omissions](audit-orphan-source-sweep-to-find-omissions.md) — sweep the full source to find the hidden items instead of re-checking cited ones.
- [Pre-activation installed asset proof](pre-activation-installed-asset-proof.md) — prove what an installed package actually resolves before treating the install as verified.
