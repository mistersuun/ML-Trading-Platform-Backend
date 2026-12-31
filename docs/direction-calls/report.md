# Next-day direction calls

As of 2026-12-31. Rules frozen in `PREREG.md`. Paper only. **This is a pre-registered look.**

| Measure | Value |
|---|---:|
| Scored calls | 280 over 28 nights |
| Accuracy | **47.9%** (134/280) |
| One-sided p vs 50% | 0.781 |
| Night-level accuracy (majority call) | 42.9% |
| Momentum baseline | 56.4% |
| Always-up baseline | 43.6% |
| Brier score (0.25 = coin) | 0.252 |

Pass rule: at least 100 calls and 30 nights, accuracy at least 60%, p < 0.01, above both baselines, and night-level accuracy above 50%. **Status at this look: FAIL.**

## By confidence

| Confidence | Calls | Accuracy |
|---|---:|---:|
| 0.50-0.59 | 280 | 47.9% |
| 0.60-0.69 | 0 | n/a |
| 0.70+ | 0 | n/a |

## By name

| Name | Calls | Accuracy |
|---|---:|---:|
| AAPL | 28 | 42.9% |
| AMD | 28 | 53.6% |
| AMZN | 28 | 60.7% |
| GOOGL | 28 | 39.3% |
| META | 28 | 53.6% |
| MSFT | 28 | 39.3% |
| NVDA | 28 | 50.0% |
| QQQ | 28 | 42.9% |
| SPY | 28 | 35.7% |
| TSLA | 28 | 60.7% |
