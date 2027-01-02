# UFC fight predictions

Updated Fri Jan 01, 2027 07:56 PM ET. Refreshed automatically every day and several times on fight week; each bout's prediction is locked when its part of the card starts and graded once the result is in.

Each bout gets one consistent breakdown: each fighter's chance to win, split into KO/TKO, submission and decision, and the chance it ends in each round. The win chance blends the model with the betting market (about 81% market, the weight that has predicted best on past fights) and corrects the market's habit of underrating heavy favorites. MMA is high-variance: even the most likely single result is usually well under 50%.

The fair odds are the American odds that match the win chance with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook only offers value on a fighter when its price beats the fair line.

The three edge columns value every side of each market at its posted price: expected value (EV) is the average profit per $1 staked, from the final prediction: the win chance blended with the moneyline (which corrects the market's habit of underrating heavy favorites), and method and round chances anchored to their own props, moved only by what the blend changes. A side is an edge when its EV is at least 3%; each cell names the best side if one clears that bar, with its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, at most 3 units on one bout; else "no edge". Moneylines and props are never priced near -110, so a missing price is never assumed: without one, the round-total cell shows the model's fair odds at the line closest to even and the method cell each fighter's fair KO/TKO, submission and decision odds. Over 1.5 rounds means the fight passes 2:30 of round 2 (a decision is always over); finishes are assumed spread evenly within a round.

See the backtest (backtest.md) for how these edges did against the dataset's closing prices, next to the model alone, which finds a 3% edge in most fights and lost money on them. Treat these columns as a live test, tracked below, not as betting advice.

## UFC Fight Night: Rodriguez vs. Garcia

Saturday, January 16, 2027 · first bout locks Sat Jan 16, 5:00 PM ET

| Bout | Win chance | Fair odds | Market | Model alone | KO / Sub / Dec | Distance | Most likely result | Moneyline edge | Round total edge | Method edge |
|---|---|---|---|---|---|---|---|---|---|---|
| **Steven Asplund** vs. **Gokhan Saricam**<br>HW, 3 rds | Asplund 63% – 37% Saricam | -170 / +170 | no line yet | Asplund 63% (-170) | Asplund 40% / 3% / 20%<br>Saricam 23% / 2% / 12% | 32% | Asplund by KO/TKO (40%) | no line yet | no price yet; fair Over 1.5 -105, Under +105 | no prices yet; fair KO / Sub / Dec<br>Asplund +150 / +3170 / +400<br>Saricam +340 / +5815 / +710 |
| **Gilbert Urbina** vs. **Robert Valentin**<br>MW, 3 rds | Urbina 53% – 47% Valentin | -115 / +115 | no line yet | Urbina 53% (-115) | Urbina 32% / 6% / 16%<br>Valentin 16% / 23% / 8% | 23% | Urbina by KO/TKO (32%) | no line yet | no price yet; fair Over 1.5 +130, Under -130 | no prices yet; fair KO / Sub / Dec<br>Urbina +215 / +1680 / +525<br>Valentin +535 / +330 / +1230 |
| **Ryan Spann** vs. **Louie Sutherland**<br>HW, 3 rds | Spann 40% – 60% Sutherland | +150 / -150 | no line yet | Spann 40% (+150) | Spann 17% / 16% / 7%<br>Sutherland 27% / 11% / 22% | 29% | Sutherland by KO/TKO (27%) | no line yet | no price yet; fair Over 1.5 +105, Under -105 | no prices yet; fair KO / Sub / Dec<br>Spann +490 / +535 / +1240<br>Sutherland +270 / +835 / +355 |
| **Alden Coria** vs. **Michael Aljarouj**<br>FLW, 3 rds | Coria 62% – 38% Aljarouj | -165 / +165 | no line yet | Coria 62% (-165) | Coria 13% / 18% / 31%<br>Aljarouj 9% / 12% / 17% | 48% | Coria by decision (31%) | no line yet | no price yet; fair Over 2.5 -105, Under +105 | no prices yet; fair KO / Sub / Dec<br>Coria +660 / +450 / +225<br>Aljarouj +955 / +760 / +495 |
| **Kennedy Nzechukwu** vs. **Elisha Ellison**<br>HW, 3 rds | Nzechukwu 85% – 15% Ellison | -585 / +585 | no line yet | Nzechukwu 85% (-585) | Nzechukwu 65% / 7% / 14%<br>Ellison 8% / 2% / 5% | 19% | Nzechukwu by KO/TKO (65%) | no line yet | no price yet; fair Over 1.5 +160, Under -160 | no prices yet; fair KO / Sub / Dec<br>Nzechukwu -185 / +1400 / +625<br>Ellison +1160 / +6535 / +1845 |
| **Sam Hughes** vs. **Karolina Kowalkiewicz**<br>W-SW, 3 rds | Hughes 75% – 25% Kowalkiewicz | -305 / +305 | no line yet | Hughes 75% (-305) | Hughes 10% / 11% / 54%<br>Kowalkiewicz 3% / 2% / 20% | 74% | Hughes by decision (54%) | no line yet | no price yet; fair Over 2.5 -315, Under +315 | no prices yet; fair KO / Sub / Dec<br>Hughes +855 / +825 / -115<br>Kowalkiewicz +3130 / +4865 / +410 |
| **John Garza** vs. **Toshiomi Kazama**<br>BW, 3 rds | Garza 88% – 12% Kazama | -700 / +700 | no line yet | Garza 88% (-700) | Garza 46% / 10% / 31%<br>Kazama 3% / 3% / 6% | 38% | Garza by KO/TKO (46%) | no line yet | no price yet; fair Over 1.5 -130, Under +130 | no prices yet; fair KO / Sub / Dec<br>Garza +115 / +905 / +220<br>Kazama +3360 / +2985 / +1470 |
| **Douglas da Lapa** vs. **Jackson McVey**<br>MW, 3 rds, UFC debut: Lapa | Lapa 33% – 67% McVey | +200 / -200 | no line yet | Lapa 33% (+200) | Lapa 11% / 11% / 11%<br>McVey 38% / 9% / 20% | 31% | McVey by KO/TKO (38%) | no line yet | no price yet; fair Over 1.5 -100, Under +100 | no prices yet; fair KO / Sub / Dec<br>Lapa +805 / +780 / +810<br>McVey +165 / +1040 / +405 |

When it ends (either fighter):

| Bout | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Decision |
|---|---|---|---|---|---|---|
| Asplund vs. Saricam | 38% | 20% | 9% |  |  | 32% |
| Urbina vs. Valentin | 46% | 22% | 9% |  |  | 23% |
| Spann vs. Sutherland | 40% | 21% | 9% |  |  | 29% |
| Coria vs. Aljarouj | 27% | 17% | 8% |  |  | 48% |
| Nzechukwu vs. Ellison | 50% | 22% | 9% |  |  | 19% |
| Hughes vs. Kowalkiewicz | 13% | 9% | 5% |  |  | 74% |
| Garza vs. Kazama | 34% | 19% | 9% |  |  | 38% |
| Lapa vs. McVey | 39% | 21% | 9% |  |  | 31% |

## How the 2027 predictions have done

Nothing graded yet; results appear here after the first predicted fights.

## Top fighters by division

Glicko-2 rating from UFC results, with finishes counting as clearer wins than decisions. ± is two rating deviations (fighters with few or old fights are less certain), and the ranking uses the rating minus that margin so an unproven fighter does not top a division on one big win. Active fighters only (a fight in the last two years).

| Division | # | Fighter | Rating | ± | UFC record | Last fight |
|---|---|---|---|---|---|---|
| Flyweight | 1 | Manel Kape | 1978 | 285 | 8-3 | 2026-06-20 |
|  | 2 | Joshua Van | 1942 | 262 | 11-1 | 2026-09-19 |
|  | 3 | Brandon Moreno | 1895 | 231 | 13-7-2 | 2026-12-12 |
|  | 4 | Alexandre Pantoja | 1894 | 239 | 14-5 | 2026-09-19 |
|  | 5 | Tatsuro Taira | 1963 | 319 | 8-2 | 2026-05-09 |
| Bantamweight | 1 | Petr Yan | 2147 | 230 | 13-4 | 2026-10-24 |
|  | 2 | Merab Dvalishvili | 2128 | 226 | 14-4 | 2026-10-24 |
|  | 3 | Song Yadong | 2064 | 227 | 13-4-1 | 2026-08-29 |
|  | 4 | Cory Sandhagen | 2059 | 233 | 11-6 | 2026-07-11 |
|  | 5 | Sean O'Malley | 2059 | 246 | 12-3 | 2026-06-14 |
| Featherweight | 1 | Alexander Volkanovski | 2214 | 227 | 16-3 | 2026-10-24 |
|  | 2 | Diego Lopes | 2188 | 252 | 8-3 | 2026-12-12 |
|  | 3 | Aljamain Sterling | 2073 | 222 | 18-6 | 2026-11-21 |
|  | 4 | Jean Silva | 2075 | 303 | 7-1 | 2026-09-12 |
|  | 5 | Jose Aldo | 2015 | 248 | 14-9 | 2025-05-10 |
| Lightweight | 1 | Ilia Topuria | 2274 | 298 | 9-1 | 2026-06-14 |
|  | 2 | Justin Gaethje | 2193 | 242 | 11-5 | 2026-06-14 |
|  | 3 | Charles Oliveira | 2118 | 206 | 25-12 | 2026-12-12 |
|  | 4 | Arman Tsarukyan | 2148 | 269 | 11-2 | 2026-09-19 |
|  | 5 | Dustin Poirier | 2096 | 232 | 22-9 | 2025-07-19 |
| Welterweight | 1 | Islam Makhachev | 2278 | 235 | 18-1 | 2026-08-15 |
|  | 2 | Max Holloway | 2190 | 213 | 24-9 | 2026-07-11 |
|  | 3 | Carlos Prates | 2236 | 283 | 7-1 | 2026-05-02 |
|  | 4 | Michael Morales | 2245 | 324 | 7-0 | 2025-11-15 |
|  | 5 | Ian Machado Garry | 2178 | 261 | 11-2 | 2026-12-05 |
| Middleweight | 1 | Dricus Du Plessis | 2231 | 255 | 10-1 | 2026-07-18 |
|  | 2 | Khamzat Chimaev | 2255 | 279 | 9-1 | 2026-05-09 |
|  | 3 | Kamaru Usman | 2181 | 242 | 16-4 | 2026-07-18 |
|  | 4 | Nassourdine Imavov | 2173 | 278 | 9-2 | 2025-09-06 |
|  | 5 | Brendan Allen | 2123 | 230 | 16-4 | 2026-10-10 |
| Light Heavyweight | 1 | Magomed Ankalaev | 2188 | 243 | 13-2-1 | 2026-07-25 |
|  | 2 | Robert Whittaker | 2155 | 232 | 18-7 | 2026-07-11 |
|  | 3 | Carlos Ulberg | 2126 | 274 | 10-1 | 2026-04-11 |
|  | 4 | Paulo Costa | 2106 | 269 | 8-4 | 2026-04-11 |
|  | 5 | Dominick Reyes | 2062 | 238 | 11-5 | 2026-10-24 |
| Heavyweight | 1 | Ciryl Gane | 2349 | 261 | 12-2 | 2026-11-14 |
|  | 2 | Alex Pereira | 2299 | 243 | 11-3 | 2026-12-12 |
|  | 3 | Alexander Volkov | 2246 | 232 | 15-5 | 2026-10-24 |
|  | 4 | Tom Aspinall | 2279 | 304 | 8-1 | 2025-10-25 |
|  | 5 | Curtis Blaydes | 2161 | 241 | 15-6 | 2026-09-12 |
| Women's Strawweight | 1 | Tatiana Suarez | 2021 | 296 | 10-1 | 2026-11-07 |
|  | 2 | Virna Jandiroba | 1834 | 244 | 9-5 | 2026-11-07 |
|  | 3 | Mackenzie Dern | 1797 | 232 | 12-5 | 2026-08-15 |
|  | 4 | Gillian Robertson | 1785 | 233 | 14-7 | 2026-08-15 |
|  | 5 | Jessica Andrade | 1753 | 223 | 17-13 | 2025-08-16 |
| Women's Flyweight | 1 | Valentina Shevchenko | 1998 | 257 | 15-3-1 | 2025-11-15 |
|  | 2 | Zhang Weili | 1981 | 259 | 10-3 | 2025-11-15 |
|  | 3 | Erin Blanchfield | 1984 | 287 | 8-2 | 2026-10-17 |
|  | 4 | Natalia Silva | 2007 | 312 | 9-0 | 2026-10-03 |
|  | 5 | Manon Fiorot | 1961 | 289 | 8-2 | 2026-09-12 |
| Women's Bantamweight | 1 | Kayla Harrison | 2165 | 402 | 4-0 | 2026-11-14 |
|  | 2 | Amanda Nunes | 1981 | 281 | 16-3 | 2026-11-14 |
|  | 3 | Luana Santos | 1846 | 324 | 7-1 | 2026-10-31 |
|  | 4 | Ketlen Vieira | 1773 | 252 | 10-5 | 2026-05-16 |
|  | 5 | Julianna Pena | 1821 | 308 | 8-4 | 2025-06-07 |

## Current model fit

- Fitted on 4937 fights from 2017–2026.
- Market blend: 81% weight on the de-vigged price, total slope 1.28 (above 1 stretches favorites, correcting the favorite-longshot bias). Without a price: slope 1.02 on the model alone.
- Strongest win-model inputs (log-odds per standard deviation, A minus B): age -0.26, glicko_logit +0.21, strike_matchup +0.18, age_decline -0.13, debut -0.12, sapm -0.10.
