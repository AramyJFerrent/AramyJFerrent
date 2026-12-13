# College football score predictions

Updated Sun Dec 13, 2026 01:06 AM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/15 5:30 PM | Kennesaw State vs Tulsa | Kennesaw State 24, Tulsa 31 | Tulsa 67% | Kennesaw State +205 / Tulsa -205 | 23.4 – 30.4 | 10–37 / 17–45 | Tulsa -11.1 / Tulsa -6.5 | 55.4 / 53.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/15 9:00 PM | Buffalo vs North Texas | Buffalo 24, North Texas 34 | North Texas 78% | Buffalo +355 / North Texas -355 | 22.9 – 34.8 | 10–37 / 20–50 | North Texas -13.3 / North Texas -11.8 | 58.6 / 57.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/16 7:30 PM | South Alabama vs Fresno State | South Alabama 28, Fresno State 31 | Fresno State 61% | South Alabama +155 / Fresno State -155 | 26.1 – 30.0 | 13–41 / 16–45 | Fresno State -3.1 / Fresno State -4.0 | 57.8 / 55.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 12/18 11:00 AM | UConn @ Florida Atlantic | UConn 34, Florida Atlantic 31 | UConn 56% | UConn -125 / Florida Atlantic +125 | 33.9 – 31.9 | 20–49 / 17–47 | Florida Atlantic -4.7 / UConn -2.8 | 67.4 / 65.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) |  |
| Fri 12/18 2:30 PM | Cincinnati vs Alabama | Cincinnati 20, Alabama 34 | Alabama 83% | Cincinnati +480 / Alabama -480 | 20.5 – 34.5 | 7–34 / 20–49 | Alabama -16.8 / Alabama -13.8 | 57.1 / 54.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Fri 12/18 8:00 PM | Indiana @ BYU | Indiana 21, BYU 24 | BYU 52% | Indiana +110 / BYU -110 | 21.4 – 22.4 | 9–35 / 10–36 | Indiana -4.5 / BYU -1.5 | 44.0 / 43.8 | no edge | no edge | no edge |  |
| Sat 12/19 12:00 PM | Iowa @ Tennessee | Iowa 17, Tennessee 20 | Tennessee 63% | Iowa +165 / Tennessee -165 | 16.5 – 20.8 | 6–28 / 7–34 | Tennessee -6.8 / Tennessee -4.0 | 40.2 / 36.8 | no edge | no edge | no edge |  |
| Sat 12/19 3:30 PM | Boise State @ Texas | Boise State 14, Texas 35 | Texas 92% | Boise State +1125 / Texas -1125 | 15.4 – 35.8 | 3–27 / 21–52 | Texas -19.6 / Texas -20.5 | 50.6 / 51.5 | no edge | no edge | no edge |  |
| Sat 12/19 7:30 PM | Texas Tech @ Miami | Texas Tech 27, Miami 34 | Miami 66% | Texas Tech +200 / Miami -200 | 28.0 – 34.8 | 14–42 / 20–49 | Miami -4.4 / Miami -7.0 | 55.1 / 64.5 | no edge | no edge | Under 64.5 (-110*): EV +4.1%, 55%, stake 1.1u | * price not posted; assumed -110 |
| Mon 12/21 11:00 AM | App State vs Middle Tennessee | App State 27, Middle Tennessee 24 | App State 60% | App State -150 / Middle Tennessee +150 | 28.4 – 24.4 | 14–42 / 10–38 | App State -1.2 / App State -4.2 | 53.2 / 52.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/21 2:30 PM | Western Michigan vs Texas State | Western Michigan 24, Texas State 34 | Texas State 80% | Western Michigan +395 / Texas State -395 | 22.8 – 34.8 | 10–36 / 20–49 | Texas State -7.2 / Texas State -12.5 | 62.9 / 56.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 1:30 PM | Delaware vs Miami (OH) | Delaware 31, Miami (OH) 28 | Delaware 56% | Delaware -125 / Miami (OH) +125 | 28.8 – 26.6 | 14–43 / 13–41 | Miami (OH) -2.6 / Delaware -2.8 | 55.1 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 5:00 PM | Toledo vs Georgia Southern | Toledo 24, Georgia Southern 31 | Georgia Southern 68% | Toledo +210 / Georgia Southern -210 | 22.2 – 28.9 | 10–35 / 15–44 | Toledo -0.4 / Georgia Southern -7.5 | 50.2 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/22 8:30 PM | Arizona State vs Washington | Arizona State 24, Washington 27 | Washington 65% | Arizona State +180 / Washington -180 | 22.0 – 27.7 | 10–35 / 14–42 | Washington -7.4 / Washington -5.5 | 49.7 / 49.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 2:00 PM | Louisiana vs Jacksonville State | Louisiana 27, Jacksonville State 24 | Louisiana 54% | Louisiana -120 / Jacksonville State +120 | 26.4 – 24.6 | 13–41 / 10–38 | Jacksonville State -4.3 / Louisiana -2.5 | 52.1 / 50.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 5:30 PM | UTSA vs Air Force | UTSA 24, Air Force 31 | Air Force 67% | UTSA +205 / Air Force -205 | 23.8 – 30.2 | 10–38 / 16–45 | UTSA -6.1 / Air Force -7.8 | 56.7 / 53.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 7:30 PM | Stanford vs Oregon State | Stanford 31, Oregon State 34 | Oregon State 56% | Stanford +130 / Oregon State -130 | 31.2 – 33.7 | 17–45 / 20–49 | Oregon State -4.6 / Oregon State -2.2 | 61.7 / 65.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 9:00 PM | Liberty vs New Mexico | Liberty 24, New Mexico 21 | Liberty 58% | Liberty -135 / New Mexico +135 | 22.8 – 20.0 | 10–36 / 7–33 | Liberty -0.8 / Liberty -3.0 | 47.5 / 41.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 2:30 PM | Wyoming vs Tulane | Wyoming 24, Tulane 21 | Wyoming 54% | Wyoming -120 / Tulane +120 | 23.9 – 22.1 | 10–38 / 10–35 | Tulane -4.5 / Wyoming -2.5 | 48.3 / 45.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 7:00 PM | San Diego State vs UNLV | San Diego State 24, UNLV 27 | UNLV 56% | San Diego State +125 / UNLV -125 | 24.7 – 26.8 | 12–38 / 14–41 | UNLV -0.8 / UNLV -2.2 | 51.4 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 12:00 PM | Virginia vs Northwestern | Virginia 21, Northwestern 24 | Northwestern 55% | Virginia +120 / Northwestern -120 | 21.0 – 22.8 | 9–34 / 10–37 | Northwestern -4.4 / Northwestern -1.5 | 50.1 / 42.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 2:00 PM | James Madison vs Pittsburgh | James Madison 27, Pittsburgh 24 | James Madison 59% | James Madison -145 / Pittsburgh +145 | 27.2 – 23.8 | 14–42 / 10–38 | James Madison -2.5 / James Madison -3.5 | 48.9 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 3:30 PM | Illinois vs North Carolina | Illinois 21, North Carolina 28 | North Carolina 65% | Illinois +185 / North Carolina -185 | 21.6 – 27.5 | 10–35 / 14–42 | Illinois -0.3 / North Carolina -6.5 | 55.5 / 47.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 5:30 PM | Marshall vs Central Michigan | Marshall 27, Central Michigan 24 | Marshall 57% | Marshall -135 / Central Michigan +135 | 26.0 – 23.1 | 13–41 / 10–37 | Marshall -1.3 / Marshall -3.0 | 50.6 / 48.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 7:30 PM | Minnesota vs UCF | Minnesota 21, UCF 24 | UCF 59% | Minnesota +145 / UCF -145 | 19.5 – 22.7 | 7–32 / 10–36 | UCF -0.4 / UCF -3.5 | 46.0 / 41.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 27 | Virginia Tech 59% | Army +140 / Virginia Tech -140 | 23.9 – 27.3 | 10–38 / 14–41 | Virginia Tech -2.4 / Virginia Tech -3.5 | 54.9 / 50.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 27 | Arizona 62% | Duke +165 / Arizona -165 | 23.4 – 28.1 | 10–37 / 14–42 | Arizona -6.6 / Arizona -4.5 | 52.9 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 81% | East Carolina +425 / South Carolina -425 | 16.9 – 29.2 | 6–30 / 14–44 | South Carolina -14.5 / South Carolina -12.0 | 49.1 / 45.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 901 | 11.72 | 12.14 | 8.48 | 77.9% | 0.153 | 81.9% |
| Model only (before blending) | 901 | 12.31 | 12.52 | 8.74 | 75.6% | – | – |
| Betting line when predicted | 899 | 11.71 | 12.09 | 8.48 | 78.0% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin of an FBS game by about 12.5 points.

