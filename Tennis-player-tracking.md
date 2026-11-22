# Tennis player tracking

Player identities over time (MOT metrics): IDF1 = share of time each player keeps the right id; ID switches = times an id jumps to another person.

Latest run: **❌ failed** · 2026-11-22 17:19 UTC · Tests · commit [`f2340e1`](https://github.com/rnouteau/SportAI/commit/f2340e1bd3f39e6d80cbad2f43e991571c13fad2) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/45044775790) — **🟢 better**

## Results (TOTAL)

| Metric | Current | Baseline | Δ | Status |
| --- | --- | --- | --- | --- |
| **IDF1** | 0.9922 | 0.8335 | +0.1587 | 🟢 better |
| ID switches (lower is better) | 0 | 1 | -1 | 🟢 better |
| MOTA | 0.9843 | 0.6978 | +0.2865 | 🟢 better |
| Precision | 0.9922 | 0.8452 | +0.1470 | 🟢 better |
| Recall | 0.9922 | 0.8546 | +0.1376 | 🟢 better |

## Per video (3)

| Video | IDF1 | ID switches | MOTA | Precision | Recall | FP | FN | GT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A BLOCKBUSTER Final ｜ Jannik Sinner vs Alexander Zverev Full Match Replay ｜ Wimbledon 2026 [3x3eEWCZmWQ]_cut_2094_2720.mp4 | 0.9912 | 0 | 0.9824 | 0.9912 | 0.9912 | 11 | 11 | 1252 |
| Alexander Zverev vs_cut_3_776.mp4 | 0.9884 | 0 | 0.9767 | 0.9884 | 0.9884 | 17 | 17 | 1462 |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_3354_3847.mp4 | 0.9990 | 0 | 0.9980 | 0.9990 | 0.9990 | 1 | 1 | 986 |

## Context

| Setting | Value |
| --- | --- |
| device | `cpu` |
| dataset revision | `v4` |
| weights | `yolo11s.pt` |
| iou threshold | `0.5` |

## History

```mermaid
xychart-beta
    title "Tennis player tracking — IDF1"
    x-axis ["11-21", "11-22", "11-22"]
    y-axis "IDF1" 0.801 --> 1.000
    line [0.8327, 0.8327, 0.9922]
```

| Date | Commit | IDF1 | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-11-22 17:19 | [`f2340e1`](https://github.com/rnouteau/SportAI/commit/f2340e1bd3f39e6d80cbad2f43e991571c13fad2) | 0.9922 | failure | [run](https://github.com/rnouteau/SportAI/actions/runs/45044775790) |
| 2026-11-22 09:54 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8327 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/45007584101) |
| 2026-11-21 18:32 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8327 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44933824502) |

[← Back to Home](Home)
