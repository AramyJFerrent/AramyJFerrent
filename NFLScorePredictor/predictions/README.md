# NFL score predictions

Updated Sun Nov 29, 2026 11:10 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 12

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 11/30 8:15 PM | CAR @ TB | CAR 20, TB 23 | TB 61% | CAR +160 / TB -160 | 20.0 – 23.6 | 9–31 / 13–35 | TB -4.5 / TB -3.5 | 47.4 / 43.5 | no edge | no edge | no edge | Bryce Young / Baker Mayfield |  |

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/03 8:15 PM | KC @ LA | KC 23, LA 20 | KC 53% | KC -115 / LA +115 | 22.4 – 21.2 | 10–34 / 10–33 | LA -2.3 / KC -1.5 | 48.8 / 43.5 | no edge | no edge | no edge | Patrick Mahomes / Matthew Stafford |  |
| Sun 12/06 1:00 PM | CIN @ CLE | CIN 27, CLE 24 | CIN 60% | CIN -150 / CLE +150 | 25.5 – 22.3 | 13–38 / 10–34 | CIN -3.2 / – | 47.7 / – | no line yet | no line yet | no line yet | Joe Burrow / Deshaun Watson |  |
| Sun 12/06 1:00 PM | DET @ ATL | DET 27, ATL 24 | DET 65% | DET -185 / ATL +185 | 28.1 – 23.3 | 16–41 / 12–35 | DET -7.6 / DET -4.5 | 47.5 / 51.5 | no edge | no edge | no edge | Jared Goff / Michael Penix Jr. |  |
| Sun 12/06 1:00 PM | GB @ NO | GB 27, NO 20 | GB 69% | GB -225 / NO +225 | 25.9 – 19.6 | 14–38 / 9–31 | GB -4.5 / GB -6.5 | 44.9 / 45.5 | no edge | no edge | no edge | Jordan Love / Tyler Shough |  |
| Sun 12/06 1:00 PM | JAX @ CHI | JAX 24, CHI 27 | CHI 60% | JAX +150 / CHI -150 | 23.0 – 26.4 | 12–35 / 14–38 | CHI -1.6 / CHI -3.5 | 48.7 / 49.5 | no edge | no edge | no edge | Trevor Lawrence / Caleb Williams |  |
| Sun 12/06 1:00 PM | LAC @ TB | LAC 17, TB 23 | TB 70% | LAC +235 / TB -235 | 17.0 – 23.4 | 7–28 / 13–36 | TB -5.6 / TB -6.5 | 39.4 / 40.5 | no edge | no edge | no edge | Justin Herbert / Baker Mayfield |  |
| Sun 12/06 1:00 PM | SF @ NYG | SF 23, NYG 20 | SF 68% | SF -210 / NYG +210 | 25.3 – 19.3 | 13–38 / 9–31 | SF -5.9 / SF -6.0 | 50.4 / 45.5 | no edge | no edge | no edge | Brock Purdy / J.J. McCarthy | wind 15 mph |
| Sun 12/06 1:00 PM | WAS @ TEN | WAS 27, TEN 24 | WAS 66% | WAS -195 / TEN +195 | 26.9 – 21.5 | 16–40 / 10–34 | WAS -4.5 / WAS -5.5 | 46.6 / 48.5 | no edge | no edge | no edge | Jayden Daniels / Cam Ward |  |
| Sun 12/06 4:05 PM | MIA @ DEN | MIA 13, DEN 27 | DEN 89% | MIA +775 / DEN -775 | 11.7 – 25.9 | 3–21 / 13–38 | DEN -11.3 / DEN -14.5 | 39.2 / 37.5 | no edge | no edge | no edge | Kyle McCord / Bo Nix |  |
| Sun 12/06 4:05 PM | PHI @ ARI | PHI 20, ARI 17 | PHI 62% | PHI -160 / ARI +160 | 21.0 – 17.5 | 10–33 / 7–28 | PHI -3.1 / PHI -3.5 | 36.9 / 38.5 | no edge | no edge | no edge | Joe Milton III / Carson Beck |  |
| Sun 12/06 4:25 PM | BUF @ NE | BUF 27, NE 17 | BUF 79% | BUF -370 / NE +370 | 26.8 – 17.1 | 15–40 / 6–28 | BUF -2.1 / BUF -10.5 | 50.7 / 44.5 | no edge | NE (+449): EV +5.7%, 19%, stake 0.3u | no edge | Josh Allen / Drake Maye | wind 14 mph |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 20, MIN 23 | MIN 67% | CAR +200 / MIN -200 | 18.9 – 24.5 | 9–30 / 13–37 | MIN -6.7 / MIN -5.5 | 42.7 / 43.5 | no edge | no edge | no edge | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 23, PIT 20 | HOU 60% | HOU -150 / PIT +150 | 22.3 – 19.2 | 10–34 / 9–30 | HOU -3.9 / HOU -3.0 | 39.3 / 41.5 | no edge | no edge | no edge | C.J. Stroud / Mason Rudolph |  |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 30 | SEA 68% | DAL +210 / SEA -210 | 22.6 – 28.9 | 10–35 / 17–41 | SEA -4.6 / SEA -6.5 | 49.5 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 177 | 9.26 | 10.47 | 7.27 | 69.3% | 0.207 | 84.5% |
| Model only (before blending) | 177 | 9.39 | 11.09 | 7.45 | 69.9% | – | – |
| Betting line when predicted | 177 | 9.25 | 10.48 | 7.27 | 69.3% | – | – |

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

