# Pooled shadow, forward scoring

As of 2026-12-29. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 539 over 35 sessions. De-duplicated trades: 349: 277 completed, 72 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -0.59% | n/a | 7 |
| Excess vs the symbol's all-days control | -0.24% | n/a | 7 |
| Same, without the best 2 entry weeks | -1.00% | | |

Size: 277 completed trades (needs 60) and 7 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 27 | -1.50% | -1.45% |
| trend_momentum_combo | 26 | +1.01% | +1.57% |
| stochastic_cross | 25 | -0.11% | +0.97% |
| rsi_divergence | 24 | +0.23% | +0.97% |
| bollinger_bounce | 20 | +0.51% | +1.44% |
| macd_crossover | 18 | -2.23% | -2.24% |
| ichimoku_cloud | 17 | -2.03% | -2.38% |
| mean_rev_composite | 16 | -2.03% | -0.87% |
| atr_breakout | 16 | -2.72% | -2.12% |
| rsi2_pullback | 14 | -0.06% | +0.95% |
| sma_200_trend | 12 | -2.32% | -3.43% |
| inside_bar_breakout | 12 | +0.02% | -0.45% |
| rsi_reversal | 12 | -4.46% | -3.27% |
| triple_ema | 10 | -1.58% | -1.90% |
| donchian_breakout | 8 | -2.70% | -2.81% |
| ema_crossover | 8 | -1.98% | -1.74% |
| confluence | 3 | -3.42% | -2.20% |
| high52_breakout | 3 | -0.72% | +0.84% |
| adx_trend | 2 | -0.01% | +1.19% |
| bollinger_squeeze | 2 | -0.20% | -0.02% |
| volume_breakout | 2 | -0.47% | +1.16% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| keltner_reversion | AMD | 2026-12-16 | 2026-12-29 | +7.11% | +0.70% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-29 | +3.63% | -2.78% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-29 | +6.41% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-29 | +1.81% | -0.89% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-29 | +1.48% | -1.22% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-29 | +2.70% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-29 | +3.53% | +0.83% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-29 | +8.44% | +5.75% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-29 | +7.07% | +4.37% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-29 | +5.05% | +2.36% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-29 | +2.05% | -0.64% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-29 | +2.54% | -0.16% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-29 | +0.83% | -1.86% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-29 | +1.81% | -0.89% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-29 | +2.70% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-29 | +2.37% | -0.33% |
| macd_crossover | GS | 2026-12-18 | 2026-12-29 | -0.54% | -3.23% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-29 | +1.81% | -0.89% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-29 | +1.48% | -1.22% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-29 | +3.53% | +0.83% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-29 | +8.44% | +5.75% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-29 | +7.07% | +4.37% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-29 | +3.53% | +0.83% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-29 | +2.05% | -0.64% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-29 | +8.44% | +5.75% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-29 | +2.51% | -0.19% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-29 | +3.85% | +1.16% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-29 | +7.07% | +4.37% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-29 | +2.85% | +0.16% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-29 | +2.70% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-29 | -0.76% | -1.44% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-29 | -5.83% | -6.51% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-29 | -5.83% | -6.51% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-29 | -4.32% | -5.00% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-29 | +2.14% | +1.46% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-29 | +1.45% | +0.77% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-29 | +0.28% | -0.40% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-29 | +2.29% | +1.61% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-29 | +1.27% | +0.59% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-29 | -2.86% | -3.54% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-29 | +0.68% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-29 | +6.73% | +6.06% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-29 | +0.28% | -0.40% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-29 | -4.32% | -5.00% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-29 | +6.73% | +6.06% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-29 | +5.07% | +4.39% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-29 | +1.22% | +0.21% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-29 | +0.67% | -0.34% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-29 | +4.42% | +3.41% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-29 | +1.56% | +0.55% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-29 | +2.62% | +1.60% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-29 | +0.37% | -0.64% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-29 | -0.78% | -1.79% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-29 | +1.22% | +0.21% |
| ema_crossover | TSLA | 2026-12-23 | 2026-12-29 | -1.86% | -2.93% |
| macd_crossover | CVX | 2026-12-23 | 2026-12-29 | +4.03% | +2.96% |
| macd_crossover | DIA | 2026-12-23 | 2026-12-29 | +1.09% | +0.02% |
| macd_crossover | IWM | 2026-12-23 | 2026-12-29 | +0.29% | -0.78% |
| macd_crossover | JPM | 2026-12-23 | 2026-12-29 | +0.87% | -0.20% |
| macd_crossover | XOM | 2026-12-23 | 2026-12-29 | +3.18% | +2.11% |
| sma_200_trend | XOM | 2026-12-23 | 2026-12-29 | +3.18% | +2.11% |
| ichimoku_cloud | AAPL | 2026-12-24 | 2026-12-29 | -0.13% | -0.08% |
| ichimoku_cloud | SPY | 2026-12-24 | 2026-12-29 | -0.05% | +0.00% |
| trend_momentum_combo | AAPL | 2026-12-24 | 2026-12-29 | -0.13% | -0.08% |
| triple_ema | TSLA | 2026-12-24 | 2026-12-29 | -3.70% | -3.65% |
| ema_crossover | GOOG | 2026-12-28 | 2026-12-29 | -1.33% | -1.30% |
| ema_crossover | SPY | 2026-12-28 | 2026-12-29 | -0.04% | +0.00% |
| ichimoku_cloud | QQQ | 2026-12-28 | 2026-12-29 | -0.22% | -0.18% |
| inside_bar_breakout | BAC | 2026-12-28 | 2026-12-29 | +0.08% | +0.12% |
| macd_crossover | AAPL | 2026-12-28 | 2026-12-29 | -1.01% | -0.98% |
| sma_200_trend | SPY | 2026-12-28 | 2026-12-29 | -0.04% | +0.00% |
| ichimoku_cloud | CVX | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
