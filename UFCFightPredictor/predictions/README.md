# UFC fight predictions

Updated Fri Dec 04, 2026 04:37 PM ET. Refreshed automatically every day and several times on fight week; each bout's prediction is locked when its part of the card starts and graded once the result is in.

Each bout gets one consistent breakdown: each fighter's chance to win, split into KO/TKO, submission and decision, and the chance it ends in each round. The win chance blends the model with the betting market (about 80% market, the weight that has predicted best on past fights) and corrects the market's habit of underrating heavy favorites. MMA is high-variance: even the most likely single result is usually well under 50%.

The fair odds are the American odds that match the win chance with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook only offers value on a fighter when its price beats the fair line.

The three edge columns value every side of each market at its posted price: expected value (EV) is the average profit per $1 staked, from the final prediction: the win chance blended with the moneyline (which corrects the market's habit of underrating heavy favorites), and method and round chances anchored to their own props, moved only by what the blend changes. A side is an edge when its EV is at least 3%; each cell names the best side if one clears that bar, with its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, at most 3 units on one bout; else "no edge". Moneylines and props are never priced near -110, so a missing price is never assumed: without one, the round-total cell shows the model's fair odds at the line closest to even and the method cell each fighter's fair KO/TKO, submission and decision odds. Over 1.5 rounds means the fight passes 2:30 of round 2 (a decision is always over); finishes are assumed spread evenly within a round.

See the backtest (backtest.md) for how these edges did against the dataset's closing prices, next to the model alone, which finds a 3% edge in most fights and lost money on them. Treat these columns as a live test, tracked below, not as betting advice.

## UFC Fight Night: Adesanya vs Kopylov

Saturday, December 05, 2026 · first bout locks Sat Dec 5, 10:00 AM ET

| Bout | Win chance | Fair odds | Market | Model alone | KO / Sub / Dec | Distance | Most likely result | Moneyline edge | Round total edge | Method edge |
|---|---|---|---|---|---|---|---|---|---|---|
| **Israel Adesanya** vs. **Roman Kopylov**<br>MW, 5 rds | Adesanya 64% – 36% Kopylov | -175 / +175 | Adesanya 62% (-180 / +150) | Adesanya 57% (-130) | Adesanya 34% / 6% / 23%<br>Kopylov 24% / 3% / 10% | 33% | Adesanya by KO/TKO (34%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Adesanya +195 / +1490 / +325<br>Kopylov +325 / +2945 / +935 |
| **Ian Machado Garry** vs. **Yaroslav Amosov**<br>WW, 5 rds | Garry 55% – 45% Amosov | -125 / +125 | Garry 57% (-148 / +124) | Garry 42% (+140) | Garry 23% / 6% / 26%<br>Amosov 6% / 24% / 14% | 41% | Garry by decision (26%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Garry +335 / +1600 / +280<br>Amosov +1465 / +315 / +600 |
| **Luke Riley** vs. **Gabriel Santos**<br>FW, 3 rds | Riley 56% – 44% Santos | -130 / +130 | Riley 53% (-122 / +102) | Riley 64% (-180) | Riley 25% / 3% / 28%<br>Santos 11% / 8% / 25% | 53% | Riley by decision (28%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Riley +305 / +2900 / +255<br>Santos +845 / +1100 / +300 |
| **Levan Chokheli** vs. **Islam Dulatov**<br>WW, 3 rds | Chokheli 41% – 59% Dulatov | +145 / -145 | Chokheli 42% (+130 / -155) | Chokheli 47% (+110) | Chokheli 21% / 3% / 17%<br>Dulatov 27% / 6% / 26% | 43% | Dulatov by KO/TKO (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Chokheli +380 / +3300 / +485<br>Dulatov +270 / +1600 / +280 |
| **Mairon Santos** vs. **Akbar Abdullaev**<br>LW, 3 rds, UFC debut: Abdullaev | Santos 32% – 68% Abdullaev | +210 / -210 | Santos 27% (+250 / -310) | Santos 73% (-275) | Santos 13% / 3% / 16%<br>Abdullaev 20% / 13% / 35% | 51% | Abdullaev by decision (35%) | Santos (+250): EV +12.3%, 32%, stake 1.2u | no edge | no prices yet; fair KO / Sub / Dec<br>Santos +650 / +3000 / +545<br>Abdullaev +405 / +690 / +180 |
| **Magomed Tuchalov** vs. **Ion Cutelaba**<br>LHW, 3 rds | Tuchalov 66% – 34% Cutelaba | -190 / +190 | Tuchalov 63% (-192 / +160) | Tuchalov 59% (-145) | Tuchalov 25% / 16% / 24%<br>Cutelaba 11% / 10% / 14% | 38% | Tuchalov by KO/TKO (25%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Tuchalov +295 / +520 / +315<br>Cutelaba +830 / +950 / +605 |
| **Uran Satybaldiev** vs. **Ivan Gnizditskiy**<br>LHW, 3 rds, UFC debut: Gnizditskiy | Satybaldiev 57% – 43% Gnizditskiy | -130 / +130 | Satybaldiev 57% (-148 / +124) | Satybaldiev 48% (+110) | Satybaldiev 27% / 17% / 14%<br>Gnizditskiy 20% / 7% / 16% | 29% | Satybaldiev by KO/TKO (27%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Satybaldiev +275 / +500 / +640<br>Gnizditskiy +390 / +1360 / +530 |
| **Abdul Hussein** vs. **Hecher Sosa**<br>BW, 3 rds | Hussein 68% – 32% Sosa | -210 / +210 | Hussein 64% (-198 / +164) | Hussein 66% (-195) | Hussein 18% / 24% / 26%<br>Sosa 8% / 3% / 21% | 47% | Hussein by decision (26%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Hussein +460 / +320 / +285<br>Sosa +1185 / +3120 / +365 |
| **Mateusz Rębecki** vs. **Elves Brener**<br>LW, 3 rds | Rębecki 57% – 43% Brener | -135 / +135 | Rębecki 56% (-142 / +120) | Rębecki 53% (-110) | Rębecki 22% / 6% / 29%<br>Brener 18% / 5% / 19% | 48% | Rębecki by decision (29%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Rębecki +350 / +1505 / +250<br>Brener +445 / +1745 / +425 |
| **Modestino Rodrigues** vs. **Matthieu Letho Duclos**<br>MW, 3 rds, UFC debut: Rodrigues | Rodrigues 44% – 56% Duclos | +130 / -130 | Rodrigues 47% (+105 / -125) | Rodrigues 38% (+165) | Rodrigues 17% / 8% / 19%<br>Duclos 31% / 7% / 19% | 37% | Duclos by KO/TKO (31%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Rodrigues +505 / +1080 / +435<br>Duclos +225 / +1390 / +430 |
| **Bruno Silva** vs. **Jafel Filho**<br>FLW, 3 rds, UFC debut: Silva | Silva 45% – 55% Filho | +120 / -120 | no line yet | Silva 45% (+120) | Silva 9% / 11% / 25%<br>Filho 6% / 30% / 18% | 43% | Filho by submission (30%) | no line yet | no edge | no prices yet; fair KO / Sub / Dec<br>Silva +1000 / +775 / +305<br>Filho +1450 / +235 / +445 |
| **Pavel Andrusca** vs. **Mehemmedeli Osmanli**<br>BW, 3 rds | Andrusca 63% – 37% Osmanli | -170 / +170 | Andrusca 54% (-130 / +105) | Andrusca 83% (-480) | Andrusca 11% / 13% / 39%<br>Osmanli 10% / 6% / 21% | 60% | Andrusca by decision (39%) | Andrusca (-130): EV +11.6%, 63%, stake 3.0u | no edge | no prices yet; fair KO / Sub / Dec<br>Andrusca +780 / +700 / +155<br>Osmanli +915 / +1630 / +370 |
| **Marco Tulio** vs. **JunYong Park**<br>MW, 3 rds | Tulio 59% – 41% Park | -145 / +145 | no line yet | Tulio 59% (-145) | Tulio 28% / 6% / 25%<br>Park 18% / 7% / 16% | 40% | Tulio by KO/TKO (28%) | no line yet | no price yet; fair Over 2.5 +125, Under -125 | no prices yet; fair KO / Sub / Dec<br>Tulio +255 / +1490 / +310<br>Park +455 / +1275 / +540 |
| **Anvarbek Daniyalbekov** vs. **Robert Bryczek**<br>MW, 3 rds, UFC debut: Daniyalbekov | Daniyalbekov 73% – 27% Bryczek | -275 / +275 | Daniyalbekov 71% (-290 / +235) | Daniyalbekov 58% (-140) | Daniyalbekov 26% / 13% / 35%<br>Bryczek 11% / 5% / 10% | 45% | Daniyalbekov by decision (35%) | no edge | no edge | no prices yet; fair KO / Sub / Dec<br>Daniyalbekov +290 / +655 / +190<br>Bryczek +810 / +1760 / +875 |

When it ends (either fighter):

| Bout | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Decision |
|---|---|---|---|---|---|---|
| Adesanya vs. Kopylov | 25% | 19% | 12% | 6% | 5% | 33% |
| Garry vs. Amosov | 21% | 17% | 11% | 6% | 5% | 41% |
| Riley vs. Santos | 24% | 15% | 8% |  |  | 53% |
| Chokheli vs. Dulatov | 30% | 18% | 9% |  |  | 43% |
| Santos vs. Abdullaev | 25% | 16% | 8% |  |  | 51% |
| Tuchalov vs. Cutelaba | 33% | 19% | 9% |  |  | 38% |
| Satybaldiev vs. Gnizditskiy | 40% | 21% | 9% |  |  | 29% |
| Hussein vs. Sosa | 27% | 17% | 8% |  |  | 47% |
| Rębecki vs. Brener | 27% | 17% | 8% |  |  | 48% |
| Rodrigues vs. Duclos | 34% | 19% | 9% |  |  | 37% |
| Silva vs. Filho | 30% | 18% | 9% |  |  | 43% |
| Andrusca vs. Osmanli | 19% | 13% | 7% |  |  | 60% |
| Tulio vs. Park | 32% | 19% | 9% |  |  | 40% |
| Daniyalbekov vs. Bryczek | 29% | 18% | 9% |  |  | 45% |

## UFC 335: Oliveira vs. Lopes

Saturday, December 12, 2026 · first bout locks Sat Dec 12, 4:00 PM ET

| Bout | Win chance | Fair odds | Market | Model alone | KO / Sub / Dec | Distance | Most likely result | Moneyline edge | Round total edge | Method edge |
|---|---|---|---|---|---|---|---|---|---|---|
| **Charles Oliveira** vs. **Diego Lopes**<br>LW, 5 rds | Oliveira 55% – 45% Lopes | -120 / +120 | Oliveira 56% (-142 / +120) | Oliveira 42% (+135) | Oliveira 15% / 23% / 17%<br>Lopes 24% / 7% / 14% | 32% | Lopes by KO/TKO (24%) | no edge | no price yet; fair Over 2.5 +105, Under -105 | no prices yet; fair KO / Sub / Dec<br>Oliveira +570 / +345 / +480<br>Lopes +320 / +1270 / +595 |
| **Alex Pereira** vs. **Sergei Pavlovich**<br>HW, 5 rds | Pereira 31% – 69% Pavlovich | +225 / -225 | Pereira 34% (+180 / -218) | Pereira 35% (+185) | Pereira 22% / 1% / 7%<br>Pavlovich 50% / 3% / 17% | 24% | Pavlovich by KO/TKO (50%) | no edge | no price yet; fair Over 1.5 -140, Under +140 | no prices yet; fair KO / Sub / Dec<br>Pereira +355 / +6615 / +1295<br>Pavlovich +100 / +3195 / +500 |
| **Brandon Moreno** vs. **Charles Johnson**<br>FLW, 3 rds | Moreno 71% – 29% Johnson | -240 / +240 | Moreno 66% (-218 / +180) | Moreno 70% (-230) | Moreno 17% / 12% / 41%<br>Johnson 8% / 4% / 18% | 60% | Moreno by decision (41%) | no edge | no price yet; fair Over 2.5 -170, Under +170 | no prices yet; fair KO / Sub / Dec<br>Moreno +470 / +755 / +140<br>Johnson +1220 / +2555 / +455 |
| **Kyler Phillips** vs. **Ethyn Ewing**<br>BW, 3 rds | Phillips 27% – 73% Ewing | +275 / -275 | Phillips 29% (+225 / -278) | Phillips 39% (+155) | Phillips 6% / 3% / 18%<br>Ewing 20% / 5% / 48% | 67% | Ewing by decision (48%) | no edge | no price yet; fair Over 2.5 -230, Under +230 | no prices yet; fair KO / Sub / Dec<br>Phillips +1665 / +3385 / +445<br>Ewing +405 / +1955 / +105 |
| **Chase Hooper** vs. **Chris Padilla**<br>LW, 3 rds | Hooper 44% – 56% Padilla | +125 / -125 | no line yet | Hooper 44% (+125) | Hooper 10% / 16% / 18%<br>Padilla 24% / 9% / 23% | 42% | Padilla by KO/TKO (24%) | no line yet | no price yet; fair Over 2.5 +115, Under -115 | no prices yet; fair KO / Sub / Dec<br>Hooper +895 / +540 / +445<br>Padilla +320 / +1050 / +330 |
| **Chris Gutierrez** vs. **Cody Haddon**<br>BW, 3 rds | Gutierrez 29% – 71% Haddon | +245 / -245 | no line yet | Gutierrez 29% (+245) | Gutierrez 7% / 2% / 20%<br>Haddon 19% / 5% / 46% | 66% | Haddon by decision (46%) | no line yet | no price yet; fair Over 2.5 -220, Under +220 | no prices yet; fair KO / Sub / Dec<br>Gutierrez +1255 / +4670 / +410<br>Haddon +415 / +1725 / +115 |
| **Quentin Pasley** vs. **Junior Tafa**<br>LHW, 3 rds, UFC debut: Pasley | Pasley 52% – 48% Tafa | -110 / +110 | no line yet | Pasley 52% (-110) | Pasley 26% / 14% / 13%<br>Tafa 28% / 6% / 14% | 26% | Tafa by KO/TKO (28%) | no line yet | no price yet; fair Over 1.5 +115, Under -115 | no prices yet; fair KO / Sub / Dec<br>Pasley +285 / +640 / +685<br>Tafa +255 / +1565 / +630 |
| **Jacqueline Cavalcanti** vs. **Michelle Montague**<br>W-BW, 3 rds | Cavalcanti 56% – 44% Montague | -130 / +130 | no line yet | Cavalcanti 56% (-130) | Cavalcanti 8% / 4% / 44%<br>Montague 4% / 4% / 36% | 81% | Cavalcanti by decision (44%) | no line yet | no price yet; fair Over 2.5 -470, Under +470 | no prices yet; fair KO / Sub / Dec<br>Cavalcanti +1165 / +2440 / +125<br>Montague +2455 / +2645 / +175 |
| **Roque Conceição** vs. **Nilson Rojas**<br>FLW, 3 rds, UFC debut: Conceição | Conceição 57% – 43% Rojas | -135 / +135 | no line yet | Conceição 57% (-135) | Conceição 20% / 14% / 23%<br>Rojas 10% / 9% / 23% | 46% | Rojas by decision (23%) | no line yet | no price yet; fair Over 2.5 -100, Under +100 | no prices yet; fair KO / Sub / Dec<br>Conceição +410 / +595 / +330<br>Rojas +860 / +995 / +330 |

When it ends (either fighter):

| Bout | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Decision |
|---|---|---|---|---|---|---|
| Oliveira vs. Lopes | 26% | 20% | 12% | 6% | 5% | 32% |
| Pereira vs. Pavlovich | 31% | 22% | 13% | 6% | 5% | 24% |
| Moreno vs. Johnson | 20% | 13% | 7% |  |  | 60% |
| Phillips vs. Ewing | 16% | 11% | 6% |  |  | 67% |
| Hooper vs. Padilla | 31% | 18% | 9% |  |  | 42% |
| Gutierrez vs. Haddon | 17% | 12% | 6% |  |  | 66% |
| Pasley vs. Tafa | 43% | 22% | 9% |  |  | 26% |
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
|  | 2 | Merab Dvalishvili | 2128 | 225 | 14-4 | 2026-10-24 |
|  | 3 | Song Yadong | 2064 | 226 | 13-4-1 | 2026-08-29 |
|  | 4 | Cory Sandhagen | 2059 | 232 | 11-6 | 2026-07-11 |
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
|  | 5 | Brendan Allen | 2123 | 229 | 16-4 | 2026-10-10 |
| Light Heavyweight | 1 | Magomed Ankalaev | 2188 | 242 | 13-2-1 | 2026-07-25 |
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
