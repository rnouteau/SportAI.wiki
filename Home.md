# SportAI — model test results

Latest run: **cancelled** · 2026-11-29 11:26 UTC · NRT Nightly · commit [`2502fbe`](https://github.com/rnouteau/SportAI/commit/2502fbe1889b844c277a60d83b519915dc238012) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/46249798086)

| Suite | Key metric | Current | Baseline | Δ | Status | Trend |
| --- | --- | --- | --- | --- | --- | --- |
| [Tennis ball detection](Tennis-ball-detection) | F1-Score | 0.8780 | 0.8830 | -0.0050 | 🔴 worse | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis players](Tennis-players) | IDF1 | 0.9922 | 0.9930 | -0.0008 | ✅ same as baseline | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis court detection](Tennis-court-detection) | F1-Score | 0.9815 | 0.9815 | 0 | ✅ same as baseline | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis events](Tennis-events) | F1-Score | — | — | — | ⚪ not run | — |

**Status** compares every metric of every video with the committed baseline (tolerance ±0.005). *Better* or *worse* means the baseline should be reviewed, then regenerated with `--update-baseline`. **Trend**: key metric over the last 10 runs.

Updated automatically by the NRT runs on `main` (CI and nightly). Pull request runs do not update the wiki.
