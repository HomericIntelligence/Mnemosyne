---
name: grafana-state-timeline-string-values-and-gaps
description: "Fix a Grafana state timeline that shows -∞+ instead of text values, or carries an old state across empty time. Use when: (1) cells or legend of a state timeline read -∞+, (2) a state stays coloured through a period with no rows or past the last row, (3) the panel says the data does not have a time field, or (4) you verify a dashboard change in a browser without saving it."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [grafana, state-timeline, color-mode, thresholds, insertNulls, value-mapping, dashboard, browser-verification]
---

# Grafana State Timeline: String Values and Gaps

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Make a state timeline with string states show the state text and show gaps where there is no data. |
| **Outcome** | Successful on Grafana 13.1.1: browser renders before and after matched the stored rows. |

## When to Use

- A `state-timeline` panel whose value field is a string shows `-∞+` in place of the values.
- The last state continues across buckets that have no row.
- A panel shows "Data does not have a time field" after its query returned no rows.

## Verified Workflow

### Quick Reference

```json
"fieldConfig": {
  "defaults": {
    "color": { "mode": "fixed", "fixedColor": "gray" },
    "custom": { "insertNulls": 300000 }
  }
}
```

### Suggested Approach

1. For string states, do not use `color.mode: thresholds`. Thresholds colour numbers; with strings the panel printed the threshold range `-∞+`. Use `fixed` for the fallback colour and give each state its colour in value mappings.
2. Set `custom.insertNulls` to the bucket width in milliseconds. A missing bucket then shows as a gap, and a state ends one bucket after its last row.
3. Run the panel query for the same time range before you read an empty panel as broken. With no rows, the timeline reports that the data has no time field.
4. To check a change on a live server without saving it, intercept the dashboard response in a headless browser and change only those values. Grafana 13 can send the browser a v2 format with panels under `spec.elements`, so change that shape, not the file shape.
5. Compare each rendered interval with the stored rows.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Rely on the dashboard file alone | Read the panel JSON and query without a render | Both looked valid; the fault appears only when the panel draws string values | Render the panel |

## Results & Parameters

### Configuration

```yaml
color_mode: fixed
insert_nulls_ms: 300000   # equal to the query bucket width
```

### Expected Output

- State text appears in the cells.
- Empty buckets are blank.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production operations dashboard | Grafana 13.1.1, one state-timeline panel | Before: `-∞+` over the full width. After: named states over the stored intervals |

## References

- [Grafana state timeline documentation](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/state-timeline/)
