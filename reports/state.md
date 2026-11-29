# Poly underdog paper state — 2026-11-29T17:11:48.466579+00:00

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
- open **23** ($368.35)  ·  settled **510** (119W / 391L)
- realized P&L **$-90.57**  ·  ROI **-1.2%** (backtest exp ~+20.3%)  ·  win **23%** (exp ~29.6%)
- last scan: 2026-11-29T16:41:01.175606+00:00

## Open positions
| market | side | entry | stake | resolves |
|---|---|---|---|---|
| Will Elif Eralp be the next Governing Mayor of Berli | No | 0.304 | $16.52 | 2026-09-20T23:59:07.655567+00:00 |
| US x Iran Effective Ceasefire by November 30? | No | 0.230 | $20.93 | 2026-11-30T20:29:09.466800+00:00 |
| Will Bitcoin reach $62,500 in November? | Yes | 0.220 | $20.42 | 2026-12-01T05:00:10.149373+00:00 |
| Will it be confirmed that a software or configuratio | Yes | 0.230 | $19.34 | 2026-12-01T04:59:10.841312+00:00 |
| Exact Score: Any Other Score? | Yes | 0.312 | $13.15 | 2026-12-02T19:30:11.655622+00:00 |
| Exact Score: Any Other Score? | Yes | 0.330 | $14.59 | 2026-11-29T18:30:12.508233+00:00 |
| Exact Score: Any Other Score? | Yes | 0.320 | $13.54 | 2026-11-29T18:00:13.382926+00:00 |
| Exact Score: Any Other Score? | Yes | 0.300 | $10.93 | 2026-12-02T19:30:14.167240+00:00 |
| Exact Score: Any Other Score? | Yes | 0.320 | $13.54 | 2026-11-30T20:15:10.275675+00:00 |
| Exact Score: Any Other Score? | Yes | 0.300 | $10.93 | 2026-11-29T18:30:10.215446+00:00 |
| Will Bitcoin dip to $58,000 November 23-29? | Yes | 0.310 | $15.89 | 2026-11-30T05:00:09.324276+00:00 |
| Exact Score: Any Other Score? | Yes | 0.268 | $20.93 | 2026-11-30T19:45:09.203372+00:00 |
| Exact Score: Any Other Score? | Yes | 0.280 | $19.43 | 2026-11-29T17:30:10.162204+00:00 |
| Exact Score: Any Other Score? | Yes | 0.286 | $19.93 | 2026-11-30T17:30:10.959667+00:00 |
| Exact Score: Any Other Score? | Yes | 0.280 | $19.93 | 2026-12-02T20:15:11.782253+00:00 |
| Exact Score: Any Other Score? | Yes | 0.313 | $20.67 | 2026-12-01T20:00:12.479004+00:00 |
| Exact Score: Any Other Score? | Yes | 0.300 | $11.71 | 2026-11-29T16:15:09.949264+00:00 |
| Exact Score: Any Other Score? | Yes | 0.320 | $13.54 | 2026-12-02T18:00:10.435130+00:00 |
| Will Ethereum dip to $1,600 November 23-29? | Yes | 0.300 | $16.58 | 2026-11-30T05:00:11.848519+00:00 |
| Will the price of Bitcoin be above $58,000 on Novemb | No | 0.203 | $11.06 | 2026-11-29T17:00:10.945710+00:00 |
| Will Ethereum dip to $1,500 in November? | Yes | 0.172 | $14.78 | 2026-12-01T05:00:11.048969+00:00 |
| Will FK Zemun vs. FK Radnicki 1923 Kragujevac end in | Yes | 0.310 | $16.47 | 2026-11-30T13:00:09.283708+00:00 |
| Exact Score: Any Other Score? | Yes | 0.320 | $13.54 | 2026-12-05T19:45:09.373842+00:00 |

