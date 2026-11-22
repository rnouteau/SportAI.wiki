# Tennis player tracking

Player identities over time (MOT metrics): IDF1 = share of time each player keeps the right id; ID switches = times an id jumps to another person.

Latest run: **✅ passed** · 2026-11-22 09:54 UTC · NRT Nightly · commit [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/45007584101) — **✅ same as baseline**

## Results (TOTAL)

| Metric | Current | Baseline | Δ | Status |
| --- | --- | --- | --- | --- |
| **IDF1** | 0.8327 | 0.8335 | -0.0008 | ✅ same as baseline |
| ID switches (lower is better) | 1 | 1 | 0 | ✅ same as baseline |
| MOTA | 0.6949 | 0.6978 | -0.0029 | ✅ same as baseline |
| Precision | 0.8431 | 0.8452 | -0.0021 | ✅ same as baseline |
| Recall | 0.8541 | 0.8546 | -0.0005 | ✅ same as baseline |

## Per video (3)

| Video | IDF1 | ID switches | MOTA | Precision | Recall | FP | FN | GT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A BLOCKBUSTER Final ｜ Jannik Sinner vs Alexander Zverev Full Match Replay ｜ Wimbledon 2026 [3x3eEWCZmWQ]_cut_2094_2720.mp4 | 0.9225 | 0 | 0.8450 | 0.9225 | 0.9225 | 97 | 97 | 1252 |
| Alexander Zverev vs_cut_3_776.mp4 | 0.8688 | 0 | 0.7332 | 0.8550 | 0.8830 | 219 | 171 | 1462 |
| Fonseca vs Djokovic ｜ Full match ｜ Roland-Garros Round 3 2026 [n2zjuuvgkGY]_cut_3354_3847.mp4 | 0.6643 | 1 | 0.4473 | 0.7241 | 0.7241 | 272 | 272 | 986 |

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
    x-axis ["11-21", "11-22"]
    y-axis "IDF1" 0.823 --> 0.843
    line [0.8327, 0.8327]
```

| Date | Commit | IDF1 | Job | Link |
| --- | --- | --- | --- | --- |
| 2026-11-22 09:54 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8327 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/45007584101) |
| 2026-11-21 18:32 | [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) | 0.8327 | success | [run](https://github.com/rnouteau/SportAI/actions/runs/44933824502) |

[← Back to Home](Home)
