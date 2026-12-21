# NFL score predictions

Updated Mon Dec 21, 2026 04:40 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 12/21 8:15 PM | NE @ KC | NE 13, KC 23 | KC 81% | NE +440 / KC -440 | 12.2 – 22.3 | 3–22 / 10–34 | KC -6.6 / KC -10.5 | 43.0 / 36.5 | no edge | no edge | Under 36.5 (-106): EV +7.1%, 55%, stake 1.9u | Tommy DeVito / Patrick Mahomes | wind 20 mph |

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 20, PHI 13 | HOU 72% | HOU -260 / PHI +260 | 21.5 – 14.8 | 10–33 / 6–25 | HOU -3.6 / HOU -7.0 | 38.1 / 36.5 | no edge | no edge | no edge | C.J. Stroud / Joe Milton III |  |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 61% | GB +160 / CHI -160 | 22.8 – 26.4 | 12–35 / 16–38 | CHI -4.0 / CHI -3.5 | 49.7 / 49.5 | no edge | no edge | no edge | Jordan Love / Caleb Williams |  |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 59% | BUF -145 / DEN +145 | 27.7 – 24.8 | 16–40 / 13–37 | BUF -2.2 / BUF -3.0 | 48.5 / 52.5 | no edge | no edge | no edge | Josh Allen / Bo Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 20, SEA 23 | SEA 63% | LA +170 / SEA -170 | 18.4 – 22.1 | 7–30 / 10–34 | SEA -4.8 / SEA -3.5 | 44.2 / 40.5 | no edge | no edge | no edge | Matthew Stafford / Sam Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 30, IND 24 | CIN 71% | CIN -240 / IND +240 | 30.1 – 23.4 | 19–42 / 13–35 | CIN -3.8 / CIN -7.0 | 48.9 / 53.5 | no edge | no edge | no edge | Joe Burrow / Anthony Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 72% | WAS +260 / MIN -260 | 17.3 – 24.2 | 7–28 / 13–37 | MIN -6.2 / MIN -7.0 | 41.5 / 41.5 | no edge | no edge | no edge | Jayden Daniels / Kirk Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 20, NO 23 | NO 69% | ARI +225 / NO -225 | 19.3 – 25.2 | 9–30 / 13–37 | NO -4.5 / NO -6.0 | 39.8 / 44.5 | no edge | no edge | no edge | Kedon Slovis / Spencer Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 23, PIT 20 | CAR 60% | CAR -150 / PIT +150 | 23.2 – 20.3 | 12–35 / 9–31 | CAR -2.7 / CAR -3.0 | 42.8 / 43.5 | no edge | no edge | no edge | Bryce Young / Will Howard |  |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 20, BAL 23 | BAL 58% | CLE +140 / BAL -140 | 18.9 – 21.6 | 9–30 / 10–33 | BAL -3.9 / BAL -2.5 | 40.2 / 40.5 | no edge | no edge | no edge | Shedeur Sanders / Jacoby Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 20, MIA 17 | LAC 65% | LAC -185 / MIA +185 | 22.4 – 18.0 | 10–34 / 7–29 | LAC -3.9 / LAC -4.5 | 39.2 / 41.5 | no edge | no edge | no edge | Justin Herbert / Kyle McCord | wind 15 mph |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 17, NYJ 20 | NYJ 59% | NE +145 / NYJ -145 | 18.8 – 21.7 | 7–30 / 10–33 | NYJ -2.8 / NYJ -3.0 | 41.9 / 40.5 | no edge | no edge | no edge | Tommy DeVito / Geno Smith |  |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 59% | TB -140 / ATL +140 | 22.7 – 19.8 | 12–34 / 9–31 | TB -1.9 / TB -3.0 | 41.4 / 42.5 | no edge | no edge | no edge | Baker Mayfield / Andy Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 58% | TEN +140 / LV -140 | 24.7 – 26.8 | 13–37 / 16–39 | TEN -0.6 / LV -2.5 | 44.0 / 51.5 | no edge | no edge | no edge | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 58% | SF -140 / KC +140 | 25.2 – 22.3 | 13–37 / 10–34 | SF -2.2 / SF -3.0 | 53.9 / 47.5 | no edge | no edge | no edge | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 27, DAL 24 | JAX 61% | JAX -155 / DAL +155 | 28.5 – 25.0 | 17–41 / 13–37 | JAX -3.2 / JAX -3.5 | 51.9 / 53.5 | no edge | no edge | no edge | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 24, DET 27 | DET 69% | NYG +225 / DET -225 | 21.7 – 27.8 | 10–34 / 16–41 | DET -7.4 / DET -6.0 | 48.9 / 49.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 223 | 9.33 | 10.48 | 7.27 | 67.9% | 0.209 | 84.3% |
| Model only (before blending) | 223 | 9.45 | 11.07 | 7.48 | 68.8% | – | – |
| Betting line when predicted | 223 | 9.32 | 10.50 | 7.27 | 67.9% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin by about 10 points per game.

