# College football score predictions

Updated Sun Dec 27, 2026 01:34 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 21 | Army 55% | Army -120 / Virginia Tech +120 | 24.0 – 22.0 | 10–38 / 10–35 | Virginia Tech -3.8 / Army -2.5 | 55.0 / 44.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 31 | Arizona 68% | Duke +215 / Arizona -215 | 22.4 – 29.5 | 10–36 / 16–44 | Arizona -8.2 / Arizona -7.0 | 53.5 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 84% | East Carolina +505 / South Carolina -505 | 16.4 – 30.8 | 6–28 / 16–46 | South Carolina -13.1 / South Carolina -14.5 | 49.2 / 46.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/29 5:30 PM | Oklahoma State vs Clemson | Oklahoma State 24, Clemson 27 | Clemson 56% | Oklahoma State +125 / Clemson -125 | 24.7 – 26.7 | 13–38 / 13–41 | Oklahoma State -3.4 / Clemson -2.5 | 52.4 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 9:00 PM | Houston vs Oregon | Houston 28, Oregon 31 | Oregon 60% | Houston +150 / Oregon -150 | 28.0 – 31.8 | 14–42 / 17–48 | Oregon -10.7 / Oregon -3.2 | 56.6 / 60.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 11:30 AM | Louisville vs Auburn | Louisville 21, Auburn 28 | Auburn 68% | Louisville +210 / Auburn -210 | 22.0 – 29.1 | 10–35 / 14–44 | Auburn -0.3 / Auburn -7.8 | 54.9 / 50.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 3:00 PM | Penn State vs Kentucky | Penn State 21, Kentucky 24 | Kentucky 56% | Penn State +130 / Kentucky -130 | 21.5 – 24.3 | 9–35 / 10–38 | Penn State -4.8 / Kentucky -3.5 | 48.1 / 45.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 7:30 PM | Miami vs Utah | Miami 31, Utah 28 | Miami 53% | Miami -115 / Utah +115 | 30.2 – 29.2 | 17–45 / 14–44 | Utah -1.8 / Miami -1.2 | 60.0 / 59.2 | no edge | no edge | no edge | neutral site |
| Thu 12/31 12:00 PM | Florida vs Nebraska | Florida 24, Nebraska 21 | Florida 57% | Florida -135 / Nebraska +135 | 24.8 – 22.4 | 12–38 / 10–35 | Florida -1.3 / Florida -2.5 | 49.5 / 46.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 2:00 PM | SMU vs UCLA | SMU 20, UCLA 27 | UCLA 67% | SMU +200 / UCLA -200 | 21.4 – 27.9 | 9–34 / 14–42 | UCLA -6.8 / UCLA -6.5 | 51.0 / 49.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 3:45 PM | USC vs Ole Miss | USC 34, Ole Miss 31 | USC 53% | USC -110 / Ole Miss +110 | 32.5 – 31.4 | 17–48 / 17–46 | Ole Miss -3.2 / USC -1.5 | 62.4 / 64.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 7:30 PM | Baylor vs Missouri | Baylor 21, Missouri 24 | Missouri 60% | Baylor +145 / Missouri -145 | 20.5 – 23.6 | 7–34 / 10–38 | Missouri -4.4 / Missouri -3.0 | 51.5 / 42.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 1/01 12:00 PM | Iowa vs Notre Dame | Iowa 17, Notre Dame 27 | Notre Dame 75% | Iowa +300 / Notre Dame -300 | 16.9 – 26.8 | 6–30 / 13–41 | Notre Dame -8.6 / Notre Dame -10.0 | 44.6 / 43.5 | no edge | no edge | no edge | neutral site |
| Fri 1/01 4:00 PM | BYU vs Georgia | BYU 17, Georgia 34 | Georgia 87% | BYU +695 / Georgia -695 | 16.1 – 33.0 | 6–28 / 17–48 | Georgia -13.0 / Georgia -17.2 | 45.6 / 49.8 | no edge | no edge | no edge | neutral site |
| Fri 1/01 8:00 PM | Texas vs Wake Forest | Texas 27, Wake Forest 24 | Texas 57% | Texas -135 / Wake Forest +135 | 26.3 – 23.5 | 13–41 / 10–38 | Texas -0.7 / Texas -3.0 | 46.5 / 50.5 | no edge | no edge | no edge | neutral site |
| Sat 1/02 12:00 PM | Oklahoma vs Wisconsin | Oklahoma 20, Wisconsin 17 | Oklahoma 60% | Oklahoma -150 / Wisconsin +150 | 20.6 – 17.1 | 8–34 / 6–29 | Oklahoma -8.8 / Oklahoma -3.0 | 38.8 / 37.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 3:30 PM | Memphis vs Louisiana Tech | Memphis 31, Louisiana Tech 24 | Memphis 69% | Memphis -220 / Louisiana Tech +220 | 31.6 – 23.9 | 17–47 / 10–38 | Memphis -1.8 / Memphis -8.2 | 55.4 / 55.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 4:30 PM | Ohio vs North Dakota State | Ohio 17, North Dakota State 24 | North Dakota State 76% | Ohio +310 / North Dakota State -310 | 17.3 – 27.3 | 6–30 / 14–42 | North Dakota State -7.3 / North Dakota State -10.2 | 45.9 / 44.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 7:30 PM | Iowa State vs LSU | Iowa State 24, LSU 31 | LSU 70% | Iowa State +230 / LSU -230 | 22.4 – 30.0 | 10–35 / 16–45 | LSU -14.2 / LSU -7.0 | 51.6 / 52.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 927 | 11.75 | 12.13 | 8.48 | 77.8% | 0.154 | 81.9% |
| Model only (before blending) | 927 | 12.39 | 12.51 | 8.74 | 75.2% | – | – |
| Betting line when predicted | 925 | 11.74 | 12.10 | 8.47 | 77.8% | – | – |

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

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +30.0 | +10.4 | +12.5 | +0.9 | +6.2 | 1993 |
| 2 | Notre Dame | FBS Independents | +27.0 | +10.7 | +11.3 | -0.2 | +5.1 | 1910 |
| 3 | Ohio State | Big Ten | +24.1 | +11.5 | +8.6 | +0.2 | +3.8 | 1806 |
| 4 | Utah | Big 12 | +24.0 | +12.5 | +6.1 | +0.3 | +5.0 | 1900 |
| 5 | LSU | SEC | +23.4 | +8.3 | +12.7 | -0.2 | +2.5 | 1701 |
| 6 | Wake Forest | ACC | +22.8 | +9.5 | +8.6 | +0.4 | +4.2 | 1838 |
| 7 | Texas | SEC | +22.7 | +3.6 | +13.2 | +1.2 | +4.6 | 1869 |
| 8 | Miami | ACC | +22.6 | +14.1 | +3.8 | +0.0 | +4.7 | 1875 |
| 9 | Indiana | Big Ten | +21.9 | +7.0 | +9.8 | +0.4 | +4.8 | 1882 |
| 10 | Alabama | SEC | +20.9 | +8.0 | +8.3 | +1.0 | +3.6 | 1793 |
| 11 | Oregon | Big Ten | +20.9 | +7.1 | +9.6 | +0.6 | +3.6 | 1787 |
| 12 | Texas Tech | Big 12 | +20.6 | +3.1 | +12.0 | +1.7 | +3.8 | 1808 |
| 13 | Tennessee | SEC | +19.9 | +3.4 | +12.0 | +0.7 | +3.8 | 1810 |
| 14 | Oklahoma | SEC | +18.9 | +2.7 | +12.5 | +0.8 | +3.0 | 1740 |
| 15 | Ole Miss | SEC | +17.9 | +10.5 | +3.9 | +0.6 | +2.9 | 1740 |
| 16 | BYU | Big 12 | +17.3 | +6.9 | +5.8 | +0.5 | +4.1 | 1832 |
| 17 | Iowa | Big Ten | +17.1 | +2.6 | +9.1 | +1.1 | +4.3 | 1845 |
| 18 | Louisville | ACC | +16.3 | +8.0 | +5.6 | +0.2 | +2.5 | 1702 |
| 19 | Auburn | SEC | +16.1 | +6.8 | +6.7 | +0.6 | +2.0 | 1665 |
| 20 | USC | Big Ten | +15.3 | +11.0 | +0.7 | +0.0 | +3.6 | 1790 |
| 21 | UCLA | Big Ten | +14.2 | +3.0 | +9.1 | +0.4 | +1.7 | 1638 |
| 22 | Arizona | Big 12 | +13.3 | +6.2 | +3.8 | +0.4 | +2.9 | 1739 |
| 23 | Florida | SEC | +13.0 | +5.3 | +5.4 | +0.7 | +1.6 | 1636 |
| 24 | Missouri | SEC | +12.8 | +4.4 | +6.1 | +0.2 | +2.1 | 1670 |
| 25 | Penn State | Big Ten | +12.5 | +4.6 | +6.1 | -0.0 | +1.8 | 1649 |
| 26 | Nebraska | Big Ten | +12.5 | +4.7 | +6.7 | -0.1 | +1.2 | 1605 |
| 27 | Washington | Big Ten | +12.5 | +3.8 | +5.3 | +0.1 | +3.3 | 1765 |
| 28 | Wisconsin | Big Ten | +10.4 | +1.2 | +7.1 | +0.5 | +1.6 | 1634 |
| 29 | Houston | Big 12 | +10.4 | +9.1 | -0.9 | +0.4 | +1.8 | 1648 |
| 30 | Northwestern | Big Ten | +10.2 | +5.4 | +2.7 | +0.4 | +1.6 | 1633 |
| 31 | Oklahoma State | Big 12 | +9.6 | +9.1 | -0.3 | +0.1 | +0.8 | 1570 |
| 32 | Michigan | Big Ten | +9.6 | +0.7 | +8.2 | -0.3 | +1.0 | 1586 |
| 33 | Iowa State | Big 12 | +8.5 | +5.8 | +1.8 | +0.6 | +0.4 | 1538 |
| 34 | Texas A&M | SEC | +8.1 | -0.7 | +8.0 | +0.5 | +0.2 | 1522 |
| 35 | Baylor | Big 12 | +8.0 | +0.5 | +6.1 | +0.6 | +0.8 | 1569 |
| 36 | SMU | ACC | +7.8 | +5.6 | +0.9 | -0.1 | +1.3 | 1613 |
| 37 | Kansas | Big 12 | +7.5 | +4.9 | +3.0 | -0.0 | -0.4 | 1478 |
| 38 | Kentucky | SEC | +7.1 | +2.6 | +2.8 | +0.6 | +1.1 | 1597 |
| 39 | Virginia | ACC | +7.0 | +0.3 | +5.8 | +0.1 | +0.8 | 1572 |
| 40 | Colorado | Big 12 | +6.8 | +3.5 | +4.2 | -0.3 | -0.6 | 1464 |
| 41 | South Carolina | SEC | +6.7 | +3.2 | +2.2 | +0.5 | +0.8 | 1570 |
| 42 | Boise State | Pac-12 | +5.7 | +6.5 | -2.8 | -0.3 | +2.3 | 1693 |
| 43 | Illinois | Big Ten | +5.7 | +5.7 | -1.4 | +0.3 | +1.2 | 1599 |
| 44 | Clemson | ACC | +5.6 | -5.1 | +8.5 | +0.7 | +1.5 | 1626 |
| 45 | Duke | ACC | +5.6 | +3.0 | +1.2 | -0.0 | +1.4 | 1618 |
| 46 | Arizona State | Big 12 | +5.3 | +0.6 | +4.3 | +0.2 | +0.3 | 1529 |
| 47 | TCU | Big 12 | +4.9 | -1.0 | +5.4 | -0.3 | +0.8 | 1567 |
| 48 | Cincinnati | Big 12 | +4.4 | +9.2 | -4.8 | +0.1 | -0.1 | 1501 |
| 49 | James Madison | Sun Belt | +4.3 | +0.5 | +1.2 | +0.8 | +1.9 | 1657 |
| 50 | Kansas State | Big 12 | +4.3 | +3.1 | +2.3 | +0.4 | -1.4 | 1398 |
| 51 | UCF | Big 12 | +3.7 | +1.8 | +2.3 | -0.3 | -0.0 | 1507 |
| 52 | Mississippi State | SEC | +3.6 | +1.4 | +3.0 | +0.1 | -0.9 | 1438 |
| 53 | Vanderbilt | SEC | +3.4 | +1.4 | +1.4 | +0.7 | -0.2 | 1496 |
| 54 | Arkansas | SEC | +2.5 | +1.3 | +1.2 | +0.1 | -0.2 | 1496 |
| 55 | Maryland | Big Ten | +2.5 | +0.9 | +2.9 | +0.1 | -1.4 | 1396 |
| 56 | North Carolina | ACC | +2.5 | +3.9 | -1.2 | -0.2 | -0.1 | 1504 |
| 57 | New Mexico | Mountain West | +2.2 | -2.6 | +2.2 | +0.3 | +2.3 | 1687 |
| 58 | Florida State | ACC | +2.0 | +3.0 | +0.1 | -0.2 | -0.8 | 1445 |
| 59 | Texas State | Pac-12 | +2.0 | +7.2 | -5.8 | -1.0 | +1.6 | 1632 |
| 60 | North Texas | American Athletic | +1.7 | +6.2 | -5.2 | -0.6 | +1.4 | 1615 |
| 61 | NC State | ACC | +1.7 | +4.9 | -2.4 | -0.5 | -0.3 | 1482 |
| 62 | Liberty | Conference USA | +1.6 | +3.4 | -2.1 | -0.1 | +0.5 | 1545 |
| 63 | Oregon State | Pac-12 | +1.1 | +4.7 | -2.9 | -0.4 | -0.3 | 1483 |
| 64 | Georgia Southern | Sun Belt | +0.9 | -0.3 | -0.8 | -0.5 | +2.5 | 1708 |
| 65 | UConn | FBS Independents | +0.8 | +2.0 | -2.7 | +0.0 | +1.4 | 1618 |
| 66 | Memphis | American Athletic | +0.6 | +3.4 | -2.9 | -0.6 | +0.7 | 1561 |
| 67 | North Dakota State | Mountain West | +0.5 | -4.2 | +4.4 | +0.8 | -0.5 | 1469 |
| 68 | Virginia Tech | ACC | +0.3 | +0.7 | +0.7 | -0.1 | -1.0 | 1429 |
| 69 | Syracuse | ACC | +0.2 | +1.5 | +1.1 | -0.9 | -1.6 | 1386 |
| 70 | UTSA | American Athletic | -0.2 | +0.5 | -1.8 | -0.1 | +1.1 | 1597 |
| 71 | Tulsa | American Athletic | -0.5 | -0.4 | +0.1 | -0.4 | +0.2 | 1526 |
| 72 | Air Force | Mountain West | -0.9 | +4.2 | -5.7 | -0.4 | +1.0 | 1585 |
| 73 | Louisiana Tech | Sun Belt | -1.2 | -2.1 | +1.2 | -0.6 | +0.3 | 1534 |
| 74 | Minnesota | Big Ten | -1.4 | -5.1 | +3.6 | +0.9 | -0.8 | 1443 |
| 75 | Michigan State | Big Ten | -1.6 | -2.8 | +1.1 | +0.8 | -0.7 | 1451 |
| 76 | West Virginia | Big 12 | -1.6 | +4.5 | -4.9 | -0.0 | -1.2 | 1413 |
| 77 | Pittsburgh | ACC | -1.7 | -6.0 | +5.6 | -0.1 | -1.2 | 1417 |
| 78 | Toledo | Mid-American | -1.7 | -4.6 | +2.3 | -0.3 | +0.9 | 1582 |
| 79 | Navy | American Athletic | -2.7 | +3.5 | -5.6 | -0.5 | -0.1 | 1502 |
| 80 | Purdue | Big Ten | -2.9 | +2.6 | -3.9 | +0.4 | -2.0 | 1349 |
| 81 | UNLV | Mountain West | -2.9 | -0.4 | -3.8 | +0.2 | +1.0 | 1591 |
| 82 | Florida Atlantic | American Athletic | -3.0 | +1.8 | -5.7 | +0.8 | +0.1 | 1517 |
| 83 | Stanford | ACC | -3.1 | +0.2 | -4.2 | -0.1 | +1.0 | 1589 |
| 84 | Army | American Athletic | -3.5 | +3.6 | -7.4 | -0.1 | +0.4 | 1539 |
| 85 | South Florida | American Athletic | -3.7 | -1.4 | -2.4 | +0.1 | +0.1 | 1514 |
| 86 | Jacksonville State | Conference USA | -4.1 | -2.3 | -2.0 | +0.2 | -0.0 | 1508 |
| 87 | Miami (OH) | Mid-American | -4.1 | -3.3 | -2.1 | +0.6 | +0.7 | 1561 |
| 88 | Fresno State | Pac-12 | -4.4 | -1.6 | -2.8 | -0.1 | -0.0 | 1508 |
| 89 | East Carolina | American Athletic | -4.7 | -7.0 | +3.8 | -1.3 | -0.3 | 1487 |
| 90 | Georgia Tech | ACC | -4.8 | +0.6 | -4.3 | -0.2 | -0.9 | 1437 |
| 91 | Ohio | Mid-American | -6.0 | -2.1 | -3.9 | -0.1 | +0.0 | 1510 |
| 92 | Washington State | Pac-12 | -6.1 | -3.8 | -0.4 | -0.7 | -1.3 | 1409 |
| 93 | San Diego State | Pac-12 | -6.4 | -4.3 | -1.2 | +0.3 | -1.3 | 1409 |
| 94 | Rutgers | Big Ten | -6.6 | +0.8 | -5.5 | +0.2 | -2.1 | 1341 |
| 95 | California | ACC | -6.7 | -2.4 | -2.3 | -0.4 | -1.5 | 1388 |
| 96 | Louisiana | Sun Belt | -7.0 | -3.2 | -4.9 | +0.4 | +0.7 | 1565 |
| 97 | Western Michigan | Mid-American | -7.1 | -3.1 | -4.4 | +0.6 | -0.2 | 1494 |
| 98 | Boston College | ACC | -7.8 | -4.0 | -2.4 | -0.7 | -0.7 | 1454 |
| 99 | Tulane | American Athletic | -8.2 | -4.0 | -2.9 | -0.3 | -1.0 | 1426 |
| 100 | Delaware | Conference USA | -8.7 | -0.4 | -6.4 | -0.1 | -1.8 | 1368 |
| 101 | Marshall | Sun Belt | -8.8 | -4.1 | -4.5 | +0.1 | -0.3 | 1484 |
| 102 | Utah State | Pac-12 | -8.9 | -8.2 | +1.3 | -1.0 | -0.9 | 1434 |
| 103 | App State | Sun Belt | -9.1 | -5.0 | -2.5 | -0.5 | -1.1 | 1423 |
| 104 | UAB | American Athletic | -9.3 | -8.2 | +0.1 | -0.1 | -1.1 | 1425 |
| 105 | Kennesaw State | Conference USA | -9.5 | -3.0 | -4.8 | -0.4 | -1.2 | 1412 |
| 106 | Wyoming | Mountain West | -10.0 | -5.9 | -3.5 | +0.0 | -0.7 | 1457 |
| 107 | South Alabama | Sun Belt | -10.1 | +0.1 | -9.1 | +0.2 | -1.3 | 1409 |
| 108 | Georgia State | Sun Belt | -11.3 | -1.1 | -8.2 | -0.1 | -1.9 | 1359 |
| 109 | Temple | American Athletic | -11.6 | -0.5 | -7.7 | -0.4 | -3.0 | 1271 |
| 110 | Arkansas State | Sun Belt | -11.8 | -3.8 | -6.4 | -0.1 | -1.6 | 1384 |
| 111 | Hawai'i | Mountain West | -12.4 | -5.8 | -4.4 | +0.2 | -2.4 | 1321 |
| 112 | Nevada | Mountain West | -12.4 | -10.2 | -0.3 | +0.2 | -2.1 | 1348 |
| 113 | Coastal Carolina | Sun Belt | -12.6 | -6.3 | -4.1 | +0.1 | -2.2 | 1335 |
| 114 | Old Dominion | Sun Belt | -12.8 | -12.1 | +3.2 | -1.5 | -2.4 | 1323 |
| 115 | Central Michigan | Mid-American | -13.0 | -5.1 | -5.8 | -0.5 | -1.7 | 1378 |
| 116 | Western Kentucky | Conference USA | -13.1 | -5.5 | -4.9 | -0.4 | -2.4 | 1321 |
| 117 | Buffalo | Mid-American | -13.6 | -9.7 | -4.3 | +0.6 | -0.2 | 1495 |
| 118 | Florida International | Conference USA | -13.9 | -7.8 | -2.9 | -0.9 | -2.3 | 1327 |
| 119 | Colorado State | Pac-12 | -13.9 | +5.5 | -15.4 | -0.5 | -3.6 | 1225 |
| 120 | Troy | Sun Belt | -14.6 | -10.3 | -0.5 | -0.9 | -2.9 | 1283 |
| 121 | Rice | American Athletic | -15.0 | -4.0 | -6.7 | -0.9 | -3.5 | 1238 |
| 122 | San José State | Mountain West | -15.6 | -9.3 | -3.1 | -0.2 | -3.0 | 1274 |
| 123 | Southern Miss | Sun Belt | -16.0 | -8.2 | -5.0 | -0.7 | -2.0 | 1350 |
| 124 | Middle Tennessee | Conference USA | -16.3 | -4.3 | -9.0 | -0.1 | -2.9 | 1281 |
| 125 | New Mexico State | Conference USA | -17.7 | -7.4 | -4.9 | -1.3 | -4.1 | 1188 |
| 126 | Missouri State | Conference USA | -18.0 | -5.1 | -9.0 | -0.8 | -3.1 | 1265 |
| 127 | UL Monroe | Sun Belt | -18.7 | -6.3 | -7.0 | -1.0 | -4.4 | 1165 |
| 128 | Massachusetts | Mid-American | -18.9 | -10.2 | -5.0 | -0.3 | -3.5 | 1237 |
| 129 | Eastern Michigan | Mid-American | -19.1 | -8.5 | -7.7 | -0.1 | -2.7 | 1296 |
| 130 | Bowling Green | Mid-American | -19.1 | -12.6 | -3.0 | -0.3 | -3.3 | 1250 |
| 131 | Northern Illinois | Mountain West | -20.0 | -5.1 | -9.5 | -0.4 | -4.9 | 1122 |
| 132 | Charlotte | American Athletic | -20.2 | -8.3 | -7.2 | -0.4 | -4.3 | 1173 |
| 133 | Sam Houston | Conference USA | -21.4 | -13.4 | -2.0 | -0.6 | -5.3 | 1089 |
| 134 | Sacramento State | Mid-American | -21.5 | -11.5 | -5.3 | +0.2 | -4.9 | 1128 |
| 135 | Ball State | Mid-American | -21.6 | -8.4 | -9.1 | -0.1 | -4.0 | 1194 |
| 136 | Kent State | Mid-American | -22.5 | -11.3 | -6.6 | -0.4 | -4.1 | 1186 |
| 137 | Akron | Mid-American | -23.4 | -9.8 | -9.2 | -0.3 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -24.4 | -11.3 | -6.8 | -0.7 | -5.7 | 1062 |

## Current model fit

- Fitted on 4544 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.9 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 82% for the total.
