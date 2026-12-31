# Master scoreboard (data to 2026-12-31, built 2026-12-31)

**LOOK 1 of 3 (2026-12-31).** The decision column applies the frozen rule.

Paper only. Rules in `PREREG.md` (frozen 2026-11-12), ladder in `GRADUATION.md`. Daily excess return over each arm's pre-named benchmark, over the arm's own window. No arm's rules are ever changed by this page.

## Returns

| Arm | Benchmark | Window | Days (gap) | Total | Bench | Excess |
|---|---|---|---:|---:|---:|---:|
| ORB QQQ (`dt_qqq`) | QQQ buy-and-hold | 2026-10-14 to 2026-12-31 | 52 (2) | +3.60% | -7.81% | +11.41% |
| ORB SPY (`dt_spy`) | SPY buy-and-hold | 2026-10-14 to 2026-12-31 | 52 (2) | +21.18% | -5.62% | +26.81% |
| Gap-and-go (`gapgo`) | SPY | 2026-10-16 to 2026-12-31 | 52 (0) | -0.28% | -5.22% | +4.94% |
| Quant: trend following (`q_trend`) | SPY | 2026-10-14 to 2026-11-16 | 23 (0) | -2.74% | -3.85% | +1.12% |
| Quant: cross-sectional momentum (`q_momentum`) | SPY | 2026-10-14 to 2026-11-16 | 23 (0) | -5.43% | -3.85% | -1.58% |
| Quant: low volatility (`q_lowvol`) | SPY | 2026-10-14 to 2026-11-16 | 23 (0) | +9.64% | -3.85% | +13.49% |
| Quant: 52-week-high proximity (`q_high52`) | SPY | 2026-10-14 to 2026-11-16 | 23 (0) | -0.70% | -3.85% | +3.15% |
| Quant: RSI-2 mean reversion (`q_rsi2`) | SPY | 2026-10-14 to 2026-11-16 | 23 (0) | -0.38% | -3.85% | +3.47% |
| Aggressive: 3x Nasdaq trend (`ag_lev_trend`) | SPY | 2026-10-15 to 2026-12-31 | 53 (0) | -31.33% | -6.27% | -25.07% |
| Aggressive: all-in top momentum stock (`ag_top1_mom`) | SPY | 2026-10-15 to 2026-12-31 | 53 (0) | -14.85% | -6.27% | -8.58% |
| Options Book L ($500 lottery) (`opt_L`) | QQQ buy-and-hold | 2026-10-14 to 2026-12-31 | 49 (4) | -59.24% | -9.11% | -50.13% |
| Options Book P (SPY put writer) (`opt_P`) | SPY buy-and-hold | 2026-10-14 to 2026-12-31 | 49 (4) | +0.47% | -6.00% | +6.47% |
| Options Book M ($1,000 momentum calls) (`opt_M`) | QQQ buy-and-hold | 2026-10-16 to 2026-12-31 | 47 (4) | -75.64% | -6.66% | -68.98% |
| Forward-test pipeline account (cash; 1-share plumbing test) (`ft_account`) | SPY | 2026-10-05 to 2026-12-31 | 57 (3) | -0.00% | -6.64% | +6.63% |
| Altimeter basket (`inv_altimeter`) | SPY | 2026-10-12 to 2026-12-31 | 56 (0) | -28.18% | -7.03% | -21.15% |
| Appaloosa basket (`inv_appaloosa`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -18.13% | -7.15% | -10.99% |
| Berkshire basket (`inv_berkshire`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -3.31% | -7.15% | +3.83% |
| Consensus best ideas basket (`inv_consensus`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | +2.07% | -7.15% | +9.22% |
| ETF basket basket (`inv_etfs`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -9.42% | -7.15% | -2.27% |
| Fairfax (CAD) basket (`inv_fairfax`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | +35.62% | -7.15% | +42.76% |
| Fundsmith basket (`inv_fundsmith`) | SPY | 2026-10-12 to 2026-12-31 | 56 (0) | +2.88% | -7.03% | +9.91% |
| Himalaya basket (`inv_himalaya`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -5.94% | -7.15% | +1.21% |
| Pershing Square basket (`inv_pershing`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -3.75% | -7.15% | +3.39% |
| Punchcard basket (`inv_punchcard`) | SPY | 2026-10-12 to 2026-12-31 | 56 (0) | +11.52% | -7.03% | +18.55% |
| QQQ control basket (`inv_qqq`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -12.79% | -7.15% | -5.64% |
| Sequoia basket (`inv_sequoia`) | SPY | 2026-10-12 to 2026-12-31 | 56 (0) | +2.21% | -7.03% | +9.24% |
| SPY control basket (`inv_spy`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | -7.15% | -7.15% | +0.00% |
| TCI basket (`inv_tci`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | +8.94% | -7.15% | +16.08% |
| Vehicles basket (`inv_vehicles`) | SPY | 2026-10-06 to 2026-12-31 | 60 (0) | +6.01% | -7.15% | +13.16% |
| Activist 13D | n/a | n/a | 0 (0) | n/a | n/a | n/a |
| Insider cluster | n/a | n/a | 0 (0) | n/a | n/a | n/a |

Gap = a return taken between journal dates that are not consecutive sessions (a missing day); it is kept and flagged.

## Statistics (daily, basis points)

| Arm | Mean excess/day | 95% CI (block bootstrap) | Ex-top-2 mean | Ex-top-2 CI | Beta | Alpha/day | NW t | Eff. days | Top-2 days' share of P&L |
|---|---:|---|---:|---|---:|---:|---:|---:|---:|
| `dt_qqq` | +22.1 | [-39.4, +79.4] | -19.9 | [-133.7, +95.3] | -0.03 | +8.7 | 0.36 | 52.0 | 353% |
| `dt_spy` | +49.2 | [-12.7, +109.9] | +11.7 | [-80.0, +112.0] | -0.18 | +37.4 | 1.39 | 52.0 | 70% |
| `gapgo` | +9.0 | [-34.2, +53.7] | -7.2 | [-79.5, +60.7] | 0.07 | +0.5 | 0.03 | 48.5 | n/a |
| `q_trend` | +4.2 | [-19.0, +24.4] | -15.4 | [-58.2, +30.1] | 0.30 | -7.1 | -1.46 | 23.0 | n/a |
| `q_momentum` | -5.7 | [-56.7, +46.3] | -25.7 | [-107.5, +47.7] | 1.34 | -0.3 | -0.01 | 23.0 | n/a |
| `q_lowvol` | +57.0 | [+8.4, +105.4] | +21.6 | [-81.3, +133.4] | 0.01 | +41.1 | 2.48 | 23.0 | 65% |
| `q_high52` | +13.6 | [-20.7, +46.6] | -11.9 | [-98.0, +79.1] | 0.21 | +0.9 | 0.06 | 23.0 | n/a |
| `q_rsi2` | +14.7 | [-12.4, +41.2] | -6.4 | [-44.4, +31.3] | 0.34 | +4.0 | 0.92 | 23.0 | n/a |
| `ag_lev_trend` | -52.2 | [-127.6, +10.9] | -69.3 | [-232.1, +66.6] | 1.21 | -49.9 | -1.58 | 53.0 | n/a |
| `ag_top1_mom` | +1.2 | [-131.7, +143.1] | -41.2 | [-305.5, +212.1] | 3.29 | +26.6 | 0.44 | 48.1 | n/a |
| `opt_L` | -151.9 | [-320.7, -3.9] | -197.8 | [-507.6, +56.2] | -0.30 | -173.7 | -2.26 | 29.8 | n/a |
| `opt_P` | +12.4 | [-17.7, +41.1] | -0.2 | [-53.6, +48.9] | 0.25 | +3.9 | 1.58 | 49.0 | 554% |
| `opt_M` | -190.0 | [-532.5, +167.7] | -341.7 | [-895.0, +205.6] | 1.87 | -179.8 | -0.99 | 47.0 | n/a |
| `ft_account` | +10.9 | [-21.8, +44.6] | -3.3 | [-64.8, +53.7] | 0.00 | -0.0 | -0.38 | 57.0 | n/a |
| `inv_altimeter` | -34.9 | [-117.7, +59.2] | -79.4 | [-235.1, +78.4] | 2.80 | -13.5 | -0.37 | 56.0 | n/a |
| `inv_appaloosa` | -18.3 | [-49.6, +15.9] | -29.8 | [-104.3, +45.4] | 1.69 | -10.5 | -0.72 | 60.0 | n/a |
| `inv_berkshire` | +6.3 | [-14.9, +26.7] | -1.2 | [-42.6, +40.5] | 0.54 | +1.1 | 0.13 | 60.0 | n/a |
| `inv_consensus` | +15.8 | [-6.8, +41.7] | +7.2 | [-35.2, +51.7] | 0.78 | +13.4 | 1.12 | 60.0 | 381% |
| `inv_etfs` | -3.6 | [-16.6, +9.8] | -7.1 | [-34.5, +20.0] | 1.17 | -1.8 | -0.28 | 60.0 | n/a |
| `inv_fairfax` | +63.8 | [+26.8, +106.7] | +42.1 | [-15.6, +101.0] | 0.59 | +59.1 | 2.98 | 60.0 | 49% |
| `inv_fundsmith` | +17.8 | [-13.0, +49.9] | +8.3 | [-45.9, +65.9] | 0.55 | +12.5 | 0.87 | 56.0 | 262% |
| `inv_himalaya` | +2.2 | [-24.3, +30.2] | -8.8 | [-55.3, +35.4] | 0.65 | -1.8 | -0.14 | 54.5 | n/a |
| `inv_pershing` | +6.1 | [-17.2, +36.0] | -3.4 | [-47.9, +41.3] | 0.78 | +3.6 | 0.27 | 60.0 | n/a |
| `inv_punchcard` | +32.6 | [-8.5, +82.0] | +12.8 | [-44.3, +73.2] | 0.45 | +26.1 | 1.21 | 52.6 | 108% |
| `inv_qqq` | -9.1 | [-28.9, +10.9] | -15.4 | [-57.4, +25.3] | 1.46 | -4.0 | -0.43 | 60.0 | n/a |
| `inv_sequoia` | +16.4 | [-5.5, +37.6] | +8.2 | [-33.2, +49.8] | 0.57 | +11.3 | 1.18 | 56.0 | 207% |
| `inv_spy` | +0.0 | [-0.0, +0.0] | -0.0 | [-0.0, +0.0] | n/a | n/a | n/a | 60.0 | n/a |
| `inv_tci` | +26.7 | [-0.1, +56.0] | +18.0 | [-28.9, +64.9] | 0.77 | +24.1 | 1.70 | 56.4 | 78% |
| `inv_vehicles` | +21.5 | [-7.0, +50.0] | +12.6 | [-43.4, +71.4] | 0.30 | +13.6 | 1.20 | 60.0 | 86% |

Bootstrap: circular blocks of 5 days, 10,000 resamples, seed 20261112. Fewer than 10 days: n/a. Share of P&L is n/a unless total P&L is positive.

## Family test and rule checks

Holm across clusters, alpha 0.05 / 3 = 0.0167 per look. Size = independent days (or trades for trade-based arms), needs 60.

| Arm | Holm-adj p (cluster) | p < alpha | Ex-top-2 CI > 0 | Size | Size ok | Promoted |
|---|---:|:---:|:---:|---:|:---:|:---:|
| `dt_qqq` | 0.688 | no | no | 52 trade(s) | no | no |
| `dt_spy` | 0.688 | no | no | 52 trade(s) | no | no |
| `gapgo` | 1.000 | no | no | 39 trade(s) | no | no |
| `q_trend` | 0.945 | no | no | 23.0 days | no | no |
| `q_momentum` | 0.945 | no | no | 23.0 days | no | no |
| `q_lowvol` | 0.945 | no | no | 23.0 days | no | no |
| `q_high52` | 0.945 | no | no | 23.0 days | no | no |
| `q_rsi2` | 0.945 | no | no | 23.0 days | no | no |
| `ag_lev_trend` | 0.945 | no | no | 53.0 days | no | no |
| `ag_top1_mom` | 0.945 | no | no | 48.1 days | no | no |
| `opt_L` | 1.000 | no | no | 4 trade(s) | no | no |
| `opt_P` | 0.945 | no | no | 5 trade(s) | no | no |
| `opt_M` | 1.000 | no | no | 5 trade(s) | no | no |
| `ft_account` | not in family | | | | | |
| `inv_altimeter` | 0.945 | no | no | 56.0 days | no | no |
| `inv_appaloosa` | 0.945 | no | no | 60.0 days | yes | no |
| `inv_berkshire` | 0.945 | no | no | 60.0 days | yes | no |
| `inv_consensus` | 0.945 | no | no | 60.0 days | yes | no |
| `inv_etfs` | 0.945 | no | no | 60.0 days | yes | no |
| `inv_fairfax` | 0.022 | no | no | 60.0 days | yes | no |
| `inv_fundsmith` | 0.945 | no | no | 56.0 days | no | no |
| `inv_himalaya` | 0.945 | no | no | 54.5 days | no | no |
| `inv_pershing` | 0.945 | no | no | 60.0 days | yes | no |
| `inv_punchcard` | 0.582 | no | no | 52.6 days | no | no |
| `inv_qqq` | not in family | | | | | |
| `inv_sequoia` | 0.945 | no | no | 56.0 days | no | no |
| `inv_spy` | not in family | | | | | |
| `inv_tci` | 0.945 | no | no | 56.4 days | no | no |
| `inv_vehicles` | 0.945 | no | no | 60.0 days | yes | no |

Not in the family test: `inv_spy`, `inv_qqq` (controls) and `ft_account` (a cash account). Arms without data are untested (n/a).

## Clusters (daily returns correlated above 0.7 count as one bet)

- `ag_lev_trend`, `ag_top1_mom`, `inv_altimeter`, `inv_appaloosa`, `inv_berkshire`, `inv_consensus`, `inv_etfs`, `inv_fundsmith`, `inv_himalaya`, `inv_pershing`, `inv_sequoia`, `inv_tci`, `inv_vehicles`, `opt_P`, `q_lowvol`, `q_momentum`, `q_rsi2`, `q_trend`
- `dt_qqq`, `dt_spy`
- 8 clusters from 26 testable arms

## Notes

- `gapgo`: equity rebuilt from the journal's daily pnl
- `opt_L`: daily window starts at the book's first journal row
- `opt_P`: daily window starts at the book's first journal row
- `opt_M`: daily window starts at the book's first journal row
- `ft_account`: not a strategy
- `inv_fairfax`: CAD priced, USD benchmark
- Quant and aggressive accounts fill at the next open while the benchmark runs close to close; their first day is approximate.
- Basket and control arms use SPY, from each basket's own first return day. Definition-only baskets have no returns yet.
