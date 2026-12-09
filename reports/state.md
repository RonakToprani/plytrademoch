# Poly underdog paper state — 2026-12-09T14:51:24.486553+00:00

**Strategy:** buy the underdog outcome token priced **0.15–0.33** on liquid
Polymarket markets resolving in **6–168h**; hold to resolution. Fractional-
Kelly sizing (against a price-calibrated win rate) on a $1,000 paper bankroll.
NEGATIVE SKEW (~29.6% win rate) — judge on realized ROI over dozens of settled
EVENTS, not bets and not the first few.

**Read `EXPECTATIONS.md` in this repo before grading these results.** It is the
source of truth for what 'working' looks like, recalibrated 2026-08-05 on
355,896 markets / 218,734 events. Key points a reviewer must not get wrong:

- Expect **~+20.3% ROI** (95% CI [+16.8%, +24.0%]) and a **~29.6% win rate**
  on the GATED universe (game-winner / election / price-barrier / token-launch
  excluded alongside mention-count / fed-macro). Older figures (+50–70% from
  n=126, +15.7% from the ungated blend) are RETIRED — the ungated blend was
  carried by segments the scanner no longer buys.
- **Count settled EVENTS, not bets.** Correlated legs are not independent
  observations: 38 early paper bets spanned only 13 events, and a -50% result
  that looked catastrophic was P=59.6% under a real edge. Bets now carry an
  `event` key and only one open bet per event is allowed.
- **Losing streaks are expected.** At ~28% win, 10 straight losses has
  probability ~4.3%. Distinguishing +20% from 0 needs ~100+ settled events;
  below ~30 the honest answer is 'not yet knowable'.
- **Results before 2026-08-06 graded a different strategy.** Until 2026-08-05
  the scanner bought game-WINNER markets (MLB/tennis/esports/cricket dailies)
  — measured -0.8% n.s. at realistic spread — which made up ~85% of flow.
  Those are now excluded; only settled events opened on/after 2026-08-06
  test the gated strategy. (Bets before 2026-08-04 are doubly contaminated:
  sub-floor fills plus a stale resolution cache, both fixed 2026-08-03.)

## Book
- open **14** ($224.80)  ·  settled **564** (129W / 435L)
- realized P&L **$-147.68**  ·  ROI **-1.7%** (backtest exp ~+20.3%)  ·  win **23%** (exp ~29.6%)
- last scan: 2026-12-09T14:22:13.690667+00:00

## Open positions
| market | side | entry | stake | resolves |
|---|---|---|---|---|
| Will Elif Eralp be the next Governing Mayor of Berli | No | 0.304 | $16.52 | 2026-09-20T23:59:07.655567+00:00 |
| US x Iran Effective Ceasefire by November 30? | No | 0.230 | $20.93 | 2026-11-30T20:29:09.466800+00:00 |
| US x Iran effective ceasefire continues through Dece | No | 0.330 | $14.66 | 2026-12-07T20:29:11.112606+00:00 |
| Will the Bank of Canada increase the target for the  | No | 0.160 | $10.93 | 2026-12-09T00:00:11.039333+00:00 |
| Exact Score: Any Other Score? | Yes | 0.320 | $13.54 | 2026-12-09T20:00:10.562141+00:00 |
| Government shutdown by December 12? | Yes | 0.229 | $20.42 | 2026-12-13T04:59:09.402563+00:00 |
| Exact Score: Any Other Score? | Yes | 0.320 | $13.54 | 2026-12-10T20:00:09.327162+00:00 |
| Netanyahu out by December 13, 2026? | No | 0.270 | $17.92 | 2026-12-14T04:59:11.622993+00:00 |
| Will the Swiss National Bank make no change to the S | No | 0.187 | $14.91 | 2026-12-10T00:00:11.300769+00:00 |
| Will FURIA Win the PGL Major Singapore 2026? | Yes | 0.210 | $19.43 | 2026-12-15T04:59:10.719512+00:00 |
| Will Bitcoin dip to $42,000 December 7-13? | Yes | 0.250 | $19.43 | 2026-12-14T05:00:09.397966+00:00 |
| Will Ethereum dip to $1,200 December 7-13? | Yes | 0.171 | $13.54 | 2026-12-14T05:00:09.721949+00:00 |
| Next Israeli government formed by December 11, 2026? | No | 0.170 | $13.54 | 2026-12-12T04:59:09.632115+00:00 |
| Will the price of Bitcoin be above $50,000 on Decemb | Yes | 0.168 | $15.49 | 2026-12-09T17:00:09.614442+00:00 |

