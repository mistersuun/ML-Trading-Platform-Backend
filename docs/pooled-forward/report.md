# Pooled shadow, forward scoring

As of 2026-12-24. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 537 over 33 sessions. De-duplicated trades: 348: 265 completed, 83 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -0.89% | n/a | 6 |
| Excess vs the symbol's all-days control | -0.18% | n/a | 6 |
| Same, without the best 2 entry weeks | -1.20% | | |

Size: 265 completed trades (needs 60) and 6 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -1.41% |
| trend_momentum_combo | 24 | +0.58% | +1.42% |
| stochastic_cross | 23 | -0.19% | +1.35% |
| rsi_divergence | 22 | +0.19% | +1.17% |
| bollinger_bounce | 19 | +0.58% | +1.62% |
| macd_crossover | 18 | -2.23% | -2.11% |
| ichimoku_cloud | 16 | -2.25% | -2.24% |
| atr_breakout | 16 | -2.72% | -1.98% |
| mean_rev_composite | 15 | -2.11% | -0.76% |
| rsi2_pullback | 13 | +0.20% | +1.49% |
| sma_200_trend | 12 | -2.32% | -3.28% |
| inside_bar_breakout | 12 | +0.02% | -0.47% |
| rsi_reversal | 12 | -4.46% | -2.94% |
| triple_ema | 9 | -1.93% | -1.71% |
| donchian_breakout | 8 | -2.70% | -2.71% |
| ema_crossover | 8 | -1.98% | -1.72% |
| confluence | 3 | -3.42% | -1.85% |
| high52_breakout | 3 | -0.72% | +0.86% |
| adx_trend | 2 | -0.01% | +1.17% |
| bollinger_squeeze | 2 | -0.20% | -0.20% |
| volume_breakout | 2 | -0.47% | +1.41% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-24 | +4.24% | -0.38% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-24 | +7.24% | +2.63% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-24 | +6.12% | +1.50% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-24 | +4.24% | -0.38% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-24 | +1.73% | -2.89% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-24 | +8.75% | +4.13% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-24 | +10.16% | +5.54% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-24 | +15.18% | +10.57% |
| triple_ema | META | 2026-12-14 | 2026-12-24 | +7.24% | +2.63% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-24 | +3.66% | -1.91% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-24 | +3.98% | -1.60% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-24 | +6.32% | +0.74% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-24 | +8.05% | +1.06% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-24 | +4.21% | -2.77% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-24 | +6.99% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-24 | +3.06% | -0.19% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-24 | +2.40% | -0.85% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-24 | +3.25% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-24 | +4.21% | +0.96% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-24 | +5.72% | +2.47% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-24 | +5.31% | +2.06% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-24 | +5.14% | +1.89% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-24 | +2.62% | -0.63% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-24 | +5.25% | +2.00% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-24 | +1.40% | -1.85% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-24 | +3.06% | -0.19% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-24 | +3.25% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-24 | +4.84% | +1.59% |
| macd_crossover | GS | 2026-12-18 | 2026-12-24 | +0.15% | -3.10% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-24 | +3.06% | -0.19% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-24 | +2.40% | -0.85% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-24 | +4.21% | +0.96% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-24 | +5.72% | +2.47% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-24 | +5.31% | +2.06% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-24 | +4.21% | +0.96% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-24 | +2.62% | -0.63% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-24 | +5.72% | +2.47% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-24 | +2.61% | -0.64% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-24 | +4.93% | +1.68% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-24 | +5.31% | +2.06% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-24 | +3.00% | -0.25% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-24 | +3.25% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-24 | +0.14% | -1.08% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-24 | -5.01% | -6.23% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-24 | -5.01% | -6.23% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-24 | -2.01% | -3.23% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-24 | +2.82% | +1.60% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-24 | +1.59% | +0.38% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-24 | +1.32% | +0.10% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-24 | +2.37% | +1.15% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-24 | +1.82% | +0.61% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-24 | -0.29% | -1.51% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-24 | +1.22% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-24 | +4.05% | +2.84% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-24 | +1.32% | +0.10% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-24 | -2.01% | -3.23% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-24 | +4.05% | +2.84% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-24 | +3.34% | +2.12% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-24 | +1.30% | -0.25% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-24 | +1.59% | +0.03% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-24 | +1.80% | +0.24% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-24 | +1.66% | +0.11% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-24 | +0.93% | -0.63% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-24 | +1.41% | -0.14% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-24 | +1.61% | +0.06% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-24 | +1.30% | -0.25% |
| ema_crossover | TSLA | 2026-12-23 | 2026-12-24 | +0.51% | -1.11% |
| macd_crossover | CVX | 2026-12-23 | 2026-12-24 | +1.42% | -0.19% |
| macd_crossover | DIA | 2026-12-23 | 2026-12-24 | +1.24% | -0.38% |
| macd_crossover | IWM | 2026-12-23 | 2026-12-24 | +0.85% | -0.77% |
| macd_crossover | JPM | 2026-12-23 | 2026-12-24 | +0.97% | -0.64% |
| macd_crossover | XOM | 2026-12-23 | 2026-12-24 | +1.48% | -0.13% |
| sma_200_trend | XOM | 2026-12-23 | 2026-12-24 | +1.48% | -0.13% |
| ichimoku_cloud | AAPL | 2026-12-24 | 2026-12-24 | +0.53% | +0.04% |
| ichimoku_cloud | SPY | 2026-12-24 | 2026-12-24 | +0.49% | +0.00% |
| trend_momentum_combo | AAPL | 2026-12-24 | 2026-12-24 | +0.53% | +0.04% |
| triple_ema | TSLA | 2026-12-24 | 2026-12-24 | -1.38% | -1.86% |
| ema_crossover | GOOG | next session | - | n/a | n/a |
| ema_crossover | SPY | next session | - | n/a | n/a |
| ichimoku_cloud | QQQ | next session | - | n/a | n/a |
| inside_bar_breakout | BAC | next session | - | n/a | n/a |
| macd_crossover | AAPL | next session | - | n/a | n/a |
| sma_200_trend | SPY | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
