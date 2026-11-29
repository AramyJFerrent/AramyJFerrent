# College football score predictions

Updated Sun Nov 29, 2026 04:28 AM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fri 12/04 7:00 PM | Jacksonville State @ Liberty | Jacksonville State 17, Liberty 31 | Liberty 82% | Jacksonville State +445 / Liberty -445 | 19.5 – 32.8 | 7–33 / 17–48 | Liberty -11.4 / Liberty -13.5 | 51.5 / 52.5 | no edge | no edge | no edge |  |
| Fri 12/04 8:00 PM | Texas Tech vs Utah | Texas Tech 28, Utah 31 | Utah 55% | Texas Tech +125 / Utah -125 | 28.3 – 30.7 | 14–43 / 17–45 | Utah -1.1 / Utah -2.5 | 52.0 / 60.5 | no edge | no edge | no edge | neutral site |
| Fri 12/04 8:00 PM | San Diego State @ Boise State | San Diego State 21, Boise State 38 | Boise State 86% | San Diego State +630 / Boise State -630 | 20.6 – 36.7 | 7–34 / 21–52 | Boise State -12.0 / Boise State -16.5 | 56.2 / 57.5 | no edge | no edge | no edge |  |
| Sat 12/05 12:00 PM | Wake Forest vs Miami | Wake Forest 28, Miami 31 | Miami 57% | Wake Forest +130 / Miami -130 | 27.6 – 30.4 | 14–42 / 16–45 | Miami -0.9 / Miami -3.0 | 55.5 / 58.5 | no edge | no edge | no edge | neutral site |
| Sat 12/05 12:00 PM | Toledo vs Buffalo | Toledo 28, Buffalo 21 | Toledo 69% | Toledo -225 / Buffalo +225 | 28.6 – 21.1 | 14–43 / 9–34 | Toledo -11.5 / Toledo -7.0 | 50.6 / 49.5 | no edge | no edge | no edge | neutral site |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 12/12 3:00 PM | Navy vs Army | Navy 21, Army 24 | Army 53% | Navy +110 / Army -110 | 21.2 – 22.3 | 9–35 / 10–35 | Navy -2.2 / Army -1.5 | 57.8 / 40.5 | no edge | no edge | Over 40.5 (-110*): EV +12.0%, 59%, stake 3.0u | neutral site, * price not posted; assumed -110 |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 877 | 11.76 | 12.19 | 8.52 | 78.1% | 0.151 | 81.9% |
| Model only (before blending) | 877 | 12.37 | 12.56 | 8.77 | 75.9% | – | – |
| Betting line when predicted | 875 | 11.76 | 12.15 | 8.51 | 78.2% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin of an FBS game by about 12.5 points.

501 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 14 | 3-11-0 | 4.9 | +0.24 | +4.9% | +4.8% |
| Total | 13 | 6-7-0 | 18.6 | -3.68 | -19.7% | +6.8% |

