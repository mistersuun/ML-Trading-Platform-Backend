# Next-day direction calls

As of 2026-12-21. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 210 over 21 nights |
| Accuracy | **49.0%** (103/210) |
| One-sided p vs 50% | 0.635 |
| Night-level accuracy (majority call) | 47.6% |
| Momentum baseline | 55.7% |
| Always-up baseline | 46.2% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 210 | 49.0% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 21 | 42.9% |
| AMD | 21 | 52.4% |
| AMZN | 21 | 57.1% |
| GOOGL | 21 | 47.6% |
| META | 21 | 52.4% |
| MSFT | 21 | 38.1% |
| NVDA | 21 | 52.4% |
| QQQ | 21 | 47.6% |
| SPY | 21 | 38.1% |
| TSLA | 21 | 61.9% |
