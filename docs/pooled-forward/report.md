# Pooled shadow, forward scoring

As of 2026-11-30. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 367 over 19 sessions. De-duplicated trades: 234: 131 completed, 103 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.46% | n/a | 3 |
| Excess vs the symbol's all-days control | -1.29% | n/a | 3 |
| Same, without the best 2 entry weeks | -3.01% | | |

Size: 131 completed trades (needs 60) and 3 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 13 | -1.14% | -0.91% |
| trend_momentum_combo | 11 | +0.64% | +2.19% |
| ichimoku_cloud | 10 | -2.39% | -2.54% |
| bollinger_bounce | 9 | +1.90% | +3.40% |
| atr_breakout | 9 | -1.68% | -0.82% |
| stochastic_cross | 9 | +0.05% | +2.07% |
| rsi_divergence | 9 | -0.96% | +0.33% |
| inside_bar_breakout | 8 | -1.16% | +0.12% |
| macd_crossover | 7 | -3.92% | -3.17% |
| triple_ema | 6 | -0.42% | -0.91% |
| sma_200_trend | 6 | -4.45% | -2.69% |
| ema_crossover | 6 | -1.24% | -0.64% |
| donchian_breakout | 6 | -4.16% | -2.86% |
| rsi_reversal | 5 | -5.44% | -2.06% |
| mean_rev_composite | 5 | -2.27% | +1.32% |
| rsi2_pullback | 4 | +2.60% | -0.22% |
| adx_trend | 2 | -0.01% | +0.30% |
| high52_breakout | 2 | +0.02% | -0.62% |
| volume_breakout | 2 | -0.47% | +1.43% |
| confluence | 1 | -3.41% | +1.60% |
| bollinger_squeeze | 1 | +4.05% | -0.53% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| rsi2_pullback | AMZN | 2026-11-17 | 2026-11-30 | +0.57% | +1.31% |
| rsi2_pullback | SPY | 2026-11-17 | 2026-11-30 | -0.74% | +0.00% |
| rsi2_pullback | JPM | 2026-11-18 | 2026-11-30 | -1.59% | -1.53% |
| rsi2_pullback | MSFT | 2026-11-18 | 2026-11-30 | -3.62% | -3.56% |
| rsi_divergence | GOOG | 2026-11-18 | 2026-11-30 | +4.05% | +4.11% |
| bollinger_bounce | IWM | 2026-11-19 | 2026-11-30 | +0.93% | +1.54% |
| ichimoku_cloud | AMZN | 2026-11-19 | 2026-11-30 | -5.08% | -4.47% |
| rsi2_pullback | CVX | 2026-11-19 | 2026-11-30 | +2.17% | +2.78% |
| rsi2_pullback | XOM | 2026-11-19 | 2026-11-30 | +0.11% | +0.71% |
| stochastic_cross | GOOG | 2026-11-19 | 2026-11-30 | +0.39% | +0.99% |
| stochastic_cross | IWM | 2026-11-19 | 2026-11-30 | +0.93% | +1.54% |
| stochastic_cross | QQQ | 2026-11-19 | 2026-11-30 | -1.93% | -1.32% |
| rsi_divergence | GS | 2026-11-20 | 2026-11-30 | +0.49% | -2.22% |
| rsi_divergence | META | 2026-11-20 | 2026-11-30 | +8.68% | +5.97% |
| rsi_divergence | QQQ | 2026-11-20 | 2026-11-30 | +3.03% | +0.32% |
| stochastic_cross | BAC | 2026-11-20 | 2026-11-30 | +0.39% | -2.32% |
| stochastic_cross | JPM | 2026-11-20 | 2026-11-30 | +0.48% | -2.22% |
| rsi2_pullback | AAPL | 2026-11-23 | 2026-11-30 | +1.76% | +0.58% |
| rsi_divergence | TSLA | 2026-11-23 | 2026-11-30 | +10.36% | +9.18% |
| rsi_divergence | XOM | 2026-11-23 | 2026-11-30 | +2.25% | +1.08% |
| stochastic_cross | CVX | 2026-11-23 | 2026-11-30 | +2.91% | +1.73% |
| stochastic_cross | DIA | 2026-11-23 | 2026-11-30 | +2.67% | +1.49% |
| stochastic_cross | XOM | 2026-11-23 | 2026-11-30 | +2.25% | +1.08% |
| atr_breakout | DIA | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| atr_breakout | IWM | 2026-11-24 | 2026-11-30 | +3.63% | +1.15% |
| atr_breakout | NVDA | 2026-11-24 | 2026-11-30 | -4.12% | -6.60% |
| atr_breakout | QQQ | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| atr_breakout | SPY | 2026-11-24 | 2026-11-30 | +2.48% | +0.00% |
| atr_breakout | TSLA | 2026-11-24 | 2026-11-30 | +7.90% | +5.42% |
| bollinger_bounce | BAC | 2026-11-24 | 2026-11-30 | +1.59% | -0.89% |
| bollinger_bounce | DIA | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| bollinger_bounce | GS | 2026-11-24 | 2026-11-30 | +1.81% | -0.67% |
| bollinger_bounce | JPM | 2026-11-24 | 2026-11-30 | +2.39% | -0.09% |
| bollinger_bounce | META | 2026-11-24 | 2026-11-30 | +7.53% | +5.05% |
| bollinger_bounce | MSFT | 2026-11-24 | 2026-11-30 | -0.73% | -3.21% |
| bollinger_bounce | QQQ | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| bollinger_bounce | SPY | 2026-11-24 | 2026-11-30 | +2.48% | +0.00% |
| bollinger_bounce | TSLA | 2026-11-24 | 2026-11-30 | +7.90% | +5.42% |
| confluence | BAC | 2026-11-24 | 2026-11-30 | +1.59% | -0.89% |
| confluence | GS | 2026-11-24 | 2026-11-30 | +1.81% | -0.67% |
| ichimoku_cloud | AAPL | 2026-11-24 | 2026-11-30 | +1.67% | -0.81% |
| ichimoku_cloud | TSLA | 2026-11-24 | 2026-11-30 | +7.90% | +5.42% |
| keltner_reversion | AMZN | 2026-11-24 | 2026-11-30 | +2.67% | +0.19% |
| keltner_reversion | GOOG | 2026-11-24 | 2026-11-30 | +4.64% | +2.16% |
| keltner_reversion | TSLA | 2026-11-24 | 2026-11-30 | +7.90% | +5.42% |
| mean_rev_composite | BAC | 2026-11-24 | 2026-11-30 | +1.59% | -0.89% |
| mean_rev_composite | DIA | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| mean_rev_composite | GS | 2026-11-24 | 2026-11-30 | +1.81% | -0.67% |
| mean_rev_composite | IWM | 2026-11-24 | 2026-11-30 | +3.63% | +1.15% |
| mean_rev_composite | JPM | 2026-11-24 | 2026-11-30 | +2.39% | -0.09% |
| mean_rev_composite | META | 2026-11-24 | 2026-11-30 | +7.53% | +5.05% |
| mean_rev_composite | MSFT | 2026-11-24 | 2026-11-30 | -0.73% | -3.21% |
| mean_rev_composite | NVDA | 2026-11-24 | 2026-11-30 | -4.12% | -6.60% |
| mean_rev_composite | QQQ | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| mean_rev_composite | SPY | 2026-11-24 | 2026-11-30 | +2.48% | +0.00% |
| rsi_reversal | BAC | 2026-11-24 | 2026-11-30 | +1.59% | -0.89% |
| rsi_reversal | DIA | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| rsi_reversal | GOOG | 2026-11-24 | 2026-11-30 | +4.64% | +2.16% |
| rsi_reversal | GS | 2026-11-24 | 2026-11-30 | +1.81% | -0.67% |
| rsi_reversal | NVDA | 2026-11-24 | 2026-11-30 | -4.12% | -6.60% |
| rsi_reversal | QQQ | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| rsi_reversal | SPY | 2026-11-24 | 2026-11-30 | +2.48% | +0.00% |
| sma_200_trend | AMD | 2026-11-24 | 2026-11-30 | +0.62% | -1.86% |
| stochastic_cross | GS | 2026-11-24 | 2026-11-30 | +1.81% | -0.67% |
| stochastic_cross | MSFT | 2026-11-24 | 2026-11-30 | -0.73% | -3.21% |
| trend_momentum_combo | DIA | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| trend_momentum_combo | IWM | 2026-11-24 | 2026-11-30 | +3.63% | +1.15% |
| trend_momentum_combo | META | 2026-11-24 | 2026-11-30 | +7.53% | +5.05% |
| trend_momentum_combo | MSFT | 2026-11-24 | 2026-11-30 | -0.73% | -3.21% |
| trend_momentum_combo | QQQ | 2026-11-24 | 2026-11-30 | +2.83% | +0.35% |
| trend_momentum_combo | SPY | 2026-11-24 | 2026-11-30 | +2.48% | +0.00% |
| inside_bar_breakout | AAPL | 2026-11-25 | 2026-11-30 | +0.11% | -4.12% |
| trend_momentum_combo | JPM | 2026-11-25 | 2026-11-30 | +3.78% | -0.44% |
| triple_ema | AAPL | 2026-11-25 | 2026-11-30 | +0.11% | -4.12% |
| inside_bar_breakout | META | 2026-11-27 | 2026-11-30 | +0.79% | -0.18% |
| keltner_reversion | META | 2026-11-27 | 2026-11-30 | +0.79% | -0.18% |
| macd_crossover | BAC | 2026-11-27 | 2026-11-30 | -1.22% | -2.19% |
| rsi_divergence | AMD | 2026-11-27 | 2026-11-30 | +1.83% | +0.86% |
| trend_momentum_combo | CVX | 2026-11-27 | 2026-11-30 | -0.54% | -1.51% |
| trend_momentum_combo | XOM | 2026-11-27 | 2026-11-30 | +1.08% | +0.11% |
| ema_crossover | TSLA | 2026-11-30 | 2026-11-30 | -0.36% | -0.51% |
| high52_breakout | AAPL | 2026-11-30 | 2026-11-30 | -1.42% | -1.57% |
| ichimoku_cloud | IWM | 2026-11-30 | 2026-11-30 | -0.41% | -0.56% |
| keltner_reversion | BAC | 2026-11-30 | 2026-11-30 | -0.69% | -0.84% |
| keltner_reversion | DIA | 2026-11-30 | 2026-11-30 | -0.38% | -0.53% |
| keltner_reversion | IWM | 2026-11-30 | 2026-11-30 | -0.41% | -0.56% |
| keltner_reversion | QQQ | 2026-11-30 | 2026-11-30 | +0.36% | +0.21% |
| keltner_reversion | SPY | 2026-11-30 | 2026-11-30 | +0.15% | +0.00% |
| macd_crossover | AAPL | 2026-11-30 | 2026-11-30 | -1.42% | -1.57% |
| macd_crossover | META | 2026-11-30 | 2026-11-30 | +0.42% | +0.27% |
| macd_crossover | TSLA | 2026-11-30 | 2026-11-30 | -0.36% | -0.51% |
| sma_200_trend | AMZN | 2026-11-30 | 2026-11-30 | +0.77% | +0.62% |
| sma_200_trend | META | 2026-11-30 | 2026-11-30 | +0.42% | +0.27% |
| sma_200_trend | TSLA | 2026-11-30 | 2026-11-30 | -0.36% | -0.51% |
| stochastic_cross | AMD | 2026-11-30 | 2026-11-30 | -1.59% | -1.74% |
| trend_momentum_combo | AMD | 2026-11-30 | 2026-11-30 | -1.59% | -1.74% |
| trend_momentum_combo | AMZN | 2026-11-30 | 2026-11-30 | +0.77% | +0.62% |
| triple_ema | TSLA | 2026-11-30 | 2026-11-30 | -0.36% | -0.51% |
| atr_breakout | GOOG | next session | - | n/a | n/a |
| macd_crossover | IWM | next session | - | n/a | n/a |
| macd_crossover | NVDA | next session | - | n/a | n/a |
| macd_crossover | QQQ | next session | - | n/a | n/a |
| rsi_divergence | MSFT | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
