# College football score predictions

Updated Fri Dec 04, 2026 04:35 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fri 12/04 6:00 PM | Jacksonville State @ Liberty | Jacksonville State 21, Liberty 31 | Liberty 78% | Jacksonville State +350 / Liberty -350 | 19.7 – 31.1 | 7–33 / 17–46 | Liberty -12.3 / Liberty -11.2 | 51.9 / 50.5 | no edge | no edge | no edge |  |
| Fri 12/04 7:00 PM | Louisiana Tech @ Georgia Southern | Louisiana Tech 24, Georgia Southern 27 | Georgia Southern 59% | Louisiana Tech +145 / Georgia Southern -145 | 23.4 – 26.8 | 10–37 / 13–41 | Georgia Southern -1.7 / Georgia Southern -3.5 | 48.8 / 50.5 | no edge | no edge | no edge |  |
| Fri 12/04 8:00 PM | Texas Tech vs Utah | Texas Tech 28, Utah 31 | Utah 54% | Texas Tech +115 / Utah -115 | 29.6 – 30.9 | 15–44 / 17–45 | Utah -2.3 / Utah -1.2 | 52.4 / 62.2 | no edge | no edge | no edge | neutral site |
| Fri 12/04 8:00 PM | San Diego State @ Boise State | San Diego State 21, Boise State 38 | Boise State 87% | San Diego State +665 / Boise State -665 | 19.9 – 37.3 | 7–34 / 22–52 | Boise State -16.2 / Boise State -17.5 | 56.4 / 57.5 | no edge | no edge | no edge |  |
| Fri 12/04 9:00 PM | North Dakota State @ New Mexico | North Dakota State 17, New Mexico 24 | New Mexico 76% | North Dakota State +310 / New Mexico -310 | 14.5 – 23.8 | 3–26 / 10–37 | New Mexico -5.5 / New Mexico -9.8 | 41.1 / 37.8 | no edge | no edge | no edge |  |
| Sat 12/05 12:00 PM | Wake Forest vs Miami | Wake Forest 28, Miami 31 | Miami 57% | Wake Forest +135 / Miami -135 | 27.2 – 29.9 | 14–42 / 16–45 | Miami -0.8 / Miami -3.0 | 56.4 / 57.2 | no edge | no edge | no edge | neutral site |
| Sat 12/05 12:00 PM | Toledo vs Buffalo | Toledo 28, Buffalo 21 | Toledo 71% | Toledo -245 / Buffalo +245 | 28.9 – 20.7 | 14–43 / 7–34 | Toledo -12.2 / Toledo -7.8 | 50.0 / 49.5 | no edge | no edge | no edge | neutral site |
| Sat 12/05 4:00 PM | Texas vs Georgia | Texas 17, Georgia 24 | Georgia 70% | Texas +235 / Georgia -235 | 17.7 – 25.6 | 7–31 / 13–39 | Georgia -8.6 / Georgia -7.8 | 41.3 / 43.8 | no edge | no edge | no edge | neutral site |
| Sat 12/05 8:00 PM | North Texas @ UTSA | North Texas 28, UTSA 31 | UTSA 62% | North Texas +165 / UTSA -165 | 26.9 – 31.5 | 13–41 / 17–46 | UTSA -6.0 / UTSA -4.5 | 62.8 / 57.5 | no edge | no edge | no edge |  |
| Sat 12/05 8:00 PM | UCLA vs Indiana | UCLA 13, Indiana 27 | Indiana 84% | UCLA +510 / Indiana -510 | 13.0 – 26.2 | 3–24 / 13–41 | Indiana -6.6 / Indiana -14.0 | 42.3 / 38.5 | no edge | UCLA (+465): EV +7.2%, 19%, stake 0.4u | no edge | neutral site |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 12/12 3:00 PM | Navy vs Army | Navy 21, Army 24 | Army 53% | Navy +115 / Army -115 | 21.1 – 22.4 | 9–34 / 10–36 | Navy -1.2 / Army -1.5 | 57.5 / 40.5 | no edge | no edge | Over 40.5 (-110*): EV +11.7%, 58%, stake 3.0u | neutral site, * price not posted; assumed -110 |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 891 | 11.76 | 12.14 | 8.50 | 77.9% | 0.153 | 81.9% |
| Model only (before blending) | 891 | 12.32 | 12.52 | 8.74 | 75.8% | – | – |
| Betting line when predicted | 889 | 11.76 | 12.09 | 8.49 | 78.0% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin of an FBS game by about 12.5 points.

