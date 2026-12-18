---
name: llm-prose-narrative-voice-directive
description: "Make LLM-written report prose read naturally instead of like a fact recital. Use when a model drafts narrative sections from collected data and the prompt mandates short declarative or controlled-language sentences at low temperature, or readers describe the output as robotic."
category: documentation
date: 2026-12-18
version: "1.0.0"
user-invocable: false
tags: [llm, generated-prose, prompt-design, narrative, voice, system-prompt, temperature, report-generation, controlled-language, asd-ste100]
---

# LLM Prose: Separate Narrative Voice From Factual Guardrails

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Make model-written narrative sections of a data-driven report read like an account by an author, not a telegraphic recitation of facts. |
| **Outcome** | Operational. Replacing the controlled-language style directive with a narrative voice directive, and raising sampling temperature from 0.3 to 0.5, produced accepted prose; the repository prompt kept the narrative-over-recitation rule. |

## When to Use

- An LLM writes the narrative sections of a report from collected data: status reports, weekly summaries, change write-ups.
- The prompt or system directive mandates short declarative sentences, controlled-language style (for example ASD-STE100), or terse fact statements for the prose.
- Sampling temperature is low (0.3 or below) and the output reads like a bullet list written as sentences.
- A reader describes the output as robotic, a fact recital, or missing a story.

## Verified Workflow

### Quick Reference

```text
Split the prompt into two layers:
  hard rules:  supplied data only; no invented numbers, dates, references, or plans;
               no personal data; strict output contract
  voice rule:  name the persona; ask for narrative flow, varied sentence length,
               cause and effect, no boilerplate or marketing
Raise temperature modestly (0.3 -> 0.5).
Re-render with the same pinned data window, then audit the cited identifiers.
```

### Suggested Approach

1. Split the system text into hard factual guardrails and a voice directive.
   Keep every correctness rule: use only the supplied data; never invent
   numbers, dates, references, or plans; exclude personal data; keep the JSON
   output contract.
2. Replace any controlled-language voice rule (for example "short declarative
   sentences in the spirit of ASD-STE100") with a narrative voice rule. Name
   the persona: the author who did the work tells the reader what happened.
   Ask for varied sentence length, a first-person voice where it fits, cause
   and effect, and no boilerplate or marketing. A clause such as "narrative
   flow beats terse recitation" keeps clarity without crushing the story.
3. Do not use a technical-documentation standard as the voice directive for
   narrative prose. A controlled language improves procedures and manuals.
   As the governing voice of a report, it removes the connective tissue that
   carries cause and effect, so the reader sees a fact recital.
4. Raise the sampling temperature a small step (0.3 to 0.5) so that phrasing
   can vary. Keep the JSON contract checks; the existing repair path handles
   an invalid response.
5. Re-render with the pinned data window and the same inputs so that only the
   wording changes. Then audit the prose again with
   [llm-prose-citation-identifier-audit](llm-prose-citation-identifier-audit.md):
   a new voice rewrites references, and citation sets shift between reruns.
6. Keep the honesty rule in the voice rule too: when the data does not
   explain an event, the prose says so plainly. A natural voice does not
   permit speculation.
7. Backfill missing data before you judge or tune the voice. Empty placeholder
   sections stay flat under any style directive; the story starts when the
   sections have real numbers.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Strict controlled-language directive | The system prompt required short declarative sentences in the spirit of ASD-STE100 Simplified Technical English at temperature 0.3, with all factual guardrails intact. | The draft was accurate but read as a robotic fact recital; the reader rejected the prose and asked for a natural rewrite. | The style directive controls the voice; the factual guardrails were correct and did not need removal. Replace only the voice layer. |
| Voice rewrite on placeholder data | Rewrote the voice while two telemetry sections still said that no data was collected. | The empty sections stayed flat under the new voice; the reader asked why there was no data, and the report gained its full narrative only after the telemetry backfill. | Backfill the collected data first, then tune the voice on complete content. |

## Results & Parameters

### Configuration

```yaml
prompt_layers:
  hard_rules: [data-only, no-invented-facts, no-pii, output-contract]
  voice_directive: narrative-flow + persona + varied-sentence-length + no-boilerplate
sampling_temperature: 0.5   # raised from 0.3
rerun: [pinned-window, same-inputs, citation-audit]
```

### Expected Output

- The generated prose names the period's theme and tells the work as cause and effect instead of a list of merged items.
- Every number, date, and reference still comes from the supplied data.
- The citation audit still finds all in-dataset identifiers and confirms each out-of-dataset reference against the system of record.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private weekly-report pipeline | Three revisions of one data-driven report: strict-style draft, natural-voice rewrite, narrative retelling after telemetry backfill | The reader accepted the natural voice; the repository prompt kept the narrative-over-recitation rule. See [notes.md](llm-prose-narrative-voice-directive.notes.md). |

## References

- [LLM prose citation identifier audit](llm-prose-citation-identifier-audit.md) — verify every cited identifier after a voice rewrite.
- [Report metric: consume the number before trusting it](report-metric-consume-before-trusting.md) — verify that reported numbers reach the rendered output.
- [Weekly report hand-correction](weekly-report-hand-correction.md) — boundary: hand rewrite of a generated draft for end readers; this skill fixes the generator voice instead.
- [Tone-matched documentation](tone-matched-documentation.md) — boundary: matching an existing human author's tone in placeholder sections; this skill authors the voice directive itself.
