# UFC fight predictions

Updated Wed Dec 09, 2026 11:32 PM ET. Refreshed automatically every day and several times on fight week; each bout's prediction is locked when its part of the card starts and graded once the result is in.

Each bout gets one consistent breakdown: each fighter's chance to win, split into KO/TKO, submission and decision, and the chance it ends in each round. The win chance blends the model with the betting market (about 80% market, the weight that has predicted best on past fights) and corrects the market's habit of underrating heavy favorites. MMA is high-variance: even the most likely single result is usually well under 50%.

The fair odds are the American odds that match the win chance with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook only offers value on a fighter when its price beats the fair line.

The three edge columns value every side of each market at its posted price: expected value (EV) is the average profit per $1 staked, from the final prediction: the win chance blended with the moneyline (which corrects the market's habit of underrating heavy favorites), and method and round chances anchored to their own props, moved only by what the blend changes. A side is an edge when its EV is at least 3%; each cell names the best side if one clears that bar, with its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, at most 3 units on one bout; else "no edge". Moneylines and props are never priced near -110, so a missing price is never assumed: without one, the round-total cell shows the model's fair odds at the line closest to even and the method cell each fighter's fair KO/TKO, submission and decision odds. Over 1.5 rounds means the fight passes 2:30 of round 2 (a decision is always over); finishes are assumed spread evenly within a round.

See the backtest (backtest.md) for how these edges did against the dataset's closing prices, next to the model alone, which finds a 3% edge in most fights and lost money on them. Treat these columns as a live test, tracked below, not as betting advice.

## UFC 335: Oliveira vs. Lopes

Saturday, December 12, 2026 · first bout locks Sat Dec 12, 5:00 PM ET

| Bout | Win chance | Fair odds | Market | Model alone | KO / Sub / Dec | Distance | Most likely result | Moneyline edge | Round total edge | Method edge |
|---|---|---|---|---|---|---|---|---|---|---|
| **Charles Oliveira** vs. **Diego Lopes**<br>LW, 5 rds | Oliveira 57% – 43% Lopes | -130 / +130 | Oliveira 58% (-155 / +130) | Oliveira 42% (+135) | Oliveira 15% / 23% / 18%<br>Lopes 23% / 7% / 14% | 32% | Oliveira by submission (23%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Oliveira +545 / +325 / +460<br>Lopes +340 / +1345 / +625 |
| **Alex Pereira** vs. **Sergei Pavlovich**<br>HW, 5 rds | Pereira 33% – 67% Pavlovich | +200 / -200 | Pereira 37% (+160 / -192) | Pereira 35% (+185) | Pereira 24% / 2% / 8%<br>Pavlovich 48% / 3% / 16% | 24% | Pavlovich by KO/TKO (48%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Pereira +320 / +6040 / +1190<br>Pavlovich +110 / +3350 / +520 |
| **Brandon Moreno** vs. **Charles Johnson**<br>FLW, 3 rds | Moreno 72% – 28% Johnson | -260 / +260 | Moreno 68% (-238 / +195) | Moreno 70% (-230) | Moreno 18% / 12% / 42%<br>Johnson 7% / 4% / 17% | 59% | Moreno by decision (42%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Moreno +460 / +735 / +135<br>Johnson +1300 / +2735 / +485 |
| **King Green** vs. **Jared Gordon**<br>CW, 3 rds | Green 71% – 29% Gordon | -245 / +245 | Green 68% (-238 / +195) | Green 65% (-185) | Green 27% / 12% / 32%<br>Gordon 10% / 4% / 14% | 46% | Green by decision (32%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Green +270 / +725 / +215<br>Gordon +855 / +2375 / +595 |
| **Damian Pinas** vs. **Chris Ewert**<br>LHW, 3 rds, UFC debut: Ewert | Pinas 92% – 8% Ewert | -1140 / +1140 | Pinas 89% (-1350 / +800) | Pinas 73% (-275) | Pinas 79% / 2% / 11%<br>Ewert 4% / 1% / 3% | 14% | Pinas by KO/TKO (79%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Pinas -370 / +4675 / +795<br>Ewert +2475 / +9900 / +2950 |
| **Kyler Phillips** vs. **Ethyn Ewing**<br>BW, 3 rds | Phillips 27% – 73% Ewing | +275 / -275 | Phillips 29% (+225 / -278) | Phillips 39% (+155) | Phillips 6% / 3% / 18%<br>Ewing 20% / 5% / 48% | 67% | Ewing by decision (48%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Phillips +1665 / +3385 / +445<br>Ewing +405 / +1955 / +105 |
| **Chase Hooper** vs. **Chris Padilla**<br>LW, 3 rds | Hooper 36% – 64% Padilla | +175 / -175 | Hooper 38% (+154 / -185) | Hooper 44% (+125) | Hooper 8% / 13% / 15%<br>Padilla 27% / 10% / 26% | 42% | Padilla by KO/TKO (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Hooper +1110 / +695 / +555<br>Padilla +265 / +880 / +280 |
| **Chris Gutierrez** vs. **Cody Haddon**<br>BW, 3 rds | Gutierrez 21% – 79% Haddon | +380 / -380 | Gutierrez 25% (+280 / -355) | Gutierrez 29% (+245) | Gutierrez 5% / 1% / 14%<br>Haddon 22% / 6% / 51% | 65% | Haddon by decision (51%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Gutierrez +1805 / +6805 / +610<br>Haddon +360 / +1480 / -105 |
| **Quentin Pasley** vs. **Junior Tafa**<br>LHW, 3 rds, UFC debut: Pasley | Pasley 76% – 24% Tafa | -310 / +310 | Pasley 75% (-355 / +280) | Pasley 52% (-110) | Pasley 37% / 21% / 18%<br>Tafa 14% / 3% / 7% | 25% | Pasley by KO/TKO (37%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Pasley +170 / +380 / +465<br>Tafa +600 / +3435 / +1300 |
| **Jacqueline Cavalcanti** vs. **Michelle Montague**<br>W-BW, 3 rds | Cavalcanti 43% – 57% Montague | +135 / -135 | Cavalcanti 42% (+130 / -155) | Cavalcanti 56% (-130) | Cavalcanti 6% / 3% / 34%<br>Montague 5% / 5% / 47% | 81% | Montague by decision (47%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Cavalcanti +1570 / +3385 / +195<br>Montague +1840 / +1910 / +115 |
| **Malcolm Wellmaker** vs. **John Yannis**<br>FW, 3 rds | Wellmaker 56% – 44% Yannis | -130 / +130 | Wellmaker 59% (-162 / +136) | Wellmaker 36% (+175) | Wellmaker 22% / 7% / 27%<br>Yannis 19% / 6% / 19% | 46% | Wellmaker by decision (27%) | Yannis (+136): EV +3.4%, 44%, stake 0.6u | no edge | no prices yet; fair KO / Sub / Dec<br>Wellmaker +360 / +1295 / +265<br>Yannis +430 / +1460 / +440 |
| **Angela Hill** vs. **Shanelle Dyer**<br>W-SW, 3 rds | Hill 19% – 81% Dyer | +415 / -415 | Hill 30% (+220 / -270) | Hill 10% (+950) | Hill 2% / 2% / 15%<br>Dyer 15% / 6% / 60% | 75% | Dyer by decision (60%) | Dyer (-270): EV +10.4%, 81%, stake 3.0u | no edge | no prices yet; fair KO / Sub / Dec<br>Hill +4090 / +6305 / +545<br>Dyer +565 / +1700 / -150 |
| **Roque Conceição** vs. **Nilson Rojas**<br>FLW, 3 rds, UFC debut: Conceição | Conceição 68% – 32% Rojas | -215 / +215 | Conceição 66% (-225 / +185) | Conceição 57% (-135) | Conceição 23% / 18% / 27%<br>Rojas 8% / 7% / 17% | 45% | Conceição by decision (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Conceição +325 / +465 / +270<br>Rojas +1200 / +1425 / +475 |

When it ends (either fighter):

| Bout | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Decision |
|---|---|---|---|---|---|---|
| Oliveira vs. Lopes | 26% | 20% | 12% | 6% | 5% | 32% |
| Pereira vs. Pavlovich | 31% | 22% | 13% | 6% | 5% | 24% |
| Moreno vs. Johnson | 20% | 14% | 7% |  |  | 59% |
| Green vs. Gordon | 28% | 17% | 9% |  |  | 46% |
| Pinas vs. Ewert | 55% | 22% | 8% |  |  | 14% |
| Phillips vs. Ewing | 16% | 11% | 6% |  |  | 67% |
| Hooper vs. Padilla | 31% | 18% | 9% |  |  | 42% |
| Gutierrez vs. Haddon | 17% | 12% | 6% |  |  | 65% |
| Pasley vs. Tafa | 44% | 22% | 9% |  |  | 25% |
| Cavalcanti vs. Montague | 9% | 7% | 4% |  |  | 81% |
| Wellmaker vs. Yannis | 28% | 17% | 9% |  |  | 46% |
| Hill vs. Dyer | 11% | 8% | 5% |  |  | 75% |
| Conceição vs. Rojas | 29% | 18% | 9% |  |  | 45% |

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
| Flyweight | 1 | Manel Kape | 1978 | 285 | 8-3 | 2026-06-20 |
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
|  | 2 | Max Holloway | 2190 | 212 | 24-9 | 2026-07-11 |
|  | 3 | Carlos Prates | 2236 | 283 | 7-1 | 2026-05-02 |
|  | 4 | Michael Morales | 2245 | 323 | 7-0 | 2025-11-15 |
|  | 5 | Sean Brady | 2132 | 263 | 9-2 | 2026-05-09 |
| Middleweight | 1 | Dricus Du Plessis | 2231 | 254 | 10-1 | 2026-07-18 |
|  | 2 | Khamzat Chimaev | 2255 | 279 | 9-1 | 2026-05-09 |
|  | 3 | Kamaru Usman | 2181 | 241 | 16-4 | 2026-07-18 |
|  | 4 | Nassourdine Imavov | 2173 | 278 | 9-2 | 2025-09-06 |
|  | 5 | Brendan Allen | 2123 | 230 | 16-4 | 2026-10-10 |
| Light Heavyweight | 1 | Magomed Ankalaev | 2188 | 243 | 13-2-1 | 2026-07-25 |
|  | 2 | Robert Whittaker | 2156 | 231 | 18-7 | 2026-07-11 |
|  | 3 | Carlos Ulberg | 2126 | 274 | 10-1 | 2026-04-11 |
|  | 4 | Paulo Costa | 2107 | 269 | 8-4 | 2026-04-11 |
|  | 5 | Dominick Reyes | 2063 | 237 | 11-5 | 2026-10-24 |
| Heavyweight | 1 | Ciryl Gane | 2350 | 261 | 12-2 | 2026-11-14 |
|  | 2 | Alexander Volkov | 2247 | 232 | 15-5 | 2026-10-24 |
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
|  | 5 | Julianna Pena | 1821 | 308 | 8-4 | 2025-06-07 |

## Current model fit

- Fitted on 5394 fights from 2016–2026.
- Market blend: 80% weight on the de-vigged price, total slope 1.28 (above 1 stretches favorites, correcting the favorite-longshot bias). Without a price: slope 1.02 on the model alone.
- Strongest win-model inputs (log-odds per standard deviation, A minus B): age -0.28, glicko_logit +0.21, strike_matchup +0.18, debut -0.13, age_decline -0.11, sapm -0.09.
