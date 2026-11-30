---
name: attribute-shared-environment-change-before-restore
description: "Find who changed shared environment state before you restore it. Use when records, links, or configuration of a shared environment moved or vanished while you were not the actor, your own step now refuses (for example, no active runtime), and another agent or session on the same account may be in the middle of an operation."
category: debugging
date: 2026-11-29
version: "1.0.0"
user-invocable: false
tags: [multi-agent, shared-state, attribution, restore, coordination, deployment, evidence]
---

# Attribute a Shared Environment Change Before You Restore It

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-29 |
| **Objective** | Avoid a collision with a peer's half-finished operation. Identify the actor from evidence, then let the owner decide how to recover. |
| **Outcome** | Operational: the actor was found in minutes from read-only evidence, and no restore overwrote the peer's work. |

## When to Use

- You run a step on a shared environment (a deployment lane, a shared cluster directory, a service root) and a pre-flight refuses with a message such as "no active release".
- A read-only look shows that records or links that you did not touch moved into a new directory, or disappeared, at a time that is not yours.
- Several agents or sessions share one account, so the account name does not identify the actor.
- A peer that you ask says "not me", or no peer answers.

## Verified Workflow

### Quick Reference

Stop your own writes. Collect read-only evidence, then ask:

```bash
ls -la --time-style=full-iso <shared-root>               # new names and exact mtimes
find <shared-root> -maxdepth 2 -newermt "<start>" ! -newermt "<end>" -printf '%TT %p\n' | sort
sacct -j <your-host-job> --starttime=<start> --endtime=<end> --format=JobID,JobName,Start,End,State   # did any of your steps run then?
grep -rl "<unique-token-from-the-new-name>" <shared-scratch-roots> 2>/dev/null   # sibling scripts that created it
```

### Suggested Approach

1. Stop every mutating step of your own. Keep the current state. Do not "repair" the refusal: the refusal is the correct symptom.
2. Build a timeline from read-only data: the exact time of the change, the scheduler record of your own steps around that time, and your own run logs. A match with your own step means you are the actor. No match means someone else is.
3. Search for the actor in places that your account can read: scratch or job directories of sibling sessions, for the unique token in the new directory name. A script that embeds the token gives the actor, the intent, and how far the operation went (for example, it moved the records and then failed on a missing dependency).
4. Ask the likely owner three things: did you do it, what is your plan, may I restore. Quote the path and the time. Ask the user if no owner replies within a bounded time (for example 30 minutes).
5. Post the facts on the shared thread, so that other agents stop their tests. Say that you did not restore anything.
6. Restore only after the owner or the user says so. A restore is the exact reverse of the recorded moves and nothing else. If the owner registers a new runtime instead, wait for that result.
7. Record the cause: the operation was half done after its first command failed. Tell the owner, so the failure is fixed.

Continue other independent work while you wait. Do not fabricate the missing records to pass the pre-flight.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Asked the sessions that were active nearby whether they did it. | Every answer was "not me" or silent; the real actor was a finished sibling job that could not answer. | A denial does not clear a session, and an absent answer does not prove an unknown actor. Use artifacts as evidence. |
| Attempt 2 | Blamed an earlier failed step of my own run, because it ran about three minutes earlier. | The scheduler listing showed that my step ended before the change and wrote only to its own evidence directory. | Compare the exact change time with the scheduler step list before you accept a guess. |
| Attempt 3 | Considered restoring the records right away, because the environment was down for my run. | The peer's operation could still resume, and a restore would collide with its second attempt. | Ask the owner first. Restoring is a decision of the operation's owner or the user. |

## Results & Parameters

| Parameter | Value | Meaning |
| --------- | ----- | ------- |
| Bounded wait for an owner | about 30 minutes | Then ask the user. Keep working on independent items in the wait. |
| Evidence order | change time, own scheduler steps, name token in sibling scratch | Cheap read-only checks first; no write is needed. |
| Restore scope | exact reverse of the recorded moves | No other change. Record what moved back. |

### Verification

- The actor and its intent are named from a script or log, not from a guess.
- No restore ran before the owner or the user approved it.
- The shared thread states the facts and what each agent must not do.

## Provenance

The evidence came from rehearsing a first conversion of a shared deployment lane. A pre-flight refused with "no active release" after another job on the same account moved the lane's runtime records into a new directory and then failed on a missing Python dependency. The directory name carried a distinctive token. A sibling job's scratch script with the same token showed the moves and the failure. The owner then said that another local agent was handling the lane, and the records came back through that agent's own registration.
