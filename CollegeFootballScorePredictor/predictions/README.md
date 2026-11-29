# College football score predictions

Updated Sat Nov 28, 2026 07:02 PM ET. Refreshed automatically every day of the season and several times on Saturdays; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team. College scores scatter widely, so read the ranges, not just the headline score.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees. Games without a line yet use the model alone.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line.

The edge columns judge each bet by its expected value per $1 staked at the posted price, using the final prediction: the model blended with the line, run through the score simulator, pushes included, and anchored to the market's own chances so that only what the blend moves off the line counts. The model's own spread and total (shown alongside) sit several points from the line in most games, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. The side with the higher value is shown when it reaches 3% (+3 cents per $1), as the team or side, the price, the expected value, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll with at most 3 units on one game; anything short is no edge. Where a book posts no price for a spread or total it is assumed to be -110 and marked -110*; moneylines are never assumed. In the walk-forward backtest against closing lines, edges returned spread -100.0% on 1 bets (posted prices, 2016–2019); spread -3.9% on 156 bets (assumed -110 prices, 2016–2025); moneyline +13.7% on 575 bets (posted prices, 2016–2025); total +2.6% on 367 bets (posted prices, 2016–2019); total -5.7% on 172 bets (assumed -110 prices, 2016–2025). None of these is clearly above zero, so treat these edges as an experiment, not a betting system. The live record is tracked below, graded at the price logged with the last prediction before kickoff.

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 11/28 7:30 PM | Auburn @ Alabama | Auburn 17, Alabama 31 | Alabama 80% | Auburn +390 / Alabama -390 | 20.1 – 32.3 | 7–34 / 17–47 | Alabama -9.7 / Alabama -12.5 | 51.6 / 52.5 | no edge | no edge | no edge |  |
| Sat 11/28 7:30 PM | Pittsburgh @ California | Pittsburgh 27, California 17 | Pittsburgh 74% | Pittsburgh -285 / California +285 | 28.6 – 19.2 | 14–43 / 7–31 | Pittsburgh -8.7 / Pittsburgh -9.5 | 49.4 / 47.5 | no edge | no edge | no edge |  |
| Sat 11/28 7:30 PM | Washington @ Oregon | Washington 17, Oregon 31 | Oregon 82% | Washington +460 / Oregon -460 | 18.8 – 32.3 | 7–31 / 17–48 | Oregon -13.9 / Oregon -13.5 | 49.0 / 51.5 | no edge | no edge | no edge |  |
| Sat 11/28 9:00 PM | Arizona State @ Arizona | Arizona State 24, Arizona 31 | Arizona 73% | Arizona State +265 / Arizona -265 | 21.7 – 31.0 | 9–35 / 17–45 | Arizona -7.3 / Arizona -9.5 | 53.4 / 52.5 | no edge | no edge | no edge |  |
| Sat 11/28 9:00 PM | Nevada @ UNLV | Nevada 21, UNLV 24 | UNLV 62% | Nevada +160 / UNLV -160 | 20.1 – 24.6 | 7–34 / 10–38 | UNLV -9.6 / UNLV -4.0 | 45.3 / 44.5 | no edge | no edge | no edge |  |
| Sat 11/28 9:30 PM | Baylor @ Houston | Baylor 28, Houston 31 | Houston 59% | Baylor +145 / Houston -145 | 26.6 – 30.0 | 13–41 / 16–45 | Houston -2.1 / Houston -3.5 | 57.2 / 56.5 | no edge | no edge | no edge |  |
| Sat 11/28 9:30 PM | Texas State @ Utah State | Texas State 31, Utah State 24 | Texas State 70% | Texas State -230 / Utah State +230 | 30.9 – 23.3 | 17–45 / 10–37 | Texas State -8.9 / Texas State -7.5 | 57.2 / 53.5 | no edge | no edge | no edge |  |
| Sat 11/28 10:00 PM | Oregon State @ Fresno State | Oregon State 28, Fresno State 31 | Fresno State 54% | Oregon State +115 / Fresno State -115 | 29.0 – 30.3 | 15–43 / 16–45 | Oregon State -0.9 / Fresno State -1.5 | 58.1 / 59.5 | no edge | no edge | no edge |  |
| Sat 11/28 11:00 PM | Sacramento State @ Hawai'i | Sacramento State 14, Hawai'i 27 | Hawai'i 84% | Sacramento State +520 / Hawai'i -520 | 13.7 – 27.2 | 3–24 / 13–42 | Hawai'i -12.7 / Hawai'i -13.5 | 47.3 / 39.5 | no edge | no edge | Over 39.5 (-112): EV +3.9%, 55%, stake 1.1u |  |

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fri 12/04 7:00 PM | Jacksonville State @ Liberty | Jacksonville State 17, Liberty 31 | Liberty 80% | Jacksonville State +405 / Liberty -405 | 20.0 – 32.4 | 7–34 / 17–48 | Liberty -12.0 / Liberty -12.5 | 51.8 / 52.5 | no edge | no edge | no edge |  |
| Fri 12/04 8:00 PM | Texas Tech vs Utah | Texas Tech 28, Utah 31 | Utah 56% | Texas Tech +125 / Utah -125 | 28.3 – 30.7 | 14–42 / 17–45 | Utah -1.0 / Utah -2.5 | 52.0 / 60.5 | no edge | no edge | no edge | neutral site |
| Fri 12/04 8:00 PM | San Diego State @ Boise State | San Diego State 21, Boise State 38 | Boise State 84% | San Diego State +515 / Boise State -515 | 21.1 – 36.2 | 7–34 / 21–52 | Boise State -11.9 / Boise State -15.5 | 56.3 / 57.5 | no edge | no edge | no edge |  |
| Sat 12/05 12:00 PM | Wake Forest vs Miami | Wake Forest 28, Miami 31 | Miami 56% | Wake Forest +130 / Miami -130 | 27.4 – 29.9 | 14–42 / 16–45 | Miami -1.9 / Miami -2.5 | 56.5 / 57.5 | no edge | no edge | no edge | neutral site |
| Sat 12/05 12:00 PM | Toledo vs Buffalo | Toledo 28, Buffalo 21 | Toledo 70% | Toledo -230 / Buffalo +230 | 28.6 – 21.1 | 14–44 / 8–34 | Toledo -11.5 / Toledo -7.0 | 50.6 / 49.5 | no edge | no edge | no edge | neutral site |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 862 | 11.76 | 12.24 | 8.53 | 78.3% | 0.150 | 81.8% |
| Model only (before blending) | 862 | 12.37 | 12.59 | 8.78 | 76.1% | – | – |
| Betting line when predicted | 860 | 11.75 | 12.20 | 8.53 | 78.4% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin of an FBS game by about 12.5 points.

