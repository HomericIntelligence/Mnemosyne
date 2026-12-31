---
name: presence-execution-audit-discipline
description: "Run a read-only presence and execution audit of a documented component. Use when you must decide whether a documented component is present on a machine or ran, a bare-identifier sweep would produce false positives (animal/adjective names inside other words, heap siftUp/siftDown, the word 'number'), or you must separate presence from execution evidence."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - presence-audit
  - static-detection
  - execution-evidence
  - false-positive-hygiene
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
- You must separate three evidence tiers that are often conflated: the code is present, a local scheduling or cache artifact exists, and a log shows outbound network activity.
- You have OS-level residue (for example a system preference or Spotlight record that references an application's bundle identifier) and must decide whether it means the application is installed now.
- You are leaving the evidence behind and must report what could not be checked.

## Verified Workflow

### Quick Reference

```text
1. Inventory live install state first: OS, app bundle path, CLI on PATH, package-manager state.
2. Sweep for each full identifier with context. Count only context-confirmed hits.
3. Report three tiers separately: (a) code present, (b) scheduling/cache artifact,
   (c) logged outbound network activity. Code present is not proof it ran.
4. Treat OS-level residue (system preference or Spotlight to a bundle ID) as
   historical presence, not installation. Live presence is the bundle/PATH/cache.
5. Bound the "not present" verdict. Report the sweep scope and limits with it.
```

### Suggested Approach

1. **Establish the live install state before any sweep.** Read the OS version, the app binary path, the CLI on `PATH`, and package-manager or bundle state. A bundle that does not exist is the first concrete absent signal. Do not infer presence or installation from other artifacts before this check.

2. **Sweep with full-context verification.** For each documented identifier, search the bundles, archive listings, config files, logs, caches, and session traces. For each hit, print the surrounding context. Count only hits that confirm the full identifier or the real artifact (a `.bin`/`.asar` with a meaningful name, a genuine timestamp key). Any bare-substring hit is a candidate to disconfirm, not a component.

3. **Keep the three evidence tiers separate.** (a) Code present: a context-confirmed identifier hit in an application bundle, archive, or installed package. (b) Scheduling/cache artifact: a timestamp or marker written only when the component was scheduled or ran, such as a `.next` entry in a cache. (c) Logged outbound network activity: a log record of the component's channel. Code present is not proof it ran. Never collapse these tiers into one "present" verdict.

4. **Treat OS-level residue as historical presence, never as installation.** System preferences, shell profile-like records, and Spotlight indexing that reference an application's bundle identifier show that the application was installed at some point. The live-presence test is the bundle path, the binary on `PATH`, and the application's cache and data directories. If those are absent, the verdict is "not present" even when residue remains.

5. **Bound the "not present" claim with an explicit scope list.** A zero-hit result is a result over the sweep's declared scope. Report what was searched (bundles and archives, configs, logs, caches, session traces, application data directories) and what was not (a full-disk scan, network traffic, encrypted files you may not decrypt). A zero-hit claim that omits its scope is a stronger claim than the evidence supports.

6. **Report honestly and ship the limits with the verdict.** State tier (a), (b), and (c) with confidence, separate from the OS residue, and close with the list of items that could not be checked and why. If you found residue but no live presence, say "historical presence, not currently installed". Do not say "it installed and ran" from a system file.

### Failure Shapes to Recognize

- A bare animal/adjective grep returns dozens of hits, all inside ordinary words; the analyst counts them as evidence and reports a phantom component.
- A system preference referencing a bundle identifier is quoted as proof that the app is installed; the bundle is absent.
- A "no component found" verdict is delivered without any scope, so a reader assumes a full-disk scan.
- An app that once ran leaves its system preferences and Spotlight references behind; a later audit mistakes them for a live install.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Count bare substrings from a session-trace dump (dozens of "umber" hits) | Assumed the hits were evidence of a component | Every hit was inside the word "number" (condition number, line number), and the trap was word-internal | Print context and confirm the full identifier before counting |
| Rely on OS-level residue as proof of installation | Quoted system preferences, a Spotlight record, and a Finder key referencing a bundle identifier as "installed" | The bundle was absent, the CLI absent, the cache absent, and the spotlight index returned no app | Live presence is the bundle/PATH/cache, not the system reference |
| Report zero hits as a negative verdict without a scope | Let the "not present" claim imply a full scan | The sweep covered standard application and user-data locations, excluded network traffic, and excluded encrypted files; the claim was broader than the evidence | Bound the verdict; report exactly what was searched and what was not |

## Results & Parameters

### Configuration

```yaml
static_detection_audit:
  install_state_first: bundle-path | binary-on-PATH | package-manager
  identifier_sweep: full-identifier-with-context      # never bare substring
  evidence_tiers:
    code_present: identifier hit in bundle, archive, or installed package
    scheduling_cache_artifact: timestamp or marker written by the scheduler
    logged_network_activity: log record of the component channel
  historical_residue: system-preference or Spotlight reference to a bundle ID
  verdict_bound: sweep-scope-and-limits-reported
```

### Expected Output

- A verdict per component: present / present-but-unconfirmed / not present, with the bundle/binary path or "absent" as the live-presence test.
- Three evidence tiers reported separately, each with a confidence level.
- An explicit list of items that could not be checked and why: network traffic, encrypted files, full-disk scans, and logs whose source paths are redacted.
- Zero false-positive hits counted as real component hits.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal read-only audit session | A static-detection presence/execution sweep, 2026-12-30 | Validated locally: the corpus validator ran over the flat skill files. The sweep required no network traffic and no decryption; the app data was absent, so the scheduling/cache tier could not be exercised on a live install. |

## References

- [Absence of evidence is not completion proof](debugging-absence-of-evidence-verify-with-authority.md) — verify a missing artifact with the authority or the document that owns it before you conclude the absence.
- [Audit: orphan source sweep to find omissions](audit-orphan-source-sweep-to-find-omissions.md) — sweep the full source to find the hidden items instead of re-checking cited ones.
- [Pre-activation installed asset proof](pre-activation-installed-asset-proof.md) — prove what an installed package actually resolves before treating the install as verified.
