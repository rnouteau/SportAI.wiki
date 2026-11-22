# Tennis player detection

Player boxes per frame, matched to the annotated boxes (IoU >= 0.5).

Latest run: **❌ failed** · 2026-11-22 17:19 UTC · Tests · commit [`f2340e1`](https://github.com/rnouteau/SportAI/commit/f2340e1bd3f39e6d80cbad2f43e991571c13fad2) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/45044775790) — **🟢 better**

## Results (TOTAL)

| Metric | Current | Baseline | Δ | Status |
| --- | --- | --- | --- | --- |
| Accuracy | 0.9846 | 0.7390 | +0.2456 | 🟢 better |
| Precision | 0.9922 | 0.8452 | +0.1470 | 🟢 better |
| Recall | 0.9922 | 0.8546 | +0.1376 | 🟢 better |
| **F1-Score** | 0.9922 | 0.8499 | +0.1423 | 🟢 better |
| mAP50 | 0.9929 | 0.8359 | +0.1570 | 🟢 better |
| mAP50-95 | 0.8843 | 0.7792 | +0.1051 | 🟢 better |

## Per video (3)

| Video | Accuracy | Precision | Recall | F1-Score | mAP50 | mAP50-95 | Total | TP | FP | TN | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A BLOCKBUSTER Final ｜ Jannik Sinner vs Alexander Zverev Full Match Replay ｜ Wimbledon 2026 [3x3eEWCZmWQ]_cut_2094_2720.mp4 | 0.9826 | 0.9912 | 0.9912 | 0.9912 | 0.9912 | 0.9214 | 1263 | 1241 | 11 | 0 | 11 |
| Alexander Zverev vs_cut_3_776.mp4 | 0.9776 | 0.9884 | 0.9884 | 0.9884 | 0.9884 | 0.8493 | 1521 | 1445 | 17 | 42 | 17 |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_3354_3847.mp4 | 0.9980 | 0.9990 | 0.9990 | 0.9990 | 0.9990 | 0.8823 | 987 | 985 | 1 | 0 | 1 |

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
    title "Tennis player detection — F1-Score"
    x-axis ["11-17", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-19", "11-20", "11-21", "11-21", "11-21", "11-21", "11-22", "11-22"]
    y-axis "F1-Score" 0.818 --> 1.000
    line [1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8485, 0.8485, 0.8485, 0.8485, 0.9922]
```

| Date | Commit | F1-Score | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-11-22 17:19 | [`f2340e1`](https://github.com/rnouteau/SportAI/commit/f2340e1bd3f39e6d80cbad2f43e991571c13fad2) | 0.9922 | failure | [run](https://github.com/rnouteau/SportAI/actions/runs/45044775790) |
| 2026-11-22 09:54 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8485 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/45007584101) |
| 2026-11-21 18:32 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8485 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44933824502) |
| 2026-11-21 18:17 | [`562f5dd`](https://github.com/rnouteau/SportAI/commit/562f5ddeb28272428866e1442895f4d6d6b28070) | 0.8485 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44931372487) |
| 2026-11-21 17:25 | [`e4ee400`](https://github.com/rnouteau/SportAI/commit/e4ee40094899cd4055b29d1d70043ca19819178c) | 0.8485 | failure | [run](https://github.com/rnouteau/SportAI/actions/runs/44921579285) |
| 2026-11-21 09:31 | [`92f75df`](https://github.com/rnouteau/SportAI/commit/92f75df1197b2272548e9159ab739919f0e4e0d4) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44888932887) |
| 2026-11-20 10:08 | [`92f75df`](https://github.com/rnouteau/SportAI/commit/92f75df1197b2272548e9159ab739919f0e4e0d4) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44713368722) |
| 2026-11-19 10:24 | [`92f75df`](https://github.com/rnouteau/SportAI/commit/92f75df1197b2272548e9159ab739919f0e4e0d4) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44501188178) |
| 2026-11-18 23:01 | [`0636504`](https://github.com/rnouteau/SportAI/commit/06365045c2fa01a92a345e2ad3d62077b99af388) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44414100467) |
| 2026-11-18 22:07 | [`30680e7`](https://github.com/rnouteau/SportAI/commit/30680e7b550caad8cc831a722cd12e4bf6491129) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44404135677) |

[← Back to Home](Home)
