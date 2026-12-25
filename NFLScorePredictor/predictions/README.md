# NFL score predictions

Updated Fri Dec 25, 2026 02:18 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 60% | BUF -150 / DEN +150 | 28.3 – 25.2 | 17–41 / 13–37 | BUF -3.3 / BUF -3.0 | 50.6 / 53.5 | no edge | no edge | no edge | Josh Allen / Bo Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 17, SEA 20 | SEA 62% | LA +165 / SEA -165 | 17.4 – 21.1 | 7–28 / 10–33 | SEA -4.6 / SEA -3.5 | 44.5 / 38.5 | no edge | no edge | no edge | Matthew Stafford / Sam Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 30, IND 23 | CIN 74% | CIN -285 / IND +285 | 30.7 – 22.8 | 19–43 / 12–34 | CIN -3.5 / CIN -8.5 | 50.7 / 53.5 | no edge | no edge | no edge | Joe Burrow / Anthony Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 72% | WAS +260 / MIN -260 | 17.7 – 24.8 | 7–29 / 13–37 | MIN -7.1 / MIN -7.0 | 43.0 / 42.5 | no edge | no edge | no edge | Jayden Daniels / Kirk Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 20, NO 26 | NO 70% | ARI +230 / NO -230 | 19.1 – 25.4 | 9–30 / 13–38 | NO -4.5 / NO -6.5 | 39.9 / 44.5 | no edge | no edge | no edge | Kedon Slovis / Spencer Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 23, PIT 20 | CAR 59% | CAR -145 / PIT +145 | 22.7 – 19.8 | 12–34 / 9–31 | CAR -2.7 / CAR -3.0 | 42.8 / 42.5 | no edge | no edge | no edge | Bryce Young / Will Howard |  |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 20, BAL 23 | BAL 60% | CLE +155 / BAL -155 | 19.2 – 22.3 | 9–30 / 10–34 | BAL -3.9 / BAL -3.0 | 40.2 / 41.5 | no edge | no edge | no edge | Shedeur Sanders / Jacoby Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 23, MIA 20 | LAC 64% | LAC -175 / MIA +175 | 23.5 – 19.0 | 13–35 / 9–31 | LAC -3.9 / LAC -4.5 | 39.3 / 42.5 | no edge | no edge | no edge | Justin Herbert / Kyle McCord |  |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 20, NYJ 23 | NYJ 60% | NE +150 / NYJ -150 | 19.3 – 22.2 | 9–31 / 10–34 | NYJ -2.0 / NYJ -3.0 | 42.4 / 41.5 | no edge | no edge | no edge | Tommy DeVito / Geno Smith |  |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 59% | TB -145 / ATL +145 | 22.7 – 19.8 | 11–34 / 10–31 | TB -1.7 / TB -3.0 | 41.6 / 42.5 | no edge | no edge | no edge | Baker Mayfield / Daniel Jones |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 59% | TEN +140 / LV -140 | 24.4 – 27.1 | 13–37 / 16–39 | TEN -0.6 / LV -3.0 | 44.0 / 51.5 | no edge | no edge | no edge | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 59% | SF -145 / KC +145 | 25.2 – 22.3 | 13–37 / 10–34 | SF -2.6 / SF -3.0 | 53.7 / 47.5 | no edge | no edge | no edge | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 30, DAL 27 | JAX 61% | JAX -160 / DAL +160 | 29.5 – 26.0 | 17–41 / 14–38 | JAX -3.2 / JAX -3.5 | 52.0 / 55.5 | no edge | no edge | no edge | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 24, DET 27 | DET 68% | NYG +215 / DET -215 | 22.2 – 28.3 | 10–34 / 16–41 | DET -7.4 / DET -6.0 | 49.0 / 50.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## 2026 Week 17

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/31 8:15 PM | BAL @ CIN | BAL 20, CIN 27 | CIN 70% | BAL +235 / CIN -235 | 21.9 – 28.6 | 10–34 / 17–41 | CIN -4.7 / CIN -7.0 | 50.9 / 50.5 | no edge | no edge | no edge | Jacoby Brissett / Joe Burrow |  |
| Sat 1/02 4:30 PM | WAS @ JAX | WAS 20, JAX 27 | JAX 72% | WAS +255 / JAX -255 | 19.5 – 27.0 | 9–31 / 15–39 | JAX -6.8 / JAX -7.5 | 45.5 / 46.5 | no edge | no edge | no edge | Jayden Daniels / Trevor Lawrence |  |
| Sat 1/02 8:00 PM | KC @ LAC | KC 27, LAC 20 | KC 72% | KC -255 / LAC +255 | 26.4 – 19.1 | 14–38 / 9–31 | KC -4.8 / KC -7.5 | 44.0 / 45.5 | no edge | no edge | no edge | Patrick Mahomes / Justin Herbert |  |
| Sun 1/03 1:00 PM | BUF @ MIA | BUF 30, MIA 13 | BUF 90% | BUF -870 / MIA +870 | 30.2 – 15.1 | 19–43 / 6–26 | BUF -12.2 / BUF -15.5 | 47.0 / 46.5 | no edge | no edge | Under 46.5 (-110): EV +3.3%, 54%, stake 0.9u | Josh Allen / Kyle McCord | wind 16 mph |
| Sun 1/03 1:00 PM | IND @ CLE | IND 20, CLE 23 | CLE 68% | IND +215 / CLE -215 | 17.5 – 23.0 | 7–28 / 12–35 | CLE -2.0 / CLE -6.0 | 38.2 / 40.5 | no edge | no edge | no edge | Anthony Richardson / Shedeur Sanders |  |
| Sun 1/03 1:00 PM | LA @ TB | LA 23, TB 20 | LA 63% | LA -170 / TB +170 | 23.3 – 19.0 | 12–35 / 9–30 | LA -2.4 / LA -4.5 | 44.8 / 42.5 | no edge | no edge | no edge | Matthew Stafford / Baker Mayfield |  |
| Sun 1/03 1:00 PM | MIN @ NYJ | MIN 23, NYJ 20 | MIN 62% | MIN -160 / NYJ +160 | 22.8 – 19.2 | 11–34 / 9–30 | MIN -3.7 / MIN -3.5 | 40.9 / 42.5 | no edge | no edge | no edge | Kirk Cousins / Geno Smith | wind 13 mph |
| Sun 1/03 1:00 PM | NO @ ATL | NO 20, ATL 23 | ATL 56% | NO +125 / ATL -125 | 21.9 – 23.6 | 10–34 / 13–35 | ATL -2.8 / ATL -1.5 | 40.2 / 45.5 | no edge | no edge | no edge | Spencer Rattler / Daniel Jones |  |
| Sun 1/03 1:00 PM | NYG @ DAL | NYG 24, DAL 27 | DAL 58% | NYG +135 / DAL -135 | 25.0 – 27.5 | 13–37 / 16–40 | DAL -3.1 / DAL -2.5 | 53.3 / 52.5 | no edge | no edge | no edge | J.J. McCarthy / Dak Prescott |  |
| Sun 1/03 1:00 PM | PIT @ TEN | PIT 23, TEN 20 | PIT 57% | PIT -135 / TEN +135 | 21.8 – 19.7 | 10–34 / 9–31 | TEN -0.5 / PIT -2.5 | 40.1 / 41.5 | no edge | no edge | no edge | Will Howard / Cam Ward |  |
| Sun 1/03 1:00 PM | SEA @ CAR | SEA 23, CAR 20 | SEA 61% | SEA -160 / CAR +160 | 25.0 – 21.5 | 13–37 / 10–33 | SEA -4.4 / SEA -3.5 | 46.9 / 46.5 | no edge | no edge | no edge | Sam Darnold / Bryce Young |  |
| Sun 1/03 4:05 PM | LV @ ARI | LV 23, ARI 20 | LV 59% | LV -145 / ARI +145 | 24.0 – 21.5 | 13–36 / 10–33 | ARI -1.1 / LV -3.0 | 40.7 / 45.5 | no edge | no edge | no edge | Fernando Mendoza / Kedon Slovis |  |
| Sun 1/03 4:25 PM | DET @ CHI | DET 24, CHI 27 | CHI 59% | DET +140 / CHI -140 | 23.9 – 26.5 | 13–36 / 15–38 | CHI -2.6 / – | 50.6 / – | no line yet | no line yet | no line yet | Jared Goff / Caleb Williams |  |
| Sun 1/03 4:25 PM | PHI @ SF | PHI 13, SF 30 | SF 92% | PHI +1110 / SF -1110 | 15.3 – 31.2 | 6–26 / 20–44 | SF -11.6 / SF -16.5 | 47.1 / 46.5 | no edge | no edge | no edge | Joe Milton III / Brock Purdy |  |
| Sun 1/03 8:20 PM | DEN @ NE | DEN 20, NE 17 | DEN 62% | DEN -160 / NE +160 | 21.1 – 17.8 | 10–33 / 7–29 | DEN -2.0 / DEN -3.5 | 40.2 / 39.5 | no edge | no edge | no edge | Bo Nix / Tommy DeVito | wind 13 mph |
| Mon 1/04 8:15 PM | HOU @ GB | HOU 20, GB 23 | GB 60% | HOU +150 / GB -150 | 21.0 – 23.7 | 10–32 / 13–36 | GB -2.7 / – | 44.7 / – | no line yet | no line yet | no line yet | C.J. Stroud / Jordan Love |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 225 | 9.31 | 10.45 | 7.25 | 67.7% | 0.210 | 84.2% |
| Model only (before blending) | 225 | 9.41 | 11.01 | 7.46 | 68.6% | – | – |
| Betting line when predicted | 225 | 9.31 | 10.46 | 7.25 | 67.7% | – | – |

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

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.5 | +6.0 | +0.4 | -0.9 | 1725 |
| 2 | SEA | +5.5 | +0.9 | +3.1 | +1.4 | 1672 |
| 3 | BUF | +5.4 | +4.5 | -0.3 | +1.1 | 1726 |
| 4 | DET | +4.7 | +3.5 | +0.2 | +0.9 | 1649 |
| 5 | JAX | +4.5 | +1.3 | +2.5 | +0.7 | 1647 |
| 6 | CHI | +4.4 | +2.3 | +0.7 | +1.4 | 1668 |
| 7 | LA | +3.0 | +2.5 | +1.6 | -1.1 | 1604 |
| 8 | KC | +2.8 | +2.4 | +1.7 | -1.3 | 1578 |
| 9 | GB | +2.5 | +2.7 | +0.5 | -0.7 | 1548 |
| 10 | NE | +2.3 | +1.0 | +0.9 | +0.3 | 1584 |
| 11 | MIN | +2.0 | -3.0 | +3.6 | +1.3 | 1610 |
| 12 | DEN | +1.8 | -0.1 | +1.7 | +0.3 | 1631 |
| 13 | HOU | +1.1 | -1.4 | +2.1 | +0.5 | 1518 |
| 14 | CIN | +0.7 | +2.6 | -2.1 | +0.2 | 1553 |
| 15 | BAL | +0.3 | +0.8 | -0.0 | -0.5 | 1436 |
| 16 | CAR | +0.1 | +1.8 | -1.6 | -0.1 | 1530 |
| 17 | DAL | -0.3 | +3.8 | -3.7 | -0.3 | 1437 |
| 18 | NYG | -0.6 | +0.2 | -0.6 | -0.2 | 1498 |
| 19 | PIT | -0.7 | -1.7 | +0.9 | +0.2 | 1555 |
| 20 | TB | -0.9 | -1.4 | +0.5 | -0.0 | 1426 |
| 21 | WAS | -1.2 | -0.3 | -1.1 | +0.2 | 1457 |
| 22 | PHI | -2.0 | -2.7 | +0.5 | +0.3 | 1354 |
| 23 | CLE | -2.0 | -3.0 | +1.0 | -0.1 | 1478 |
| 24 | NYJ | -2.2 | -1.8 | -1.3 | +0.9 | 1406 |
| 25 | IND | -2.3 | -1.7 | -0.7 | +0.1 | 1390 |
| 26 | LAC | -3.7 | -3.5 | -0.3 | +0.1 | 1379 |
| 27 | NO | -3.8 | -2.3 | -0.4 | -1.1 | 1394 |
| 28 | ATL | -3.9 | -2.6 | -0.4 | -0.9 | 1392 |
| 29 | TEN | -5.3 | -2.2 | -2.8 | -0.3 | 1333 |
| 30 | LV | -5.6 | -3.1 | -2.8 | +0.2 | 1363 |
| 31 | MIA | -5.8 | -2.7 | -1.8 | -1.3 | 1303 |
| 32 | ARI | -6.2 | -3.0 | -2.0 | -1.2 | 1317 |

## Current model fit

- Fitted on 1918 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 90% for the margin, 100% for the total.
- Wind: -0.19 total points per mph above 10 mph at open-air stadiums.
