# NFL score predictions

Updated Sun Dec 06, 2026 04:16 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/06 4:25 PM | BUF @ NE | BUF 27, NE 20 | BUF 75% | BUF -295 / NE +295 | 26.5 – 18.0 | 14–39 / 7–30 | BUF -8.2 / BUF -8.5 | 46.4 / 44.5 | no edge | no edge | no edge | Josh Allen / Tommy DeVito |  |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 20, MIN 27 | MIN 69% | CAR +220 / MIN -220 | 19.1 – 25.4 | 9–30 / 13–38 | MIN -4.4 / MIN -6.5 | 44.9 / 44.5 | no edge | no edge | no edge | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 20, PIT 17 | HOU 58% | HOU -140 / PIT +140 | 19.1 – 16.7 | 9–31 / 6–28 | HOU -2.3 / HOU -2.5 | 40.6 / 36.5 | no edge | no edge | no edge | C.J. Stroud / Mason Rudolph | wind 14 mph |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 30 | SEA 70% | DAL +235 / SEA -235 | 22.2 – 29.0 | 10–34 / 17–42 | SEA -4.6 / SEA -7.0 | 48.2 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold |  |

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 65% | MIN -185 / NE +185 | 21.6 – 16.9 | 10–34 / 6–28 | MIN -4.7 / – | 38.5 / – | no line yet | no line yet | no line yet | Kirk Cousins / Tommy DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 53% | ATL +115 / CLE -115 | 17.1 – 18.0 | 7–28 / 7–29 | CLE -0.9 / – | 36.7 / – | no line yet | no line yet | no line yet | Michael Penix Jr. / Shedeur Sanders | wind 13 mph |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 23, MIA 13 | CHI 82% | CHI -450 / MIA +450 | 25.2 – 14.3 | 13–37 / 3–24 | CHI -10.9 / – | 43.2 / – | no line yet | no line yet | no line yet | Caleb Williams / Kyle McCord | wind 17 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | DEN 51% | DEN -105 / NYJ +105 | 22.4 – 22.3 | 10–34 / 10–34 | DEN -0.1 / – | 44.7 / – | no line yet | no line yet | no line yet | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 55% | HOU -120 / WAS +120 | 23.2 – 21.8 | 12–35 / 10–34 | HOU -1.4 / – | 44.9 / – | no line yet | no line yet | no line yet | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 17, PHI 20 | IND 51% | IND -105 / PHI +105 | 18.7 – 18.7 | 8–30 / 9–30 | PK / – | 37.4 / – | no line yet | no line yet | no line yet | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 24, CIN 27 | CIN 50% | KC +100 / CIN -100 | 26.4 – 26.8 | 14–38 / 15–39 | CIN -0.5 / – | 53.2 / – | no line yet | no line yet | no line yet | Patrick Mahomes / Joe Burrow |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 17, CAR 24 | CAR 71% | NO +240 / CAR -240 | 18.2 – 24.6 | 7–30 / 13–37 | CAR -6.4 / – | 42.9 / – | no line yet | no line yet | no line yet | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 57% | TB +135 / BAL -135 | 20.9 – 23.1 | 10–33 / 12–35 | BAL -2.2 / – | 44.0 / – | no line yet | no line yet | no line yet | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 17, DET 31 | DET 83% | TEN +485 / DET -485 | 18.8 – 31.0 | 7–31 / 19–44 | DET -12.2 / – | 49.8 / – | no line yet | no line yet | no line yet | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 17 | LV 50% | LAC +100 / LV -100 | 19.1 – 18.9 | 9–30 / 9–31 | LAC -0.2 / – | 38.1 / – | no line yet | no line yet | no line yet | Justin Herbert / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 24, SF 27 | SF 61% | LA +160 / SF -160 | 24.2 – 28.2 | 13–37 / 16–41 | SF -3.9 / – | 52.4 / – | no line yet | no line yet | no line yet | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 23 | SEA 70% | NYG +235 / SEA -235 | 17.1 – 23.7 | 6–28 / 13–36 | SEA -6.6 / – | 40.8 / – | no line yet | no line yet | no line yet | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 27, GB 24 | BUF 58% | BUF -135 / GB +135 | 26.4 – 23.9 | 14–38 / 13–36 | BUF -2.5 / – | 50.3 / – | no line yet | no line yet | no line yet | Josh Allen / Jordan Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 27 | JAX 79% | PIT +380 / JAX -380 | 15.9 – 25.8 | 6–27 / 13–39 | JAX -9.9 / – | 41.7 / – | no line yet | no line yet | no line yet | Mason Rudolph / Trevor Lawrence |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 183 | 9.24 | 10.47 | 7.24 | 68.7% | 0.210 | 84.7% |
| Model only (before blending) | 183 | 9.41 | 11.04 | 7.43 | 68.7% | – | – |
| Betting line when predicted | 183 | 9.23 | 10.48 | 7.24 | 68.7% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin by about 10 points per game.

