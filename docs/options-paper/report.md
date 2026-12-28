# Options paper test (as of 2026-12-28)

Paper only, rules in `PREREG.md` (frozen 2026-10-15). Inception 2026-10-14. Fills at ask/bid plus US$0.65 per contract; positions marked at mid. Not advice.

| Book | Start | Equity | Return | Benchmark | Bench value | Open | Closed |
|---|---:|---:|---:|---|---:|---:|---:|
| Book L: $500 lottery (buys calls/puts on QQQ/SPY) | $500 | $225.45 | -54.91% | QQQ buy-and-hold | $465.51 | 1 | 3 |
| Book P: SPY cash-secured put writer | $100,000 | $100,708.85 | +0.71% | SPY buy-and-hold | $95,969.33 | 1 | 5 |
| Book M: $1,000 momentum calls (aggressive group, from 2026-10-16) | $1,000 | $212.05 | -78.79% | QQQ buy-and-hold | $956.14 | 2 | 5 |

## Book L: $500 lottery (buys calls/puts on QQQ/SPY)

Open:

| Contract | Qty | Side | Entry | Entry date | Mark |
|---|---:|---|---:|---|---:|
| SPY 2027-01-22 771C | 1 | long | 0.77 | 2026-12-24 | 0.51 |

Closed trades: 3, win rate 0%, total P&L -247.90, average loss -82.63

| Contract | Qty | Entry | Exit | Dates | Reason | P&L |
|---|---:|---:|---:|---|---|---:|
| QQQ 2026-11-20 570P | 1 | 1.35 | 0.43 | 2026-10-22 to 2026-10-28 | stop (-60%) | -93.30 |
| SPY 2026-11-20 665P | 1 | 1.36 | 0.32 | 2026-10-23 to 2026-11-04 | stop (-60%) | -105.30 |
| QQQ 2027-01-22 735C | 1 | 0.72 | 0.24 | 2026-12-21 to 2026-12-28 | stop (-60%) | -49.30 |

## Book P: SPY cash-secured put writer

Open:

| Contract | Qty | Side | Entry | Entry date | Mark |
|---|---:|---|---:|---|---:|
| SPY 2027-01-29 700P | 1 | short | 4.96 | 2026-12-21 | 2.62 |

Closed trades: 5, win rate 80%, total P&L +475.50, average win +331.45, average loss -850.30

| Contract | Qty | Entry | Exit | Dates | Reason | P&L |
|---|---:|---:|---:|---|---|---:|
| SPY 2026-11-20 740P | 1 | 5.18 | 2.24 | 2026-10-14 to 2026-11-04 | take profit (50% of credit) | +292.70 |
| SPY 2026-12-11 690P | 1 | 6.91 | 2.71 | 2026-11-06 to 2026-11-09 | take profit (50% of credit) | +418.70 |
| SPY 2026-12-18 715P | 1 | 5.95 | 14.44 | 2026-11-09 to 2026-12-11 | time exit (7d left) | -850.30 |
| SPY 2027-01-15 665P | 1 | 6.10 | 2.91 | 2026-12-11 to 2026-12-17 | take profit (50% of credit) | +317.70 |
| SPY 2027-01-22 680P | 1 | 5.23 | 2.25 | 2026-12-17 to 2026-12-21 | take profit (50% of credit) | +296.70 |

## Book M: $1,000 momentum calls (aggressive group, from 2026-10-16)

Open:

| Contract | Qty | Side | Entry | Entry date | Mark |
|---|---:|---|---:|---|---:|
| XOM 2027-03-19 185C | 1 | long | 0.76 | 2026-12-14 | 1.32 |
| KO 2027-03-19 110C | 2 | long | 0.26 | 2026-12-17 | 0.23 |

Closed trades: 5, win rate 0%, total P&L -837.50, average loss -167.50

