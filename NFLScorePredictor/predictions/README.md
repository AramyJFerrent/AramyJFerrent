# NFL score predictions

Updated Sun Dec 27, 2026 03:36 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 58% | TEN +135 / LV -135 | 24.5 – 27.0 | 13–37 / 16–39 | TEN -1.2 / LV -3.0 | 44.6 / 51.5 | no edge | no edge | no edge | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 57% | SF -135 / KC +135 | 24.9 – 22.6 | 13–37 / 10–34 | SF -1.1 / SF -2.5 | 54.3 / 47.5 | no edge | no edge | no edge | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 30, DAL 27 | JAX 59% | JAX -145 / DAL +145 | 29.8 – 26.7 | 17–42 / 15–39 | JAX -3.4 / JAX -3.0 | 51.7 / 56.5 | no edge | no edge | no edge | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 68% | NYG +215 / DET -215 | 22.1 – 28.4 | 10–34 / 17–41 | DET -8.1 / DET -6.0 | 50.4 / 50.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## 2026 Week 17

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/31 8:15 PM | BAL @ CIN | BAL 24, CIN 27 | CIN 66% | BAL +195 / CIN -195 | 22.9 – 28.0 | 12–34 / 16–41 | CIN -5.1 / – | 50.9 / – | no line yet | no line yet | no line yet | Jacoby Brissett / Joe Burrow |  |
| Sat 1/02 4:30 PM | WAS @ JAX | WAS 20, JAX 27 | JAX 69% | WAS +230 / JAX -230 | 19.6 – 26.0 | 9–31 / 13–38 | JAX -6.4 / – | 45.6 / – | no line yet | no line yet | no line yet | Jayden Daniels / Trevor Lawrence |  |
| Sat 1/02 8:00 PM | KC @ LAC | KC 23, LAC 20 | KC 65% | KC -185 / LAC +185 | 24.4 – 19.6 | 13–37 / 9–31 | KC -4.8 / – | 43.9 / – | no line yet | no line yet | no line yet | Patrick Mahomes / Justin Herbert |  |
| Sun 1/03 1:00 PM | BUF @ MIA | BUF 27, MIA 17 | BUF 84% | BUF -510 / MIA +510 | 28.3 – 16.1 | 16–41 / 6–27 | BUF -12.2 / – | 47.3 / – | no line yet | no line yet | no line yet | Josh Allen / Kyle McCord | wind 16 mph |
| Sun 1/03 1:00 PM | IND @ CLE | IND 17, CLE 20 | CLE 58% | IND +135 / CLE -135 | 17.8 – 20.3 | 7–29 / 10–31 | CLE -2.5 / – | 38.1 / – | no line yet | no line yet | no line yet | Anthony Richardson / Shedeur Sanders |  |
| Sun 1/03 1:00 PM | LA @ TB | LA 23, TB 20 | LA 58% | LA -135 / TB +135 | 22.4 – 20.2 | 10–34 / 9–31 | LA -2.2 / – | 44.5 / – | no line yet | no line yet | no line yet | Matthew Stafford / Baker Mayfield | wind 14 mph |
| Sun 1/03 1:00 PM | MIN @ NYJ | MIN 23, NYJ 20 | MIN 60% | MIN -150 / NYJ +150 | 22.0 – 18.8 | 10–34 / 9–30 | MIN -3.2 / – | 40.8 / – | no line yet | no line yet | no line yet | Kirk Cousins / Geno Smith |  |
| Sun 1/03 1:00 PM | NO @ ATL | NO 17, ATL 20 | ATL 59% | NO +145 / ATL -145 | 18.7 – 21.5 | 7–30 / 10–34 | ATL -2.8 / – | 40.2 / – | no line yet | no line yet | no line yet | Spencer Rattler / Daniel Jones |  |
| Sun 1/03 1:00 PM | NYG @ DAL | NYG 24, DAL 27 | DAL 59% | NYG +145 / DAL -145 | 25.1 – 28.2 | 13–37 / 16–41 | DAL -3.0 / – | 53.3 / – | no line yet | no line yet | no line yet | J.J. McCarthy / Dak Prescott |  |
| Sun 1/03 1:00 PM | PIT @ TEN | PIT 20, TEN 23 | TEN 51% | PIT +105 / TEN -105 | 19.9 – 20.2 | 9–31 / 10–32 | TEN -0.4 / – | 40.1 / – | no line yet | no line yet | no line yet | Will Howard / Cam Ward |  |
| Sun 1/03 1:00 PM | SEA @ CAR | SEA 23, CAR 20 | SEA 65% | SEA -185 / CAR +185 | 25.6 – 20.9 | 14–38 / 10–33 | SEA -4.7 / – | 46.6 / – | no line yet | no line yet | no line yet | Sam Darnold / Bryce Young |  |
| Sun 1/03 4:05 PM | LV @ ARI | LV 20, ARI 23 | ARI 54% | LV +115 / ARI -115 | 19.8 – 20.9 | 9–31 / 10–33 | ARI -1.1 / – | 40.7 / – | no line yet | no line yet | no line yet | Fernando Mendoza / Kedon Slovis |  |
| Sun 1/03 4:25 PM | DET @ CHI | DET 24, CHI 27 | CHI 58% | DET +135 / CHI -135 | 23.8 – 26.4 | 13–36 / 14–38 | CHI -2.6 / – | 50.2 / – | no line yet | no line yet | no line yet | Jared Goff / Caleb Williams |  |
| Sun 1/03 4:25 PM | PHI @ SF | PHI 17, SF 31 | SF 82% | PHI +460 / SF -460 | 17.8 – 29.3 | 7–29 / 17–42 | SF -11.5 / – | 47.1 / – | no line yet | no line yet | no line yet | Joe Milton III / Brock Purdy |  |
| Sun 1/03 8:20 PM | DEN @ NE | DEN 20, NE 17 | DEN 56% | DEN -130 / NE +130 | 21.2 – 19.2 | 10–33 / 9–31 | DEN -2.1 / – | 40.4 / – | no line yet | no line yet | no line yet | Bo Nix / Tommy DeVito |  |
| Mon 1/04 8:15 PM | HOU @ GB | HOU 20, GB 23 | GB 59% | HOU +145 / GB -145 | 20.9 – 23.5 | 10–33 / 13–36 | GB -2.6 / – | 44.4 / – | no line yet | no line yet | no line yet | C.J. Stroud / Jordan Love |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 230 | 9.23 | 10.44 | 7.19 | 68.0% | 0.210 | 84.3% |
| Model only (before blending) | 230 | 9.36 | 11.02 | 7.42 | 68.9% | – | – |
| Betting line when predicted | 230 | 9.23 | 10.44 | 7.20 | 68.0% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin by about 10 points per game.

