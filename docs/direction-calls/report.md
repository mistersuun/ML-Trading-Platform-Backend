# Next-day direction calls

As of 2026-12-28. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 250 over 25 nights |
| Accuracy | **48.8%** (122/250) |
| One-sided p vs 50% | 0.671 |
| Night-level accuracy (majority call) | 48.0% |
| Momentum baseline | 53.2% |
| Always-up baseline | 47.6% |
| Brier score (0.25 = coin) | 0.251 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 250 | 48.8% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 25 | 44.0% |
| AMD | 25 | 48.0% |
| AMZN | 25 | 60.0% |
| GOOGL | 25 | 44.0% |
| META | 25 | 52.0% |
| MSFT | 25 | 40.0% |
| NVDA | 25 | 52.0% |
| QQQ | 25 | 48.0% |
| SPY | 25 | 40.0% |
| TSLA | 25 | 60.0% |
