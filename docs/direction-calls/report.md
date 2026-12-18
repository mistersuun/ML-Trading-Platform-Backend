# Next-day direction calls

As of 2026-12-18. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 200 over 20 nights |
| Accuracy | **47.0%** (94/200) |
| One-sided p vs 50% | 0.821 |
| Night-level accuracy (majority call) | 45.0% |
| Momentum baseline | 54.5% |
| Always-up baseline | 44.5% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 200 | 47.0% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 20 | 40.0% |
| AMD | 20 | 50.0% |
| AMZN | 20 | 55.0% |
| GOOGL | 20 | 45.0% |
| META | 20 | 50.0% |
| MSFT | 20 | 35.0% |
| NVDA | 20 | 50.0% |
| QQQ | 20 | 45.0% |
| SPY | 20 | 35.0% |
| TSLA | 20 | 65.0% |
