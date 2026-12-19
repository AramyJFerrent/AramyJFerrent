# College football score predictions

Updated Sat Dec 19, 2026 02:20 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 12/19 3:30 PM | Boise State @ Texas | Boise State 17, Texas 34 | Texas 90% | Boise State +940 / Texas -940 | 16.2 – 35.1 | 6–28 / 20–51 | Texas -19.9 / Texas -18.8 | 50.3 / 51.5 | no edge | no edge | no edge |  |
| Sat 12/19 7:30 PM | Texas Tech @ Miami | Texas Tech 24, Miami 31 | Miami 69% | Texas Tech +220 / Miami -220 | 26.3 – 33.8 | 13–41 / 20–49 | Miami -5.2 / Miami -7.8 | 54.6 / 61.2 | no edge | no edge | no edge |  |
| Mon 12/21 11:00 AM | App State vs Middle Tennessee | App State 31, Middle Tennessee 24 | App State 67% | App State -200 / Middle Tennessee +200 | 29.1 – 22.6 | 14–44 / 10–36 | App State -1.9 / App State -7.0 | 52.9 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/21 2:30 PM | Western Michigan vs Texas State | Western Michigan 21, Texas State 35 | Texas State 80% | Western Michigan +400 / Texas State -400 | 22.3 – 35.2 | 10–35 / 20–51 | Texas State -5.2 / Texas State -13.8 | 62.8 / 56.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 1:30 PM | Delaware vs Miami (OH) | Delaware 27, Miami (OH) 24 | Delaware 56% | Delaware -130 / Miami (OH) +130 | 28.9 – 26.4 | 14–43 / 13–41 | Miami (OH) -2.4 / Delaware -3.0 | 54.8 / 55.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/22 5:00 PM | Toledo vs Georgia Southern | Toledo 24, Georgia Southern 31 | Georgia Southern 74% | Toledo +290 / Georgia Southern -290 | 21.6 – 31.4 | 10–35 / 17–46 | Georgia Southern -0.2 / Georgia Southern -10.8 | 50.2 / 53.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## 2026 Bowls and playoff

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tue 12/22 8:30 PM | Arizona State vs Washington | Arizona State 21, Washington 28 | Washington 73% | Arizona State +270 / Washington -270 | 20.2 – 29.4 | 7–34 / 14–44 | Washington -6.6 / Washington -9.5 | 49.7 / 49.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 2:00 PM | Louisiana vs Jacksonville State | Louisiana 27, Jacksonville State 24 | Louisiana 57% | Louisiana -130 / Jacksonville State +130 | 25.7 – 23.3 | 13–40 / 10–37 | Jacksonville State -4.0 / Louisiana -3.0 | 51.5 / 48.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 5:30 PM | UTSA vs Air Force | UTSA 24, Air Force 31 | Air Force 70% | UTSA +230 / Air Force -230 | 23.4 – 31.5 | 10–38 / 17–46 | UTSA -6.3 / Air Force -9.5 | 56.9 / 54.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 7:30 PM | Stanford vs Oregon State | Stanford 31, Oregon State 34 | Oregon State 55% | Stanford +120 / Oregon State -120 | 31.2 – 32.9 | 17–45 / 19–48 | Oregon State -6.4 / Oregon State -1.2 | 61.3 / 64.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Wed 12/23 9:00 PM | Liberty vs New Mexico | Liberty 24, New Mexico 21 | Liberty 59% | Liberty -140 / New Mexico +140 | 23.7 – 20.5 | 10–37 / 7–34 | Liberty -2.5 / Liberty -3.2 | 47.7 / 43.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 2:30 PM | Wyoming vs Tulane | Wyoming 24, Tulane 21 | Wyoming 55% | Wyoming -120 / Tulane +120 | 23.9 – 22.1 | 10–38 / 10–35 | Tulane -4.8 / Wyoming -2.5 | 47.9 / 45.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Thu 12/24 7:00 PM | San Diego State vs UNLV | San Diego State 24, UNLV 27 | UNLV 55% | San Diego State +125 / UNLV -125 | 24.6 – 26.6 | 12–38 / 13–41 | PK / UNLV -2.2 | 51.2 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 12:00 PM | Virginia vs Northwestern | Virginia 21, Northwestern 24 | Northwestern 57% | Virginia +130 / Northwestern -130 | 21.0 – 23.5 | 9–34 / 10–37 | Northwestern -1.8 / Northwestern -2.5 | 50.3 / 43.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 2:00 PM | James Madison vs Pittsburgh | James Madison 27, Pittsburgh 24 | James Madison 64% | James Madison -180 / Pittsburgh +180 | 28.1 – 23.0 | 14–42 / 10–37 | James Madison -4.0 / James Madison -5.2 | 49.0 / 51.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 3:30 PM | Illinois vs North Carolina | Illinois 21, North Carolina 28 | North Carolina 65% | Illinois +185 / North Carolina -185 | 21.7 – 27.6 | 10–35 / 14–42 | North Carolina -0.3 / North Carolina -6.5 | 56.1 / 47.8 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 5:30 PM | Marshall vs Central Michigan | Marshall 27, Central Michigan 24 | Marshall 59% | Marshall -140 / Central Michigan +140 | 25.8 – 22.3 | 13–40 / 10–36 | Marshall -0.7 / Marshall -3.8 | 50.9 / 47.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Sat 12/26 7:30 PM | Minnesota vs UCF | Minnesota 21, UCF 24 | UCF 58% | Minnesota +140 / UCF -140 | 19.7 – 22.6 | 7–31 / 10–36 | UCF -1.4 / UCF -3.0 | 45.9 / 41.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 2:00 PM | Army vs Virginia Tech | Army 24, Virginia Tech 27 | Virginia Tech 57% | Army +135 / Virginia Tech -135 | 23.9 – 26.5 | 10–38 / 13–41 | Virginia Tech -3.9 / Virginia Tech -2.5 | 54.9 / 49.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Mon 12/28 5:00 PM | Duke vs Arizona | Duke 24, Arizona 27 | Arizona 63% | Duke +170 / Arizona -170 | 23.2 – 28.4 | 10–37 / 14–43 | Arizona -7.9 / Arizona -5.0 | 53.4 / 51.2 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |
| Tue 12/29 2:00 PM | East Carolina vs South Carolina | East Carolina 17, South Carolina 31 | South Carolina 84% | East Carolina +545 / South Carolina -545 | 16.3 – 30.6 | 6–28 / 17–45 | South Carolina -13.2 / South Carolina -14.5 | 49.2 / 46.5 | none in bowls (opt-outs) | none in bowls (opt-outs) | none in bowls (opt-outs) | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 908 | 11.72 | 12.12 | 8.48 | 77.9% | 0.153 | 82.0% |
| Model only (before blending) | 908 | 12.30 | 12.50 | 8.72 | 75.4% | – | – |
| Betting line when predicted | 906 | 11.71 | 12.08 | 8.47 | 77.9% | – | – |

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
| UConn @ Florida Atlantic | 34–31 | 42–17 | 53% | no |
| Cincinnati vs Alabama | 20–34 | 27–37 | 82% | yes |
| Indiana @ BYU | 24–21 | 21–31 | 46% | yes |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +30.0 | +10.4 | +12.6 | +0.9 | +6.1 | 1993 |
| 2 | Notre Dame | FBS Independents | +27.2 | +10.9 | +11.5 | -0.2 | +5.0 | 1910 |
| 3 | Utah | Big 12 | +23.9 | +12.5 | +6.1 | +0.4 | +4.9 | 1900 |
| 4 | Ohio State | Big Ten | +23.9 | +11.5 | +8.5 | +0.1 | +3.7 | 1806 |
| 5 | Miami | ACC | +23.4 | +15.1 | +3.9 | -0.1 | +4.5 | 1864 |
| 6 | LSU | SEC | +23.4 | +8.3 | +12.8 | -0.2 | +2.4 | 1701 |
| 7 | Wake Forest | ACC | +23.1 | +9.7 | +8.9 | +0.4 | +4.1 | 1838 |
| 8 | Indiana | Big Ten | +21.9 | +7.0 | +9.9 | +0.3 | +4.7 | 1882 |
| 9 | Texas | SEC | +21.8 | +3.1 | +13.3 | +1.1 | +4.2 | 1845 |
| 10 | Alabama | SEC | +21.0 | +8.0 | +8.3 | +1.1 | +3.6 | 1793 |
| 11 | Oregon | Big Ten | +20.8 | +7.1 | +9.7 | +0.5 | +3.5 | 1787 |
| 12 | Texas Tech | Big 12 | +20.1 | +3.0 | +11.3 | +2.0 | +3.9 | 1819 |
| 13 | Tennessee | SEC | +20.0 | +3.1 | +12.2 | +0.9 | +3.9 | 1822 |
| 14 | Oklahoma | SEC | +18.8 | +2.6 | +12.5 | +0.8 | +2.9 | 1740 |
| 15 | Ole Miss | SEC | +17.9 | +10.5 | +3.9 | +0.6 | +2.9 | 1740 |
| 16 | BYU | Big 12 | +17.4 | +6.9 | +5.9 | +0.5 | +4.1 | 1832 |
| 17 | Iowa | Big Ten | +17.0 | +2.5 | +9.5 | +0.9 | +4.1 | 1833 |
| 18 | Louisville | ACC | +16.5 | +8.1 | +5.7 | +0.2 | +2.4 | 1702 |
| 19 | Auburn | SEC | +16.1 | +6.8 | +6.7 | +0.6 | +2.0 | 1665 |
| 20 | USC | Big Ten | +15.2 | +11.0 | +0.7 | -0.1 | +3.5 | 1790 |
| 21 | UCLA | Big Ten | +14.2 | +3.0 | +9.2 | +0.4 | +1.6 | 1638 |
| 22 | Arizona | Big 12 | +13.3 | +6.1 | +3.8 | +0.5 | +2.9 | 1739 |
| 23 | Florida | SEC | +13.0 | +5.3 | +5.4 | +0.7 | +1.6 | 1636 |
| 24 | Missouri | SEC | +12.7 | +4.4 | +6.1 | +0.1 | +2.0 | 1670 |
| 25 | Penn State | Big Ten | +12.4 | +4.6 | +6.2 | -0.1 | +1.8 | 1649 |
| 26 | Nebraska | Big Ten | +12.4 | +4.7 | +6.7 | -0.2 | +1.2 | 1605 |
| 27 | Washington | Big Ten | +12.2 | +4.3 | +5.0 | +0.0 | +3.0 | 1746 |
| 28 | Wisconsin | Big Ten | +10.4 | +1.2 | +7.2 | +0.5 | +1.6 | 1634 |
| 29 | Houston | Big 12 | +10.3 | +9.0 | -1.0 | +0.5 | +1.7 | 1648 |
| 30 | Northwestern | Big Ten | +9.6 | +5.8 | +2.4 | +0.2 | +1.2 | 1604 |
| 31 | Oklahoma State | Big 12 | +9.6 | +9.0 | -0.3 | +0.2 | +0.8 | 1570 |
| 32 | Michigan | Big Ten | +9.6 | +0.7 | +8.3 | -0.4 | +1.0 | 1586 |
| 33 | Iowa State | Big 12 | +8.4 | +5.7 | +1.7 | +0.7 | +0.4 | 1538 |
| 34 | Texas A&M | SEC | +8.0 | -0.8 | +8.1 | +0.6 | +0.2 | 1522 |
| 35 | SMU | ACC | +7.9 | +5.7 | +0.9 | -0.0 | +1.3 | 1613 |
| 36 | Baylor | Big 12 | +7.9 | +0.3 | +6.2 | +0.6 | +0.8 | 1569 |
| 37 | Virginia | ACC | +7.9 | +0.8 | +5.6 | +0.2 | +1.2 | 1601 |
| 38 | Kansas | Big 12 | +7.4 | +4.8 | +3.0 | +0.0 | -0.4 | 1478 |
| 39 | Kentucky | SEC | +7.1 | +2.6 | +2.8 | +0.6 | +1.1 | 1597 |
| 40 | Boise State | Pac-12 | +7.0 | +6.8 | -2.3 | -0.1 | +2.6 | 1717 |
| 41 | Colorado | Big 12 | +6.7 | +3.3 | +4.2 | -0.3 | -0.6 | 1464 |
| 42 | South Carolina | SEC | +6.7 | +3.2 | +2.1 | +0.5 | +0.8 | 1570 |
| 43 | Duke | ACC | +5.9 | +3.1 | +1.3 | +0.1 | +1.4 | 1618 |
| 44 | Clemson | ACC | +5.8 | -5.1 | +8.7 | +0.8 | +1.5 | 1626 |
| 45 | Arizona State | Big 12 | +5.4 | +0.9 | +3.8 | +0.2 | +0.5 | 1549 |
| 46 | TCU | Big 12 | +4.9 | -1.1 | +5.5 | -0.3 | +0.7 | 1567 |
| 47 | North Carolina | ACC | +4.4 | +4.3 | -0.2 | -0.2 | +0.5 | 1550 |
| 48 | Cincinnati | Big 12 | +4.2 | +9.1 | -5.0 | +0.1 | -0.1 | 1501 |
| 49 | Kansas State | Big 12 | +4.2 | +3.0 | +2.2 | +0.4 | -1.4 | 1398 |
| 50 | Illinois | Big Ten | +3.8 | +4.7 | -1.7 | +0.2 | +0.6 | 1553 |
| 51 | Mississippi State | SEC | +3.5 | +1.3 | +3.0 | +0.1 | -0.9 | 1438 |
| 52 | Vanderbilt | SEC | +3.4 | +1.4 | +1.4 | +0.8 | -0.2 | 1496 |
| 53 | Liberty | Conference USA | +3.3 | +3.7 | -1.3 | +0.0 | +0.8 | 1575 |
| 54 | James Madison | Sun Belt | +3.1 | +0.7 | +0.1 | +0.7 | +1.6 | 1639 |
| 55 | Arkansas | SEC | +2.5 | +1.3 | +1.2 | +0.1 | -0.2 | 1496 |
| 56 | UCF | Big 12 | +2.4 | +2.2 | +1.0 | -0.1 | -0.7 | 1454 |
| 57 | Maryland | Big Ten | +2.4 | +0.9 | +2.8 | +0.1 | -1.4 | 1396 |
| 58 | Oregon State | Pac-12 | +2.3 | +5.0 | -2.7 | -0.3 | +0.2 | 1521 |
| 59 | UTSA | American Athletic | +2.2 | +1.3 | -1.1 | -0.0 | +2.1 | 1672 |
| 60 | Florida State | ACC | +2.2 | +3.0 | +0.2 | -0.2 | -0.8 | 1445 |
| 61 | North Texas | American Athletic | +1.9 | +6.3 | -5.1 | -0.6 | +1.3 | 1615 |
| 62 | NC State | ACC | +1.8 | +4.9 | -2.4 | -0.5 | -0.3 | 1482 |
| 63 | Texas State | Pac-12 | +1.2 | +7.2 | -5.7 | -1.1 | +0.9 | 1580 |
| 64 | Memphis | American Athletic | +0.7 | +3.5 | -3.0 | -0.5 | +0.7 | 1561 |
| 65 | UConn | FBS Independents | +0.6 | +1.9 | -2.7 | +0.0 | +1.4 | 1618 |
| 66 | New Mexico | Mountain West | +0.6 | -3.3 | +1.9 | +0.2 | +1.9 | 1657 |
| 67 | Syracuse | ACC | +0.4 | +1.6 | +1.2 | -0.8 | -1.5 | 1386 |
| 68 | Virginia Tech | ACC | +0.4 | +0.7 | +0.8 | -0.1 | -1.0 | 1429 |
| 69 | Minnesota | Big Ten | +0.2 | -3.6 | +3.2 | +0.7 | -0.2 | 1496 |
| 70 | North Dakota State | Mountain West | +0.0 | -4.4 | +4.2 | +0.7 | -0.5 | 1469 |
| 71 | Tulsa | American Athletic | -0.2 | -0.3 | +0.2 | -0.4 | +0.2 | 1526 |
| 72 | Pittsburgh | ACC | -0.4 | -5.0 | +5.5 | +0.1 | -0.9 | 1434 |
| 73 | Toledo | Mid-American | -0.5 | -3.4 | +2.2 | -0.6 | +1.2 | 1607 |
| 74 | Georgia Southern | Sun Belt | -0.5 | -0.3 | -2.0 | -0.3 | +2.2 | 1683 |
| 75 | Louisiana Tech | Sun Belt | -1.4 | -2.3 | +1.2 | -0.6 | +0.3 | 1534 |
| 76 | Michigan State | Big Ten | -1.7 | -2.8 | +1.1 | +0.7 | -0.7 | 1451 |
| 77 | West Virginia | Big 12 | -1.7 | +4.5 | -5.1 | +0.0 | -1.2 | 1413 |
| 78 | Navy | American Athletic | -2.6 | +3.5 | -5.6 | -0.5 | -0.1 | 1502 |
| 79 | Florida Atlantic | American Athletic | -2.9 | +1.8 | -5.7 | +0.9 | +0.1 | 1517 |
| 80 | Purdue | Big Ten | -3.0 | +2.6 | -3.9 | +0.4 | -2.0 | 1349 |
| 81 | Jacksonville State | Conference USA | -3.4 | -1.6 | -2.4 | +0.3 | +0.4 | 1538 |
| 82 | Army | American Athletic | -3.5 | +3.6 | -7.4 | -0.1 | +0.4 | 1539 |
| 83 | South Florida | American Athletic | -3.6 | -1.4 | -2.3 | +0.1 | +0.1 | 1514 |
| 84 | Air Force | Mountain West | -3.7 | +3.4 | -6.7 | -0.4 | +0.0 | 1510 |
| 85 | Fresno State | Pac-12 | -4.0 | -1.5 | -2.4 | -0.0 | -0.0 | 1508 |
| 86 | Stanford | ACC | -4.1 | +0.0 | -4.4 | -0.3 | +0.5 | 1552 |
| 87 | Georgia Tech | ACC | -4.7 | +0.7 | -4.3 | -0.2 | -0.9 | 1437 |
| 88 | East Carolina | American Athletic | -4.7 | -7.0 | +3.9 | -1.3 | -0.3 | 1487 |
| 89 | UNLV | Mountain West | -4.8 | -2.0 | -3.7 | +0.2 | +0.7 | 1561 |
| 90 | San Diego State | Pac-12 | -5.0 | -4.6 | +0.1 | +0.4 | -0.9 | 1439 |
| 91 | Miami (OH) | Mid-American | -5.2 | -3.4 | -2.7 | +0.6 | +0.3 | 1535 |
| 92 | Western Michigan | Mid-American | -5.9 | -3.0 | -4.1 | +0.8 | +0.5 | 1546 |
| 93 | Washington State | Pac-12 | -5.9 | -3.6 | -0.3 | -0.7 | -1.3 | 1409 |
| 94 | Ohio | Mid-American | -6.0 | -2.1 | -3.8 | -0.1 | +0.0 | 1510 |
| 95 | Rutgers | Big Ten | -6.7 | +0.8 | -5.5 | +0.2 | -2.1 | 1341 |
| 96 | California | ACC | -6.7 | -2.5 | -2.3 | -0.4 | -1.5 | 1388 |
| 97 | Tulane | American Athletic | -7.0 | -4.1 | -2.3 | -0.0 | -0.6 | 1465 |
| 98 | Delaware | Conference USA | -7.1 | +0.4 | -6.1 | +0.1 | -1.4 | 1394 |
| 99 | Louisiana | Sun Belt | -7.4 | -2.6 | -5.5 | +0.4 | +0.3 | 1536 |
| 100 | Boston College | ACC | -7.7 | -4.0 | -2.3 | -0.7 | -0.7 | 1454 |
| 101 | Utah State | Pac-12 | -8.7 | -8.2 | +1.5 | -1.0 | -0.9 | 1434 |
| 102 | UAB | American Athletic | -9.2 | -8.3 | +0.2 | -0.0 | -1.1 | 1425 |
| 103 | Kennesaw State | Conference USA | -9.2 | -2.9 | -4.7 | -0.4 | -1.2 | 1412 |
| 104 | South Alabama | Sun Belt | -10.7 | -0.2 | -9.4 | +0.2 | -1.3 | 1409 |
| 105 | Marshall | Sun Belt | -10.9 | -5.5 | -4.6 | -0.1 | -0.8 | 1444 |
| 106 | Central Michigan | Mid-American | -11.4 | -5.2 | -4.7 | -0.4 | -1.1 | 1418 |
| 107 | App State | Sun Belt | -11.5 | -6.3 | -3.0 | -0.6 | -1.6 | 1378 |
| 108 | Temple | American Athletic | -11.5 | -0.5 | -7.6 | -0.4 | -3.0 | 1271 |
| 109 | Wyoming | Mountain West | -11.7 | -6.7 | -3.6 | -0.2 | -1.1 | 1419 |
| 110 | Georgia State | Sun Belt | -11.7 | -1.4 | -8.4 | -0.0 | -1.9 | 1359 |
| 111 | Arkansas State | Sun Belt | -12.0 | -3.9 | -6.5 | -0.1 | -1.6 | 1384 |
| 112 | Nevada | Mountain West | -12.7 | -10.3 | -0.5 | +0.1 | -2.0 | 1348 |
| 113 | Hawai'i | Mountain West | -12.8 | -5.9 | -4.6 | +0.1 | -2.4 | 1321 |
| 114 | Western Kentucky | Conference USA | -12.8 | -5.4 | -4.7 | -0.4 | -2.4 | 1321 |
| 115 | Coastal Carolina | Sun Belt | -12.9 | -6.5 | -4.3 | +0.1 | -2.2 | 1335 |
| 116 | Old Dominion | Sun Belt | -13.3 | -12.4 | +3.0 | -1.6 | -2.3 | 1323 |
| 117 | Buffalo | Mid-American | -13.4 | -9.6 | -4.1 | +0.6 | -0.2 | 1495 |
| 118 | Florida International | Conference USA | -13.6 | -7.7 | -2.7 | -0.8 | -2.3 | 1327 |
| 119 | Colorado State | Pac-12 | -13.7 | +5.9 | -15.5 | -0.5 | -3.6 | 1225 |
| 120 | Middle Tennessee | Conference USA | -14.1 | -3.8 | -8.0 | +0.0 | -2.3 | 1326 |
| 121 | Rice | American Athletic | -14.8 | -3.8 | -6.7 | -0.9 | -3.4 | 1238 |
| 122 | Troy | Sun Belt | -14.9 | -10.6 | -0.6 | -0.9 | -2.8 | 1283 |
| 123 | San José State | Mountain West | -16.0 | -9.5 | -3.3 | -0.3 | -2.9 | 1274 |
| 124 | Southern Miss | Sun Belt | -16.3 | -8.4 | -5.1 | -0.8 | -2.0 | 1350 |
| 125 | New Mexico State | Conference USA | -17.4 | -7.3 | -4.8 | -1.3 | -4.0 | 1188 |
| 126 | Missouri State | Conference USA | -17.8 | -5.0 | -9.0 | -0.7 | -3.1 | 1265 |
| 127 | Massachusetts | Mid-American | -18.8 | -10.2 | -4.9 | -0.3 | -3.4 | 1237 |
| 128 | Eastern Michigan | Mid-American | -19.0 | -8.5 | -7.7 | -0.1 | -2.7 | 1296 |
| 129 | Bowling Green | Mid-American | -19.0 | -12.6 | -2.9 | -0.3 | -3.3 | 1250 |
| 130 | UL Monroe | Sun Belt | -19.1 | -6.5 | -7.3 | -1.0 | -4.3 | 1165 |
| 131 | Charlotte | American Athletic | -20.1 | -8.3 | -7.2 | -0.4 | -4.2 | 1173 |
| 132 | Northern Illinois | Mountain West | -20.4 | -5.2 | -9.8 | -0.5 | -4.9 | 1122 |
| 133 | Sam Houston | Conference USA | -21.1 | -13.4 | -1.9 | -0.6 | -5.3 | 1089 |
| 134 | Sacramento State | Mid-American | -21.4 | -11.6 | -5.2 | +0.2 | -4.8 | 1128 |
| 135 | Ball State | Mid-American | -21.5 | -8.3 | -9.1 | -0.2 | -4.0 | 1194 |
| 136 | Kent State | Mid-American | -22.5 | -11.4 | -6.6 | -0.5 | -4.1 | 1186 |
| 137 | Akron | Mid-American | -23.3 | -9.8 | -9.3 | -0.3 | -4.0 | 1189 |
| 138 | UTEP | Mountain West | -24.8 | -11.5 | -7.0 | -0.7 | -5.6 | 1062 |

## Current model fit

- Fitted on 4525 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 14.0 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 91% for the margin, 82% for the total.
