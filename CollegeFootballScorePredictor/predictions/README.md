# College football score predictions

Updated Thu Dec 24, 2026 02:38 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 7:00 PM | San Diego State vs UNLV | San Diego State 24, UNLV 27 | UNLV 63% | San Diego State +170 / UNLV -170 | 23.0 – 27.8 | 10–37 / 14–42 | UNLV -0.5 / UNLV -5.2 | 51.2 / 50.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 12:00 PM | Virginia vs Northwestern | Virginia 21, Northwestern 24 | Northwestern 56% | Virginia +130 / Northwestern -130 | 20.7 – 23.2 | 8–34 / 10–37 | Northwestern -1.8 / Northwestern -2.5 | 50.3 / 42.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 2:00 PM | James Madison vs Pittsburgh | James Madison 27, Pittsburgh 24 | James Madison 64% | James Madison -180 / Pittsburgh +180 | 28.0 – 22.9 | 14–42 / 10–37 | James Madison -4.0 / James Madison -5.2 | 49.1 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 3:30 PM | Illinois vs North Carolina | Illinois 24, North Carolina 27 | North Carolina 66% | Illinois +195 / North Carolina -195 | 21.3 – 27.5 | 9–35 / 14–42 | North Carolina -0.2 / North Carolina -6.8 | 56.1 / 47.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 5:30 PM | Marshall vs Central Michigan | Marshall 24, Central Michigan 21 | Marshall 59% | Marshall -145 / Central Michigan +145 | 25.0 – 21.7 | 12–38 / 10–35 | Marshall -0.8 / Marshall -3.5 | 50.9 / 45.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 7:30 PM | Minnesota vs UCF | Minnesota 21, UCF 24 | UCF 60% | Minnesota +150 / UCF -150 | 19.5 – 22.8 | 7–31 / 10–37 | UCF -1.4 / UCF -3.5 | 46.0 / 41.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 27 | Virginia Tech 56% | Army +125 / Virginia Tech -125 | 23.9 – 25.9 | 10–38 / 13–40 | Virginia Tech -4.0 / Virginia Tech -1.8 | 55.0 / 48.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 31 | Arizona 66% | Duke +190 / Arizona -190 | 22.9 – 28.8 | 10–37 / 14–43 | Arizona -7.8 / Arizona -5.8 | 53.5 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 85% | East Carolina +545 / South Carolina -545 | 16.4 – 30.8 | 6–28 / 17–46 | South Carolina -13.2 / South Carolina -14.5 | 49.2 / 46.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/29 5:30 PM | Oklahoma State vs Clemson | Oklahoma State 24, Clemson 27 | Clemson 55% | Oklahoma State +125 / Clemson -125 | 24.8 – 26.8 | 12–38 / 14–41 | Oklahoma State -3.1 / Clemson -2.5 | 52.4 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 9:00 PM | Houston vs Oregon | Houston 28, Oregon 31 | Oregon 60% | Houston +150 / Oregon -150 | 26.8 – 30.5 | 13–41 / 17–45 | Oregon -10.6 / Oregon -3.0 | 56.6 / 57.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 11:30 AM | Louisville vs Auburn | Louisville 24, Auburn 31 | Auburn 68% | Louisville +210 / Auburn -210 | 22.1 – 29.0 | 10–35 / 14–44 | PK / Auburn -7.5 | 54.9 / 50.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 3:00 PM | Penn State vs Kentucky | Penn State 21, Kentucky 24 | Kentucky 57% | Penn State +135 / Kentucky -135 | 21.7 – 24.0 | 10–35 / 10–38 | Penn State -4.8 / Kentucky -3.0 | 48.1 / 45.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 7:30 PM | Miami vs Utah | Miami 31, Utah 28 | Miami 52% | Miami -105 / Utah +105 | 30.0 – 29.2 | 16–45 / 16–44 | Utah -1.5 / Miami -1.0 | 60.1 / 59.0 | no edge | no line yet (fair: Miami -105) | no edge | neutral site |
| Thu 12/31 12:00 PM | Florida vs Nebraska | Florida 24, Nebraska 21 | Florida 57% | Florida -135 / Nebraska +135 | 25.0 – 22.2 | 13–38 / 10–35 | Florida -1.4 / Florida -3.0 | 49.6 / 46.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 2:00 PM | SMU vs UCLA | SMU 24, UCLA 27 | UCLA 63% | SMU +165 / UCLA -165 | 22.4 – 27.1 | 10–36 / 14–42 | UCLA -6.6 / UCLA -4.5 | 51.1 / 49.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 3:45 PM | USC vs Ole Miss | USC 34, Ole Miss 31 | USC 52% | USC -110 / Ole Miss +110 | 31.6 – 30.7 | 17–46 / 17–45 | Ole Miss -3.3 / USC -1.2 | 62.4 / 62.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 7:30 PM | Baylor vs Missouri | Baylor 21, Missouri 24 | Missouri 58% | Baylor +140 / Missouri -140 | 20.7 – 23.8 | 8–34 / 10–38 | Missouri -4.4 / Missouri -3.0 | 51.5 / 43.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 1/01 12:00 PM | Iowa vs Notre Dame | Iowa 17, Notre Dame 24 | Notre Dame 76% | Iowa +325 / Notre Dame -325 | 16.9 – 26.8 | 6–29 / 13–41 | Notre Dame -8.9 / Notre Dame -10.0 | 44.7 / 43.5 | no edge | no edge | no edge | neutral site |
| Fri 1/01 4:00 PM | BYU vs Georgia | BYU 17, Georgia 34 | Georgia 88% | BYU +705 / Georgia -705 | 16.1 – 33.0 | 6–28 / 17–48 | Georgia -13.1 / Georgia -17.2 | 45.7 / 49.8 | no edge | no edge | no edge | neutral site |
| Fri 1/01 8:00 PM | Texas vs Wake Forest | Texas 27, Wake Forest 24 | Texas 57% | Texas -135 / Wake Forest +135 | 26.5 – 23.7 | 13–41 / 10–38 | Texas -0.5 / Texas -3.0 | 46.5 / 51.0 | no edge | no edge | no edge | neutral site |
| Sat 1/02 12:00 PM | Oklahoma vs Wisconsin | Oklahoma 20, Wisconsin 17 | Oklahoma 60% | Oklahoma -145 / Wisconsin +145 | 20.6 – 17.1 | 7–34 / 6–30 | Oklahoma -8.8 / Oklahoma -3.0 | 38.8 / 37.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 3:30 PM | Memphis vs Louisiana Tech | Memphis 31, Louisiana Tech 24 | Memphis 69% | Memphis -225 / Louisiana Tech +225 | 31.6 – 23.9 | 17–47 / 10–38 | Memphis -2.0 / Memphis -8.2 | 55.5 / 55.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 4:30 PM | Ohio vs North Dakota State | Ohio 17, North Dakota State 24 | North Dakota State 76% | Ohio +320 / North Dakota State -320 | 17.3 – 27.3 | 7–30 / 13–42 | North Dakota State -7.1 / North Dakota State -10.2 | 46.0 / 44.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 7:30 PM | Iowa State vs LSU | Iowa State 24, LSU 31 | LSU 70% | Iowa State +235 / LSU -235 | 22.3 – 30.0 | 10–35 / 16–45 | LSU -14.1 / LSU -7.0 | 51.6 / 52.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 920 | 11.74 | 12.14 | 8.48 | 77.7% | 0.153 | 82.1% |
| Model only (before blending) | 920 | 12.37 | 12.51 | 8.74 | 75.2% | – | – |
| Betting line when predicted | 918 | 11.73 | 12.10 | 8.47 | 77.8% | – | – |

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

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +30.0 | +10.4 | +12.6 | +0.9 | +6.1 | 1993 |
| 2 | Notre Dame | FBS Independents | +27.1 | +10.8 | +11.4 | -0.2 | +5.1 | 1910 |
| 3 | Utah | Big 12 | +24.0 | +12.5 | +6.1 | +0.4 | +5.0 | 1900 |
| 4 | Ohio State | Big Ten | +23.9 | +11.5 | +8.5 | +0.1 | +3.8 | 1806 |
| 5 | LSU | SEC | +23.4 | +8.3 | +12.8 | -0.2 | +2.4 | 1701 |
| 6 | Wake Forest | ACC | +22.9 | +9.6 | +8.7 | +0.4 | +4.2 | 1838 |
| 7 | Miami | ACC | +22.8 | +14.2 | +3.8 | +0.1 | +4.6 | 1875 |
| 8 | Texas | SEC | +22.7 | +3.7 | +13.3 | +1.2 | +4.6 | 1869 |
| 9 | Indiana | Big Ten | +21.9 | +7.0 | +9.8 | +0.3 | +4.7 | 1882 |
| 10 | Alabama | SEC | +21.0 | +8.0 | +8.3 | +1.0 | +3.6 | 1793 |
| 11 | Oregon | Big Ten | +20.8 | +7.1 | +9.6 | +0.5 | +3.5 | 1787 |
| 12 | Texas Tech | Big 12 | +20.6 | +3.1 | +12.0 | +1.8 | +3.8 | 1808 |
| 13 | Tennessee | SEC | +19.9 | +3.4 | +12.0 | +0.7 | +3.8 | 1810 |
| 14 | Oklahoma | SEC | +18.9 | +2.7 | +12.5 | +0.8 | +2.9 | 1740 |
| 15 | Ole Miss | SEC | +17.9 | +10.5 | +3.9 | +0.6 | +2.9 | 1740 |
| 16 | BYU | Big 12 | +17.3 | +6.9 | +5.8 | +0.5 | +4.1 | 1832 |
| 17 | Iowa | Big Ten | +17.0 | +2.6 | +9.1 | +1.1 | +4.3 | 1845 |
| 18 | Louisville | ACC | +16.5 | +8.1 | +5.7 | +0.3 | +2.4 | 1702 |
| 19 | Auburn | SEC | +16.1 | +6.8 | +6.8 | +0.6 | +2.0 | 1665 |
| 20 | USC | Big Ten | +15.2 | +11.0 | +0.7 | -0.0 | +3.6 | 1790 |
| 21 | UCLA | Big Ten | +14.2 | +3.1 | +9.1 | +0.4 | +1.6 | 1638 |
| 22 | Arizona | Big 12 | +13.3 | +6.2 | +3.8 | +0.4 | +2.9 | 1739 |
| 23 | Florida | SEC | +13.0 | +5.3 | +5.4 | +0.7 | +1.6 | 1636 |
| 24 | Missouri | SEC | +12.8 | +4.4 | +6.2 | +0.1 | +2.0 | 1670 |
| 25 | Penn State | Big Ten | +12.5 | +4.6 | +6.2 | -0.1 | +1.8 | 1649 |
| 26 | Washington | Big Ten | +12.4 | +3.8 | +5.3 | +0.1 | +3.3 | 1765 |
| 27 | Nebraska | Big Ten | +12.4 | +4.6 | +6.7 | -0.1 | +1.2 | 1605 |
| 28 | Wisconsin | Big Ten | +10.4 | +1.2 | +7.1 | +0.5 | +1.6 | 1634 |
| 29 | Houston | Big 12 | +10.3 | +9.0 | -0.9 | +0.4 | +1.8 | 1648 |
| 30 | Michigan | Big Ten | +9.6 | +0.7 | +8.3 | -0.4 | +1.0 | 1586 |
| 31 | Oklahoma State | Big 12 | +9.6 | +9.0 | -0.3 | +0.1 | +0.8 | 1570 |
| 32 | Northwestern | Big Ten | +9.6 | +5.8 | +2.4 | +0.3 | +1.2 | 1604 |
| 33 | Iowa State | Big 12 | +8.5 | +5.7 | +1.8 | +0.6 | +0.4 | 1538 |
| 34 | Texas A&M | SEC | +8.1 | -0.7 | +8.1 | +0.5 | +0.2 | 1522 |
| 35 | SMU | ACC | +8.0 | +5.7 | +1.0 | +0.0 | +1.3 | 1613 |
| 36 | Baylor | Big 12 | +7.9 | +0.4 | +6.1 | +0.6 | +0.8 | 1569 |
| 37 | Virginia | ACC | +7.8 | +0.8 | +5.6 | +0.2 | +1.2 | 1601 |
| 38 | Kansas | Big 12 | +7.4 | +4.8 | +3.0 | +0.0 | -0.4 | 1478 |
| 39 | Kentucky | SEC | +7.1 | +2.6 | +2.8 | +0.6 | +1.1 | 1597 |
| 40 | Colorado | Big 12 | +6.8 | +3.4 | +4.2 | -0.3 | -0.6 | 1464 |
| 41 | South Carolina | SEC | +6.7 | +3.2 | +2.2 | +0.5 | +0.8 | 1570 |
| 42 | Boise State | Pac-12 | +5.9 | +6.6 | -2.8 | -0.3 | +2.3 | 1693 |
| 43 | Clemson | ACC | +5.9 | -5.0 | +8.6 | +0.8 | +1.5 | 1626 |
| 44 | Duke | ACC | +5.8 | +3.1 | +1.2 | +0.1 | +1.4 | 1618 |
| 45 | Arizona State | Big 12 | +5.2 | +0.5 | +4.3 | +0.2 | +0.3 | 1529 |
| 46 | TCU | Big 12 | +4.9 | -1.0 | +5.5 | -0.3 | +0.7 | 1567 |
| 47 | Cincinnati | Big 12 | +4.4 | +9.2 | -4.9 | +0.1 | -0.1 | 1501 |
| 48 | North Carolina | ACC | +4.3 | +4.2 | -0.3 | -0.1 | +0.5 | 1550 |
| 49 | Kansas State | Big 12 | +4.3 | +3.1 | +2.2 | +0.4 | -1.4 | 1398 |
| 50 | Illinois | Big Ten | +3.8 | +4.7 | -1.6 | +0.2 | +0.6 | 1553 |
| 51 | Mississippi State | SEC | +3.6 | +1.4 | +3.0 | +0.1 | -0.9 | 1438 |
| 52 | Vanderbilt | SEC | +3.4 | +1.5 | +1.4 | +0.7 | -0.2 | 1496 |
| 53 | James Madison | Sun Belt | +3.2 | +0.8 | +0.2 | +0.6 | +1.7 | 1639 |
| 54 | Arkansas | SEC | +2.5 | +1.3 | +1.3 | +0.1 | -0.2 | 1496 |
| 55 | UCF | Big 12 | +2.5 | +2.3 | +1.1 | -0.1 | -0.7 | 1454 |
| 56 | Maryland | Big Ten | +2.4 | +0.9 | +2.8 | +0.1 | -1.4 | 1396 |
| 57 | Florida State | ACC | +2.2 | +3.1 | +0.2 | -0.2 | -0.8 | 1445 |
| 58 | Texas State | Pac-12 | +2.1 | +7.3 | -5.7 | -1.0 | +1.6 | 1632 |
| 59 | New Mexico | Mountain West | +2.0 | -2.6 | +2.1 | +0.2 | +2.3 | 1687 |
| 60 | NC State | ACC | +1.9 | +5.0 | -2.3 | -0.4 | -0.3 | 1482 |
| 61 | North Texas | American Athletic | +1.7 | +6.2 | -5.3 | -0.6 | +1.3 | 1615 |
| 62 | Liberty | Conference USA | +1.6 | +3.3 | -2.1 | -0.1 | +0.5 | 1545 |
| 63 | Oregon State | Pac-12 | +1.2 | +4.8 | -2.9 | -0.5 | -0.3 | 1483 |
| 64 | UConn | FBS Independents | +0.7 | +2.0 | -2.7 | +0.0 | +1.4 | 1618 |
| 65 | Georgia Southern | Sun Belt | +0.7 | -0.4 | -0.9 | -0.6 | +2.5 | 1708 |
| 66 | Memphis | American Athletic | +0.6 | +3.4 | -3.0 | -0.5 | +0.7 | 1561 |
| 67 | Syracuse | ACC | +0.4 | +1.6 | +1.2 | -0.8 | -1.5 | 1386 |
| 68 | Virginia Tech | ACC | +0.4 | +0.7 | +0.8 | -0.0 | -1.0 | 1429 |
| 69 | North Dakota State | Mountain West | +0.3 | -4.2 | +4.3 | +0.7 | -0.5 | 1469 |
| 70 | Minnesota | Big Ten | +0.3 | -3.6 | +3.2 | +0.7 | -0.2 | 1496 |
| 71 | UTSA | American Athletic | -0.1 | +0.6 | -1.8 | -0.0 | +1.1 | 1597 |
| 72 | Pittsburgh | ACC | -0.3 | -4.9 | +5.5 | +0.1 | -0.9 | 1434 |
| 73 | Tulsa | American Athletic | -0.4 | -0.3 | +0.1 | -0.4 | +0.2 | 1526 |
| 74 | Air Force | Mountain West | -1.1 | +4.2 | -5.9 | -0.4 | +1.0 | 1585 |
| 75 | Louisiana Tech | Sun Belt | -1.3 | -2.2 | +1.1 | -0.6 | +0.3 | 1534 |
| 76 | Toledo | Mid-American | -1.6 | -4.6 | +2.3 | -0.3 | +0.9 | 1582 |
| 77 | West Virginia | Big 12 | -1.7 | +4.5 | -5.0 | +0.0 | -1.2 | 1413 |
| 78 | Michigan State | Big Ten | -1.7 | -2.8 | +1.0 | +0.7 | -0.7 | 1451 |
| 79 | Navy | American Athletic | -2.7 | +3.5 | -5.6 | -0.5 | -0.1 | 1502 |
| 80 | Purdue | Big Ten | -2.9 | +2.6 | -3.9 | +0.4 | -2.0 | 1349 |
| 81 | Florida Atlantic | American Athletic | -3.0 | +1.8 | -5.7 | +0.8 | +0.1 | 1517 |
| 82 | Stanford | ACC | -3.0 | +0.2 | -4.2 | -0.1 | +1.0 | 1589 |
| 83 | Army | American Athletic | -3.5 | +3.6 | -7.4 | -0.1 | +0.4 | 1539 |
| 84 | South Florida | American Athletic | -3.7 | -1.4 | -2.4 | +0.1 | +0.1 | 1514 |
| 85 | Miami (OH) | Mid-American | -4.0 | -3.2 | -2.1 | +0.7 | +0.7 | 1561 |
| 86 | Jacksonville State | Conference USA | -4.1 | -2.3 | -2.0 | +0.2 | -0.0 | 1508 |
| 87 | Fresno State | Pac-12 | -4.4 | -1.6 | -2.7 | -0.1 | -0.0 | 1508 |
| 88 | UNLV | Mountain West | -4.6 | -1.9 | -3.6 | +0.2 | +0.7 | 1561 |
| 89 | Georgia Tech | ACC | -4.6 | +0.7 | -4.2 | -0.1 | -0.9 | 1437 |
| 90 | East Carolina | American Athletic | -4.7 | -7.0 | +3.9 | -1.3 | -0.3 | 1487 |
| 91 | San Diego State | Pac-12 | -5.2 | -4.6 | +0.0 | +0.3 | -0.9 | 1439 |
| 92 | Ohio | Mid-American | -6.0 | -2.1 | -3.8 | -0.1 | +0.0 | 1510 |
| 93 | Washington State | Pac-12 | -6.0 | -3.6 | -0.4 | -0.7 | -1.3 | 1409 |
| 94 | California | ACC | -6.6 | -2.4 | -2.3 | -0.4 | -1.5 | 1388 |
| 95 | Rutgers | Big Ten | -6.6 | +0.8 | -5.5 | +0.2 | -2.1 | 1341 |
| 96 | Western Michigan | Mid-American | -7.0 | -3.1 | -4.4 | +0.7 | -0.2 | 1494 |
| 97 | Tulane | American Athletic | -7.1 | -4.1 | -2.3 | -0.0 | -0.6 | 1465 |
| 98 | Louisiana | Sun Belt | -7.2 | -3.2 | -5.0 | +0.3 | +0.7 | 1565 |
| 99 | Boston College | ACC | -7.7 | -4.0 | -2.4 | -0.6 | -0.7 | 1454 |
| 100 | Delaware | Conference USA | -8.7 | -0.5 | -6.4 | -0.1 | -1.8 | 1368 |
| 101 | Utah State | Pac-12 | -8.8 | -8.1 | +1.4 | -1.0 | -0.9 | 1434 |
| 102 | App State | Sun Belt | -9.3 | -5.1 | -2.6 | -0.5 | -1.1 | 1423 |
| 103 | UAB | American Athletic | -9.3 | -8.3 | +0.1 | -0.0 | -1.1 | 1425 |
| 104 | Kennesaw State | Conference USA | -9.6 | -3.0 | -4.9 | -0.4 | -1.2 | 1412 |
| 105 | South Alabama | Sun Belt | -10.2 | +0.1 | -9.3 | +0.2 | -1.3 | 1409 |
| 106 | Marshall | Sun Belt | -10.7 | -5.3 | -4.4 | -0.1 | -0.8 | 1444 |
| 107 | Central Michigan | Mid-American | -11.3 | -5.2 | -4.7 | -0.3 | -1.1 | 1418 |
| 108 | Wyoming | Mountain West | -11.4 | -6.6 | -3.5 | -0.2 | -1.1 | 1419 |
| 109 | Georgia State | Sun Belt | -11.5 | -1.2 | -8.3 | -0.1 | -1.9 | 1359 |
| 110 | Temple | American Athletic | -11.6 | -0.5 | -7.7 | -0.4 | -3.0 | 1271 |
| 111 | Arkansas State | Sun Belt | -11.9 | -3.8 | -6.4 | -0.1 | -1.6 | 1384 |
| 112 | Nevada | Mountain West | -12.5 | -10.2 | -0.4 | +0.2 | -2.0 | 1348 |
| 113 | Hawai'i | Mountain West | -12.6 | -5.8 | -4.5 | +0.1 | -2.4 | 1321 |
| 114 | Coastal Carolina | Sun Belt | -12.8 | -6.4 | -4.3 | +0.0 | -2.2 | 1335 |
| 115 | Old Dominion | Sun Belt | -13.0 | -12.1 | +3.1 | -1.6 | -2.4 | 1323 |
| 116 | Western Kentucky | Conference USA | -13.2 | -5.5 | -4.9 | -0.4 | -2.4 | 1321 |
| 117 | Buffalo | Mid-American | -13.5 | -9.6 | -4.3 | +0.6 | -0.2 | 1495 |
| 118 | Florida International | Conference USA | -13.9 | -7.8 | -2.9 | -0.9 | -2.3 | 1327 |
| 119 | Colorado State | Pac-12 | -13.9 | +5.6 | -15.4 | -0.5 | -3.6 | 1225 |
| 120 | Troy | Sun Belt | -14.8 | -10.4 | -0.5 | -1.0 | -2.9 | 1283 |
| 121 | Rice | American Athletic | -14.9 | -3.9 | -6.7 | -0.9 | -3.4 | 1238 |
| 122 | San José State | Mountain West | -15.8 | -9.3 | -3.2 | -0.3 | -3.0 | 1274 |
| 123 | Southern Miss | Sun Belt | -16.1 | -8.3 | -5.1 | -0.8 | -2.0 | 1350 |
| 124 | Middle Tennessee | Conference USA | -16.4 | -4.3 | -9.1 | -0.1 | -2.9 | 1281 |
| 125 | New Mexico State | Conference USA | -17.7 | -7.4 | -5.0 | -1.3 | -4.1 | 1188 |
| 126 | Missouri State | Conference USA | -18.0 | -5.1 | -9.1 | -0.7 | -3.1 | 1265 |
| 127 | Massachusetts | Mid-American | -18.8 | -10.2 | -4.9 | -0.3 | -3.4 | 1237 |
| 128 | UL Monroe | Sun Belt | -18.9 | -6.3 | -7.2 | -1.0 | -4.4 | 1165 |
| 129 | Eastern Michigan | Mid-American | -19.0 | -8.5 | -7.7 | -0.1 | -2.7 | 1296 |
| 130 | Bowling Green | Mid-American | -19.0 | -12.6 | -2.9 | -0.2 | -3.3 | 1250 |
| 131 | Charlotte | American Athletic | -20.1 | -8.3 | -7.2 | -0.3 | -4.2 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.1 | -5.1 | -9.7 | -0.4 | -4.9 | 1122 |
| 133 | Sacramento State | Mid-American | -21.3 | -11.5 | -5.3 | +0.2 | -4.8 | 1128 |
| 134 | Sam Houston | Conference USA | -21.4 | -13.4 | -2.0 | -0.6 | -5.3 | 1089 |
| 135 | Ball State | Mid-American | -21.5 | -8.3 | -9.1 | -0.1 | -4.0 | 1194 |
| 136 | Kent State | Mid-American | -22.4 | -11.3 | -6.6 | -0.5 | -4.1 | 1186 |
| 137 | Akron | Mid-American | -23.2 | -9.7 | -9.3 | -0.2 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -24.6 | -11.4 | -6.8 | -0.7 | -5.6 | 1062 |

## Current model fit

- Fitted on 4537 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.9 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 82% for the total.
