# Pooled shadow, forward scoring

As of 2026-12-22. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 524 over 31 sessions. De-duplicated trades: 338: 259 completed, 79 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.04% | n/a | 6 |
| Excess vs the symbol's all-days control | -0.30% | n/a | 6 |
| Same, without the best 2 entry weeks | -1.02% | | |

Size: 259 completed trades (needs 60) and 6 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -1.21% |
| trend_momentum_combo | 23 | +0.78% | +1.86% |
| stochastic_cross | 22 | -0.44% | +1.00% |
| rsi_divergence | 19 | -0.65% | +0.23% |
| bollinger_bounce | 19 | +0.58% | +1.85% |
| macd_crossover | 18 | -2.23% | -1.89% |
| ichimoku_cloud | 16 | -2.25% | -2.14% |
| atr_breakout | 16 | -2.72% | -1.79% |
| mean_rev_composite | 15 | -2.11% | -0.45% |
| sma_200_trend | 12 | -2.32% | -2.89% |
| rsi_reversal | 12 | -4.46% | -2.57% |
| rsi2_pullback | 12 | +0.32% | +1.70% |
| inside_bar_breakout | 12 | +0.02% | -0.41% |
| triple_ema | 9 | -1.93% | -1.57% |
| donchian_breakout | 8 | -2.70% | -2.48% |
| ema_crossover | 8 | -1.98% | -1.51% |
| confluence | 3 | -3.42% | -1.45% |
| high52_breakout | 3 | -0.72% | +0.77% |
| adx_trend | 2 | -0.01% | +1.11% |
| bollinger_squeeze | 2 | -0.20% | -0.54% |
| volume_breakout | 2 | -0.47% | +1.74% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-22 | +12.25% | +10.76% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-22 | +3.20% | +1.71% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-22 | -1.91% | -3.41% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-22 | +3.46% | -0.22% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-22 | +2.98% | -0.70% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-22 | +7.65% | +3.97% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-22 | +2.22% | -0.77% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-22 | +6.54% | +3.55% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-22 | +4.30% | +1.31% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-22 | +2.22% | -0.77% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-22 | +0.52% | -2.47% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-22 | +7.55% | +4.57% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-22 | +9.78% | +6.79% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-22 | +13.88% | +10.89% |
| triple_ema | META | 2026-12-14 | 2026-12-22 | +6.54% | +3.55% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-22 | +2.14% | -1.79% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-22 | +2.73% | -1.20% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-22 | +5.78% | +1.85% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-22 | +6.82% | +1.50% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-22 | +3.25% | -2.07% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-22 | +5.32% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-22 | -1.95% | -3.59% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-22 | +0.65% | -0.99% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-22 | +1.64% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-22 | +2.97% | +1.33% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-22 | +5.00% | +3.36% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-22 | +4.33% | +2.69% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-22 | +4.61% | +2.97% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-22 | +0.63% | -1.01% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-22 | +4.09% | +2.45% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-22 | +0.45% | -1.19% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-22 | -1.95% | -3.59% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-22 | +1.64% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-22 | +4.48% | +2.84% |
| macd_crossover | GS | 2026-12-18 | 2026-12-22 | -0.80% | -2.44% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-22 | -1.95% | -3.59% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-22 | +0.65% | -0.99% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-22 | +2.97% | +1.33% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-22 | +5.00% | +3.36% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-22 | +4.33% | +2.69% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-22 | +2.97% | +1.33% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-22 | +0.63% | -1.01% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-22 | +5.00% | +3.36% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-22 | +1.29% | -0.35% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-22 | +3.20% | +1.56% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-22 | +4.33% | +2.69% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-22 | +1.49% | -0.15% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-22 | +1.64% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-22 | -1.58% | -1.22% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-22 | -6.09% | -5.73% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-22 | -6.09% | -5.73% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-22 | -2.35% | -1.99% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-22 | +1.59% | +1.95% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-22 | +0.10% | +0.46% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-22 | -0.36% | +0.00% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-22 | +1.86% | +2.21% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-22 | -0.15% | +0.21% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-22 | -1.39% | -1.03% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-22 | -0.36% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-22 | +3.34% | +3.70% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-22 | -0.36% | +0.00% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-22 | -2.35% | -1.99% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-22 | +3.34% | +3.70% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-22 | +2.38% | +2.74% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-22 | +0.79% | +0.82% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-22 | -0.15% | -0.12% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-22 | +1.10% | +1.12% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-22 | +0.36% | +0.38% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-22 | -0.01% | +0.01% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-22 | -0.26% | -0.24% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-22 | +1.26% | +1.29% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-22 | +0.79% | +0.82% |
| ema_crossover | TSLA | next session | - | n/a | n/a |
| macd_crossover | CVX | next session | - | n/a | n/a |
| macd_crossover | DIA | next session | - | n/a | n/a |
| macd_crossover | IWM | next session | - | n/a | n/a |
| macd_crossover | JPM | next session | - | n/a | n/a |
| macd_crossover | XOM | next session | - | n/a | n/a |
| sma_200_trend | XOM | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
