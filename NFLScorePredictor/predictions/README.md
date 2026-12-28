# NFL score predictions

Updated Sun Dec 27, 2026 09:48 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 12/28 8:15 PM | NYG @ DET | NYG 24, DET 27 | DET 68% | NYG +210 / DET -210 | 22.1 – 28.4 | 10–34 / 16–41 | DET -8.2 / DET -6.0 | 50.4 / 50.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## 2026 Week 17

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/31 8:15 PM | BAL @ CIN | BAL 20, CIN 27 | CIN 69% | BAL +230 / CIN -230 | 21.8 – 28.7 | 10–34 / 16–41 | CIN -5.0 / CIN -7.0 | 50.8 / 50.5 | no edge | no edge | no edge | Jacoby Brissett / Joe Burrow |  |
| Sat 1/02 4:30 PM | WAS @ JAX | WAS 20, JAX 27 | JAX 70% | WAS +230 / JAX -230 | 19.7 – 26.1 | 9–31 / 14–38 | JAX -6.4 / – | 45.8 / – | no line yet | no line yet | no line yet | Jayden Daniels / Trevor Lawrence |  |
| Sat 1/02 8:00 PM | KC @ LAC | KC 27, LAC 20 | KC 72% | KC -260 / LAC +260 | 26.4 – 19.1 | 14–39 / 9–31 | KC -4.7 / KC -7.5 | 43.1 / 45.5 | no edge | no edge | no edge | Patrick Mahomes / Justin Herbert |  |
| Sun 1/03 1:00 PM | BUF @ MIA | BUF 30, MIA 13 | BUF 89% | BUF -810 / MIA +810 | 30.6 – 15.4 | 17–44 / 6–27 | BUF -12.3 / BUF -15.5 | 47.2 / 46.5 | no edge | no edge | no edge | Josh Allen / Kyle McCord | wind 12 mph |
| Sun 1/03 1:00 PM | IND @ CLE | IND 20, CLE 23 | CLE 68% | IND +210 / CLE -210 | 17.3 – 22.9 | 7–28 / 11–35 | CLE -2.3 / CLE -6.0 | 37.9 / 40.5 | no edge | no edge | no edge | Anthony Richardson / Shedeur Sanders |  |
| Sun 1/03 1:00 PM | LA @ TB | LA 23, TB 20 | LA 60% | LA -150 / TB +150 | 21.9 – 18.5 | 10–34 / 7–30 | LA -1.6 / LA -3.5 | 44.9 / 40.5 | no edge | no edge | no edge | Matthew Stafford / Baker Mayfield |  |
| Sun 1/03 1:00 PM | MIN @ NYJ | MIN 20, NYJ 17 | MIN 63% | MIN -175 / NYJ +175 | 21.9 – 17.6 | 10–34 / 7–29 | MIN -2.3 / MIN -4.5 | 41.3 / 39.5 | no edge | no edge | no edge | Kirk Cousins / Geno Smith |  |
| Sun 1/03 1:00 PM | NO @ ATL | NO 23, ATL 20 | NO 57% | NO -130 / ATL +130 | 23.3 – 21.2 | 12–35 / 10–33 | ATL -1.6 / NO -2.5 | 40.9 / 44.5 | no edge | no edge | no edge | Spencer Rattler / Daniel Jones |  |
| Sun 1/03 1:00 PM | NYG @ DAL | NYG 24, DAL 27 | DAL 59% | NYG +145 / DAL -145 | 25.1 – 28.2 | 13–37 / 16–41 | DAL -3.1 / – | 53.4 / – | no line yet | no line yet | no line yet | J.J. McCarthy / Dak Prescott |  |
| Sun 1/03 1:00 PM | PIT @ TEN | PIT 20, TEN 17 | PIT 55% | PIT -120 / TEN +120 | 19.8 – 18.6 | 9–31 / 7–30 | TEN -1.3 / PIT -1.5 | 38.1 / 38.5 | no edge | no edge | no edge | Will Howard / Cam Ward |  |
| Sun 1/03 1:00 PM | SEA @ CAR | SEA 23, CAR 20 | SEA 61% | SEA -160 / CAR +160 | 24.5 – 21.0 | 13–37 / 10–33 | SEA -4.2 / SEA -3.5 | 45.4 / 45.5 | no edge | no edge | no edge | Sam Darnold / Bryce Young |  |
| Sun 1/03 4:05 PM | LV @ ARI | LV 23, ARI 20 | LV 65% | LV -185 / ARI +185 | 25.7 – 20.8 | 13–38 / 10–33 | ARI -0.2 / LV -5.5 | 41.0 / 46.5 | no edge | no edge | no edge | Fernando Mendoza / Kedon Slovis |  |
| Sun 1/03 4:25 PM | DET @ CHI | DET 24, CHI 27 | CHI 64% | DET +180 / CHI -180 | 23.1 – 27.4 | 10–35 / 16–40 | CHI -2.6 / CHI -4.5 | 50.3 / 51.5 | no edge | no edge | no edge | Jared Goff / Caleb Williams | wind 15 mph |
| Sun 1/03 4:25 PM | PHI @ SF | PHI 13, SF 30 | SF 92% | PHI +1130 / SF -1130 | 14.3 – 31.2 | 3–24 / 19–44 | SF -11.2 / SF -17.5 | 46.3 / 45.5 | no edge | PHI (+1060): EV +4.2%, 9%, stake 0.1u | no edge | Joe Milton III / Brock Purdy |  |
| Sun 1/03 8:20 PM | DEN @ NE | DEN 20, NE 17 | DEN 62% | DEN -160 / NE +160 | 21.0 – 17.5 | 10–33 / 7–28 | DEN -3.0 / DEN -3.5 | 40.7 / 38.5 | no edge | no edge | no edge | Bo Nix / Tommy DeVito |  |
| Mon 1/04 8:15 PM | HOU @ GB | HOU 20, GB 23 | GB 63% | HOU +175 / GB -175 | 20.2 – 24.6 | 9–32 / 13–37 | GB -2.7 / GB -4.5 | 44.5 / 45.5 | no edge | no edge | no edge | C.J. Stroud / Jordan Love | wind 14 mph |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 238 | 9.30 | 10.47 | 7.23 | 68.6% | 0.209 | 83.8% |
| Model only (before blending) | 238 | 9.45 | 11.06 | 7.46 | 69.1% | – | – |
| Betting line when predicted | 238 | 9.30 | 10.47 | 7.23 | 68.6% | – | – |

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
| ARI @ NO | 20–27 | 16–41 | 69% | no |
| CAR @ PIT | 23–20 | 16–6 | 59% | no |
| CLE @ BAL | 20–23 | 20–23 | 59% | yes |
| LAC @ MIA | 23–20 | 22–20 | 64% | yes |
| NE @ NYJ | 17–20 | 0–34 | 59% | no |
| TB @ ATL | 23–20 | 26–9 | 59% | yes |
| TEN @ LV | 24–27 | 10–16 | 58% | no |
| SF @ KC | 27–24 | 9–20 | 43% | no |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SEA | +5.7 | +1.1 | +3.3 | +1.4 | 1685 |
| 2 | BUF | +5.4 | +4.8 | -0.4 | +1.0 | 1739 |
| 3 | SF | +5.2 | +5.4 | +0.5 | -0.7 | 1692 |
| 4 | DET | +4.6 | +3.6 | +0.2 | +0.9 | 1649 |
| 5 | JAX | +4.5 | +1.4 | +2.4 | +0.7 | 1647 |
| 6 | CHI | +4.5 | +2.3 | +0.8 | +1.3 | 1673 |
| 7 | KC | +3.0 | +2.2 | +2.2 | -1.4 | 1611 |
| 8 | LA | +2.7 | +2.2 | +1.5 | -1.1 | 1591 |
| 9 | GB | +2.5 | +2.6 | +0.6 | -0.7 | 1543 |
| 10 | DEN | +1.9 | +0.1 | +1.4 | +0.5 | 1617 |
| 11 | MIN | +1.6 | -3.1 | +3.3 | +1.3 | 1575 |
| 12 | NE | +1.4 | +0.8 | +0.4 | +0.2 | 1532 |
| 13 | CIN | +1.1 | +2.9 | -2.1 | +0.3 | 1572 |
| 14 | HOU | +1.1 | -1.3 | +2.0 | +0.4 | 1518 |
| 15 | CAR | +0.6 | +1.5 | -0.8 | -0.1 | 1560 |
| 16 | BAL | +0.5 | +0.8 | +0.1 | -0.4 | 1449 |
| 17 | DAL | -0.3 | +3.8 | -3.8 | -0.3 | 1437 |
| 18 | TB | -0.4 | -0.9 | +0.7 | -0.2 | 1456 |
| 19 | NYG | -0.6 | +0.2 | -0.6 | -0.2 | 1498 |
| 20 | WAS | -0.9 | +0.0 | -1.1 | +0.2 | 1492 |
| 21 | PIT | -1.3 | -2.6 | +1.2 | +0.2 | 1525 |
| 22 | NYJ | -1.3 | -1.2 | -1.1 | +1.0 | 1457 |
| 23 | PHI | -2.0 | -2.6 | +0.4 | +0.3 | 1354 |
| 24 | CLE | -2.1 | -3.1 | +1.1 | -0.2 | 1464 |
| 25 | IND | -2.7 | -1.8 | -0.9 | +0.0 | 1371 |
| 26 | NO | -3.3 | -1.7 | -0.2 | -1.4 | 1414 |
| 27 | LAC | -3.4 | -3.3 | -0.1 | -0.0 | 1389 |
| 28 | ATL | -4.4 | -2.7 | -0.9 | -0.8 | 1362 |
| 29 | LV | -5.3 | -2.8 | -2.6 | +0.2 | 1378 |
| 30 | TEN | -5.6 | -2.4 | -3.0 | -0.2 | 1319 |
| 31 | MIA | -6.0 | -2.9 | -1.9 | -1.2 | 1293 |
| 32 | ARI | -6.6 | -3.2 | -2.5 | -0.9 | 1297 |

## Current model fit

- Fitted on 1931 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.85 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 100% for the total.
- Wind: -0.19 total points per mph above 10 mph at open-air stadiums.
