# Next-day direction calls

As of 2026-12-22. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 220 over 22 nights |
| Accuracy | **48.2%** (106/220) |
| One-sided p vs 50% | 0.728 |
| Night-level accuracy (majority call) | 45.5% |
| Momentum baseline | 55.0% |
| Always-up baseline | 45.9% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 220 | 48.2% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 22 | 40.9% |
| AMD | 22 | 54.5% |
| AMZN | 22 | 59.1% |
| GOOGL | 22 | 45.5% |
| META | 22 | 54.5% |
| MSFT | 22 | 36.4% |
| NVDA | 22 | 50.0% |
| QQQ | 22 | 45.5% |
| SPY | 22 | 36.4% |
| TSLA | 22 | 59.1% |
