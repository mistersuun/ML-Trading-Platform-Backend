# Pooled shadow, forward scoring

As of 2026-12-21. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 512 over 30 sessions. De-duplicated trades: 331: 251 completed, 80 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.38% | n/a | 5 |
| Excess vs the symbol's all-days control | -0.55% | n/a | 5 |
| Same, without the best 2 entry weeks | -1.19% | | |

Size: 251 completed trades (needs 60) and 5 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 26 | -1.61% | -1.10% |
| trend_momentum_combo | 22 | +0.93% | +1.91% |
| stochastic_cross | 20 | -0.32% | +1.11% |
| bollinger_bounce | 19 | +0.58% | +1.97% |
| macd_crossover | 18 | -2.23% | -1.76% |
| rsi_divergence | 18 | -0.56% | +0.30% |
| ichimoku_cloud | 16 | -2.25% | -2.10% |
| atr_breakout | 16 | -2.72% | -1.71% |
| mean_rev_composite | 15 | -2.11% | -0.29% |
| sma_200_trend | 12 | -2.32% | -2.65% |
| rsi_reversal | 12 | -4.46% | -2.40% |
| rsi2_pullback | 12 | +0.32% | +1.69% |
| inside_bar_breakout | 11 | -0.34% | -0.73% |
| triple_ema | 9 | -1.93% | -1.51% |
| donchian_breakout | 7 | -4.46% | -3.34% |
| ema_crossover | 7 | -2.83% | -2.09% |
| confluence | 3 | -3.42% | -1.20% |
| high52_breakout | 3 | -0.72% | +0.67% |
| adx_trend | 2 | -0.01% | +1.07% |
| volume_breakout | 2 | -0.47% | +1.87% |
| bollinger_squeeze | 1 | +4.05% | +3.51% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-21 | -3.27% | -4.55% |
| donchian_breakout | META | 2026-12-09 | 2026-12-21 | +9.25% | +7.96% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-21 | +3.83% | +2.55% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-21 | +3.83% | +2.55% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-21 | -1.65% | -2.93% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-21 | +0.80% | -0.49% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-21 | -1.65% | -2.93% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-21 | -1.46% | -2.74% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-21 | +12.08% | +10.19% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-21 | +8.18% | +6.30% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-21 | -1.78% | -3.66% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-21 | +1.47% | -2.60% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-21 | +4.15% | +0.08% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-21 | +12.85% | +8.77% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-21 | +3.03% | -0.35% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-21 | +5.15% | +1.77% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-21 | +5.68% | +2.29% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-21 | +3.03% | -0.35% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-21 | +0.66% | -2.73% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-21 | +7.50% | +4.12% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-21 | +9.61% | +6.23% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-21 | +20.89% | +17.51% |
| triple_ema | META | 2026-12-14 | 2026-12-21 | +5.15% | +1.77% |
| rsi_divergence | DIA | 2026-12-15 | 2026-12-21 | +2.19% | -2.13% |
| stochastic_cross | AAPL | 2026-12-15 | 2026-12-21 | +2.88% | -1.45% |
| trend_momentum_combo | AMZN | 2026-12-15 | 2026-12-21 | +4.54% | +0.21% |
| keltner_reversion | AMD | 2026-12-16 | 2026-12-21 | +13.40% | +7.68% |
| rsi_divergence | IWM | 2026-12-16 | 2026-12-21 | +4.03% | -1.69% |
| rsi_divergence | SPY | 2026-12-16 | 2026-12-21 | +5.72% | +0.00% |
| atr_breakout | NVDA | 2026-12-18 | 2026-12-21 | +2.78% | +0.75% |
| atr_breakout | QQQ | 2026-12-18 | 2026-12-21 | +1.97% | -0.06% |
| atr_breakout | SPY | 2026-12-18 | 2026-12-21 | +2.03% | +0.00% |
| bollinger_bounce | AAPL | 2026-12-18 | 2026-12-21 | +3.11% | +1.08% |
| bollinger_bounce | CVX | 2026-12-18 | 2026-12-21 | +2.98% | +0.95% |
| bollinger_bounce | XOM | 2026-12-18 | 2026-12-21 | +2.51% | +0.48% |
| ichimoku_cloud | AMZN | 2026-12-18 | 2026-12-21 | +3.38% | +1.35% |
| keltner_reversion | BAC | 2026-12-18 | 2026-12-21 | +1.43% | -0.60% |
| keltner_reversion | GOOG | 2026-12-18 | 2026-12-21 | +4.04% | +2.01% |
| keltner_reversion | IWM | 2026-12-18 | 2026-12-21 | +1.21% | -0.81% |
| keltner_reversion | NVDA | 2026-12-18 | 2026-12-21 | +2.78% | +0.75% |
| keltner_reversion | SPY | 2026-12-18 | 2026-12-21 | +2.03% | +0.00% |
| keltner_reversion | TSLA | 2026-12-18 | 2026-12-21 | +4.31% | +2.28% |
| macd_crossover | GS | 2026-12-18 | 2026-12-21 | +0.33% | -1.70% |
| macd_crossover | NVDA | 2026-12-18 | 2026-12-21 | +2.78% | +0.75% |
| macd_crossover | QQQ | 2026-12-18 | 2026-12-21 | +1.97% | -0.06% |
| mean_rev_composite | AAPL | 2026-12-18 | 2026-12-21 | +3.11% | +1.08% |
| mean_rev_composite | CVX | 2026-12-18 | 2026-12-21 | +2.98% | +0.95% |
| mean_rev_composite | XOM | 2026-12-18 | 2026-12-21 | +2.51% | +0.48% |
| rsi_divergence | AAPL | 2026-12-18 | 2026-12-21 | +3.11% | +1.08% |
| rsi_reversal | BAC | 2026-12-18 | 2026-12-21 | +1.43% | -0.60% |
| rsi_reversal | CVX | 2026-12-18 | 2026-12-21 | +2.98% | +0.95% |
| rsi_reversal | JPM | 2026-12-18 | 2026-12-21 | +0.77% | -1.25% |
| rsi_reversal | MSFT | 2026-12-18 | 2026-12-21 | +3.16% | +1.13% |
| rsi_reversal | XOM | 2026-12-18 | 2026-12-21 | +2.51% | +0.48% |
| trend_momentum_combo | DIA | 2026-12-18 | 2026-12-21 | +1.54% | -0.49% |
| trend_momentum_combo | SPY | 2026-12-18 | 2026-12-21 | +2.03% | +0.00% |
| donchian_breakout | QQQ | 2026-12-21 | 2026-12-21 | -0.28% | -0.30% |
| ema_crossover | AMD | 2026-12-21 | 2026-12-21 | -0.30% | -0.32% |
| ichimoku_cloud | AMD | 2026-12-21 | 2026-12-21 | -0.30% | -0.32% |
| ichimoku_cloud | TSLA | 2026-12-21 | 2026-12-21 | -2.50% | -2.53% |
| keltner_reversion | AAPL | 2026-12-21 | 2026-12-21 | +1.73% | +1.71% |
| keltner_reversion | DIA | 2026-12-21 | 2026-12-21 | +0.16% | +0.13% |
| keltner_reversion | MSFT | 2026-12-21 | 2026-12-21 | -0.39% | -0.41% |
| macd_crossover | AMZN | 2026-12-21 | 2026-12-21 | +0.66% | +0.64% |
| macd_crossover | BAC | 2026-12-21 | 2026-12-21 | +0.64% | +0.62% |
| macd_crossover | GOOG | 2026-12-21 | 2026-12-21 | -1.44% | -1.46% |
| macd_crossover | SPY | 2026-12-21 | 2026-12-21 | +0.02% | +0.00% |
| sma_200_trend | CVX | 2026-12-21 | 2026-12-21 | +1.35% | +1.33% |
| sma_200_trend | MSFT | 2026-12-21 | 2026-12-21 | -0.39% | -0.41% |
| sma_200_trend | TSLA | 2026-12-21 | 2026-12-21 | -2.50% | -2.53% |
| trend_momentum_combo | CVX | 2026-12-21 | 2026-12-21 | +1.35% | +1.33% |
| trend_momentum_combo | XOM | 2026-12-21 | 2026-12-21 | +0.59% | +0.57% |
| donchian_breakout | AMZN | next session | - | n/a | n/a |
| ema_crossover | QQQ | next session | - | n/a | n/a |
| keltner_reversion | CVX | next session | - | n/a | n/a |
| keltner_reversion | JPM | next session | - | n/a | n/a |
| keltner_reversion | XOM | next session | - | n/a | n/a |
| macd_crossover | MSFT | next session | - | n/a | n/a |
| macd_crossover | TSLA | next session | - | n/a | n/a |
| triple_ema | AMZN | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
