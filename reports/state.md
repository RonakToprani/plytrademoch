# Poly underdog paper state — 2026-12-31T13:38:31.271405+00:00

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
- open **24** ($404.70)  ·  settled **641** (140W / 501L)
- realized P&L **$-612.64**  ·  ROI **-6.2%** (backtest exp ~+20.3%)  ·  win **22%** (exp ~29.6%)
- last scan: 2026-12-31T13:02:36.570180+00:00

## Open positions
| market | side | entry | stake | resolves |
|---|---|---|---|---|
| Will Elif Eralp be the next Governing Mayor of Berli | No | 0.304 | $16.52 | 2026-09-20T23:59:07.655567+00:00 |
| Will Russia capture all of Chasiv Yar by December 31 | Yes | 0.189 | $12.23 | 2027-01-01T04:59:10.476890+00:00 |
| Will USD be between 3.0M and 3.5M Iranian rials on D | Yes | 0.220 | $19.43 | 2026-12-31T23:59:10.021418+00:00 |
| Houthis capture Taiz city by December 31? | Yes | 0.179 | $14.72 | 2027-01-01T04:59:09.925398+00:00 |
| Will there be at least 10000 measles cases in the U. | No | 0.241 | $20.95 | 2027-01-01T04:59:11.114468+00:00 |
| Will 4 Jensen Huang affairs be reported by December  | No | 0.330 | $15.89 | 2027-01-01T04:59:11.883695+00:00 |
| Will Bitcoin reach $55,000 in December? | Yes | 0.170 | $14.59 | 2027-01-01T05:00:12.587302+00:00 |
| Will Bitcoin reach $55,000 by December 31, 2026? | Yes | 0.172 | $15.42 | 2027-01-01T05:00:13.323013+00:00 |
| Will Sheikh Hasina return to Bangladesh by December  | Yes | 0.203 | $18.47 | 2027-01-01T04:59:14.140815+00:00 |
| Will NVIDIA be the second-largest company in the wor | Yes | 0.251 | $20.67 | 2027-01-01T04:59:14.856567+00:00 |
| Will Ethereum dip to $1,400 in December? | Yes | 0.200 | $18.47 | 2027-01-01T05:00:15.542449+00:00 |
| Will any AI model reach a Chatbot Arena score of at  | Yes | 0.230 | $20.93 | 2027-01-01T04:59:16.335247+00:00 |
| Will Export-control chip security become law this ye | No | 0.330 | $15.89 | 2027-01-01T04:59:11.121949+00:00 |
| Next Muse Spark (1.4+) released by December 31, 2026 | Yes | 0.179 | $12.23 | 2027-01-01T04:59:11.879341+00:00 |
| Will the highest score achieved by a SpaceXAI Grok m | Yes | 0.326 | $20.79 | 2027-01-01T04:59:12.019002+00:00 |
| Will the total domestic gross for "The Hunger Games: | No | 0.210 | $13.81 | 2027-01-01T04:59:09.642119+00:00 |
| Next Grok Model (4.8+) released by December 31, 2026 | Yes | 0.330 | $14.66 | 2027-01-01T04:59:11.813696+00:00 |
| Will Max Martin attend Taylor Swift's wedding? | Yes | 0.290 | $11.19 | 2026-12-31T00:00:12.390004+00:00 |
| Will Frank Ocean release a new song in 2026? | Yes | 0.285 | $16.68 | 2027-01-02T07:59:10.843373+00:00 |
| US x Iran effective ceasefire continues through Janu | No | 0.260 | $18.61 | 2027-01-09T04:59:10.084754+00:00 |
| US x Cuba effective ceasefire continues through Janu | No | 0.190 | $17.20 | 2027-01-06T04:59:11.057141+00:00 |
| Israel x Iran ceasefire continues through January 5, | No | 0.200 | $17.87 | 2027-01-06T04:59:10.452346+00:00 |
| Will Bitcoin reach $52,000 December 28-January 3? | No | 0.260 | $18.61 | 2027-01-04T05:00:10.771837+00:00 |
| Will the price of Bitcoin be above $52,000 on Decemb | Yes | 0.272 | $18.87 | 2026-12-31T17:00:11.383192+00:00 |

