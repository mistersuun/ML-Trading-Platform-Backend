# Pooled shadow, forward scoring

As of 2026-12-18. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 498 over 29 sessions. De-duplicated trades: 323: 251 completed, 72 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.38% | n/a | 5 |
| Excess vs the symbol's all-days control | -0.45% | n/a | 5 |
| Same, without the best 2 entry weeks | -1.05% | | |

Size: 251 completed trades (needs 60) and 5 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -0.98% |
| trend_momentum_combo | 22 | +0.93% | +2.01% |
| stochastic_cross | 20 | -0.32% | +1.20% |
| bollinger_bounce | 19 | +0.58% | +2.09% |
| macd_crossover | 18 | -2.23% | -1.62% |
| rsi_divergence | 18 | -0.56% | +0.41% |
| ichimoku_cloud | 16 | -2.25% | -2.06% |
| atr_breakout | 16 | -2.72% | -1.61% |
| mean_rev_composite | 15 | -2.11% | -0.10% |
| sma_200_trend | 12 | -2.32% | -2.39% |
| rsi_reversal | 12 | -4.46% | -2.18% |
| rsi2_pullback | 12 | +0.32% | +1.65% |
| inside_bar_breakout | 11 | -0.34% | -0.68% |
| triple_ema | 9 | -1.93% | -1.47% |
| donchian_breakout | 7 | -4.46% | -3.21% |
| ema_crossover | 7 | -2.83% | -2.00% |
| confluence | 3 | -3.42% | -0.90% |
| high52_breakout | 3 | -0.72% | +0.59% |
| adx_trend | 2 | -0.01% | +1.03% |
| volume_breakout | 2 | -0.47% | +2.00% |
| bollinger_squeeze | 1 | +4.05% | +3.32% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-18 | -4.47% | -5.18% |
| donchian_breakout | META | 2026-12-09 | 2026-12-18 | +7.73% | +7.01% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-18 | +1.81% | +1.10% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-18 | +1.81% | +1.10% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-18 | -2.20% | -2.91% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-18 | +0.06% | -0.65% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-18 | -2.20% | -2.91% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-18 | -2.88% | -3.59% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-18 | +12.59% | +11.28% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-18 | +8.02% | +6.70% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-18 | -3.00% | -4.31% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-18 | -0.38% | -3.87% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-18 | +4.43% | +0.94% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-18 | +12.67% | +9.18% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-18 | +2.28% | -0.52% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-18 | +3.69% | +0.89% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-18 | +5.66% | +2.86% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-18 | +2.28% | -0.52% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-18 | -0.59% | -3.40% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-18 | +4.77% | +1.96% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-18 | +10.11% | +7.30% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-18 | +22.78% | +19.98% |
| triple_ema | META | 2026-12-14 | 2026-12-18 | +3.69% | +0.89% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-18 | +1.78% | -1.97% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-18 | +1.60% | -2.15% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-18 | +2.51% | -1.24% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-18 | +15.18% | +10.04% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-18 | +3.72% | -1.41% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-18 | +5.13% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-18 | +2.62% | +1.16% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-18 | +1.96% | +0.50% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-18 | +1.46% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-18 | +1.83% | +0.37% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-18 | +1.10% | -0.35% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-18 | +1.46% | +0.00% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-18 | +1.37% | -0.09% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-18 | +0.69% | -0.77% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-18 | +1.39% | -0.06% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-18 | +0.92% | -0.54% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-18 | +2.62% | +1.16% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-18 | +1.46% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-18 | +4.79% | +3.33% |
| macd_crossover | GS | 2026-12-18 | 2026-12-18 | +0.60% | -0.86% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-18 | +2.62% | +1.16% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-18 | +1.96% | +0.50% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-18 | +1.83% | +0.37% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-18 | +1.10% | -0.35% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-18 | +1.46% | +0.00% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-18 | +1.83% | +0.37% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-18 | +0.69% | -0.77% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-18 | +1.10% | -0.35% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-18 | +0.21% | -1.24% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-18 | +1.68% | +0.22% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-18 | +1.46% | +0.00% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-18 | +1.12% | -0.33% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-18 | +1.46% | +0.00% |
| donchian_breakout | QQQ | next session | - | n/a | n/a |
| ema_crossover | AMD | next session | - | n/a | n/a |
| ichimoku_cloud | AMD | next session | - | n/a | n/a |
| ichimoku_cloud | TSLA | next session | - | n/a | n/a |
| keltner_reversion | AAPL | next session | - | n/a | n/a |
| keltner_reversion | DIA | next session | - | n/a | n/a |
| keltner_reversion | MSFT | next session | - | n/a | n/a |
| macd_crossover | AMZN | next session | - | n/a | n/a |
| macd_crossover | BAC | next session | - | n/a | n/a |
| macd_crossover | GOOG | next session | - | n/a | n/a |
| macd_crossover | SPY | next session | - | n/a | n/a |
| sma_200_trend | CVX | next session | - | n/a | n/a |
| sma_200_trend | MSFT | next session | - | n/a | n/a |
| sma_200_trend | TSLA | next session | - | n/a | n/a |
| trend_momentum_combo | CVX | next session | - | n/a | n/a |
| trend_momentum_combo | XOM | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
