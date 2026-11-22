# SportAI — model test results

Latest run: **❌ failed** · 2026-11-22 17:19 UTC · Tests · commit [`f2340e1`](https://github.com/rnouteau/SportAI/commit/f2340e1bd3f39e6d80cbad2f43e991571c13fad2) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/45044775790)

| Suite | Key metric | Current | Baseline | Δ | Status | Trend |
| --- | --- | --- | --- | --- | --- | --- |
| [Tennis ball detection](Tennis-ball-detection) | F1-Score | 0.8780 | 0.8830 | -0.0050 | 🔴 worse | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis player detection](Tennis-player-detection) | F1-Score | 0.9922 | 0.8499 | +0.1423 | 🟢 better | █████▁▁▁▁█ |
| [Tennis player tracking](Tennis-player-tracking) | IDF1 | 0.9922 | 0.8335 | +0.1587 | 🟢 better | ▁▁█ |
| [Tennis court detection](Tennis-court-detection) | F1-Score | 0.9815 | 0.9815 | 0 | ✅ same as baseline | ▄▄▄▄▄▄▄▄▄▄ |

**Status** compares every metric of every video with the committed baseline (tolerance ±0.005). *Better* or *worse* means the baseline should be reviewed, then regenerated with `--update-baseline`. **Trend**: key metric over the last 10 runs.

Updated automatically by the NRT runs on `main` (CI and nightly). Pull request runs do not update the wiki.
