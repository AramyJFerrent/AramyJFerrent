# College football score predictions

Updated Wed Dec 16, 2026 04:53 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Wed 12/16 7:30 PM | South Alabama vs Fresno State | South Alabama 28, Fresno State 31 | Fresno State 57% | South Alabama +130 / Fresno State -130 | 26.5 – 29.4 | 13–41 / 14–44 | Fresno State -1.4 / Fresno State -3.0 | 57.7 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 12/18 11:00 AM | UConn @ Florida Atlantic | UConn 34, Florida Atlantic 31 | UConn 54% | UConn -120 / Florida Atlantic +120 | 34.7 – 33.0 | 20–49 / 17–48 | Florida Atlantic -3.6 / UConn -2.2 | 66.6 / 68.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) |  |
| Fri 12/18 2:30 PM | Cincinnati vs Alabama | Cincinnati 20, Alabama 34 | Alabama 85% | Cincinnati +570 / Alabama -570 | 19.8 – 35.1 | 7–33 / 20–50 | Alabama -15.9 / Alabama -15.2 | 56.4 / 54.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 12/18 8:00 PM | Indiana @ BYU | Indiana 24, BYU 21 | Indiana 54% | Indiana -120 / BYU +120 | 22.6 – 21.1 | 10–36 / 9–34 | Indiana -3.4 / Indiana -1.2 | 44.7 / 43.5 | no edge | no edge | no edge |  |
| Sat 12/19 12:00 PM | Iowa @ Tennessee | Iowa 17, Tennessee 20 | Tennessee 64% | Iowa +175 / Tennessee -175 | 16.3 – 21.0 | 6–28 / 9–34 | Tennessee -6.7 / Tennessee -4.5 | 40.6 / 36.5 | no edge | no edge | no edge |  |
| Sat 12/19 3:30 PM | Boise State @ Texas | Boise State 17, Texas 34 | Texas 91% | Boise State +1010 / Texas -1010 | 16.1 – 35.0 | 6–28 / 20–51 | Texas -20.2 / Texas -18.8 | 50.6 / 51.2 | no edge | no edge | no edge |  |
| Sat 12/19 7:30 PM | Texas Tech @ Miami | Texas Tech 27, Miami 34 | Miami 68% | Texas Tech +210 / Miami -210 | 26.8 – 34.1 | 13–41 / 20–49 | Miami -5.2 / Miami -7.5 | 55.3 / 62.2 | no edge | no edge | no edge |  |
| Mon 12/21 11:00 AM | App State vs Middle Tennessee | App State 27, Middle Tennessee 24 | App State 64% | App State -175 / Middle Tennessee +175 | 29.2 – 23.4 | 15–44 / 10–37 | App State -1.4 / App State -6.2 | 53.3 / 52.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/21 2:30 PM | Western Michigan vs Texas State | Western Michigan 24, Texas State 34 | Texas State 80% | Western Michigan +400 / Texas State -400 | 22.2 – 35.0 | 10–35 / 20–51 | Texas State -6.4 / Texas State -13.5 | 62.8 / 56.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 1:30 PM | Delaware vs Miami (OH) | Delaware 27, Miami (OH) 24 | Delaware 57% | Delaware -130 / Miami (OH) +130 | 28.9 – 26.5 | 14–44 / 13–41 | Miami (OH) -2.6 / Delaware -3.0 | 54.9 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 5:00 PM | Toledo vs Georgia Southern | Toledo 24, Georgia Southern 31 | Georgia Southern 71% | Toledo +240 / Georgia Southern -240 | 22.3 – 30.1 | 10–35 / 17–45 | Toledo -0.1 / Georgia Southern -8.8 | 49.9 / 53.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/22 8:30 PM | Arizona State vs Washington | Arizona State 20, Washington 27 | Washington 66% | Arizona State +195 / Washington -195 | 21.9 – 28.3 | 10–35 / 14–43 | Washington -7.5 / Washington -6.2 | 49.9 / 50.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 2:00 PM | Louisiana vs Jacksonville State | Louisiana 27, Jacksonville State 24 | Louisiana 53% | Louisiana -115 / Jacksonville State +115 | 26.4 – 24.5 | 13–41 / 12–38 | Jacksonville State -3.7 / Louisiana -2.5 | 51.9 / 50.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 5:30 PM | UTSA vs Air Force | UTSA 24, Air Force 31 | Air Force 68% | UTSA +210 / Air Force -210 | 23.4 – 30.4 | 10–37 / 17–45 | UTSA -6.1 / Air Force -8.5 | 56.7 / 53.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 7:30 PM | Stanford vs Oregon State | Stanford 31, Oregon State 34 | Oregon State 56% | Stanford +130 / Oregon State -130 | 31.1 – 33.7 | 17–45 / 20–49 | Oregon State -5.4 / Oregon State -2.2 | 61.9 / 65.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 9:00 PM | Liberty vs New Mexico | Liberty 24, New Mexico 21 | Liberty 57% | Liberty -135 / New Mexico +135 | 23.7 – 21.0 | 10–38 / 9–34 | Liberty -0.3 / Liberty -3.0 | 47.8 / 44.0 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 2:30 PM | Wyoming vs Tulane | Wyoming 24, Tulane 21 | Wyoming 56% | Wyoming -125 / Tulane +125 | 23.9 – 22.1 | 10–38 / 10–35 | Tulane -4.3 / Wyoming -2.5 | 48.3 / 45.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 7:00 PM | San Diego State vs UNLV | San Diego State 24, UNLV 27 | UNLV 56% | San Diego State +130 / UNLV -130 | 24.7 – 26.8 | 11–38 / 14–41 | UNLV -1.0 / UNLV -2.2 | 51.6 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 12:00 PM | Virginia vs Northwestern | Virginia 21, Northwestern 24 | Northwestern 55% | Virginia +120 / Northwestern -120 | 21.0 – 22.8 | 9–34 / 10–37 | Northwestern -4.4 / Northwestern -1.5 | 50.1 / 42.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 2:00 PM | James Madison vs Pittsburgh | James Madison 27, Pittsburgh 24 | James Madison 59% | James Madison -145 / Pittsburgh +145 | 27.2 – 23.8 | 14–41 / 10–38 | James Madison -2.6 / James Madison -3.5 | 48.8 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 3:30 PM | Illinois vs North Carolina | Illinois 24, North Carolina 27 | North Carolina 65% | Illinois +190 / North Carolina -190 | 21.7 – 27.5 | 10–35 / 14–42 | Illinois -0.8 / North Carolina -6.5 | 56.1 / 47.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 5:30 PM | Marshall vs Central Michigan | Marshall 27, Central Michigan 24 | Marshall 58% | Marshall -140 / Central Michigan +140 | 26.1 – 23.0 | 13–41 / 10–36 | Marshall -1.9 / Marshall -3.2 | 50.6 / 48.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 7:30 PM | Minnesota vs UCF | Minnesota 21, UCF 24 | UCF 59% | Minnesota +145 / UCF -145 | 19.6 – 22.7 | 7–32 / 10–36 | UCF -1.1 / UCF -3.2 | 46.0 / 41.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 27 | Virginia Tech 59% | Army +145 / Virginia Tech -145 | 23.6 – 27.0 | 10–37 / 14–41 | Virginia Tech -2.4 / Virginia Tech -3.5 | 55.2 / 49.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 27 | Arizona 62% | Duke +165 / Arizona -165 | 23.5 – 28.2 | 10–37 / 14–42 | Arizona -6.3 / Arizona -4.5 | 53.4 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 84% | East Carolina +525 / South Carolina -525 | 15.9 – 30.4 | 6–28 / 16–45 | South Carolina -14.8 / South Carolina -14.5 | 48.7 / 45.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 904 | 11.69 | 12.13 | 8.47 | 77.9% | 0.153 | 82.1% |
| Model only (before blending) | 904 | 12.25 | 12.51 | 8.71 | 75.8% | – | – |
| Betting line when predicted | 902 | 11.69 | 12.09 | 8.47 | 77.9% | – | – |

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

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +30.9 | +10.9 | +12.8 | +1.2 | +6.0 | 1993 |
| 2 | Notre Dame | FBS Independents | +26.5 | +9.8 | +10.3 | +1.4 | +5.0 | 1910 |
| 3 | Ohio State | Big Ten | +25.2 | +12.1 | +8.8 | +0.5 | +3.7 | 1806 |
| 4 | Utah | Big 12 | +24.5 | +13.2 | +6.1 | +0.3 | +4.8 | 1900 |
| 5 | LSU | SEC | +23.5 | +7.8 | +13.6 | -0.3 | +2.4 | 1701 |
| 6 | Miami | ACC | +23.3 | +15.2 | +3.4 | +0.2 | +4.4 | 1864 |
| 7 | Wake Forest | ACC | +23.2 | +9.4 | +8.8 | +1.0 | +4.1 | 1838 |
| 8 | Indiana | Big Ten | +22.1 | +5.5 | +10.4 | +1.0 | +5.2 | 1929 |
| 9 | Texas | SEC | +21.4 | +2.7 | +13.2 | +1.3 | +4.2 | 1845 |
| 10 | Oregon | Big Ten | +21.1 | +7.3 | +9.5 | +0.8 | +3.5 | 1787 |
| 11 | Alabama | SEC | +20.7 | +7.7 | +9.4 | +0.3 | +3.4 | 1782 |
| 12 | Texas Tech | Big 12 | +20.3 | +3.3 | +11.2 | +1.9 | +3.8 | 1819 |
| 13 | Tennessee | SEC | +19.4 | +2.1 | +11.8 | +1.7 | +3.9 | 1822 |
| 14 | Oklahoma | SEC | +19.1 | +3.1 | +12.4 | +0.7 | +2.9 | 1740 |
| 15 | Ole Miss | SEC | +18.1 | +10.4 | +4.2 | +0.6 | +2.9 | 1740 |
| 16 | Iowa | Big Ten | +17.3 | +2.5 | +9.9 | +1.0 | +4.0 | 1833 |
| 17 | Louisville | ACC | +17.1 | +8.3 | +6.0 | +0.4 | +2.4 | 1702 |
| 18 | Auburn | SEC | +16.1 | +7.3 | +6.4 | +0.5 | +1.9 | 1665 |
| 19 | USC | Big Ten | +16.0 | +10.8 | +1.5 | +0.2 | +3.5 | 1790 |
| 20 | BYU | Big 12 | +15.1 | +5.8 | +5.1 | +0.7 | +3.4 | 1785 |
| 21 | UCLA | Big Ten | +14.4 | +3.1 | +9.0 | +0.7 | +1.6 | 1638 |
| 22 | Arizona | Big 12 | +13.2 | +6.3 | +4.1 | -0.1 | +2.9 | 1739 |
| 23 | Nebraska | Big Ten | +13.0 | +4.5 | +6.7 | +0.6 | +1.2 | 1605 |
| 24 | Florida | SEC | +12.9 | +5.1 | +5.5 | +0.7 | +1.6 | 1636 |
| 25 | Penn State | Big Ten | +12.9 | +5.3 | +5.7 | +0.2 | +1.7 | 1649 |
| 26 | Missouri | SEC | +12.5 | +4.9 | +5.4 | +0.3 | +2.0 | 1670 |
| 27 | Washington | Big Ten | +11.9 | +3.9 | +4.9 | +0.1 | +2.9 | 1746 |
| 28 | Northwestern | Big Ten | +10.7 | +6.1 | +2.8 | +0.7 | +1.2 | 1604 |
| 29 | Michigan | Big Ten | +10.3 | +1.5 | +7.8 | +0.0 | +1.0 | 1586 |
| 30 | Wisconsin | Big Ten | +10.2 | +1.1 | +7.0 | +0.5 | +1.5 | 1634 |
| 31 | Houston | Big 12 | +10.2 | +9.0 | -0.8 | +0.3 | +1.7 | 1648 |
| 32 | Baylor | Big 12 | +9.5 | +0.9 | +7.2 | +0.8 | +0.7 | 1569 |
| 33 | Oklahoma State | Big 12 | +9.5 | +8.6 | +0.0 | +0.1 | +0.8 | 1570 |
| 34 | SMU | ACC | +8.4 | +5.9 | +1.0 | +0.2 | +1.3 | 1613 |
| 35 | South Carolina | SEC | +8.2 | +3.5 | +3.3 | +0.6 | +0.8 | 1570 |
| 36 | Kansas | Big 12 | +8.1 | +5.1 | +3.4 | -0.0 | -0.4 | 1478 |
| 37 | Texas A&M | SEC | +7.7 | -0.8 | +8.1 | +0.3 | +0.2 | 1522 |
| 38 | Kentucky | SEC | +7.4 | +2.6 | +3.3 | +0.5 | +1.1 | 1597 |
| 39 | Iowa State | Big 12 | +7.3 | +5.0 | +0.9 | +1.0 | +0.4 | 1538 |
| 40 | Colorado | Big 12 | +6.9 | +3.3 | +4.5 | -0.3 | -0.5 | 1464 |
| 41 | Virginia | ACC | +6.8 | +0.1 | +5.3 | +0.2 | +1.1 | 1601 |
| 42 | Duke | ACC | +6.3 | +3.0 | +1.3 | +0.6 | +1.4 | 1618 |
| 43 | Boise State | Pac-12 | +6.2 | +6.6 | -3.1 | +0.2 | +2.6 | 1717 |
| 44 | Clemson | ACC | +5.7 | -4.9 | +8.3 | +0.8 | +1.5 | 1626 |
| 45 | Cincinnati | Big 12 | +4.9 | +9.2 | -4.7 | +0.3 | +0.0 | 1512 |
| 46 | Arizona State | Big 12 | +4.5 | +0.8 | +3.3 | -0.0 | +0.5 | 1549 |
| 47 | Mississippi State | SEC | +4.5 | +1.5 | +3.6 | +0.3 | -0.9 | 1438 |
| 48 | Illinois | Big Ten | +4.5 | +4.9 | -1.6 | +0.6 | +0.6 | 1553 |
| 49 | TCU | Big 12 | +4.4 | -1.4 | +5.3 | -0.2 | +0.7 | 1567 |
| 50 | Kansas State | Big 12 | +4.4 | +3.2 | +2.2 | +0.4 | -1.4 | 1398 |
| 51 | North Carolina | ACC | +4.1 | +3.7 | -0.4 | +0.2 | +0.5 | 1550 |
| 52 | James Madison | Sun Belt | +3.5 | +0.9 | +0.7 | +0.3 | +1.6 | 1639 |
| 53 | Vanderbilt | SEC | +3.1 | +1.2 | +1.3 | +0.7 | -0.2 | 1496 |
| 54 | Maryland | Big Ten | +2.9 | +0.5 | +3.5 | +0.4 | -1.4 | 1396 |
| 55 | UCF | Big 12 | +2.6 | +2.4 | +1.1 | -0.2 | -0.7 | 1454 |
| 56 | Florida State | ACC | +2.3 | +3.1 | +0.4 | -0.4 | -0.8 | 1445 |
| 57 | Oregon State | Pac-12 | +2.1 | +5.0 | -3.0 | -0.0 | +0.1 | 1521 |
| 58 | Arkansas | SEC | +2.0 | +1.4 | +1.2 | -0.5 | -0.2 | 1496 |
| 59 | North Texas | American Athletic | +1.9 | +6.7 | -5.2 | -1.0 | +1.3 | 1615 |
| 60 | NC State | ACC | +1.9 | +4.8 | -1.7 | -0.9 | -0.3 | 1482 |
| 61 | Texas State | Pac-12 | +1.7 | +7.5 | -5.7 | -1.0 | +0.9 | 1580 |
| 62 | UTSA | American Athletic | +1.7 | +1.0 | -1.3 | -0.1 | +2.0 | 1672 |
| 63 | Liberty | Conference USA | +1.5 | +2.8 | -2.1 | -0.1 | +0.8 | 1575 |
| 64 | New Mexico | Mountain West | +1.0 | -3.0 | +2.1 | +0.1 | +1.8 | 1657 |
| 65 | Pittsburgh | ACC | +0.8 | -4.7 | +5.8 | +0.5 | -0.9 | 1434 |
| 66 | Memphis | American Athletic | +0.6 | +4.1 | -3.5 | -0.7 | +0.7 | 1561 |
| 67 | Minnesota | Big Ten | +0.5 | -3.5 | +3.2 | +0.8 | -0.1 | 1496 |
| 68 | Tulsa | American Athletic | +0.3 | +0.0 | +0.8 | -0.8 | +0.2 | 1526 |
| 69 | Virginia Tech | ACC | +0.3 | +0.9 | +0.8 | -0.4 | -1.0 | 1429 |
| 70 | Syracuse | ACC | -0.5 | +0.9 | +1.0 | -0.8 | -1.5 | 1386 |
| 71 | UConn | FBS Independents | -0.5 | +2.7 | -3.7 | -0.1 | +0.6 | 1558 |
| 72 | Georgia Southern | Sun Belt | -1.0 | -0.6 | -2.0 | -0.5 | +2.2 | 1683 |
| 73 | West Virginia | Big 12 | -1.0 | +5.1 | -5.0 | +0.1 | -1.2 | 1413 |
| 74 | Toledo | Mid-American | -1.0 | -3.9 | +2.0 | -0.3 | +1.2 | 1607 |
| 75 | North Dakota State | Mountain West | -1.5 | -5.2 | +3.2 | +0.9 | -0.5 | 1469 |
| 76 | Louisiana Tech | Sun Belt | -1.6 | -2.4 | +1.1 | -0.5 | +0.3 | 1534 |
| 77 | Florida Atlantic | American Athletic | -1.9 | +2.9 | -6.6 | +1.0 | +0.9 | 1577 |
| 78 | Michigan State | Big Ten | -2.2 | -3.2 | +1.5 | +0.2 | -0.7 | 1451 |
| 79 | Navy | American Athletic | -2.3 | +3.8 | -5.5 | -0.5 | -0.1 | 1502 |
| 80 | Army | American Athletic | -2.6 | +4.2 | -7.1 | +0.1 | +0.4 | 1539 |
| 81 | Purdue | Big Ten | -2.7 | +2.0 | -3.6 | +0.8 | -2.0 | 1349 |
| 82 | South Florida | American Athletic | -2.9 | -0.9 | -2.2 | +0.1 | +0.1 | 1514 |
| 83 | Stanford | ACC | -3.2 | +0.7 | -4.3 | -0.2 | +0.5 | 1552 |
| 84 | Jacksonville State | Conference USA | -3.5 | -1.1 | -3.0 | +0.2 | +0.4 | 1538 |
| 85 | Air Force | Mountain West | -4.8 | +2.3 | -7.4 | +0.2 | +0.0 | 1510 |
| 86 | UNLV | Mountain West | -4.9 | -2.0 | -3.9 | +0.3 | +0.7 | 1561 |
| 87 | East Carolina | American Athletic | -5.0 | -7.3 | +3.5 | -1.0 | -0.3 | 1487 |
| 88 | Georgia Tech | ACC | -5.1 | +0.3 | -4.3 | -0.3 | -0.9 | 1437 |
| 89 | Miami (OH) | Mid-American | -5.3 | -3.9 | -2.3 | +0.6 | +0.3 | 1535 |
| 90 | San Diego State | Pac-12 | -5.6 | -4.5 | -0.2 | +0.0 | -0.9 | 1439 |
| 91 | Ohio | Mid-American | -5.8 | -2.2 | -3.5 | -0.1 | +0.0 | 1510 |
| 92 | California | ACC | -6.1 | -2.4 | -1.0 | -1.2 | -1.5 | 1388 |
| 93 | Rutgers | Big Ten | -6.1 | +1.1 | -5.8 | +0.6 | -2.1 | 1341 |
| 94 | Washington State | Pac-12 | -6.2 | -4.2 | -0.1 | -0.6 | -1.2 | 1409 |
| 95 | Fresno State | Pac-12 | -6.2 | -1.9 | -3.4 | -0.2 | -0.7 | 1454 |
| 96 | Western Michigan | Mid-American | -6.3 | -3.3 | -4.0 | +0.6 | +0.5 | 1546 |
| 97 | Louisiana | Sun Belt | -6.9 | -2.3 | -4.9 | -0.0 | +0.3 | 1536 |
| 98 | Boston College | ACC | -7.0 | -3.9 | -1.9 | -0.5 | -0.7 | 1454 |
| 99 | Tulane | American Athletic | -7.3 | -4.2 | -2.5 | -0.1 | -0.5 | 1465 |
| 100 | Delaware | Conference USA | -7.3 | +0.7 | -6.6 | -0.0 | -1.4 | 1394 |
| 101 | South Alabama | Sun Belt | -7.9 | +1.5 | -9.0 | +0.2 | -0.6 | 1462 |
| 102 | Utah State | Pac-12 | -9.1 | -8.5 | +1.3 | -1.0 | -0.9 | 1434 |
| 103 | UAB | American Athletic | -10.3 | -9.1 | +0.0 | -0.2 | -1.0 | 1425 |
| 104 | Kennesaw State | Conference USA | -10.3 | -3.2 | -5.0 | -0.9 | -1.2 | 1412 |
| 105 | Marshall | Sun Belt | -10.3 | -5.2 | -4.1 | -0.3 | -0.8 | 1444 |
| 106 | Temple | American Athletic | -11.3 | -0.4 | -7.4 | -0.5 | -2.9 | 1271 |
| 107 | App State | Sun Belt | -11.4 | -6.0 | -2.7 | -1.1 | -1.6 | 1378 |
| 108 | Wyoming | Mountain West | -11.5 | -6.3 | -3.8 | -0.3 | -1.1 | 1419 |
| 109 | Arkansas State | Sun Belt | -11.7 | -4.1 | -6.1 | +0.0 | -1.5 | 1384 |
| 110 | Georgia State | Sun Belt | -12.1 | -1.2 | -8.5 | -0.5 | -1.9 | 1359 |
| 111 | Hawai'i | Mountain West | -12.2 | -6.0 | -5.1 | +1.3 | -2.3 | 1321 |
| 112 | Central Michigan | Mid-American | -12.4 | -6.1 | -5.1 | -0.1 | -1.1 | 1418 |
| 113 | Western Kentucky | Conference USA | -12.6 | -5.1 | -4.6 | -0.6 | -2.3 | 1321 |
| 114 | Nevada | Mountain West | -12.9 | -10.4 | -1.0 | +0.6 | -2.0 | 1348 |
| 115 | Old Dominion | Sun Belt | -12.9 | -12.2 | +3.2 | -1.7 | -2.3 | 1323 |
| 116 | Troy | Sun Belt | -13.2 | -9.2 | -0.0 | -1.2 | -2.8 | 1283 |
| 117 | Buffalo | Mid-American | -13.4 | -9.8 | -4.0 | +0.6 | -0.2 | 1495 |
| 118 | Colorado State | Pac-12 | -13.6 | +5.4 | -14.9 | -0.6 | -3.5 | 1225 |
| 119 | Coastal Carolina | Sun Belt | -14.1 | -7.1 | -4.9 | +0.1 | -2.2 | 1335 |
| 120 | Rice | American Athletic | -14.1 | -3.4 | -6.3 | -1.1 | -3.4 | 1238 |
| 121 | Middle Tennessee | Conference USA | -14.1 | -3.6 | -8.6 | +0.3 | -2.3 | 1326 |
| 122 | Florida International | Conference USA | -14.1 | -8.7 | -2.1 | -1.2 | -2.2 | 1327 |
| 123 | San José State | Mountain West | -14.9 | -8.9 | -2.9 | -0.2 | -2.9 | 1274 |
| 124 | Southern Miss | Sun Belt | -17.0 | -8.7 | -5.0 | -1.3 | -2.0 | 1350 |
| 125 | New Mexico State | Conference USA | -18.2 | -7.5 | -5.1 | -1.7 | -4.0 | 1188 |
| 126 | Missouri State | Conference USA | -18.2 | -5.2 | -9.1 | -1.0 | -3.0 | 1265 |
| 127 | Bowling Green | Mid-American | -18.6 | -12.9 | -2.3 | -0.2 | -3.2 | 1250 |
| 128 | UL Monroe | Sun Belt | -18.6 | -6.6 | -6.6 | -1.1 | -4.3 | 1165 |
| 129 | Massachusetts | Mid-American | -19.0 | -10.2 | -5.1 | -0.4 | -3.4 | 1237 |
| 130 | Eastern Michigan | Mid-American | -19.2 | -8.2 | -7.7 | -0.7 | -2.6 | 1296 |
| 131 | Charlotte | American Athletic | -20.7 | -8.3 | -7.8 | -0.4 | -4.2 | 1173 |
| 132 | Northern Illinois | Mountain West | -21.4 | -5.3 | -9.9 | -1.3 | -4.8 | 1122 |
| 133 | Ball State | Mid-American | -21.8 | -7.9 | -9.4 | -0.6 | -3.9 | 1194 |
| 134 | Sacramento State | Mid-American | -21.9 | -11.1 | -5.9 | -0.2 | -4.7 | 1128 |
| 135 | Sam Houston | Conference USA | -22.2 | -13.7 | -2.1 | -1.3 | -5.2 | 1089 |
| 136 | Kent State | Mid-American | -22.6 | -10.7 | -6.9 | -0.9 | -4.0 | 1186 |
| 137 | UTEP | Mountain West | -24.3 | -11.2 | -6.4 | -1.2 | -5.5 | 1062 |
| 138 | Akron | Mid-American | -24.5 | -10.1 | -9.5 | -0.9 | -4.0 | 1189 |

## Current model fit

- Fitted on 4521 games from seasons 2022–2026.
- Home field on top of the ratings: 3.3 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.0 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 82% for the total.
