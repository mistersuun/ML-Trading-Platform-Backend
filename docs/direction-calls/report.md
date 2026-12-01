# Next-day direction calls

As of 2026-12-01. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 100 over 10 nights |
| Accuracy | **51.0%** (51/100) |
| One-sided p vs 50% | 0.460 |
| Night-level accuracy (majority call) | 60.0% |
| Momentum baseline | 56.0% |
| Always-up baseline | 49.0% |
| Brier score (0.25 = coin) | 0.248 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 100 | 51.0% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 10 | 40.0% |
| AMD | 10 | 60.0% |
| AMZN | 10 | 50.0% |
| GOOGL | 10 | 60.0% |
| META | 10 | 50.0% |
| MSFT | 10 | 30.0% |
| NVDA | 10 | 60.0% |
| QQQ | 10 | 60.0% |
| SPY | 10 | 30.0% |
| TSLA | 10 | 70.0% |
