# Next-day direction calls

As of 2026-12-29. Rules frozen in `PREREG.md`. Paper only. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

| Measure | Value |
|---|---:|
| Scored calls | 260 over 26 nights |
| Accuracy | **48.1%** (125/260) |
| One-sided p vs 50% | 0.752 |
| Night-level accuracy (majority call) | 46.2% |
| Momentum baseline | 54.2% |
| Always-up baseline | 45.8% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. 

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 260 | 48.1% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 26 | 42.3% |
| AMD | 26 | 50.0% |
| AMZN | 26 | 57.7% |
| GOOGL | 26 | 42.3% |
| META | 26 | 53.8% |
| MSFT | 26 | 38.5% |
| NVDA | 26 | 50.0% |
| QQQ | 26 | 46.2% |
| SPY | 26 | 38.5% |
| TSLA | 26 | 61.5% |