501 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 15 | 3-12-0 | 5.2 | -0.06 | -1.1% | +4.9% |
| Total | 14 | 7-7-0 | 20.1 | -2.31 | -11.5% | +6.7% |

14 of these edges were priced at an assumed -110 (price not posted).

Every edge logged before kickoff at the stake and price logged with it (backfilled games, and edges logged before edges were priced from the final prediction, are not included). Units are 1% of the bankroll; ROI is units won per unit staked, pushes returning the stake, and expected ROI is what the edges' EVs promised.

### Week 14 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| Jacksonville State @ Liberty | 21–31 | 20–17 | 22% | yes |
| Louisiana Tech @ Georgia Southern | 24–27 | 17–41 | 59% | yes |
| Texas Tech vs Utah | 28–31 | 33–34 | 54% | yes |
| San Diego State @ Boise State | 21–38 | 17–28 | 87% | yes |
| North Dakota State @ New Mexico | 17–24 | 27–30 | 76% | no |
| Wake Forest vs Miami | 28–31 | 34–31 | 43% | yes |
| Toledo vs Buffalo | 27–20 | 17–16 | 71% | yes |
| Texas vs Georgia | 17–24 | 17–34 | 71% | yes |
| North Texas @ UTSA | 28–31 | 38–39 | 61% | yes |
| UCLA vs Indiana | 14–28 | 21–31 | 83% | yes |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +29.9 | +10.0 | +12.5 | +1.1 | +6.3 | 1993 |
| 2 | Notre Dame | FBS Independents | +26.1 | +9.7 | +10.1 | +1.1 | +5.2 | 1910 |
| 3 | Ohio State | Big Ten | +24.3 | +11.8 | +8.1 | +0.4 | +3.9 | 1806 |
| 4 | Utah | Big 12 | +24.0 | +12.5 | +6.1 | +0.3 | +5.1 | 1900 |
| 5 | Wake Forest | ACC | +23.3 | +9.1 | +9.0 | +0.9 | +4.3 | 1838 |
| 6 | LSU | SEC | +22.9 | +7.6 | +13.1 | -0.2 | +2.5 | 1701 |
| 7 | Miami | ACC | +22.7 | +14.8 | +3.2 | +0.1 | +4.6 | 1864 |
| 8 | Indiana | Big Ten | +21.8 | +5.0 | +10.4 | +0.9 | +5.4 | 1929 |
| 9 | Texas | SEC | +20.8 | +2.4 | +12.8 | +1.3 | +4.4 | 1845 |
| 10 | Oregon | Big Ten | +20.7 | +6.9 | +9.4 | +0.8 | +3.6 | 1787 |
| 11 | Alabama | SEC | +20.6 | +8.1 | +8.4 | +0.5 | +3.5 | 1782 |
| 12 | Texas Tech | Big 12 | +20.3 | +3.2 | +11.0 | +2.1 | +4.0 | 1819 |
| 13 | Tennessee | SEC | +19.6 | +1.9 | +12.0 | +1.6 | +4.1 | 1822 |
| 14 | Oklahoma | SEC | +19.5 | +3.0 | +12.7 | +0.8 | +3.0 | 1740 |
| 15 | Ole Miss | SEC | +18.2 | +10.8 | +3.8 | +0.6 | +3.0 | 1740 |
| 16 | Iowa | Big Ten | +17.4 | +2.4 | +9.8 | +0.9 | +4.2 | 1833 |
| 17 | Louisville | ACC | +16.4 | +8.1 | +5.3 | +0.5 | +2.5 | 1702 |
| 18 | USC | Big Ten | +16.2 | +11.2 | +1.2 | +0.2 | +3.6 | 1790 |
| 19 | Auburn | SEC | +15.7 | +6.8 | +6.3 | +0.6 | +2.0 | 1665 |
| 20 | UCLA | Big Ten | +14.4 | +2.9 | +9.2 | +0.6 | +1.7 | 1638 |
| 21 | BYU | Big 12 | +13.6 | +4.7 | +4.5 | +0.7 | +3.6 | 1785 |
| 22 | Missouri | SEC | +13.1 | +4.8 | +5.9 | +0.3 | +2.1 | 1670 |
| 23 | Florida | SEC | +13.0 | +5.1 | +5.6 | +0.7 | +1.6 | 1636 |
| 24 | Arizona | Big 12 | +12.7 | +5.9 | +3.8 | +0.1 | +3.0 | 1739 |
| 25 | Penn State | Big Ten | +12.5 | +4.5 | +5.9 | +0.2 | +1.8 | 1649 |
| 26 | Nebraska | Big Ten | +12.4 | +4.4 | +6.4 | +0.4 | +1.3 | 1605 |
| 27 | Washington | Big Ten | +11.7 | +3.8 | +4.7 | +0.2 | +3.1 | 1746 |
| 28 | Wisconsin | Big Ten | +10.6 | +1.1 | +7.4 | +0.5 | +1.6 | 1634 |
| 29 | Michigan | Big Ten | +9.9 | +0.8 | +8.1 | -0.0 | +1.0 | 1586 |
| 30 | Oklahoma State | Big 12 | +9.8 | +9.1 | -0.2 | +0.2 | +0.8 | 1570 |
| 31 | Northwestern | Big Ten | +9.7 | +5.7 | +2.1 | +0.6 | +1.2 | 1604 |
| 32 | Houston | Big 12 | +9.6 | +8.8 | -1.3 | +0.3 | +1.8 | 1648 |
| 33 | Baylor | Big 12 | +9.6 | +1.0 | +7.0 | +0.8 | +0.8 | 1569 |
| 34 | SMU | ACC | +8.6 | +6.1 | +1.0 | +0.2 | +1.4 | 1613 |
| 35 | South Carolina | SEC | +8.3 | +4.0 | +3.0 | +0.5 | +0.8 | 1570 |
| 36 | Kansas | Big 12 | +7.8 | +4.9 | +3.3 | -0.1 | -0.4 | 1478 |
| 37 | Texas A&M | SEC | +7.7 | -0.8 | +8.0 | +0.3 | +0.2 | 1522 |
| 38 | Iowa State | Big 12 | +7.5 | +5.4 | +0.8 | +0.9 | +0.4 | 1538 |
| 39 | Kentucky | SEC | +7.0 | +2.5 | +2.9 | +0.6 | +1.1 | 1597 |
| 40 | Colorado | Big 12 | +6.1 | +2.9 | +4.1 | -0.4 | -0.6 | 1464 |
| 41 | Boise State | Pac-12 | +6.0 | +6.4 | -3.3 | +0.3 | +2.7 | 1717 |
| 42 | Virginia | ACC | +5.9 | -0.3 | +5.0 | +0.0 | +1.2 | 1601 |
| 43 | Clemson | ACC | +5.9 | -5.2 | +8.7 | +0.8 | +1.5 | 1626 |
| 44 | Duke | ACC | +5.8 | +2.6 | +1.4 | +0.4 | +1.4 | 1618 |
| 45 | Mississippi State | SEC | +5.0 | +2.0 | +3.6 | +0.2 | -0.9 | 1438 |
| 46 | Arizona State | Big 12 | +4.5 | +0.6 | +3.3 | +0.1 | +0.5 | 1549 |
| 47 | Kansas State | Big 12 | +4.2 | +3.3 | +2.0 | +0.2 | -1.4 | 1398 |
| 48 | Cincinnati | Big 12 | +4.1 | +8.9 | -5.1 | +0.2 | +0.0 | 1512 |
| 49 | Illinois | Big Ten | +3.7 | +4.5 | -1.8 | +0.4 | +0.6 | 1553 |
| 50 | North Carolina | ACC | +3.7 | +3.3 | -0.3 | +0.2 | +0.5 | 1550 |
| 51 | Vanderbilt | SEC | +3.6 | +1.5 | +1.4 | +0.8 | -0.2 | 1496 |
| 52 | TCU | Big 12 | +3.5 | -2.3 | +5.3 | -0.3 | +0.8 | 1567 |
| 53 | Maryland | Big Ten | +3.1 | +1.1 | +3.2 | +0.3 | -1.5 | 1396 |
| 54 | UCF | Big 12 | +2.6 | +2.6 | +0.9 | -0.2 | -0.7 | 1454 |
| 55 | NC State | ACC | +2.3 | +4.9 | -1.4 | -0.8 | -0.3 | 1482 |
| 56 | James Madison | Sun Belt | +2.3 | +0.3 | +0.1 | +0.2 | +1.7 | 1639 |
| 57 | North Texas | American Athletic | +2.1 | +6.7 | -4.9 | -0.7 | +1.0 | 1587 |
| 58 | Florida State | ACC | +2.0 | +3.2 | +0.1 | -0.5 | -0.8 | 1445 |
| 59 | Texas State | Pac-12 | +1.8 | +7.6 | -5.8 | -0.9 | +0.9 | 1580 |
| 60 | Oregon State | Pac-12 | +1.8 | +4.9 | -3.2 | +0.0 | +0.2 | 1521 |
| 61 | Arkansas | SEC | +1.8 | +1.2 | +1.2 | -0.4 | -0.2 | 1496 |
| 62 | UTSA | American Athletic | +1.7 | +1.2 | -1.5 | -0.2 | +2.1 | 1672 |
| 63 | Liberty | Conference USA | +1.5 | +2.6 | -1.9 | -0.1 | +0.9 | 1575 |
| 64 | Tulsa | American Athletic | +1.3 | +0.4 | +1.7 | -0.7 | -0.1 | 1504 |
| 65 | Minnesota | Big Ten | +1.0 | -3.2 | +3.5 | +0.9 | -0.2 | 1496 |
| 66 | New Mexico | Mountain West | +0.6 | -3.4 | +2.0 | +0.1 | +1.9 | 1657 |
| 67 | Memphis | American Athletic | +0.1 | +3.6 | -3.6 | -0.7 | +0.7 | 1561 |
| 68 | Syracuse | ACC | -0.1 | +1.2 | +1.1 | -0.9 | -1.6 | 1386 |
| 69 | UConn | FBS Independents | -0.5 | +3.0 | -4.1 | -0.1 | +0.6 | 1558 |
| 70 | Pittsburgh | ACC | -0.6 | -5.3 | +5.1 | +0.6 | -1.0 | 1434 |
| 71 | Florida Atlantic | American Athletic | -0.9 | +3.7 | -6.6 | +1.2 | +0.9 | 1577 |
| 72 | Virginia Tech | ACC | -1.0 | -0.0 | +0.4 | -0.3 | -1.0 | 1429 |
| 73 | Toledo | Mid-American | -1.1 | -3.9 | +1.9 | -0.3 | +1.3 | 1607 |
| 74 | Georgia Southern | Sun Belt | -1.2 | -0.5 | -2.3 | -0.6 | +2.3 | 1683 |
| 75 | Navy | American Athletic | -1.3 | +3.9 | -5.0 | -0.4 | +0.2 | 1523 |
| 76 | West Virginia | Big 12 | -1.8 | +4.8 | -5.3 | -0.1 | -1.2 | 1413 |
| 77 | Louisiana Tech | Sun Belt | -2.0 | -2.7 | +1.0 | -0.7 | +0.3 | 1534 |
| 78 | Michigan State | Big Ten | -2.5 | -3.0 | +1.3 | +0.0 | -0.7 | 1451 |
| 79 | North Dakota State | Mountain West | -2.6 | -6.1 | +3.1 | +0.9 | -0.5 | 1469 |
| 80 | South Florida | American Athletic | -2.8 | -1.1 | -2.1 | +0.2 | +0.1 | 1514 |
| 81 | Jacksonville State | Conference USA | -2.9 | -0.8 | -2.8 | +0.3 | +0.4 | 1538 |
| 82 | Stanford | ACC | -3.0 | +0.4 | -4.2 | +0.2 | +0.6 | 1552 |
| 83 | Purdue | Big Ten | -3.1 | +2.2 | -3.9 | +0.6 | -2.1 | 1349 |
| 84 | Army | American Athletic | -3.9 | +3.3 | -7.5 | +0.2 | +0.1 | 1517 |
| 85 | UNLV | Mountain West | -4.5 | -2.0 | -3.6 | +0.4 | +0.7 | 1561 |
| 86 | Air Force | Mountain West | -4.6 | +2.4 | -7.0 | +0.1 | +0.0 | 1510 |
| 87 | East Carolina | American Athletic | -4.6 | -7.2 | +3.9 | -1.1 | -0.3 | 1487 |
| 88 | Miami (OH) | Mid-American | -4.7 | -3.3 | -2.3 | +0.6 | +0.3 | 1535 |
| 89 | San Diego State | Pac-12 | -5.0 | -4.3 | +0.1 | +0.1 | -0.9 | 1439 |
| 90 | Ohio | Mid-American | -5.3 | -1.8 | -3.3 | -0.2 | +0.0 | 1510 |
| 91 | Georgia Tech | ACC | -5.4 | +0.6 | -4.7 | -0.3 | -0.9 | 1437 |
| 92 | Fresno State | Pac-12 | -5.6 | -1.5 | -3.3 | -0.2 | -0.7 | 1454 |
| 93 | Washington State | Pac-12 | -6.0 | -4.1 | +0.1 | -0.7 | -1.3 | 1409 |
| 94 | Rutgers | Big Ten | -6.2 | +1.3 | -5.9 | +0.5 | -2.2 | 1341 |
| 95 | California | ACC | -6.2 | -2.2 | -1.5 | -1.0 | -1.6 | 1388 |
| 96 | Tulane | American Athletic | -6.6 | -4.0 | -2.1 | +0.0 | -0.6 | 1465 |
| 97 | Delaware | Conference USA | -6.7 | +1.0 | -6.2 | +0.0 | -1.5 | 1394 |
| 98 | Western Michigan | Mid-American | -6.9 | -3.6 | -4.4 | +0.6 | +0.5 | 1546 |
| 99 | Louisiana | Sun Belt | -6.9 | -2.4 | -5.0 | +0.1 | +0.3 | 1536 |
| 100 | Boston College | ACC | -7.2 | -4.0 | -2.0 | -0.5 | -0.7 | 1454 |
| 101 | Utah State | Pac-12 | -8.3 | -8.1 | +1.9 | -1.1 | -1.0 | 1434 |
| 102 | UAB | American Athletic | -9.1 | -8.3 | +0.5 | -0.2 | -1.1 | 1425 |
| 103 | South Alabama | Sun Belt | -9.1 | +0.9 | -9.6 | +0.3 | -0.6 | 1462 |
| 104 | Kennesaw State | Conference USA | -9.7 | -3.7 | -4.3 | -0.7 | -1.0 | 1434 |
| 105 | Marshall | Sun Belt | -10.1 | -5.4 | -3.8 | -0.1 | -0.8 | 1444 |
| 106 | Wyoming | Mountain West | -10.8 | -5.8 | -3.6 | -0.3 | -1.2 | 1419 |
| 107 | Temple | American Athletic | -10.9 | +0.1 | -7.5 | -0.5 | -3.1 | 1271 |
| 108 | App State | Sun Belt | -11.3 | -5.9 | -2.7 | -1.1 | -1.7 | 1378 |
| 109 | Central Michigan | Mid-American | -11.5 | -5.4 | -4.9 | -0.0 | -1.2 | 1418 |
| 110 | Arkansas State | Sun Belt | -11.5 | -3.5 | -6.4 | +0.1 | -1.6 | 1384 |
| 111 | Hawai'i | Mountain West | -11.8 | -5.7 | -5.0 | +1.4 | -2.4 | 1321 |
| 112 | Georgia State | Sun Belt | -12.4 | -1.4 | -8.6 | -0.4 | -1.9 | 1359 |
| 113 | Western Kentucky | Conference USA | -12.4 | -5.1 | -4.2 | -0.6 | -2.4 | 1321 |
| 114 | Buffalo | Mid-American | -12.5 | -9.2 | -4.0 | +0.5 | +0.2 | 1523 |
| 115 | Nevada | Mountain West | -12.6 | -10.4 | -0.8 | +0.8 | -2.1 | 1348 |
| 116 | Colorado State | Pac-12 | -13.2 | +6.1 | -15.1 | -0.6 | -3.7 | 1225 |
| 117 | Old Dominion | Sun Belt | -13.4 | -12.5 | +3.3 | -1.8 | -2.4 | 1323 |
| 118 | Rice | American Athletic | -13.8 | -3.2 | -6.1 | -1.0 | -3.5 | 1238 |
| 119 | Coastal Carolina | Sun Belt | -13.9 | -7.0 | -4.8 | +0.1 | -2.3 | 1335 |
| 120 | Middle Tennessee | Conference USA | -13.9 | -3.4 | -8.4 | +0.3 | -2.4 | 1326 |
| 121 | Florida International | Conference USA | -14.1 | -8.2 | -2.3 | -1.3 | -2.3 | 1327 |
| 122 | Troy | Sun Belt | -14.7 | -9.7 | -0.7 | -1.4 | -2.9 | 1283 |
| 123 | San José State | Mountain West | -15.0 | -9.1 | -2.5 | -0.4 | -3.0 | 1274 |
| 124 | Southern Miss | Sun Belt | -16.4 | -8.3 | -4.6 | -1.4 | -2.1 | 1350 |
| 125 | UL Monroe | Sun Belt | -17.4 | -5.7 | -6.1 | -1.1 | -4.4 | 1165 |
| 126 | New Mexico State | Conference USA | -17.8 | -6.8 | -5.2 | -1.7 | -4.2 | 1188 |
| 127 | Missouri State | Conference USA | -18.3 | -5.1 | -9.1 | -1.0 | -3.2 | 1265 |
| 128 | Bowling Green | Mid-American | -18.5 | -12.7 | -2.4 | -0.1 | -3.3 | 1250 |
| 129 | Massachusetts | Mid-American | -18.8 | -10.3 | -4.5 | -0.5 | -3.5 | 1237 |
| 130 | Eastern Michigan | Mid-American | -19.2 | -8.3 | -7.6 | -0.7 | -2.7 | 1296 |
| 131 | Northern Illinois | Mountain West | -19.8 | -4.6 | -8.9 | -1.3 | -5.0 | 1122 |
| 132 | Charlotte | American Athletic | -19.9 | -7.9 | -7.2 | -0.4 | -4.3 | 1173 |
| 133 | Ball State | Mid-American | -20.7 | -7.3 | -8.7 | -0.6 | -4.1 | 1194 |
| 134 | Sacramento State | Mid-American | -20.7 | -10.7 | -4.9 | -0.3 | -4.9 | 1128 |
| 135 | Sam Houston | Conference USA | -21.3 | -13.3 | -1.4 | -1.1 | -5.4 | 1089 |
| 136 | Kent State | Mid-American | -22.1 | -11.0 | -6.2 | -0.8 | -4.2 | 1186 |
| 137 | Akron | Mid-American | -23.2 | -9.4 | -8.9 | -0.8 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -23.9 | -11.0 | -5.9 | -1.2 | -5.8 | 1062 |

## Current model fit

- Fitted on 4518 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.8 points.
- Elo weight: 0.21 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 83% for the total.
