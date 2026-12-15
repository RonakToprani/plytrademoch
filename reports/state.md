# Poly underdog paper state — 2026-12-15T21:15:10.247146+00:00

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
- open **14** ($225.79)  ·  settled **592** (132W / 460L)
- realized P&L **$-370.80**  ·  ROI **-4.1%** (backtest exp ~+20.3%)  ·  win **22%** (exp ~29.6%)
- last scan: 2026-12-15T20:54:38.903307+00:00

## Open positions
| market | side | entry | stake | resolves |
|---|---|---|---|---|
| Will Elif Eralp be the next Governing Mayor of Berli | No | 0.304 | $16.52 | 2026-09-20T23:59:07.655567+00:00 |
| US x Iran Effective Ceasefire by November 30? | No | 0.230 | $20.93 | 2026-11-30T20:29:09.466800+00:00 |
| US x Iran effective ceasefire continues through Dece | No | 0.280 | $17.92 | 2026-12-15T20:29:11.002017+00:00 |
| Iran full airspace closure by December 15, 2026? | Yes | 0.272 | $20.30 | 2026-12-16T04:59:10.923992+00:00 |
| Will "Avengers: Doomsday" Opening Weekend Box Office | Yes | 0.171 | $13.54 | 2026-12-20T12:00:10.827378+00:00 |
| Will the Central Bank of Chile make no change to the | No | 0.180 | $15.23 | 2026-12-15T00:00:11.538117+00:00 |
| Next Claude Opus (5.6+) released by December 15, 202 | Yes | 0.150 | $10.93 | 2026-12-16T04:59:11.395193+00:00 |
| Will Bitcoin dip to $38,000 December 14-20? | Yes | 0.165 | $12.23 | 2026-12-21T05:00:10.430996+00:00 |
| Will "Avengers: Doomsday" Opening Weekend Box Office | No | 0.210 | $19.39 | 2026-12-20T12:00:10.032510+00:00 |
| Will the price of Bitcoin be above $42,000 on Decemb | No | 0.214 | $20.17 | 2026-12-16T17:00:10.964165+00:00 |
| Will Northampton Town FC vs. Exeter City FC end in a | Yes | 0.320 | $15.89 | 2026-12-19T12:30:11.266193+00:00 |
| Will the price of Bitcoin be above $42,000 on Decemb | No | 0.150 | $10.93 | 2026-12-17T17:00:11.606247+00:00 |
| Will Bitcoin dip to $43,000 on December 15? | Yes | 0.160 | $15.23 | 2026-12-16T05:00:11.217648+00:00 |
| U.S. anti-cartel operation outside of the U.S. by De | No | 0.310 | $16.58 | 2026-12-16T04:59:10.119371+00:00 |

## Settled
| market | result | P&L |
|---|---|---|
| Will the price of Bitcoin be above $44,000 on Decemb | LOST | -20.01 |
| Russia x Ukraine major prisoner exchange by December | WON | +38.19 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -19.93 |
| Exact Score: Any Other Score? | LOST | -14.59 |
| Will the price of Bitcoin be above $48,000 on Decemb | LOST | -16.63 |
| Will Bitcoin dip to $47,000 on December 12? | LOST | -20.42 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -13.54 |
| Will the price of Bitcoin be above $48,000 on Decemb | LOST | -19.93 |
| Will Russia and Ukraine hold any diplomatic meeting  | LOST | -12.14 |
| Will GPT Astra 6.3+ be released on December 11, 2026 | LOST | -17.53 |
| Exact Score: Any Other Score? | LOST | -16.53 |
| Map Handicap: FURIA (-1.5) vs Spirit (+1.5) | LOST | -17.92 |
| Trump declassifies new UFO files by December 15? | LOST | -17.67 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -19.43 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -16.53 |
| Will the price of Bitcoin be above $52,000 on Decemb | LOST | -15.88 |
| Will the price of Bitcoin be above $50,000 on Decemb | WON | +76.71 |
| Next Israeli government formed by December 11, 2026? | LOST | -13.54 |
| Will Ethereum dip to $1,200 December 7-13? | LOST | -13.54 |
| Will Erling Haaland rank in Google’s Top 5 Most Sear | LOST | -18.27 |
| Will Bitcoin dip to $42,000 December 7-13? | LOST | -19.43 |
| Will Gukesh Dommaraju vs. Javokhir Sindarov end in a | WON | +41.27 |
| Will FC Barcelona vs. Manchester City FC end in a dr | LOST | -20.42 |
| Will FURIA Win the PGL Major Singapore 2026? | WON | +73.09 |
| Will the Swiss National Bank make no change to the S | LOST | -14.91 |
| Netanyahu out by December 13, 2026? | LOST | -17.92 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Will the price of Bitcoin be above $50,000 on Decemb | LOST | -11.32 |
| Will Bitcoin reach $48,000 on December 6? | LOST | -16.68 |
| Will Max Verstappen win the 2026 F1 Abu Dhabi Grand  | WON | +117.25 |
| Government shutdown by December 12? | LOST | -20.42 |
| Exact Score: Any Other Score? | LOST | -13.54 |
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
| Will the Bank of Canada increase the target for the  | LOST | -10.93 |
| Will the price of Bitcoin be above $54,000 on Decemb | LOST | -16.68 |
| Will Bitcoin dip to $50,000 November 30-December 6? | LOST | -14.20 |
| Will Bitcoin dip to $52,000 on December 3? | LOST | -16.56 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -18.52 |
| Will the price of Bitcoin be above $54,000 on Decemb | WON | +47.83 |
| Will Bitcoin dip to $52,000 November 30-December 6? | WON | +45.54 |
| Will the price of Bitcoin be above $54,000 on Decemb | WON | +75.92 |
| Will the price of Bitcoin be above $56,000 on Decemb | WON | +64.68 |
| US x Iran effective ceasefire continues through Dece | LOST | -14.66 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Exact Score: Any Other Score? | LOST | -14.78 |
| Exact Score: Any Other Score? | LOST | -13.54 |
| Will Bitcoin dip to $56,000 November 30-December 6? | WON | +76.82 |
| Will Trump speak to Volodymyr Zelenskyy by November  | LOST | -12.88 |
| Will the price of Bitcoin be above $58,000 on Decemb | LOST | -16.68 |
| Next Israeli government formed by December 6, 2026? | LOST | -20.93 |
| Exact Score: Any Other Score? | LOST | -13.54 |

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
| 0.15–0.20 | 152 | 16% | +2% |
| 0.20–0.25 | 137 | 25% | +9% |
| 0.25–0.30 | 153 | 24% | -9% |
| 0.30–0.33 | 133 | 27% | -15% |
