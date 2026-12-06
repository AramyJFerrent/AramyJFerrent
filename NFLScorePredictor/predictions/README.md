# NFL score predictions

Updated Sun Dec 06, 2026 05:45 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 20, PIT 17 | HOU 59% | HOU -140 / PIT +140 | 19.0 – 16.5 | 9–30 / 6–27 | HOU -2.2 / HOU -2.5 | 40.5 / 36.5 | no edge | no edge | no edge | C.J. Stroud / Mason Rudolph | wind 15 mph |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 30 | SEA 70% | DAL +235 / SEA -235 | 22.2 – 29.0 | 10–34 / 17–41 | SEA -4.6 / SEA -7.0 | 48.0 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold |  |

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 68% | MIN -215 / NE +215 | 22.7 – 16.8 | 10–35 / 7–27 | MIN -4.7 / MIN -6.0 | 38.4 / 39.5 | no edge | no edge | no edge | Kirk Cousins / Tommy DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 61% | ATL +155 / CLE -155 | 16.8 – 20.1 | 6–27 / 9–31 | CLE -2.3 / CLE -3.5 | 36.3 / 37.5 | no edge | no edge | no edge | Michael Penix Jr. / Shedeur Sanders | wind 13 mph |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 30, MIA 13 | CHI 91% | CHI -985 / MIA +985 | 28.6 – 12.5 | 16–41 / 3–23 | CHI -11.4 / CHI -16.5 | 42.4 / 42.5 | no edge | MIA (+950): EV +4.0%, 10%, stake 0.1u | Under 42.5 (-110): EV +5.1%, 55%, stake 1.4u | Caleb Williams / Kyle McCord | wind 17 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 20, NYJ 23 | DEN 50% | DEN -100 / NYJ +100 | 22.3 – 22.4 | 10–34 / 10–34 | NYJ -0.1 / – | 44.6 / – | no line yet | no line yet | no line yet | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 60% | HOU -155 / WAS +155 | 23.4 – 20.1 | 12–35 / 10–31 | HOU -1.8 / HOU -3.5 | 45.1 / 43.5 | no edge | no edge | no edge | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 17 | PHI 50% | IND +100 / PHI -100 | 18.7 – 18.7 | 8–30 / 7–30 | IND -0.1 / – | 37.4 / – | no line yet | no line yet | no line yet | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 27, CIN 24 | KC 55% | KC -120 / CIN +120 | 24.5 – 23.1 | 13–37 / 12–35 | KC -0.4 / KC -1.5 | 53.2 / 47.5 | no edge | no edge | no edge | Patrick Mahomes / Joe Burrow |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 17, CAR 24 | CAR 70% | NO +235 / CAR -235 | 18.2 – 25.0 | 7–30 / 13–37 | CAR -6.7 / – | 43.2 / – | no line yet | no line yet | no line yet | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 54% | TB +120 / BAL -120 | 21.5 – 23.0 | 10–34 / 11–35 | BAL -1.8 / BAL -1.5 | 44.4 / 44.5 | no edge | no edge | no edge | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 23, DET 31 | DET 78% | TEN +350 / DET -350 | 22.3 – 32.1 | 10–34 / 20–44 | DET -11.9 / DET -9.5 | 49.5 / 54.5 | no edge | no edge | no edge | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 23 | LV 60% | LAC +150 / LV -150 | 19.1 – 22.3 | 9–30 / 10–34 | LV -0.3 / LV -3.5 | 38.2 / 41.5 | no edge | no edge | no edge | Justin Herbert / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 24, SF 27 | SF 63% | LA +170 / SF -170 | 22.0 – 25.6 | 10–34 / 14–38 | SF -4.1 / SF -3.5 | 53.0 / 47.5 | no edge | no edge | no edge | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 24 | SEA 71% | NYG +245 / SEA -245 | 18.2 – 25.2 | 7–30 / 13–38 | SEA -6.6 / SEA -7.0 | 41.4 / 43.5 | no edge | no edge | no edge | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 27, GB 24 | BUF 56% | BUF -130 / GB +130 | 26.2 – 24.2 | 14–38 / 13–36 | BUF -1.9 / – | 50.4 / – | no line yet | no line yet | no line yet | Josh Allen / Jordan Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 24 | JAX 71% | PIT +245 / JAX -245 | 17.4 – 24.1 | 7–29 / 13–37 | JAX -9.1 / JAX -6.5 | 40.7 / 41.5 | no edge | no edge | no edge | Mason Rudolph / Trevor Lawrence |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 187 | 9.30 | 10.47 | 7.27 | 68.8% | 0.210 | 84.8% |
| Model only (before blending) | 187 | 9.46 | 11.04 | 7.45 | 68.8% | – | – |
| Betting line when predicted | 187 | 9.29 | 10.48 | 7.27 | 68.8% | – | – |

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
| CIN @ CLE | 24–17 | 10–27 | 29% | no |
| DET @ ATL | 30–24 | 20–12 | 71% | yes |
| GB @ NO | 23–20 | 33–20 | 66% | yes |
| JAX @ CHI | 20–23 | 9–27 | 59% | yes |
| LAC @ TB | 17–23 | 12–20 | 69% | yes |
| SF @ NYG | 27–20 | 33–23 | 71% | yes |
| WAS @ TEN | 23–20 | 20–27 | 39% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.5 | +4.0 | +0.6 | +0.9 | 1717 |
| 2 | SF | +5.2 | +5.8 | -0.0 | -0.6 | 1702 |
| 3 | CHI | +4.7 | +2.1 | +1.0 | +1.5 | 1678 |
| 4 | DET | +4.5 | +3.6 | -0.0 | +0.9 | 1629 |
| 5 | JAX | +4.2 | +1.8 | +1.6 | +0.7 | 1609 |
| 6 | SEA | +4.1 | -0.1 | +3.3 | +0.9 | 1637 |
| 7 | LA | +3.4 | +2.7 | +2.0 | -1.2 | 1611 |
| 8 | KC | +3.2 | +3.1 | +1.6 | -1.4 | 1620 |
| 9 | NE | +2.0 | +1.6 | +0.2 | +0.2 | 1558 |
| 10 | HOU | +2.0 | -0.2 | +1.5 | +0.6 | 1549 |
| 11 | GB | +1.9 | +2.0 | +0.6 | -0.7 | 1548 |
| 12 | CIN | +1.6 | +3.0 | -1.7 | +0.2 | 1567 |
| 13 | MIN | +1.4 | -3.0 | +2.9 | +1.5 | 1605 |
| 14 | DEN | +1.2 | -0.5 | +1.5 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.8 | -3.3 | -0.2 | 1459 |
| 16 | BAL | +0.2 | +1.4 | -0.3 | -1.0 | 1438 |
| 17 | TB | -0.3 | -1.2 | +0.6 | +0.4 | 1458 |
| 18 | NYG | -0.3 | -0.2 | -0.4 | +0.2 | 1492 |
| 19 | PIT | -0.6 | -1.2 | +0.6 | +0.1 | 1572 |
| 20 | CAR | -0.6 | +0.6 | -1.1 | -0.2 | 1490 |
| 21 | PHI | -1.1 | -2.3 | +0.9 | +0.3 | 1426 |
| 22 | WAS | -1.4 | -0.5 | -1.3 | +0.4 | 1451 |
| 23 | CLE | -2.2 | -3.3 | +1.3 | -0.2 | 1481 |
| 24 | IND | -2.3 | -1.5 | -1.0 | +0.2 | 1369 |
| 25 | NYJ | -2.8 | -1.5 | -1.9 | +0.6 | 1377 |
| 26 | ATL | -3.6 | -2.6 | -0.1 | -0.9 | 1398 |
| 27 | NO | -3.9 | -2.5 | -0.3 | -1.2 | 1370 |
| 28 | LAC | -4.6 | -4.1 | -0.2 | -0.3 | 1342 |
| 29 | MIA | -5.1 | -2.7 | -1.3 | -1.1 | 1325 |
| 30 | LV | -5.1 | -3.2 | -2.3 | +0.4 | 1411 |
| 31 | ARI | -5.4 | -2.6 | -1.8 | -1.1 | 1343 |
| 32 | TEN | -5.9 | -2.5 | -3.2 | -0.2 | 1314 |

## Current model fit

- Fitted on 1880 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 98% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
