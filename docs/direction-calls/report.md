# Next-day direction calls

As of 2026-12-14. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 170 over 17 nights |
| Accuracy | **47.1%** (80/170) |
| One-sided p vs 50% | 0.801 |
| Night-level accuracy (majority call) | 41.2% |
| Momentum baseline | 51.8% |
| Always-up baseline | 41.2% |
| Brier score (0.25 = coin) | 0.253 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 170 | 47.1% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 17 | 41.2% |
| AMD | 17 | 52.9% |
| AMZN | 17 | 52.9% |
| GOOGL | 17 | 41.2% |
| META | 17 | 52.9% |
| MSFT | 17 | 29.4% |
| NVDA | 17 | 58.8% |
| QQQ | 17 | 47.1% |
| SPY | 17 | 29.4% |
| TSLA | 17 | 64.7% |
