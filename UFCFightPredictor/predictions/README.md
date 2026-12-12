# UFC fight predictions

Updated Sat Dec 12, 2026 01:45 AM ET. Refreshed automatically every day and several times on fight week; each bout's prediction is locked when its part of the card starts and graded once the result is in.

Each bout gets one consistent breakdown: each fighter's chance to win, split into KO/TKO, submission and decision, and the chance it ends in each round. The win chance blends the model with the betting market (about 80% market, the weight that has predicted best on past fights) and corrects the market's habit of underrating heavy favorites. MMA is high-variance: even the most likely single result is usually well under 50%.

The fair odds are the American odds that match the win chance with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook only offers value on a fighter when its price beats the fair line.

The three edge columns value every side of each market at its posted price: expected value (EV) is the average profit per $1 staked, from the final prediction: the win chance blended with the moneyline (which corrects the market's habit of underrating heavy favorites), and method and round chances anchored to their own props, moved only by what the blend changes. A side is an edge when its EV is at least 3%; each cell names the best side if one clears that bar, with its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, at most 3 units on one bout; else "no edge". Moneylines and props are never priced near -110, so a missing price is never assumed: without one, the round-total cell shows the model's fair odds at the line closest to even and the method cell each fighter's fair KO/TKO, submission and decision odds. Over 1.5 rounds means the fight passes 2:30 of round 2 (a decision is always over); finishes are assumed spread evenly within a round.

See the backtest (backtest.md) for how these edges did against the dataset's closing prices, next to the model alone, which finds a 3% edge in most fights and lost money on them. Treat these columns as a live test, tracked below, not as betting advice.

## UFC 335: Oliveira vs. Lopes

Saturday, December 12, 2026 · first bout locks Sat Dec 12, 5:00 PM ET

| Bout | Win chance | Fair odds | Market | Model alone | KO / Sub / Dec | Distance | Most likely result | Moneyline edge | Round total edge | Method edge |
|---|---|---|---|---|---|---|---|---|---|---|
| **Charles Oliveira** vs. **Diego Lopes**<br>LW, 5 rds | Oliveira 57% – 43% Lopes | -130 / +130 | Oliveira 58% (-155 / +130) | Oliveira 42% (+135) | Oliveira 15% / 23% / 18%<br>Lopes 23% / 7% / 14% | 32% | Oliveira by submission (23%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Oliveira +545 / +330 / +460<br>Lopes +340 / +1350 / +630 |
| **Alex Pereira** vs. **Sergei Pavlovich**<br>HW, 5 rds | Pereira 34% – 66% Pavlovich | +195 / -195 | Pereira 38% (+154 / -185) | Pereira 35% (+185) | Pereira 24% / 2% / 8%<br>Pavlovich 47% / 3% / 16% | 24% | Pavlovich by KO/TKO (47%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Pereira +310 / +5895 / +1165<br>Pavlovich +110 / +3410 / +525 |
| **Brandon Moreno** vs. **Charles Johnson**<br>FLW, 3 rds | Moreno 73% – 27% Johnson | -265 / +265 | Moreno 68% (-245 / +200) | Moreno 70% (-230) | Moreno 18% / 12% / 42%<br>Johnson 7% / 3% / 17% | 59% | Moreno by decision (42%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Moreno +455 / +715 / +135<br>Johnson +1330 / +2765 / +495 |
| **King Green** vs. **Jared Gordon**<br>CW, 3 rds | Green 71% – 29% Gordon | -240 / +240 | Green 67% (-230 / +190) | Green 65% (-185) | Green 27% / 12% / 32%<br>Gordon 11% / 4% / 15% | 46% | Green by decision (32%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Green +270 / +735 / +215<br>Gordon +835 / +2315 / +585 |
| **Damian Pinas** vs. **Chris Ewert**<br>LHW, 3 rds, UFC debut: Ewert | Pinas 91% – 9% Ewert | -1065 / +1065 | Pinas 89% (-1200 / +750) | Pinas 74% (-280) | Pinas 78% / 2% / 11%<br>Ewert 4% / 1% / 3% | 15% | Pinas by KO/TKO (78%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Pinas -355 / +4780 / +780<br>Ewert +2320 / +9900 / +2770 |
| **Kyler Phillips** vs. **Ethyn Ewing**<br>BW, 3 rds | Phillips 26% – 74% Ewing | +280 / -280 | Phillips 29% (+230 / -285) | Phillips 39% (+155) | Phillips 6% / 3% / 18%<br>Ewing 20% / 5% / 49% | 67% | Ewing by decision (49%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Phillips +1710 / +3455 / +455<br>Ewing +405 / +1945 / +105 |
| **Chase Hooper** vs. **Chris Padilla**<br>LW, 3 rds | Hooper 37% – 63% Padilla | +175 / -175 | Hooper 38% (+150 / -180) | Hooper 44% (+125) | Hooper 8% / 13% / 15%<br>Padilla 27% / 10% / 26% | 42% | Padilla by KO/TKO (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Hooper +1090 / +685 / +545<br>Padilla +270 / +890 / +285 |
| **Chris Gutierrez** vs. **Cody Haddon**<br>BW, 3 rds | Gutierrez 21% – 79% Haddon | +385 / -385 | Gutierrez 25% (+285 / -360) | Gutierrez 29% (+245) | Gutierrez 5% / 1% / 14%<br>Haddon 22% / 6% / 51% | 65% | Haddon by decision (51%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Gutierrez +1840 / +6960 / +615<br>Haddon +360 / +1475 / -105 |
| **Quentin Pasley** vs. **Junior Tafa**<br>CW, 3 rds, UFC debut: Pasley | Pasley 75% – 25% Tafa | -300 / +300 | Pasley 74% (-345 / +275) | Pasley 50% (+100) | Pasley 23% / 27% / 24%<br>Tafa 10% / 4% / 11% | 36% | Pasley by submission (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Pasley +330 / +270 / +310<br>Tafa +890 / +2460 / +795 |
| **Jacqueline Cavalcanti** vs. **Michelle Montague**<br>W-BW, 3 rds | Cavalcanti 42% – 58% Montague | +140 / -140 | Cavalcanti 41% (+136 / -162) | Cavalcanti 56% (-130) | Cavalcanti 6% / 3% / 33%<br>Montague 5% / 5% / 48% | 81% | Montague by decision (48%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Cavalcanti +1605 / +3495 / +200<br>Montague +1810 / +1875 / +110 |
| **Malcolm Wellmaker** vs. **John Yannis**<br>FW, 3 rds | Wellmaker 55% – 45% Yannis | -120 / +120 | Wellmaker 58% (-155 / +130) | Wellmaker 36% (+175) | Wellmaker 21% / 7% / 27%<br>Yannis 19% / 7% / 19% | 46% | Wellmaker by decision (27%) | Yannis (+130): EV +3.5%, 45%, stake 0.7u | no edge | no prices yet; fair KO / Sub / Dec<br>Wellmaker +370 / +1330 / +275<br>Yannis +415 / +1415 / +425 |
| **Angela Hill** vs. **Shanelle Dyer**<br>W-SW, 3 rds | Hill 19% – 81% Dyer | +435 / -435 | Hill 29% (+230 / -285) | Hill 10% (+945) | Hill 2% / 1% / 15%<br>Dyer 15% / 6% / 60% | 75% | Dyer by decision (60%) | Dyer (-285): EV +9.9%, 81%, stake 3.0u | no edge | no prices yet; fair KO / Sub / Dec<br>Hill +4265 / +6600 / +575<br>Dyer +555 / +1660 / -150 |
| **Roque Conceição** vs. **Nilson Rojas**<br>FLW, 3 rds, UFC debut: Conceição | Conceição 68% – 32% Rojas | -210 / +210 | Conceição 66% (-218 / +180) | Conceição 57% (-135) | Conceição 23% / 18% / 27%<br>Rojas 8% / 7% / 18% | 45% | Conceição by decision (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Conceição +335 / +460 / +270<br>Rojas +1175 / +1370 / +465 |

When it ends (either fighter):

| Bout | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Decision |
|---|---|---|---|---|---|---|
| Oliveira vs. Lopes | 26% | 19% | 12% | 6% | 5% | 32% |
| Pereira vs. Pavlovich | 31% | 22% | 13% | 6% | 5% | 24% |
| Moreno vs. Johnson | 20% | 14% | 7% |  |  | 59% |
| Green vs. Gordon | 28% | 17% | 9% |  |  | 46% |
| Pinas vs. Ewert | 54% | 22% | 8% |  |  | 15% |
| Phillips vs. Ewing | 16% | 11% | 6% |  |  | 67% |
| Hooper vs. Padilla | 31% | 18% | 9% |  |  | 42% |
| Gutierrez vs. Haddon | 17% | 12% | 6% |  |  | 65% |
| Pasley vs. Tafa | 35% | 20% | 9% |  |  | 36% |
| Cavalcanti vs. Montague | 9% | 7% | 4% |  |  | 81% |
| Wellmaker vs. Yannis | 28% | 17% | 9% |  |  | 46% |
| Hill vs. Dyer | 12% | 9% | 5% |  |  | 75% |
| Conceição vs. Rojas | 29% | 18% | 9% |  |  | 45% |

## How the 2026 predictions have done

| Predictor | Fights | Log loss | Brier | Winners |
|---|---|---|---|---|
| Final prediction | 528 | 0.6198 | 0.215 | 64.6% |
| Model alone (before the market) | 528 | 0.6341 | 0.221 | 62.7% |
| Glicko-2 rating alone | 528 | 0.6823 | 0.244 | 57.4% |
| Final, on fights with a price | 190 | 0.5518 | 0.186 | 73.2% |
| Market price when predicted | 190 | 0.5637 | 0.190 | 73.7% |
| Coin flip | 528 | 0.6931 | 0.250 | – |

Log loss scores the win chances (lower is better; a coin flip scores 0.693, and the betting market about 0.61). Brier is the squared error of the win chance. Picking every betting favorite already gets about two thirds of winners right, so the win rate says little on its own.

- Winner and method (six outcomes): log loss 1.568 on 527 fights, against 1.792 for guessing uniformly. The single most likely result happened 35% of the time.
- Went the distance: predicted 48% on average, actual 44%.

450 of these fights happened before the predictor went live. They are backfilled walk-forward (each fight predicted from earlier fights only, with models fitted on earlier years) using the odds dataset's approximate closing prices, which run only through March 2026, so later backfilled fights use the model alone. Every fight since is graded on the prediction logged before it started.

### Edge record

Every edge logged with a live prediction (the last one before the fight), at the stake and price logged with it; edges logged before edges were priced from the final prediction are left out. Pushes return the stake (a no contest voids every bet; a draw refunds the moneyline). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Moneyline | 14 | 10-4-0 | 30.7 | +7.20 | +23.5% | +6.2% |
| Round total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Method of victory | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

### Latest results: UFC Fight Night: Adesanya vs Kopylov

| Bout | Predicted | Result | Chance given to the winner | Chance given to the exact result |
|---|---|---|---|---|
| Israel Adesanya vs. Roman Kopylov | Adesanya 63% | Roman Kopylov by decision | 37% | 10% |
| Ian Machado Garry vs. Yaroslav Amosov | Garry 55% | Ian Machado Garry by KO/TKO, R4 | 55% | 23% |
| Luke Riley vs. Gabriel Santos | Riley 56% | Luke Riley by decision | 56% | 28% |
| Levan Chokheli vs. Islam Dulatov | Dulatov 59% | Levan Chokheli by decision | 41% | 17% |
| Mairon Santos vs. Akbar Abdullaev | Abdullaev 68% | Mairon Santos by KO/TKO, R2 | 32% | 13% |
| Magomed Tuchalov vs. Ion Cutelaba | Tuchalov 66% | Magomed Tuchalov by decision | 66% | 24% |
| Uran Satybaldiev vs. Ivan Gnizditskiy | Satybaldiev 57% | Uran Satybaldiev by KO/TKO, R2 | 57% | 27% |
| Abdul Hussein vs. Hecher Sosa | Hussein 68% | Abdul Hussein by decision | 68% | 26% |
| Mateusz Rębecki vs. Elves Brener | Rębecki 57% | Elves Brener by KO/TKO, R2 | 43% | 18% |
| Modestino Rodrigues vs. Matthieu Letho Duclos | Duclos 56% | Matthieu Letho Duclos by decision | 56% | 19% |
| Bruno Silva vs. Jafel Filho | Filho 55% | Jafel Filho by submission, R1 | 55% | 30% |
| Pavel Andrusca vs. Mehemmedeli Osmanli | Andrusca 63% | Pavel Andrusca by decision | 63% | 39% |
| Pavel Andrusca vs. Mahammadali Osmanli | Andrusca 83% | Pavel Andrusca by decision | 83% | 50% |
| Marco Tulio vs. JunYong Park | Tulio 59% | JunYong Park by decision | 41% | 16% |
| Anvarbek Daniyalbekov vs. Robert Bryczek | Daniyalbekov 73% | Anvarbek Daniyalbekov by decision | 73% | 35% |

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
|  | 5 | Ian Machado Garry | 2178 | 260 | 11-2 | 2026-12-05 |
| Middleweight | 1 | Dricus Du Plessis | 2231 | 254 | 10-1 | 2026-07-18 |
|  | 2 | Khamzat Chimaev | 2255 | 279 | 9-1 | 2026-05-09 |
|  | 3 | Kamaru Usman | 2181 | 241 | 16-4 | 2026-07-18 |
|  | 4 | Nassourdine Imavov | 2173 | 278 | 9-2 | 2025-09-06 |
|  | 5 | Brendan Allen | 2123 | 230 | 16-4 | 2026-10-10 |
| Light Heavyweight | 1 | Magomed Ankalaev | 2188 | 243 | 13-2-1 | 2026-07-25 |
|  | 2 | Robert Whittaker | 2155 | 231 | 18-7 | 2026-07-11 |
|  | 3 | Carlos Ulberg | 2126 | 274 | 10-1 | 2026-04-11 |
|  | 4 | Paulo Costa | 2106 | 269 | 8-4 | 2026-04-11 |
|  | 5 | Dominick Reyes | 2062 | 237 | 11-5 | 2026-10-24 |
| Heavyweight | 1 | Ciryl Gane | 2349 | 261 | 12-2 | 2026-11-14 |
|  | 2 | Alexander Volkov | 2246 | 232 | 15-5 | 2026-10-24 |
|  | 3 | Alex Pereira | 2267 | 256 | 10-3 | 2026-06-14 |
|  | 4 | Tom Aspinall | 2279 | 303 | 8-1 | 2025-10-25 |
|  | 5 | Curtis Blaydes | 2161 | 240 | 15-6 | 2026-09-12 |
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

- Fitted on 5408 fights from 2016–2026.
- Market blend: 80% weight on the de-vigged price, total slope 1.28 (above 1 stretches favorites, correcting the favorite-longshot bias). Without a price: slope 1.02 on the model alone.
- Strongest win-model inputs (log-odds per standard deviation, A minus B): age -0.28, glicko_logit +0.21, strike_matchup +0.18, debut -0.13, age_decline -0.11, sapm -0.09.