13 of these edges were priced at an assumed -110 (price not posted).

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

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +29.8 | +10.3 | +12.6 | +1.1 | +5.9 | 1962 |
| 2 | Notre Dame | FBS Independents | +26.7 | +10.2 | +10.3 | +1.1 | +5.2 | 1910 |
| 3 | Ohio State | Big Ten | +24.4 | +11.8 | +8.2 | +0.5 | +3.8 | 1806 |
| 4 | Miami | ACC | +23.8 | +14.5 | +4.1 | +0.2 | +4.9 | 1890 |
| 5 | Utah | Big 12 | +23.5 | +12.0 | +6.2 | +0.4 | +4.9 | 1892 |
| 6 | LSU | SEC | +23.2 | +7.6 | +13.3 | -0.2 | +2.5 | 1701 |
| 7 | Wake Forest | ACC | +22.4 | +8.2 | +9.6 | +0.7 | +3.9 | 1811 |
| 8 | Alabama | SEC | +21.9 | +8.2 | +8.7 | +0.6 | +4.3 | 1842 |
| 9 | Texas | SEC | +21.7 | +2.6 | +13.0 | +1.3 | +4.8 | 1876 |
| 10 | Oregon | Big Ten | +21.3 | +6.6 | +9.6 | +0.9 | +4.2 | 1835 |
| 11 | Texas Tech | Big 12 | +20.8 | +3.2 | +11.5 | +2.0 | +4.1 | 1828 |
| 12 | Indiana | Big Ten | +20.8 | +5.4 | +9.7 | +0.4 | +5.3 | 1916 |
| 13 | Tennessee | SEC | +19.5 | +2.5 | +11.5 | +1.7 | +3.9 | 1807 |
| 14 | Oklahoma | SEC | +19.4 | +3.0 | +12.6 | +0.8 | +3.0 | 1740 |
| 15 | Ole Miss | SEC | +18.3 | +10.9 | +3.8 | +0.6 | +3.0 | 1740 |
| 16 | Iowa | Big Ten | +17.7 | +2.6 | +10.0 | +0.9 | +4.2 | 1833 |
| 17 | Louisville | ACC | +16.5 | +8.2 | +5.4 | +0.5 | +2.5 | 1702 |
| 18 | USC | Big Ten | +16.4 | +11.2 | +1.4 | +0.2 | +3.6 | 1790 |
| 19 | UCLA | Big Ten | +14.9 | +3.1 | +9.2 | +0.8 | +1.8 | 1649 |
| 20 | Auburn | SEC | +14.7 | +6.6 | +6.3 | +0.6 | +1.2 | 1605 |
| 21 | BYU | Big 12 | +14.2 | +4.9 | +5.0 | +0.7 | +3.6 | 1785 |
| 22 | Missouri | SEC | +13.2 | +5.0 | +5.9 | +0.3 | +2.1 | 1670 |
| 23 | Florida | SEC | +13.1 | +5.0 | +5.7 | +0.7 | +1.6 | 1636 |
| 24 | Penn State | Big Ten | +12.6 | +4.5 | +6.0 | +0.3 | +1.8 | 1649 |
| 25 | Nebraska | Big Ten | +12.5 | +4.5 | +6.4 | +0.3 | +1.2 | 1605 |
| 26 | Arizona | Big 12 | +11.1 | +5.5 | +2.8 | +0.0 | +2.7 | 1718 |
| 27 | Washington | Big Ten | +10.8 | +3.4 | +4.9 | +0.1 | +2.4 | 1698 |
| 28 | Wisconsin | Big Ten | +10.7 | +1.1 | +7.5 | +0.5 | +1.6 | 1634 |
| 29 | Michigan | Big Ten | +10.0 | +0.8 | +8.3 | -0.1 | +1.0 | 1586 |
| 30 | Northwestern | Big Ten | +9.8 | +5.8 | +2.1 | +0.6 | +1.2 | 1604 |
| 31 | Houston | Big 12 | +9.7 | +8.7 | -0.8 | +0.3 | +1.6 | 1633 |
| 32 | Baylor | Big 12 | +9.6 | +0.5 | +7.3 | +0.8 | +1.0 | 1583 |
| 33 | Oklahoma State | Big 12 | +9.1 | +8.3 | -0.0 | +0.1 | +0.7 | 1560 |
| 34 | SMU | ACC | +8.5 | +6.1 | +0.8 | +0.2 | +1.3 | 1613 |
| 35 | Kansas | Big 12 | +8.3 | +4.6 | +4.0 | -0.0 | -0.3 | 1488 |
| 36 | South Carolina | SEC | +8.0 | +3.7 | +2.9 | +0.6 | +0.8 | 1570 |
| 37 | Texas A&M | SEC | +7.8 | -0.8 | +8.1 | +0.3 | +0.2 | 1522 |
| 38 | Iowa State | Big 12 | +7.5 | +5.4 | +0.8 | +0.9 | +0.4 | 1538 |
| 39 | Kentucky | SEC | +7.1 | +2.5 | +2.9 | +0.6 | +1.1 | 1597 |
| 40 | Arizona State | Big 12 | +6.2 | +1.7 | +3.6 | +0.2 | +0.8 | 1569 |
| 41 | Colorado | Big 12 | +6.1 | +3.1 | +4.0 | -0.4 | -0.6 | 1464 |
| 42 | Clemson | ACC | +6.0 | -5.3 | +8.9 | +0.9 | +1.5 | 1626 |
| 43 | Duke | ACC | +6.0 | +2.7 | +1.5 | +0.4 | +1.4 | 1618 |
| 44 | Virginia | ACC | +5.9 | -0.3 | +5.0 | +0.1 | +1.2 | 1601 |
| 45 | Mississippi State | SEC | +5.0 | +2.1 | +3.6 | +0.2 | -0.9 | 1438 |
| 46 | Boise State | Pac-12 | +4.9 | +6.2 | -3.7 | -0.1 | +2.5 | 1701 |
| 47 | Vanderbilt | SEC | +4.3 | +2.4 | +1.0 | +0.9 | +0.0 | 1510 |
| 48 | Kansas State | Big 12 | +4.1 | +3.4 | +2.0 | +0.2 | -1.4 | 1398 |
| 49 | Illinois | Big Ten | +3.8 | +4.6 | -1.7 | +0.4 | +0.6 | 1553 |
| 50 | Cincinnati | Big 12 | +3.8 | +8.7 | -5.2 | +0.2 | +0.0 | 1512 |
| 51 | North Carolina | ACC | +3.7 | +3.4 | -0.2 | +0.0 | +0.5 | 1550 |
| 52 | TCU | Big 12 | +3.5 | -2.3 | +5.3 | -0.3 | +0.8 | 1567 |
| 53 | Texas State | Pac-12 | +3.0 | +7.6 | -5.3 | -0.8 | +1.5 | 1628 |
| 54 | Liberty | Conference USA | +2.9 | +2.8 | -1.3 | +0.1 | +1.3 | 1606 |
| 55 | UCF | Big 12 | +2.8 | +2.7 | +1.1 | -0.3 | -0.7 | 1454 |
| 56 | Maryland | Big Ten | +2.8 | +1.1 | +3.0 | +0.2 | -1.5 | 1396 |
| 57 | UTSA | American Athletic | +2.5 | +2.2 | -1.6 | -0.1 | +2.0 | 1665 |
| 58 | James Madison | Sun Belt | +2.4 | +0.4 | +0.1 | +0.2 | +1.7 | 1639 |
| 59 | NC State | ACC | +2.2 | +4.7 | -1.4 | -0.8 | -0.3 | 1482 |
| 60 | Florida State | ACC | +2.0 | +3.2 | +0.1 | -0.6 | -0.8 | 1445 |
| 61 | Arkansas | SEC | +1.6 | +0.9 | +1.2 | -0.4 | -0.2 | 1496 |
| 62 | North Texas | American Athletic | +1.5 | +6.9 | -5.7 | -0.8 | +1.1 | 1594 |
| 63 | Pittsburgh | ACC | +1.5 | -4.1 | +5.1 | +0.4 | -0.0 | 1506 |
| 64 | Tulsa | American Athletic | +1.2 | +0.2 | +1.7 | -0.6 | -0.1 | 1504 |
| 65 | New Mexico | Mountain West | +0.9 | -2.8 | +2.0 | -0.2 | +1.8 | 1649 |
| 66 | Minnesota | Big Ten | +0.7 | -3.5 | +3.4 | +1.0 | -0.2 | 1496 |
| 67 | Oregon State | Pac-12 | +0.5 | +4.8 | -3.4 | -0.1 | -0.8 | 1448 |
| 68 | Memphis | American Athletic | +0.1 | +3.7 | -3.6 | -0.7 | +0.7 | 1561 |
| 69 | Syracuse | ACC | -0.3 | +1.2 | +1.0 | -0.9 | -1.6 | 1386 |
| 70 | UConn | FBS Independents | -0.3 | +3.2 | -4.1 | -0.1 | +0.6 | 1558 |
| 71 | Louisiana Tech | Sun Belt | -0.4 | -2.3 | +1.8 | -0.6 | +0.7 | 1561 |
| 72 | Toledo | Mid-American | -0.7 | -3.4 | +1.7 | -0.2 | +1.2 | 1598 |
| 73 | Florida Atlantic | American Athletic | -0.8 | +3.7 | -6.6 | +1.2 | +0.9 | 1577 |
| 74 | Virginia Tech | ACC | -1.1 | -0.1 | +0.4 | -0.4 | -1.0 | 1429 |
| 75 | Navy | American Athletic | -1.2 | +4.0 | -4.9 | -0.4 | +0.2 | 1523 |
| 76 | West Virginia | Big 12 | -1.8 | +5.0 | -5.5 | -0.0 | -1.2 | 1413 |
| 77 | Georgia Southern | Sun Belt | -2.4 | -1.2 | -2.5 | -0.6 | +1.9 | 1656 |
| 78 | Purdue | Big Ten | -2.5 | +2.7 | -4.1 | +1.0 | -2.0 | 1351 |
| 79 | Michigan State | Big Ten | -2.6 | -3.3 | +1.3 | +0.1 | -0.7 | 1451 |
| 80 | North Dakota State | Mountain West | -2.7 | -6.0 | +2.6 | +1.0 | -0.4 | 1477 |
| 81 | South Florida | American Athletic | -3.1 | -1.4 | -2.0 | +0.2 | +0.1 | 1514 |
| 82 | Stanford | ACC | -3.1 | +0.5 | -4.4 | +0.2 | +0.6 | 1552 |
| 83 | San Diego State | Pac-12 | -3.7 | -3.6 | -0.1 | +0.3 | -0.3 | 1483 |
| 84 | Army | American Athletic | -3.9 | +3.3 | -7.5 | +0.1 | +0.1 | 1517 |
| 85 | Fresno State | Pac-12 | -4.2 | -1.2 | -3.1 | -0.1 | +0.2 | 1527 |
| 86 | Jacksonville State | Conference USA | -4.5 | -1.2 | -3.3 | +0.0 | -0.0 | 1506 |
| 87 | Miami (OH) | Mid-American | -4.5 | -3.3 | -2.0 | +0.5 | +0.3 | 1535 |
| 88 | Air Force | Mountain West | -4.6 | +2.4 | -7.0 | -0.0 | +0.0 | 1510 |
| 89 | East Carolina | American Athletic | -4.7 | -7.3 | +3.9 | -1.2 | -0.3 | 1487 |
| 90 | UNLV | Mountain West | -5.1 | -2.6 | -3.3 | +0.3 | +0.5 | 1544 |
| 91 | Ohio | Mid-American | -5.3 | -1.8 | -3.4 | -0.2 | +0.0 | 1510 |
| 92 | Georgia Tech | ACC | -5.5 | +0.5 | -4.8 | -0.3 | -0.9 | 1437 |
| 93 | Rutgers | Big Ten | -6.1 | +1.3 | -5.8 | +0.5 | -2.2 | 1341 |
| 94 | Tulane | American Athletic | -6.6 | -4.2 | -1.9 | +0.1 | -0.6 | 1465 |
| 95 | Delaware | Conference USA | -6.7 | +1.0 | -6.3 | +0.0 | -1.5 | 1394 |
| 96 | Louisiana | Sun Belt | -6.8 | -2.3 | -5.0 | +0.1 | +0.3 | 1536 |
| 97 | Western Michigan | Mid-American | -7.0 | -3.9 | -4.4 | +0.8 | +0.5 | 1546 |
| 98 | Boston College | ACC | -7.4 | -4.2 | -1.9 | -0.6 | -0.7 | 1454 |
| 99 | Washington State | Pac-12 | -7.4 | -4.6 | -0.3 | -0.8 | -1.7 | 1374 |
| 100 | California | ACC | -8.2 | -2.1 | -2.7 | -0.9 | -2.5 | 1317 |
| 101 | South Alabama | Sun Belt | -9.1 | +0.8 | -9.6 | +0.2 | -0.6 | 1462 |
| 102 | UAB | American Athletic | -9.2 | -8.4 | +0.4 | -0.2 | -1.1 | 1425 |
| 103 | Utah State | Pac-12 | -9.4 | -8.7 | +2.0 | -1.2 | -1.6 | 1386 |
| 104 | Kennesaw State | Conference USA | -9.6 | -3.8 | -4.1 | -0.7 | -1.0 | 1434 |
| 105 | Marshall | Sun Belt | -10.2 | -5.4 | -4.0 | -0.0 | -0.8 | 1444 |
| 106 | Wyoming | Mountain West | -10.8 | -5.8 | -3.6 | -0.2 | -1.2 | 1419 |
| 107 | Temple | American Athletic | -11.0 | +0.1 | -7.6 | -0.4 | -3.1 | 1271 |
| 108 | App State | Sun Belt | -11.3 | -6.0 | -2.7 | -1.0 | -1.7 | 1378 |
| 109 | Central Michigan | Mid-American | -11.3 | -5.2 | -4.9 | -0.0 | -1.2 | 1418 |
| 110 | Arkansas State | Sun Belt | -11.8 | -3.8 | -6.5 | +0.1 | -1.6 | 1384 |
| 111 | Colorado State | Pac-12 | -12.1 | +6.3 | -14.6 | -0.2 | -3.6 | 1231 |
| 112 | Hawai'i | Mountain West | -12.3 | -6.0 | -4.8 | +1.0 | -2.5 | 1313 |
| 113 | Georgia State | Sun Belt | -12.4 | -1.3 | -8.7 | -0.4 | -1.9 | 1359 |
| 114 | Nevada | Mountain West | -12.6 | -11.1 | -0.4 | +0.7 | -1.9 | 1365 |
| 115 | Western Kentucky | Conference USA | -12.8 | -5.5 | -4.2 | -0.6 | -2.4 | 1321 |
| 116 | Buffalo | Mid-American | -12.9 | -9.2 | -4.5 | +0.5 | +0.3 | 1531 |
| 117 | Old Dominion | Sun Belt | -13.6 | -12.6 | +3.2 | -1.9 | -2.4 | 1323 |
| 118 | Coastal Carolina | Sun Belt | -13.8 | -7.0 | -4.7 | +0.2 | -2.2 | 1335 |
| 119 | Rice | American Athletic | -13.9 | -3.2 | -6.2 | -1.0 | -3.5 | 1238 |
| 120 | Middle Tennessee | Conference USA | -14.1 | -3.5 | -8.4 | +0.2 | -2.4 | 1326 |
| 121 | Florida International | Conference USA | -14.3 | -8.2 | -2.4 | -1.3 | -2.3 | 1327 |
| 122 | Troy | Sun Belt | -14.5 | -9.6 | -0.5 | -1.4 | -2.9 | 1283 |
| 123 | San José State | Mountain West | -15.3 | -9.2 | -2.5 | -0.5 | -3.0 | 1274 |
| 124 | Southern Miss | Sun Belt | -16.3 | -8.3 | -4.7 | -1.3 | -2.1 | 1350 |
| 125 | UL Monroe | Sun Belt | -17.7 | -5.9 | -6.3 | -1.1 | -4.4 | 1165 |
| 126 | New Mexico State | Conference USA | -17.8 | -6.8 | -5.0 | -1.8 | -4.1 | 1188 |
| 127 | Bowling Green | Mid-American | -18.4 | -12.1 | -2.9 | -0.1 | -3.3 | 1250 |
| 128 | Missouri State | Conference USA | -18.4 | -5.2 | -9.1 | -1.0 | -3.1 | 1265 |
| 129 | Massachusetts | Mid-American | -18.9 | -9.8 | -5.1 | -0.5 | -3.5 | 1237 |
| 130 | Eastern Michigan | Mid-American | -19.4 | -8.4 | -7.5 | -0.7 | -2.7 | 1296 |
| 131 | Charlotte | American Athletic | -20.2 | -8.0 | -7.4 | -0.5 | -4.3 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.2 | -4.6 | -9.2 | -1.4 | -5.0 | 1122 |
| 133 | Sacramento State | Mid-American | -20.4 | -11.1 | -4.7 | +0.2 | -4.8 | 1136 |
| 134 | Ball State | Mid-American | -20.7 | -7.4 | -8.7 | -0.5 | -4.1 | 1194 |
| 135 | Sam Houston | Conference USA | -21.4 | -13.4 | -1.4 | -1.2 | -5.4 | 1089 |
| 136 | Kent State | Mid-American | -22.0 | -11.0 | -6.2 | -0.6 | -4.2 | 1186 |
| 137 | Akron | Mid-American | -23.2 | -9.3 | -9.0 | -0.7 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -24.3 | -11.1 | -6.2 | -1.2 | -5.8 | 1062 |

## Current model fit

- Fitted on 4494 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.8 points.
- Elo weight: 0.21 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 82% for the total.