### Week 12 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| GB @ LA | 20–23 | 13–26 | 59% | yes |
| CHI @ DET | 30–27 | 39–35 | 54% | yes |
| PHI @ DAL | 20–27 | 39–38 | 24% | no |
| KC @ BUF | 20–23 | 10–13 | 59% | yes |
| DEN @ PIT | 20–17 | 5–27 | 35% | no |
| ATL @ MIN | 17–23 | 14–28 | 72% | yes |
| BAL @ HOU | 20–27 | 23–26 | 69% | yes |
| NO @ CIN | 20–27 | 9–19 | 76% | yes |
| NYG @ IND | 23–20 | 34–30 | 66% | no |
| NYJ @ MIA | 20–17 | 23–12 | 67% | yes |
| TEN @ JAX | 17–31 | 20–37 | 87% | yes |
| NE @ LAC | 20–17 | 35–10 | 62% | no |
| SEA @ SF | 20–17 | 17–20 | 44% | yes |
| WAS @ ARI | 24–17 | 27–17 | 68% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.6 | +4.1 | +0.6 | +0.9 | 1717 |
| 2 | SF | +5.0 | +5.4 | +0.2 | -0.5 | 1688 |
| 3 | JAX | +5.0 | +2.7 | +1.5 | +0.9 | 1632 |
| 4 | DET | +4.3 | +3.9 | -0.6 | +1.0 | 1618 |
| 5 | CHI | +4.1 | +2.3 | +0.4 | +1.4 | 1655 |
| 6 | SEA | +4.1 | -0.1 | +3.2 | +0.9 | 1637 |
| 7 | LA | +4.0 | +3.1 | +2.1 | -1.2 | 1638 |
| 8 | KC | +2.8 | +3.0 | +1.3 | -1.6 | 1592 |
| 9 | CIN | +2.4 | +3.4 | -1.4 | +0.3 | 1607 |
| 10 | HOU | +2.0 | -0.2 | +1.5 | +0.6 | 1549 |
| 11 | NE | +2.0 | +1.6 | +0.2 | +0.1 | 1558 |
| 12 | GB | +1.5 | +1.8 | +0.6 | -1.0 | 1530 |
| 13 | MIN | +1.4 | -3.0 | +2.9 | +1.5 | 1605 |
| 14 | DEN | +1.1 | -0.5 | +1.5 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.3 | 1459 |
| 16 | BAL | +0.2 | +1.4 | -0.3 | -1.0 | 1438 |
| 17 | NYG | -0.1 | -0.3 | +0.0 | +0.2 | 1506 |
| 18 | TB | -0.2 | -1.6 | +1.1 | +0.3 | 1482 |
| 19 | PIT | -0.5 | -1.2 | +0.6 | +0.1 | 1572 |
| 20 | WAS | -0.9 | -0.4 | -0.9 | +0.4 | 1483 |
| 21 | PHI | -1.1 | -2.3 | +0.8 | +0.3 | 1426 |
| 22 | CAR | -1.2 | -0.0 | -1.0 | -0.2 | 1453 |
| 23 | IND | -2.3 | -1.5 | -1.0 | +0.2 | 1369 |
| 24 | CLE | -2.8 | -3.8 | +0.9 | +0.1 | 1460 |
| 25 | NYJ | -2.9 | -1.5 | -2.0 | +0.6 | 1377 |
| 26 | ATL | -3.3 | -1.9 | -0.4 | -1.0 | 1410 |
| 27 | NO | -3.6 | -2.5 | -0.2 | -0.9 | 1389 |
| 28 | LAC | -4.4 | -4.1 | +0.0 | -0.3 | 1354 |
| 29 | MIA | -5.2 | -2.8 | -1.4 | -1.1 | 1325 |
| 30 | LV | -5.3 | -3.1 | -2.2 | +0.0 | 1391 |
| 31 | ARI | -5.5 | -2.6 | -1.8 | -1.1 | 1343 |
| 32 | TEN | -6.4 | -3.0 | -3.2 | -0.1 | 1283 |

## Current model fit

- Fitted on 1870 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.48 points per point of net special-teams EPA.
- Weight on the betting line: 90% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
