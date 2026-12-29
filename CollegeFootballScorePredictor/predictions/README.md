# College football score predictions

Updated Tue Dec 29, 2026 03:56 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/29 5:30 PM | Oklahoma State vs Clemson | Oklahoma State 24, Clemson 27 | Clemson 63% | Oklahoma State +170 / Clemson -170 | 22.6 – 27.4 | 10–36 / 14–42 | Oklahoma State -3.1 / Clemson -5.5 | 52.4 / 49.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 9:00 PM | Houston vs Oregon | Houston 24, Oregon 31 | Oregon 66% | Houston +190 / Oregon -190 | 26.7 – 33.1 | 13–41 / 17–49 | Oregon -10.8 / Oregon -6.0 | 56.9 / 60.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 11:30 AM | Louisville vs Auburn | Louisville 17, Auburn 31 | Auburn 80% | Louisville +410 / Auburn -410 | 19.1 – 31.9 | 7–32 / 17–47 | Auburn -0.5 / Auburn -14.0 | 54.8 / 50.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 3:00 PM | Penn State vs Kentucky | Penn State 21, Kentucky 24 | Kentucky 59% | Penn State +145 / Kentucky -145 | 21.0 – 24.0 | 9–34 / 10–38 | Penn State -5.1 / Kentucky -3.8 | 48.3 / 44.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 7:30 PM | Miami vs Utah | Miami 31, Utah 34 | Utah 50% | Miami +100 / Utah -100 | 30.9 – 31.3 | 17–45 / 17–45 | Utah -2.1 / Utah -0.2 | 60.3 / 62.5 | no edge | no edge | no edge | neutral site |
| Thu 12/31 12:00 PM | Florida vs Nebraska | Florida 24, Nebraska 21 | Florida 56% | Florida -130 / Nebraska +130 | 25.0 – 22.6 | 13–38 / 10–37 | Florida -1.1 / Florida -2.5 | 49.0 / 47.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 2:00 PM | SMU vs UCLA | SMU 21, UCLA 28 | UCLA 70% | SMU +230 / UCLA -230 | 20.9 – 28.3 | 9–34 / 14–43 | UCLA -7.0 / UCLA -7.5 | 51.2 / 48.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 3:45 PM | USC vs Ole Miss | USC 31, Ole Miss 34 | Ole Miss 59% | USC +145 / Ole Miss -145 | 31.4 – 34.6 | 17–45 / 20–50 | Ole Miss -3.3 / Ole Miss -3.2 | 62.6 / 66.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 7:30 PM | Baylor vs Missouri | Baylor 21, Missouri 24 | Missouri 58% | Baylor +135 / Missouri -135 | 20.5 – 23.6 | 7–34 / 10–38 | Missouri -4.3 / Missouri -3.0 | 51.3 / 42.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 1/01 12:00 PM | Iowa vs Notre Dame | Iowa 17, Notre Dame 24 | Notre Dame 75% | Iowa +300 / Notre Dame -300 | 16.9 – 26.8 | 6–29 / 13–41 | Notre Dame -8.4 / Notre Dame -10.0 | 44.9 / 43.5 | no edge | no edge | no edge | neutral site |
| Fri 1/01 4:00 PM | BYU vs Georgia | BYU 17, Georgia 34 | Georgia 88% | BYU +755 / Georgia -755 | 16.0 – 33.1 | 6–28 / 18–49 | Georgia -13.1 / Georgia -17.5 | 45.9 / 49.8 | no edge | no edge | no edge | neutral site |
| Fri 1/01 8:00 PM | Texas vs Wake Forest | Texas 24, Wake Forest 21 | Texas 59% | Texas -145 / Wake Forest +145 | 23.7 – 20.5 | 10–37 / 7–34 | Texas -0.9 / Texas -3.5 | 46.4 / 43.8 | no edge | no edge | no edge | neutral site |
| Sat 1/02 12:00 PM | Oklahoma vs Wisconsin | Oklahoma 20, Wisconsin 17 | Oklahoma 58% | Oklahoma -140 / Wisconsin +140 | 20.4 – 17.4 | 7–34 / 7–30 | Oklahoma -7.9 / Oklahoma -2.5 | 38.9 / 37.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 3:30 PM | Memphis vs Louisiana Tech | Memphis 31, Louisiana Tech 24 | Memphis 73% | Memphis -275 / Louisiana Tech +275 | 32.4 – 23.1 | 17–48 / 10–37 | Memphis -1.6 / Memphis -10.0 | 55.4 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 4:30 PM | Ohio vs North Dakota State | Ohio 17, North Dakota State 27 | North Dakota State 76% | Ohio +310 / North Dakota State -310 | 17.4 – 27.1 | 7–30 / 14–42 | North Dakota State -7.0 / North Dakota State -10.0 | 45.7 / 44.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 7:30 PM | Iowa State vs LSU | Iowa State 24, LSU 31 | LSU 69% | Iowa State +225 / LSU -225 | 22.5 – 29.9 | 10–36 / 16–45 | LSU -14.0 / LSU -6.8 | 51.8 / 52.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 929 | 11.74 | 12.13 | 8.47 | 77.8% | 0.154 | 82.0% |
| Model only (before blending) | 929 | 12.39 | 12.50 | 8.73 | 75.2% | – | – |
| Betting line when predicted | 927 | 11.73 | 12.09 | 8.47 | 77.9% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin of an FBS game by about 12.5 points.

