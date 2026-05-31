# Aggregated Baselines for ICONIP 2026

All numbers are Timika MAE (lower is better). Held-out country = test set.

| Method | Romania | Moldova | Kazakhstan |
|---|---:|---:|---:|
| TXV-only (no cavity) | 37.15 | 37.47 | 31.08 |
| CheXzero-only (cavity x40) | 32.00 | 35.03 | 27.22 |
| TXV+CheXzero | 24.02 | 26.37 | 27.76 |
| GroupDRO (TXV) | 23.54 | 27.58 | 25.30 |
| Importance-Weighted (TXV) | 22.82 | 28.18 | 25.25 |
| Ours: A1 (Single-Head ALP) | 26.74 | 32.86 | 27.69 |
| Ours: A2 (Dual-Head) | 20.11 | 30.68 | 21.35 |
| Ours: A3 (Dual-Task) | 19.96 | 28.18 | 19.46 |
| Ours: Agentic Fusion+SpatCav | 19.12 | 21.59 | 16.74 |
