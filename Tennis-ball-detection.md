# Tennis ball detection

TrackNet ball position per frame, matched to the annotated ball.

Latest run: **cancelled** · 2026-12-10 17:58 UTC · NRT Nightly · commit [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/48593171769) — **🔴 worse**

## Results (TOTAL)

| Metric | Current | Baseline | Δ | Status |
| --- | --- | --- | --- | --- |
| Accuracy | 0.8667 | 0.8715 | -0.0048 | ✅ same as baseline |
| Precision | 0.9925 | 0.9926 | -0.0001 | ✅ same as baseline |
| Recall | 0.7873 | 0.7952 | -0.0079 | 🔴 worse |
| **F1-Score** | 0.8780 | 0.8830 | -0.0050 | 🔴 worse |

## Per video (1)

| Video | Accuracy | Precision | Recall | F1-Score | Total | TP | FP1 | FP2 | FP | TN | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_0_825.mp4 | 0.8667 | 0.9925 | 0.7873 | 0.8780 | 825 | 396 | 1 | 2 | 3 | 319 | 107 |

## Context

| Setting | Value |
| --- | --- |
| device | `cpu` |
| dataset revision | `v1` |
| TennisBallModel.weights | `TENNIS_BALL_MODEL_04_11_2026.pt` |
| TennisBallModel.threshold | `0.5` |
| evaluation.min dist | `10` |

## History

```mermaid
xychart-beta
    title "Tennis ball detection — F1-Score"
    x-axis ["11-18", "11-18", "11-19", "11-20", "11-21", "11-21", "11-21", "11-21", "11-22", "11-22", "11-23", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10"]
    y-axis "F1-Score" 0.868 --> 0.888
    line [0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780]
```

| Date | Commit | F1-Score | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-12-10 17:58 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48593171769) |
| 2026-12-09 15:53 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48323151152) |
| 2026-12-08 14:23 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48064296860) |
| 2026-12-07 12:34 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/47806355608) |
| 2026-12-06 11:28 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/47635903483) |
| 2026-12-05 11:48 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/47508676864) |
| 2026-12-04 04:24 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/47255145412) |
| 2026-12-03 01:28 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/46999228175) |
| 2026-12-02 18:02 | [`58f3b9f`](https://github.com/rnouteau/SportAI/commit/58f3b9f54f8012693efd4894ecdaac1f9bb22c02) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/46925759151) |
| 2026-12-01 20:17 | [`70f04ca`](https://github.com/rnouteau/SportAI/commit/70f04caabdce871835af7a2f846d42c7621d1fb5) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/46718833494) |

[← Back to Home](Home)
