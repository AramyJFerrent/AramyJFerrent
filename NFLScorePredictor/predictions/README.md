# NFL score predictions

Updated Sun Dec 20, 2026 02:58 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 62% | NYJ -165 / ARI +165 | 23.8 – 19.7 | 13–36 / 9–31 | NYJ -1.5 / NYJ -4.5 | 44.0 / 43.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 60% | DAL +150 / LA -150 | 24.1 – 27.4 | 13–37 / 16–40 | LA -2.0 / LA -3.5 | 54.4 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 27, LV 20 | DEN 70% | DEN -240 / LV +240 | 25.6 – 18.9 | 14–38 / 9–31 | DEN -7.8 / DEN -6.5 | 40.6 / 44.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 61% | DET +155 / MIN -155 | 20.9 – 24.5 | 10–33 / 13–37 | MIN -4.4 / MIN -3.5 | 43.7 / 45.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 10, KC 20 | KC 81% | NE +425 / KC -425 | 12.2 – 22.3 | 3–22 / 10–34 | KC -6.6 / KC -10.5 | 43.0 / 36.5 | no edge | no edge | Under 36.5 (-101): EV +7.7%, 54%, stake 1.9u | Tommy DeVito / Patrick Mahomes | wind 20 mph |

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 20, PHI 17 | HOU 62% | HOU -165 / PHI +165 | 20.6 – 16.7 | 10–32 / 6–27 | HOU -3.9 / – | 39.1 / – | no line yet | no line yet | no line yet | C.J. Stroud / Joe Milton III | wind 13 mph |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 63% | GB +175 / CHI -175 | 21.6 – 26.0 | 10–34 / 14–38 | CHI -4.4 / – | 49.4 / – | no line yet | no line yet | no line yet | Jordan Love / Caleb Williams | wind 13 mph |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 57% | BUF -135 / DEN +135 | 25.0 – 22.8 | 13–37 / 12–35 | BUF -2.2 / – | 47.9 / – | no line yet | no line yet | no line yet | Josh Allen / Bo Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 20, SEA 23 | SEA 64% | LA +180 / SEA -180 | 19.5 – 24.3 | 9–31 / 13–36 | SEA -4.8 / – | 43.8 / – | no line yet | no line yet | no line yet | Matthew Stafford / Sam Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 27, IND 24 | CIN 61% | CIN -155 / IND +155 | 26.2 – 22.5 | 14–38 / 10–34 | CIN -3.7 / – | 48.7 / – | no line yet | no line yet | no line yet | Joe Burrow / Anthony Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 70% | WAS +235 / MIN -235 | 17.7 – 24.2 | 7–29 / 13–36 | MIN -6.5 / – | 41.9 / – | no line yet | no line yet | no line yet | Jayden Daniels / Kirk Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 17, NO 20 | NO 59% | ARI +145 / NO -145 | 18.7 – 21.7 | 7–30 / 10–34 | NO -3.1 / – | 40.4 / – | no line yet | no line yet | no line yet | Kedon Slovis / Spencer Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 23, PIT 20 | CAR 52% | CAR -110 / PIT +110 | 21.8 – 20.9 | 10–34 / 10–33 | CAR -0.8 / – | 44.0 / – | no line yet | no line yet | no line yet | Bryce Young / Mason Rudolph | wind 12 mph |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 17, BAL 20 | BAL 62% | CLE +160 / BAL -160 | 18.3 – 22.1 | 7–30 / 10–34 | BAL -3.8 / – | 40.5 / – | no line yet | no line yet | no line yet | Shedeur Sanders / Jacoby Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 20, MIA 17 | LAC 62% | LAC -165 / MIA +165 | 20.8 – 17.1 | 10–33 / 6–28 | LAC -3.7 / – | 38.9 / – | no line yet | no line yet | no line yet | Justin Herbert / Kyle McCord | wind 12 mph |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 17, NYJ 20 | NYJ 56% | NE +125 / NYJ -125 | 18.8 – 20.9 | 8–30 / 10–33 | NYJ -2.1 / – | 42.1 / – | no line yet | no line yet | no line yet | Tommy DeVito / Geno Smith | wind 14 mph |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 59% | TB -140 / ATL +140 | 22.1 – 19.5 | 10–34 / 9–31 | TB -2.6 / – | 41.6 / – | no line yet | no line yet | no line yet | Baker Mayfield / Andy Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 23, LV 20 | TEN 51% | TEN -105 / LV +105 | 21.9 – 21.4 | 10–34 / 10–33 | TEN -0.5 / – | 43.3 / – | no line yet | no line yet | no line yet | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 57% | SF -130 / KC +130 | 28.1 – 25.8 | 16–40 / 14–38 | SF -2.3 / – | 53.9 / – | no line yet | no line yet | no line yet | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 27, DAL 24 | JAX 60% | JAX -150 / DAL +150 | 27.7 – 24.6 | 16–41 / 13–37 | JAX -3.1 / – | 52.3 / – | no line yet | no line yet | no line yet | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 73% | NYG +270 / DET -270 | 20.4 – 28.0 | 9–32 / 16–41 | DET -7.6 / – | 48.4 / – | no line yet | no line yet | no line yet | J.J. McCarthy / Jared Goff |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 211 | 9.31 | 10.59 | 7.32 | 68.6% | 0.207 | 83.9% |
| Model only (before blending) | 211 | 9.41 | 11.15 | 7.50 | 69.5% | – | – |
| Betting line when predicted | 211 | 9.31 | 10.60 | 7.32 | 68.6% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin by about 10 points per game.

