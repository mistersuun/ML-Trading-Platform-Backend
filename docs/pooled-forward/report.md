# Pooled shadow, forward scoring

As of 2026-12-15. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 445 over 27 sessions. De-duplicated trades: 279: 246 completed, 33 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.49% | n/a | 5 |
| Excess vs the symbol's all-days control | -0.49% | n/a | 5 |
| Same, without the best 2 entry weeks | -1.17% | | |

Size: 246 completed trades (needs 60) and 5 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -0.75% |
| trend_momentum_combo | 22 | +0.93% | +2.27% |
| stochastic_cross | 20 | -0.32% | +1.43% |
| bollinger_bounce | 19 | +0.58% | +2.25% |
| rsi_divergence | 17 | -0.56% | +0.56% |
| macd_crossover | 16 | -3.14% | -2.63% |
| ichimoku_cloud | 16 | -2.25% | -2.19% |
| atr_breakout | 16 | -2.72% | -1.50% |
| mean_rev_composite | 15 | -2.11% | +0.39% |
| sma_200_trend | 12 | -2.32% | -1.84% |
| rsi_reversal | 12 | -4.46% | -1.69% |
| rsi2_pullback | 11 | +0.56% | +1.09% |
| inside_bar_breakout | 10 | -0.66% | -0.77% |
| triple_ema | 9 | -1.93% | -1.71% |
| donchian_breakout | 7 | -4.46% | -3.07% |
| ema_crossover | 7 | -2.83% | -2.13% |
| confluence | 3 | -3.42% | +0.02% |
| high52_breakout | 3 | -0.72% | +0.33% |
| adx_trend | 2 | -0.01% | +0.97% |
| volume_breakout | 2 | -0.47% | +2.34% |
| bollinger_squeeze | 1 | +4.05% | +2.74% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| inside_bar_breakout | QQQ | 2026-12-04 | 2026-12-15 | -5.18% | +1.02% |
| macd_crossover | AMD | 2026-12-04 | 2026-12-15 | -10.53% | -4.33% |
| macd_crossover | GS | 2026-12-04 | 2026-12-15 | -7.67% | -1.46% |
| rsi2_pullback | MSFT | 2026-12-04 | 2026-12-15 | -7.86% | -1.65% |
| rsi_divergence | BAC | 2026-12-04 | 2026-12-15 | -6.55% | -0.35% |
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-15 | -7.32% | -2.66% |
| donchian_breakout | META | 2026-12-09 | 2026-12-15 | -0.55% | +4.11% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-15 | -3.39% | +1.27% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-15 | -3.39% | +1.27% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-15 | -6.64% | -1.98% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-15 | -4.99% | -0.33% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-15 | -6.64% | -1.98% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-15 | -9.29% | -4.64% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-15 | +4.82% | +8.91% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-15 | -8.81% | -4.72% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-15 | -5.89% | -1.80% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-15 | -4.92% | -2.89% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-15 | -1.81% | +0.22% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-15 | -4.88% | -2.85% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-15 | -2.88% | -0.20% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-15 | -4.28% | -1.59% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-15 | -2.35% | +0.34% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-15 | -2.88% | -0.20% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-15 | -3.56% | -0.88% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-15 | -2.64% | +0.05% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-15 | +2.51% | +5.19% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-15 | -0.45% | +2.23% |
| triple_ema | META | 2026-12-14 | 2026-12-15 | -4.28% | -1.59% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-15 | -1.88% | -0.09% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-15 | -1.43% | +0.36% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-15 | -2.73% | -0.94% |
| rsi_divergence | IWM | next session | - | n/a | n/a |
| rsi_divergence | SPY | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
