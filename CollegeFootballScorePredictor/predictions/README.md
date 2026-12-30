# College football score predictions

Updated Wed Dec 30, 2026 03:24 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Wed 12/30 7:30 PM | Miami vs Utah | Miami 28, Utah 31 | Utah 51% | Miami +105 / Utah -105 | 30.4 – 30.9 | 17–45 / 17–45 | Utah -2.2 / Utah -0.2 | 60.3 / 61.5 | no edge | no edge | no edge | neutral site |
| Thu 12/31 12:00 PM | Florida vs Nebraska | Florida 24, Nebraska 21 | Florida 56% | Florida -130 / Nebraska +130 | 24.8 – 22.7 | 12–38 / 10–36 | Florida -1.0 / Florida -2.2 | 49.0 / 47.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 2:00 PM | SMU vs UCLA | SMU 20, UCLA 27 | UCLA 71% | SMU +250 / UCLA -250 | 20.5 – 28.7 | 7–34 / 14–43 | UCLA -7.0 / UCLA -8.2 | 51.2 / 48.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 3:45 PM | USC vs Ole Miss | USC 31, Ole Miss 34 | Ole Miss 58% | USC +140 / Ole Miss -140 | 31.6 – 35.1 | 17–46 / 20–49 | Ole Miss -3.2 / Ole Miss -3.5 | 62.6 / 67.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 7:30 PM | Baylor vs Missouri | Baylor 21, Missouri 24 | Missouri 58% | Baylor +140 / Missouri -140 | 20.8 – 23.7 | 9–34 / 10–38 | Missouri -4.3 / Missouri -2.8 | 51.4 / 43.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 1/01 12:00 PM | Iowa vs Notre Dame | Iowa 17, Notre Dame 27 | Notre Dame 76% | Iowa +320 / Notre Dame -320 | 16.8 – 26.9 | 6–29 / 13–41 | Notre Dame -8.4 / Notre Dame -10.2 | 44.9 / 43.5 | no edge | no edge | no edge | neutral site |
| Fri 1/01 4:00 PM | BYU vs Georgia | BYU 17, Georgia 34 | Georgia 88% | BYU +730 / Georgia -730 | 16.0 – 33.1 | 6–28 / 17–48 | Georgia -13.0 / Georgia -17.5 | 45.9 / 49.8 | no edge | no edge | no edge | neutral site |
| Fri 1/01 8:00 PM | Texas vs Wake Forest | Texas 24, Wake Forest 21 | Texas 58% | Texas -140 / Wake Forest +140 | 23.8 – 20.5 | 10–37 / 9–34 | Texas -1.1 / Texas -3.5 | 46.5 / 43.8 | no edge | no edge | no edge | neutral site |
| Sat 1/02 12:00 PM | Oklahoma vs Wisconsin | Oklahoma 20, Wisconsin 17 | Oklahoma 57% | Oklahoma -135 / Wisconsin +135 | 20.8 – 17.8 | 7–34 / 7–30 | Oklahoma -7.9 / Oklahoma -2.5 | 39.0 / 38.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 3:30 PM | Memphis vs Louisiana Tech | Memphis 31, Louisiana Tech 24 | Memphis 73% | Memphis -265 / Louisiana Tech +265 | 32.4 – 22.9 | 17–48 / 10–37 | Memphis -1.7 / Memphis -10.2 | 55.4 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 4:30 PM | Ohio vs North Dakota State | Ohio 17, North Dakota State 27 | North Dakota State 75% | Ohio +295 / North Dakota State -295 | 17.4 – 27.1 | 6–30 / 13–42 | North Dakota State -7.0 / North Dakota State -10.0 | 45.8 / 44.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 7:30 PM | Iowa State vs LSU | Iowa State 24, LSU 31 | LSU 70% | Iowa State +230 / LSU -230 | 22.5 – 29.9 | 10–36 / 16–45 | LSU -13.8 / LSU -6.8 | 51.9 / 52.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 932 | 11.76 | 12.13 | 8.48 | 77.8% | 0.154 | 82.0% |
| Model only (before blending) | 932 | 12.39 | 12.49 | 8.73 | 75.3% | – | – |
| Betting line when predicted | 930 | 11.75 | 12.09 | 8.47 | 77.8% | – | – |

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
| Oklahoma State vs Clemson | 24–27 | 44–21 | 37% | no |
| Houston vs Oregon | 24–31 | 16–38 | 66% | yes |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +29.8 | +10.6 | +12.5 | +0.8 | +5.9 | 1995 |
| 2 | Notre Dame | FBS Independents | +27.0 | +10.8 | +11.4 | -0.1 | +4.9 | 1910 |
| 3 | Utah | Big 12 | +24.1 | +12.8 | +6.3 | +0.3 | +4.7 | 1899 |
| 4 | Ohio State | Big Ten | +24.1 | +11.7 | +8.6 | +0.2 | +3.6 | 1807 |
| 5 | LSU | SEC | +23.3 | +8.6 | +12.7 | -0.3 | +2.3 | 1702 |
| 6 | Texas | SEC | +22.6 | +3.8 | +13.5 | +1.0 | +4.4 | 1869 |
| 7 | Wake Forest | ACC | +22.2 | +9.4 | +8.6 | +0.3 | +4.0 | 1838 |
| 8 | Miami | ACC | +22.1 | +14.0 | +3.7 | -0.0 | +4.4 | 1875 |
| 9 | Oregon | Big Ten | +22.0 | +7.4 | +10.3 | +0.6 | +3.7 | 1815 |
| 10 | Indiana | Big Ten | +21.6 | +6.8 | +9.9 | +0.4 | +4.5 | 1882 |
| 11 | Alabama | SEC | +20.6 | +7.7 | +8.4 | +1.1 | +3.4 | 1794 |
| 12 | Texas Tech | Big 12 | +20.3 | +3.3 | +12.0 | +1.5 | +3.6 | 1807 |
| 13 | Tennessee | SEC | +19.6 | +3.4 | +12.1 | +0.5 | +3.7 | 1811 |
| 14 | Oklahoma | SEC | +18.4 | +2.5 | +12.5 | +0.6 | +2.8 | 1741 |
| 15 | Ole Miss | SEC | +18.2 | +10.7 | +4.1 | +0.6 | +2.8 | 1740 |
| 16 | Iowa | Big Ten | +17.2 | +2.8 | +9.1 | +1.3 | +4.1 | 1846 |
| 17 | BYU | Big 12 | +17.1 | +6.9 | +5.8 | +0.5 | +3.9 | 1832 |
| 18 | Auburn | SEC | +16.1 | +6.8 | +6.9 | +0.6 | +1.9 | 1666 |
| 19 | Louisville | ACC | +15.9 | +7.8 | +5.5 | +0.2 | +2.3 | 1702 |
| 20 | USC | Big Ten | +15.6 | +11.3 | +0.9 | +0.0 | +3.4 | 1790 |
| 21 | UCLA | Big Ten | +14.2 | +3.2 | +9.1 | +0.4 | +1.6 | 1638 |
| 22 | Arizona | Big 12 | +14.0 | +6.5 | +3.8 | +0.7 | +3.0 | 1761 |
| 23 | Missouri | SEC | +13.0 | +4.4 | +6.6 | +0.1 | +2.0 | 1670 |
| 24 | Penn State | Big Ten | +12.7 | +4.8 | +6.2 | -0.0 | +1.7 | 1649 |
| 25 | Florida | SEC | +12.5 | +4.7 | +5.6 | +0.6 | +1.5 | 1636 |
| 26 | Washington | Big Ten | +12.3 | +3.9 | +5.3 | -0.1 | +3.1 | 1766 |
| 27 | Nebraska | Big Ten | +12.2 | +4.4 | +6.7 | -0.1 | +1.2 | 1606 |
| 28 | Oklahoma State | Big 12 | +11.3 | +9.0 | +0.7 | +0.1 | +1.4 | 1626 |
| 29 | Wisconsin | Big Ten | +10.5 | +1.3 | +7.1 | +0.5 | +1.5 | 1634 |
| 30 | Northwestern | Big Ten | +9.8 | +5.4 | +2.5 | +0.4 | +1.5 | 1633 |
| 31 | Houston | Big 12 | +9.4 | +8.6 | -0.9 | +0.4 | +1.3 | 1619 |
| 32 | Michigan | Big Ten | +9.4 | +0.8 | +8.3 | -0.6 | +0.9 | 1586 |
| 33 | Iowa State | Big 12 | +8.7 | +6.0 | +1.9 | +0.5 | +0.3 | 1537 |
| 34 | Texas A&M | SEC | +8.2 | -0.5 | +8.1 | +0.4 | +0.2 | 1523 |
| 35 | Baylor | Big 12 | +8.1 | +0.6 | +6.1 | +0.7 | +0.7 | 1568 |
| 36 | SMU | ACC | +7.8 | +5.8 | +1.0 | -0.3 | +1.3 | 1613 |
| 37 | Kansas | Big 12 | +7.7 | +4.8 | +3.2 | +0.1 | -0.4 | 1477 |
| 38 | South Carolina | SEC | +7.5 | +3.9 | +2.3 | +0.3 | +1.0 | 1594 |
| 39 | Colorado | Big 12 | +7.1 | +3.6 | +4.4 | -0.4 | -0.5 | 1463 |
| 40 | Virginia | ACC | +7.0 | +0.3 | +5.8 | +0.1 | +0.8 | 1572 |
| 41 | Kentucky | SEC | +7.0 | +2.7 | +2.8 | +0.4 | +1.1 | 1598 |
| 42 | Boise State | Pac-12 | +6.1 | +6.9 | -2.8 | -0.2 | +2.2 | 1693 |
| 43 | Illinois | Big Ten | +5.8 | +5.7 | -1.3 | +0.3 | +1.1 | 1599 |
| 44 | Arizona State | Big 12 | +5.3 | +0.7 | +4.3 | +0.1 | +0.2 | 1528 |
| 45 | Duke | ACC | +5.2 | +3.3 | +0.9 | -0.0 | +1.0 | 1595 |
| 46 | TCU | Big 12 | +5.0 | -0.9 | +5.4 | -0.3 | +0.7 | 1567 |
| 47 | Cincinnati | Big 12 | +4.8 | +9.6 | -4.7 | +0.1 | -0.1 | 1499 |
| 48 | James Madison | Sun Belt | +4.2 | +0.4 | +1.2 | +0.8 | +1.8 | 1656 |
| 49 | Kansas State | Big 12 | +4.2 | +3.0 | +2.2 | +0.4 | -1.3 | 1397 |
| 50 | Mississippi State | SEC | +4.2 | +1.7 | +3.1 | +0.2 | -0.8 | 1439 |
| 51 | Vanderbilt | SEC | +3.9 | +1.6 | +1.8 | +0.6 | -0.1 | 1496 |
| 52 | Clemson | ACC | +3.8 | -6.3 | +8.7 | +0.6 | +0.7 | 1569 |
| 53 | UCF | Big 12 | +3.7 | +1.8 | +2.2 | -0.3 | -0.0 | 1506 |
| 54 | Arkansas | SEC | +2.7 | +1.5 | +1.3 | +0.0 | -0.1 | 1497 |
| 55 | Maryland | Big Ten | +2.6 | +1.0 | +3.0 | -0.0 | -1.4 | 1396 |
| 56 | North Carolina | ACC | +2.4 | +3.9 | -1.3 | -0.2 | -0.1 | 1504 |
| 57 | Florida State | ACC | +2.2 | +3.2 | -0.1 | -0.1 | -0.8 | 1445 |
| 58 | Texas State | Pac-12 | +2.0 | +7.2 | -5.8 | -1.0 | +1.5 | 1632 |
| 59 | New Mexico | Mountain West | +1.7 | -2.8 | +2.2 | +0.2 | +2.2 | 1687 |
| 60 | North Texas | American Athletic | +1.7 | +6.1 | -5.2 | -0.5 | +1.3 | 1614 |
| 61 | NC State | ACC | +1.7 | +4.8 | -2.3 | -0.5 | -0.3 | 1482 |
| 62 | Liberty | Conference USA | +1.5 | +3.5 | -2.1 | -0.3 | +0.4 | 1546 |
| 63 | Oregon State | Pac-12 | +0.9 | +4.7 | -2.9 | -0.6 | -0.3 | 1483 |
| 64 | UConn | FBS Independents | +0.7 | +2.1 | -2.8 | +0.0 | +1.3 | 1618 |
| 65 | Georgia Southern | Sun Belt | +0.6 | -0.3 | -0.9 | -0.6 | +2.4 | 1708 |
| 66 | North Dakota State | Mountain West | +0.5 | -4.1 | +4.5 | +0.5 | -0.5 | 1469 |
| 67 | Memphis | American Athletic | +0.4 | +3.2 | -3.0 | -0.4 | +0.6 | 1561 |
| 68 | Syracuse | ACC | +0.3 | +1.5 | +1.0 | -0.8 | -1.5 | 1386 |
| 69 | UTSA | American Athletic | -0.3 | +0.5 | -1.8 | -0.0 | +1.1 | 1597 |
| 70 | Virginia Tech | ACC | -0.8 | +0.2 | +0.6 | -0.2 | -1.3 | 1401 |
| 71 | Tulsa | American Athletic | -0.8 | -0.5 | -0.2 | -0.4 | +0.2 | 1526 |
| 72 | Minnesota | Big Ten | -1.1 | -5.2 | +3.9 | +1.0 | -0.8 | 1444 |
| 73 | Air Force | Mountain West | -1.2 | +4.2 | -5.9 | -0.4 | +0.9 | 1584 |
| 74 | Louisiana Tech | Sun Belt | -1.2 | -2.1 | +1.1 | -0.5 | +0.3 | 1534 |
| 75 | Toledo | Mid-American | -1.3 | -4.6 | +2.5 | -0.2 | +0.9 | 1582 |
| 76 | Michigan State | Big Ten | -1.6 | -2.7 | +1.0 | +0.8 | -0.7 | 1452 |
| 77 | West Virginia | Big 12 | -1.7 | +4.7 | -5.3 | -0.0 | -1.2 | 1412 |
| 78 | Pittsburgh | ACC | -1.8 | -5.9 | +5.4 | -0.2 | -1.1 | 1417 |
| 79 | Army | American Athletic | -2.4 | +3.7 | -6.8 | +0.0 | +0.7 | 1567 |
| 80 | Purdue | Big Ten | -2.6 | +2.5 | -3.9 | +0.8 | -1.9 | 1349 |
| 81 | UNLV | Mountain West | -2.6 | -0.2 | -3.6 | +0.3 | +1.0 | 1591 |
| 82 | Navy | American Athletic | -2.7 | +3.5 | -5.7 | -0.4 | -0.1 | 1502 |
| 83 | Stanford | ACC | -3.3 | +0.1 | -4.6 | +0.1 | +1.0 | 1589 |
| 84 | South Florida | American Athletic | -3.6 | -1.4 | -2.5 | +0.2 | +0.1 | 1513 |
| 85 | Florida Atlantic | American Athletic | -3.7 | +1.3 | -5.8 | +0.7 | +0.1 | 1517 |
| 86 | Miami (OH) | Mid-American | -4.0 | -3.2 | -2.0 | +0.7 | +0.6 | 1561 |
| 87 | Jacksonville State | Conference USA | -4.1 | -2.1 | -2.3 | +0.3 | +0.0 | 1509 |
| 88 | Fresno State | Pac-12 | -4.3 | -1.6 | -2.6 | -0.1 | -0.0 | 1507 |
| 89 | Georgia Tech | ACC | -4.4 | +0.9 | -4.4 | +0.1 | -0.9 | 1437 |
| 90 | East Carolina | American Athletic | -5.5 | -6.7 | +3.1 | -1.3 | -0.5 | 1463 |
| 91 | Ohio | Mid-American | -5.9 | -2.3 | -3.6 | -0.1 | +0.0 | 1511 |
| 92 | Washington State | Pac-12 | -6.0 | -3.7 | -0.4 | -0.7 | -1.2 | 1408 |
| 93 | Rutgers | Big Ten | -6.1 | +1.0 | -5.4 | +0.2 | -2.0 | 1342 |
| 94 | San Diego State | Pac-12 | -6.4 | -4.2 | -1.3 | +0.2 | -1.2 | 1409 |
| 95 | California | ACC | -6.8 | -2.5 | -2.5 | -0.4 | -1.5 | 1388 |
| 96 | Louisiana | Sun Belt | -6.9 | -3.1 | -4.8 | +0.4 | +0.7 | 1565 |
| 97 | Western Michigan | Mid-American | -7.3 | -3.1 | -4.4 | +0.5 | -0.2 | 1494 |
| 98 | Boston College | ACC | -7.8 | -4.0 | -2.5 | -0.7 | -0.7 | 1453 |
| 99 | Tulane | American Athletic | -8.3 | -3.8 | -3.0 | -0.4 | -1.0 | 1426 |
| 100 | Delaware | Conference USA | -8.9 | -0.7 | -6.5 | +0.0 | -1.7 | 1368 |
| 101 | Utah State | Pac-12 | -9.0 | -8.2 | +1.3 | -1.1 | -0.9 | 1434 |
| 102 | Marshall | Sun Belt | -9.0 | -4.4 | -4.6 | +0.2 | -0.3 | 1483 |
| 103 | App State | Sun Belt | -9.4 | -5.2 | -2.5 | -0.6 | -1.0 | 1423 |
| 104 | UAB | American Athletic | -9.6 | -8.6 | +0.0 | -0.0 | -1.0 | 1425 |
| 105 | Wyoming | Mountain West | -9.7 | -5.7 | -3.6 | +0.3 | -0.6 | 1457 |
| 106 | Kennesaw State | Conference USA | -9.9 | -3.3 | -5.0 | -0.4 | -1.2 | 1412 |
| 107 | South Alabama | Sun Belt | -10.2 | -0.2 | -9.1 | +0.3 | -1.2 | 1409 |
| 108 | Georgia State | Sun Belt | -10.8 | -0.9 | -8.1 | -0.0 | -1.8 | 1358 |
| 109 | Arkansas State | Sun Belt | -11.7 | -3.5 | -6.6 | -0.1 | -1.5 | 1384 |
| 110 | Temple | American Athletic | -11.8 | -0.7 | -7.9 | -0.4 | -2.9 | 1271 |
| 111 | Hawai'i | Mountain West | -12.4 | -5.7 | -4.7 | +0.4 | -2.3 | 1320 |
| 112 | Coastal Carolina | Sun Belt | -12.6 | -6.2 | -4.3 | -0.0 | -2.1 | 1334 |
| 113 | Old Dominion | Sun Belt | -12.7 | -12.0 | +3.1 | -1.5 | -2.2 | 1323 |
| 114 | Nevada | Mountain West | -12.8 | -10.4 | -0.4 | -0.2 | -1.9 | 1348 |
| 115 | Central Michigan | Mid-American | -13.1 | -5.3 | -5.8 | -0.5 | -1.6 | 1379 |
| 116 | Western Kentucky | Conference USA | -13.2 | -5.6 | -5.0 | -0.3 | -2.3 | 1322 |
| 117 | Buffalo | Mid-American | -13.4 | -9.6 | -4.2 | +0.6 | -0.2 | 1496 |
| 118 | Florida International | Conference USA | -13.7 | -7.9 | -3.0 | -0.7 | -2.2 | 1328 |
| 119 | Colorado State | Pac-12 | -13.8 | +5.6 | -15.5 | -0.5 | -3.4 | 1224 |
| 120 | Troy | Sun Belt | -14.9 | -10.3 | -0.8 | -1.0 | -2.7 | 1283 |
| 121 | San José State | Mountain West | -15.3 | -9.3 | -3.1 | -0.1 | -2.8 | 1274 |
| 122 | Rice | American Athletic | -15.3 | -4.3 | -6.9 | -0.9 | -3.3 | 1238 |
| 123 | Southern Miss | Sun Belt | -15.9 | -8.3 | -4.9 | -0.7 | -1.9 | 1350 |
| 124 | Middle Tennessee | Conference USA | -15.9 | -4.4 | -8.9 | +0.2 | -2.7 | 1282 |
| 125 | New Mexico State | Conference USA | -17.5 | -7.4 | -5.1 | -1.2 | -3.9 | 1189 |
| 126 | Missouri State | Conference USA | -17.7 | -5.0 | -9.1 | -0.7 | -2.9 | 1266 |
| 127 | UL Monroe | Sun Belt | -18.3 | -6.3 | -7.2 | -0.6 | -4.2 | 1165 |
| 128 | Massachusetts | Mid-American | -18.6 | -10.2 | -4.8 | -0.3 | -3.3 | 1237 |
| 129 | Eastern Michigan | Mid-American | -18.7 | -8.6 | -7.5 | -0.0 | -2.6 | 1297 |
| 130 | Bowling Green | Mid-American | -19.2 | -12.8 | -3.0 | -0.3 | -3.1 | 1251 |
| 131 | Charlotte | American Athletic | -19.9 | -8.6 | -7.1 | -0.2 | -4.1 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.1 | -5.8 | -9.4 | -0.3 | -4.7 | 1122 |
| 133 | Sacramento State | Mid-American | -21.3 | -11.4 | -5.5 | +0.1 | -4.6 | 1128 |
| 134 | Sam Houston | Conference USA | -21.3 | -13.7 | -2.1 | -0.5 | -5.1 | 1090 |
| 135 | Ball State | Mid-American | -21.5 | -8.6 | -9.1 | -0.0 | -3.8 | 1194 |
| 136 | Kent State | Mid-American | -23.0 | -11.7 | -6.8 | -0.6 | -3.9 | 1186 |
| 137 | Akron | Mid-American | -23.4 | -9.8 | -9.4 | -0.4 | -3.9 | 1189 |
| 138 | UTEP | Mountain West | -23.8 | -10.9 | -6.9 | -0.6 | -5.4 | 1063 |

## Current model fit

- Fitted on 4591 games from seasons 2022–2026.
- Home field on top of the ratings: 3.1 points (1.9 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.3 points.
- Elo weight: 0.19 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 83% for the total.
