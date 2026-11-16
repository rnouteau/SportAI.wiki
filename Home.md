# SportAI — Model test results

Auto-updated from NRT runs on `main` (CI + nightly). Pull request NRT runs do **not** update this page.

## Latest run

| Field | Value |
| --- | --- |
| Status | PASS |
| Generated | 2026-11-16 09:30:38 UTC |
| Workflow | NRT Nightly |
| Commit | `bfa41b3` |
| Actions run | [open](https://github.com/rnouteau/SportAI/actions/runs/43836744432) |
| Tolerance | 0.0050 |

## F1 over time

TOTAL `F1-Score` for each NRT publish on `main` (kept in wiki `nrt-history.json`).

```mermaid
xychart-beta
    title "tennis_ball_tracking F1-Score"
    x-axis ["2026-11-15", "2026-11-15", "2026-11-16", "2026-11-16", "2026-11-16"]
    y-axis "F1" 0.83 --> 0.93
    line [0.8830, 0.8830, 0.8830, 0.8830, 0.8830]
```

| Date | F1 | Status | Commit |
| --- | --- | --- | --- |
| 2026-11-16 | 0.8830 | PASS | [`bfa41b3`](https://github.com/rnouteau/SportAI/actions/runs/43836744432) |
| 2026-11-16 | 0.8830 | PASS | [`171c5ca`](https://github.com/rnouteau/SportAI/actions/runs/43787629937) |
| 2026-11-16 | 0.8830 | PASS | [`78af1c6`](https://github.com/rnouteau/SportAI/actions/runs/43779179028) |
| 2026-11-15 | 0.8830 | PASS | [`e45f60e`](https://github.com/rnouteau/SportAI/actions/runs/43767294683) |
| 2026-11-15 | 0.8830 | PASS | [`3e6c5cf`](https://github.com/rnouteau/SportAI/actions/runs/43741985753) |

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
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Accuracy | 0.8715 | 0.8715 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Precision | 0.9926 | 0.9926 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | Recall | 0.7952 | 0.7952 | 0.0000 | OK |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | F1-Score | 0.8830 | 0.8830 | 0.0000 | OK |
| TOTAL | Accuracy | 0.8715 | 0.8715 | 0.0000 | OK |
| TOTAL | Precision | 0.9926 | 0.9926 | 0.0000 | OK |
| TOTAL | Recall | 0.7952 | 0.7952 | 0.0000 | OK |
| TOTAL | F1-Score | 0.8830 | 0.8830 | 0.0000 | OK |

### Counts

| Video | Total | TP | FP | TN | FN |
| --- | --- | --- | --- | --- | --- |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | 825 | 400 | 3 | 319 | 103 |
| TOTAL | 825 | 400 | 3 | 319 | 103 |