501 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 12 | 2-10-0 | 3.7 | -0.01 | -0.2% | +4.8% |
| Total | 12 | 6-6-0 | 16.5 | -1.51 | -9.2% | +6.6% |

12 of these edges were priced at an assumed -110 (price not posted).

Every edge logged before kickoff at the stake and price logged with it (backfilled games, and edges logged before edges were priced from the final prediction, are not included). Units are 1% of the bankroll; ROI is units won per unit staked, pushes returning the stake, and expected ROI is what the edges' EVs promised.

### Week 13 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| Kent State @ Eastern Michigan | 21–28 | 12–17 | 68% | yes |
| Miami (OH) @ Western Michigan | 21–24 | 28–24 | 39% | yes |
| TCU @ Texas Tech | 17–31 | 27–48 | 85% | no |
| Mississippi State @ Ole Miss | 21–38 | 17–41 | 88% | yes |
| Nebraska @ Iowa | 17–20 | 7–31 | 61% | yes |
| Tulsa @ UTSA | 31–28 | 22–28 | 48% | yes |
| Buffalo @ Akron | 28–21 | 17–9 | 69% | yes |
| Toledo @ Ohio | 24–21 | 34–31 | 58% | yes |
| App State @ South Alabama | 28–31 | 13–20 | 59% | yes |
| Florida @ Florida State | 27–24 | 26–10 | 67% | yes |
| Temple @ Memphis | 24–41 | 35–31 | 12% | yes |
| North Dakota State @ San José State | 24–17 | 38–31 | 73% | no |
| Air Force @ New Mexico | 17–24 | 19–42 | 67% | no |
| Texas @ Texas A&M | 24–17 | 16–6 | 79% | yes |
| Minnesota @ Wisconsin | 17–24 | 5–28 | 75% | yes |
| West Virginia @ Utah | 17–45 | 28–52 | 95% | yes |
| Louisville @ Kentucky | 27–24 | 21–24 | 41% | yes |
| Boston College @ Miami | 14–38 | 11–45 | 96% | yes |
| NC State @ North Carolina | 24–27 | 6–35 | 63% | no |
| Notre Dame @ Syracuse | 38–14 | 52–17 | 96% | yes |
| Michigan @ Ohio State | 14–24 | 0–45 | 79% | no |
| UConn @ Wyoming | 24–21 | 17–10 | 59% | yes |
| Navy @ Charlotte | 34–17 | 28–26 | 87% | yes |
| Central Michigan @ Ball State | 27–24 | 17–10 | 59% | yes |
| Louisiana Tech @ Georgia Southern | 24–27 | 3–41 | 54% | no |
| Illinois @ Northwestern | 24–27 | 17–31 | 61% | yes |
| LSU @ Arkansas | 31–17 | 25–10 | 84% | yes |
| Florida Atlantic @ East Carolina | 28–31 | 42–16 | 46% | yes |
| Kennesaw State @ Western Kentucky | 27–24 | 35–31 | 58% | yes |
| Marshall @ UL Monroe | 31–24 | 27–17 | 67% | yes |
| Southern Miss @ Old Dominion | 24–27 | 27–10 | 35% | no |
| UCF @ Colorado | 21–24 | 28–47 | 56% | no |
| Kansas State @ Iowa State | 24–27 | 20–38 | 61% | yes |
| Army @ Rice | 24–21 | 35–17 | 64% | yes |
| Coastal Carolina @ James Madison | 17–34 | 10–66 | 87% | no |
| Louisiana @ Georgia State | 27–24 | 40–38 | 62% | yes |
| Liberty @ Missouri State | 35–17 | 52–29 | 89% | no |
| Sam Houston @ Florida International | 14–24 | 16–28 | 79% | yes |
| New Mexico State @ Middle Tennessee | 24–27 | 35–49 | 59% | no |
| Troy @ Arkansas State | 21–24 | 7–21 | 59% | no |

