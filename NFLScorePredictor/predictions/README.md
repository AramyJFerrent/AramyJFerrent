# NFL score predictions

Updated Sun Dec 06, 2026 11:13 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 20, SEA 27 | SEA 69% | DAL +220 / SEA -220 | 22.3 – 28.7 | 10–34 / 17–41 | SEA -4.7 / SEA -6.5 | 47.8 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold | wind 12 mph |

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 67% | MIN -200 / NE +200 | 22.5 – 17.0 | 10–34 / 6–28 | MIN -4.5 / MIN -5.5 | 39.5 / 39.5 | no edge | no edge | no edge | Kirk Cousins / Tommy DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 64% | ATL +175 / CLE -175 | 15.9 – 20.2 | 6–27 / 9–31 | CLE -2.3 / CLE -4.5 | 36.3 / 36.5 | no edge | no edge | no edge | Michael Penix Jr. / Shedeur Sanders |  |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 27, MIA 10 | CHI 91% | CHI -1015 / MIA +1015 | 28.2 – 12.2 | 16–41 / 3–22 | CHI -11.7 / CHI -16.5 | 42.8 / 42.5 | no edge | no edge | Under 42.5 (-109): EV +9.5%, 57%, stake 2.6u | Caleb Williams / Kyle McCord | wind 21 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | DEN 60% | DEN -150 / NYJ +150 | 22.4 – 19.2 | 10–34 / 9–31 | DEN -0.5 / DEN -3.5 | 44.9 / 41.5 | no edge | no edge | no edge | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 56% | HOU -130 / WAS +130 | 23.4 – 21.6 | 13–36 / 10–34 | HOU -1.8 / – | 45.0 / – | no line yet | no line yet | no line yet | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 23 | PHI 60% | IND +150 / PHI -150 | 19.6 – 22.8 | 9–31 / 12–35 | PHI -0.2 / PHI -3.5 | 38.0 / 42.5 | no edge | no edge | no edge | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 23, CIN 20 | KC 54% | KC -120 / CIN +120 | 24.0 – 22.6 | 13–36 / 11–35 | KC -0.5 / KC -1.5 | 53.1 / 46.5 | no edge | no edge | no edge | Patrick Mahomes / Joe Burrow |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 20, CAR 27 | CAR 70% | NO +230 / CAR -230 | 19.5 – 26.0 | 9–31 / 13–38 | CAR -6.3 / CAR -6.5 | 43.7 / 45.5 | no edge | no edge | no edge | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 57% | TB +135 / BAL -135 | 20.5 – 23.0 | 10–32 / 11–34 | BAL -1.8 / BAL -2.5 | 44.4 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 24, DET 34 | DET 78% | TEN +360 / DET -360 | 22.6 – 32.8 | 10–34 / 20–45 | DET -11.9 / DET -10.0 | 49.5 / 55.5 | no edge | no edge | no edge | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 23 | LV 59% | LAC +145 / LV -145 | 20.1 – 23.3 | 10–31 / 12–35 | LV -0.3 / LV -3.5 | 38.3 / 43.5 | no edge | no edge | no edge | Justin Herbert / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 24, SF 27 | SF 61% | LA +155 / SF -155 | 22.0 – 25.6 | 10–34 / 13–38 | SF -4.1 / SF -3.5 | 52.9 / 47.5 | no edge | no edge | no edge | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 24 | SEA 72% | NYG +255 / SEA -255 | 16.8 – 23.7 | 6–27 / 13–36 | SEA -6.7 / SEA -7.0 | 41.4 / 40.5 | no edge | no edge | no edge | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 27, GB 24 | BUF 58% | BUF -140 / GB +140 | 26.0 – 23.5 | 14–38 / 13–36 | BUF -1.6 / BUF -2.5 | 50.3 / 49.5 | no edge | no edge | no edge | Josh Allen / Jordan Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 24 | JAX 78% | PIT +360 / JAX -360 | 15.8 – 24.9 | 6–27 / 13–37 | JAX -9.1 / – | 40.8 / – | no line yet | no line yet | no line yet | Mason Rudolph / Trevor Lawrence |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 191 | 9.29 | 10.58 | 7.30 | 68.4% | 0.211 | 84.3% |
| Model only (before blending) | 191 | 9.48 | 11.11 | 7.49 | 68.4% | – | – |
| Betting line when predicted | 191 | 9.29 | 10.59 | 7.30 | 68.4% | – | – |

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
| MIA @ DEN | 10–27 | 10–41 | 92% | no |
| PHI @ ARI | 20–17 | 38–39 | 39% | no |
| BUF @ NE | 27–20 | 24–26 | 25% | yes |
| CAR @ MIN | 20–27 | 17–30 | 69% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.2 | +3.9 | +0.5 | +0.8 | 1702 |
| 2 | SF | +5.2 | +5.7 | +0.0 | -0.6 | 1702 |
| 3 | CHI | +4.7 | +2.1 | +1.1 | +1.5 | 1678 |
| 4 | DET | +4.4 | +3.5 | -0.0 | +0.9 | 1629 |
| 5 | JAX | +4.2 | +1.8 | +1.7 | +0.7 | 1609 |
| 6 | SEA | +4.1 | -0.1 | +3.3 | +0.9 | 1637 |
| 7 | LA | +3.4 | +2.6 | +2.0 | -1.2 | 1611 |
| 8 | KC | +3.2 | +3.0 | +1.6 | -1.4 | 1620 |
| 9 | NE | +2.3 | +1.7 | +0.3 | +0.2 | 1573 |
| 10 | MIN | +2.0 | -2.4 | +3.0 | +1.4 | 1619 |
| 11 | GB | +2.0 | +1.9 | +0.7 | -0.7 | 1548 |
| 12 | HOU | +1.9 | -0.3 | +1.6 | +0.6 | 1549 |
| 13 | DEN | +1.7 | -0.1 | +1.6 | +0.3 | 1623 |
| 14 | CIN | +1.5 | +3.0 | -1.7 | +0.2 | 1567 |
| 15 | DAL | +0.3 | +3.8 | -3.2 | -0.2 | 1459 |
| 16 | BAL | +0.1 | +1.4 | -0.3 | -1.0 | 1438 |
| 17 | TB | -0.3 | -1.2 | +0.6 | +0.4 | 1458 |
| 18 | NYG | -0.3 | -0.2 | -0.3 | +0.2 | 1492 |
| 19 | PIT | -0.5 | -1.2 | +0.6 | +0.1 | 1572 |
| 20 | PHI | -1.1 | -2.1 | +0.8 | +0.2 | 1418 |
| 21 | CAR | -1.1 | +0.5 | -1.5 | -0.1 | 1476 |
| 22 | WAS | -1.4 | -0.6 | -1.3 | +0.4 | 1451 |
| 23 | CLE | -2.2 | -3.3 | +1.3 | -0.2 | 1481 |
| 24 | IND | -2.3 | -1.6 | -0.9 | +0.2 | 1369 |
| 25 | NYJ | -2.9 | -1.6 | -1.9 | +0.6 | 1377 |
| 26 | ATL | -3.6 | -2.6 | -0.1 | -0.9 | 1398 |
| 27 | NO | -3.9 | -2.5 | -0.3 | -1.2 | 1370 |
| 28 | LAC | -4.6 | -4.1 | -0.1 | -0.3 | 1342 |
| 29 | LV | -5.1 | -3.3 | -2.2 | +0.4 | 1411 |
| 30 | ARI | -5.4 | -2.4 | -2.0 | -1.0 | 1351 |
| 31 | MIA | -5.6 | -2.8 | -1.6 | -1.2 | 1317 |
| 32 | TEN | -5.9 | -2.5 | -3.2 | -0.2 | 1314 |

## Current model fit

- Fitted on 1884 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.83 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 98% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
