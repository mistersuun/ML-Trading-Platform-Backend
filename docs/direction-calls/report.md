# Next-day direction calls

As of 2026-12-17. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 190 over 19 nights |
| Accuracy | **46.3%** (88/190) |
| One-sided p vs 50% | 0.862 |
| Night-level accuracy (majority call) | 42.1% |
| Momentum baseline | 52.1% |
| Always-up baseline | 41.6% |
| Brier score (0.25 = coin) | 0.253 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 190 | 46.3% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 19 | 36.8% |
| AMD | 19 | 52.6% |
| AMZN | 19 | 52.6% |
| GOOGL | 19 | 42.1% |
| META | 19 | 52.6% |
| MSFT | 19 | 31.6% |
| NVDA | 19 | 52.6% |
| QQQ | 19 | 47.4% |
| SPY | 19 | 31.6% |
| TSLA | 19 | 63.2% |
