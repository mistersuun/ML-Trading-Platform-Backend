# Pooled shadow, forward scoring

As of 2026-12-17. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 476 over 28 sessions. De-duplicated trades: 306: 251 completed, 55 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.38% | n/a | 5 |
| Excess vs the symbol's all-days control | -0.33% | n/a | 5 |
| Same, without the best 2 entry weeks | -0.88% | | |

Size: 251 completed trades (needs 60) and 5 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -0.83% |
| trend_momentum_combo | 22 | +0.93% | +2.14% |
| stochastic_cross | 20 | -0.32% | +1.32% |
| bollinger_bounce | 19 | +0.58% | +2.24% |
| macd_crossover | 18 | -2.23% | -1.42% |
| rsi_divergence | 18 | -0.56% | +0.55% |
| ichimoku_cloud | 16 | -2.25% | -2.03% |
| atr_breakout | 16 | -2.72% | -1.50% |
| mean_rev_composite | 15 | -2.11% | +0.14% |
| sma_200_trend | 12 | -2.32% | -2.04% |
| rsi_reversal | 12 | -4.46% | -1.92% |
| rsi2_pullback | 12 | +0.32% | +1.57% |
| inside_bar_breakout | 11 | -0.34% | -0.59% |
| triple_ema | 9 | -1.93% | -1.45% |
| donchian_breakout | 7 | -4.46% | -3.05% |
| ema_crossover | 7 | -2.83% | -1.91% |
| confluence | 3 | -3.42% | -0.48% |
| high52_breakout | 3 | -0.72% | +0.52% |
| adx_trend | 2 | -0.01% | +0.98% |
| volume_breakout | 2 | -0.47% | +2.14% |
| bollinger_squeeze | 1 | +4.05% | +3.12% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-17 | -7.02% | -6.60% |
| donchian_breakout | META | 2026-12-09 | 2026-12-17 | +6.42% | +6.85% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-17 | -0.09% | +0.33% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-17 | -0.09% | +0.33% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-17 | -3.27% | -2.84% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-17 | -0.90% | -0.48% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-17 | -3.27% | -2.84% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-17 | -5.66% | -5.23% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-17 | +7.64% | +7.47% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-17 | +5.38% | +5.21% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-17 | -5.59% | -5.76% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-17 | -2.28% | -4.60% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-17 | +3.36% | +1.05% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-17 | +9.92% | +7.60% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-17 | +1.30% | -0.34% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-17 | +2.43% | +0.79% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-17 | +4.02% | +2.38% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-17 | +1.30% | -0.34% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-17 | -3.25% | -4.89% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-17 | +3.52% | +1.88% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-17 | +5.27% | +3.63% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-17 | +21.43% | +19.79% |
| triple_ema | META | 2026-12-14 | 2026-12-17 | +2.43% | +0.79% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-17 | +0.73% | -1.84% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-17 | -1.12% | -3.69% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-17 | +0.59% | -1.98% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-17 | +13.90% | +9.97% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-17 | +2.99% | -0.95% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-17 | +3.94% | +0.00% |
| atr_breakout | NVDA | next session | - | n/a | n/a |
| atr_breakout | QQQ | next session | - | n/a | n/a |
| atr_breakout | SPY | next session | - | n/a | n/a |
| bollinger_bounce | AAPL | next session | - | n/a | n/a |
| bollinger_bounce | CVX | next session | - | n/a | n/a |
| bollinger_bounce | XOM | next session | - | n/a | n/a |
| ichimoku_cloud | AMZN | next session | - | n/a | n/a |
| keltner_reversion | BAC | next session | - | n/a | n/a |
| keltner_reversion | GOOG | next session | - | n/a | n/a |
| keltner_reversion | IWM | next session | - | n/a | n/a |
| keltner_reversion | NVDA | next session | - | n/a | n/a |
| keltner_reversion | SPY | next session | - | n/a | n/a |
| keltner_reversion | TSLA | next session | - | n/a | n/a |
| macd_crossover | NVDA | next session | - | n/a | n/a |
| macd_crossover | QQQ | next session | - | n/a | n/a |
| mean_rev_composite | AAPL | next session | - | n/a | n/a |
| mean_rev_composite | CVX | next session | - | n/a | n/a |
| mean_rev_composite | XOM | next session | - | n/a | n/a |
| rsi_divergence | AAPL | next session | - | n/a | n/a |
| rsi_reversal | BAC | next session | - | n/a | n/a |
| rsi_reversal | CVX | next session | - | n/a | n/a |
| rsi_reversal | JPM | next session | - | n/a | n/a |
| rsi_reversal | MSFT | next session | - | n/a | n/a |
| rsi_reversal | XOM | next session | - | n/a | n/a |
| trend_momentum_combo | DIA | next session | - | n/a | n/a |
| trend_momentum_combo | SPY | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
