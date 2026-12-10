# Next-day direction calls

As of 2026-12-10. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 150 over 15 nights |
| Accuracy | **47.3%** (71/150) |
| One-sided p vs 50% | 0.769 |
| Night-level accuracy (majority call) | 46.7% |
| Momentum baseline | 53.3% |
| Always-up baseline | 40.7% |
| Brier score (0.25 = coin) | 0.253 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 150 | 47.3% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 15 | 33.3% |
| AMD | 15 | 53.3% |
| AMZN | 15 | 46.7% |
| GOOGL | 15 | 40.0% |
| META | 15 | 46.7% |
| MSFT | 15 | 33.3% |
| NVDA | 15 | 60.0% |
| QQQ | 15 | 53.3% |
| SPY | 15 | 33.3% |
| TSLA | 15 | 73.3% |