80 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines and actual starters, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

Every edge logged with the last prediction before kickoff, graded at the price and stake logged with it (live predictions only; backfilled games, and edges logged before edges were priced from the final prediction, are left out). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 3 | 0-3-0 | 0.6 | -0.56 | -100.0% | +4.7% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread line moved toward the model's early spread edge before kickoff: 5 of 7 games (71%). Lines moving toward the edge (closing line value) is the quickest sign that the model knows something the market doesn't yet.

### Week 15 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| SF @ LAC | 30–20 | 31–21 | 78% | yes |
| SEA @ PHI | 27–13 | 25–17 | 82% | yes |
| CHI @ BUF | 27–30 | 28–34 | 59% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.6 | +6.0 | +0.4 | -0.9 | 1725 |
| 2 | SEA | +5.5 | +0.9 | +3.2 | +1.4 | 1672 |
| 3 | BUF | +5.4 | +4.4 | -0.2 | +1.1 | 1726 |
| 4 | JAX | +4.5 | +1.8 | +2.0 | +0.7 | 1632 |
| 5 | CHI | +4.4 | +2.2 | +0.8 | +1.4 | 1668 |
| 6 | DET | +4.4 | +3.4 | +0.0 | +1.0 | 1633 |
| 7 | KC | +3.2 | +2.7 | +1.9 | -1.4 | 1595 |
| 8 | LA | +3.0 | +2.3 | +1.9 | -1.2 | 1595 |
| 9 | MIN | +2.2 | -2.8 | +3.7 | +1.3 | 1626 |
| 10 | GB | +2.1 | +2.4 | +0.5 | -0.8 | 1539 |
| 11 | NE | +1.9 | +0.8 | +0.8 | +0.4 | 1566 |
| 12 | DEN | +1.9 | -0.4 | +2.0 | +0.3 | 1628 |
| 13 | CIN | +1.4 | +2.7 | -1.5 | +0.3 | 1591 |
| 14 | HOU | +1.3 | -0.6 | +1.3 | +0.6 | 1522 |
| 15 | BAL | +0.4 | +1.3 | -0.3 | -0.6 | 1431 |
| 16 | DAL | -0.3 | +3.4 | -3.4 | -0.3 | 1446 |
| 17 | TB | -0.5 | -1.1 | +0.6 | -0.0 | 1465 |
| 18 | PIT | -0.6 | -1.3 | +0.5 | +0.2 | 1560 |
| 19 | CAR | -0.7 | +1.2 | -1.6 | -0.2 | 1492 |
| 20 | NYG | -1.0 | -0.3 | -0.5 | -0.2 | 1478 |
| 21 | WAS | -1.1 | -0.4 | -1.0 | +0.3 | 1467 |
| 22 | IND | -1.6 | -1.3 | -0.4 | +0.1 | 1413 |
| 23 | CLE | -1.7 | -3.0 | +1.4 | -0.1 | 1498 |
| 24 | PHI | -1.9 | -2.4 | +0.4 | +0.1 | 1366 |
| 25 | NYJ | -3.0 | -2.0 | -1.7 | +0.7 | 1372 |
| 26 | LAC | -3.7 | -3.6 | -0.2 | +0.1 | 1379 |
| 27 | ATL | -4.1 | -2.7 | -0.4 | -1.0 | 1382 |
| 28 | NO | -4.4 | -2.4 | -0.8 | -1.2 | 1354 |
| 29 | ARI | -5.4 | -2.5 | -1.9 | -1.0 | 1351 |
| 30 | MIA | -5.6 | -2.8 | -1.6 | -1.2 | 1312 |
| 31 | LV | -5.9 | -3.5 | -2.6 | +0.3 | 1366 |
| 32 | TEN | -6.0 | -2.5 | -3.2 | -0.3 | 1310 |

## Current model fit

- Fitted on 1904 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 89% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
