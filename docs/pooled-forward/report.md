# Pooled shadow, forward scoring

As of 2026-12-11. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 433 over 25 sessions. De-duplicated trades: 272: 229 completed, 43 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.34% | n/a | 5 |
| Excess vs the symbol's all-days control | -0.67% | n/a | 5 |
| Same, without the best 2 entry weeks | -1.41% | | |

Size: 229 completed trades (needs 60) and 5 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 22 | -0.84% | -0.76% |
| trend_momentum_combo | 22 | +0.93% | +2.25% |
| stochastic_cross | 20 | -0.32% | +1.29% |
| bollinger_bounce | 19 | +0.58% | +2.08% |
| rsi_divergence | 16 | -0.18% | +0.48% |
| mean_rev_composite | 15 | -2.11% | +0.31% |
| atr_breakout | 15 | -2.59% | -1.40% |
| ichimoku_cloud | 14 | -2.58% | -2.53% |
| rsi_reversal | 12 | -4.46% | -1.88% |
| rsi2_pullback | 11 | +0.56% | +0.79% |
| macd_crossover | 11 | -3.16% | -3.17% |
| inside_bar_breakout | 10 | -0.66% | -0.62% |
| sma_200_trend | 10 | -2.78% | -2.10% |
| triple_ema | 8 | -2.32% | -2.32% |
| ema_crossover | 7 | -2.83% | -2.35% |
| donchian_breakout | 6 | -4.16% | -2.18% |
| confluence | 3 | -3.42% | +0.11% |
| high52_breakout | 3 | -0.72% | +0.22% |
| adx_trend | 2 | -0.01% | +0.84% |
| volume_breakout | 2 | -0.47% | +2.50% |
| bollinger_squeeze | 1 | +4.05% | +2.57% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| atr_breakout | GOOG | 2026-12-01 | 2026-12-11 | -9.05% | -4.94% |
| macd_crossover | IWM | 2026-12-01 | 2026-12-11 | -3.99% | +0.12% |
| macd_crossover | NVDA | 2026-12-01 | 2026-12-11 | -18.79% | -14.68% |
| macd_crossover | QQQ | 2026-12-01 | 2026-12-11 | -3.14% | +0.97% |
| rsi_divergence | MSFT | 2026-12-01 | 2026-12-11 | -9.17% | -5.06% |
| donchian_breakout | TSLA | 2026-12-02 | 2026-12-11 | -16.86% | -12.44% |
| ichimoku_cloud | DIA | 2026-12-02 | 2026-12-11 | -3.89% | +0.53% |
| ichimoku_cloud | SPY | 2026-12-02 | 2026-12-11 | -4.42% | +0.00% |
| keltner_reversion | AMD | 2026-12-02 | 2026-12-11 | -7.42% | -2.99% |
| keltner_reversion | GS | 2026-12-02 | 2026-12-11 | -5.65% | -1.23% |
| keltner_reversion | NVDA | 2026-12-02 | 2026-12-11 | -16.71% | -12.29% |
| keltner_reversion | XOM | 2026-12-02 | 2026-12-11 | -7.62% | -3.20% |
| macd_crossover | DIA | 2026-12-02 | 2026-12-11 | -3.89% | +0.53% |
| macd_crossover | SPY | 2026-12-02 | 2026-12-11 | -4.42% | +0.00% |
| sma_200_trend | DIA | 2026-12-02 | 2026-12-11 | -3.89% | +0.53% |
| sma_200_trend | SPY | 2026-12-02 | 2026-12-11 | -4.42% | +0.00% |
| triple_ema | AMZN | 2026-12-02 | 2026-12-11 | -4.75% | -0.33% |
| inside_bar_breakout | QQQ | 2026-12-04 | 2026-12-11 | -3.05% | +0.87% |
| macd_crossover | AMD | 2026-12-04 | 2026-12-11 | -9.56% | -5.64% |
| macd_crossover | GS | 2026-12-04 | 2026-12-11 | -5.43% | -1.50% |
| rsi2_pullback | MSFT | 2026-12-04 | 2026-12-11 | -4.01% | -0.08% |
| rsi_divergence | BAC | 2026-12-04 | 2026-12-11 | -4.19% | -0.26% |
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-11 | -4.22% | -1.87% |
| donchian_breakout | META | 2026-12-09 | 2026-12-11 | +3.93% | +6.28% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-11 | -2.80% | -0.46% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-11 | -2.80% | -0.46% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-11 | -2.63% | -0.28% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-11 | -2.58% | -0.23% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-11 | -2.63% | -0.28% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-11 | -5.51% | -3.16% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-11 | -0.05% | +1.71% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-11 | -2.46% | -0.69% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-11 | -2.74% | -0.98% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-11 | -1.42% | -1.77% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-11 | +0.57% | +0.23% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-11 | +1.74% | +1.39% |
| bollinger_bounce | BAC | next session | - | n/a | n/a |
| ichimoku_cloud | META | next session | - | n/a | n/a |
| mean_rev_composite | BAC | next session | - | n/a | n/a |
| rsi2_pullback | AAPL | next session | - | n/a | n/a |
| rsi_divergence | GOOG | next session | - | n/a | n/a |
| stochastic_cross | TSLA | next session | - | n/a | n/a |
| triple_ema | META | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
