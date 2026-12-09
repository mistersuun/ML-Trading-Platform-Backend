# Pooled shadow, forward scoring

As of 2026-12-09. Rules frozen in `PREREG.md` (2026-11-14). Paper only: pooled signals are never orders. Informational; only the looks on 2026-12-31, 2027-02-26, 2027-04-15 decide.

Signals recorded: 418 over 23 sessions. De-duplicated trades: 262: 205 completed, 57 open.

| Statistic | Mean | One-sided p | Entry weeks |
|---|---:|---:|---:|
| Trade excess vs SPY (same window) | -1.34% | n/a | 4 |
| Excess vs the symbol's all-days control | -0.39% | n/a | 4 |
| Same, without the best 2 entry weeks | -1.19% | | |

Size: 205 completed trades (needs 60) and 4 entry weeks (needs 10): not met, so inference is n/a. Pass rule: both p < 0.0167 and the ex-top-2 mean > 0. 

## By pattern (descriptive, no test)

| Pattern | Completed | Mean excess vs SPY | Mean vs control |
|---|---:|---:|---:|
| bollinger_bounce | 19 | +0.58% | +1.90% |
| stochastic_cross | 19 | -0.34% | +1.10% |
| trend_momentum_combo | 18 | +0.74% | +2.16% |
| keltner_reversion | 16 | -1.29% | -1.22% |
| atr_breakout | 15 | -2.59% | -1.57% |
| rsi_divergence | 15 | -0.19% | +0.16% |
| mean_rev_composite | 15 | -2.11% | +0.36% |
| ichimoku_cloud | 13 | -2.72% | -2.95% |
| rsi_reversal | 12 | -4.46% | -1.88% |
| rsi2_pullback | 11 | +0.56% | +0.51% |
| inside_bar_breakout | 9 | -1.43% | -0.97% |
| triple_ema | 7 | -0.88% | -0.84% |
| sma_200_trend | 7 | -4.23% | -2.38% |
| macd_crossover | 7 | -3.92% | -3.04% |
| donchian_breakout | 6 | -4.16% | -2.17% |
| ema_crossover | 6 | -1.24% | -0.43% |
| confluence | 3 | -3.42% | +0.34% |
| high52_breakout | 2 | +0.02% | +1.81% |
| adx_trend | 2 | -0.01% | +0.65% |
| volume_breakout | 2 | -0.47% | +2.51% |
| bollinger_squeeze | 1 | +4.05% | +2.14% |

## Open trades (marked, not scored)

