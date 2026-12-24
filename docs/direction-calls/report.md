# Next-day direction calls

As of 2026-12-24. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 240 over 24 nights |
| Accuracy | **50.4%** (121/240) |
| One-sided p vs 50% | 0.474 |
| Night-level accuracy (majority call) | 50.0% |
| Momentum baseline | 54.6% |
| Always-up baseline | 48.8% |
| Brier score (0.25 = coin) | 0.251 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 240 | 50.4% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 24 | 45.8% |
| AMD | 24 | 50.0% |
| AMZN | 24 | 62.5% |
| GOOGL | 24 | 45.8% |
| META | 24 | 54.2% |
| MSFT | 24 | 41.7% |
| NVDA | 24 | 54.2% |
| QQQ | 24 | 50.0% |
| SPY | 24 | 41.7% |
| TSLA | 24 | 58.3% |
