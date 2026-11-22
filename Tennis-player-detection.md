# Tennis player detection

Player boxes per frame, matched to the annotated boxes (IoU >= 0.5).

Latest run: **✅ passed** · 2026-11-22 09:54 UTC · NRT Nightly · commit [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/45007584101) — **✅ same as baseline**

## Results (TOTAL)

| Metric | Current | Baseline | Δ | Status |
| --- | --- | --- | --- | --- |
| Accuracy | 0.7370 | 0.7390 | -0.0020 | ✅ same as baseline |
| Precision | 0.8431 | 0.8452 | -0.0021 | ✅ same as baseline |
| Recall | 0.8541 | 0.8546 | -0.0005 | ✅ same as baseline |
| **F1-Score** | 0.8485 | 0.8499 | -0.0014 | ✅ same as baseline |
| mAP50 | 0.8339 | 0.8359 | -0.0020 | ✅ same as baseline |
| mAP50-95 | 0.7769 | 0.7792 | -0.0023 | ✅ same as baseline |

## Per video (3)

| Video | Accuracy | Precision | Recall | F1-Score | mAP50 | mAP50-95 | Total | TP | FP | TN | FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A BLOCKBUSTER Final ｜ Jannik Sinner vs Alexander Zverev Full Match Replay ｜ Wimbledon 2026 [3x3eEWCZmWQ]_cut_2094_2720.mp4 | 0.8562 | 0.9225 | 0.9225 | 0.9225 | 0.9225 | 0.8846 | 1349 | 1155 | 97 | 0 | 97 |
| Alexander Zverev vs_cut_3_776.mp4 | 0.7681 | 0.8550 | 0.8830 | 0.8688 | 0.8550 | 0.7888 | 1682 | 1291 | 219 | 1 | 171 |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_3354_3847.mp4 | 0.5676 | 0.7241 | 0.7241 | 0.7241 | 0.7241 | 0.6573 | 1258 | 714 | 272 | 0 | 272 |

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
    x-axis ["11-17", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-18", "11-19", "11-20", "11-21", "11-21", "11-21", "11-21", "11-22"]
    y-axis "F1-Score" 0.818 --> 1.000
    line [1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8485, 0.8485, 0.8485, 0.8485]
```

| Date | Commit | F1-Score | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-11-22 09:54 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8485 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/45007584101) |
| 2026-11-21 18:32 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8485 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44933824502) |
| 2026-11-21 18:17 | [`562f5dd`](https://github.com/rnouteau/SportAI/commit/562f5ddeb28272428866e1442895f4d6d6b28070) | 0.8485 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44931372487) |
| 2026-11-21 17:25 | [`e4ee400`](https://github.com/rnouteau/SportAI/commit/e4ee40094899cd4055b29d1d70043ca19819178c) | 0.8485 | failure | [run](https://github.com/rnouteau/SportAI/actions/runs/44921579285) |
| 2026-11-21 09:31 | [`92f75df`](https://github.com/rnouteau/SportAI/commit/92f75df1197b2272548e9159ab739919f0e4e0d4) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44888932887) |
| 2026-11-20 10:08 | [`92f75df`](https://github.com/rnouteau/SportAI/commit/92f75df1197b2272548e9159ab739919f0e4e0d4) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44713368722) |
| 2026-11-19 10:24 | [`92f75df`](https://github.com/rnouteau/SportAI/commit/92f75df1197b2272548e9159ab739919f0e4e0d4) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44501188178) |
| 2026-11-18 23:01 | [`0636504`](https://github.com/rnouteau/SportAI/commit/06365045c2fa01a92a345e2ad3d62077b99af388) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44414100467) |
| 2026-11-18 22:07 | [`30680e7`](https://github.com/rnouteau/SportAI/commit/30680e7b550caad8cc831a722cd12e4bf6491129) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44404135677) |
| 2026-11-18 21:37 | [`b9399c7`](https://github.com/rnouteau/SportAI/commit/b9399c77feeb92ddb8d0479ff60ee79c835e2849) | 1.0000 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44398141063) |

[← Back to Home](Home)
