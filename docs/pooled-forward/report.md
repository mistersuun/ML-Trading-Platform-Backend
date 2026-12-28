# Pooled shadow, forward scoring

As of 2026-12-28. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 538 over 34 sessions. De-duplicated trades: 348: 274 completed, 74 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -0.49% | n/a | 7 |
| Excess vs the symbol's all-days control | -0.10% | n/a | 7 |
| Same, without the best 2 entry weeks | -0.91% | | |

Size: 274 completed trades (needs 60) and 7 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 27 | -1.50% | -1.40% |
| trend_momentum_combo | 25 | +1.01% | +1.76% |
| stochastic_cross | 24 | -0.04% | +1.23% |
| rsi_divergence | 23 | +0.31% | +1.17% |
| bollinger_bounce | 20 | +0.51% | +1.52% |
| macd_crossover | 18 | -2.23% | -2.18% |
| ichimoku_cloud | 17 | -2.03% | -2.37% |
| mean_rev_composite | 16 | -2.03% | -0.73% |
| atr_breakout | 16 | -2.72% | -2.05% |
| rsi2_pullback | 14 | -0.06% | +1.05% |
| sma_200_trend | 12 | -2.32% | -3.38% |
| inside_bar_breakout | 12 | +0.02% | -0.47% |
| rsi_reversal | 12 | -4.46% | -3.10% |
| triple_ema | 10 | -1.58% | -1.92% |
| donchian_breakout | 8 | -2.70% | -2.77% |
| ema_crossover | 8 | -1.98% | -1.77% |
| confluence | 3 | -3.42% | -2.01% |
| high52_breakout | 3 | -0.72% | +0.87% |
| adx_trend | 2 | -0.01% | +1.21% |
| bollinger_squeeze | 2 | -0.20% | -0.08% |
| volume_breakout | 2 | -0.47% | +1.26% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| rsi_divergence | DIA | 2026-12-15 | 2026-12-28 | +3.57% | -1.77% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-28 | +3.40% | -1.94% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-28 | +6.25% | +0.91% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-28 | +8.73% | +1.98% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-28 | +3.88% | -2.87% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-28 | +6.75% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-28 | +3.07% | +0.06% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-28 | +2.07% | -0.94% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-28 | +3.02% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-28 | +3.64% | +0.62% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-28 | +7.48% | +4.46% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-28 | +6.12% | +3.10% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-28 | +5.07% | +2.05% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-28 | +2.14% | -0.88% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-28 | +4.00% | +0.98% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-28 | +1.07% | -1.95% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-28 | +3.07% | +0.06% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-28 | +3.02% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-28 | +2.79% | -0.23% |
| macd_crossover | GS | 2026-12-18 | 2026-12-28 | -0.08% | -3.10% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-28 | +3.07% | +0.06% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-28 | +2.07% | -0.94% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-28 | +3.64% | +0.62% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-28 | +7.48% | +4.46% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-28 | +6.12% | +3.10% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-28 | +3.64% | +0.62% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-28 | +2.14% | -0.88% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-28 | +7.48% | +4.46% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-28 | +2.58% | -0.44% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-28 | +4.28% | +1.26% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-28 | +6.12% | +3.10% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-28 | +2.91% | -0.11% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-28 | +3.02% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-28 | -0.18% | -1.17% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-28 | -4.41% | -5.40% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-28 | -4.41% | -5.40% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-28 | -3.93% | -4.92% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-28 | +2.25% | +1.26% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-28 | +1.50% | +0.51% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-28 | +0.69% | -0.30% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-28 | +2.31% | +1.31% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-28 | +1.35% | +0.36% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-28 | -1.48% | -2.47% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-28 | +0.99% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-28 | +5.78% | +4.79% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-28 | +0.69% | -0.30% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-28 | -3.93% | -4.92% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-28 | +5.78% | +4.79% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-28 | +4.14% | +3.15% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-28 | +1.24% | -0.09% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-28 | +1.26% | -0.06% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-28 | +3.48% | +2.16% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-28 | +1.64% | +0.31% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-28 | +1.71% | +0.38% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-28 | +0.78% | -0.54% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-28 | -0.37% | -1.70% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-28 | +1.24% | -0.09% |
| ema_crossover | TSLA | 2026-12-23 | 2026-12-28 | -1.46% | -2.84% |
| macd_crossover | CVX | 2026-12-23 | 2026-12-28 | +3.10% | +1.72% |
| macd_crossover | DIA | 2026-12-23 | 2026-12-28 | +1.15% | -0.24% |
| macd_crossover | IWM | 2026-12-23 | 2026-12-28 | +0.52% | -0.86% |
| macd_crossover | JPM | 2026-12-23 | 2026-12-28 | +0.95% | -0.44% |
| macd_crossover | XOM | 2026-12-23 | 2026-12-28 | +2.27% | +0.88% |
| sma_200_trend | XOM | 2026-12-23 | 2026-12-28 | +2.27% | +0.88% |
| ichimoku_cloud | AAPL | 2026-12-24 | 2026-12-28 | -0.02% | -0.29% |
| ichimoku_cloud | SPY | 2026-12-24 | 2026-12-28 | +0.26% | +0.00% |
| trend_momentum_combo | AAPL | 2026-12-24 | 2026-12-28 | -0.02% | -0.29% |
| triple_ema | TSLA | 2026-12-24 | 2026-12-28 | -3.30% | -3.57% |
| ema_crossover | GOOG | 2026-12-28 | 2026-12-28 | +0.07% | -0.21% |
| ema_crossover | SPY | 2026-12-28 | 2026-12-28 | +0.28% | +0.00% |
| ichimoku_cloud | QQQ | 2026-12-28 | 2026-12-28 | +0.37% | +0.09% |
| inside_bar_breakout | BAC | 2026-12-28 | 2026-12-28 | +0.17% | -0.11% |
| macd_crossover | AAPL | 2026-12-28 | 2026-12-28 | -0.91% | -1.19% |
| sma_200_trend | SPY | 2026-12-28 | 2026-12-28 | +0.28% | +0.00% |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
