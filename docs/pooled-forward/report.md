# Pooled shadow, forward scoring

As of 2026-12-01. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 388 over 20 sessions. De-duplicated trades: 246: 133 completed, 113 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.06% | n/a | 3 |
| Excess vs the symbol's all-days control | -0.65% | n/a | 3 |
| Same, without the best 2 entry weeks | -1.51% | | |

Size: 133 completed trades (needs 60) and 3 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 13 | -1.14% | -0.86% |
| trend_momentum_combo | 11 | +0.64% | +2.23% |
| ichimoku_cloud | 10 | -2.39% | -2.44% |
| bollinger_bounce | 9 | +1.90% | +3.34% |
| atr_breakout | 9 | -1.68% | -0.66% |
| stochastic_cross | 9 | +0.05% | +1.97% |
| rsi_divergence | 9 | -0.96% | +0.16% |
| inside_bar_breakout | 8 | -1.16% | +0.07% |
| macd_crossover | 7 | -3.92% | -3.13% |
| triple_ema | 6 | -0.42% | -0.87% |
| sma_200_trend | 6 | -4.45% | -2.97% |
| ema_crossover | 6 | -1.24% | -0.71% |
| donchian_breakout | 6 | -4.16% | -2.66% |
| rsi2_pullback | 6 | +2.01% | +0.37% |
| rsi_reversal | 5 | -5.44% | -2.27% |
| mean_rev_composite | 5 | -2.27% | +1.01% |
| adx_trend | 2 | -0.01% | +0.34% |
| high52_breakout | 2 | +0.02% | -0.13% |
| volume_breakout | 2 | -0.47% | +1.55% |
| confluence | 1 | -3.41% | +2.08% |
| bollinger_squeeze | 1 | +4.05% | -0.00% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| rsi2_pullback | JPM | 2026-11-18 | 2026-12-01 | -1.04% | -1.82% |
| rsi2_pullback | MSFT | 2026-11-18 | 2026-12-01 | -5.94% | -6.72% |
| rsi_divergence | GOOG | 2026-11-18 | 2026-12-01 | +5.77% | +4.99% |
| bollinger_bounce | IWM | 2026-11-19 | 2026-12-01 | +1.64% | +1.41% |
| ichimoku_cloud | AMZN | 2026-11-19 | 2026-12-01 | -3.71% | -3.93% |
| rsi2_pullback | CVX | 2026-11-19 | 2026-12-01 | +2.95% | +2.73% |
| rsi2_pullback | XOM | 2026-11-19 | 2026-12-01 | +0.48% | +0.26% |
| stochastic_cross | GOOG | 2026-11-19 | 2026-12-01 | +2.04% | +1.82% |
| stochastic_cross | IWM | 2026-11-19 | 2026-12-01 | +1.64% | +1.41% |
| stochastic_cross | QQQ | 2026-11-19 | 2026-12-01 | -0.16% | -0.39% |
| rsi_divergence | GS | 2026-11-20 | 2026-12-01 | +2.73% | -0.84% |
| rsi_divergence | META | 2026-11-20 | 2026-12-01 | +11.16% | +7.60% |
| rsi_divergence | QQQ | 2026-11-20 | 2026-12-01 | +4.88% | +1.32% |
| stochastic_cross | BAC | 2026-11-20 | 2026-12-01 | +0.52% | -3.05% |
| stochastic_cross | JPM | 2026-11-20 | 2026-12-01 | +1.04% | -2.52% |
| rsi2_pullback | AAPL | 2026-11-23 | 2026-12-01 | +0.95% | -1.07% |
| rsi_divergence | TSLA | 2026-11-23 | 2026-12-01 | +13.22% | +11.20% |
| rsi_divergence | XOM | 2026-11-23 | 2026-12-01 | +2.64% | +0.62% |
| stochastic_cross | CVX | 2026-11-23 | 2026-12-01 | +3.69% | +1.67% |
| stochastic_cross | DIA | 2026-11-23 | 2026-12-01 | +3.02% | +1.00% |
| stochastic_cross | XOM | 2026-11-23 | 2026-12-01 | +2.64% | +0.62% |
| atr_breakout | DIA | 2026-11-24 | 2026-12-01 | +3.18% | -0.16% |
| atr_breakout | IWM | 2026-11-24 | 2026-12-01 | +4.36% | +1.02% |
| atr_breakout | NVDA | 2026-11-24 | 2026-12-01 | -1.53% | -4.86% |
| atr_breakout | QQQ | 2026-11-24 | 2026-12-01 | +4.68% | +1.34% |
| atr_breakout | SPY | 2026-11-24 | 2026-12-01 | +3.34% | +0.00% |
| atr_breakout | TSLA | 2026-11-24 | 2026-12-01 | +10.70% | +7.36% |
| bollinger_bounce | BAC | 2026-11-24 | 2026-12-01 | +1.71% | -1.63% |
| bollinger_bounce | DIA | 2026-11-24 | 2026-12-01 | +3.18% | -0.16% |
| bollinger_bounce | GS | 2026-11-24 | 2026-12-01 | +4.07% | +0.74% |
| bollinger_bounce | JPM | 2026-11-24 | 2026-12-01 | +2.96% | -0.37% |
| bollinger_bounce | META | 2026-11-24 | 2026-12-01 | +10.00% | +6.66% |
| bollinger_bounce | MSFT | 2026-11-24 | 2026-12-01 | -3.12% | -6.46% |
| bollinger_bounce | QQQ | 2026-11-24 | 2026-12-01 | +4.68% | +1.34% |
| bollinger_bounce | SPY | 2026-11-24 | 2026-12-01 | +3.34% | +0.00% |
| bollinger_bounce | TSLA | 2026-11-24 | 2026-12-01 | +10.70% | +7.36% |
| confluence | BAC | 2026-11-24 | 2026-12-01 | +1.71% | -1.63% |
| confluence | GS | 2026-11-24 | 2026-12-01 | +4.07% | +0.74% |
| ichimoku_cloud | AAPL | 2026-11-24 | 2026-12-01 | +0.86% | -2.48% |
| ichimoku_cloud | TSLA | 2026-11-24 | 2026-12-01 | +10.70% | +7.36% |
| keltner_reversion | AMZN | 2026-11-24 | 2026-12-01 | +4.16% | +0.82% |
| keltner_reversion | GOOG | 2026-11-24 | 2026-12-01 | +6.37% | +3.03% |
| keltner_reversion | TSLA | 2026-11-24 | 2026-12-01 | +10.70% | +7.36% |
| mean_rev_composite | BAC | 2026-11-24 | 2026-12-01 | +1.71% | -1.63% |
| mean_rev_composite | DIA | 2026-11-24 | 2026-12-01 | +3.18% | -0.16% |
| mean_rev_composite | GS | 2026-11-24 | 2026-12-01 | +4.07% | +0.74% |
| mean_rev_composite | IWM | 2026-11-24 | 2026-12-01 | +4.36% | +1.02% |
| mean_rev_composite | JPM | 2026-11-24 | 2026-12-01 | +2.96% | -0.37% |
| mean_rev_composite | META | 2026-11-24 | 2026-12-01 | +10.00% | +6.66% |
| mean_rev_composite | MSFT | 2026-11-24 | 2026-12-01 | -3.12% | -6.46% |
| mean_rev_composite | NVDA | 2026-11-24 | 2026-12-01 | -1.53% | -4.86% |
| mean_rev_composite | QQQ | 2026-11-24 | 2026-12-01 | +4.68% | +1.34% |
| mean_rev_composite | SPY | 2026-11-24 | 2026-12-01 | +3.34% | +0.00% |
| rsi_reversal | BAC | 2026-11-24 | 2026-12-01 | +1.71% | -1.63% |
| rsi_reversal | DIA | 2026-11-24 | 2026-12-01 | +3.18% | -0.16% |
| rsi_reversal | GOOG | 2026-11-24 | 2026-12-01 | +6.37% | +3.03% |
| rsi_reversal | GS | 2026-11-24 | 2026-12-01 | +4.07% | +0.74% |
| rsi_reversal | NVDA | 2026-11-24 | 2026-12-01 | -1.53% | -4.86% |
| rsi_reversal | QQQ | 2026-11-24 | 2026-12-01 | +4.68% | +1.34% |
| rsi_reversal | SPY | 2026-11-24 | 2026-12-01 | +3.34% | +0.00% |
| sma_200_trend | AMD | 2026-11-24 | 2026-12-01 | +9.07% | +5.73% |
| stochastic_cross | GS | 2026-11-24 | 2026-12-01 | +4.07% | +0.74% |
| stochastic_cross | MSFT | 2026-11-24 | 2026-12-01 | -3.12% | -6.46% |
| trend_momentum_combo | DIA | 2026-11-24 | 2026-12-01 | +3.18% | -0.16% |
| trend_momentum_combo | IWM | 2026-11-24 | 2026-12-01 | +4.36% | +1.02% |
| trend_momentum_combo | META | 2026-11-24 | 2026-12-01 | +10.00% | +6.66% |
| trend_momentum_combo | MSFT | 2026-11-24 | 2026-12-01 | -3.12% | -6.46% |
| trend_momentum_combo | QQQ | 2026-11-24 | 2026-12-01 | +4.68% | +1.34% |
| trend_momentum_combo | SPY | 2026-11-24 | 2026-12-01 | +3.34% | +0.00% |
| inside_bar_breakout | AAPL | 2026-11-25 | 2026-12-01 | -0.68% | -5.78% |
| trend_momentum_combo | JPM | 2026-11-25 | 2026-12-01 | +4.36% | -0.74% |
| triple_ema | AAPL | 2026-11-25 | 2026-12-01 | -0.68% | -5.78% |
| inside_bar_breakout | META | 2026-11-27 | 2026-12-01 | +3.10% | +1.28% |
| keltner_reversion | META | 2026-11-27 | 2026-12-01 | +3.10% | +1.28% |
| macd_crossover | BAC | 2026-11-27 | 2026-12-01 | -1.10% | -2.91% |
| rsi_divergence | AMD | 2026-11-27 | 2026-12-01 | +10.38% | +8.56% |
| trend_momentum_combo | CVX | 2026-11-27 | 2026-12-01 | +0.22% | -1.60% |
| trend_momentum_combo | XOM | 2026-11-27 | 2026-12-01 | +1.46% | -0.35% |
| ema_crossover | TSLA | 2026-11-30 | 2026-12-01 | +2.22% | +1.24% |
| high52_breakout | AAPL | 2026-11-30 | 2026-12-01 | -2.21% | -3.19% |
| ichimoku_cloud | IWM | 2026-11-30 | 2026-12-01 | +0.29% | -0.70% |
| keltner_reversion | BAC | 2026-11-30 | 2026-12-01 | -0.57% | -1.56% |
| keltner_reversion | DIA | 2026-11-30 | 2026-12-01 | -0.04% | -1.03% |
| keltner_reversion | IWM | 2026-11-30 | 2026-12-01 | +0.29% | -0.70% |
| keltner_reversion | QQQ | 2026-11-30 | 2026-12-01 | +2.17% | +1.18% |
| keltner_reversion | SPY | 2026-11-30 | 2026-12-01 | +0.98% | +0.00% |
| macd_crossover | AAPL | 2026-11-30 | 2026-12-01 | -2.21% | -3.19% |
| macd_crossover | META | 2026-11-30 | 2026-12-01 | +2.72% | +1.73% |
| macd_crossover | TSLA | 2026-11-30 | 2026-12-01 | +2.22% | +1.24% |
| sma_200_trend | AMZN | 2026-11-30 | 2026-12-01 | +2.22% | +1.24% |
| sma_200_trend | META | 2026-11-30 | 2026-12-01 | +2.72% | +1.73% |
| sma_200_trend | TSLA | 2026-11-30 | 2026-12-01 | +2.22% | +1.24% |
| stochastic_cross | AMD | 2026-11-30 | 2026-12-01 | +6.67% | +5.69% |
| trend_momentum_combo | AMD | 2026-11-30 | 2026-12-01 | +6.67% | +5.69% |
| trend_momentum_combo | AMZN | 2026-11-30 | 2026-12-01 | +2.22% | +1.24% |
| triple_ema | TSLA | 2026-11-30 | 2026-12-01 | +2.22% | +1.24% |
| atr_breakout | GOOG | 2026-12-01 | 2026-12-01 | +1.88% | +1.39% |
| macd_crossover | IWM | 2026-12-01 | 2026-12-01 | +0.49% | +0.00% |
| macd_crossover | NVDA | 2026-12-01 | 2026-12-01 | -0.23% | -0.71% |
| macd_crossover | QQQ | 2026-12-01 | 2026-12-01 | +1.31% | +0.83% |
| rsi_divergence | MSFT | 2026-12-01 | 2026-12-01 | -1.83% | -2.31% |
| donchian_breakout | TSLA | next session | - | n/a | n/a |
| ichimoku_cloud | DIA | next session | - | n/a | n/a |
| ichimoku_cloud | SPY | next session | - | n/a | n/a |
| keltner_reversion | AMD | next session | - | n/a | n/a |
| keltner_reversion | GS | next session | - | n/a | n/a |
| keltner_reversion | NVDA | next session | - | n/a | n/a |
| keltner_reversion | XOM | next session | - | n/a | n/a |
| macd_crossover | DIA | next session | - | n/a | n/a |
| macd_crossover | SPY | next session | - | n/a | n/a |
| sma_200_trend | DIA | next session | - | n/a | n/a |
| sma_200_trend | SPY | next session | - | n/a | n/a |
| triple_ema | AMZN | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