80 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines and actual starters, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

Every edge logged with the last prediction before kickoff, graded at the price and stake logged with it (live predictions only; backfilled games, and edges logged before edges were priced from the final prediction, are left out). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 2 | 0-2-0 | 0.4 | -0.39 | -100.0% | +5.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread line moved toward the model's early spread edge before kickoff: 5 of 7 games (71%). Lines moving toward the edge (closing line value) is the quickest sign that the model knows something the market doesn't yet.

### Week 13 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| KC @ LA | 23–20 | 17–10 | 54% | yes |
| LAC @ TB | 17–23 | 12–20 | 69% | yes |
| SF @ NYG | 27–20 | 33–23 | 71% | yes |
| WAS @ TEN | 23–20 | 20–27 | 39% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.5 | +4.0 | +0.6 | +0.9 | 1717 |
| 2 | SF | +5.0 | +5.3 | +0.2 | -0.5 | 1702 |
| 3 | JAX | +4.9 | +2.7 | +1.5 | +0.8 | 1632 |
| 4 | DET | +4.3 | +3.8 | -0.5 | +1.0 | 1618 |
| 5 | CHI | +4.1 | +2.2 | +0.4 | +1.4 | 1655 |
| 6 | SEA | +4.1 | -0.1 | +3.2 | +0.9 | 1637 |
| 7 | LA | +3.5 | +2.7 | +2.0 | -1.2 | 1611 |
| 8 | KC | +3.2 | +3.1 | +1.6 | -1.4 | 1620 |
| 9 | CIN | +2.3 | +3.3 | -1.3 | +0.3 | 1607 |
| 10 | HOU | +2.0 | -0.2 | +1.6 | +0.6 | 1549 |
| 11 | NE | +2.0 | +1.6 | +0.2 | +0.2 | 1558 |
| 12 | GB | +1.5 | +1.8 | +0.6 | -1.0 | 1530 |
| 13 | MIN | +1.3 | -3.0 | +2.9 | +1.5 | 1605 |
| 14 | DEN | +1.2 | -0.5 | +1.6 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.3 | 1459 |
| 16 | BAL | +0.2 | +1.4 | -0.3 | -1.0 | 1438 |
| 17 | NYG | -0.1 | -0.3 | +0.0 | +0.2 | 1492 |
| 18 | PIT | -0.6 | -1.2 | +0.6 | +0.1 | 1572 |
| 19 | TB | -0.6 | -1.5 | +0.6 | +0.3 | 1458 |
| 20 | CAR | -0.7 | +0.6 | -1.1 | -0.2 | 1490 |
| 21 | WAS | -0.9 | -0.4 | -0.9 | +0.4 | 1451 |
| 22 | PHI | -1.1 | -2.3 | +0.9 | +0.3 | 1426 |
| 23 | IND | -2.3 | -1.5 | -1.0 | +0.2 | 1369 |
| 24 | NYJ | -2.9 | -1.6 | -2.0 | +0.6 | 1377 |
| 25 | CLE | -3.0 | -3.7 | +1.0 | -0.3 | 1441 |
| 26 | ATL | -3.3 | -1.9 | -0.3 | -1.0 | 1410 |
| 27 | NO | -3.6 | -2.5 | -0.2 | -0.9 | 1389 |
| 28 | LAC | -4.4 | -4.1 | +0.0 | -0.3 | 1342 |
| 29 | MIA | -5.1 | -2.7 | -1.3 | -1.0 | 1325 |
| 30 | LV | -5.2 | -3.3 | -2.3 | +0.4 | 1411 |
| 31 | ARI | -5.5 | -2.6 | -1.8 | -1.1 | 1343 |
| 32 | TEN | -6.4 | -3.0 | -3.2 | -0.2 | 1314 |

## Current model fit

- Fitted on 1876 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.49 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 98% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