## Settled
| market | result | P&L |
|---|---|---|
| Game Handicap: BLG (-2.5) vs T1 (+2.5) | LOST | -14.59 |
| Will Max Verstappen win the 2026 F1 Brazilian Grand  | LOST | -17.20 |
| Spread: Bears (-14.5) | LOST | -21.08 |
| Spread: Chiefs (-3.5) | LOST | -16.58 |
| Spread: Colts (-3.5) | LOST | -19.43 |
| Will Kai Cenat finish his GTA marathon by November 1 | LOST | -14.59 |
| Will the price of Bitcoin be above $76,000 on Novemb | WON | +44.00 |
| Exact Score: Any Other Score? | LOST | -10.93 |
| Will the price of Ethereum be above $2,300 on Novemb | LOST | -19.43 |
| Will the price of Bitcoin be above $78,000 on Novemb | LOST | -17.22 |
| Game Handicap: DK (-1.5) vs Bilibili Gaming (+1.5) | LOST | -18.61 |
| US x Iran effective ceasefire continues through Nove | WON | +70.47 |
| Will the price of Bitcoin be above $82,000 on Novemb | LOST | -11.06 |
| Will Bitcoin reach $84,000 November 2-8? | LOST | -18.74 |
| Will Ethereum reach $2,600 November 2-8? | LOST | -20.83 |
| Will the price of Ethereum be above $2,400 on Novemb | WON | +44.92 |
| Map Handicap: FAL (-1.5) vs Natus Vincere (+1.5) | LOST | -17.22 |
| Will the price of Bitcoin be above $78,000 on Novemb | WON | +59.71 |
| Spread: Paris Saint-Germain FC (-1.5) | WON | +27.23 |
| Will Al Ahli Saudi Club vs. Al Taawoun Saudi Club en | LOST | -19.43 |
| Will Al Ettifaq Saudi Club vs. Al Hilal Saudi Club e | LOST | -17.22 |
| Will Al Qadisiyah Saudi Club vs. Al Fayha Saudi Club | LOST | -19.00 |
| Game Handicap: T1 (-2.5) vs Karmine Corp (+2.5) | LOST | -16.47 |
| Will the price of Bitcoin be above $76,000 on Novemb | LOST | -19.43 |
| Will Bitcoin dip to $76,000 on November 2? | LOST | -18.47 |
| Map Handicap: FAL (-1.5) vs Natus Vincere (+1.5) | LOST | -16.52 |
| Will the price of Ethereum be above $2,400 on Novemb | LOST | -18.95 |
| Will the price of Ethereum be above $2,300 on Novemb | LOST | -21.08 |
| Will Charles Leclerc win the 2026 F1 Mexican Grand P | LOST | -19.00 |
| Israel x Iran ceasefire continues through November 7 | LOST | -15.88 |
| Bitcoin Up or Down on November 1? | LOST | -19.00 |
| Ethereum Up or Down on November 1? | LOST | -17.20 |
| Will the price of Ethereum be above $2,300 on Novemb | LOST | -12.62 |
| Spread: Commanders (-17.5) | LOST | -15.88 |
| Spread: Rams (-14.5) | WON | +58.29 |
| Will Bitcoin dip to $76,000 on October 30? | LOST | -15.88 |
| Will the price of Bitcoin be above $76,000 on Octobe | LOST | -18.44 |
| Will Ethereum dip to $2,100 October 26-November 1? | LOST | -20.10 |
| Will Ethereum dip to $2,000 in October? | LOST | -10.93 |
| Will Bitcoin reach $82,000 October 26-November 1? | LOST | -20.42 |
| Will Vivek Ramaswamy pull the Amy Acton mother ad? | WON | +55.86 |
| Will Bitcoin dip to $78,000 on October 29? | WON | +47.35 |
| Will the price of Bitcoin be above $78,000 on Octobe | WON | +74.98 |
| Will Solana dip to $90 in October? | LOST | -18.47 |
| Will Republicans lose the Alaska, Iowa, Kansas, Main | WON | +52.97 |
| Will the price of Ethereum be above $2,400 on Octobe | LOST | -17.20 |
| Will Vitality Win the PGL Masters Bucharest 2026? | LOST | -21.08 |
| Will Bitcoin dip to $78,000 October 26-November 1? | WON | +37.13 |
| Will the price of Bitcoin be above $82,000 on Octobe | LOST | -16.52 |
| Will the price of Ethereum be above $2,400 on Octobe | LOST | -17.20 |
| Will Trump speak to Ahmed al-Sharaa by October 31? | LOST | -10.93 |
| 2026 Balance of Power: R Senate, D House | LOST | -17.92 |
| Will Trump endorse John Cornyn for TX-Sen by Nov 2 2 | LOST | -15.49 |
| Will commitments to the 1W public sale exceed $60M? | WON | +63.77 |
| Will Moonshot have the best Chinese AI model at the  | LOST | -16.53 |
| Will Paris Saint-Germain FC vs. Olympique Lyonnais e | LOST | -14.59 |
| Israel military action against Syria by October 31,  | LOST | -15.55 |
| Spread: Cowboys (-10.5) | WON | +36.66 |
| US x Iran ceasefire continues through October 31? | LOST | -14.59 |
| Next Astra Model (6.1+) released by October 31, 2026 | LOST | -12.23 |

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
| 0.15–0.20 | 134 | 13% | -16% |
| 0.20–0.25 | 123 | 26% | +14% |
| 0.25–0.30 | 134 | 25% | -6% |
| 0.30–0.33 | 102 | 34% | +5% |
