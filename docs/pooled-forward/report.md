# Pooled shadow, forward scoring

As of 2026-12-03. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 397 over 21 sessions. De-duplicated trades: 251: 143 completed, 108 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.18% | n/a | 3 |
| Excess vs the symbol's all-days control | -0.29% | n/a | 3 |
| Same, without the best 2 entry weeks | -1.48% | | |

Size: 143 completed trades (needs 60) and 3 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 13 | -1.14% | -0.69% |
| stochastic_cross | 12 | +0.04% | +1.45% |
| trend_momentum_combo | 11 | +0.64% | +2.40% |
| ichimoku_cloud | 11 | -2.66% | -2.50% |
| bollinger_bounce | 10 | +1.88% | +3.26% |
| rsi_divergence | 10 | -0.67% | +0.23% |
| rsi2_pullback | 10 | +0.54% | +0.36% |
| atr_breakout | 9 | -1.68% | -0.33% |
| inside_bar_breakout | 8 | -1.16% | +0.12% |
| macd_crossover | 7 | -3.92% | -2.77% |
| triple_ema | 6 | -0.42% | -0.66% |
| ema_crossover | 6 | -1.24% | -0.67% |
| sma_200_trend | 6 | -4.45% | -3.16% |
| donchian_breakout | 6 | -4.16% | -2.23% |
| rsi_reversal | 5 | -5.44% | -2.22% |
| mean_rev_composite | 5 | -2.27% | +0.97% |
| adx_trend | 2 | -0.01% | +0.38% |
| high52_breakout | 2 | +0.02% | +0.74% |
| volume_breakout | 2 | -0.47% | +2.14% |
| confluence | 1 | -3.41% | +2.93% |
| bollinger_squeeze | 1 | +4.05% | +0.94% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| rsi_divergence | GS | 2026-11-20 | 2026-12-03 | +1.95% | -1.64% |
| rsi_divergence | META | 2026-11-20 | 2026-12-03 | +7.65% | +4.07% |
| rsi_divergence | QQQ | 2026-11-20 | 2026-12-03 | +5.22% | +1.63% |
| stochastic_cross | BAC | 2026-11-20 | 2026-12-03 | -1.98% | -5.57% |
| stochastic_cross | JPM | 2026-11-20 | 2026-12-03 | +0.05% | -3.54% |
| rsi2_pullback | AAPL | 2026-11-23 | 2026-12-03 | -0.29% | -2.34% |
| rsi_divergence | TSLA | 2026-11-23 | 2026-12-03 | +13.30% | +11.26% |
| rsi_divergence | XOM | 2026-11-23 | 2026-12-03 | +2.17% | +0.13% |
| stochastic_cross | CVX | 2026-11-23 | 2026-12-03 | +3.07% | +1.03% |
| stochastic_cross | DIA | 2026-11-23 | 2026-12-03 | +3.54% | +1.50% |
| stochastic_cross | XOM | 2026-11-23 | 2026-12-03 | +2.17% | +0.13% |
| atr_breakout | DIA | 2026-11-24 | 2026-12-03 | +3.70% | +0.34% |
| atr_breakout | IWM | 2026-11-24 | 2026-12-03 | +4.81% | +1.45% |
| atr_breakout | NVDA | 2026-11-24 | 2026-12-03 | -5.36% | -8.72% |
| atr_breakout | QQQ | 2026-11-24 | 2026-12-03 | +5.02% | +1.66% |
| atr_breakout | SPY | 2026-11-24 | 2026-12-03 | +3.36% | +0.00% |
| atr_breakout | TSLA | 2026-11-24 | 2026-12-03 | +10.77% | +7.42% |
| bollinger_bounce | BAC | 2026-11-24 | 2026-12-03 | -0.81% | -4.17% |
| bollinger_bounce | DIA | 2026-11-24 | 2026-12-03 | +3.70% | +0.34% |
| bollinger_bounce | GS | 2026-11-24 | 2026-12-03 | +3.28% | -0.07% |
| bollinger_bounce | JPM | 2026-11-24 | 2026-12-03 | +1.95% | -1.41% |
| bollinger_bounce | META | 2026-11-24 | 2026-12-03 | +6.52% | +3.17% |
| bollinger_bounce | MSFT | 2026-11-24 | 2026-12-03 | -4.82% | -8.18% |
| bollinger_bounce | QQQ | 2026-11-24 | 2026-12-03 | +5.02% | +1.66% |
| bollinger_bounce | SPY | 2026-11-24 | 2026-12-03 | +3.36% | +0.00% |
| bollinger_bounce | TSLA | 2026-11-24 | 2026-12-03 | +10.77% | +7.42% |
| confluence | BAC | 2026-11-24 | 2026-12-03 | -0.81% | -4.17% |
| confluence | GS | 2026-11-24 | 2026-12-03 | +3.28% | -0.07% |
| ichimoku_cloud | AAPL | 2026-11-24 | 2026-12-03 | -0.39% | -3.74% |
| ichimoku_cloud | TSLA | 2026-11-24 | 2026-12-03 | +10.77% | +7.42% |
| keltner_reversion | AMZN | 2026-11-24 | 2026-12-03 | +2.69% | -0.67% |
| keltner_reversion | GOOG | 2026-11-24 | 2026-12-03 | +3.19% | -0.16% |
| keltner_reversion | TSLA | 2026-11-24 | 2026-12-03 | +10.77% | +7.42% |
| mean_rev_composite | BAC | 2026-11-24 | 2026-12-03 | -0.81% | -4.17% |
| mean_rev_composite | DIA | 2026-11-24 | 2026-12-03 | +3.70% | +0.34% |
| mean_rev_composite | GS | 2026-11-24 | 2026-12-03 | +3.28% | -0.07% |
| mean_rev_composite | IWM | 2026-11-24 | 2026-12-03 | +4.81% | +1.45% |
| mean_rev_composite | JPM | 2026-11-24 | 2026-12-03 | +1.95% | -1.41% |
| mean_rev_composite | META | 2026-11-24 | 2026-12-03 | +6.52% | +3.17% |
| mean_rev_composite | MSFT | 2026-11-24 | 2026-12-03 | -4.82% | -8.18% |
| mean_rev_composite | NVDA | 2026-11-24 | 2026-12-03 | -5.36% | -8.72% |
| mean_rev_composite | QQQ | 2026-11-24 | 2026-12-03 | +5.02% | +1.66% |
| mean_rev_composite | SPY | 2026-11-24 | 2026-12-03 | +3.36% | +0.00% |
| rsi_reversal | BAC | 2026-11-24 | 2026-12-03 | -0.81% | -4.17% |
| rsi_reversal | DIA | 2026-11-24 | 2026-12-03 | +3.70% | +0.34% |
| rsi_reversal | GOOG | 2026-11-24 | 2026-12-03 | +3.19% | -0.16% |
| rsi_reversal | GS | 2026-11-24 | 2026-12-03 | +3.28% | -0.07% |
| rsi_reversal | NVDA | 2026-11-24 | 2026-12-03 | -5.36% | -8.72% |
| rsi_reversal | QQQ | 2026-11-24 | 2026-12-03 | +5.02% | +1.66% |
| rsi_reversal | SPY | 2026-11-24 | 2026-12-03 | +3.36% | +0.00% |
| sma_200_trend | AMD | 2026-11-24 | 2026-12-03 | +15.36% | +12.00% |
| stochastic_cross | GS | 2026-11-24 | 2026-12-03 | +3.28% | -0.07% |
| stochastic_cross | MSFT | 2026-11-24 | 2026-12-03 | -4.82% | -8.18% |
| trend_momentum_combo | DIA | 2026-11-24 | 2026-12-03 | +3.70% | +0.34% |
| trend_momentum_combo | IWM | 2026-11-24 | 2026-12-03 | +4.81% | +1.45% |
| trend_momentum_combo | META | 2026-11-24 | 2026-12-03 | +6.52% | +3.17% |
| trend_momentum_combo | MSFT | 2026-11-24 | 2026-12-03 | -4.82% | -8.18% |
| trend_momentum_combo | QQQ | 2026-11-24 | 2026-12-03 | +5.02% | +1.66% |
| trend_momentum_combo | SPY | 2026-11-24 | 2026-12-03 | +3.36% | +0.00% |
| inside_bar_breakout | AAPL | 2026-11-25 | 2026-12-03 | -1.91% | -7.03% |
| trend_momentum_combo | JPM | 2026-11-25 | 2026-12-03 | +3.33% | -1.79% |
| triple_ema | AAPL | 2026-11-25 | 2026-12-03 | -1.91% | -7.03% |
| inside_bar_breakout | META | 2026-11-27 | 2026-12-03 | -0.16% | -1.99% |
| keltner_reversion | META | 2026-11-27 | 2026-12-03 | -0.16% | -1.99% |
| macd_crossover | BAC | 2026-11-27 | 2026-12-03 | -3.55% | -5.39% |
| rsi_divergence | AMD | 2026-11-27 | 2026-12-03 | +16.74% | +14.91% |
| trend_momentum_combo | CVX | 2026-11-27 | 2026-12-03 | -0.38% | -2.21% |
| trend_momentum_combo | XOM | 2026-11-27 | 2026-12-03 | +1.00% | -0.83% |
| ema_crossover | TSLA | 2026-11-30 | 2026-12-03 | +2.29% | +1.29% |
| high52_breakout | AAPL | 2026-11-30 | 2026-12-03 | -3.41% | -4.42% |
| ichimoku_cloud | IWM | 2026-11-30 | 2026-12-03 | +0.72% | -0.28% |
| keltner_reversion | BAC | 2026-11-30 | 2026-12-03 | -3.04% | -4.04% |
| keltner_reversion | DIA | 2026-11-30 | 2026-12-03 | +0.46% | -0.54% |
| keltner_reversion | IWM | 2026-11-30 | 2026-12-03 | +0.72% | -0.28% |
| keltner_reversion | QQQ | 2026-11-30 | 2026-12-03 | +2.50% | +1.49% |
| keltner_reversion | SPY | 2026-11-30 | 2026-12-03 | +1.00% | +0.00% |
| macd_crossover | AAPL | 2026-11-30 | 2026-12-03 | -3.41% | -4.42% |
| macd_crossover | META | 2026-11-30 | 2026-12-03 | -0.53% | -1.53% |
| macd_crossover | TSLA | 2026-11-30 | 2026-12-03 | +2.29% | +1.29% |
| sma_200_trend | AMZN | 2026-11-30 | 2026-12-03 | +0.78% | -0.22% |
| sma_200_trend | META | 2026-11-30 | 2026-12-03 | -0.53% | -1.53% |
| sma_200_trend | TSLA | 2026-11-30 | 2026-12-03 | +2.29% | +1.29% |
| stochastic_cross | AMD | 2026-11-30 | 2026-12-03 | +12.82% | +11.82% |
| trend_momentum_combo | AMD | 2026-11-30 | 2026-12-03 | +12.82% | +11.82% |
| trend_momentum_combo | AMZN | 2026-11-30 | 2026-12-03 | +0.78% | -0.22% |
| triple_ema | TSLA | 2026-11-30 | 2026-12-03 | +2.29% | +1.29% |
| atr_breakout | GOOG | 2026-12-01 | 2026-12-03 | -1.17% | -1.67% |
| macd_crossover | IWM | 2026-12-01 | 2026-12-03 | +0.92% | +0.42% |
| macd_crossover | NVDA | 2026-12-01 | 2026-12-03 | -4.12% | -4.62% |
| macd_crossover | QQQ | 2026-12-01 | 2026-12-03 | +1.63% | +1.14% |
| rsi_divergence | MSFT | 2026-12-01 | 2026-12-03 | -3.55% | -4.05% |
| donchian_breakout | TSLA | 2026-12-02 | 2026-12-03 | +1.13% | +0.96% |
| ichimoku_cloud | DIA | 2026-12-02 | 2026-12-03 | +0.33% | +0.16% |
| ichimoku_cloud | SPY | 2026-12-02 | 2026-12-03 | +0.17% | +0.00% |
| keltner_reversion | AMD | 2026-12-02 | 2026-12-03 | +8.04% | +7.87% |
| keltner_reversion | GS | 2026-12-02 | 2026-12-03 | +0.31% | +0.14% |
| keltner_reversion | NVDA | 2026-12-02 | 2026-12-03 | -1.67% | -1.83% |
| keltner_reversion | XOM | 2026-12-02 | 2026-12-03 | -2.27% | -2.44% |
| macd_crossover | DIA | 2026-12-02 | 2026-12-03 | +0.33% | +0.16% |
| macd_crossover | SPY | 2026-12-02 | 2026-12-03 | +0.17% | +0.00% |
| sma_200_trend | DIA | 2026-12-02 | 2026-12-03 | +0.33% | +0.16% |
| sma_200_trend | SPY | 2026-12-02 | 2026-12-03 | +0.17% | +0.00% |
| triple_ema | AMZN | 2026-12-02 | 2026-12-03 | -2.34% | -2.51% |
| inside_bar_breakout | QQQ | next session | - | n/a | n/a |
| macd_crossover | AMD | next session | - | n/a | n/a |
| macd_crossover | GS | next session | - | n/a | n/a |
| rsi2_pullback | MSFT | next session | - | n/a | n/a |
| rsi_divergence | BAC | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
