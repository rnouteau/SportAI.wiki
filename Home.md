# SportAI — Model test results

Auto-updated from NRT runs on `main` (CI + nightly). Pull request NRT runs do **not** update this page.

Charts only: TOTAL `F1-Score` over time for each suite (history in wiki `nrt-history.json`).

## Latest run

| Field | Value |
| --- | --- |
| Status | FAIL |
| Generated | 2026-11-21 17:25:25 UTC |
| Workflow | Tests |
| Commit | `e4ee400` |
| Actions run | [open](https://github.com/rnouteau/SportAI/actions/runs/44921579285) |

## F1 over time

### Tennis ball tracking

```mermaid
xychart-beta
    title "Tennis ball tracking F1-Score"
    x-axis ["2026-11-15", "2026-11-15", "2026-11-16", "2026-11-16", "2026-11-16", "2026-11-17", "2026-11-17", "2026-11-17", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-21"]
    y-axis "F1" 0.83 --> 0.93
    line [0.8830, 0.8830, 0.8830, 0.8830, 0.8830, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780]
```

### Tennis player detection

```mermaid
xychart-beta
    title "Tennis player detection F1-Score"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-21"]
    y-axis "F1" 0.80 --> 1.00
    line [1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8485]
```

### Tennis court detection

```mermaid
xychart-beta
    title "Tennis court detection F1-Score"
    x-axis ["2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-21"]
    y-axis "F1" 0.93 --> 1.00
    line [0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815, 0.9815]
```
