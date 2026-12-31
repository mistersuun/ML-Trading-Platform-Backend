# Pooled shadow, forward scoring

As of 2026-12-31. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. **This is a pre-registered look.**

Signals recorded: 547 over 37 sessions. De-duplicated trades: 354: 280 completed, 74 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -0.65% | n/a | 7 |
| Excess vs the symbol's all-days control | -0.34% | n/a | 7 |
| Same, without the best 2 entry weeks | -1.09% | | |

Size: 280 completed trades (needs 60) and 7 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. **Status at this look: FAIL.**

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 28 | -1.43% | -1.42% |
| rsi_divergence | 26 | +0.07% | +0.72% |
| trend_momentum_combo | 26 | +1.01% | +1.44% |
| stochastic_cross | 25 | -0.11% | +0.82% |
| bollinger_bounce | 20 | +0.51% | +1.36% |
| macd_crossover | 18 | -2.23% | -2.24% |
| ichimoku_cloud | 17 | -2.03% | -2.40% |
| mean_rev_composite | 16 | -2.03% | -0.97% |
| atr_breakout | 16 | -2.72% | -2.19% |
| rsi2_pullback | 14 | -0.06% | +0.68% |
| sma_200_trend | 12 | -2.32% | -3.36% |
| inside_bar_breakout | 12 | +0.02% | -0.42% |
| rsi_reversal | 12 | -4.46% | -3.39% |
| triple_ema | 10 | -1.58% | -1.93% |
| donchian_breakout | 8 | -2.70% | -2.83% |
| ema_crossover | 8 | -1.98% | -1.78% |
| confluence | 3 | -3.42% | -2.16% |
| high52_breakout | 3 | -0.72% | +0.69% |
| adx_trend | 2 | -0.01% | +1.22% |
| bollinger_squeeze | 2 | -0.20% | -0.01% |
| volume_breakout | 2 | -0.47% | +0.84% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| atr_breakout | NVDA | 2026-12-18 | 2026-12-31 | -2.01% | -2.92% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-31 | -0.35% | -1.26% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-31 | +0.90% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-31 | +1.70% | +0.79% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-31 | +8.82% | +7.91% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-31 | +7.65% | +6.75% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-31 | +3.53% | +2.63% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-31 | +0.54% | -0.36% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-31 | +1.06% | +0.15% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-31 | -1.68% | -2.58% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-31 | -2.01% | -2.92% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-31 | +0.90% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-31 | +3.90% | +3.00% |
| macd_crossover | GS | 2026-12-18 | 2026-12-31 | -2.56% | -3.47% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-31 | -2.01% | -2.92% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-31 | -0.35% | -1.26% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-31 | +1.70% | +0.79% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-31 | +8.82% | +7.91% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-31 | +7.65% | +6.75% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-31 | +1.70% | +0.79% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-31 | +0.54% | -0.36% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-31 | +8.82% | +7.91% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-31 | +0.56% | -0.34% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-31 | +2.84% | +1.93% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-31 | +7.65% | +6.75% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-31 | +0.90% | +0.00% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-31 | +0.90% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-31 | -2.56% | -1.47% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-31 | -7.92% | -6.84% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-31 | -7.92% | -6.84% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-31 | -2.89% | -1.81% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-31 | +0.34% | +1.42% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-31 | -0.47% | +0.61% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-31 | -0.70% | +0.38% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-31 | +0.81% | +1.89% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-31 | -0.24% | +0.85% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-31 | -4.26% | -3.18% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-31 | -1.08% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-31 | +7.10% | +8.18% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-31 | -0.70% | +0.38% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-31 | -2.89% | -1.81% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-31 | +7.10% | +8.18% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-31 | +5.65% | +6.73% |
| donchian_breakout | AMZN | 2026-12-22 | 2026-12-31 | -0.25% | +0.51% |
| ema_crossover | QQQ | 2026-12-22 | 2026-12-31 | -1.15% | -0.39% |
| keltner_reversion | CVX | 2026-12-22 | 2026-12-31 | +4.78% | +5.53% |
| keltner_reversion | JPM | 2026-12-22 | 2026-12-31 | -0.37% | +0.39% |
| keltner_reversion | XOM | 2026-12-22 | 2026-12-31 | +3.18% | +3.93% |
| macd_crossover | MSFT | 2026-12-22 | 2026-12-31 | -0.61% | +0.14% |
| macd_crossover | TSLA | 2026-12-22 | 2026-12-31 | +0.70% | +1.46% |
| triple_ema | AMZN | 2026-12-22 | 2026-12-31 | -0.25% | +0.51% |
| ema_crossover | TSLA | 2026-12-23 | 2026-12-31 | -0.40% | +0.30% |
| macd_crossover | CVX | 2026-12-23 | 2026-12-31 | +4.39% | +5.09% |
| macd_crossover | DIA | 2026-12-23 | 2026-12-31 | -0.82% | -0.13% |
| macd_crossover | IWM | 2026-12-23 | 2026-12-31 | -2.21% | -1.52% |
| macd_crossover | JPM | 2026-12-23 | 2026-12-31 | -1.04% | -0.34% |
| macd_crossover | XOM | 2026-12-23 | 2026-12-31 | +3.74% | +4.44% |
| sma_200_trend | XOM | 2026-12-23 | 2026-12-31 | +3.74% | +4.44% |
| ichimoku_cloud | AAPL | 2026-12-24 | 2026-12-31 | -1.89% | -0.10% |
| ichimoku_cloud | SPY | 2026-12-24 | 2026-12-31 | -1.80% | +0.00% |
| trend_momentum_combo | AAPL | 2026-12-24 | 2026-12-31 | -1.89% | -0.10% |
| triple_ema | TSLA | 2026-12-24 | 2026-12-31 | -2.26% | -0.46% |
| ema_crossover | GOOG | 2026-12-28 | 2026-12-31 | -2.76% | -0.98% |
| ema_crossover | SPY | 2026-12-28 | 2026-12-31 | -1.78% | +0.00% |
| ichimoku_cloud | QQQ | 2026-12-28 | 2026-12-31 | -2.02% | -0.24% |
| inside_bar_breakout | BAC | 2026-12-28 | 2026-12-31 | -1.40% | +0.38% |
| macd_crossover | AAPL | 2026-12-28 | 2026-12-31 | -2.76% | -0.98% |
| sma_200_trend | SPY | 2026-12-28 | 2026-12-31 | -1.78% | +0.00% |
| ichimoku_cloud | CVX | 2026-12-30 | 2026-12-31 | +0.74% | +2.51% |
| rsi2_pullback | META | 2026-12-31 | 2026-12-31 | -0.14% | +0.53% |
| triple_ema | QQQ | 2026-12-31 | 2026-12-31 | -0.87% | -0.20% |
| rsi2_pullback | AAPL | next session | - | n/a | n/a |
| rsi2_pullback | AMD | next session | - | n/a | n/a |
| rsi2_pullback | AMZN | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
