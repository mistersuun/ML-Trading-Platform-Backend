# Options paper test (as of 2026-12-09)

Paper only, rules in `PREREG.md` (frozen 2026-10-15). Inception 2026-10-14. Fills at ask/bid plus US$0.65 per contract; positions marked at mid. Not advice.

| Book | Start | Equity | Return | Benchmark | Bench value | Open | Closed |
|---|---:|---:|---:|---|---:|---:|---:|
| Book L: $500 lottery (buys calls/puts on QQQ/SPY) | $500 | $301.40 | -39.72% | QQQ buy-and-hold | $448.38 | 0 | 2 |
| Book P: SPY cash-secured put writer | $100,000 | $100,717.25 | +0.72% | SPY buy-and-hold | $94,172.30 | 1 | 2 |
| Book M: $1,000 momentum calls (aggressive group, from 2026-10-16) | $1,000 | $162.50 | -83.75% | QQQ buy-and-hold | $920.95 | 0 | 5 |

## Book L: $500 lottery (buys calls/puts on QQQ/SPY)

No open position.

Closed trades: 2, win rate 0%, total P&L -198.60, average loss -99.30

| Contract | Qty | Entry | Exit | Dates | Reason | P&L |
|---|---:|---:|---:|---|---|---:|
| QQQ 2026-11-20 570P | 1 | 1.35 | 0.43 | 2026-10-22 to 2026-10-28 | stop (-60%) | -93.30 |
| SPY 2026-11-20 665P | 1 | 1.36 | 0.32 | 2026-10-23 to 2026-11-04 | stop (-60%) | -105.30 |

## Book P: SPY cash-secured put writer

Open:

| Contract | Qty | Side | Entry | Entry date | Mark |
|---|---:|---|---:|---|---:|
| SPY 2026-12-18 715P | 1 | short | 5.95 | 2026-11-09 | 5.88 |

Closed trades: 2, win rate 100%, total P&L +711.40, average win +355.70

| Contract | Qty | Entry | Exit | Dates | Reason | P&L |
|---|---:|---:|---:|---|---|---:|
| SPY 2026-11-20 740P | 1 | 5.18 | 2.24 | 2026-10-14 to 2026-11-04 | take profit (50% of credit) | +292.70 |
| SPY 2026-12-11 690P | 1 | 6.91 | 2.71 | 2026-11-06 to 2026-11-09 | take profit (50% of credit) | +418.70 |

## Book M: $1,000 momentum calls (aggressive group, from 2026-10-16)

No open position.

Closed trades: 5, win rate 0%, total P&L -837.50, average loss -167.50

| Contract | Qty | Entry | Exit | Dates | Reason | P&L |
|---|---:|---:|---:|---|---|---:|
| CSCO 2027-01-15 120C | 1 | 3.35 | 0.65 | 2026-10-19 to 2026-11-06 | stop (-60%) | -271.30 |
| CSCO 2027-01-15 115C | 1 | 1.97 | 0.50 | 2026-11-10 to 2026-11-13 | stop (-60%) | -148.30 |
| MRK 2027-01-15 160C | 1 | 4.50 | 1.79 | 2026-10-16 to 2026-11-16 | stop (-60%) | -272.30 |
| CSCO 2027-02-19 120C | 1 | 1.15 | 0.30 | 2026-11-18 to 2026-11-20 | stop (-60%) | -86.30 |
| XOM 2027-02-19 195C | 1 | 0.86 | 0.28 | 2026-11-19 to 2026-11-25 | stop (-60%) | -59.30 |

## Session log

- **2026-12-09** L $301.40, P $100,717.25, M $162.50. M: no affordable call on AMD, MRK, XOM, CVX, LLY within US$81.25
- **2026-12-08** L $301.40, P $100,601.75, M $162.50. M: no affordable call on AMD, MRK, XOM, CVX, JNJ within US$81.25
- **2026-12-03** L $301.40, P $100,982.75, M $162.50. M: no affordable call on AMD, XOM, CVX, MRK, LLY within US$81.25
- **2026-12-01** L $301.40, P $100,910.25, M $162.50. M: no affordable call on AMD, XOM, CVX, MRK, CSCO within US$81.25
- **2026-11-30** L $301.40, P $100,609.25, M $162.50. M: no affordable call on AMD, XOM, CVX, CSCO, MRK within US$81.25
- **2026-11-27** L $301.40, P $100,312.25, M $162.50. M: no affordable call on AMD, XOM, CVX, CSCO, MRK within US$81.25
- **2026-11-25** L $301.40, P $99,651.75, M $162.50. M: close XOM 2027-02-19 195C x1 at 0.28 (stop (-60%)), P&L -59.30; M: no affordable call on AMD, XOM, CVX, CSCO, MRK within US$81.25
- **2026-11-24** L $301.40, P $99,758.75, M $187.65. M: no affordable call on AMD, XOM, CVX, CSCO, MRK within US$93.82
- **2026-11-23** L $301.40, P $99,894.25, M $221.15. M: no usable quote for XOM 2027-02-19 195C; held at last mark 0.86; M: no affordable call on AMD, XOM, CVX, MRK, CSCO within US$110.57
- **2026-11-20** L $301.40, P $97,960.75, M $221.15. L: QQQ put signal; no contract fits the US$90.42 budget; L: SPY put signal; no contract fits the US$90.42 budget; M: close CSCO 2027-02-19 120C x1 at 0.30 (stop (-60%)), P&L -86.30; M: no affordable call on AMD, MRK, XOM, CVX, UNH within US$110.57
- **2026-11-19** L $301.40, P $99,517.75, M $293.30. L: QQQ put signal; no contract fits the US$90.42 budget; L: SPY put signal; no contract fits the US$90.42 budget; M: buy XOM 2027-02-19 195C x1 at 0.86 (delta 0.08712651900004852)
- **2026-11-18** L $301.40, P $100,164.25, M $299.95. L: SPY put signal; no contract fits the US$90.42 budget; M: buy CSCO 2027-02-19 120C x1 at 1.15 (delta 0.14071134743236946)
- **2026-11-17** L $301.40, P $100,154.75, M $308.10. L: SPY put signal; no contract fits the US$90.42 budget; M: no affordable call on AMD, MRK, XOM, CVX, CSCO within US$154.05
- **2026-11-16** L $301.40, P $100,458.25, M $308.10. M: close MRK 2027-01-15 160C x1 at 1.79 (stop (-60%)), P&L -272.30; M: no affordable call on AMD, MRK, XOM, CVX, CSCO within US$154.05
- **2026-11-13** L $301.40, P $100,784.25, M $401.75. M: close CSCO 2027-01-15 115C x1 at 0.50 (stop (-60%)), P&L -148.30; M: no affordable call on AMD, MRK, CSCO, XOM, CVX within US$129.75

Caveats: closing quotes are used for both decision and fill; Book P's collateral earns nothing here (a real account would earn about the T-bill rate); no early assignment or dividends are modelled. Fewer than 30 closed trades per book is an illustration, not evidence.
