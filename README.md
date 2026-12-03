# sph30tok evaluation results

This repository documents closed-loop robot manipulation evaluations for **sph30tok**, a one-step Flow Matching policy. It contains aggregate evaluation results and protocol notes.

## GR-1 Cup to drawer on novel scenes

Each evaluated training seed contributes 150 episodes per condition.

| Method | Inference steps | No disturbance | Arm perturbation | Cup relocation |
| --- | --- | --- | --- | --- |
| sph30tok | 1 | 57.6% (259/450) | 53.1% (239/450) | 37.3% (168/450) |
| A2A | 6 | 16.4% (74/450) | 18.7% (28/150) |  |
| A2A-Noise | 6 | 41.6% (187/450) | 39.3% (59/150) | 29.0% (87/300) |

Rates are pooled across the available training seeds for each cell. Disturbance cells can cover different seed sets. See the detailed tables for the number of seeds in each cell.

## Results and protocol

- [Detailed result tables](RESULTS.md) cover normal conditions, disturbance tests, and the GR-1 novel-scene cohort.
- [Download aggregate results (CSV)](evaluation-results.csv) for the success counts, episode counts, and seed coverage.
- **Snapshot:** 2026-12-03 20:52 (UTC+8). The displayed values come from our own completed closed-loop runs, including baseline reproductions. Empty cells indicate unavailable results.
- Standard evaluation and disturbance controls are tabulated separately. Within each cell, only compatible runs are aggregated and each training seed contributes once.
