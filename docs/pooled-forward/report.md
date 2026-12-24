# Pooled shadow, forward scoring

As of 2026-12-23. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 529 over 32 sessions. De-duplicated trades: 341: 262 completed, 79 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -0.89% | n/a | 6 |
| Excess vs the symbol's all-days control | -0.19% | n/a | 6 |
| Same, without the best 2 entry weeks | -1.11% | | |

Size: 262 completed trades (needs 60) and 6 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -1.32% |
| trend_momentum_combo | 24 | +0.58% | +1.51% |
| stochastic_cross | 23 | -0.19% | +1.48% |
| rsi_divergence | 20 | -0.10% | +0.57% |
| bollinger_bounce | 19 | +0.58% | +1.74% |
| macd_crossover | 18 | -2.23% | -2.01% |
| ichimoku_cloud | 16 | -2.25% | -2.19% |
| atr_breakout | 16 | -2.72% | -1.88% |
| mean_rev_composite | 15 | -2.11% | -0.60% |
| sma_200_trend | 12 | -2.32% | -3.11% |
| rsi_reversal | 12 | -4.46% | -2.74% |
| rsi2_pullback | 12 | +0.32% | +1.70% |
| inside_bar_breakout | 12 | +0.02% | -0.46% |
| triple_ema | 9 | -1.93% | -1.65% |
| donchian_breakout | 8 | -2.70% | -2.60% |
| ema_crossover | 8 | -1.98% | -1.63% |
| confluence | 3 | -3.42% | -1.65% |
| high52_breakout | 3 | -0.72% | +0.83% |
| adx_trend | 2 | -0.01% | +1.14% |
| bollinger_squeeze | 2 | -0.20% | -0.37% |
| volume_breakout | 2 | -0.47% | +1.58% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-23 | +3.56% | -0.93% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-23 | +3.50% | -0.99% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-23 | +12.34% | +7.85% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-23 | +3.01% | -0.79% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-23 | +6.27% | +2.47% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-23 | +5.56% | +1.76% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-23 | +3.01% | -0.79% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-23 | +0.78% | -3.02% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-23 | +7.36% | +3.56% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-23 | +10.30% | +6.50% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-23 | +16.74% | +12.94% |
| triple_ema | META | 2026-12-14 | 2026-12-23 | +6.27% | +2.47% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-23 | +2.77% | -1.98% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-23 | +3.00% | -1.75% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-23 | +5.94% | +1.19% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-23 | +9.51% | +3.36% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-23 | +3.71% | -2.44% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-23 | +6.15% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-23 | +2.32% | -0.12% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-23 | +1.86% | -0.58% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-23 | +2.44% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-23 | +3.23% | +0.79% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-23 | +5.10% | +2.66% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-23 | +4.66% | +2.22% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-23 | +4.77% | +2.32% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-23 | +1.41% | -1.04% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-23 | +3.90% | +1.46% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-23 | +0.90% | -1.54% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-23 | +2.32% | -0.12% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-23 | +2.44% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-23 | +4.97% | +2.53% |
| macd_crossover | GS | 2026-12-18 | 2026-12-23 | -0.29% | -2.73% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-23 | +2.32% | -0.12% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-23 | +1.86% | -0.58% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-23 | +3.23% | +0.79% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-23 | +5.10% | +2.66% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-23 | +4.66% | +2.22% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-23 | +3.23% | +0.79% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-23 | +1.41% | -1.04% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-23 | +5.10% | +2.66% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-23 | +1.78% | -0.66% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-23 | +3.49% | +1.05% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-23 | +4.66% | +2.22% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-23 | +2.11% | -0.33% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-23 | +2.44% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-23 | -0.39% | -0.81% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-23 | -3.72% | -4.15% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-23 | -3.72% | -4.15% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-23 | -1.89% | -2.31% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-23 | +1.85% | +1.43% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-23 | +0.72% | +0.29% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-23 | -0.07% | -0.50% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-23 | +2.01% | +1.58% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-23 | +0.62% | +0.20% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-23 | -1.57% | -2.00% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-23 | +0.43% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-23 | +3.44% | +3.02% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-23 | -0.07% | -0.50% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-23 | -1.89% | -2.31% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-23 | +3.44% | +3.02% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-23 | +2.71% | +2.28% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-23 | +0.94% | +0.18% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-23 | +1.05% | +0.29% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-23 | +1.20% | +0.44% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-23 | +0.84% | +0.08% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-23 | +0.31% | -0.45% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-23 | +0.02% | -0.74% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-23 | +1.74% | +0.98% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-23 | +0.94% | +0.18% |
| ema_crossover | TSLA | 2026-12-23 | 2026-12-23 | +0.63% | -0.18% |
| macd_crossover | CVX | 2026-12-23 | 2026-12-23 | +0.83% | +0.01% |
| macd_crossover | DIA | 2026-12-23 | 2026-12-23 | +0.36% | -0.46% |
| macd_crossover | IWM | 2026-12-23 | 2026-12-23 | +0.36% | -0.46% |
| macd_crossover | JPM | 2026-12-23 | 2026-12-23 | +0.16% | -0.66% |
| macd_crossover | XOM | 2026-12-23 | 2026-12-23 | +0.86% | +0.04% |
| sma_200_trend | XOM | 2026-12-23 | 2026-12-23 | +0.86% | +0.04% |
| ichimoku_cloud | AAPL | next session | - | n/a | n/a |
| ichimoku_cloud | SPY | next session | - | n/a | n/a |
| triple_ema | TSLA | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
