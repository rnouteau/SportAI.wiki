# Tennis players

The two players, from one MOT annotation: boxes (Precision, Recall, Mean IoU), identities over time (IDF1 = share of the time each player keeps one id, ID switches) and roles (Role accuracy = P1 really is the near player).

Latest run: **cancelled** · 2026-12-18 09:20 UTC · NRT Nightly · commit [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/50251369860) — **✅ same as baseline**

## Results (TOTAL)

| Metric | Current | Baseline | Δ | Status |
| --- | --- | --- | --- | --- |
| Precision | 0.9922 | 0.9930 | -0.0008 | ✅ same as baseline |
| Recall | 0.9922 | 0.9930 | -0.0008 | ✅ same as baseline |
| F1-Score | 0.9922 | 0.9930 | -0.0008 | ✅ same as baseline |
| Mean IoU | 0.9311 | 0.9342 | -0.0031 | ✅ same as baseline |
| **IDF1** | 0.9922 | 0.9930 | -0.0008 | ✅ same as baseline |
| ID switches (lower is better) | 0 | 0 | 0 | ✅ same as baseline |
| MOTA | 0.9843 | 0.9859 | -0.0016 | ✅ same as baseline |
| Role accuracy | 1.0000 | 1.0000 | 0 | ✅ same as baseline |

## Per video (3)

| Video | Precision | Recall | F1-Score | Mean IoU | IDF1 | ID switches | MOTA | Role accuracy | GT | TP | FP | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A BLOCKBUSTER Final ｜ Jannik Sinner vs Alexander Zverev Full Match Replay ｜ Wimbledon 2026 [3x3eEWCZmWQ]_cut_2094_2720.mp4 | 0.9912 | 0.9912 | 0.9912 | 0.9564 | 0.9912 | 0 | 0.9824 | 1.0000 | 1252 | 1241 | 11 | 11 |
| Alexander Zverev vs_cut_3_776.mp4 | 0.9884 | 0.9884 | 0.9884 | 0.9195 | 0.9884 | 0 | 0.9767 | 1.0000 | 1462 | 1445 | 17 | 17 |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_3354_3847.mp4 | 0.9990 | 0.9990 | 0.9990 | 0.9161 | 0.9990 | 0 | 0.9980 | 1.0000 | 986 | 985 | 1 | 1 |

## Context

| Setting | Value |
| --- | --- |
| device | `cpu` |
| dataset revision | `v4` |
| TennisPlayerModel.weights | `yolo11s.pt` |
| TennisCourtModel.weights | `TENNIS_COURT_MODEL_18_11_2026.pt` |
| stats | `TennisLegsCourtStat, TennisPlayerSideStat, TennisPlayerSelectorStat` |
| evaluation.iou threshold | `0.5` |

## History

```mermaid
xychart-beta
    title "Tennis players — IDF1"
    x-axis ["11-22", "11-22", "11-23", "11-23", "11-24", "11-25", "11-26", "11-27", "11-28", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18"]
    y-axis "IDF1" 0.801 --> 1.000
    line [0.8327, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922]
```

| Date | Commit | IDF1 | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-12-18 09:20 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50251369860) |
| 2026-12-17 09:38 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50007038348) |
| 2026-12-16 14:44 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/49805100042) |
| 2026-12-15 22:48 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/49649782575) |
| 2026-12-14 18:27 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/49341502051) |
| 2026-12-13 17:09 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/49129045587) |
| 2026-12-12 18:07 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48998621403) |
| 2026-12-11 19:14 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48839487921) |
| 2026-12-10 17:58 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48593171769) |
| 2026-12-09 15:53 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/48323151152) |

[← Back to Home](Home)
