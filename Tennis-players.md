# Tennis players

The two players, from one MOT annotation: boxes (Precision, Recall, Mean IoU), identities over time (IDF1 = share of the time each player keeps one id, ID switches) and roles (Role accuracy = P1 really is the near player).

Latest run: **cancelled** · 2026-12-25 10:10 UTC · NRT Nightly · commit [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/51756853181) — **✅ same as baseline**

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
    x-axis ["11-27", "11-28", "11-28", "11-29", "11-30", "12-01", "12-02", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-15", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25"]
    y-axis "IDF1" 0.982 --> 1.000
    line [0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922, 0.9922]
```

| Date | Commit | IDF1 | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-12-25 10:10 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51756853181) |
| 2026-12-24 09:54 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51544978703) |
| 2026-12-23 09:55 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51286163771) |
| 2026-12-22 10:03 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/51011708577) |
| 2026-12-21 10:00 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50760591779) |
| 2026-12-20 09:11 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50597649254) |
| 2026-12-19 09:01 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50460206089) |
| 2026-12-18 09:20 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50251369860) |
| 2026-12-17 09:38 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/50007038348) |
| 2026-12-16 14:44 | [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) | 0.9922 | cancelled | [run](https://github.com/rnouteau/SportAI/actions/runs/49805100042) |

[← Back to Home](Home)
