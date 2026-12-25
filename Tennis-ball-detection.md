# Tennis ball detection

TrackNet ball position per frame, matched to the annotated ball.

Latest run: **cancelled** · 2026-12-25 10:10 UTC · NRT Nightly · commit [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/51756853181) — **🔴 worse**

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
    x-axis ["11-27", "11-28", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25"]
    y-axis "F1-Score" 0.868 --> 0.888
    line [0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780, 0.8780]
```

| Date | Commit | F1-Score | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-12-25 10:10 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51756853181) |
| 2026-12-24 09:54 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51544978703) |
| 2026-12-23 09:55 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51286163771) |
| 2026-12-22 10:03 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51011708577) |
| 2026-12-21 10:00 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50760591779) |
| 2026-12-20 09:11 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50597649254) |
| 2026-12-19 09:01 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50460206089) |
| 2026-12-18 09:20 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50251369860) |
| 2026-12-17 09:38 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50007038348) |
| 2026-12-16 14:44 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.8780 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/49805100042) |

[← Back to Home](Home)
