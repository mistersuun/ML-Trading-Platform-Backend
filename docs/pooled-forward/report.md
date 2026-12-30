# Pooled shadow, forward scoring

As of 2026-12-30. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 541 over 36 sessions. De-duplicated trades: 351: 280 completed, 71 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -0.65% | n/a | 7 |
| Excess vs the symbol's all-days control | -0.31% | n/a | 7 |
| Same, without the best 2 entry weeks | -1.07% | | |

Size: 280 completed trades (needs 60) and 7 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 28 | -1.43% | -1.42% |
| rsi_divergence | 26 | +0.07% | +0.76% |
| trend_momentum_combo | 26 | +1.01% | +1.50% |
| stochastic_cross | 25 | -0.11% | +0.89% |
| bollinger_bounce | 20 | +0.51% | +1.40% |
| macd_crossover | 18 | -2.23% | -2.25% |
| ichimoku_cloud | 17 | -2.03% | -2.38% |
| mean_rev_composite | 16 | -2.03% | -0.95% |
| atr_breakout | 16 | -2.72% | -2.16% |
| rsi2_pullback | 14 | -0.06% | +0.84% |
| sma_200_trend | 12 | -2.32% | -3.41% |
| inside_bar_breakout | 12 | +0.02% | -0.44% |
| rsi_reversal | 12 | -4.46% | -3.36% |
| triple_ema | 10 | -1.58% | -1.90% |
| donchian_breakout | 8 | -2.70% | -2.82% |
| ema_crossover | 8 | -1.98% | -1.75% |
| confluence | 3 | -3.42% | -2.22% |
| high52_breakout | 3 | -0.72% | +0.79% |
| adx_trend | 2 | -0.01% | +1.21% |
| bollinger_squeeze | 2 | -0.20% | +0.02% |
| volume_breakout | 2 | -0.47% | +1.00% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| atr_breakout | NVDA | 2026-12-18 | 2026-12-30 | -0.69% | -2.46% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-30 | +0.71% | -1.05% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-30 | +1.77% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-30 | +2.50% | +0.73% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-30 | +7.43% | +5.66% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-30 | +6.39% | +4.62% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-30 | +4.23% | +2.46% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-30 | +0.99% | -0.77% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-30 | +1.31% | -0.45% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-30 | -0.73% | -2.50% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-30 | -0.69% | -2.46% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-30 | +1.77% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-30 | +3.24% | +1.48% |
| macd_crossover | GS | 2026-12-18 | 2026-12-30 | -1.81% | -3.57% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-30 | -0.69% | -2.46% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-30 | +0.71% | -1.05% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-30 | +2.50% | +0.73% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-30 | +7.43% | +5.66% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-30 | +6.39% | +4.62% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-30 | +2.50% | +0.73% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-30 | +0.99% | -0.77% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-30 | +7.43% | +5.66% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-30 | +1.53% | -0.24% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-30 | +3.93% | +2.16% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-30 | +6.39% | +4.62% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-30 | +1.83% | +0.06% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-30 | +1.77% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-30 | -1.51% | -1.28% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-30 | -6.60% | -6.36% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-30 | -6.60% | -6.36% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-30 | -3.50% | -3.27% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-30 | +1.12% | +1.36% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-30 | +0.44% | +0.67% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-30 | +0.35% | +0.59% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-30 | +1.49% | +1.72% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-30 | +0.21% | +0.45% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-30 | -4.02% | -3.79% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-30 | -0.23% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-30 | +5.74% | +5.97% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-30 | +0.35% | +0.59% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-30 | -3.50% | -3.27% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-30 | +5.74% | +5.97% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-30 | +4.41% | +4.64% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-30 | +0.42% | +0.33% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-30 | -0.09% | -0.18% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-30 | +3.44% | +3.34% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-30 | +0.59% | +0.49% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-30 | +1.97% | +1.87% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-30 | +0.45% | +0.35% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-30 | +0.07% | -0.03% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-30 | +0.42% | +0.33% |
| ema_crossover | TSLA | 2026-12-23 | 2026-12-30 | -1.02% | -1.18% |
| macd_crossover | CVX | 2026-12-23 | 2026-12-30 | +3.06% | +2.91% |
| macd_crossover | DIA | 2026-12-23 | 2026-12-30 | +0.09% | -0.07% |
| macd_crossover | IWM | 2026-12-23 | 2026-12-30 | -1.27% | -1.42% |
| macd_crossover | JPM | 2026-12-23 | 2026-12-30 | -0.09% | -0.25% |
| macd_crossover | XOM | 2026-12-23 | 2026-12-30 | +2.53% | +2.37% |
| sma_200_trend | XOM | 2026-12-23 | 2026-12-30 | +2.53% | +2.37% |
| ichimoku_cloud | AAPL | 2026-12-24 | 2026-12-30 | -1.12% | -0.17% |
| ichimoku_cloud | SPY | 2026-12-24 | 2026-12-30 | -0.95% | +0.00% |
| trend_momentum_combo | AAPL | 2026-12-24 | 2026-12-30 | -1.12% | -0.17% |
| triple_ema | TSLA | 2026-12-24 | 2026-12-30 | -2.87% | -1.92% |
| ema_crossover | GOOG | 2026-12-28 | 2026-12-30 | -2.51% | -1.57% |
| ema_crossover | SPY | 2026-12-28 | 2026-12-30 | -0.94% | +0.00% |
| ichimoku_cloud | QQQ | 2026-12-28 | 2026-12-30 | -0.97% | -0.03% |
| inside_bar_breakout | BAC | 2026-12-28 | 2026-12-30 | -0.95% | -0.01% |
| macd_crossover | AAPL | 2026-12-28 | 2026-12-30 | -2.00% | -1.06% |
| sma_200_trend | SPY | 2026-12-28 | 2026-12-30 | -0.94% | +0.00% |
| ichimoku_cloud | CVX | 2026-12-30 | 2026-12-30 | -0.54% | +0.38% |
| rsi2_pullback | META | next session | - | n/a | n/a |
| triple_ema | QQQ | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