## Settled
| market | result | P&L |
|---|---|---|
| Israel military action against Lebanon on December 2 | WON | +34.20 |
| Will Bitcoin reach $49,000 on December 28? | LOST | -17.22 |
| W15 Monastir: Amarni Banks vs Gala Ivanovic | LOST | -17.22 |
| Will the price of Bitcoin be above $50,000 on Decemb | LOST | -18.27 |
| Will Bitcoin reach $50,000 on December 26? | LOST | -16.63 |
| W15 Monastir: Gala Ivanovic vs Sophia Biolay | LOST | -21.08 |
| Will the price of Bitcoin be above $50,000 on Decemb | LOST | -13.28 |
| Will the price of Bitcoin be above $50,000 on Decemb | LOST | -16.47 |
| Will Bitcoin reach $50,000 on December 24? | LOST | -16.52 |
| Will "Avengers: Doomsday" gross at least $130M on it | WON | +64.70 |
| Exact Score: Any Other Score? | LOST | -12.49 |
| Will the price of Bitcoin be above $48,000 on Decemb | WON | +69.38 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -14.65 |
| Will Bitcoin reach $52,000 December 21-27? | LOST | -16.93 |
| Will Bitcoin reach $50,000 on December 22? | LOST | -14.20 |
| Will Spotify's top song on Christmas 2026 be 'All I  | LOST | -17.57 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -20.26 |
| Next Claude Opus (5.6+) released by December 21, 202 | LOST | -19.43 |
| Spread: Spurs (-15.5) | LOST | -13.41 |
| Exact Score: Any Other Score? | LOST | -12.23 |
| Exact Score: Any Other Score? | LOST | -14.59 |
| Will the price of Bitcoin be above $48,000 on Decemb | LOST | -19.43 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -19.93 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -20.42 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -20.95 |
| US x Iran effective ceasefire continues through Dece | LOST | -19.93 |
| Exact Score: Any Other Score? | LOST | -10.93 |
| Will the price of Bitcoin be above $46,000 on Decemb | WON | +44.23 |
| Will Ethereum dip to $1,300 December 14-20? | LOST | -14.59 |
| Will the price of Ethereum be above $1,400 on Decemb | LOST | -17.96 |
| Will Bitcoin reach $47,000 on December 17? | LOST | -20.67 |
| Will Ethereum reach $1,500 December 14-20? | WON | +56.06 |
| Map Handicap: FNC (-1.5) vs magic (+1.5) | LOST | -18.61 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -16.47 |
| Will Loki die in Avengers: Doomsday? | LOST | -15.23 |
| Will Bitcoin dip to $42,000 on December 16? | LOST | -20.26 |
| U.S. anti-cartel operation outside of the U.S. by De | LOST | -16.58 |
| Will Bitcoin dip to $43,000 on December 15? | LOST | -15.23 |
| Will the price of Bitcoin be above $42,000 on Decemb | LOST | -10.93 |
| Will Northampton Town FC vs. Exeter City FC end in a | WON | +33.77 |
| Will the price of Bitcoin be above $42,000 on Decemb | LOST | -20.17 |
| Will "Avengers: Doomsday" Opening Weekend Box Office | WON | +73.03 |
| Will Bitcoin dip to $38,000 December 14-20? | LOST | -12.23 |
| Will the price of Bitcoin be above $44,000 on Decemb | LOST | -20.01 |
| Next Claude Opus (5.6+) released by December 15, 202 | LOST | -10.93 |
| Russia x Ukraine major prisoner exchange by December | WON | +38.19 |
| Will the Central Bank of Chile make no change to the | WON | +69.38 |
| Will "Avengers: Doomsday" Opening Weekend Box Office | LOST | -13.54 |
| Will the price of Bitcoin be above $46,000 on Decemb | LOST | -19.93 |
| Exact Score: Any Other Score? | LOST | -14.59 |
| Will the price of Bitcoin be above $48,000 on Decemb | LOST | -16.63 |
| Iran full airspace closure by December 15, 2026? | LOST | -20.30 |
| Will Bitcoin dip to $47,000 on December 12? | LOST | -20.42 |
| Will the price of Ethereum be above $1,500 on Decemb | LOST | -13.54 |
| Will the price of Bitcoin be above $48,000 on Decemb | LOST | -19.93 |
| Will Russia and Ukraine hold any diplomatic meeting  | LOST | -12.14 |
| Will GPT Astra 6.3+ be released on December 11, 2026 | LOST | -17.53 |
| Exact Score: Any Other Score? | LOST | -16.53 |
| Map Handicap: FURIA (-1.5) vs Spirit (+1.5) | LOST | -17.92 |
| Trump declassifies new UFO files by December 15? | LOST | -17.67 |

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
| 0.15–0.20 | 163 | 16% | +2% |
| 0.20–0.25 | 150 | 24% | +5% |
| 0.25–0.30 | 163 | 24% | -10% |
| 0.30–0.33 | 148 | 26% | -19% |
