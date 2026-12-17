# College football score predictions

Updated Thu Dec 17, 2026 01:36 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fri 12/18 11:00 AM | UConn @ Florida Atlantic | UConn 34, Florida Atlantic 31 | UConn 55% | UConn -120 / Florida Atlantic +120 | 34.7 – 33.1 | 20–50 / 17–48 | Florida Atlantic -4.5 / UConn -2.2 | 67.2 / 68.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) |  |
| Fri 12/18 2:30 PM | Cincinnati vs Alabama | Cincinnati 17, Alabama 34 | Alabama 84% | Cincinnati +540 / Alabama -540 | 19.8 – 35.2 | 7–33 / 20–51 | Alabama -16.4 / Alabama -15.2 | 57.1 / 54.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 12/18 8:00 PM | Indiana @ BYU | Indiana 24, BYU 21 | Indiana 55% | Indiana -125 / BYU +125 | 22.6 – 21.0 | 10–36 / 7–34 | Indiana -4.4 / Indiana -1.2 | 44.1 / 43.5 | no edge | no edge | no edge |  |
| Sat 12/19 12:00 PM | Iowa @ Tennessee | Iowa 17, Tennessee 20 | Tennessee 64% | Iowa +180 / Tennessee -180 | 16.2 – 21.0 | 6–28 / 9–34 | Tennessee -6.7 / Tennessee -4.5 | 40.5 / 36.5 | no edge | no edge | no edge |  |
| Sat 12/19 3:30 PM | Boise State @ Texas | Boise State 14, Texas 35 | Texas 90% | Boise State +875 / Texas -875 | 16.1 – 35.0 | 6–28 / 20–51 | Texas -19.5 / Texas -18.8 | 50.5 / 51.2 | no edge | no edge | no edge |  |
| Sat 12/19 7:30 PM | Texas Tech @ Miami | Texas Tech 27, Miami 34 | Miami 69% | Texas Tech +225 / Miami -225 | 26.6 – 34.2 | 13–41 / 20–50 | Miami -4.4 / Miami -8.0 | 54.8 / 62.2 | no edge | no edge | Under 62.25 (-110*): EV +3.9%, 54%, stake 1.1u | * price not posted; assumed -110 |
| Mon 12/21 11:00 AM | App State vs Middle Tennessee | App State 27, Middle Tennessee 24 | App State 66% | App State -190 / Middle Tennessee +190 | 29.1 – 23.1 | 14–44 / 10–37 | App State -0.9 / App State -6.5 | 53.2 / 52.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/21 2:30 PM | Western Michigan vs Texas State | Western Michigan 21, Texas State 35 | Texas State 80% | Western Michigan +390 / Texas State -390 | 22.3 – 35.1 | 10–36 / 20–51 | Texas State -6.7 / Texas State -13.5 | 62.6 / 56.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 1:30 PM | Delaware vs Miami (OH) | Delaware 31, Miami (OH) 28 | Delaware 57% | Delaware -130 / Miami (OH) +130 | 28.9 – 26.5 | 14–44 / 13–41 | Miami (OH) -2.4 / Delaware -3.0 | 54.8 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 5:00 PM | Toledo vs Georgia Southern | Toledo 24, Georgia Southern 31 | Georgia Southern 69% | Toledo +225 / Georgia Southern -225 | 22.3 – 30.2 | 10–36 / 16–45 | Toledo -1.0 / Georgia Southern -8.8 | 50.1 / 53.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/22 8:30 PM | Arizona State vs Washington | Arizona State 24, Washington 31 | Washington 67% | Arizona State +200 / Washington -200 | 21.9 – 28.3 | 10–35 / 14–42 | Washington -7.4 / Washington -6.2 | 50.0 / 50.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 2:00 PM | Louisiana vs Jacksonville State | Louisiana 27, Jacksonville State 24 | Louisiana 55% | Louisiana -125 / Jacksonville State +125 | 26.5 – 24.4 | 13–41 / 10–38 | Jacksonville State -4.2 / Louisiana -2.8 | 51.7 / 50.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 5:30 PM | UTSA vs Air Force | UTSA 24, Air Force 31 | Air Force 68% | UTSA +215 / Air Force -215 | 23.4 – 30.5 | 10–37 / 16–45 | UTSA -6.2 / Air Force -8.5 | 56.6 / 53.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 7:30 PM | Stanford vs Oregon State | Stanford 31, Oregon State 34 | Oregon State 56% | Stanford +130 / Oregon State -130 | 31.2 – 33.6 | 17–46 / 20–49 | Oregon State -4.5 / Oregon State -2.2 | 61.4 / 65.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 9:00 PM | Liberty vs New Mexico | Liberty 24, New Mexico 21 | Liberty 58% | Liberty -135 / New Mexico +135 | 23.7 – 21.0 | 10–38 / 9–34 | Liberty -0.3 / Liberty -3.0 | 47.7 / 44.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 2:30 PM | Wyoming vs Tulane | Wyoming 24, Tulane 21 | Wyoming 54% | Wyoming -120 / Tulane +120 | 23.9 – 22.1 | 10–38 / 10–35 | Tulane -4.6 / Wyoming -2.5 | 48.1 / 45.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 7:00 PM | San Diego State vs UNLV | San Diego State 24, UNLV 27 | UNLV 55% | San Diego State +125 / UNLV -125 | 24.7 – 26.8 | 10–38 / 13–41 | UNLV -0.3 / UNLV -2.2 | 51.6 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 12:00 PM | Virginia vs Northwestern | Virginia 21, Northwestern 24 | Northwestern 55% | Virginia +120 / Northwestern -120 | 21.0 – 22.8 | 9–34 / 10–37 | Northwestern -4.1 / Northwestern -1.5 | 49.9 / 42.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 2:00 PM | James Madison vs Pittsburgh | James Madison 27, Pittsburgh 24 | James Madison 58% | James Madison -140 / Pittsburgh +140 | 27.2 – 23.8 | 14–41 / 10–38 | James Madison -2.1 / James Madison -3.5 | 49.0 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 3:30 PM | Illinois vs North Carolina | Illinois 24, North Carolina 27 | North Carolina 65% | Illinois +185 / North Carolina -185 | 21.6 – 27.5 | 10–35 / 14–42 | Illinois -0.4 / North Carolina -6.5 | 55.5 / 47.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 5:30 PM | Marshall vs Central Michigan | Marshall 27, Central Michigan 24 | Marshall 59% | Marshall -140 / Central Michigan +140 | 26.1 – 23.0 | 13–41 / 10–37 | Marshall -1.7 / Marshall -3.2 | 50.5 / 48.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 7:30 PM | Minnesota vs UCF | Minnesota 21, UCF 24 | UCF 58% | Minnesota +140 / UCF -140 | 19.7 – 22.7 | 7–33 / 10–36 | UCF -0.5 / UCF -3.2 | 46.1 / 41.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 27 | Virginia Tech 59% | Army +140 / Virginia Tech -140 | 23.6 – 26.9 | 10–38 / 14–41 | Virginia Tech -1.9 / Virginia Tech -3.5 | 55.1 / 49.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 27 | Arizona 63% | Duke +175 / Arizona -175 | 23.4 – 28.1 | 10–38 / 14–42 | Arizona -6.9 / Arizona -4.5 | 53.0 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 84% | East Carolina +540 / South Carolina -540 | 15.9 – 30.4 | 6–28 / 16–45 | South Carolina -14.3 / South Carolina -14.5 | 49.0 / 45.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 905 | 11.71 | 12.13 | 8.48 | 77.9% | 0.153 | 82.1% |
| Model only (before blending) | 905 | 12.31 | 12.51 | 8.74 | 75.9% | – | – |
| Betting line when predicted | 903 | 11.70 | 12.09 | 8.47 | 78.0% | – | – |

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
| Kennesaw State vs Tulsa | 24–31 | 23–29 | 62% | yes |
| Buffalo vs North Texas | 24–38 | 35–44 | 80% | yes |
| South Alabama vs Fresno State | 28–31 | 7–38 | 57% | no |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +29.5 | +9.9 | +12.3 | +1.1 | +6.3 | 1993 |
| 2 | Notre Dame | FBS Independents | +25.8 | +9.5 | +10.0 | +1.1 | +5.2 | 1910 |
| 3 | Ohio State | Big Ten | +24.2 | +11.7 | +8.2 | +0.4 | +3.9 | 1806 |
| 4 | Utah | Big 12 | +23.5 | +12.4 | +5.7 | +0.3 | +5.1 | 1900 |
| 5 | Wake Forest | ACC | +22.7 | +8.9 | +8.7 | +0.8 | +4.3 | 1838 |
| 6 | Miami | ACC | +22.6 | +14.6 | +3.3 | +0.1 | +4.6 | 1864 |
| 7 | LSU | SEC | +22.5 | +7.4 | +12.9 | -0.2 | +2.5 | 1701 |
| 8 | Indiana | Big Ten | +21.6 | +5.1 | +10.3 | +0.9 | +5.5 | 1929 |
| 9 | Texas | SEC | +20.7 | +2.4 | +12.7 | +1.3 | +4.4 | 1845 |
| 10 | Oregon | Big Ten | +20.6 | +7.0 | +9.3 | +0.8 | +3.6 | 1787 |
| 11 | Alabama | SEC | +20.3 | +7.9 | +8.4 | +0.5 | +3.5 | 1782 |
| 12 | Texas Tech | Big 12 | +20.2 | +3.1 | +11.1 | +2.0 | +4.0 | 1819 |
| 13 | Tennessee | SEC | +19.3 | +1.9 | +11.8 | +1.6 | +4.1 | 1822 |
| 14 | Oklahoma | SEC | +19.3 | +2.9 | +12.6 | +0.8 | +3.0 | 1740 |
| 15 | Ole Miss | SEC | +18.0 | +10.6 | +3.8 | +0.6 | +3.0 | 1740 |
| 16 | Iowa | Big Ten | +17.1 | +2.4 | +9.6 | +0.9 | +4.2 | 1833 |
| 17 | Louisville | ACC | +16.3 | +8.0 | +5.4 | +0.5 | +2.5 | 1702 |
| 18 | USC | Big Ten | +16.0 | +11.1 | +1.2 | +0.2 | +3.6 | 1790 |
| 19 | Auburn | SEC | +15.7 | +6.8 | +6.3 | +0.6 | +2.0 | 1665 |
| 20 | UCLA | Big Ten | +14.1 | +2.9 | +8.9 | +0.6 | +1.7 | 1638 |
| 21 | BYU | Big 12 | +13.5 | +4.6 | +4.6 | +0.7 | +3.6 | 1785 |
| 22 | Florida | SEC | +13.0 | +5.2 | +5.6 | +0.6 | +1.6 | 1636 |
| 23 | Arizona | Big 12 | +12.9 | +5.8 | +4.0 | +0.1 | +3.0 | 1739 |
| 24 | Missouri | SEC | +12.5 | +4.4 | +5.7 | +0.3 | +2.1 | 1670 |
| 25 | Penn State | Big Ten | +12.5 | +4.6 | +5.8 | +0.2 | +1.8 | 1649 |
| 26 | Nebraska | Big Ten | +12.4 | +4.5 | +6.3 | +0.4 | +1.3 | 1605 |
| 27 | Washington | Big Ten | +11.9 | +4.0 | +4.7 | +0.2 | +3.1 | 1746 |
| 28 | Wisconsin | Big Ten | +10.4 | +1.0 | +7.2 | +0.5 | +1.6 | 1634 |
| 29 | Michigan | Big Ten | +9.9 | +0.9 | +8.0 | -0.0 | +1.0 | 1586 |
| 30 | Baylor | Big 12 | +9.6 | +1.1 | +6.9 | +0.8 | +0.8 | 1569 |
| 31 | Oklahoma State | Big 12 | +9.6 | +8.8 | -0.2 | +0.2 | +0.8 | 1570 |
| 32 | Houston | Big 12 | +9.6 | +8.7 | -1.1 | +0.3 | +1.8 | 1648 |
| 33 | Northwestern | Big Ten | +9.5 | +5.4 | +2.2 | +0.6 | +1.2 | 1604 |
| 34 | SMU | ACC | +8.3 | +5.7 | +1.1 | +0.2 | +1.4 | 1613 |
| 35 | South Carolina | SEC | +8.2 | +3.8 | +3.1 | +0.5 | +0.8 | 1570 |
| 36 | Kansas | Big 12 | +8.0 | +5.1 | +3.3 | -0.1 | -0.4 | 1478 |
| 37 | Texas A&M | SEC | +7.8 | -0.6 | +7.9 | +0.3 | +0.2 | 1522 |
| 38 | Iowa State | Big 12 | +7.8 | +5.6 | +0.9 | +0.9 | +0.4 | 1538 |
| 39 | Kentucky | SEC | +7.2 | +2.6 | +2.9 | +0.6 | +1.1 | 1597 |
| 40 | Colorado | Big 12 | +6.3 | +3.1 | +4.1 | -0.4 | -0.6 | 1464 |
| 41 | Clemson | ACC | +6.0 | -5.0 | +8.8 | +0.8 | +1.5 | 1626 |
| 42 | Boise State | Pac-12 | +6.0 | +6.2 | -3.2 | +0.3 | +2.7 | 1717 |
| 43 | Virginia | ACC | +6.0 | -0.2 | +5.0 | +0.0 | +1.2 | 1601 |
| 44 | Duke | ACC | +5.8 | +2.8 | +1.2 | +0.4 | +1.4 | 1618 |
| 45 | Mississippi State | SEC | +4.9 | +1.9 | +3.7 | +0.2 | -0.9 | 1438 |
| 46 | Arizona State | Big 12 | +4.6 | +0.8 | +3.2 | +0.1 | +0.5 | 1549 |
| 47 | Kansas State | Big 12 | +4.6 | +3.5 | +2.3 | +0.2 | -1.4 | 1398 |
| 48 | Cincinnati | Big 12 | +4.2 | +9.0 | -5.0 | +0.2 | +0.0 | 1512 |
| 49 | TCU | Big 12 | +3.8 | -1.8 | +5.1 | -0.3 | +0.8 | 1567 |
| 50 | Illinois | Big Ten | +3.8 | +4.4 | -1.7 | +0.4 | +0.6 | 1553 |
| 51 | North Carolina | ACC | +3.7 | +3.2 | -0.2 | +0.2 | +0.5 | 1550 |
| 52 | Vanderbilt | SEC | +3.6 | +1.6 | +1.4 | +0.8 | -0.2 | 1496 |
| 53 | Maryland | Big Ten | +3.3 | +1.1 | +3.3 | +0.3 | -1.5 | 1396 |
| 54 | UCF | Big 12 | +2.7 | +2.4 | +1.2 | -0.2 | -0.7 | 1454 |
| 55 | NC State | ACC | +2.4 | +5.0 | -1.4 | -0.8 | -0.3 | 1482 |
| 56 | James Madison | Sun Belt | +2.3 | +0.4 | +0.0 | +0.1 | +1.7 | 1639 |
| 57 | North Texas | American Athletic | +2.1 | +6.5 | -5.1 | -0.7 | +1.4 | 1615 |
| 58 | Florida State | ACC | +2.0 | +3.1 | +0.2 | -0.5 | -0.8 | 1445 |
| 59 | Oregon State | Pac-12 | +1.9 | +4.9 | -3.1 | +0.0 | +0.2 | 1521 |
| 60 | Arkansas | SEC | +1.9 | +1.2 | +1.3 | -0.4 | -0.2 | 1496 |
| 61 | UTSA | American Athletic | +1.7 | +1.2 | -1.4 | -0.1 | +2.1 | 1672 |
| 62 | Texas State | Pac-12 | +1.5 | +7.3 | -5.9 | -0.9 | +0.9 | 1580 |
| 63 | Liberty | Conference USA | +1.2 | +2.5 | -2.1 | -0.1 | +0.9 | 1575 |
| 64 | Minnesota | Big Ten | +1.0 | -3.0 | +3.3 | +0.9 | -0.2 | 1496 |
| 65 | New Mexico | Mountain West | +0.7 | -3.1 | +1.8 | +0.1 | +1.9 | 1657 |
| 66 | Tulsa | American Athletic | +0.3 | +0.1 | +0.5 | -0.6 | +0.2 | 1526 |
| 67 | Memphis | American Athletic | +0.2 | +3.6 | -3.5 | -0.6 | +0.7 | 1561 |
| 68 | Syracuse | ACC | +0.1 | +1.4 | +1.1 | -0.9 | -1.6 | 1386 |
| 69 | Pittsburgh | ACC | -0.2 | -5.1 | +5.3 | +0.5 | -1.0 | 1434 |
| 70 | UConn | FBS Independents | -0.5 | +3.1 | -4.1 | -0.0 | +0.6 | 1558 |
| 71 | Virginia Tech | ACC | -0.7 | +0.1 | +0.5 | -0.3 | -1.0 | 1429 |
| 72 | Florida Atlantic | American Athletic | -1.0 | +3.4 | -6.5 | +1.1 | +0.9 | 1577 |
| 73 | Toledo | Mid-American | -1.0 | -3.9 | +1.9 | -0.3 | +1.3 | 1607 |
| 74 | West Virginia | Big 12 | -1.6 | +4.7 | -5.1 | -0.1 | -1.2 | 1413 |
| 75 | Georgia Southern | Sun Belt | -1.7 | -0.9 | -2.5 | -0.6 | +2.3 | 1683 |
| 76 | Navy | American Athletic | -2.2 | +3.9 | -5.6 | -0.4 | -0.1 | 1502 |
| 77 | Louisiana Tech | Sun Belt | -2.4 | -2.8 | +0.7 | -0.6 | +0.3 | 1534 |
| 78 | Michigan State | Big Ten | -2.4 | -2.9 | +1.2 | +0.0 | -0.7 | 1451 |
| 79 | North Dakota State | Mountain West | -2.5 | -5.9 | +3.0 | +0.9 | -0.5 | 1469 |
| 80 | South Florida | American Athletic | -2.7 | -1.0 | -1.9 | +0.2 | +0.1 | 1514 |
| 81 | Stanford | ACC | -2.8 | +0.4 | -3.9 | +0.2 | +0.6 | 1552 |
| 82 | Purdue | Big Ten | -3.1 | +2.1 | -3.8 | +0.6 | -2.1 | 1349 |
| 83 | Army | American Athletic | -3.1 | +3.9 | -7.5 | +0.1 | +0.4 | 1539 |
| 84 | Jacksonville State | Conference USA | -3.1 | -1.2 | -2.6 | +0.3 | +0.4 | 1538 |
| 85 | Fresno State | Pac-12 | -4.1 | -1.6 | -2.4 | -0.1 | -0.0 | 1508 |
| 86 | East Carolina | American Athletic | -4.5 | -7.0 | +3.8 | -1.0 | -0.3 | 1487 |
| 87 | Air Force | Mountain West | -4.7 | +2.3 | -7.0 | +0.0 | +0.0 | 1510 |
| 88 | Miami (OH) | Mid-American | -4.8 | -3.4 | -2.3 | +0.6 | +0.3 | 1535 |
| 89 | UNLV | Mountain West | -4.9 | -2.0 | -4.0 | +0.4 | +0.7 | 1561 |
| 90 | San Diego State | Pac-12 | -4.9 | -4.2 | +0.1 | +0.2 | -0.9 | 1439 |
| 91 | Georgia Tech | ACC | -5.2 | +0.6 | -4.6 | -0.3 | -0.9 | 1437 |
| 92 | Ohio | Mid-American | -5.4 | -2.0 | -3.3 | -0.2 | +0.0 | 1510 |
| 93 | Washington State | Pac-12 | -5.9 | -3.8 | -0.1 | -0.7 | -1.3 | 1409 |
| 94 | Rutgers | Big Ten | -6.0 | +1.3 | -5.7 | +0.5 | -2.2 | 1341 |
| 95 | California | ACC | -6.1 | -2.1 | -1.5 | -0.9 | -1.6 | 1388 |
| 96 | Tulane | American Athletic | -6.6 | -3.8 | -2.2 | +0.1 | -0.6 | 1465 |
| 97 | Delaware | Conference USA | -6.6 | +0.9 | -6.1 | -0.0 | -1.5 | 1394 |
| 98 | Western Michigan | Mid-American | -6.7 | -3.7 | -4.1 | +0.6 | +0.5 | 1546 |
| 99 | Louisiana | Sun Belt | -7.2 | -2.5 | -5.1 | +0.1 | +0.3 | 1536 |
| 100 | Boston College | ACC | -7.5 | -4.2 | -2.1 | -0.5 | -0.7 | 1454 |
| 101 | Utah State | Pac-12 | -8.1 | -7.8 | +1.7 | -1.0 | -1.0 | 1434 |
| 102 | Kennesaw State | Conference USA | -9.2 | -2.6 | -4.5 | -0.8 | -1.3 | 1412 |
| 103 | UAB | American Athletic | -9.3 | -8.3 | +0.3 | -0.2 | -1.1 | 1425 |
| 104 | Marshall | Sun Belt | -9.9 | -5.2 | -3.8 | -0.1 | -0.8 | 1444 |
| 105 | South Alabama | Sun Belt | -10.6 | -0.0 | -9.6 | +0.2 | -1.3 | 1409 |
| 106 | Wyoming | Mountain West | -10.8 | -6.1 | -3.4 | -0.2 | -1.2 | 1419 |
| 107 | Temple | American Athletic | -11.0 | -0.0 | -7.5 | -0.4 | -3.1 | 1271 |
| 108 | Arkansas State | Sun Belt | -11.2 | -3.7 | -6.0 | +0.1 | -1.6 | 1384 |
| 109 | App State | Sun Belt | -11.6 | -6.0 | -2.8 | -1.1 | -1.7 | 1378 |
| 110 | Central Michigan | Mid-American | -11.6 | -5.6 | -4.8 | -0.0 | -1.2 | 1418 |
| 111 | Hawai'i | Mountain West | -11.7 | -5.8 | -4.7 | +1.3 | -2.4 | 1321 |
| 112 | Western Kentucky | Conference USA | -12.0 | -5.0 | -4.0 | -0.6 | -2.4 | 1321 |
| 113 | Georgia State | Sun Belt | -12.2 | -1.4 | -8.5 | -0.4 | -1.9 | 1359 |
| 114 | Nevada | Mountain West | -12.5 | -10.3 | -0.9 | +0.8 | -2.1 | 1348 |
| 115 | Buffalo | Mid-American | -12.8 | -9.3 | -3.9 | +0.6 | -0.2 | 1495 |
| 116 | Old Dominion | Sun Belt | -13.0 | -12.3 | +3.5 | -1.8 | -2.4 | 1323 |
| 117 | Colorado State | Pac-12 | -13.1 | +5.8 | -14.6 | -0.5 | -3.7 | 1225 |
| 118 | Florida International | Conference USA | -13.6 | -7.6 | -2.4 | -1.2 | -2.4 | 1327 |
| 119 | Middle Tennessee | Conference USA | -13.8 | -3.4 | -8.2 | +0.2 | -2.4 | 1326 |
| 120 | Rice | American Athletic | -13.9 | -3.2 | -6.1 | -1.0 | -3.5 | 1238 |
| 121 | Coastal Carolina | Sun Belt | -14.0 | -7.2 | -4.7 | +0.1 | -2.3 | 1335 |
| 122 | Troy | Sun Belt | -14.3 | -10.0 | -0.0 | -1.3 | -2.9 | 1283 |
| 123 | San José State | Mountain West | -14.8 | -8.8 | -2.5 | -0.4 | -3.0 | 1274 |
| 124 | Southern Miss | Sun Belt | -16.2 | -8.2 | -4.6 | -1.3 | -2.1 | 1350 |
| 125 | UL Monroe | Sun Belt | -17.3 | -5.6 | -6.1 | -1.1 | -4.5 | 1165 |
| 126 | New Mexico State | Conference USA | -17.7 | -6.8 | -5.0 | -1.7 | -4.2 | 1188 |
| 127 | Missouri State | Conference USA | -18.0 | -4.9 | -8.9 | -1.0 | -3.2 | 1265 |
| 128 | Bowling Green | Mid-American | -18.4 | -12.4 | -2.6 | -0.1 | -3.3 | 1250 |
| 129 | Eastern Michigan | Mid-American | -19.0 | -8.0 | -7.6 | -0.6 | -2.7 | 1296 |
| 130 | Massachusetts | Mid-American | -19.0 | -10.2 | -4.7 | -0.5 | -3.5 | 1237 |
| 131 | Northern Illinois | Mountain West | -19.5 | -4.5 | -8.7 | -1.3 | -5.0 | 1122 |
| 132 | Charlotte | American Athletic | -19.7 | -7.7 | -7.3 | -0.4 | -4.3 | 1173 |
| 133 | Sacramento State | Mid-American | -20.3 | -10.4 | -4.7 | -0.2 | -4.9 | 1128 |
| 134 | Ball State | Mid-American | -21.0 | -7.7 | -8.7 | -0.6 | -4.1 | 1194 |
| 135 | Sam Houston | Conference USA | -21.4 | -13.4 | -1.4 | -1.1 | -5.4 | 1089 |
| 136 | Kent State | Mid-American | -22.1 | -10.9 | -6.3 | -0.8 | -4.2 | 1186 |
| 137 | Akron | Mid-American | -23.1 | -9.4 | -8.8 | -0.8 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -23.4 | -10.9 | -5.7 | -1.1 | -5.8 | 1062 |

## Current model fit

- Fitted on 4522 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.9 points.
- Elo weight: 0.21 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 82% for the total.