80 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines and actual starters, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

Every edge logged with the last prediction before kickoff, graded at the price and stake logged with it (live predictions only; backfilled games, and edges logged before edges were priced from the final prediction, are left out). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 4 | 0-4-0 | 0.7 | -0.70 | -100.0% | +4.5% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread line moved toward the model's early spread edge before kickoff: 5 of 7 games (71%). Lines moving toward the edge (closing line value) is the quickest sign that the model knows something the market doesn't yet.

### Week 15 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| SF @ LAC | 30–20 | 31–21 | 78% | yes |
| SEA @ PHI | 27–13 | 25–17 | 82% | yes |
| CHI @ BUF | 27–30 | 28–34 | 59% | yes |
| ATL @ WAS | 20–23 | 22–21 | 34% | yes |
| BAL @ PIT | 17–20 | 13–13 | tie | yes |
| CIN @ CAR | 30–27 | 20–45 | 39% | no |
| CLE @ NYG | 17–20 | 13–21 | 58% | yes |
| IND @ TEN | 24–27 | 14–20 | 54% | yes |
| JAX @ HOU | 17–20 | 16–10 | 40% | yes |
| MIA @ GB | 17–31 | 7–28 | 85% | yes |
| NO @ TB | 20–27 | 32–20 | 30% | no |
| NYJ @ ARI | 23–20 | 35–14 | 62% | yes |
| DAL @ LA | 24–27 | 23–30 | 60% | yes |
| DEN @ LV | 27–20 | 31–30 | 70% | yes |
| DET @ MIN | 20–23 | 27–24 | 39% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.6 | +6.0 | +0.4 | -0.9 | 1725 |
| 2 | SEA | +5.5 | +0.9 | +3.2 | +1.4 | 1672 |
| 3 | BUF | +5.4 | +4.5 | -0.2 | +1.1 | 1726 |
| 4 | DET | +4.7 | +3.5 | +0.2 | +0.9 | 1649 |
| 5 | JAX | +4.5 | +1.3 | +2.6 | +0.7 | 1647 |
| 6 | CHI | +4.4 | +2.3 | +0.8 | +1.4 | 1668 |
| 7 | KC | +3.2 | +2.7 | +1.8 | -1.4 | 1595 |
| 8 | LA | +3.0 | +2.5 | +1.7 | -1.1 | 1604 |
| 9 | GB | +2.5 | +2.7 | +0.6 | -0.7 | 1548 |
| 10 | MIN | +2.0 | -3.0 | +3.7 | +1.3 | 1610 |
| 11 | NE | +2.0 | +0.9 | +0.7 | +0.4 | 1566 |
| 12 | DEN | +1.8 | -0.2 | +1.7 | +0.3 | 1631 |
| 13 | HOU | +1.0 | -1.3 | +1.7 | +0.6 | 1507 |
| 14 | CIN | +0.7 | +2.6 | -2.1 | +0.2 | 1553 |
| 15 | BAL | +0.3 | +0.8 | -0.0 | -0.5 | 1436 |
| 16 | CAR | +0.1 | +1.8 | -1.6 | -0.1 | 1530 |
| 17 | DAL | -0.3 | +3.8 | -3.7 | -0.3 | 1437 |
| 18 | NYG | -0.6 | +0.2 | -0.5 | -0.2 | 1498 |
| 19 | PIT | -0.7 | -1.8 | +0.9 | +0.2 | 1555 |
| 20 | TB | -1.0 | -1.5 | +0.5 | -0.0 | 1426 |
| 21 | WAS | -1.2 | -0.4 | -1.0 | +0.2 | 1457 |
| 22 | PHI | -1.9 | -2.3 | +0.3 | +0.1 | 1366 |
| 23 | CLE | -2.0 | -3.0 | +1.0 | -0.1 | 1478 |
| 24 | NYJ | -2.2 | -1.8 | -1.3 | +0.9 | 1406 |
| 25 | IND | -2.3 | -1.7 | -0.7 | +0.1 | 1390 |
| 26 | LAC | -3.7 | -3.6 | -0.3 | +0.1 | 1379 |
| 27 | NO | -3.9 | -2.3 | -0.4 | -1.1 | 1394 |
| 28 | ATL | -4.0 | -2.6 | -0.4 | -0.9 | 1392 |
| 29 | TEN | -5.3 | -2.2 | -2.8 | -0.3 | 1333 |
| 30 | LV | -5.6 | -3.1 | -2.8 | +0.2 | 1363 |
| 31 | MIA | -5.9 | -2.8 | -1.8 | -1.3 | 1303 |
| 32 | ARI | -6.2 | -3.0 | -2.0 | -1.2 | 1317 |

## Current model fit

- Fitted on 1916 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 90% for the margin, 100% for the total.
- Wind: -0.19 total points per mph above 10 mph at open-air stadiums.
