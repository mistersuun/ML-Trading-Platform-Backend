# Pooled shadow, forward scoring

As of 2026-12-08. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 409 over 22 sessions. De-duplicated trades: 258: 202 completed, 56 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.32% | n/a | 4 |
| Excess vs the symbol's all-days control | -0.30% | n/a | 4 |
| Same, without the best 2 entry weeks | -1.07% | | |

Size: 202 completed trades (needs 60) and 4 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| bollinger_bounce | 19 | +0.58% | +1.88% |
| stochastic_cross | 19 | -0.34% | +1.20% |
| trend_momentum_combo | 17 | +0.93% | +2.41% |
| keltner_reversion | 16 | -1.29% | -1.22% |
| atr_breakout | 15 | -2.59% | -1.59% |
| rsi_divergence | 15 | -0.19% | +0.21% |
| mean_rev_composite | 15 | -2.11% | +0.51% |
| ichimoku_cloud | 13 | -2.72% | -3.07% |
| rsi_reversal | 12 | -4.46% | -1.73% |
| rsi2_pullback | 11 | +0.56% | +0.32% |
| inside_bar_breakout | 8 | -1.16% | -0.17% |
| macd_crossover | 7 | -3.92% | -2.84% |
| sma_200_trend | 7 | -4.23% | -2.10% |
| triple_ema | 6 | -0.42% | -0.28% |
| ema_crossover | 6 | -1.24% | -0.53% |
| donchian_breakout | 6 | -4.16% | -2.05% |
| confluence | 3 | -3.42% | +0.77% |
| high52_breakout | 2 | +0.02% | +1.52% |
| adx_trend | 2 | -0.01% | +0.54% |
| volume_breakout | 2 | -0.47% | +2.50% |
| bollinger_squeeze | 1 | +4.05% | +1.77% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| inside_bar_breakout | AAPL | 2026-11-25 | 2026-12-08 | +0.12% | -2.89% |
| trend_momentum_combo | JPM | 2026-11-25 | 2026-12-08 | +0.31% | -2.70% |
| triple_ema | AAPL | 2026-11-25 | 2026-12-08 | +0.12% | -2.89% |
| inside_bar_breakout | META | 2026-11-27 | 2026-12-08 | +5.11% | +5.32% |
| keltner_reversion | META | 2026-11-27 | 2026-12-08 | +5.11% | +5.32% |
| macd_crossover | BAC | 2026-11-27 | 2026-12-08 | -5.48% | -5.28% |
| rsi_divergence | AMD | 2026-11-27 | 2026-12-08 | -0.27% | -0.06% |
| trend_momentum_combo | CVX | 2026-11-27 | 2026-12-08 | -0.32% | -0.12% |
| trend_momentum_combo | XOM | 2026-11-27 | 2026-12-08 | +1.86% | +2.07% |
| ema_crossover | TSLA | 2026-11-30 | 2026-12-08 | -12.17% | -11.15% |
| high52_breakout | AAPL | 2026-11-30 | 2026-12-08 | -1.41% | -0.39% |
| ichimoku_cloud | IWM | 2026-11-30 | 2026-12-08 | -1.54% | -0.52% |
| keltner_reversion | BAC | 2026-11-30 | 2026-12-08 | -4.98% | -3.96% |
| keltner_reversion | DIA | 2026-11-30 | 2026-12-08 | -0.37% | +0.66% |
| keltner_reversion | IWM | 2026-11-30 | 2026-12-08 | -1.54% | -0.52% |
| keltner_reversion | QQQ | 2026-11-30 | 2026-12-08 | -0.92% | +0.10% |
| keltner_reversion | SPY | 2026-11-30 | 2026-12-08 | -1.02% | +0.00% |
| macd_crossover | AAPL | 2026-11-30 | 2026-12-08 | -1.41% | -0.39% |
| macd_crossover | META | 2026-11-30 | 2026-12-08 | +4.72% | +5.75% |
| macd_crossover | TSLA | 2026-11-30 | 2026-12-08 | -12.17% | -11.15% |
| sma_200_trend | AMZN | 2026-11-30 | 2026-12-08 | +1.04% | +2.06% |
| sma_200_trend | META | 2026-11-30 | 2026-12-08 | +4.72% | +5.75% |
| sma_200_trend | TSLA | 2026-11-30 | 2026-12-08 | -12.17% | -11.15% |
| stochastic_cross | AMD | 2026-11-30 | 2026-12-08 | -3.62% | -2.60% |
| trend_momentum_combo | AMD | 2026-11-30 | 2026-12-08 | -3.62% | -2.60% |
| trend_momentum_combo | AMZN | 2026-11-30 | 2026-12-08 | +1.04% | +2.06% |
| triple_ema | TSLA | 2026-11-30 | 2026-12-08 | -12.17% | -11.15% |
| atr_breakout | GOOG | 2026-12-01 | 2026-12-08 | -3.81% | -2.29% |
| macd_crossover | IWM | 2026-12-01 | 2026-12-08 | -1.35% | +0.17% |
| macd_crossover | NVDA | 2026-12-01 | 2026-12-08 | -17.31% | -15.79% |
| macd_crossover | QQQ | 2026-12-01 | 2026-12-08 | -1.76% | -0.24% |
| rsi_divergence | MSFT | 2026-12-01 | 2026-12-08 | -1.53% | -0.02% |
| donchian_breakout | TSLA | 2026-12-02 | 2026-12-08 | -13.17% | -11.33% |
| ichimoku_cloud | DIA | 2026-12-02 | 2026-12-08 | -0.50% | +1.34% |
| ichimoku_cloud | SPY | 2026-12-02 | 2026-12-08 | -1.84% | +0.00% |
| keltner_reversion | AMD | 2026-12-02 | 2026-12-08 | -7.71% | -5.87% |
| keltner_reversion | GS | 2026-12-02 | 2026-12-08 | -4.02% | -2.18% |
| keltner_reversion | NVDA | 2026-12-02 | 2026-12-08 | -15.19% | -13.35% |
| keltner_reversion | XOM | 2026-12-02 | 2026-12-08 | -1.44% | +0.40% |
| macd_crossover | DIA | 2026-12-02 | 2026-12-08 | -0.50% | +1.34% |
| macd_crossover | SPY | 2026-12-02 | 2026-12-08 | -1.84% | +0.00% |
| sma_200_trend | DIA | 2026-12-02 | 2026-12-08 | -0.50% | +1.34% |
| sma_200_trend | SPY | 2026-12-02 | 2026-12-08 | -1.84% | +0.00% |
| triple_ema | AMZN | 2026-12-02 | 2026-12-08 | -2.10% | -0.26% |
| inside_bar_breakout | QQQ | 2026-12-04 | 2026-12-08 | -1.67% | -0.34% |
| macd_crossover | AMD | 2026-12-04 | 2026-12-08 | -9.85% | -8.52% |
| macd_crossover | GS | 2026-12-04 | 2026-12-08 | -3.79% | -2.46% |
| rsi2_pullback | MSFT | 2026-12-04 | 2026-12-08 | +4.06% | +5.39% |
| rsi_divergence | BAC | 2026-12-04 | 2026-12-08 | -1.63% | -0.30% |
| bollinger_squeeze | AAPL | next session | - | n/a | n/a |
| donchian_breakout | META | next session | - | n/a | n/a |
| ema_crossover | AMZN | next session | - | n/a | n/a |
| inside_bar_breakout | AMZN | next session | - | n/a | n/a |
| rsi_divergence | JPM | next session | - | n/a | n/a |
| stochastic_cross | BAC | next session | - | n/a | n/a |
| stochastic_cross | JPM | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
