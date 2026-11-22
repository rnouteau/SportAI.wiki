# SportAI — model test results

Latest run: **✅ passed** · 2026-11-22 09:54 UTC · NRT Nightly · commit [`d059aa3`](https://github.com/rnouteau/SportAI/commit/d059aa34bfb396f7221d4521128efb479b39c628) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/45007584101)

| Suite | Key metric | Current | Baseline | Δ | Status | Trend |
| --- | --- | --- | --- | --- | --- | --- |
| [Tennis ball detection](Tennis-ball-detection) | F1-Score | 0.8780 | 0.8830 | -0.0050 | 🔴 worse | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis player detection](Tennis-player-detection) | F1-Score | 0.8485 | 0.8499 | -0.0014 | ✅ same as baseline | ██████▁▁▁▁ |
| [Tennis player tracking](Tennis-player-tracking) | IDF1 | 0.8327 | 0.8335 | -0.0008 | ✅ same as baseline | ▄▄ |
| [Tennis court detection](Tennis-court-detection) | F1-Score | 0.9815 | 0.9815 | 0 | ✅ same as baseline | ▄▄▄▄▄▄▄▄▄▄ |

**Status** compares every metric of every video with the committed baseline (tolerance ±0.005). *Better* or *worse* means the baseline should be reviewed, then regenerated with `--update-baseline`. **Trend**: key metric over the last 10 runs.

Updated automatically by the NRT runs on `main` (CI and nightly). Pull request runs do not update the wiki.