| Contract | Qty | Entry | Exit | Dates | Reason | P&L |
|---|---:|---:|---:|---|---|---:|
| CSCO 2027-01-15 120C | 1 | 3.35 | 0.65 | 2026-10-19 to 2026-11-06 | stop (-60%) | -271.30 |
| CSCO 2027-01-15 115C | 1 | 1.97 | 0.50 | 2026-11-10 to 2026-11-13 | stop (-60%) | -148.30 |
| MRK 2027-01-15 160C | 1 | 4.50 | 1.79 | 2026-10-16 to 2026-11-16 | stop (-60%) | -272.30 |
| CSCO 2027-02-19 120C | 1 | 1.15 | 0.30 | 2026-11-18 to 2026-11-20 | stop (-60%) | -86.30 |
| XOM 2027-02-19 195C | 1 | 0.86 | 0.28 | 2026-11-19 to 2026-11-25 | stop (-60%) | -59.30 |

## Session log

- **2026-12-28** L $225.45, P $100,708.85, M $212.05. L: close QQQ 2027-01-22 735C x1 at 0.24 (stop (-60%)), P&L -49.30
- **2026-12-24** L $263.10, P $100,671.35, M $200.55. L: buy SPY 2027-01-22 771C x1 at 0.77 (delta 0.0822988307926328)
- **2026-12-23** L $275.25, P $100,590.35, M $181.55. no action
- **2026-12-22** L $267.75, P $100,426.35, M $204.55. no action
- **2026-12-21** L $299.25, P $100,472.35, M $160.05. L: buy QQQ 2027-01-22 735C x1 at 0.72 (delta 0.05207545942528777); P: close SPY 2027-01-22 680P x1 at 2.25 (take profit (50% of credit)), P&L +296.70; P: sell SPY 2027-01-29 700P x1 at 4.96 (delta -0.19943727130887604)
- **2026-12-18** L $301.40, P $100,413.15, M $178.05. no action
- **2026-12-17** L $301.40, P $100,173.15, M $130.05. P: close SPY 2027-01-15 665P x1 at 2.91 (take profit (50% of credit)), P&L +317.70; P: sell SPY 2027-01-22 680P x1 at 5.23 (delta -0.19408301442992865); M: buy KO 2027-03-19 110C x2 at 0.26 (delta 0.05977329536243869)
- **2026-12-15** L $301.40, P $99,529.45, M $132.35. L: SPY put signal; no contract fits the US$90.42 budget; M: no affordable call on AMD, MRK, CVX, XOM, KO within US$66.17
- **2026-12-14** L $301.40, P $99,738.45, M $158.35. M: buy XOM 2027-03-19 185C x1 at 0.76 (delta 0.08279173147028858)
- **2026-12-11** L $301.40, P $99,854.45, M $162.50. P: close SPY 2026-12-18 715P x1 at 14.44 (time exit (7d left)), P&L -850.30; P: sell SPY 2027-01-15 665P x1 at 6.10 (delta -0.19862198514432028); M: no affordable call on AMD, MRK, LLY, CVX, XOM within US$81.25
- **2026-12-10** L $301.40, P $99,543.75, M $162.50. M: no affordable call on AMD, MRK, LLY, CVX, JNJ within US$81.25
- **2026-12-09** L $301.40, P $100,717.25, M $162.50. M: no affordable call on AMD, MRK, XOM, CVX, LLY within US$81.25
- **2026-12-08** L $301.40, P $100,601.75, M $162.50. M: no affordable call on AMD, MRK, XOM, CVX, JNJ within US$81.25
- **2026-12-03** L $301.40, P $100,982.75, M $162.50. M: no affordable call on AMD, XOM, CVX, MRK, LLY within US$81.25
- **2026-12-01** L $301.40, P $100,910.25, M $162.50. M: no affordable call on AMD, XOM, CVX, MRK, CSCO within US$81.25

Caveats: closing quotes are used for both decision and fill; Book P's collateral earns nothing here (a real account would earn about the T-bill rate); no early assignment or dividends are modelled. Fewer than 30 closed trades per book is an illustration, not evidence.
