# College football score predictions

Updated Wed Dec 23, 2026 02:41 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Wed 12/23 5:30 PM | UTSA vs Air Force | UTSA 24, Air Force 31 | Air Force 70% | UTSA +230 / Air Force -230 | 23.0 – 31.0 | 10–37 / 17–45 | UTSA -6.4 / Air Force -9.5 | 56.9 / 53.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 7:30 PM | Stanford vs Oregon State | Stanford 31, Oregon State 34 | Oregon State 55% | Stanford +120 / Oregon State -120 | 31.1 – 32.8 | 17–45 / 18–48 | Oregon State -6.3 / Oregon State -1.2 | 61.2 / 64.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 9:00 PM | Liberty vs New Mexico | Liberty 24, New Mexico 21 | Liberty 58% | Liberty -140 / New Mexico +140 | 24.4 – 21.5 | 11–38 / 10–35 | Liberty -2.2 / Liberty -3.0 | 47.8 / 45.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 2:30 PM | Wyoming vs Tulane | Wyoming 24, Tulane 21 | Wyoming 52% | Wyoming -110 / Tulane +110 | 23.8 – 22.9 | 10–37 / 10–37 | Tulane -4.9 / Wyoming -1.5 | 47.9 / 46.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 7:00 PM | San Diego State vs UNLV | San Diego State 24, UNLV 27 | UNLV 58% | San Diego State +135 / UNLV -135 | 24.0 – 26.8 | 10–38 / 13–41 | UNLV -0.1 / UNLV -3.0 | 51.2 / 50.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 12:00 PM | Virginia vs Northwestern | Virginia 21, Northwestern 24 | Northwestern 58% | Virginia +135 / Northwestern -135 | 20.8 – 23.3 | 9–34 / 10–37 | Northwestern -1.9 / Northwestern -2.5 | 50.3 / 42.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 2:00 PM | James Madison vs Pittsburgh | James Madison 27, Pittsburgh 24 | James Madison 62% | James Madison -165 / Pittsburgh +165 | 27.9 – 23.2 | 14–42 / 10–37 | James Madison -4.1 / James Madison -4.8 | 49.1 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 3:30 PM | Illinois vs North Carolina | Illinois 24, North Carolina 27 | North Carolina 66% | Illinois +190 / North Carolina -190 | 21.6 – 27.5 | 10–35 / 14–42 | North Carolina -0.1 / North Carolina -6.5 | 56.1 / 47.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 5:30 PM | Marshall vs Central Michigan | Marshall 24, Central Michigan 21 | Marshall 57% | Marshall -135 / Central Michigan +135 | 25.1 – 21.8 | 11–38 / 10–35 | Marshall -0.9 / Marshall -3.5 | 50.9 / 46.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 7:30 PM | Minnesota vs UCF | Minnesota 17, UCF 20 | UCF 58% | Minnesota +140 / UCF -140 | 19.7 – 22.6 | 7–33 / 10–36 | UCF -1.4 / UCF -3.0 | 45.9 / 41.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 27 | Virginia Tech 57% | Army +130 / Virginia Tech -130 | 24.1 – 26.0 | 10–38 / 13–40 | Virginia Tech -3.9 / Virginia Tech -1.8 | 55.0 / 49.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 27 | Arizona 65% | Duke +185 / Arizona -185 | 23.2 – 28.5 | 10–37 / 14–43 | Arizona -7.9 / Arizona -5.0 | 53.5 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 84% | East Carolina +525 / South Carolina -525 | 16.4 – 30.8 | 6–28 / 17–45 | South Carolina -13.1 / South Carolina -14.5 | 49.2 / 46.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/29 5:30 PM | Oklahoma State vs Clemson | Oklahoma State 24, Clemson 27 | Clemson 55% | Oklahoma State +120 / Clemson -120 | 24.8 – 26.8 | 12–38 / 13–41 | Oklahoma State -3.2 / Clemson -2.5 | 52.3 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 9:00 PM | Houston vs Oregon | Houston 27, Oregon 30 | Oregon 59% | Houston +145 / Oregon -145 | 26.5 – 30.4 | 13–41 / 17–45 | Oregon -10.5 / Oregon -3.2 | 56.5 / 57.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 11:30 AM | Louisville vs Auburn | Louisville 24, Auburn 31 | Auburn 68% | Louisville +215 / Auburn -215 | 22.1 – 29.0 | 10–35 / 14–44 | Auburn -0.1 / Auburn -7.5 | 54.8 / 50.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 3:00 PM | Penn State vs Kentucky | Penn State 21, Kentucky 24 | Kentucky 56% | Penn State +130 / Kentucky -130 | 21.7 – 24.0 | 10–35 / 10–38 | Penn State -4.8 / Kentucky -3.0 | 48.0 / 45.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/30 7:30 PM | Miami vs Utah | Miami 31, Utah 28 | Miami 52% | Miami -110 / Utah +110 | 30.0 – 29.2 | 17–45 / 15–45 | Utah -1.6 / Miami -1.0 | 60.1 / 59.0 | no edge | no line yet (fair: Miami -110) | no edge | neutral site |
| Thu 12/31 12:00 PM | Florida vs Nebraska | Florida 24, Nebraska 21 | Florida 58% | Florida -135 / Nebraska +135 | 25.2 – 22.3 | 13–39 / 10–35 | Florida -1.4 / Florida -3.0 | 49.5 / 47.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 2:00 PM | SMU vs UCLA | SMU 24, UCLA 27 | UCLA 62% | SMU +165 / UCLA -165 | 22.4 – 27.1 | 10–36 / 13–41 | UCLA -6.7 / UCLA -4.5 | 51.0 / 49.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 3:45 PM | USC vs Ole Miss | USC 34, Ole Miss 31 | USC 51% | USC -105 / Ole Miss +105 | 31.3 – 30.5 | 17–46 / 17–45 | Ole Miss -3.3 / USC -1.2 | 62.4 / 61.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/31 7:30 PM | Baylor vs Missouri | Baylor 21, Missouri 24 | Missouri 59% | Baylor +145 / Missouri -145 | 20.7 – 23.8 | 8–34 / 10–38 | Missouri -4.4 / Missouri -3.0 | 51.5 / 43.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 1/01 12:00 PM | Iowa vs Notre Dame | Iowa 17, Notre Dame 24 | Notre Dame 75% | Iowa +305 / Notre Dame -305 | 17.1 – 26.6 | 7–30 / 13–41 | Notre Dame -8.8 / Notre Dame -9.5 | 44.6 / 43.5 | no edge | no edge | no edge | neutral site |
| Fri 1/01 4:00 PM | BYU vs Georgia | BYU 17, Georgia 34 | Georgia 88% | BYU +715 / Georgia -715 | 16.1 – 32.9 | 6–28 / 17–48 | Georgia -13.1 / Georgia -17.2 | 45.6 / 49.8 | no edge | no edge | no edge | neutral site |
| Fri 1/01 8:00 PM | Texas vs Wake Forest | Texas 27, Wake Forest 24 | Texas 57% | Texas -135 / Wake Forest +135 | 26.5 – 23.7 | 13–41 / 10–37 | Texas -0.7 / Texas -3.0 | 46.5 / 51.0 | no edge | no edge | no edge | neutral site |
| Sat 1/02 12:00 PM | Oklahoma vs Wisconsin | Oklahoma 20, Wisconsin 17 | Oklahoma 61% | Oklahoma -160 / Wisconsin +160 | 20.6 – 17.1 | 7–34 / 7–29 | Oklahoma -8.8 / Oklahoma -3.0 | 38.8 / 37.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 3:30 PM | Memphis vs Louisiana Tech | Memphis 31, Louisiana Tech 24 | Memphis 69% | Memphis -225 / Louisiana Tech +225 | 31.7 – 24.0 | 17–48 / 10–38 | Memphis -2.0 / Memphis -8.2 | 55.5 / 55.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 4:30 PM | Ohio vs North Dakota State | Ohio 17, North Dakota State 27 | North Dakota State 76% | Ohio +320 / North Dakota State -320 | 17.3 – 27.5 | 6–30 / 14–42 | North Dakota State -6.8 / North Dakota State -10.5 | 45.9 / 44.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 1/02 7:30 PM | Iowa State vs LSU | Iowa State 24, LSU 31 | LSU 70% | Iowa State +235 / LSU -235 | 22.4 – 30.0 | 10–35 / 16–45 | LSU -14.1 / LSU -7.0 | 51.6 / 52.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 916 | 11.74 | 12.13 | 8.48 | 77.8% | 0.153 | 82.1% |
| Model only (before blending) | 916 | 12.34 | 12.50 | 8.73 | 75.5% | – | – |
| Betting line when predicted | 914 | 11.73 | 12.09 | 8.48 | 77.9% | – | – |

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

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +30.0 | +10.4 | +12.6 | +0.9 | +6.1 | 1993 |
| 2 | Notre Dame | FBS Independents | +27.1 | +10.8 | +11.4 | -0.2 | +5.1 | 1910 |
| 3 | Utah | Big 12 | +24.0 | +12.5 | +6.2 | +0.4 | +4.9 | 1900 |
| 4 | Ohio State | Big Ten | +23.9 | +11.5 | +8.6 | +0.2 | +3.8 | 1806 |
| 5 | LSU | SEC | +23.4 | +8.4 | +12.8 | -0.2 | +2.4 | 1701 |
| 6 | Wake Forest | ACC | +22.9 | +9.6 | +8.7 | +0.4 | +4.2 | 1838 |
| 7 | Texas | SEC | +22.8 | +3.7 | +13.4 | +1.2 | +4.5 | 1869 |
| 8 | Miami | ACC | +22.7 | +14.2 | +3.8 | +0.0 | +4.6 | 1875 |
| 9 | Indiana | Big Ten | +21.9 | +7.0 | +9.9 | +0.3 | +4.7 | 1882 |
| 10 | Alabama | SEC | +21.0 | +8.0 | +8.4 | +1.0 | +3.6 | 1793 |
| 11 | Oregon | Big Ten | +20.8 | +7.1 | +9.6 | +0.5 | +3.5 | 1787 |
| 12 | Texas Tech | Big 12 | +20.6 | +3.1 | +12.0 | +1.8 | +3.8 | 1808 |
| 13 | Tennessee | SEC | +19.9 | +3.4 | +12.1 | +0.7 | +3.8 | 1810 |
| 14 | Oklahoma | SEC | +18.9 | +2.7 | +12.5 | +0.8 | +2.9 | 1740 |
| 15 | Ole Miss | SEC | +17.9 | +10.5 | +3.9 | +0.6 | +2.9 | 1740 |
| 16 | BYU | Big 12 | +17.3 | +6.9 | +5.9 | +0.5 | +4.1 | 1832 |
| 17 | Iowa | Big Ten | +17.0 | +2.6 | +9.2 | +1.1 | +4.2 | 1845 |
| 18 | Louisville | ACC | +16.4 | +8.0 | +5.7 | +0.2 | +2.4 | 1702 |
| 19 | Auburn | SEC | +16.2 | +6.8 | +6.8 | +0.6 | +2.0 | 1665 |
| 20 | USC | Big Ten | +15.2 | +11.0 | +0.7 | -0.0 | +3.5 | 1790 |
| 21 | UCLA | Big Ten | +14.2 | +3.1 | +9.1 | +0.4 | +1.6 | 1638 |
| 22 | Arizona | Big 12 | +13.3 | +6.2 | +3.8 | +0.4 | +2.9 | 1739 |
| 23 | Florida | SEC | +13.0 | +5.3 | +5.5 | +0.7 | +1.6 | 1636 |
| 24 | Missouri | SEC | +12.8 | +4.4 | +6.2 | +0.1 | +2.0 | 1670 |
| 25 | Penn State | Big Ten | +12.5 | +4.6 | +6.2 | -0.1 | +1.8 | 1649 |
| 26 | Washington | Big Ten | +12.4 | +3.8 | +5.3 | +0.1 | +3.2 | 1765 |
| 27 | Nebraska | Big Ten | +12.4 | +4.6 | +6.7 | -0.1 | +1.2 | 1605 |
| 28 | Wisconsin | Big Ten | +10.4 | +1.1 | +7.2 | +0.5 | +1.6 | 1634 |
| 29 | Houston | Big 12 | +10.3 | +9.0 | -0.9 | +0.4 | +1.8 | 1648 |
| 30 | Oklahoma State | Big 12 | +9.6 | +9.0 | -0.3 | +0.1 | +0.8 | 1570 |
| 31 | Michigan | Big Ten | +9.6 | +0.7 | +8.3 | -0.4 | +1.0 | 1586 |
| 32 | Northwestern | Big Ten | +9.6 | +5.8 | +2.4 | +0.3 | +1.2 | 1604 |
| 33 | Iowa State | Big 12 | +8.5 | +5.7 | +1.8 | +0.6 | +0.4 | 1538 |
| 34 | Texas A&M | SEC | +8.1 | -0.7 | +8.1 | +0.5 | +0.2 | 1522 |
| 35 | Baylor | Big 12 | +7.9 | +0.4 | +6.1 | +0.6 | +0.8 | 1569 |
| 36 | SMU | ACC | +7.9 | +5.7 | +0.9 | -0.0 | +1.3 | 1613 |
| 37 | Virginia | ACC | +7.8 | +0.8 | +5.6 | +0.2 | +1.2 | 1601 |
| 38 | Kansas | Big 12 | +7.4 | +4.8 | +3.0 | +0.0 | -0.4 | 1478 |
| 39 | Kentucky | SEC | +7.1 | +2.6 | +2.8 | +0.6 | +1.1 | 1597 |
| 40 | Colorado | Big 12 | +6.8 | +3.4 | +4.2 | -0.3 | -0.6 | 1464 |
| 41 | South Carolina | SEC | +6.7 | +3.2 | +2.2 | +0.5 | +0.8 | 1570 |
| 42 | Boise State | Pac-12 | +6.0 | +6.7 | -2.8 | -0.2 | +2.3 | 1693 |
| 43 | Clemson | ACC | +5.8 | -5.0 | +8.6 | +0.8 | +1.5 | 1626 |
| 44 | Duke | ACC | +5.8 | +3.1 | +1.2 | +0.1 | +1.4 | 1618 |
| 45 | Arizona State | Big 12 | +5.2 | +0.5 | +4.3 | +0.2 | +0.3 | 1529 |
| 46 | TCU | Big 12 | +5.0 | -1.0 | +5.5 | -0.3 | +0.7 | 1567 |
| 47 | Cincinnati | Big 12 | +4.4 | +9.2 | -4.9 | +0.1 | -0.1 | 1501 |
| 48 | North Carolina | ACC | +4.3 | +4.2 | -0.3 | -0.2 | +0.5 | 1550 |
| 49 | Kansas State | Big 12 | +4.3 | +3.1 | +2.2 | +0.4 | -1.4 | 1398 |
| 50 | Illinois | Big Ten | +3.8 | +4.7 | -1.6 | +0.2 | +0.6 | 1553 |
| 51 | Mississippi State | SEC | +3.6 | +1.4 | +3.0 | +0.1 | -0.9 | 1438 |
| 52 | Vanderbilt | SEC | +3.4 | +1.5 | +1.4 | +0.7 | -0.2 | 1496 |
| 53 | James Madison | Sun Belt | +3.3 | +0.8 | +0.2 | +0.6 | +1.6 | 1639 |
| 54 | Liberty | Conference USA | +2.9 | +3.5 | -1.4 | -0.0 | +0.8 | 1575 |
| 55 | Arkansas | SEC | +2.6 | +1.3 | +1.3 | +0.1 | -0.2 | 1496 |
| 56 | UCF | Big 12 | +2.5 | +2.3 | +1.1 | -0.1 | -0.7 | 1454 |
| 57 | Maryland | Big Ten | +2.4 | +0.9 | +2.9 | +0.1 | -1.4 | 1396 |
| 58 | Texas State | Pac-12 | +2.3 | +7.3 | -5.7 | -0.9 | +1.6 | 1632 |
| 59 | UTSA | American Athletic | +2.3 | +1.4 | -1.1 | -0.0 | +2.1 | 1672 |
| 60 | Florida State | ACC | +2.2 | +3.0 | +0.2 | -0.2 | -0.8 | 1445 |
| 61 | Oregon State | Pac-12 | +2.2 | +5.0 | -2.7 | -0.3 | +0.2 | 1521 |
| 62 | North Texas | American Athletic | +1.9 | +6.3 | -5.2 | -0.6 | +1.3 | 1615 |
| 63 | NC State | ACC | +1.8 | +5.0 | -2.3 | -0.5 | -0.3 | 1482 |
| 64 | Memphis | American Athletic | +0.7 | +3.5 | -2.9 | -0.5 | +0.7 | 1561 |
| 65 | Georgia Southern | Sun Belt | +0.6 | -0.4 | -0.9 | -0.6 | +2.5 | 1708 |
| 66 | UConn | FBS Independents | +0.6 | +2.0 | -2.7 | +0.0 | +1.4 | 1618 |
| 67 | New Mexico | Mountain West | +0.5 | -3.3 | +1.8 | +0.2 | +1.9 | 1657 |
| 68 | Syracuse | ACC | +0.4 | +1.6 | +1.2 | -0.8 | -1.5 | 1386 |
| 69 | Virginia Tech | ACC | +0.4 | +0.7 | +0.8 | -0.1 | -1.0 | 1429 |
| 70 | Minnesota | Big Ten | +0.3 | -3.6 | +3.2 | +0.8 | -0.2 | 1496 |
| 71 | North Dakota State | Mountain West | +0.0 | -4.4 | +4.2 | +0.7 | -0.5 | 1469 |
| 72 | Tulsa | American Athletic | -0.3 | -0.3 | +0.1 | -0.4 | +0.2 | 1526 |
| 73 | Pittsburgh | ACC | -0.4 | -5.0 | +5.5 | +0.1 | -0.9 | 1434 |
| 74 | Louisiana Tech | Sun Belt | -1.3 | -2.2 | +1.2 | -0.6 | +0.3 | 1534 |
| 75 | Toledo | Mid-American | -1.6 | -4.6 | +2.3 | -0.3 | +0.9 | 1582 |
| 76 | West Virginia | Big 12 | -1.7 | +4.5 | -5.0 | +0.0 | -1.2 | 1413 |
| 77 | Michigan State | Big Ten | -1.7 | -2.8 | +1.0 | +0.7 | -0.7 | 1451 |
| 78 | Navy | American Athletic | -2.6 | +3.5 | -5.6 | -0.5 | -0.1 | 1502 |
| 79 | Florida Atlantic | American Athletic | -2.9 | +1.8 | -5.6 | +0.8 | +0.1 | 1517 |
| 80 | Purdue | Big Ten | -2.9 | +2.6 | -3.9 | +0.4 | -2.0 | 1349 |
| 81 | Army | American Athletic | -3.5 | +3.6 | -7.4 | -0.1 | +0.4 | 1539 |
| 82 | South Florida | American Athletic | -3.5 | -1.4 | -2.3 | +0.1 | +0.1 | 1514 |
| 83 | Jacksonville State | Conference USA | -3.6 | -1.7 | -2.5 | +0.3 | +0.4 | 1538 |
| 84 | Air Force | Mountain West | -3.7 | +3.4 | -6.7 | -0.4 | +0.0 | 1510 |
| 85 | Miami (OH) | Mid-American | -4.0 | -3.2 | -2.1 | +0.7 | +0.7 | 1561 |
| 86 | Stanford | ACC | -4.1 | -0.0 | -4.4 | -0.3 | +0.5 | 1552 |
| 87 | Fresno State | Pac-12 | -4.3 | -1.5 | -2.7 | -0.0 | -0.0 | 1508 |
| 88 | East Carolina | American Athletic | -4.6 | -6.9 | +3.9 | -1.3 | -0.3 | 1487 |
| 89 | Georgia Tech | ACC | -4.7 | +0.7 | -4.2 | -0.2 | -0.9 | 1437 |
| 90 | UNLV | Mountain West | -4.8 | -2.0 | -3.7 | +0.2 | +0.7 | 1561 |
| 91 | San Diego State | Pac-12 | -5.1 | -4.6 | +0.1 | +0.4 | -0.9 | 1439 |
| 92 | Washington State | Pac-12 | -5.9 | -3.6 | -0.3 | -0.7 | -1.3 | 1409 |
| 93 | Ohio | Mid-American | -6.0 | -2.1 | -3.8 | -0.1 | +0.0 | 1510 |
| 94 | Rutgers | Big Ten | -6.6 | +0.8 | -5.5 | +0.2 | -2.1 | 1341 |
| 95 | California | ACC | -6.7 | -2.4 | -2.3 | -0.4 | -1.5 | 1388 |
| 96 | Tulane | American Athletic | -7.0 | -4.1 | -2.3 | -0.0 | -0.6 | 1465 |
| 97 | Western Michigan | Mid-American | -7.0 | -3.1 | -4.4 | +0.7 | -0.2 | 1494 |
| 98 | Louisiana | Sun Belt | -7.3 | -2.5 | -5.4 | +0.3 | +0.3 | 1536 |
| 99 | Boston College | ACC | -7.7 | -4.0 | -2.4 | -0.6 | -0.7 | 1454 |
| 100 | Utah State | Pac-12 | -8.7 | -8.1 | +1.4 | -1.0 | -0.9 | 1434 |
| 101 | Delaware | Conference USA | -8.7 | -0.5 | -6.4 | -0.1 | -1.8 | 1368 |
| 102 | UAB | American Athletic | -9.2 | -8.2 | +0.2 | -0.0 | -1.1 | 1425 |
| 103 | App State | Sun Belt | -9.3 | -5.0 | -2.6 | -0.5 | -1.1 | 1423 |
| 104 | Kennesaw State | Conference USA | -9.5 | -3.0 | -4.8 | -0.4 | -1.2 | 1412 |
| 105 | South Alabama | Sun Belt | -10.2 | +0.1 | -9.3 | +0.2 | -1.3 | 1409 |
| 106 | Marshall | Sun Belt | -10.7 | -5.3 | -4.4 | -0.1 | -0.8 | 1444 |
| 107 | Central Michigan | Mid-American | -11.4 | -5.2 | -4.7 | -0.3 | -1.1 | 1418 |
| 108 | Georgia State | Sun Belt | -11.5 | -1.3 | -8.3 | -0.1 | -1.9 | 1359 |
| 109 | Temple | American Athletic | -11.5 | -0.5 | -7.7 | -0.4 | -3.0 | 1271 |
| 110 | Wyoming | Mountain West | -11.7 | -6.7 | -3.6 | -0.2 | -1.1 | 1419 |
| 111 | Arkansas State | Sun Belt | -11.9 | -3.8 | -6.4 | -0.1 | -1.6 | 1384 |
| 112 | Coastal Carolina | Sun Belt | -12.8 | -6.4 | -4.2 | +0.0 | -2.2 | 1335 |
| 113 | Hawai'i | Mountain West | -12.8 | -5.9 | -4.6 | +0.1 | -2.4 | 1321 |
| 114 | Nevada | Mountain West | -12.8 | -10.3 | -0.5 | +0.1 | -2.0 | 1348 |
| 115 | Old Dominion | Sun Belt | -13.0 | -12.2 | +3.1 | -1.6 | -2.3 | 1323 |
| 116 | Western Kentucky | Conference USA | -13.1 | -5.5 | -4.9 | -0.4 | -2.4 | 1321 |
| 117 | Buffalo | Mid-American | -13.5 | -9.6 | -4.3 | +0.6 | -0.2 | 1495 |
| 118 | Colorado State | Pac-12 | -13.8 | +5.7 | -15.4 | -0.4 | -3.6 | 1225 |
| 119 | Florida International | Conference USA | -13.8 | -7.8 | -2.8 | -0.8 | -2.3 | 1327 |
| 120 | Troy | Sun Belt | -14.8 | -10.4 | -0.5 | -1.0 | -2.8 | 1283 |
| 121 | Rice | American Athletic | -14.8 | -3.9 | -6.7 | -0.9 | -3.4 | 1238 |
| 122 | San José State | Mountain West | -16.0 | -9.4 | -3.4 | -0.3 | -3.0 | 1274 |
| 123 | Southern Miss | Sun Belt | -16.1 | -8.3 | -5.0 | -0.8 | -2.0 | 1350 |
| 124 | Middle Tennessee | Conference USA | -16.3 | -4.3 | -9.1 | -0.1 | -2.9 | 1281 |
| 125 | New Mexico State | Conference USA | -17.7 | -7.4 | -4.9 | -1.3 | -4.0 | 1188 |
| 126 | Missouri State | Conference USA | -17.9 | -5.1 | -9.1 | -0.7 | -3.1 | 1265 |
| 127 | Massachusetts | Mid-American | -18.8 | -10.2 | -5.0 | -0.3 | -3.4 | 1237 |
| 128 | UL Monroe | Sun Belt | -18.9 | -6.4 | -7.2 | -1.0 | -4.3 | 1165 |
| 129 | Bowling Green | Mid-American | -19.0 | -12.6 | -2.9 | -0.2 | -3.3 | 1250 |
| 130 | Eastern Michigan | Mid-American | -19.0 | -8.5 | -7.8 | -0.1 | -2.7 | 1296 |
| 131 | Charlotte | American Athletic | -20.0 | -8.3 | -7.2 | -0.3 | -4.2 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.4 | -5.2 | -9.8 | -0.5 | -4.9 | 1122 |
| 133 | Sam Houston | Conference USA | -21.3 | -13.4 | -2.0 | -0.6 | -5.3 | 1089 |
| 134 | Sacramento State | Mid-American | -21.4 | -11.5 | -5.3 | +0.2 | -4.8 | 1128 |
| 135 | Ball State | Mid-American | -21.5 | -8.3 | -9.2 | -0.1 | -4.0 | 1194 |
| 136 | Kent State | Mid-American | -22.5 | -11.3 | -6.6 | -0.5 | -4.1 | 1186 |
| 137 | Akron | Mid-American | -23.3 | -9.8 | -9.3 | -0.2 | -4.0 | 1189 |
| 138 | UTEP | Mountain West | -24.8 | -11.5 | -6.9 | -0.7 | -5.6 | 1062 |

## Current model fit

- Fitted on 4533 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.0 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 82% for the total.