## FBS power ratings

Points per game better than an average FBS team on a neutral field, from opponent-adjusted EPA (garbage time removed) with this season's games weighted against a preseason prior, plus the weight the margin model puts on Elo (a rating built from game results alone). Defense is positive when it holds opponents below average.

| # | Team | Conference | Net | Offense | Defense | Special teams | Results (Elo) | Elo rating |
|---|---|---|---|---|---|---|---|---|
| 1 | Georgia | SEC | +28.6 | +9.5 | +12.3 | +1.1 | +5.7 | 1958 |
| 2 | Notre Dame | FBS Independents | +26.7 | +10.3 | +10.3 | +1.1 | +5.1 | 1910 |
| 3 | Ohio State | Big Ten | +24.3 | +11.8 | +8.2 | +0.5 | +3.8 | 1806 |
| 4 | Miami | ACC | +23.7 | +14.5 | +4.2 | +0.3 | +4.8 | 1890 |
| 5 | Utah | Big 12 | +23.5 | +12.0 | +6.2 | +0.4 | +4.9 | 1892 |
| 6 | LSU | SEC | +23.2 | +7.6 | +13.4 | -0.2 | +2.4 | 1701 |
| 7 | Alabama | SEC | +21.9 | +8.2 | +8.8 | +0.6 | +4.2 | 1842 |
| 8 | Texas | SEC | +21.7 | +2.7 | +13.0 | +1.3 | +4.7 | 1876 |
| 9 | Wake Forest | ACC | +21.6 | +8.7 | +8.8 | +0.5 | +3.6 | 1790 |
| 10 | Oregon | Big Ten | +21.3 | +6.6 | +9.6 | +0.9 | +4.1 | 1835 |
| 11 | Texas Tech | Big 12 | +20.8 | +3.2 | +11.6 | +2.0 | +4.1 | 1828 |
| 12 | Indiana | Big Ten | +20.6 | +5.2 | +9.7 | +0.4 | +5.2 | 1916 |
| 13 | Tennessee | SEC | +19.6 | +2.6 | +11.6 | +1.6 | +3.8 | 1807 |
| 14 | Oklahoma | SEC | +18.6 | +2.0 | +13.1 | +0.8 | +2.7 | 1718 |
| 15 | Ole Miss | SEC | +18.2 | +11.0 | +3.7 | +0.6 | +2.9 | 1740 |
| 16 | Iowa | Big Ten | +17.7 | +2.6 | +10.1 | +0.9 | +4.1 | 1833 |
| 17 | UCLA | Big Ten | +17.7 | +4.4 | +10.0 | +0.7 | +2.5 | 1708 |
| 18 | Louisville | ACC | +16.5 | +8.2 | +5.3 | +0.5 | +2.5 | 1702 |
| 19 | Auburn | SEC | +14.7 | +6.6 | +6.3 | +0.5 | +1.2 | 1605 |
| 20 | Missouri | SEC | +13.9 | +4.5 | +6.8 | +0.3 | +2.3 | 1692 |
| 21 | USC | Big Ten | +13.7 | +10.4 | +0.3 | +0.2 | +2.8 | 1731 |
| 22 | Florida | SEC | +13.1 | +5.1 | +5.7 | +0.7 | +1.6 | 1636 |
| 23 | BYU | Big 12 | +12.9 | +4.0 | +4.7 | +0.8 | +3.3 | 1771 |
| 24 | Nebraska | Big Ten | +12.5 | +4.6 | +6.4 | +0.3 | +1.2 | 1605 |
| 25 | Penn State | Big Ten | +11.7 | +3.4 | +6.4 | +0.1 | +1.7 | 1644 |
| 26 | Arizona | Big 12 | +11.1 | +5.5 | +2.9 | +0.0 | +2.7 | 1718 |
| 27 | Wisconsin | Big Ten | +10.8 | +1.2 | +7.5 | +0.5 | +1.6 | 1634 |
| 28 | Washington | Big Ten | +10.6 | +3.3 | +4.8 | +0.1 | +2.4 | 1698 |
| 29 | Michigan | Big Ten | +9.9 | +0.7 | +8.3 | -0.1 | +1.0 | 1586 |
| 30 | SMU | ACC | +9.8 | +6.0 | +2.2 | +0.1 | +1.5 | 1625 |
| 31 | Northwestern | Big Ten | +9.8 | +5.8 | +2.1 | +0.6 | +1.2 | 1604 |
| 32 | Houston | Big 12 | +9.7 | +8.7 | -0.8 | +0.3 | +1.6 | 1633 |
| 33 | Baylor | Big 12 | +9.6 | +0.5 | +7.3 | +0.8 | +0.9 | 1583 |
| 34 | South Carolina | SEC | +9.5 | +4.5 | +3.6 | +0.4 | +1.0 | 1588 |
| 35 | Oklahoma State | Big 12 | +9.1 | +8.3 | -0.0 | +0.1 | +0.6 | 1560 |
| 36 | Kansas | Big 12 | +8.3 | +4.6 | +3.9 | -0.0 | -0.3 | 1488 |
| 37 | Texas A&M | SEC | +7.9 | -0.7 | +8.1 | +0.3 | +0.2 | 1522 |
| 38 | Iowa State | Big 12 | +7.6 | +5.5 | +0.8 | +0.9 | +0.4 | 1538 |
| 39 | Kentucky | SEC | +7.2 | +2.6 | +2.9 | +0.5 | +1.1 | 1597 |
| 40 | Duke | ACC | +6.7 | +3.4 | +1.0 | +0.6 | +1.7 | 1639 |
| 41 | Colorado | Big 12 | +6.2 | +3.1 | +4.0 | -0.4 | -0.6 | 1464 |
| 42 | Arizona State | Big 12 | +6.2 | +1.6 | +3.6 | +0.2 | +0.8 | 1569 |
| 43 | Mississippi State | SEC | +5.1 | +2.2 | +3.7 | +0.2 | -0.9 | 1438 |
| 44 | Cincinnati | Big 12 | +5.0 | +9.1 | -4.4 | +0.1 | +0.2 | 1526 |
| 45 | Boise State | Pac-12 | +4.8 | +6.2 | -3.7 | -0.1 | +2.4 | 1701 |
| 46 | Clemson | ACC | +4.6 | -6.1 | +8.4 | +1.1 | +1.3 | 1608 |
| 47 | Kansas State | Big 12 | +4.2 | +3.4 | +2.0 | +0.2 | -1.4 | 1398 |
| 48 | Vanderbilt | SEC | +4.2 | +2.3 | +1.0 | +0.9 | +0.0 | 1510 |
| 49 | Illinois | Big Ten | +4.0 | +4.6 | -1.6 | +0.4 | +0.6 | 1553 |
| 50 | Virginia | ACC | +3.6 | -0.3 | +3.3 | +0.0 | +0.6 | 1559 |
| 51 | Maryland | Big Ten | +3.6 | +0.5 | +4.0 | +0.4 | -1.4 | 1400 |
| 52 | North Carolina | ACC | +3.6 | +3.2 | -0.2 | +0.1 | +0.5 | 1550 |
| 53 | TCU | Big 12 | +3.4 | -2.3 | +5.3 | -0.3 | +0.7 | 1567 |
| 54 | Texas State | Pac-12 | +3.0 | +7.5 | -5.3 | -0.8 | +1.5 | 1628 |
| 55 | Liberty | Conference USA | +2.9 | +2.8 | -1.3 | +0.1 | +1.2 | 1606 |
| 56 | UCF | Big 12 | +2.8 | +2.7 | +1.1 | -0.2 | -0.7 | 1454 |
| 57 | James Madison | Sun Belt | +2.5 | +0.4 | +0.2 | +0.2 | +1.7 | 1639 |
| 58 | UTSA | American Athletic | +2.4 | +2.1 | -1.6 | -0.1 | +2.0 | 1665 |
| 59 | NC State | ACC | +2.1 | +4.7 | -1.4 | -0.8 | -0.3 | 1482 |
| 60 | Florida State | ACC | +1.9 | +3.2 | +0.1 | -0.6 | -0.8 | 1445 |
| 61 | Arkansas | SEC | +1.6 | +1.0 | +1.2 | -0.4 | -0.2 | 1496 |
| 62 | Pittsburgh | ACC | +1.6 | -4.1 | +5.3 | +0.5 | -0.0 | 1506 |
| 63 | Virginia Tech | ACC | +1.4 | +2.0 | +0.2 | -0.3 | -0.5 | 1471 |
| 64 | Tulsa | American Athletic | +1.1 | +0.1 | +1.7 | -0.6 | -0.1 | 1504 |
| 65 | Minnesota | Big Ten | +0.8 | -3.5 | +3.5 | +0.9 | -0.2 | 1496 |
| 66 | New Mexico | Mountain West | +0.7 | -2.8 | +2.0 | -0.2 | +1.8 | 1649 |
| 67 | North Texas | American Athletic | +0.5 | +7.3 | -6.8 | -0.8 | +0.8 | 1573 |
| 68 | Oregon State | Pac-12 | +0.5 | +4.7 | -3.4 | -0.1 | -0.8 | 1448 |
| 69 | Memphis | American Athletic | +0.1 | +3.6 | -3.5 | -0.7 | +0.7 | 1561 |
| 70 | UConn | FBS Independents | -0.3 | +3.2 | -4.1 | -0.1 | +0.6 | 1558 |
| 71 | Syracuse | ACC | -0.3 | +1.2 | +1.0 | -0.9 | -1.6 | 1386 |
| 72 | Louisiana Tech | Sun Belt | -0.4 | -2.3 | +1.8 | -0.6 | +0.7 | 1561 |
| 73 | Toledo | Mid-American | -0.8 | -3.5 | +1.7 | -0.2 | +1.1 | 1598 |
| 74 | Florida Atlantic | American Athletic | -0.9 | +3.6 | -6.6 | +1.2 | +0.9 | 1577 |
| 75 | Navy | American Athletic | -1.2 | +3.9 | -4.9 | -0.4 | +0.2 | 1523 |
| 76 | West Virginia | Big 12 | -1.8 | +4.9 | -5.5 | -0.0 | -1.2 | 1413 |
| 77 | Purdue | Big Ten | -2.4 | +2.8 | -4.1 | +0.9 | -2.0 | 1351 |
| 78 | Georgia Southern | Sun Belt | -2.4 | -1.2 | -2.5 | -0.6 | +1.9 | 1656 |
| 79 | North Dakota State | Mountain West | -2.8 | -6.1 | +2.7 | +1.0 | -0.4 | 1477 |
| 80 | Michigan State | Big Ten | -3.2 | -3.2 | +1.1 | -0.1 | -1.0 | 1428 |
| 81 | South Florida | American Athletic | -3.4 | -1.1 | -2.1 | +0.1 | -0.3 | 1482 |
| 82 | San Diego State | Pac-12 | -3.7 | -3.6 | -0.0 | +0.3 | -0.3 | 1483 |
| 83 | Army | American Athletic | -3.9 | +3.3 | -7.5 | +0.1 | +0.1 | 1517 |
| 84 | Fresno State | Pac-12 | -4.2 | -1.3 | -3.1 | -0.1 | +0.2 | 1527 |
| 85 | Miami (OH) | Mid-American | -4.5 | -3.3 | -1.9 | +0.5 | +0.3 | 1535 |
| 86 | Georgia Tech | ACC | -4.5 | +0.8 | -4.1 | -0.4 | -0.9 | 1440 |
| 87 | Air Force | Mountain West | -4.6 | +2.4 | -7.0 | -0.0 | +0.0 | 1510 |
| 88 | Stanford | ACC | -4.6 | -1.0 | -4.2 | +0.2 | +0.4 | 1540 |
| 89 | East Carolina | American Athletic | -4.7 | -7.3 | +4.0 | -1.2 | -0.3 | 1487 |
| 90 | UNLV | Mountain West | -5.1 | -2.6 | -3.2 | +0.3 | +0.4 | 1544 |
| 91 | Jacksonville State | Conference USA | -5.1 | -1.0 | -3.6 | +0.0 | -0.6 | 1462 |
| 92 | Ohio | Mid-American | -5.4 | -1.8 | -3.4 | -0.2 | +0.0 | 1510 |
| 93 | Rutgers | Big Ten | -5.4 | +1.6 | -5.9 | +0.7 | -1.8 | 1364 |
| 94 | Delaware | Conference USA | -6.0 | +1.4 | -6.5 | +0.0 | -0.9 | 1438 |
| 95 | Tulane | American Athletic | -6.1 | -4.0 | -2.1 | +0.2 | -0.2 | 1496 |
| 96 | Louisiana | Sun Belt | -6.9 | -2.4 | -5.0 | +0.1 | +0.3 | 1536 |
| 97 | Western Michigan | Mid-American | -7.1 | -3.9 | -4.4 | +0.8 | +0.5 | 1546 |
| 98 | Boston College | ACC | -7.1 | -4.1 | -1.8 | -0.6 | -0.7 | 1454 |
| 99 | Washington State | Pac-12 | -7.4 | -4.6 | -0.3 | -0.8 | -1.7 | 1374 |
| 100 | UAB | American Athletic | -8.0 | -7.2 | +0.0 | -0.1 | -0.8 | 1445 |
| 101 | California | ACC | -8.2 | -2.2 | -2.7 | -0.9 | -2.4 | 1317 |
| 102 | South Alabama | Sun Belt | -9.1 | +0.8 | -9.6 | +0.2 | -0.6 | 1462 |
| 103 | Utah State | Pac-12 | -9.4 | -8.7 | +2.1 | -1.2 | -1.6 | 1386 |
| 104 | Kennesaw State | Conference USA | -9.7 | -3.9 | -4.1 | -0.7 | -0.9 | 1434 |
| 105 | Marshall | Sun Belt | -10.3 | -5.4 | -4.0 | -0.0 | -0.8 | 1444 |
| 106 | Wyoming | Mountain West | -10.8 | -5.9 | -3.6 | -0.2 | -1.1 | 1419 |
| 107 | Temple | American Athletic | -11.0 | +0.1 | -7.6 | -0.4 | -3.0 | 1271 |
| 108 | App State | Sun Belt | -11.3 | -6.0 | -2.7 | -1.0 | -1.7 | 1378 |
| 109 | Central Michigan | Mid-American | -11.4 | -5.3 | -4.9 | -0.0 | -1.1 | 1418 |
| 110 | Colorado State | Pac-12 | -12.1 | +6.3 | -14.7 | -0.2 | -3.5 | 1231 |
| 111 | Georgia State | Sun Belt | -12.4 | -1.4 | -8.7 | -0.4 | -1.9 | 1359 |
| 112 | Hawai'i | Mountain West | -12.4 | -6.1 | -4.9 | +1.0 | -2.5 | 1313 |
| 113 | Nevada | Mountain West | -12.6 | -11.2 | -0.3 | +0.7 | -1.8 | 1365 |
| 114 | Western Kentucky | Conference USA | -12.8 | -5.6 | -4.2 | -0.6 | -2.4 | 1321 |
| 115 | Buffalo | Mid-American | -13.0 | -9.2 | -4.5 | +0.5 | +0.3 | 1531 |
| 116 | Arkansas State | Sun Belt | -13.1 | -4.2 | -7.3 | +0.0 | -1.6 | 1384 |
| 117 | Troy | Sun Belt | -13.1 | -8.8 | -0.2 | -1.3 | -2.9 | 1283 |
| 118 | Old Dominion | Sun Belt | -13.5 | -12.6 | +3.3 | -1.8 | -2.4 | 1323 |
| 119 | Coastal Carolina | Sun Belt | -13.9 | -7.1 | -4.8 | +0.2 | -2.2 | 1335 |
| 120 | Rice | American Athletic | -14.0 | -3.3 | -6.2 | -1.0 | -3.4 | 1238 |
| 121 | Middle Tennessee | Conference USA | -14.1 | -3.5 | -8.4 | +0.2 | -2.3 | 1326 |
| 122 | Florida International | Conference USA | -14.2 | -8.2 | -2.4 | -1.3 | -2.3 | 1327 |
| 123 | San José State | Mountain West | -15.3 | -9.4 | -2.5 | -0.5 | -3.0 | 1274 |
| 124 | Southern Miss | Sun Belt | -16.3 | -8.4 | -4.6 | -1.3 | -2.0 | 1350 |
| 125 | UL Monroe | Sun Belt | -17.7 | -5.9 | -6.2 | -1.1 | -4.4 | 1165 |
| 126 | New Mexico State | Conference USA | -17.7 | -6.9 | -5.0 | -1.8 | -4.1 | 1188 |
| 127 | Bowling Green | Mid-American | -18.0 | -12.1 | -2.8 | -0.1 | -2.9 | 1280 |
| 128 | Missouri State | Conference USA | -18.4 | -5.1 | -9.1 | -1.0 | -3.1 | 1265 |
| 129 | Northern Illinois | Mountain West | -18.6 | -3.0 | -8.9 | -1.5 | -5.2 | 1097 |
| 130 | Massachusetts | Mid-American | -19.2 | -9.9 | -5.1 | -0.5 | -3.8 | 1207 |
| 131 | Eastern Michigan | Mid-American | -19.4 | -8.4 | -7.5 | -0.7 | -2.7 | 1296 |
| 132 | Charlotte | American Athletic | -20.1 | -8.1 | -7.3 | -0.4 | -4.3 | 1173 |
| 133 | Sacramento State | Mid-American | -20.4 | -11.1 | -4.7 | +0.2 | -4.7 | 1136 |
| 134 | Ball State | Mid-American | -20.7 | -7.5 | -8.8 | -0.5 | -4.0 | 1194 |
| 135 | Sam Houston | Conference USA | -21.3 | -13.4 | -1.4 | -1.2 | -5.3 | 1089 |
| 136 | Kent State | Mid-American | -21.9 | -11.0 | -6.2 | -0.6 | -4.1 | 1186 |
| 137 | Akron | Mid-American | -23.2 | -9.4 | -9.0 | -0.7 | -4.1 | 1189 |
| 138 | UTEP | Mountain West | -25.8 | -11.6 | -7.6 | -1.1 | -5.3 | 1088 |

## Current model fit

- Fitted on 4479 games from seasons 2022–2026.
- Home field on top of the ratings: 3.2 points (1.8 in conference games).
- Extra FBS edge over FCS opponents beyond their ratings: 13.9 points.
- Elo weight: 0.20 points of margin per point of Elo spread.
- Weight on the betting line: 90% for the margin, 82% for the total.
