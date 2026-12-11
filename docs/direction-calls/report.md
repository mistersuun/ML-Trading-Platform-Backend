# Next-day direction calls

As of 2026-12-11. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 160 over 16 nights |
| Accuracy | **47.5%** (76/160) |
| One-sided p vs 50% | 0.762 |
| Night-level accuracy (majority call) | 43.8% |
| Momentum baseline | 51.9% |
| Always-up baseline | 42.5% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 160 | 47.5% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 16 | 37.5% |
| AMD | 16 | 50.0% |
| AMZN | 16 | 50.0% |
| GOOGL | 16 | 43.8% |
| META | 16 | 50.0% |
| MSFT | 16 | 31.2% |
| NVDA | 16 | 62.5% |
| QQQ | 16 | 50.0% |
| SPY | 16 | 31.2% |
| TSLA | 16 | 68.8% |
