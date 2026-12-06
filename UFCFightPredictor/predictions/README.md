# UFC fight predictions

Updated Sat Dec 05, 2026 07:56 PM ET. Refreshed automatically every day and several times on fight week; each bout's prediction is locked when its part of the card starts and graded once the result is in.

Each bout gets one consistent breakdown: each fighter's chance to win, split into KO/TKO, submission and decision, and the chance it ends in each round. The win chance blends the model with the betting market (about 80% market, the weight that has predicted best on past fights) and corrects the market's habit of underrating heavy favorites. MMA is high-variance: even the most likely single result is usually well under 50%.

The fair odds are the American odds that match the win chance with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook only offers value on a fighter when its price beats the fair line.

The three edge columns value every side of each market at its posted price: expected value (EV) is the average profit per $1 staked, from the final prediction: the win chance blended with the moneyline (which corrects the market's habit of underrating heavy favorites), and method and round chances anchored to their own props, moved only by what the blend changes. A side is an edge when its EV is at least 3%; each cell names the best side if one clears that bar, with its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, at most 3 units on one bout; else "no edge". Moneylines and props are never priced near -110, so a missing price is never assumed: without one, the round-total cell shows the model's fair odds at the line closest to even and the method cell each fighter's fair KO/TKO, submission and decision odds. Over 1.5 rounds means the fight passes 2:30 of round 2 (a decision is always over); finishes are assumed spread evenly within a round.

See the backtest (backtest.md) for how these edges did against the dataset's closing prices, next to the model alone, which finds a 3% edge in most fights and lost money on them. Treat these columns as a live test, tracked below, not as betting advice.

## UFC 335: Oliveira vs. Lopes

Saturday, December 12, 2026 · first bout locks Sat Dec 12, 5:00 PM ET

| Bout | Win chance | Fair odds | Market | Model alone | KO / Sub / Dec | Distance | Most likely result | Moneyline edge | Round total edge | Method edge |
|---|---|---|---|---|---|---|---|---|---|---|
| **Charles Oliveira** vs. **Diego Lopes**<br>LW, 5 rds | Oliveira 55% – 45% Lopes | -120 / +120 | Oliveira 56% (-142 / +120) | Oliveira 42% (+135) | Oliveira 15% / 23% / 17%<br>Lopes 24% / 7% / 14% | 32% | Lopes by KO/TKO (24%) | no edge | no price yet; fair Over 2.5 +105, Under -105 | no prices yet; fair KO / Sub / Dec<br>Oliveira +570 / +345 / +480<br>Lopes +320 / +1270 / +595 |
| **Alex Pereira** vs. **Sergei Pavlovich**<br>HW, 5 rds | Pereira 31% – 69% Pavlovich | +225 / -225 | Pereira 34% (+180 / -218) | Pereira 35% (+185) | Pereira 22% / 1% / 7%<br>Pavlovich 50% / 3% / 17% | 24% | Pavlovich by KO/TKO (50%) | no edge | no price yet; fair Over 1.5 -140, Under +140 | no prices yet; fair KO / Sub / Dec<br>Pereira +355 / +6615 / +1295<br>Pavlovich +100 / +3195 / +500 |
| **Brandon Moreno** vs. **Charles Johnson**<br>FLW, 3 rds | Moreno 69% – 31% Johnson | -225 / +225 | Moreno 64% (-205 / +170) | Moreno 70% (-230) | Moreno 17% / 11% / 41%<br>Johnson 8% / 4% / 19% | 60% | Moreno by decision (41%) | Moreno (-205): EV +3.2%, 69%, stake 1.6u | no price yet; fair Over 2.5 -170, Under +170 | no prices yet; fair KO / Sub / Dec<br>Moreno +485 / +775 / +145<br>Johnson +1165 / +2440 / +430 |
| **Damian Pinas** vs. **Chris Ewert**<br>MW, 3 rds, UFC debut: Ewert | Pinas 73% – 27% Ewert | -270 / +270 | no line yet | Pinas 73% (-270) | Pinas 57% / 2% / 13%<br>Ewert 10% / 4% / 13% | 26% | Pinas by KO/TKO (57%) | no line yet | no price yet; fair Over 1.5 +115, Under -115 | no prices yet; fair KO / Sub / Dec<br>Pinas -135 / +4610 / +645<br>Ewert +890 / +2305 / +680 |
| **Kyler Phillips** vs. **Ethyn Ewing**<br>BW, 3 rds | Phillips 27% – 73% Ewing | +275 / -275 | Phillips 29% (+225 / -278) | Phillips 39% (+155) | Phillips 6% / 3% / 18%<br>Ewing 20% / 5% / 48% | 67% | Ewing by decision (48%) | no edge | no price yet; fair Over 2.5 -230, Under +230 | no prices yet; fair KO / Sub / Dec<br>Phillips +1665 / +3385 / +445<br>Ewing +405 / +1955 / +105 |
| **Chase Hooper** vs. **Chris Padilla**<br>LW, 3 rds | Hooper 31% – 69% Padilla | +225 / -225 | Hooper 32% (+195 / -238) | Hooper 44% (+125) | Hooper 7% / 11% / 13%<br>Padilla 30% / 11% / 28% | 42% | Padilla by KO/TKO (30%) | no edge | no price yet; fair Over 2.5 +115, Under -115 | no prices yet; fair KO / Sub / Dec<br>Hooper +1315 / +845 / +660<br>Padilla +240 / +790 / +250 |
| **Chris Gutierrez** vs. **Cody Haddon**<br>BW, 3 rds | Gutierrez 22% – 78% Haddon | +350 / -350 | Gutierrez 27% (+260 / -325) | Gutierrez 29% (+245) | Gutierrez 6% / 2% / 15%<br>Haddon 21% / 6% / 50% | 65% | Haddon by decision (50%) | no edge | no price yet; fair Over 2.5 -215, Under +215 | no prices yet; fair KO / Sub / Dec<br>Gutierrez +1690 / +6360 / +570<br>Haddon +370 / +1515 / -100 |
| **Quentin Pasley** vs. **Junior Tafa**<br>LHW, 3 rds, UFC debut: Pasley | Pasley 76% – 24% Tafa | -310 / +310 | Pasley 75% (-355 / +280) | Pasley 52% (-110) | Pasley 37% / 21% / 18%<br>Tafa 14% / 3% / 7% | 25% | Pasley by KO/TKO (37%) | no edge | no price yet; fair Over 1.5 +120, Under -120 | no prices yet; fair KO / Sub / Dec<br>Pasley +170 / +380 / +465<br>Tafa +600 / +3435 / +1300 |
| **Jacqueline Cavalcanti** vs. **Michelle Montague**<br>W-BW, 3 rds | Cavalcanti 45% – 55% Montague | +120 / -120 | Cavalcanti 44% (+120 / -142) | Cavalcanti 56% (-130) | Cavalcanti 6% / 3% / 36%<br>Montague 5% / 5% / 45% | 81% | Montague by decision (45%) | no edge | no price yet; fair Over 2.5 -480, Under +480 | no prices yet; fair KO / Sub / Dec<br>Cavalcanti +1495 / +3205 / +180<br>Montague +1915 / +2000 / +120 |
| **Roque Conceição** vs. **Nilson Rojas**<br>FLW, 3 rds, UFC debut: Conceição | Conceição 57% – 43% Rojas | -135 / +135 | no line yet | Conceição 57% (-135) | Conceição 20% / 14% / 23%<br>Rojas 10% / 9% / 23% | 46% | Rojas by decision (23%) | no line yet | no price yet; fair Over 2.5 -100, Under +100 | no prices yet; fair KO / Sub / Dec<br>Conceição +410 / +595 / +330<br>Rojas +860 / +995 / +330 |

When it ends (either fighter):

| Bout | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Decision |
|---|---|---|---|---|---|---|
| Oliveira vs. Lopes | 26% | 20% | 12% | 6% | 5% | 32% |
| Pereira vs. Pavlovich | 31% | 22% | 13% | 6% | 5% | 24% |
| Moreno vs. Johnson | 20% | 13% | 7% |  |  | 60% |
| Pinas vs. Ewert | 43% | 22% | 9% |  |  | 26% |
| Phillips vs. Ewing | 16% | 11% | 6% |  |  | 67% |
| Hooper vs. Padilla | 31% | 18% | 9% |  |  | 42% |
| Gutierrez vs. Haddon | 17% | 12% | 6% |  |  | 65% |
| Pasley vs. Tafa | 44% | 22% | 9% |  |  | 25% |
| Cavalcanti vs. Montague | 9% | 7% | 4% |  |  | 81% |
| Conceição vs. Rojas | 28% | 17% | 9% |  |  | 46% |

## How the 2026 predictions have done

| Predictor | Fights | Log loss | Brier | Winners |
|---|---|---|---|---|
| Final prediction | 513 | 0.6195 | 0.215 | 64.5% |
| Model alone (before the market) | 513 | 0.6360 | 0.222 | 62.8% |
| Glicko-2 rating alone | 513 | 0.6836 | 0.245 | 57.1% |
| Final, on fights with a price | 178 | 0.5454 | 0.183 | 73.6% |
| Market price when predicted | 178 | 0.5556 | 0.186 | 74.2% |
| Coin flip | 513 | 0.6931 | 0.250 | – |

Log loss scores the win chances (lower is better; a coin flip scores 0.693, and the betting market about 0.61). Brier is the squared error of the win chance. Picking every betting favorite already gets about two thirds of winners right, so the win rate says little on its own.

- Winner and method (six outcomes): log loss 1.571 on 512 fights, against 1.792 for guessing uniformly. The single most likely result happened 34% of the time.
- Went the distance: predicted 48% on average, actual 43%.

449 of these fights happened before the predictor went live. They are backfilled walk-forward (each fight predicted from earlier fights only, with models fitted on earlier years) using the odds dataset's approximate closing prices, which run only through March 2026, so later backfilled fights use the model alone. Every fight since is graded on the prediction logged before it started.

### Edge record

Every edge logged with a live prediction (the last one before the fight), at the stake and price logged with it; edges logged before edges were priced from the final prediction are left out. Pushes return the stake (a no contest voids every bet; a draw refunds the moneyline). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Moneyline | 12 | 8-4-0 | 26.4 | +1.82 | +6.9% | +5.3% |
| Round total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Method of victory | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

### Latest results: UFC Fight Night: Procházka vs. Stirling

| Bout | Predicted | Result | Chance given to the winner | Chance given to the exact result |
|---|---|---|---|---|
| Jiří Procházka vs. Navajo Stirling | Stirling 66% | Navajo Stirling by KO/TKO, R2 | 66% | 49% |
| Aljamain Sterling vs. Kevin Vallejos | Vallejos 56% | Kevin Vallejos by decision | 56% | 29% |
| Dan Hooker vs. Brian Ortega | Hooker 62% | Dan Hooker by decision | 62% | 26% |
| Kyoji Horiguchi vs. Asu Almabayev | Horiguchi 62% | Kyoji Horiguchi by decision | 62% | 38% |
| Jared Cannonier vs. Ikram Aliskerov | Aliskerov 80% | Ikram Aliskerov by decision | 80% | 38% |
| Aleksandre Topuria vs. Santiago Luna | Topuria 69% | Santiago Luna by decision | 31% | 19% |
| Shamil Gaziev vs. Tallison Teixeira | Gaziev 58% | Tallison Teixeira by decision | 42% | 13% |
| Amir Albazi vs. Alessandro Costa | Costa 51% | Amir Albazi by submission, R3 | 49% | 9% |
| Jake Matthews vs. Tahir Abdullayev | Matthews 69% | Tahir Abdullayev by decision | 31% | 16% |
| Nikolas Motta vs. Dom Mar Fan | Fan 67% | Dom Mar Fan by decision | 67% | 30% |
| Diyar Nurgozhay vs. Alik Lorenz | Nurgozhay 73% | Diyar Nurgozhay by KO/TKO, R2 | 73% | 44% |
| Shoaib Yousaf vs. John Mitchell | Mitchell 57% | John Mitchell by KO/TKO, R1 | 57% | 19% |

14 locked predictions are waiting for official results.

## Top fighters by division

Glicko-2 rating from UFC results, with finishes counting as clearer wins than decisions. ± is two rating deviations (fighters with few or old fights are less certain), and the ranking uses the rating minus that margin so an unproven fighter does not top a division on one big win. Active fighters only (a fight in the last two years).

| Division | # | Fighter | Rating | ± | UFC record | Last fight |
|---|---|---|---|---|---|---|
| Flyweight | 1 | Manel Kape | 1978 | 284 | 8-3 | 2026-06-20 |
|  | 2 | Joshua Van | 1942 | 262 | 11-1 | 2026-09-19 |
|  | 3 | Brandon Moreno | 1895 | 238 | 12-7-2 | 2026-09-12 |
|  | 4 | Alexandre Pantoja | 1894 | 238 | 14-5 | 2026-09-19 |
|  | 5 | Tatsuro Taira | 1963 | 319 | 8-2 | 2026-05-09 |
| Bantamweight | 1 | Petr Yan | 2147 | 229 | 13-4 | 2026-10-24 |
|  | 2 | Merab Dvalishvili | 2128 | 226 | 14-4 | 2026-10-24 |
|  | 3 | Song Yadong | 2064 | 226 | 13-4-1 | 2026-08-29 |
|  | 4 | Cory Sandhagen | 2059 | 233 | 11-6 | 2026-07-11 |
|  | 5 | Sean O'Malley | 2059 | 245 | 12-3 | 2026-06-14 |
| Featherweight | 1 | Alexander Volkanovski | 2214 | 227 | 16-3 | 2026-10-24 |
|  | 2 | Diego Lopes | 2145 | 268 | 7-3 | 2026-06-14 |
|  | 3 | Aljamain Sterling | 2073 | 222 | 18-6 | 2026-11-21 |
|  | 4 | Jean Silva | 2075 | 302 | 7-1 | 2026-09-12 |
|  | 5 | Jose Aldo | 2015 | 247 | 14-9 | 2025-05-10 |
| Lightweight | 1 | Ilia Topuria | 2274 | 297 | 9-1 | 2026-06-14 |
|  | 2 | Justin Gaethje | 2193 | 241 | 11-5 | 2026-06-14 |
|  | 3 | Charles Oliveira | 2146 | 213 | 25-11 | 2026-03-07 |
|  | 4 | Arman Tsarukyan | 2148 | 268 | 11-2 | 2026-09-19 |
|  | 5 | Dustin Poirier | 2096 | 231 | 22-9 | 2025-07-19 |
| Welterweight | 1 | Islam Makhachev | 2278 | 234 | 18-1 | 2026-08-15 |
|  | 2 | Shavkat Rakhmonov | 2401 | 408 | 7-0 | 2024-12-07 |
|  | 3 | Max Holloway | 2190 | 212 | 24-9 | 2026-07-11 |
|  | 4 | Carlos Prates | 2236 | 283 | 7-1 | 2026-05-02 |
|  | 5 | Michael Morales | 2245 | 323 | 7-0 | 2025-11-15 |
| Middleweight | 1 | Dricus Du Plessis | 2231 | 254 | 10-1 | 2026-07-18 |
|  | 2 | Khamzat Chimaev | 2255 | 278 | 9-1 | 2026-05-09 |
|  | 3 | Kamaru Usman | 2181 | 241 | 16-4 | 2026-07-18 |
|  | 4 | Nassourdine Imavov | 2173 | 278 | 9-2 | 2025-09-06 |
|  | 5 | Brendan Allen | 2123 | 230 | 16-4 | 2026-10-10 |
| Light Heavyweight | 1 | Magomed Ankalaev | 2188 | 243 | 13-2-1 | 2026-07-25 |
|  | 2 | Robert Whittaker | 2156 | 231 | 18-7 | 2026-07-11 |
|  | 3 | Carlos Ulberg | 2126 | 274 | 10-1 | 2026-04-11 |
|  | 4 | Paulo Costa | 2107 | 269 | 8-4 | 2026-04-11 |
|  | 5 | Dominick Reyes | 2063 | 237 | 11-5 | 2026-10-24 |
| Heavyweight | 1 | Ciryl Gane | 2350 | 261 | 12-2 | 2026-11-14 |
|  | 2 | Alexander Volkov | 2247 | 231 | 15-5 | 2026-10-24 |
|  | 3 | Alex Pereira | 2268 | 256 | 10-3 | 2026-06-14 |
|  | 4 | Tom Aspinall | 2279 | 303 | 8-1 | 2025-10-25 |
|  | 5 | Curtis Blaydes | 2162 | 240 | 15-6 | 2026-09-12 |
| Women's Strawweight | 1 | Tatiana Suarez | 2021 | 296 | 10-1 | 2026-11-07 |
|  | 2 | Virna Jandiroba | 1834 | 243 | 9-5 | 2026-11-07 |
|  | 3 | Mackenzie Dern | 1797 | 231 | 12-5 | 2026-08-15 |
|  | 4 | Gillian Robertson | 1785 | 233 | 14-7 | 2026-08-15 |
|  | 5 | Jessica Andrade | 1753 | 222 | 17-13 | 2025-08-16 |
| Women's Flyweight | 1 | Valentina Shevchenko | 1998 | 256 | 15-3-1 | 2025-11-15 |
|  | 2 | Zhang Weili | 1981 | 259 | 10-3 | 2025-11-15 |
|  | 3 | Erin Blanchfield | 1984 | 286 | 8-2 | 2026-10-17 |
|  | 4 | Natalia Silva | 2007 | 312 | 9-0 | 2026-10-03 |
|  | 5 | Manon Fiorot | 1961 | 289 | 8-2 | 2026-09-12 |
| Women's Bantamweight | 1 | Kayla Harrison | 2165 | 401 | 4-0 | 2026-11-14 |
|  | 2 | Amanda Nunes | 1981 | 280 | 16-3 | 2026-11-14 |
|  | 3 | Luana Santos | 1846 | 323 | 7-1 | 2026-10-31 |
|  | 4 | Ketlen Vieira | 1773 | 251 | 10-5 | 2026-05-16 |
|  | 5 | Julianna Pena | 1821 | 307 | 8-4 | 2025-06-07 |

## Current model fit

- Fitted on 5394 fights from 2016–2026.
- Market blend: 80% weight on the de-vigged price, total slope 1.28 (above 1 stretches favorites, correcting the favorite-longshot bias). Without a price: slope 1.02 on the model alone.
- Strongest win-model inputs (log-odds per standard deviation, A minus B): age -0.28, glicko_logit +0.21, strike_matchup +0.18, debut -0.13, age_decline -0.11, sapm -0.09.
