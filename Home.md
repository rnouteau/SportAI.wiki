# SportAI — Model test results

Auto-updated from NRT runs on `main` (CI + nightly). Pull request NRT runs do **not** update this page.

## Latest run

| Field | Value |
| --- | --- |
| Status | PASS (see metric notes) |
| Generated | 2026-11-18 10:11:03 UTC |
| Workflow | NRT Nightly |
| Commit | `08d9b14` |
| Actions run | [open](https://github.com/rnouteau/SportAI/actions/runs/44279586666) |
| Tolerance | 0.0050 |

## F1 over time

TOTAL `F1-Score` for each NRT publish on `main` (kept in wiki `nrt-history.json`).

### Tennis ball tracking

```mermaid
xychart-beta
    title "Tennis ball tracking F1-Score"
    x-axis ["2026-11-15", "2026-11-15", "2026-11-16", "2026-11-16", "2026-11-16", "2026-11-17", "2026-11-17", "2026-11-17", "2026-11-18"]
    y-axis "F1" 0.83 --> 0.93
    line [0.8830, 0.8830, 0.8830, 0.8830, 0.8830, 0.8780, 0.8780, 0.8780, 0.8780]
```

| Date | F1 | Status | Commit |
| --- | --- | --- | --- |
| 2026-11-18 | 0.8780 | PASS | [`08d9b14`](https://github.com/rnouteau/SportAI/actions/runs/44279586666) |
| 2026-11-17 | 0.8780 | PASS | [`cd78467`](https://github.com/rnouteau/SportAI/actions/runs/44107544347) |
| 2026-11-17 | 0.8780 | FAIL | [`e7ce854`](https://github.com/rnouteau/SportAI/actions/runs/44095585937) |
| 2026-11-17 | 0.8780 | FAIL | [`e8a4ada`](https://github.com/rnouteau/SportAI/actions/runs/44063568263) |
| 2026-11-16 | 0.8830 | PASS | [`bfa41b3`](https://github.com/rnouteau/SportAI/actions/runs/43836744432) |
| 2026-11-16 | 0.8830 | PASS | [`171c5ca`](https://github.com/rnouteau/SportAI/actions/runs/43787629937) |
| 2026-11-16 | 0.8830 | PASS | [`78af1c6`](https://github.com/rnouteau/SportAI/actions/runs/43779179028) |
| 2026-11-15 | 0.8830 | PASS | [`e45f60e`](https://github.com/rnouteau/SportAI/actions/runs/43767294683) |
| 2026-11-15 | 0.8830 | PASS | [`3e6c5cf`](https://github.com/rnouteau/SportAI/actions/runs/43741985753) |

### Tennis player detection

```mermaid
xychart-beta
    title "Tennis player detection F1-Score"
    x-axis ["2026-11-17", "2026-11-18"]
    y-axis "F1" 0.95 --> 1.00
    line [1.0000, 1.0000]
```

| Date | F1 | Status | Commit |
| --- | --- | --- | --- |
| 2026-11-18 | 1.0000 | PASS | [`08d9b14`](https://github.com/rnouteau/SportAI/actions/runs/44279586666) |
| 2026-11-17 | 1.0000 | PASS | [`cd78467`](https://github.com/rnouteau/SportAI/actions/runs/44107544347) |

## Tennis ball tracking

### Context

| Key | Value |
| --- | --- |
| device | `cpu` |
| dataset_revision | `v1` |
| weights | `TENNIS_BALL_MODEL_04_11_2026.pt` |
| threshold | `0.5` |
| min_dist | `10` |

### Metrics vs baseline

| Video | Metric | Current | Baseline | Delta | Status |
| --- | --- | --- | --- | --- | --- |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Accuracy | 0.8667 | 0.8715 | -0.0048 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Precision | 0.9925 | 0.9926 | -0.0001 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Recall | 0.7873 | 0.7952 | -0.0079 | DIFF |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | F1-Score | 0.8780 | 0.8830 | -0.0050 | DIFF |
| TOTAL | Accuracy | 0.8667 | 0.8715 | -0.0048 | OK |
| TOTAL | Precision | 0.9925 | 0.9926 | -0.0001 | OK |
| TOTAL | Recall | 0.7873 | 0.7952 | -0.0079 | DIFF |
| TOTAL | F1-Score | 0.8780 | 0.8830 | -0.0050 | DIFF |

### Counts

| Video | Total | TP | FP | TN | FN |
| --- | --- | --- | --- | --- | --- |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | 825 | 396 | 3 | 319 | 107 |
| TOTAL | 825 | 396 | 3 | 319 | 107 |

## Tennis player detection

### Context

| Key | Value |
| --- | --- |
| device | `cpu` |
| dataset_revision | `v2` |
| weights | `TENNIS_PLAYER_MODEL_17_11_2026.pt` |
| iou_threshold | `0.5` |

### Metrics vs baseline

| Video | Metric | Current | Baseline | Delta | Status |
| --- | --- | --- | --- | --- | --- |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Accuracy | 1.0000 | 1.0000 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Precision | 1.0000 | 1.0000 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Recall | 1.0000 | 1.0000 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | F1-Score | 1.0000 | 1.0000 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | mAP50 | 1.0000 | 1.0000 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | mAP50-95 | 0.9265 | 0.9269 | -0.0004 | OK |
| TOTAL | Accuracy | 1.0000 | 1.0000 | 0.0000 | OK |
| TOTAL | Precision | 1.0000 | 1.0000 | 0.0000 | OK |
| TOTAL | Recall | 1.0000 | 1.0000 | 0.0000 | OK |
| TOTAL | F1-Score | 1.0000 | 1.0000 | 0.0000 | OK |
| TOTAL | mAP50 | 1.0000 | 1.0000 | 0.0000 | OK |
| TOTAL | mAP50-95 | 0.9265 | 0.9269 | -0.0004 | OK |

### Counts

| Video | Total | TP | FP | TN | FN |
| --- | --- | --- | --- | --- | --- |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | 1650 | 1650 | 0 | 0 | 0 |
| TOTAL | 1650 | 1650 | 0 | 0 | 0 |
