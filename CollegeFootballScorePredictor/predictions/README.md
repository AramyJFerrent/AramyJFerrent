# College football score predictions

Updated Fri Jan 01, 2027 03:59 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fri 1/01 4:00 PM | BYU vs Georgia | BYU 14, Georgia 31 | Georgia 90% | BYU +860 / Georgia -860 | 15.1 – 33.1 | 3–27 / 18–48 | Georgia -12.8 / Georgia -18.5 | 45.8 / 48.8 | no edge | no edge | no edge | neutral site |
| Fri 1/01 8:00 PM | Texas vs Wake Forest | Texas 27, Wake Forest 24 | Texas 60% | Texas -150 / Wake Forest +150 | 26.4 – 23.0 | 13–41 / 10–37 | Texas -1.7 / Texas -3.5 | 46.6 / 50.0 | no edge | no edge | no edge | neutral site |
| Sat 1/02 12:00 PM | Oklahoma vs Wisconsin | Oklahoma 20, Wisconsin 17 | Oklahoma 56% | Oklahoma -130 / Wisconsin +130 | 20.0 – 18.0 | 7–33 / 7–30 | Oklahoma -7.5 / Oklahoma -1.5 | 38.9 / 37.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 3:30 PM | Memphis vs Louisiana Tech | Memphis 31, Louisiana Tech 24 | Memphis 76% | Memphis -325 / Louisiana Tech +325 | 32.6 – 22.2 | 17–48 / 10–35 | Memphis -2.1 / Memphis -11.2 | 55.5 / 54.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 4:30 PM | Ohio vs North Dakota State | Ohio 17, North Dakota State 24 | North Dakota State 75% | Ohio +305 / North Dakota State -305 | 17.4 – 27.1 | 7–30 / 14–41 | North Dakota State -6.9 / North Dakota State -10.0 | 45.7 / 44.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 7:30 PM | Iowa State vs LSU | Iowa State 24, LSU 31 | LSU 69% | Iowa State +225 / LSU -225 | 22.5 – 30.1 | 10–36 / 16–45 | LSU -13.4 / LSU -7.0 | 51.8 / 52.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 939 | 11.76 | 12.13 | 8.47 | 77.7% | 0.154 | 82.2% |
| Model only (before blending) | 939 | 12.38 | 12.47 | 8.71 | 75.3% | – | – |
| Betting line when predicted | 937 | 11.75 | 12.10 | 8.47 | 77.8% | – | – |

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
| Louisville vs Auburn | 17–31 | 17–61 | 81% | no |
| Penn State vs Kentucky | 21–24 | 27–20 | 48% | yes |
| Miami vs Utah | 28–31 | 18–35 | 51% | yes |
| Florida vs Nebraska | 24–21 | 18–22 | 44% | yes |
| SMU vs UCLA | 21–28 | 0–30 | 72% | no |
| USC vs Ole Miss | 31–38 | 24–35 | 66% | yes |
| Baylor vs Missouri | 21–24 | 28–31 | 59% | yes |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +29.9 | +10.7 | +12.7 | +0.7 | +5.7 | 1995 |
| 2 | Notre Dame | FBS Independents | +27.1 | +11.0 | +11.4 | -0.1 | +4.7 | 1910 |
| 3 | Utah | Big 12 | +26.0 | +13.6 | +7.0 | +0.2 | +5.1 | 1939 |
| 4 | Ohio State | Big Ten | +24.4 | +11.8 | +8.7 | +0.3 | +3.5 | 1807 |
| 5 | LSU | SEC | +23.3 | +8.6 | +12.8 | -0.4 | +2.3 | 1702 |
| 6 | Texas | SEC | +22.6 | +3.8 | +13.6 | +1.0 | +4.3 | 1869 |
| 7 | Oregon | Big Ten | +22.0 | +7.4 | +10.4 | +0.6 | +3.6 | 1815 |
| 8 | Wake Forest | ACC | +21.7 | +9.2 | +8.4 | +0.2 | +3.9 | 1838 |
| 9 | Indiana | Big Ten | +21.6 | +6.9 | +9.9 | +0.4 | +4.4 | 1882 |
| 10 | Texas Tech | Big 12 | +20.8 | +3.6 | +12.2 | +1.4 | +3.5 | 1807 |
| 11 | Alabama | SEC | +20.6 | +7.8 | +8.5 | +1.0 | +3.4 | 1794 |
| 12 | Miami | ACC | +20.3 | +13.1 | +3.3 | +0.0 | +3.9 | 1835 |
| 13 | Ole Miss | SEC | +19.9 | +11.3 | +5.0 | +0.4 | +3.3 | 1784 |
| 14 | Tennessee | SEC | +19.6 | +3.4 | +12.3 | +0.3 | +3.6 | 1811 |
| 15 | Oklahoma | SEC | +18.3 | +2.5 | +12.6 | +0.5 | +2.7 | 1741 |
| 16 | Auburn | SEC | +18.1 | +7.7 | +7.2 | +0.7 | +2.6 | 1730 |
| 17 | Iowa | Big Ten | +17.3 | +2.8 | +9.3 | +1.3 | +4.0 | 1846 |
| 18 | BYU | Big 12 | +17.3 | +7.0 | +6.0 | +0.5 | +3.8 | 1832 |
| 19 | UCLA | Big Ten | +16.1 | +3.4 | +10.2 | +0.4 | +2.1 | 1685 |
| 20 | Penn State | Big Ten | +14.6 | +5.0 | +7.4 | +0.2 | +2.0 | 1675 |
| 21 | Arizona | Big 12 | +14.1 | +6.6 | +3.9 | +0.7 | +3.0 | 1761 |
| 22 | USC | Big Ten | +14.0 | +10.6 | +0.6 | +0.1 | +2.8 | 1747 |
| 23 | Louisville | ACC | +13.7 | +7.5 | +4.6 | +0.1 | +1.5 | 1638 |
| 24 | Missouri | SEC | +12.9 | +5.3 | +5.6 | -0.1 | +2.1 | 1684 |
| 25 | Nebraska | Big Ten | +12.5 | +4.3 | +6.8 | +0.0 | +1.5 | 1632 |
| 26 | Florida | SEC | +12.4 | +4.9 | +5.9 | +0.4 | +1.2 | 1609 |
| 27 | Washington | Big Ten | +12.2 | +3.9 | +5.3 | -0.0 | +3.0 | 1766 |
| 28 | Oklahoma State | Big 12 | +11.3 | +9.1 | +0.7 | +0.1 | +1.4 | 1626 |
| 29 | Wisconsin | Big Ten | +10.8 | +1.4 | +7.3 | +0.6 | +1.5 | 1634 |
| 30 | Northwestern | Big Ten | +9.9 | +5.5 | +2.6 | +0.3 | +1.5 | 1633 |
| 31 | Houston | Big 12 | +9.9 | +8.9 | -0.8 | +0.4 | +1.3 | 1619 |
| 32 | Michigan | Big Ten | +9.7 | +0.9 | +8.4 | -0.5 | +0.9 | 1586 |
| 33 | Iowa State | Big 12 | +9.1 | +6.2 | +2.2 | +0.5 | +0.3 | 1537 |
| 34 | Baylor | Big 12 | +8.5 | +1.6 | +5.7 | +0.7 | +0.5 | 1553 |
| 35 | Texas A&M | SEC | +8.2 | -0.5 | +8.0 | +0.6 | +0.2 | 1523 |
| 36 | South Carolina | SEC | +7.9 | +4.2 | +2.5 | +0.2 | +1.0 | 1594 |
| 37 | Kansas | Big 12 | +7.7 | +4.6 | +3.4 | +0.1 | -0.4 | 1477 |
| 38 | Colorado | Big 12 | +7.2 | +3.6 | +4.5 | -0.4 | -0.5 | 1463 |
| 39 | Virginia | ACC | +6.8 | +0.2 | +5.7 | +0.1 | +0.8 | 1572 |
| 40 | Illinois | Big Ten | +6.1 | +5.9 | -1.3 | +0.4 | +1.1 | 1599 |
| 41 | Boise State | Pac-12 | +6.0 | +6.8 | -2.9 | -0.1 | +2.2 | 1693 |
| 42 | SMU | ACC | +5.5 | +4.4 | +0.7 | -0.3 | +0.7 | 1566 |
| 43 | Kentucky | SEC | +5.3 | +1.3 | +2.8 | +0.5 | +0.7 | 1572 |
| 44 | TCU | Big 12 | +5.2 | -0.8 | +5.6 | -0.3 | +0.7 | 1567 |
| 45 | Arizona State | Big 12 | +5.1 | +0.5 | +4.3 | +0.1 | +0.2 | 1528 |
| 46 | Duke | ACC | +5.0 | +3.3 | +0.8 | -0.1 | +1.0 | 1595 |
| 47 | Cincinnati | Big 12 | +4.9 | +9.7 | -4.7 | +0.0 | -0.1 | 1499 |
| 48 | James Madison | Sun Belt | +4.4 | +0.8 | +1.1 | +0.8 | +1.7 | 1656 |
| 49 | Kansas State | Big 12 | +4.2 | +3.1 | +2.1 | +0.4 | -1.3 | 1397 |
| 50 | Vanderbilt | SEC | +4.0 | +1.6 | +2.0 | +0.6 | -0.1 | 1496 |
| 51 | UCF | Big 12 | +4.0 | +1.9 | +2.5 | -0.3 | -0.0 | 1506 |
| 52 | Mississippi State | SEC | +3.8 | +1.4 | +3.0 | +0.2 | -0.8 | 1439 |
| 53 | Clemson | ACC | +3.8 | -6.3 | +8.7 | +0.6 | +0.7 | 1569 |
| 54 | Arkansas | SEC | +2.8 | +1.5 | +1.4 | +0.0 | -0.1 | 1497 |
| 55 | Maryland | Big Ten | +2.8 | +1.0 | +3.1 | +0.0 | -1.3 | 1396 |
| 56 | New Mexico | Mountain West | +2.4 | -2.4 | +2.4 | +0.2 | +2.1 | 1687 |
| 57 | Texas State | Pac-12 | +2.1 | +7.2 | -5.7 | -0.9 | +1.5 | 1632 |
| 58 | North Carolina | ACC | +2.1 | +3.8 | -1.4 | -0.2 | -0.1 | 1504 |
| 59 | Florida State | ACC | +1.9 | +3.0 | -0.3 | -0.1 | -0.7 | 1445 |
| 60 | Liberty | Conference USA | +1.6 | +3.4 | -2.0 | -0.3 | +0.4 | 1546 |
| 61 | North Texas | American Athletic | +1.4 | +6.0 | -5.3 | -0.5 | +1.3 | 1614 |
| 62 | NC State | ACC | +1.4 | +4.6 | -2.4 | -0.5 | -0.3 | 1482 |
| 63 | Oregon State | Pac-12 | +1.1 | +4.7 | -2.6 | -0.7 | -0.3 | 1483 |
| 64 | UConn | FBS Independents | +0.7 | +2.1 | -2.8 | +0.0 | +1.3 | 1618 |
| 65 | Georgia Southern | Sun Belt | +0.5 | -0.2 | -1.0 | -0.7 | +2.4 | 1708 |
| 66 | North Dakota State | Mountain West | +0.5 | -4.1 | +4.6 | +0.5 | -0.5 | 1469 |
| 67 | Memphis | American Athletic | +0.4 | +3.2 | -3.1 | -0.4 | +0.6 | 1561 |
| 68 | Syracuse | ACC | -0.2 | +1.4 | +0.6 | -0.8 | -1.4 | 1386 |
| 69 | UTSA | American Athletic | -0.4 | +0.5 | -1.9 | -0.0 | +1.0 | 1597 |
| 70 | Virginia Tech | ACC | -0.6 | +0.6 | +0.4 | -0.3 | -1.3 | 1401 |
| 71 | Tulsa | American Athletic | -0.8 | -0.4 | -0.2 | -0.4 | +0.2 | 1526 |
| 72 | Minnesota | Big Ten | -0.8 | -5.1 | +4.0 | +1.1 | -0.8 | 1444 |
| 73 | Michigan State | Big Ten | -1.2 | -2.4 | +1.1 | +0.7 | -0.7 | 1452 |
| 74 | Air Force | Mountain West | -1.3 | +4.1 | -5.9 | -0.4 | +0.9 | 1584 |
| 75 | Toledo | Mid-American | -1.6 | -4.8 | +2.6 | -0.2 | +0.9 | 1582 |
| 76 | West Virginia | Big 12 | -1.6 | +4.8 | -5.3 | +0.0 | -1.1 | 1412 |
| 77 | Louisiana Tech | Sun Belt | -1.6 | -2.3 | +1.0 | -0.5 | +0.3 | 1534 |
| 78 | Pittsburgh | ACC | -2.3 | -6.3 | +5.2 | -0.1 | -1.1 | 1417 |
| 79 | Purdue | Big Ten | -2.4 | +2.5 | -3.9 | +0.9 | -1.9 | 1349 |
| 80 | Army | American Athletic | -2.6 | +3.7 | -6.9 | -0.0 | +0.7 | 1567 |
| 81 | UNLV | Mountain West | -2.7 | +0.0 | -3.9 | +0.2 | +1.0 | 1591 |
| 82 | Navy | American Athletic | -2.9 | +3.5 | -5.9 | -0.4 | -0.1 | 1502 |
| 83 | Stanford | ACC | -3.2 | +0.4 | -4.6 | +0.0 | +1.0 | 1589 |
| 84 | Florida Atlantic | American Athletic | -3.6 | +1.5 | -5.9 | +0.7 | +0.1 | 1517 |
| 85 | South Florida | American Athletic | -3.7 | -1.5 | -2.5 | +0.3 | +0.1 | 1513 |
| 86 | Miami (OH) | Mid-American | -4.1 | -3.4 | -2.0 | +0.7 | +0.6 | 1561 |
| 87 | Fresno State | Pac-12 | -4.3 | -1.6 | -2.7 | -0.0 | -0.0 | 1507 |
| 88 | Jacksonville State | Conference USA | -4.3 | -2.1 | -2.4 | +0.2 | +0.0 | 1509 |
| 89 | Georgia Tech | ACC | -4.6 | +0.8 | -4.6 | +0.0 | -0.8 | 1437 |
| 90 | East Carolina | American Athletic | -5.6 | -6.9 | +3.1 | -1.3 | -0.5 | 1463 |
| 91 | Louisiana | Sun Belt | -5.9 | -2.5 | -4.4 | +0.4 | +0.7 | 1565 |
| 92 | Ohio | Mid-American | -5.9 | -2.3 | -3.7 | +0.0 | +0.0 | 1511 |
| 93 | Washington State | Pac-12 | -6.0 | -3.8 | -0.4 | -0.6 | -1.2 | 1408 |
| 94 | Rutgers | Big Ten | -6.1 | +1.1 | -5.5 | +0.3 | -2.0 | 1342 |
| 95 | San Diego State | Pac-12 | -6.7 | -4.2 | -1.5 | +0.2 | -1.2 | 1409 |
| 96 | California | ACC | -7.1 | -2.6 | -2.7 | -0.4 | -1.4 | 1388 |
| 97 | Western Michigan | Mid-American | -7.3 | -3.1 | -4.5 | +0.5 | -0.2 | 1494 |
| 98 | Boston College | ACC | -8.1 | -4.2 | -2.7 | -0.7 | -0.7 | 1453 |
| 99 | Tulane | American Athletic | -8.4 | -3.9 | -3.1 | -0.5 | -1.0 | 1426 |
| 100 | Utah State | Pac-12 | -8.6 | -8.1 | +1.3 | -1.0 | -0.9 | 1434 |
| 101 | Marshall | Sun Belt | -9.0 | -4.3 | -4.6 | +0.2 | -0.3 | 1483 |
| 102 | Delaware | Conference USA | -9.1 | -0.8 | -6.6 | -0.1 | -1.7 | 1368 |
| 103 | App State | Sun Belt | -9.2 | -5.1 | -2.5 | -0.5 | -1.0 | 1423 |
| 104 | Wyoming | Mountain West | -9.8 | -5.8 | -3.6 | +0.2 | -0.6 | 1457 |
| 105 | Kennesaw State | Conference USA | -9.9 | -3.4 | -5.1 | -0.3 | -1.1 | 1412 |
| 106 | UAB | American Athletic | -10.2 | -8.9 | -0.3 | +0.0 | -1.0 | 1425 |
| 107 | South Alabama | Sun Belt | -10.4 | -0.2 | -9.2 | +0.2 | -1.2 | 1409 |
| 108 | Georgia State | Sun Belt | -10.8 | -0.8 | -8.1 | -0.0 | -1.8 | 1358 |
| 109 | Arkansas State | Sun Belt | -11.6 | -3.5 | -6.6 | -0.0 | -1.5 | 1384 |
| 110 | Temple | American Athletic | -11.9 | -0.7 | -7.9 | -0.4 | -2.8 | 1271 |
| 111 | Old Dominion | Sun Belt | -12.4 | -12.1 | +3.3 | -1.4 | -2.2 | 1323 |
| 112 | Hawai'i | Mountain West | -12.4 | -5.8 | -4.7 | +0.4 | -2.2 | 1320 |
| 113 | Coastal Carolina | Sun Belt | -12.5 | -6.2 | -4.3 | +0.0 | -2.1 | 1334 |
| 114 | Nevada | Mountain West | -12.9 | -10.3 | -0.5 | -0.2 | -1.9 | 1348 |
| 115 | Buffalo | Mid-American | -13.2 | -9.6 | -4.0 | +0.6 | -0.2 | 1496 |
| 116 | Central Michigan | Mid-American | -13.2 | -5.3 | -5.9 | -0.5 | -1.5 | 1379 |
| 117 | Western Kentucky | Conference USA | -13.6 | -5.9 | -5.2 | -0.3 | -2.2 | 1322 |
| 118 | Florida International | Conference USA | -13.9 | -7.9 | -3.0 | -0.8 | -2.1 | 1328 |
| 119 | Colorado State | Pac-12 | -14.2 | +5.1 | -15.7 | -0.2 | -3.4 | 1224 |
| 120 | Troy | Sun Belt | -14.9 | -10.5 | -0.8 | -1.0 | -2.7 | 1283 |
| 121 | Rice | American Athletic | -15.3 | -4.4 | -6.9 | -0.8 | -3.2 | 1238 |
| 122 | San José State | Mountain West | -15.4 | -9.3 | -3.1 | -0.1 | -2.8 | 1274 |
| 123 | Southern Miss | Sun Belt | -16.0 | -8.2 | -5.1 | -0.8 | -1.9 | 1350 |
| 124 | Middle Tennessee | Conference USA | -16.2 | -4.3 | -9.2 | +0.0 | -2.7 | 1282 |
| 125 | New Mexico State | Conference USA | -17.7 | -7.8 | -5.0 | -1.1 | -3.8 | 1189 |
| 126 | Missouri State | Conference USA | -18.0 | -5.2 | -9.3 | -0.7 | -2.9 | 1266 |
| 127 | UL Monroe | Sun Belt | -18.2 | -6.4 | -7.2 | -0.6 | -4.1 | 1165 |
| 128 | Eastern Michigan | Mid-American | -18.7 | -8.6 | -7.5 | -0.0 | -2.5 | 1297 |
| 129 | Massachusetts | Mid-American | -18.7 | -10.3 | -4.9 | -0.3 | -3.2 | 1237 |
| 130 | Bowling Green | Mid-American | -19.1 | -12.8 | -3.1 | -0.2 | -3.0 | 1251 |
| 131 | Charlotte | American Athletic | -19.9 | -8.6 | -7.1 | -0.2 | -4.0 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.0 | -5.6 | -9.5 | -0.3 | -4.6 | 1122 |
| 133 | Sacramento State | Mid-American | -21.3 | -11.4 | -5.5 | +0.1 | -4.5 | 1128 |
| 134 | Sam Houston | Conference USA | -21.4 | -14.0 | -2.1 | -0.4 | -4.9 | 1090 |
| 135 | Ball State | Mid-American | -21.7 | -8.7 | -9.2 | -0.1 | -3.7 | 1194 |
| 136 | Kent State | Mid-American | -23.0 | -11.7 | -6.9 | -0.6 | -3.8 | 1186 |
| 137 | Akron | Mid-American | -23.1 | -9.7 | -9.2 | -0.4 | -3.8 | 1189 |
| 138 | UTEP | Mountain West | -24.5 | -11.4 | -7.2 | -0.6 | -5.3 | 1063 |

## Current model fit

- Fitted on 4598 games from seasons 2022–2026.
- Home field on top of the ratings: 3.1 points (1.9 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.3 points.
- Elo weight: 0.19 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 82% for the total.
