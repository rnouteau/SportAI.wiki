# SportAI — model test results

Latest run: **cancelled** · 2026-12-20 09:11 UTC · NRT Nightly · commit [`b69510b`](https://github.com/rnouteau/SportAI/commit/b69510b8e6bd6844c3d8dd43829ec9bd0e979818) · [Actions run](https://github.com/rnouteau/SportAI/actions/runs/50597649254)

| Suite | Key metric | Current | Baseline | Δ | Status | Trend |
| --- | --- | --- | --- | --- | --- | --- |
| [Tennis ball detection](Tennis-ball-detection) | F1-Score | 0.8780 | 0.8830 | -0.0050 | 🔴 worse | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis players](Tennis-players) | IDF1 | 0.9922 | 0.9930 | -0.0008 | ✅ same as baseline | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis court detection](Tennis-court-detection) | F1-Score | 0.9815 | 0.9815 | 0 | ✅ same as baseline | ▄▄▄▄▄▄▄▄▄▄ |
| [Tennis events](Tennis-events) | F1-Score | — | — | — | ⚪ not run | — |

**Status** compares every metric of every video with the committed baseline (tolerance ±0.005). *Better* or *worse* means the baseline should be reviewed, then regenerated with `--update-baseline`. **Trend**: key metric over the last 10 runs.

Updated automatically by the NRT runs on `main` (CI and nightly). Pull request runs do not update the wiki.
