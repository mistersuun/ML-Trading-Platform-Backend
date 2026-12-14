# Pooled shadow, forward scoring

As of 2026-12-14. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 438 over 26 sessions. De-duplicated trades: 277: 234 completed, 43 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.50% | n/a | 5 |
| Excess vs the symbol's all-days control | -0.61% | n/a | 5 |
| Same, without the best 2 entry weeks | -1.33% | | |

Size: 234 completed trades (needs 60) and 5 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| keltner_reversion | 22 | -0.84% | -0.73% |
| trend_momentum_combo | 22 | +0.93% | +2.24% |
| stochastic_cross | 20 | -0.32% | +1.36% |
| bollinger_bounce | 19 | +0.58% | +2.18% |
| rsi_divergence | 17 | -0.56% | +0.48% |
| atr_breakout | 16 | -2.72% | -1.57% |
| mean_rev_composite | 15 | -2.11% | +0.36% |
| macd_crossover | 14 | -3.59% | -2.86% |
| ichimoku_cloud | 14 | -2.58% | -2.45% |
| rsi_reversal | 12 | -4.46% | -1.77% |
| rsi2_pullback | 11 | +0.56% | +0.93% |
| inside_bar_breakout | 10 | -0.66% | -0.72% |
| sma_200_trend | 10 | -2.78% | -2.07% |
| triple_ema | 8 | -2.32% | -2.17% |
| ema_crossover | 7 | -2.83% | -2.23% |
| donchian_breakout | 6 | -4.16% | -2.22% |
| confluence | 3 | -3.42% | +0.08% |
| high52_breakout | 3 | -0.72% | +0.29% |
| adx_trend | 2 | -0.01% | +0.92% |
| volume_breakout | 2 | -0.47% | +2.39% |
| bollinger_squeeze | 1 | +4.05% | +2.65% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| donchian_breakout | TSLA | 2026-12-02 | 2026-12-14 | -13.67% | -8.19% |
| ichimoku_cloud | DIA | 2026-12-02 | 2026-12-14 | -4.85% | +0.64% |
| ichimoku_cloud | SPY | 2026-12-02 | 2026-12-14 | -5.49% | +0.00% |
| keltner_reversion | AMD | 2026-12-02 | 2026-12-14 | -10.01% | -4.52% |
| keltner_reversion | GS | 2026-12-02 | 2026-12-14 | -7.34% | -1.85% |
| keltner_reversion | NVDA | 2026-12-02 | 2026-12-14 | -19.27% | -13.78% |
| keltner_reversion | XOM | 2026-12-02 | 2026-12-14 | -8.41% | -2.92% |
| macd_crossover | DIA | 2026-12-02 | 2026-12-14 | -4.85% | +0.64% |
| macd_crossover | SPY | 2026-12-02 | 2026-12-14 | -5.49% | +0.00% |
| sma_200_trend | DIA | 2026-12-02 | 2026-12-14 | -4.85% | +0.64% |
| sma_200_trend | SPY | 2026-12-02 | 2026-12-14 | -5.49% | +0.00% |
| triple_ema | AMZN | 2026-12-02 | 2026-12-14 | -4.42% | +1.07% |
| inside_bar_breakout | QQQ | 2026-12-04 | 2026-12-14 | -4.38% | +0.62% |
| macd_crossover | AMD | 2026-12-04 | 2026-12-14 | -12.10% | -7.10% |
| macd_crossover | GS | 2026-12-04 | 2026-12-14 | -7.12% | -2.13% |
| rsi2_pullback | MSFT | 2026-12-04 | 2026-12-14 | -6.57% | -1.57% |
| rsi_divergence | BAC | 2026-12-04 | 2026-12-14 | -6.45% | -1.45% |
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-14 | -5.91% | -2.48% |
| donchian_breakout | META | 2026-12-09 | 2026-12-14 | -0.33% | +3.10% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-14 | -2.46% | +0.97% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-14 | -2.46% | +0.97% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-14 | -5.46% | -2.03% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-14 | -4.88% | -1.45% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-14 | -5.46% | -2.03% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-14 | -8.02% | -4.59% |
| rsi_divergence | TSLA | 2026-12-10 | 2026-12-14 | +3.78% | +6.64% |
| stochastic_cross | NVDA | 2026-12-10 | 2026-12-14 | -5.45% | -2.59% |
| trend_momentum_combo | AAPL | 2026-12-10 | 2026-12-14 | -4.46% | -1.60% |
| rsi2_pullback | CVX | 2026-12-11 | 2026-12-14 | -2.21% | -1.44% |
| rsi_divergence | GS | 2026-12-11 | 2026-12-14 | -1.23% | -0.46% |
| rsi_divergence | NVDA | 2026-12-11 | 2026-12-14 | -1.37% | -0.60% |
| bollinger_bounce | BAC | 2026-12-14 | 2026-12-14 | -2.77% | -1.34% |
| ichimoku_cloud | META | 2026-12-14 | 2026-12-14 | -4.07% | -2.64% |
| keltner_reversion | QQQ | 2026-12-14 | 2026-12-14 | -1.52% | -0.09% |
| mean_rev_composite | BAC | 2026-12-14 | 2026-12-14 | -2.77% | -1.34% |
| rsi2_pullback | AAPL | 2026-12-14 | 2026-12-14 | -2.09% | -0.66% |
| rsi_divergence | GOOG | 2026-12-14 | 2026-12-14 | -1.09% | +0.34% |
| stochastic_cross | TSLA | 2026-12-14 | 2026-12-14 | +1.50% | +2.93% |
| trend_momentum_combo | AMD | 2026-12-14 | 2026-12-14 | -2.20% | -0.77% |
| triple_ema | META | 2026-12-14 | 2026-12-14 | -4.07% | -2.64% |
| rsi_divergence | DIA | next session | - | n/a | n/a |
| stochastic_cross | AAPL | next session | - | n/a | n/a |
| trend_momentum_combo | AMZN | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
