# Next-day direction calls

As of 2026-12-15. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 180 over 18 nights |
| Accuracy | **45.6%** (82/180) |
| One-sided p vs 50% | 0.898 |
| Night-level accuracy (majority call) | 38.9% |
| Momentum baseline | 53.3% |
| Always-up baseline | 40.0% |
| Brier score (0.25 = coin) | 0.253 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 180 | 45.6% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 18 | 38.9% |
| AMD | 18 | 55.6% |
| AMZN | 18 | 55.6% |
| GOOGL | 18 | 38.9% |
| META | 18 | 50.0% |
| MSFT | 18 | 27.8% |
| NVDA | 18 | 55.6% |
| QQQ | 18 | 44.4% |
| SPY | 18 | 27.8% |
| TSLA | 18 | 61.1% |