| Pattern | Symbol | Entry | Mark | Return | vs SPY |
|---|---|---|---|---:|---:|
| inside_bar_breakout | META | 2026-11-27 | 2026-12-09 | +3.61% | +3.76% |
| keltner_reversion | META | 2026-11-27 | 2026-12-09 | +3.61% | +3.76% |
| macd_crossover | BAC | 2026-11-27 | 2026-12-09 | -5.69% | -5.53% |
| rsi_divergence | AMD | 2026-11-27 | 2026-12-09 | +4.23% | +4.38% |
| trend_momentum_combo | CVX | 2026-11-27 | 2026-12-09 | -0.36% | -0.21% |
| trend_momentum_combo | XOM | 2026-11-27 | 2026-12-09 | +2.22% | +2.37% |
| ema_crossover | TSLA | 2026-11-30 | 2026-12-09 | -15.95% | -14.98% |
| high52_breakout | AAPL | 2026-11-30 | 2026-12-09 | -1.90% | -0.93% |
| ichimoku_cloud | IWM | 2026-11-30 | 2026-12-09 | -0.83% | +0.14% |
| keltner_reversion | BAC | 2026-11-30 | 2026-12-09 | -5.19% | -4.22% |
| keltner_reversion | DIA | 2026-11-30 | 2026-12-09 | -0.35% | +0.62% |
| keltner_reversion | IWM | 2026-11-30 | 2026-12-09 | -0.83% | +0.14% |
| keltner_reversion | QQQ | 2026-11-30 | 2026-12-09 | -0.32% | +0.65% |
| keltner_reversion | SPY | 2026-11-30 | 2026-12-09 | -0.97% | +0.00% |
| macd_crossover | AAPL | 2026-11-30 | 2026-12-09 | -1.90% | -0.93% |
| macd_crossover | META | 2026-11-30 | 2026-12-09 | +3.22% | +4.19% |
| macd_crossover | TSLA | 2026-11-30 | 2026-12-09 | -15.95% | -14.98% |
| sma_200_trend | AMZN | 2026-11-30 | 2026-12-09 | +0.30% | +1.27% |
| sma_200_trend | META | 2026-11-30 | 2026-12-09 | +3.22% | +4.19% |
| sma_200_trend | TSLA | 2026-11-30 | 2026-12-09 | -15.95% | -14.98% |
| stochastic_cross | AMD | 2026-11-30 | 2026-12-09 | +0.72% | +1.69% |
| trend_momentum_combo | AMD | 2026-11-30 | 2026-12-09 | +0.72% | +1.69% |
| trend_momentum_combo | AMZN | 2026-11-30 | 2026-12-09 | +0.30% | +1.27% |
| triple_ema | TSLA | 2026-11-30 | 2026-12-09 | -15.95% | -14.98% |
| atr_breakout | GOOG | 2026-12-01 | 2026-12-09 | -4.31% | -2.85% |
| macd_crossover | IWM | 2026-12-01 | 2026-12-09 | -0.64% | +0.82% |
| macd_crossover | NVDA | 2026-12-01 | 2026-12-09 | -15.42% | -13.96% |
| macd_crossover | QQQ | 2026-12-01 | 2026-12-09 | -1.16% | +0.30% |
| rsi_divergence | MSFT | 2026-12-01 | 2026-12-09 | -5.45% | -3.99% |
| donchian_breakout | TSLA | 2026-12-02 | 2026-12-09 | -16.90% | -15.11% |
| ichimoku_cloud | DIA | 2026-12-02 | 2026-12-09 | -0.48% | +1.30% |
| ichimoku_cloud | SPY | 2026-12-02 | 2026-12-09 | -1.79% | +0.00% |
| keltner_reversion | AMD | 2026-12-02 | 2026-12-09 | -3.55% | -1.76% |
| keltner_reversion | GS | 2026-12-02 | 2026-12-09 | -2.83% | -1.05% |
| keltner_reversion | NVDA | 2026-12-02 | 2026-12-09 | -13.26% | -11.47% |
| keltner_reversion | XOM | 2026-12-02 | 2026-12-09 | -1.10% | +0.69% |
| macd_crossover | DIA | 2026-12-02 | 2026-12-09 | -0.48% | +1.30% |
| macd_crossover | SPY | 2026-12-02 | 2026-12-09 | -1.79% | +0.00% |
| sma_200_trend | DIA | 2026-12-02 | 2026-12-09 | -0.48% | +1.30% |
| sma_200_trend | SPY | 2026-12-02 | 2026-12-09 | -1.79% | +0.00% |
| triple_ema | AMZN | 2026-12-02 | 2026-12-09 | -2.81% | -1.02% |
| inside_bar_breakout | QQQ | 2026-12-04 | 2026-12-09 | -1.07% | +0.21% |
| macd_crossover | AMD | 2026-12-04 | 2026-12-09 | -5.78% | -4.51% |
| macd_crossover | GS | 2026-12-04 | 2026-12-09 | -2.60% | -1.33% |
| rsi2_pullback | MSFT | 2026-12-04 | 2026-12-09 | -0.09% | +1.19% |
| rsi_divergence | BAC | 2026-12-04 | 2026-12-09 | -1.84% | -0.56% |
| bollinger_squeeze | AAPL | 2026-12-09 | 2026-12-09 | -0.36% | -0.72% |
| donchian_breakout | META | 2026-12-09 | 2026-12-09 | -1.54% | -1.89% |
| ema_crossover | AMZN | 2026-12-09 | 2026-12-09 | -0.82% | -1.17% |
| inside_bar_breakout | AMZN | 2026-12-09 | 2026-12-09 | -0.82% | -1.17% |
| rsi_divergence | JPM | 2026-12-09 | 2026-12-09 | +0.52% | +0.17% |
| stochastic_cross | BAC | 2026-12-09 | 2026-12-09 | -0.19% | -0.54% |
| stochastic_cross | JPM | 2026-12-09 | 2026-12-09 | +0.52% | +0.17% |
| trend_momentum_combo | MSFT | 2026-12-09 | 2026-12-09 | -1.65% | -2.00% |
| rsi_divergence | TSLA | next session | - | n/a | n/a |
| stochastic_cross | NVDA | next session | - | n/a | n/a |
| trend_momentum_combo | AAPL | next session | - | n/a | n/a |

Costs: 15 bp per round trip on completed trades; open marks carry no cost. Entry at the next open, exit at the 10th session's close. Signals from 10-15 to 11-02 were lost in the 11-03 reset and are not included.
