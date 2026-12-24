# Next-day direction calls

As of 2026-12-23. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 230 over 23 nights |
| Accuracy | **48.7%** (112/230) |
| One-sided p vs 50% | 0.678 |
| Night-level accuracy (majority call) | 47.8% |
| Momentum baseline | 54.3% |
| Always-up baseline | 47.4% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 230 | 48.7% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 23 | 43.5% |
| AMD | 23 | 52.2% |
| AMZN | 23 | 60.9% |
| GOOGL | 23 | 43.5% |
| META | 23 | 52.2% |
| MSFT | 23 | 39.1% |
| NVDA | 23 | 52.2% |
| QQQ | 23 | 47.8% |
| SPY | 23 | 39.1% |
| TSLA | 23 | 56.5% |