80 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines and actual starters, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

Every edge logged with the last prediction before kickoff, graded at the price and stake logged with it (live predictions only; backfilled games, and edges logged before edges were priced from the final prediction, are left out). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 4 | 0-4-0 | 0.7 | -0.70 | -100.0% | +4.5% |
| Total | 1 | 0-1-0 | 1.9 | -1.88 | -100.0% | +7.1% |

Spread line moved toward the model's early spread edge before kickoff: 5 of 7 games (71%). Lines moving toward the edge (closing line value) is the quickest sign that the model knows something the market doesn't yet.

### Week 16 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| HOU @ PHI | 20–13 | 17–13 | 71% | yes |
| GB @ CHI | 24–27 | 19–21 | 60% | yes |
| BUF @ DEN | 27–24 | 24–20 | 60% | yes |
| LA @ SEA | 17–20 | 13–20 | 62% | yes |
| CIN @ IND | 30–23 | 41–23 | 76% | yes |
| WAS @ MIN | 17–24 | 17–10 | 29% | no |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SEA | +5.7 | +1.0 | +3.4 | +1.3 | 1685 |
| 2 | SF | +5.5 | +6.0 | +0.4 | -0.9 | 1725 |
| 3 | BUF | +5.4 | +4.7 | -0.3 | +1.0 | 1739 |
| 4 | DET | +4.6 | +3.5 | +0.2 | +0.9 | 1649 |
| 5 | JAX | +4.5 | +1.3 | +2.5 | +0.7 | 1647 |
| 6 | CHI | +4.4 | +2.2 | +0.9 | +1.3 | 1673 |
| 7 | KC | +2.8 | +2.4 | +1.7 | -1.3 | 1578 |
| 8 | LA | +2.7 | +2.2 | +1.6 | -1.1 | 1591 |
| 9 | GB | +2.5 | +2.5 | +0.6 | -0.7 | 1543 |
| 10 | NE | +2.3 | +1.0 | +0.9 | +0.3 | 1584 |
| 11 | DEN | +1.8 | -0.1 | +1.5 | +0.5 | 1617 |
| 12 | MIN | +1.5 | -3.2 | +3.4 | +1.3 | 1575 |
| 13 | HOU | +1.1 | -1.4 | +2.1 | +0.4 | 1518 |
| 14 | CIN | +1.1 | +2.8 | -2.0 | +0.3 | 1572 |
| 15 | BAL | +0.3 | +0.9 | -0.0 | -0.5 | 1436 |
| 16 | CAR | +0.1 | +1.8 | -1.6 | -0.1 | 1530 |
| 17 | DAL | -0.3 | +3.8 | -3.7 | -0.3 | 1437 |
| 18 | NYG | -0.6 | +0.2 | -0.6 | -0.2 | 1498 |
| 19 | PIT | -0.7 | -1.7 | +0.9 | +0.2 | 1555 |
| 20 | WAS | -0.8 | -0.0 | -1.0 | +0.2 | 1492 |
| 21 | TB | -0.9 | -1.4 | +0.5 | -0.0 | 1426 |
| 22 | PHI | -2.0 | -2.7 | +0.5 | +0.3 | 1354 |
| 23 | CLE | -2.0 | -3.0 | +1.0 | -0.1 | 1478 |
| 24 | NYJ | -2.3 | -1.8 | -1.3 | +0.9 | 1406 |
| 25 | IND | -2.7 | -1.9 | -0.8 | +0.0 | 1371 |
| 26 | LAC | -3.7 | -3.5 | -0.3 | +0.1 | 1379 |
| 27 | NO | -3.8 | -2.3 | -0.4 | -1.1 | 1394 |
| 28 | ATL | -3.9 | -2.6 | -0.4 | -0.9 | 1392 |
| 29 | TEN | -5.3 | -2.2 | -2.9 | -0.3 | 1333 |
| 30 | LV | -5.6 | -3.1 | -2.8 | +0.3 | 1363 |
| 31 | MIA | -5.8 | -2.7 | -1.8 | -1.3 | 1303 |
| 32 | ARI | -6.2 | -2.9 | -2.1 | -1.2 | 1317 |

## Current model fit

- Fitted on 1923 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.83 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 90% for the margin, 100% for the total.
- Wind: -0.19 total points per mph above 10 mph at open-air stadiums.