## Settled
| market | result | P&L |
|---|---|---|
| Will Erling Haaland rank in Google’s Top 5 Most Sear | LOST | -18.27 |
| Will Gukesh Dommaraju vs. Javokhir Sindarov end in a | WON | +41.27 |
| Will FC Barcelona vs. Manchester City FC end in a dr | LOST | -20.42 |
| Will the price of Bitcoin be above $50,000 on Decemb | LOST | -11.32 |
| Will Bitcoin reach $48,000 on December 6? | LOST | -16.68 |
| Will Max Verstappen win the 2026 F1 Abu Dhabi Grand  | WON | +117.25 |
| Will Bitcoin dip to $39,000 on December 5? | LOST | -20.67 |
| Will Ethereum dip to $1,100 November 30-December 6? | LOST | -16.79 |
| Will Bitcoin dip to $40,000 November 30-December 6? | LOST | -16.66 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -21.18 |
| Will Bitcoin dip to $42,000 November 30-December 6? | WON | +72.85 |
| Will Bitcoin dip to $48,000 November 30-December 6? | LOST | -21.13 |
| Will Bitcoin dip to $47,000 on December 4? | WON | +67.70 |
| Will the price of Bitcoin be above $52,000 on Decemb | LOST | -16.64 |
| Will Ethereum dip to $1,400 November 30-December 6? | WON | +46.73 |
| Exact Score: Any Other Score? | LOST | -10.93 |
| Will the price of Bitcoin be above $54,000 on Decemb | LOST | -16.68 |
| Will Bitcoin dip to $50,000 November 30-December 6? | LOST | -14.20 |
| Will Bitcoin dip to $52,000 on December 3? | LOST | -16.56 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -18.52 |
| Will the price of Bitcoin be above $54,000 on Decemb | WON | +47.83 |
| Will Bitcoin dip to $52,000 November 30-December 6? | WON | +45.54 |
| Will the price of Bitcoin be above $54,000 on Decemb | WON | +75.92 |
| Will the price of Bitcoin be above $56,000 on Decemb | WON | +64.68 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Exact Score: Any Other Score? | LOST | -14.78 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Will Bitcoin dip to $56,000 November 30-December 6? | WON | +76.82 |
| Will Trump speak to Volodymyr Zelenskyy by November  | LOST | -12.88 |
| Will the price of Bitcoin be above $58,000 on Decemb | LOST | -16.68 |
| Next Israeli government formed by December 6, 2026? | LOST | -20.93 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Will Bitcoin dip to $58,000 on November 29? | LOST | -20.26 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Will FK Zemun vs. FK Radnicki 1923 Kragujevac end in | LOST | -16.47 |
| Will Ethereum dip to $1,500 in November? | LOST | -14.78 |
| Will the price of Bitcoin be above $58,000 on Novemb | LOST | -11.06 |
| Will Ethereum dip to $1,600 November 23-29? | LOST | -16.58 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Exact Score: Any Other Score? | LOST | -11.71 |
| Exact Score: Any Other Score? | LOST | -20.67 |
| Exact Score: Any Other Score? | LOST | -19.93 |
| Exact Score: Any Other Score? | LOST | -19.93 |
| Exact Score: Any Other Score? | LOST | -19.43 |
| Exact Score: Any Other Score? | LOST | -20.93 |
| Will Bitcoin dip to $58,000 November 23-29? | LOST | -15.89 |
| Exact Score: Any Other Score? | LOST | -10.93 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Exact Score: Any Other Score? | LOST | -10.93 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Exact Score: Any Other Score? | LOST | -14.59 |
| Exact Score: Any Other Score? | LOST | -13.15 |
| Will it be confirmed that a software or configuratio | LOST | -19.34 |
| Will Bitcoin reach $62,500 in November? | LOST | -20.42 |
| Game Handicap: BLG (-2.5) vs T1 (+2.5) | LOST | -14.59 |
| Will Max Verstappen win the 2026 F1 Brazilian Grand  | LOST | -17.20 |
| Spread: Bears (-14.5) | LOST | -21.08 |
| Spread: Chiefs (-3.5) | LOST | -16.58 |
| Spread: Colts (-3.5) | LOST | -19.43 |
| Will Kai Cenat finish his GTA marathon by November 1 | LOST | -14.59 |

## Edge by price band (out-of-sample, cached universe, 48h horizon)
| band | n | win% | mean px | buy ROI |
|---|---|---|---|---|
| 0.02–0.10 | 9443 | 7% | 0.050 | +13% |
| 0.12–0.15 | 1793 | 16% | 0.133 | +13% |
| 0.15–0.20 | 2810 | 23% | 0.173 | +26% |
| 0.15–0.25 | 5730 | 26% | 0.199 | +24% |
| 0.15–0.30 | 8954 | 28% | 0.225 | +21% |
| 0.15–0.33 | 10371 | 30% | 0.237 | +20% |
| 0.20–0.33 | 7561 | 32% | 0.261 | +18% |
| 0.30–0.33 | 1417 | 37% | 0.313 | +14% |
| 0.33–0.36 | 1267 | 37% | 0.342 | +6% |
| 0.36–0.40 | 1635 | 39% | 0.378 | +1% |
| 0.80–0.90 | 5854 | 80% | 0.850 | -7% |
| 0.90–0.98 | 9564 | 93% | 0.948 | -3% |

## Paper results by entry price
| bucket | n | win% | ROI |
|---|---|---|---|
| <0.15 | 17 | 6% | -54% |
| 0.15–0.20 | 142 | 16% | +5% |
| 0.20–0.25 | 131 | 25% | +11% |
| 0.25–0.30 | 148 | 25% | -6% |
| 0.30–0.33 | 126 | 28% | -14% |