501 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 15 | 3-12-0 | 5.2 | -0.06 | -1.1% | +4.9% |
| Total | 15 | 8-7-0 | 23.1 | +0.42 | +1.8% | +8.0% |

15 of these edges were priced at an assumed -110 (price not posted).

Every edge logged before kickoff at the stake and price logged with it (backfilled games, and edges logged before edges were priced from the final prediction, are not included). Units are 1% of the bankroll; ROI is units won per unit staked, pushes returning the stake, and expected ROI is what the edges' EVs promised.

### Latest bowl and playoff results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| Arizona State vs Washington | 20–27 | 23–41 | 74% | yes |
| Louisiana vs Jacksonville State | 27–24 | 31–25 | 56% | yes |
| UTSA vs Air Force | 24–31 | 7–31 | 70% | no |
| Stanford vs Oregon State | 31–34 | 50–35 | 45% | no |
| Liberty vs New Mexico | 24–21 | 20–34 | 42% | yes |
| Wyoming vs Tulane | 24–21 | 34–26 | 54% | yes |
| San Diego State vs UNLV | 24–27 | 25–47 | 63% | no |
| Virginia vs Northwestern | 21–24 | 14–20 | 56% | yes |
| James Madison vs Pittsburgh | 28–21 | 31–17 | 74% | yes |
| Illinois vs North Carolina | 21–28 | 35–14 | 29% | no |
| Marshall vs Central Michigan | 24–17 | 41–24 | 67% | no |
| Minnesota vs UCF | 17–20 | 3–24 | 58% | no |
| Army vs Virginia Tech | 24–21 | 34–18 | 55% | yes |
| Duke vs Arizona | 24–31 | 14–24 | 68% | yes |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +29.9 | +10.6 | +12.5 | +0.9 | +5.9 | 1995 |
| 2 | Notre Dame | FBS Independents | +27.1 | +10.9 | +11.5 | -0.1 | +4.9 | 1910 |
| 3 | Utah | Big 12 | +24.1 | +12.9 | +6.3 | +0.2 | +4.7 | 1899 |
| 4 | Ohio State | Big Ten | +24.0 | +11.6 | +8.6 | +0.2 | +3.6 | 1807 |
| 5 | LSU | SEC | +23.3 | +8.5 | +12.8 | -0.3 | +2.3 | 1702 |
| 6 | Texas | SEC | +22.6 | +3.7 | +13.5 | +1.0 | +4.4 | 1869 |
| 7 | Wake Forest | ACC | +22.4 | +9.5 | +8.6 | +0.3 | +4.0 | 1838 |
| 8 | Miami | ACC | +22.2 | +14.0 | +3.7 | +0.0 | +4.4 | 1875 |
| 9 | Indiana | Big Ten | +21.6 | +6.8 | +9.9 | +0.4 | +4.5 | 1882 |
| 10 | Oregon | Big Ten | +21.0 | +7.3 | +9.6 | +0.6 | +3.4 | 1788 |
| 11 | Alabama | SEC | +20.6 | +7.7 | +8.3 | +1.1 | +3.5 | 1794 |
| 12 | Texas Tech | Big 12 | +20.3 | +3.2 | +12.0 | +1.5 | +3.6 | 1807 |
| 13 | Tennessee | SEC | +19.7 | +3.4 | +12.2 | +0.5 | +3.7 | 1811 |
| 14 | Oklahoma | SEC | +18.4 | +2.4 | +12.5 | +0.6 | +2.8 | 1741 |
| 15 | Ole Miss | SEC | +18.3 | +10.7 | +4.1 | +0.6 | +2.8 | 1740 |
| 16 | Iowa | Big Ten | +17.2 | +2.8 | +9.1 | +1.3 | +4.1 | 1846 |
| 17 | BYU | Big 12 | +17.2 | +6.9 | +5.9 | +0.5 | +3.9 | 1832 |
| 18 | Auburn | SEC | +16.1 | +6.7 | +6.9 | +0.6 | +1.9 | 1666 |
| 19 | Louisville | ACC | +15.9 | +7.8 | +5.5 | +0.3 | +2.3 | 1702 |
| 20 | USC | Big Ten | +15.6 | +11.3 | +0.9 | +0.0 | +3.4 | 1790 |
| 21 | UCLA | Big Ten | +14.2 | +3.1 | +9.1 | +0.4 | +1.6 | 1638 |
| 22 | Arizona | Big 12 | +14.0 | +6.5 | +3.8 | +0.6 | +3.1 | 1761 |
| 23 | Missouri | SEC | +13.0 | +4.4 | +6.6 | +0.1 | +2.0 | 1670 |
| 24 | Penn State | Big Ten | +12.6 | +4.8 | +6.2 | -0.0 | +1.7 | 1649 |
| 25 | Florida | SEC | +12.5 | +4.7 | +5.6 | +0.6 | +1.5 | 1636 |
| 26 | Washington | Big Ten | +12.2 | +3.8 | +5.3 | -0.1 | +3.1 | 1766 |
| 27 | Nebraska | Big Ten | +12.2 | +4.3 | +6.8 | -0.1 | +1.2 | 1606 |
| 28 | Wisconsin | Big Ten | +10.5 | +1.3 | +7.1 | +0.6 | +1.5 | 1634 |
| 29 | Houston | Big 12 | +10.4 | +9.4 | -1.0 | +0.4 | +1.7 | 1647 |
| 30 | Northwestern | Big Ten | +9.7 | +5.4 | +2.5 | +0.4 | +1.5 | 1633 |
| 31 | Oklahoma State | Big 12 | +9.6 | +9.3 | -0.3 | -0.1 | +0.7 | 1569 |
| 32 | Michigan | Big Ten | +9.3 | +0.6 | +8.3 | -0.6 | +0.9 | 1586 |
| 33 | Iowa State | Big 12 | +8.6 | +5.9 | +1.8 | +0.4 | +0.3 | 1537 |
| 34 | Baylor | Big 12 | +8.2 | +0.6 | +6.2 | +0.7 | +0.7 | 1568 |
| 35 | Texas A&M | SEC | +8.1 | -0.6 | +8.1 | +0.5 | +0.2 | 1523 |
| 36 | SMU | ACC | +7.9 | +5.9 | +1.0 | -0.3 | +1.3 | 1613 |
| 37 | Kansas | Big 12 | +7.6 | +4.6 | +3.2 | +0.1 | -0.4 | 1477 |
| 38 | Virginia | ACC | +7.1 | +0.4 | +5.8 | +0.2 | +0.8 | 1572 |
| 39 | Kentucky | SEC | +7.0 | +2.7 | +2.8 | +0.5 | +1.1 | 1598 |
| 40 | Colorado | Big 12 | +7.0 | +3.5 | +4.4 | -0.4 | -0.5 | 1463 |
| 41 | South Carolina | SEC | +6.7 | +3.3 | +2.2 | +0.5 | +0.7 | 1570 |
| 42 | Boise State | Pac-12 | +6.1 | +6.9 | -2.8 | -0.2 | +2.2 | 1693 |
| 43 | Illinois | Big Ten | +5.8 | +5.7 | -1.3 | +0.3 | +1.1 | 1599 |
| 44 | Clemson | ACC | +5.6 | -5.1 | +8.5 | +0.8 | +1.4 | 1626 |
| 45 | Duke | ACC | +5.3 | +3.3 | +1.0 | -0.0 | +1.1 | 1595 |
| 46 | Arizona State | Big 12 | +5.2 | +0.6 | +4.3 | +0.1 | +0.2 | 1528 |
| 47 | TCU | Big 12 | +5.0 | -0.9 | +5.5 | -0.3 | +0.7 | 1567 |
| 48 | Cincinnati | Big 12 | +4.8 | +9.6 | -4.8 | +0.0 | -0.1 | 1499 |
| 49 | James Madison | Sun Belt | +4.3 | +0.4 | +1.2 | +0.8 | +1.8 | 1656 |
| 50 | Mississippi State | SEC | +4.1 | +1.7 | +3.0 | +0.3 | -0.8 | 1439 |
| 51 | Kansas State | Big 12 | +4.1 | +2.9 | +2.2 | +0.3 | -1.4 | 1397 |
| 52 | Vanderbilt | SEC | +3.9 | +1.5 | +1.9 | +0.7 | -0.1 | 1496 |
| 53 | UCF | Big 12 | +3.5 | +1.7 | +2.3 | -0.4 | -0.0 | 1506 |
| 54 | Arkansas | SEC | +2.6 | +1.5 | +1.2 | +0.1 | -0.1 | 1497 |
| 55 | Maryland | Big Ten | +2.5 | +0.9 | +3.0 | +0.0 | -1.4 | 1396 |
| 56 | North Carolina | ACC | +2.5 | +4.0 | -1.2 | -0.2 | -0.1 | 1504 |
| 57 | Florida State | ACC | +2.2 | +3.1 | -0.0 | -0.1 | -0.8 | 1445 |
| 58 | Texas State | Pac-12 | +2.0 | +7.3 | -5.8 | -1.0 | +1.5 | 1632 |
| 59 | New Mexico | Mountain West | +1.8 | -2.8 | +2.2 | +0.2 | +2.2 | 1687 |
| 60 | North Texas | American Athletic | +1.7 | +6.1 | -5.1 | -0.5 | +1.3 | 1614 |
| 61 | NC State | ACC | +1.7 | +4.8 | -2.3 | -0.5 | -0.3 | 1482 |
| 62 | Liberty | Conference USA | +1.6 | +3.5 | -2.1 | -0.3 | +0.4 | 1546 |
| 63 | Oregon State | Pac-12 | +1.0 | +4.7 | -2.9 | -0.6 | -0.3 | 1483 |
| 64 | Georgia Southern | Sun Belt | +0.8 | -0.2 | -0.7 | -0.6 | +2.4 | 1708 |
| 65 | UConn | FBS Independents | +0.7 | +2.1 | -2.7 | +0.0 | +1.3 | 1618 |
| 66 | North Dakota State | Mountain West | +0.4 | -4.1 | +4.5 | +0.5 | -0.5 | 1469 |
| 67 | Memphis | American Athletic | +0.4 | +3.2 | -3.0 | -0.4 | +0.6 | 1561 |
| 68 | Syracuse | ACC | +0.3 | +1.5 | +1.0 | -0.7 | -1.5 | 1386 |
| 69 | UTSA | American Athletic | -0.3 | +0.5 | -1.8 | -0.1 | +1.1 | 1597 |
| 70 | Virginia Tech | ACC | -0.7 | +0.1 | +0.6 | -0.2 | -1.3 | 1401 |
| 71 | Tulsa | American Athletic | -0.8 | -0.5 | -0.1 | -0.4 | +0.2 | 1526 |
| 72 | Louisiana Tech | Sun Belt | -1.1 | -2.1 | +1.2 | -0.5 | +0.3 | 1534 |
| 73 | Air Force | Mountain West | -1.1 | +4.2 | -5.9 | -0.4 | +0.9 | 1584 |
| 74 | Minnesota | Big Ten | -1.1 | -5.3 | +3.9 | +1.1 | -0.8 | 1444 |
| 75 | Toledo | Mid-American | -1.3 | -4.6 | +2.5 | -0.2 | +0.9 | 1582 |
| 76 | Michigan State | Big Ten | -1.7 | -2.8 | +1.0 | +0.8 | -0.7 | 1452 |
| 77 | Pittsburgh | ACC | -1.8 | -5.9 | +5.4 | -0.1 | -1.1 | 1417 |
| 78 | West Virginia | Big 12 | -1.8 | +4.7 | -5.3 | -0.0 | -1.2 | 1412 |
| 79 | Army | American Athletic | -2.3 | +3.8 | -6.8 | +0.0 | +0.7 | 1567 |
| 80 | UNLV | Mountain West | -2.6 | -0.2 | -3.6 | +0.3 | +1.0 | 1591 |
| 81 | Purdue | Big Ten | -2.6 | +2.5 | -4.0 | +0.8 | -1.9 | 1349 |
| 82 | Navy | American Athletic | -2.7 | +3.5 | -5.7 | -0.5 | -0.1 | 1502 |
| 83 | Stanford | ACC | -3.3 | +0.2 | -4.6 | +0.1 | +1.0 | 1589 |
| 84 | South Florida | American Athletic | -3.6 | -1.4 | -2.4 | +0.2 | +0.1 | 1513 |
| 85 | Florida Atlantic | American Athletic | -3.7 | +1.4 | -5.8 | +0.7 | +0.1 | 1517 |
| 86 | Miami (OH) | Mid-American | -3.9 | -3.2 | -2.0 | +0.7 | +0.6 | 1561 |
| 87 | Jacksonville State | Conference USA | -4.1 | -2.1 | -2.3 | +0.3 | +0.0 | 1509 |
| 88 | Fresno State | Pac-12 | -4.3 | -1.5 | -2.6 | -0.1 | -0.0 | 1507 |
| 89 | Georgia Tech | ACC | -4.3 | +0.9 | -4.4 | +0.1 | -0.9 | 1437 |
| 90 | East Carolina | American Athletic | -4.7 | -6.6 | +3.7 | -1.5 | -0.3 | 1488 |
| 91 | Ohio | Mid-American | -6.0 | -2.3 | -3.6 | -0.1 | +0.0 | 1511 |
| 92 | Washington State | Pac-12 | -6.0 | -3.8 | -0.4 | -0.7 | -1.2 | 1408 |
| 93 | Rutgers | Big Ten | -6.2 | +1.0 | -5.4 | +0.2 | -2.0 | 1342 |
| 94 | San Diego State | Pac-12 | -6.5 | -4.2 | -1.3 | +0.2 | -1.2 | 1409 |
| 95 | Louisiana | Sun Belt | -6.8 | -3.1 | -4.8 | +0.4 | +0.7 | 1565 |
| 96 | California | ACC | -6.8 | -2.5 | -2.4 | -0.4 | -1.5 | 1388 |
| 97 | Western Michigan | Mid-American | -7.3 | -3.1 | -4.5 | +0.5 | -0.2 | 1494 |
| 98 | Boston College | ACC | -7.8 | -4.0 | -2.5 | -0.7 | -0.7 | 1453 |
| 99 | Tulane | American Athletic | -8.3 | -3.8 | -3.0 | -0.5 | -1.0 | 1426 |
| 100 | Delaware | Conference USA | -8.9 | -0.7 | -6.5 | +0.0 | -1.7 | 1368 |
| 101 | Utah State | Pac-12 | -9.0 | -8.3 | +1.3 | -1.1 | -0.9 | 1434 |
| 102 | Marshall | Sun Belt | -9.1 | -4.4 | -4.6 | +0.2 | -0.3 | 1483 |
| 103 | App State | Sun Belt | -9.3 | -5.2 | -2.5 | -0.6 | -1.0 | 1423 |
| 104 | UAB | American Athletic | -9.5 | -8.6 | +0.1 | -0.1 | -1.0 | 1425 |
| 105 | Wyoming | Mountain West | -9.7 | -5.7 | -3.6 | +0.3 | -0.6 | 1457 |
| 106 | Kennesaw State | Conference USA | -9.8 | -3.3 | -5.0 | -0.4 | -1.2 | 1412 |
| 107 | South Alabama | Sun Belt | -10.3 | -0.2 | -9.1 | +0.3 | -1.2 | 1409 |
| 108 | Georgia State | Sun Belt | -10.8 | -0.9 | -8.1 | -0.0 | -1.8 | 1358 |
| 109 | Arkansas State | Sun Belt | -11.7 | -3.5 | -6.6 | -0.1 | -1.5 | 1384 |
| 110 | Temple | American Athletic | -11.8 | -0.7 | -7.8 | -0.4 | -2.9 | 1271 |
| 111 | Hawai'i | Mountain West | -12.4 | -5.8 | -4.7 | +0.4 | -2.3 | 1320 |
| 112 | Coastal Carolina | Sun Belt | -12.6 | -6.3 | -4.3 | -0.0 | -2.1 | 1334 |
| 113 | Old Dominion | Sun Belt | -12.7 | -12.1 | +3.1 | -1.5 | -2.3 | 1323 |
| 114 | Nevada | Mountain West | -12.8 | -10.4 | -0.3 | -0.2 | -2.0 | 1348 |
| 115 | Central Michigan | Mid-American | -13.2 | -5.3 | -5.8 | -0.5 | -1.6 | 1379 |
| 116 | Western Kentucky | Conference USA | -13.2 | -5.6 | -5.0 | -0.3 | -2.3 | 1322 |
| 117 | Buffalo | Mid-American | -13.3 | -9.5 | -4.2 | +0.6 | -0.2 | 1496 |
| 118 | Florida International | Conference USA | -13.7 | -7.9 | -2.9 | -0.7 | -2.2 | 1328 |
| 119 | Colorado State | Pac-12 | -13.9 | +5.7 | -15.6 | -0.5 | -3.4 | 1224 |
| 120 | Troy | Sun Belt | -14.9 | -10.3 | -0.8 | -1.0 | -2.7 | 1283 |
| 121 | Rice | American Athletic | -15.3 | -4.3 | -6.9 | -0.9 | -3.3 | 1238 |
| 122 | San José State | Mountain West | -15.3 | -9.3 | -3.1 | -0.1 | -2.8 | 1274 |
| 123 | Middle Tennessee | Conference USA | -15.9 | -4.4 | -9.0 | +0.2 | -2.7 | 1282 |
| 124 | Southern Miss | Sun Belt | -15.9 | -8.3 | -4.9 | -0.7 | -1.9 | 1350 |
| 125 | New Mexico State | Conference USA | -17.6 | -7.4 | -5.1 | -1.2 | -3.9 | 1189 |
| 126 | Missouri State | Conference USA | -17.8 | -5.1 | -9.1 | -0.7 | -2.9 | 1266 |
| 127 | UL Monroe | Sun Belt | -18.3 | -6.3 | -7.2 | -0.6 | -4.2 | 1165 |
| 128 | Massachusetts | Mid-American | -18.5 | -10.2 | -4.8 | -0.3 | -3.3 | 1237 |
| 129 | Eastern Michigan | Mid-American | -18.7 | -8.7 | -7.5 | -0.0 | -2.6 | 1297 |
| 130 | Bowling Green | Mid-American | -19.2 | -12.8 | -3.0 | -0.3 | -3.1 | 1251 |
| 131 | Charlotte | American Athletic | -19.9 | -8.6 | -7.0 | -0.3 | -4.1 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.2 | -5.8 | -9.4 | -0.3 | -4.7 | 1122 |
| 133 | Sam Houston | Conference USA | -21.4 | -13.7 | -2.1 | -0.5 | -5.1 | 1090 |
| 134 | Sacramento State | Mid-American | -21.4 | -11.5 | -5.5 | +0.1 | -4.6 | 1128 |
| 135 | Ball State | Mid-American | -21.6 | -8.5 | -9.2 | -0.0 | -3.8 | 1194 |
| 136 | Kent State | Mid-American | -23.0 | -11.8 | -6.8 | -0.6 | -3.9 | 1186 |
| 137 | Akron | Mid-American | -23.4 | -9.8 | -9.4 | -0.4 | -3.9 | 1189 |
| 138 | UTEP | Mountain West | -23.9 | -10.9 | -7.0 | -0.7 | -5.4 | 1063 |

## Current model fit

- Fitted on 4588 games from seasons 2022–2026.
- Home field on top of the ratings: 3.1 points (1.9 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.3 points.
- Elo weight: 0.19 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 83% for the total.
