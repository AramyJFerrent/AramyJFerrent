# College football score predictions

Updated Sat Dec 05, 2026 05:29 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 12/05 8:00 PM | North Texas @ UTSA | North Texas 28, UTSA 31 | UTSA 62% | North Texas +160 / UTSA -160 | 27.3 – 31.7 | 14–41 / 17–46 | UTSA -5.5 / UTSA -4.2 | 62.9 / 58.2 | no edge | no edge | no edge |  |
| Sat 12/05 8:00 PM | UCLA vs Indiana | UCLA 14, Indiana 28 | Indiana 84% | UCLA +505 / Indiana -505 | 13.8 – 27.2 | 3–24 / 13–42 | Indiana -6.3 / Indiana -14.2 | 42.2 / 40.8 | no edge | UCLA (+465): EV +3.7%, 18%, stake 0.2u | no edge | neutral site |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 12/12 3:00 PM | Navy vs Army | Navy 17, Army 20 | Army 53% | Navy +115 / Army -115 | 20.3 – 21.5 | 7–34 / 10–35 | Navy -2.1 / Army -1.5 | 57.8 / 38.5 | no edge | no edge | Over 38.5 (-110*): EV +13.1%, 59%, stake 3.0u | neutral site, * price not posted; assumed -110 |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 891 | 11.76 | 12.14 | 8.50 | 77.9% | 0.153 | 81.8% |
| Model only (before blending) | 891 | 12.36 | 12.52 | 8.76 | 75.5% | – | – |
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
| 1 | Georgia | SEC | +29.3 | +10.0 | +12.3 | +1.1 | +5.8 | 1962 |
| 2 | Notre Dame | FBS Independents | +26.1 | +9.8 | +10.1 | +1.1 | +5.2 | 1910 |
| 3 | Ohio State | Big Ten | +24.3 | +11.8 | +8.2 | +0.4 | +3.8 | 1806 |
| 4 | Utah | Big 12 | +24.0 | +12.6 | +6.1 | +0.3 | +4.9 | 1892 |
| 5 | Miami | ACC | +23.6 | +14.5 | +4.0 | +0.2 | +4.9 | 1890 |
| 6 | LSU | SEC | +22.9 | +7.6 | +13.1 | -0.2 | +2.5 | 1701 |
| 7 | Wake Forest | ACC | +22.3 | +8.3 | +9.4 | +0.8 | +3.9 | 1811 |
| 8 | Texas | SEC | +21.5 | +2.6 | +12.8 | +1.3 | +4.7 | 1876 |
| 9 | Indiana | Big Ten | +21.3 | +5.1 | +10.1 | +0.7 | +5.3 | 1918 |
| 10 | Oregon | Big Ten | +20.8 | +6.9 | +9.4 | +0.8 | +3.6 | 1787 |
| 11 | Alabama | SEC | +20.6 | +8.1 | +8.4 | +0.5 | +3.5 | 1782 |
| 12 | Texas Tech | Big 12 | +20.3 | +3.2 | +10.9 | +2.0 | +4.1 | 1828 |
| 13 | Tennessee | SEC | +19.6 | +1.9 | +12.1 | +1.6 | +4.0 | 1822 |
| 14 | Oklahoma | SEC | +19.5 | +3.0 | +12.7 | +0.8 | +3.0 | 1740 |
| 15 | Ole Miss | SEC | +18.2 | +10.8 | +3.8 | +0.6 | +3.0 | 1740 |
| 16 | Iowa | Big Ten | +17.4 | +2.4 | +9.9 | +0.9 | +4.2 | 1833 |
| 17 | Louisville | ACC | +16.4 | +8.1 | +5.3 | +0.5 | +2.5 | 1702 |
| 18 | USC | Big Ten | +16.2 | +11.2 | +1.3 | +0.2 | +3.6 | 1790 |
| 19 | Auburn | SEC | +15.7 | +6.8 | +6.3 | +0.6 | +2.0 | 1665 |
| 20 | UCLA | Big Ten | +15.0 | +3.3 | +9.1 | +0.7 | +1.8 | 1649 |
| 21 | BYU | Big 12 | +13.6 | +4.7 | +4.6 | +0.7 | +3.6 | 1785 |
| 22 | Missouri | SEC | +13.1 | +4.8 | +5.9 | +0.3 | +2.1 | 1670 |
| 23 | Florida | SEC | +13.0 | +5.1 | +5.6 | +0.7 | +1.6 | 1636 |
| 24 | Arizona | Big 12 | +12.7 | +5.9 | +3.8 | +0.1 | +3.0 | 1739 |
| 25 | Penn State | Big Ten | +12.5 | +4.5 | +6.0 | +0.2 | +1.8 | 1649 |
| 26 | Nebraska | Big Ten | +12.4 | +4.4 | +6.4 | +0.4 | +1.2 | 1605 |
| 27 | Washington | Big Ten | +11.7 | +3.7 | +4.7 | +0.2 | +3.1 | 1746 |
| 28 | Wisconsin | Big Ten | +10.6 | +1.1 | +7.4 | +0.5 | +1.6 | 1634 |
| 29 | Michigan | Big Ten | +9.9 | +0.8 | +8.2 | -0.0 | +1.0 | 1586 |
| 30 | Oklahoma State | Big 12 | +9.8 | +9.1 | -0.2 | +0.2 | +0.8 | 1570 |
| 31 | Northwestern | Big Ten | +9.7 | +5.7 | +2.1 | +0.6 | +1.2 | 1604 |
| 32 | Houston | Big 12 | +9.6 | +8.8 | -1.2 | +0.3 | +1.8 | 1648 |
| 33 | Baylor | Big 12 | +9.6 | +1.0 | +7.0 | +0.8 | +0.8 | 1569 |
| 34 | SMU | ACC | +8.6 | +6.1 | +1.0 | +0.2 | +1.3 | 1613 |
| 35 | South Carolina | SEC | +8.3 | +4.0 | +3.0 | +0.5 | +0.8 | 1570 |
| 36 | Kansas | Big 12 | +7.8 | +4.9 | +3.3 | -0.1 | -0.4 | 1478 |
| 37 | Texas A&M | SEC | +7.7 | -0.8 | +8.0 | +0.3 | +0.2 | 1522 |
| 38 | Iowa State | Big 12 | +7.5 | +5.4 | +0.8 | +0.9 | +0.4 | 1538 |
| 39 | Kentucky | SEC | +7.0 | +2.5 | +2.9 | +0.6 | +1.1 | 1597 |
| 40 | Colorado | Big 12 | +6.1 | +2.9 | +4.1 | -0.4 | -0.6 | 1464 |
| 41 | Boise State | Pac-12 | +5.9 | +6.4 | -3.4 | +0.3 | +2.6 | 1707 |
| 42 | Clemson | ACC | +5.9 | -5.2 | +8.8 | +0.8 | +1.5 | 1626 |
| 43 | Virginia | ACC | +5.9 | -0.4 | +5.0 | +0.0 | +1.2 | 1601 |
| 44 | Duke | ACC | +5.8 | +2.7 | +1.4 | +0.4 | +1.4 | 1618 |
| 45 | Mississippi State | SEC | +5.0 | +2.1 | +3.6 | +0.2 | -0.9 | 1438 |
| 46 | Arizona State | Big 12 | +4.5 | +0.6 | +3.3 | +0.1 | +0.5 | 1549 |
| 47 | Kansas State | Big 12 | +4.2 | +3.3 | +2.0 | +0.2 | -1.4 | 1398 |
| 48 | Cincinnati | Big 12 | +4.1 | +8.9 | -5.1 | +0.2 | +0.0 | 1512 |
| 49 | Illinois | Big Ten | +3.7 | +4.5 | -1.7 | +0.4 | +0.6 | 1553 |
| 50 | North Carolina | ACC | +3.7 | +3.3 | -0.3 | +0.2 | +0.5 | 1550 |
| 51 | Vanderbilt | SEC | +3.6 | +1.6 | +1.4 | +0.8 | -0.2 | 1496 |
| 52 | TCU | Big 12 | +3.5 | -2.3 | +5.3 | -0.3 | +0.8 | 1567 |
| 53 | Maryland | Big Ten | +3.1 | +1.1 | +3.2 | +0.3 | -1.5 | 1396 |
| 54 | UCF | Big 12 | +2.6 | +2.6 | +0.9 | -0.2 | -0.7 | 1454 |
| 55 | UTSA | American Athletic | +2.4 | +2.1 | -1.6 | -0.1 | +2.0 | 1665 |
| 56 | NC State | ACC | +2.3 | +4.9 | -1.4 | -0.9 | -0.3 | 1482 |
| 57 | James Madison | Sun Belt | +2.3 | +0.3 | +0.1 | +0.2 | +1.7 | 1639 |
| 58 | Florida State | ACC | +2.0 | +3.2 | +0.2 | -0.5 | -0.8 | 1445 |
| 59 | Liberty | Conference USA | +1.9 | +2.6 | -1.9 | -0.1 | +1.3 | 1606 |
| 60 | Texas State | Pac-12 | +1.9 | +7.6 | -5.7 | -0.9 | +0.9 | 1580 |
| 61 | Oregon State | Pac-12 | +1.8 | +4.9 | -3.2 | +0.0 | +0.2 | 1521 |
| 62 | Arkansas | SEC | +1.8 | +1.2 | +1.2 | -0.4 | -0.2 | 1496 |
| 63 | North Texas | American Athletic | +1.5 | +6.8 | -5.7 | -0.7 | +1.1 | 1594 |
| 64 | Tulsa | American Athletic | +1.3 | +0.3 | +1.7 | -0.7 | -0.1 | 1504 |
| 65 | Minnesota | Big Ten | +1.0 | -3.3 | +3.5 | +0.9 | -0.2 | 1496 |
| 66 | New Mexico | Mountain West | +0.2 | -3.4 | +1.7 | +0.1 | +1.8 | 1649 |
| 67 | Memphis | American Athletic | +0.1 | +3.6 | -3.6 | -0.7 | +0.7 | 1561 |
| 68 | Syracuse | ACC | -0.1 | +1.2 | +1.2 | -0.9 | -1.6 | 1386 |
| 69 | UConn | FBS Independents | -0.5 | +3.0 | -4.1 | -0.1 | +0.6 | 1558 |
| 70 | Pittsburgh | ACC | -0.6 | -5.3 | +5.1 | +0.6 | -1.0 | 1434 |
| 71 | Toledo | Mid-American | -0.7 | -3.4 | +1.8 | -0.3 | +1.2 | 1598 |
| 72 | Florida Atlantic | American Athletic | -0.9 | +3.7 | -6.6 | +1.2 | +0.9 | 1577 |
| 73 | Virginia Tech | ACC | -0.9 | -0.0 | +0.4 | -0.3 | -1.0 | 1429 |
| 74 | Navy | American Athletic | -1.3 | +3.9 | -4.9 | -0.4 | +0.2 | 1523 |
| 75 | Georgia Southern | Sun Belt | -1.6 | -0.6 | -2.3 | -0.6 | +1.9 | 1656 |
| 76 | Louisiana Tech | Sun Belt | -1.7 | -2.7 | +1.0 | -0.7 | +0.7 | 1561 |
| 77 | West Virginia | Big 12 | -1.8 | +4.8 | -5.3 | -0.1 | -1.2 | 1413 |
| 78 | North Dakota State | Mountain West | -2.2 | -5.8 | +3.1 | +0.9 | -0.4 | 1477 |
| 79 | Michigan State | Big Ten | -2.4 | -3.0 | +1.3 | +0.0 | -0.7 | 1451 |
| 80 | South Florida | American Athletic | -2.8 | -1.1 | -2.0 | +0.2 | +0.1 | 1514 |
| 81 | Stanford | ACC | -3.0 | +0.4 | -4.2 | +0.2 | +0.6 | 1552 |
| 82 | Purdue | Big Ten | -3.1 | +2.2 | -3.9 | +0.6 | -2.1 | 1349 |
| 83 | Jacksonville State | Conference USA | -3.3 | -0.7 | -2.8 | +0.3 | -0.0 | 1506 |
| 84 | Army | American Athletic | -3.9 | +3.3 | -7.5 | +0.2 | +0.1 | 1517 |
| 85 | UNLV | Mountain West | -4.6 | -2.0 | -3.6 | +0.4 | +0.7 | 1561 |
| 86 | East Carolina | American Athletic | -4.6 | -7.2 | +3.9 | -1.1 | -0.3 | 1487 |
| 87 | Air Force | Mountain West | -4.6 | +2.4 | -7.0 | +0.1 | +0.0 | 1510 |
| 88 | Miami (OH) | Mid-American | -4.7 | -3.3 | -2.3 | +0.6 | +0.3 | 1535 |
| 89 | San Diego State | Pac-12 | -4.9 | -4.3 | +0.1 | +0.2 | -0.8 | 1448 |
| 90 | Ohio | Mid-American | -5.3 | -1.8 | -3.2 | -0.2 | +0.0 | 1510 |
| 91 | Georgia Tech | ACC | -5.5 | +0.5 | -4.8 | -0.3 | -0.9 | 1437 |
| 92 | Fresno State | Pac-12 | -5.6 | -1.5 | -3.3 | -0.1 | -0.7 | 1454 |
| 93 | Washington State | Pac-12 | -6.0 | -4.1 | +0.1 | -0.7 | -1.3 | 1409 |
| 94 | Rutgers | Big Ten | -6.2 | +1.3 | -5.9 | +0.5 | -2.2 | 1341 |
| 95 | California | ACC | -6.2 | -2.2 | -1.5 | -1.0 | -1.6 | 1388 |
| 96 | Tulane | American Athletic | -6.6 | -4.0 | -2.1 | +0.0 | -0.6 | 1465 |
| 97 | Delaware | Conference USA | -6.7 | +1.0 | -6.2 | +0.0 | -1.5 | 1394 |
| 98 | Western Michigan | Mid-American | -6.9 | -3.6 | -4.3 | +0.6 | +0.5 | 1546 |
| 99 | Louisiana | Sun Belt | -7.0 | -2.4 | -5.0 | +0.1 | +0.3 | 1536 |
| 100 | Boston College | ACC | -7.2 | -4.0 | -2.0 | -0.5 | -0.7 | 1454 |
| 101 | Utah State | Pac-12 | -8.3 | -8.2 | +1.9 | -1.1 | -1.0 | 1434 |
| 102 | UAB | American Athletic | -9.1 | -8.3 | +0.5 | -0.2 | -1.1 | 1425 |
| 103 | South Alabama | Sun Belt | -9.1 | +0.9 | -9.7 | +0.3 | -0.6 | 1462 |
| 104 | Kennesaw State | Conference USA | -9.7 | -3.7 | -4.3 | -0.7 | -1.0 | 1434 |
| 105 | Marshall | Sun Belt | -10.1 | -5.4 | -3.8 | -0.1 | -0.8 | 1444 |
| 106 | Wyoming | Mountain West | -10.9 | -5.9 | -3.6 | -0.2 | -1.2 | 1419 |
| 107 | Temple | American Athletic | -10.9 | +0.1 | -7.5 | -0.5 | -3.1 | 1271 |
| 108 | App State | Sun Belt | -11.3 | -5.9 | -2.7 | -1.1 | -1.7 | 1378 |
| 109 | Central Michigan | Mid-American | -11.5 | -5.4 | -4.9 | -0.0 | -1.2 | 1418 |
| 110 | Arkansas State | Sun Belt | -11.5 | -3.6 | -6.4 | +0.1 | -1.6 | 1384 |
| 111 | Hawai'i | Mountain West | -11.8 | -5.8 | -5.0 | +1.4 | -2.4 | 1321 |
| 112 | Georgia State | Sun Belt | -12.4 | -1.4 | -8.6 | -0.4 | -1.9 | 1359 |
| 113 | Western Kentucky | Conference USA | -12.4 | -5.2 | -4.2 | -0.6 | -2.4 | 1321 |
| 114 | Nevada | Mountain West | -12.6 | -10.5 | -0.8 | +0.8 | -2.1 | 1348 |
| 115 | Buffalo | Mid-American | -12.8 | -9.2 | -4.4 | +0.5 | +0.3 | 1531 |
| 116 | Colorado State | Pac-12 | -13.2 | +6.1 | -15.1 | -0.5 | -3.7 | 1225 |
| 117 | Old Dominion | Sun Belt | -13.4 | -12.5 | +3.3 | -1.8 | -2.4 | 1323 |
| 118 | Rice | American Athletic | -13.8 | -3.2 | -6.1 | -1.0 | -3.5 | 1238 |
| 119 | Coastal Carolina | Sun Belt | -13.9 | -7.0 | -4.8 | +0.1 | -2.2 | 1335 |
| 120 | Middle Tennessee | Conference USA | -13.9 | -3.5 | -8.4 | +0.3 | -2.3 | 1326 |
| 121 | Florida International | Conference USA | -14.1 | -8.2 | -2.3 | -1.3 | -2.3 | 1327 |
| 122 | Troy | Sun Belt | -14.7 | -9.7 | -0.7 | -1.4 | -2.9 | 1283 |
| 123 | San José State | Mountain West | -15.0 | -9.1 | -2.5 | -0.4 | -3.0 | 1274 |
| 124 | Southern Miss | Sun Belt | -16.4 | -8.4 | -4.7 | -1.4 | -2.0 | 1350 |
| 125 | UL Monroe | Sun Belt | -17.4 | -5.8 | -6.1 | -1.1 | -4.4 | 1165 |
| 126 | New Mexico State | Conference USA | -17.9 | -6.8 | -5.2 | -1.7 | -4.1 | 1188 |
| 127 | Missouri State | Conference USA | -18.3 | -5.1 | -9.1 | -1.0 | -3.1 | 1265 |
| 128 | Bowling Green | Mid-American | -18.5 | -12.7 | -2.3 | -0.1 | -3.3 | 1250 |
| 129 | Massachusetts | Mid-American | -18.8 | -10.3 | -4.5 | -0.5 | -3.5 | 1237 |
| 130 | Eastern Michigan | Mid-American | -19.2 | -8.3 | -7.5 | -0.7 | -2.7 | 1296 |
| 131 | Northern Illinois | Mountain West | -19.8 | -4.6 | -8.9 | -1.3 | -5.0 | 1122 |
| 132 | Charlotte | American Athletic | -19.9 | -7.9 | -7.2 | -0.4 | -4.3 | 1173 |
| 133 | Ball State | Mid-American | -20.7 | -7.4 | -8.7 | -0.6 | -4.0 | 1194 |
| 134 | Sacramento State | Mid-American | -20.7 | -10.7 | -4.9 | -0.3 | -4.9 | 1128 |
| 135 | Sam Houston | Conference USA | -21.3 | -13.4 | -1.4 | -1.1 | -5.4 | 1089 |
| 136 | Kent State | Mid-American | -22.1 | -11.0 | -6.2 | -0.8 | -4.1 | 1186 |
| 137 | Akron | Mid-American | -23.3 | -9.4 | -8.9 | -0.8 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -23.9 | -11.1 | -5.9 | -1.2 | -5.7 | 1062 |

## Current model fit

- Fitted on 4508 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.9 points.
- Elo weight: 0.21 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 83% for the total.