501 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 14 | 3-11-0 | 4.9 | +0.24 | +4.9% | +4.8% |
| Total | 14 | 7-7-0 | 20.1 | -2.31 | -11.5% | +6.7% |

14 of these edges were priced at an assumed -110 (price not posted).

Every edge logged before kickoff at the stake and price logged with it (backfilled games, and edges logged before edges were priced from the final prediction, are not included). Units are 1% of the bankroll; ROI is units won per unit staked, pushes returning the stake, and expected ROI is what the edges' EVs promised.

### Week 13 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| Kent State @ Eastern Michigan | 21–28 | 12–17 | 68% | yes |
| Miami (OH) @ Western Michigan | 21–24 | 28–24 | 39% | yes |
| TCU @ Texas Tech | 17–31 | 27–48 | 85% | no |
| Mississippi State @ Ole Miss | 21–38 | 17–41 | 88% | yes |
| Nebraska @ Iowa | 17–20 | 7–31 | 61% | yes |
| Tulsa @ UTSA | 31–28 | 22–28 | 48% | yes |
| Buffalo @ Akron | 28–21 | 17–9 | 69% | yes |
| Toledo @ Ohio | 24–21 | 34–31 | 58% | yes |
| App State @ South Alabama | 28–31 | 13–20 | 59% | yes |
| Florida @ Florida State | 27–24 | 26–10 | 67% | yes |
| Temple @ Memphis | 24–41 | 35–31 | 12% | yes |
| North Dakota State @ San José State | 24–17 | 38–31 | 73% | no |
| Air Force @ New Mexico | 17–24 | 19–42 | 67% | no |
| Texas @ Texas A&M | 24–17 | 16–6 | 79% | yes |
| Minnesota @ Wisconsin | 17–24 | 5–28 | 75% | yes |
| West Virginia @ Utah | 17–45 | 28–52 | 95% | yes |
| Louisville @ Kentucky | 27–24 | 21–24 | 41% | yes |
| Boston College @ Miami | 14–38 | 11–45 | 96% | yes |
| NC State @ North Carolina | 24–27 | 6–35 | 63% | no |
| Notre Dame @ Syracuse | 38–14 | 52–17 | 96% | yes |
| Michigan @ Ohio State | 14–24 | 0–45 | 79% | no |
| UConn @ Wyoming | 24–21 | 17–10 | 59% | yes |
| Navy @ Charlotte | 34–17 | 28–26 | 87% | yes |
| Central Michigan @ Ball State | 27–24 | 17–10 | 59% | yes |
| Louisiana Tech @ Georgia Southern | 24–27 | 3–41 | 54% | no |
| Illinois @ Northwestern | 24–27 | 17–31 | 61% | yes |
| LSU @ Arkansas | 31–17 | 25–10 | 84% | yes |
| Florida Atlantic @ East Carolina | 28–31 | 42–16 | 46% | yes |
| Kennesaw State @ Western Kentucky | 27–24 | 35–31 | 58% | yes |
| Marshall @ UL Monroe | 31–24 | 27–17 | 67% | yes |
| Southern Miss @ Old Dominion | 24–27 | 27–10 | 35% | no |
| UCF @ Colorado | 21–24 | 28–47 | 56% | no |
| Kansas State @ Iowa State | 24–27 | 20–38 | 61% | yes |
| Army @ Rice | 24–21 | 35–17 | 64% | yes |
| Coastal Carolina @ James Madison | 17–34 | 10–66 | 87% | no |
| Louisiana @ Georgia State | 27–24 | 40–38 | 62% | yes |
| Liberty @ Missouri State | 35–17 | 52–29 | 89% | no |
| Sam Houston @ Florida International | 14–24 | 16–28 | 79% | yes |
| New Mexico State @ Middle Tennessee | 24–27 | 35–49 | 59% | no |
| South Carolina @ Clemson | 24–17 | 17–21 | 35% | yes |
| Virginia @ Virginia Tech | 24–27 | 37–13 | 43% | yes |
| Troy @ Arkansas State | 21–24 | 7–21 | 59% | no |
| Georgia Tech @ Georgia | 10–45 | 0–63 | 99% | no |
| Cincinnati @ BYU | 20–37 | 10–42 | 86% | yes |
| Duke @ Wake Forest | 17–34 | 7–31 | 83% | yes |
| SMU @ Stanford | 31–24 | 34–35 | 30% | yes |
| Penn State @ Maryland | 27–20 | 27–26 | 70% | yes |
| USC @ UCLA | 24–21 | 45–10 | 60% | no |
| Tulane @ South Florida | 20–27 | 24–34 | 67% | yes |
| UTEP @ Northern Illinois | 24–27 | 24–31 | 62% | yes |
| Massachusetts @ Bowling Green | 17–20 | 16–13 | 41% | yes |
| Jacksonville State @ Delaware | 28–31 | 28–14 | 43% | no |
| UAB @ North Texas | 21–24 | 8–23 | 59% | no |
| Oklahoma @ Missouri | 20–17 | 34–31 | 51% | yes |
| Michigan State @ Rutgers | 24–21 | 25–21 | 56% | yes |
| Boise State @ Colorado State | 48–27 | 49–28 | 91% | yes |
| Kansas @ Oklahoma State | 31–34 | 47–49 | 63% | no |
| San Diego State @ Washington State | 21–24 | 14–20 | 59% | yes |
| Tennessee @ Vanderbilt | 31–17 | 26–12 | 83% | yes |
| Purdue @ Indiana | 14–38 | 14–41 | 95% | yes |
| Auburn @ Alabama | 17–31 | 30–23 | 20% | yes |
| Pittsburgh @ California | 27–17 | 17–41 | 26% | no |
| Washington @ Oregon | 17–31 | 33–27 | 18% | no |
| Arizona State @ Arizona | 24–31 | 21–42 | 73% | yes |
| Nevada @ UNLV | 21–24 | 14–34 | 62% | yes |
| Baylor @ Houston | 28–31 | 27–30 | 59% | yes |
| Texas State @ Utah State | 31–24 | 31–37 | 30% | yes |
| Oregon State @ Fresno State | 28–31 | 38–10 | 46% | no |
| Sacramento State @ Hawai'i | 14–28 | 13–16 | 83% | yes |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +30.9 | +11.0 | +13.0 | +1.3 | +5.6 | 1962 |
| 2 | Notre Dame | FBS Independents | +26.9 | +10.1 | +10.5 | +1.4 | +4.9 | 1910 |
| 3 | Ohio State | Big Ten | +25.3 | +12.3 | +8.8 | +0.5 | +3.7 | 1806 |
| 4 | Utah | Big 12 | +24.6 | +12.8 | +6.7 | +0.4 | +4.7 | 1892 |
| 5 | Miami | ACC | +24.4 | +15.2 | +4.1 | +0.4 | +4.7 | 1890 |
| 6 | LSU | SEC | +24.0 | +7.9 | +14.0 | -0.3 | +2.4 | 1701 |
| 7 | Wake Forest | ACC | +23.0 | +8.8 | +9.6 | +0.9 | +3.7 | 1811 |
| 8 | Texas | SEC | +22.2 | +2.9 | +13.4 | +1.3 | +4.5 | 1876 |
| 9 | Indiana | Big Ten | +21.8 | +5.5 | +10.4 | +0.9 | +5.0 | 1918 |
| 10 | Alabama | SEC | +21.4 | +8.2 | +9.5 | +0.3 | +3.4 | 1782 |
| 11 | Oregon | Big Ten | +21.3 | +7.3 | +9.8 | +0.8 | +3.4 | 1787 |
| 12 | Texas Tech | Big 12 | +20.8 | +3.3 | +11.7 | +1.9 | +3.9 | 1828 |
| 13 | Tennessee | SEC | +19.5 | +2.0 | +11.9 | +1.7 | +3.8 | 1822 |
| 14 | Oklahoma | SEC | +19.3 | +3.1 | +12.7 | +0.7 | +2.8 | 1740 |
| 15 | Ole Miss | SEC | +18.4 | +10.7 | +4.2 | +0.6 | +2.8 | 1740 |
| 16 | Iowa | Big Ten | +17.7 | +2.5 | +10.2 | +1.0 | +4.0 | 1833 |
| 17 | Louisville | ACC | +17.2 | +8.5 | +5.9 | +0.4 | +2.4 | 1702 |
| 18 | USC | Big Ten | +16.2 | +10.9 | +1.6 | +0.3 | +3.5 | 1790 |
| 19 | Auburn | SEC | +16.2 | +7.4 | +6.4 | +0.5 | +1.9 | 1665 |
| 20 | BYU | Big 12 | +15.4 | +6.0 | +5.2 | +0.8 | +3.4 | 1785 |
| 21 | UCLA | Big Ten | +15.3 | +3.3 | +9.3 | +0.9 | +1.7 | 1649 |
| 22 | Arizona | Big 12 | +13.2 | +6.5 | +3.9 | -0.1 | +2.8 | 1739 |
| 23 | Nebraska | Big Ten | +13.1 | +4.5 | +6.9 | +0.6 | +1.2 | 1605 |
| 24 | Florida | SEC | +12.9 | +5.1 | +5.5 | +0.7 | +1.6 | 1636 |
| 25 | Missouri | SEC | +12.9 | +5.1 | +5.6 | +0.2 | +2.0 | 1670 |
| 26 | Penn State | Big Ten | +12.9 | +5.2 | +5.8 | +0.2 | +1.7 | 1649 |
| 27 | Washington | Big Ten | +11.7 | +3.7 | +5.0 | +0.1 | +2.9 | 1746 |
| 28 | Northwestern | Big Ten | +10.9 | +6.4 | +2.6 | +0.7 | +1.2 | 1604 |
| 29 | Wisconsin | Big Ten | +10.5 | +1.1 | +7.2 | +0.6 | +1.5 | 1634 |
| 30 | Michigan | Big Ten | +10.3 | +1.3 | +8.0 | +0.0 | +0.9 | 1586 |
| 31 | Houston | Big 12 | +10.3 | +9.3 | -1.0 | +0.3 | +1.7 | 1648 |
| 32 | Oklahoma State | Big 12 | +9.8 | +8.9 | +0.0 | +0.1 | +0.8 | 1570 |
| 33 | Baylor | Big 12 | +9.7 | +0.8 | +7.4 | +0.8 | +0.7 | 1569 |
| 34 | SMU | ACC | +8.6 | +6.3 | +0.8 | +0.2 | +1.3 | 1613 |
| 35 | South Carolina | SEC | +8.3 | +3.7 | +3.3 | +0.6 | +0.7 | 1570 |
| 36 | Kansas | Big 12 | +8.1 | +5.0 | +3.5 | -0.0 | -0.4 | 1478 |
| 37 | Texas A&M | SEC | +7.5 | -1.1 | +8.2 | +0.3 | +0.2 | 1522 |
| 38 | Kentucky | SEC | +7.1 | +2.6 | +3.0 | +0.5 | +1.1 | 1597 |
| 39 | Iowa State | Big 12 | +7.1 | +5.0 | +0.8 | +1.0 | +0.4 | 1538 |
| 40 | Colorado | Big 12 | +6.7 | +3.1 | +4.5 | -0.3 | -0.5 | 1464 |
| 41 | Virginia | ACC | +6.7 | -0.0 | +5.3 | +0.2 | +1.1 | 1601 |
| 42 | Boise State | Pac-12 | +6.5 | +7.3 | -3.4 | +0.2 | +2.4 | 1707 |
| 43 | Duke | ACC | +6.5 | +3.0 | +1.5 | +0.6 | +1.3 | 1618 |
| 44 | Clemson | ACC | +5.5 | -5.0 | +8.3 | +0.8 | +1.4 | 1626 |
| 45 | Cincinnati | Big 12 | +4.7 | +9.1 | -4.8 | +0.3 | +0.0 | 1512 |
| 46 | Mississippi State | SEC | +4.5 | +1.6 | +3.5 | +0.3 | -0.9 | 1438 |
| 47 | Arizona State | Big 12 | +4.4 | +0.6 | +3.4 | -0.0 | +0.5 | 1549 |
| 48 | Illinois | Big Ten | +4.4 | +5.0 | -1.8 | +0.6 | +0.5 | 1553 |
| 49 | TCU | Big 12 | +4.2 | -1.8 | +5.5 | -0.2 | +0.7 | 1567 |
| 50 | North Carolina | ACC | +4.1 | +3.9 | -0.5 | +0.2 | +0.5 | 1550 |
| 51 | Kansas State | Big 12 | +3.9 | +3.0 | +1.8 | +0.4 | -1.4 | 1398 |
| 52 | James Madison | Sun Belt | +3.7 | +0.8 | +0.9 | +0.3 | +1.6 | 1639 |
| 53 | Liberty | Conference USA | +3.4 | +3.4 | -1.2 | +0.1 | +1.2 | 1606 |
| 54 | Vanderbilt | SEC | +2.9 | +1.0 | +1.4 | +0.7 | -0.2 | 1496 |
| 55 | Maryland | Big Ten | +2.6 | +0.3 | +3.3 | +0.4 | -1.4 | 1396 |
| 56 | UCF | Big 12 | +2.4 | +2.5 | +0.9 | -0.2 | -0.7 | 1454 |
| 57 | UTSA | American Athletic | +2.4 | +1.9 | -1.4 | -0.1 | +1.9 | 1665 |
| 58 | Florida State | ACC | +2.3 | +3.2 | +0.4 | -0.5 | -0.8 | 1445 |
| 59 | Oregon State | Pac-12 | +2.3 | +5.3 | -3.1 | -0.0 | +0.1 | 1521 |
| 60 | Texas State | Pac-12 | +2.2 | +7.9 | -5.6 | -1.0 | +0.9 | 1580 |
| 61 | Arkansas | SEC | +1.9 | +1.5 | +1.1 | -0.5 | -0.1 | 1496 |
| 62 | Tulsa | American Athletic | +1.4 | +0.4 | +1.9 | -0.8 | -0.1 | 1504 |
| 63 | NC State | ACC | +1.4 | +4.3 | -1.7 | -0.9 | -0.3 | 1482 |
| 64 | North Texas | American Athletic | +1.2 | +6.9 | -5.8 | -0.9 | +1.0 | 1594 |
| 65 | New Mexico | Mountain West | +1.0 | -2.9 | +2.2 | -0.1 | +1.7 | 1649 |
| 66 | Pittsburgh | ACC | +0.5 | -4.9 | +5.8 | +0.5 | -0.9 | 1434 |
| 67 | Memphis | American Athletic | +0.5 | +4.2 | -3.6 | -0.8 | +0.6 | 1561 |
| 68 | Minnesota | Big Ten | +0.4 | -3.7 | +3.4 | +0.9 | -0.1 | 1496 |
| 69 | Louisiana Tech | Sun Belt | +0.3 | -2.0 | +2.2 | -0.6 | +0.6 | 1561 |
| 70 | Virginia Tech | ACC | +0.2 | +0.7 | +0.9 | -0.4 | -1.0 | 1429 |
| 71 | UConn | FBS Independents | -0.4 | +2.8 | -3.7 | -0.1 | +0.6 | 1558 |
| 72 | Toledo | Mid-American | -0.6 | -3.6 | +2.2 | -0.3 | +1.1 | 1598 |
| 73 | Syracuse | ACC | -0.8 | +0.6 | +1.0 | -0.9 | -1.5 | 1386 |
| 74 | West Virginia | Big 12 | -1.0 | +5.3 | -5.3 | +0.1 | -1.2 | 1413 |
| 75 | Navy | American Athletic | -1.4 | +3.7 | -4.8 | -0.5 | +0.2 | 1523 |
| 76 | Florida Atlantic | American Athletic | -1.7 | +3.2 | -6.8 | +1.1 | +0.8 | 1577 |
| 77 | North Dakota State | Mountain West | -1.8 | -5.4 | +2.8 | +1.1 | -0.4 | 1477 |
| 78 | Georgia Southern | Sun Belt | -1.9 | -1.0 | -2.1 | -0.6 | +1.8 | 1656 |
| 79 | Michigan State | Big Ten | -2.2 | -3.3 | +1.7 | +0.2 | -0.7 | 1451 |
| 80 | Purdue | Big Ten | -2.8 | +2.2 | -3.8 | +0.8 | -2.0 | 1349 |
| 81 | South Florida | American Athletic | -3.1 | -0.9 | -2.4 | +0.2 | +0.1 | 1514 |
| 82 | Army | American Athletic | -3.3 | +3.6 | -7.1 | +0.1 | +0.1 | 1517 |
| 83 | Stanford | ACC | -3.3 | +0.9 | -4.5 | -0.2 | +0.5 | 1552 |
| 84 | UNLV | Mountain West | -4.6 | -2.1 | -3.6 | +0.3 | +0.6 | 1561 |
| 85 | Air Force | Mountain West | -4.8 | +2.4 | -7.4 | +0.2 | +0.0 | 1510 |
| 86 | Jacksonville State | Conference USA | -4.9 | -1.4 | -3.5 | +0.0 | -0.0 | 1506 |
| 87 | East Carolina | American Athletic | -5.1 | -7.5 | +3.7 | -1.0 | -0.3 | 1487 |
| 88 | Miami (OH) | Mid-American | -5.2 | -3.8 | -2.3 | +0.6 | +0.3 | 1535 |
| 89 | Georgia Tech | ACC | -5.3 | +0.3 | -4.5 | -0.3 | -0.9 | 1437 |
| 90 | San Diego State | Pac-12 | -5.6 | -4.4 | -0.5 | +0.1 | -0.7 | 1448 |
| 91 | Ohio | Mid-American | -5.9 | -2.1 | -3.7 | -0.1 | +0.0 | 1510 |
| 92 | Fresno State | Pac-12 | -6.1 | -1.7 | -3.5 | -0.2 | -0.7 | 1454 |
| 93 | Washington State | Pac-12 | -6.2 | -4.6 | +0.2 | -0.6 | -1.2 | 1409 |
| 94 | California | ACC | -6.3 | -2.6 | -0.9 | -1.2 | -1.5 | 1388 |
| 95 | Rutgers | Big Ten | -6.3 | +1.1 | -6.0 | +0.6 | -2.1 | 1341 |
| 96 | Western Michigan | Mid-American | -6.5 | -3.3 | -4.2 | +0.6 | +0.5 | 1546 |
| 97 | Louisiana | Sun Belt | -6.7 | -2.2 | -4.8 | -0.0 | +0.3 | 1536 |
| 98 | Boston College | ACC | -6.8 | -3.9 | -1.7 | -0.5 | -0.7 | 1454 |
| 99 | Tulane | American Athletic | -7.5 | -4.4 | -2.5 | -0.1 | -0.5 | 1465 |
| 100 | Delaware | Conference USA | -7.5 | +0.8 | -6.9 | +0.0 | -1.4 | 1394 |
| 101 | South Alabama | Sun Belt | -8.0 | +1.6 | -9.2 | +0.2 | -0.6 | 1462 |
| 102 | Utah State | Pac-12 | -9.2 | -8.9 | +1.6 | -1.0 | -0.9 | 1434 |
| 103 | UAB | American Athletic | -10.0 | -9.1 | +0.3 | -0.2 | -1.0 | 1425 |
| 104 | Marshall | Sun Belt | -10.8 | -5.4 | -4.3 | -0.3 | -0.8 | 1444 |
| 105 | Kennesaw State | Conference USA | -11.0 | -4.2 | -5.0 | -0.9 | -0.9 | 1434 |
| 106 | App State | Sun Belt | -11.1 | -5.9 | -2.5 | -1.1 | -1.6 | 1378 |
| 107 | Temple | American Athletic | -11.2 | -0.2 | -7.5 | -0.5 | -2.9 | 1271 |
| 108 | Wyoming | Mountain West | -11.6 | -6.1 | -4.1 | -0.3 | -1.1 | 1419 |
| 109 | Arkansas State | Sun Belt | -12.1 | -3.9 | -6.6 | +0.0 | -1.5 | 1384 |
| 110 | Georgia State | Sun Belt | -12.3 | -1.3 | -8.7 | -0.5 | -1.8 | 1359 |
| 111 | Central Michigan | Mid-American | -12.3 | -5.9 | -5.2 | -0.1 | -1.1 | 1418 |
| 112 | Hawai'i | Mountain West | -12.4 | -6.1 | -5.3 | +1.3 | -2.3 | 1321 |
| 113 | Nevada | Mountain West | -13.0 | -10.6 | -1.0 | +0.7 | -2.0 | 1348 |
| 114 | Western Kentucky | Conference USA | -13.1 | -5.3 | -5.0 | -0.6 | -2.3 | 1321 |
| 115 | Old Dominion | Sun Belt | -13.4 | -12.5 | +3.1 | -1.7 | -2.3 | 1323 |
| 116 | Troy | Sun Belt | -13.5 | -8.9 | -0.6 | -1.2 | -2.8 | 1283 |
| 117 | Buffalo | Mid-American | -13.6 | -9.8 | -4.5 | +0.4 | +0.3 | 1531 |
| 118 | Colorado State | Pac-12 | -13.6 | +5.9 | -15.4 | -0.6 | -3.5 | 1225 |
| 119 | Coastal Carolina | Sun Belt | -14.0 | -6.9 | -5.1 | +0.1 | -2.1 | 1335 |
| 120 | Rice | American Athletic | -14.0 | -3.3 | -6.3 | -1.1 | -3.3 | 1238 |
| 121 | Middle Tennessee | Conference USA | -14.3 | -3.6 | -8.8 | +0.3 | -2.2 | 1326 |
| 122 | Florida International | Conference USA | -14.7 | -9.3 | -1.9 | -1.2 | -2.2 | 1327 |
| 123 | San José State | Mountain West | -15.2 | -9.3 | -2.8 | -0.2 | -2.9 | 1274 |
| 124 | Southern Miss | Sun Belt | -17.3 | -8.9 | -5.2 | -1.3 | -2.0 | 1350 |
| 125 | New Mexico State | Conference USA | -18.4 | -7.5 | -5.3 | -1.7 | -3.9 | 1188 |
| 126 | Missouri State | Conference USA | -18.7 | -5.4 | -9.3 | -1.0 | -3.0 | 1265 |
| 127 | Massachusetts | Mid-American | -18.9 | -10.3 | -4.8 | -0.4 | -3.3 | 1237 |
| 128 | Bowling Green | Mid-American | -19.0 | -13.3 | -2.3 | -0.2 | -3.2 | 1250 |
| 129 | UL Monroe | Sun Belt | -19.0 | -6.8 | -6.8 | -1.2 | -4.2 | 1165 |
| 130 | Eastern Michigan | Mid-American | -19.6 | -8.5 | -7.8 | -0.7 | -2.6 | 1296 |
| 131 | Charlotte | American Athletic | -21.0 | -8.6 | -7.9 | -0.4 | -4.1 | 1173 |
| 132 | Ball State | Mid-American | -21.7 | -7.7 | -9.5 | -0.7 | -3.9 | 1194 |
| 133 | Northern Illinois | Mountain West | -21.9 | -5.6 | -10.2 | -1.4 | -4.7 | 1122 |
| 134 | Sam Houston | Conference USA | -22.1 | -13.6 | -2.1 | -1.3 | -5.2 | 1089 |
| 135 | Sacramento State | Mid-American | -22.5 | -11.5 | -6.1 | -0.2 | -4.7 | 1128 |
| 136 | Kent State | Mid-American | -22.6 | -10.8 | -6.9 | -1.0 | -4.0 | 1186 |
| 137 | Akron | Mid-American | -24.8 | -10.2 | -9.8 | -0.9 | -3.9 | 1189 |
| 138 | UTEP | Mountain West | -24.9 | -11.5 | -6.7 | -1.3 | -5.5 | 1062 |

## Current model fit

- Fitted on 4508 games from seasons 2022–2026.
- Home field on top of the ratings: 3.3 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.0 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 82% for the total.
