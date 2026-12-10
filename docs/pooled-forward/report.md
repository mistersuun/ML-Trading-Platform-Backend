# Pooled shadow, forward scoring

As of 2026-12-10. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 422 over 24 sessions. De-duplicated trades: 265: 211 completed, 54 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.25% | n/a | 4 |
| Excess vs the symbol's all-days control | -0.29% | n/a | 4 |
| Same, without the best 2 entry weeks | -1.00% | | |

Size: 211 completed trades (needs 60) and 4 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| trend_momentum_combo | 20 | +0.93% | +2.13% |
| stochastic_cross | 19 | -0.34% | +1.08% |
| bollinger_bounce | 19 | +0.58% | +1.99% |
| keltner_reversion | 17 | -0.85% | -0.87% |
| rsi_divergence | 16 | -0.18% | +0.48% |
| mean_rev_composite | 15 | -2.11% | +0.37% |
| atr_breakout | 15 | -2.59% | -1.48% |
| ichimoku_cloud | 13 | -2.72% | -2.83% |
| rsi_reversal | 12 | -4.46% | -1.85% |
| rsi2_pullback | 11 | +0.56% | +0.57% |
| inside_bar_breakout | 10 | -0.66% | -0.51% |
| macd_crossover | 8 | -4.06% | -3.06% |
| triple_ema | 7 | -0.88% | -0.67% |
| sma_200_trend | 7 | -4.23% | -2.35% |
| donchian_breakout | 6 | -4.16% | -2.18% |
| ema_crossover | 6 | -1.24% | -0.34% |
| confluence | 3 | -3.42% | +0.23% |
| high52_breakout | 2 | +0.02% | +2.01% |
| adx_trend | 2 | -0.01% | +0.76% |
| volume_breakout | 2 | -0.47% | +2.50% |
| bollinger_squeeze | 1 | +4.05% | +2.35% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| ema_crossover | TSLA | 2026-11-30 | 2026-12-10 | -16.22% | -12.35% |
| high52_breakout | AAPL | 2026-11-30 | 2026-12-10 | -4.92% | -1.05% |
| ichimoku_cloud | IWM | 2026-11-30 | 2026-12-10 | -3.86% | +0.02% |
| keltner_reversion | BAC | 2026-11-30 | 2026-12-10 | -7.47% | -3.60% |
| keltner_reversion | DIA | 2026-11-30 | 2026-12-10 | -3.49% | +0.38% |
| keltner_reversion | IWM | 2026-11-30 | 2026-12-10 | -3.86% | +0.02% |
| keltner_reversion | QQQ | 2026-11-30 | 2026-12-10 | -3.54% | +0.34% |
| keltner_reversion | SPY | 2026-11-30 | 2026-12-10 | -3.87% | +0.00% |
| macd_crossover | AAPL | 2026-11-30 | 2026-12-10 | -4.92% | -1.05% |
| macd_crossover | META | 2026-11-30 | 2026-12-10 | +2.93% | +6.81% |
| macd_crossover | TSLA | 2026-11-30 | 2026-12-10 | -16.22% | -12.35% |
| sma_200_trend | AMZN | 2026-11-30 | 2026-12-10 | -2.68% | +1.19% |
| sma_200_trend | META | 2026-11-30 | 2026-12-10 | +2.93% | +6.81% |
| sma_200_trend | TSLA | 2026-11-30 | 2026-12-10 | -16.22% | -12.35% |
| stochastic_cross | AMD | 2026-11-30 | 2026-12-10 | -6.27% | -2.39% |
| trend_momentum_combo | AMD | 2026-11-30 | 2026-12-10 | -6.27% | -2.39% |
| trend_momentum_combo | AMZN | 2026-11-30 | 2026-12-10 | -2.68% | +1.19% |
| triple_ema | TSLA | 2026-11-30 | 2026-12-10 | -16.22% | -12.35% |
| atr_breakout | GOOG | 2026-12-01 | 2026-12-10 | -7.83% | -3.48% |
| macd_crossover | IWM | 2026-12-01 | 2026-12-10 | -3.67% | +0.68% |
| macd_crossover | NVDA | 2026-12-01 | 2026-12-10 | -20.04% | -15.69% |
| macd_crossover | QQQ | 2026-12-01 | 2026-12-10 | -4.35% | +0.00% |
| rsi_divergence | MSFT | 2026-12-01 | 2026-12-10 | -8.82% | -4.46% |
| donchian_breakout | TSLA | 2026-12-02 | 2026-12-10 | -17.17% | -12.51% |
| ichimoku_cloud | DIA | 2026-12-02 | 2026-12-10 | -3.62% | +1.04% |
| ichimoku_cloud | SPY | 2026-12-02 | 2026-12-10 | -4.67% | +0.00% |
| keltner_reversion | AMD | 2026-12-02 | 2026-12-10 | -10.24% | -5.58% |
| keltner_reversion | GS | 2026-12-02 | 2026-12-10 | -5.88% | -1.21% |
| keltner_reversion | NVDA | 2026-12-02 | 2026-12-10 | -17.99% | -13.33% |
| keltner_reversion | XOM | 2026-12-02 | 2026-12-10 | -2.49% | +2.18% |
| macd_crossover | DIA | 2026-12-02 | 2026-12-10 | -3.62% | +1.04% |
| macd_crossover | SPY | 2026-12-02 | 2026-12-10 | -4.67% | +0.00% |
| sma_200_trend | DIA | 2026-12-02 | 2026-12-10 | -3.62% | +1.04% |
| sma_200_trend | SPY | 2026-12-02 | 2026-12-10 | -4.67% | +0.00% |
| triple_ema | AMZN | 2026-12-02 | 2026-12-10 | -5.70% | -1.03% |
| inside_bar_breakout | QQQ | 2026-12-04 | 2026-12-10 | -4.26% | -0.09% |
| macd_crossover | AMD | 2026-12-04 | 2026-12-10 | -12.32% | -8.15% |
| macd_crossover | GS | 2026-12-04 | 2026-12-10 | -5.65% | -1.48% |
| rsi2_pullback | MSFT | 2026-12-04 | 2026-12-10 | -3.64% | +0.53% |
| rsi_divergence | BAC | 2026-12-04 | 2026-12-10 | -4.21% | -0.04% |
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-10 | -3.43% | -0.84% |
| donchian_breakout | META | 2026-12-09 | 2026-12-10 | -1.81% | +0.78% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-10 | -3.77% | -1.17% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-10 | -3.77% | -1.17% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-10 | -2.54% | +0.06% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-10 | -2.60% | -0.01% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-10 | -2.54% | +0.06% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-10 | -5.14% | -2.55% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-10 | -0.42% | +1.59% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-10 | -3.95% | -1.94% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-10 | -1.94% | +0.07% |
| rsi2_pullback | CVX | next session | - | n/a | n/a |
| rsi_divergence | GS | next session | - | n/a | n/a |
| rsi_divergence | NVDA | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
