# NFL score predictions

Updated Sun Nov 29, 2026 05:39 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 12

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 11/29 8:20 PM | LV @ CLE | LV 17, CLE 20 | CLE 71% | LV +245 / CLE -245 | 15.5 – 21.8 | 6–26 / 10–34 | CLE -10.3 / CLE -6.0 | 39.3 / 37.5 | no edge | no edge | no edge | Fernando Mendoza / Deshaun Watson |  |
| Mon 11/30 8:15 PM | CAR @ TB | CAR 20, TB 23 | TB 61% | CAR +155 / TB -155 | 20.2 – 23.3 | 10–31 / 13–35 | TB -4.4 / TB -3.0 | 47.3 / 43.5 | no edge | no edge | no edge | Bryce Young / Baker Mayfield |  |

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/03 8:15 PM | KC @ LA | KC 23, LA 20 | KC 54% | KC -115 / LA +115 | 22.4 – 21.2 | 10–34 / 10–33 | LA -2.4 / KC -1.5 | 48.6 / 43.5 | no edge | no edge | no edge | Patrick Mahomes / Matthew Stafford |  |
| Sun 12/06 1:00 PM | CIN @ CLE | CIN 27, CLE 20 | CIN 70% | CIN -230 / CLE +230 | 25.4 – 19.2 | 14–38 / 9–30 | CIN -3.2 / CIN -6.5 | 47.6 / 44.5 | no edge | no edge | no edge | Joe Burrow / Deshaun Watson |  |
| Sun 12/06 1:00 PM | DET @ ATL | DET 27, ATL 24 | DET 62% | DET -160 / ATL +160 | 27.2 – 23.3 | 16–40 / 13–35 | DET -7.5 / DET -3.5 | 47.4 / 50.5 | no edge | no edge | no edge | Jared Goff / Michael Penix Jr. |  |
| Sun 12/06 1:00 PM | GB @ NO | GB 23, NO 20 | GB 67% | GB -200 / NO +200 | 25.5 – 20.0 | 13–38 / 9–31 | GB -4.5 / GB -5.5 | 44.8 / 45.5 | no edge | no edge | no edge | Jordan Love / Tyler Shough |  |
| Sun 12/06 1:00 PM | JAX @ CHI | JAX 24, CHI 27 | CHI 61% | JAX +155 / CHI -155 | 23.1 – 26.4 | 12–35 / 15–38 | CHI -1.6 / CHI -3.5 | 48.6 / 49.5 | no edge | no edge | no edge | Trevor Lawrence / Caleb Williams |  |
| Sun 12/06 1:00 PM | LAC @ TB | LAC 17, TB 23 | TB 68% | LAC +215 / TB -215 | 17.5 – 23.0 | 7–28 / 12–35 | TB -5.3 / TB -5.5 | 39.3 / 40.5 | no edge | no edge | no edge | Justin Herbert / Baker Mayfield |  |
| Sun 12/06 1:00 PM | SF @ NYG | SF 27, NYG 24 | SF 68% | SF -215 / NYG +215 | 28.2 – 22.2 | 16–41 / 10–34 | SF -6.0 / – | 50.5 / – | no line yet | no line yet | no line yet | Brock Purdy / J.J. McCarthy |  |
| Sun 12/06 1:00 PM | WAS @ TEN | WAS 27, TEN 24 | WAS 68% | WAS -215 / TEN +215 | 27.4 – 22.0 | 16–40 / 10–34 | WAS -4.3 / WAS -5.5 | 47.1 / 49.5 | no edge | no edge | no edge | Jayden Daniels / Cam Ward |  |
| Sun 12/06 4:05 PM | MIA @ DEN | MIA 13, DEN 27 | DEN 91% | MIA +995 / DEN -995 | 12.2 – 27.3 | 3–22 / 16–40 | DEN -11.3 / DEN -15.5 | 39.1 / 39.5 | no edge | no edge | no edge | Kyle McCord / Bo Nix |  |
| Sun 12/06 4:05 PM | PHI @ ARI | PHI 20, ARI 17 | PHI 59% | PHI -145 / ARI +145 | 20.0 – 17.4 | 10–31 / 7–28 | PHI -2.6 / – | 37.4 / – | no line yet | no line yet | no line yet | Joe Milton III / Carson Beck |  |
| Sun 12/06 4:25 PM | BUF @ NE | BUF 27, NE 24 | BUF 59% | BUF -145 / NE +145 | 26.6 – 23.9 | 16–38 / 13–35 | BUF -2.7 / – | 50.6 / – | no line yet | no line yet | no line yet | Josh Allen / Drake Maye |  |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 17, MIN 23 | MIN 71% | CAR +250 / MIN -250 | 18.0 – 24.7 | 7–29 / 13–37 | MIN -6.7 / – | 42.6 / – | no line yet | no line yet | no line yet | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 23, PIT 20 | HOU 60% | HOU -150 / PIT +150 | 22.3 – 19.2 | 10–34 / 9–31 | HOU -3.9 / HOU -3.0 | 39.3 / 41.5 | no edge | no edge | no edge | C.J. Stroud / Mason Rudolph |  |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 27 | SEA 64% | DAL +175 / SEA -175 | 22.7 – 27.1 | 10–34 / 16–39 | SEA -4.4 / – | 49.8 / – | no line yet | no line yet | no line yet | Dak Prescott / Sam Darnold |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 174 | 9.24 | 10.57 | 7.30 | 69.4% | 0.208 | 84.5% |
| Model only (before blending) | 174 | 9.40 | 11.19 | 7.50 | 69.9% | – | – |
| Betting line when predicted | 174 | 9.24 | 10.57 | 7.30 | 69.4% | – | – |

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

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.6 | +4.0 | +0.7 | +0.9 | 1717 |
| 2 | SF | +5.4 | +5.7 | +0.2 | -0.5 | 1677 |
| 3 | JAX | +5.0 | +2.7 | +1.5 | +0.9 | 1632 |
| 4 | DET | +4.3 | +3.8 | -0.6 | +1.0 | 1618 |
| 5 | CHI | +4.1 | +2.2 | +0.4 | +1.4 | 1655 |
| 6 | LA | +4.0 | +3.0 | +2.1 | -1.2 | 1638 |
| 7 | SEA | +3.8 | -0.0 | +3.0 | +0.8 | 1647 |
| 8 | KC | +2.8 | +3.0 | +1.4 | -1.6 | 1592 |
| 9 | CIN | +2.4 | +3.3 | -1.3 | +0.3 | 1607 |
| 10 | HOU | +2.0 | -0.2 | +1.6 | +0.6 | 1549 |
| 11 | NE | +1.5 | +1.4 | +0.0 | +0.1 | 1537 |
| 12 | GB | +1.5 | +1.8 | +0.7 | -1.0 | 1530 |
| 13 | MIN | +1.4 | -3.0 | +2.9 | +1.5 | 1605 |
| 14 | DEN | +1.2 | -0.5 | +1.6 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.3 | 1459 |
| 16 | BAL | +0.2 | +1.4 | -0.3 | -0.9 | 1438 |
| 17 | NYG | -0.1 | -0.4 | +0.1 | +0.2 | 1506 |
| 18 | TB | -0.3 | -1.7 | +1.1 | +0.3 | 1482 |
| 19 | PIT | -0.5 | -1.2 | +0.6 | +0.1 | 1572 |
| 20 | WAS | -1.2 | -0.2 | -1.3 | +0.4 | 1463 |
| 21 | PHI | -1.2 | -2.4 | +0.9 | +0.3 | 1426 |
| 22 | CAR | -1.2 | -0.0 | -1.0 | -0.2 | 1453 |
| 23 | IND | -2.4 | -1.6 | -1.0 | +0.2 | 1369 |
| 24 | CLE | -2.8 | -3.8 | +1.0 | +0.1 | 1460 |
| 25 | NYJ | -2.9 | -1.6 | -2.0 | +0.6 | 1377 |
| 26 | ATL | -3.3 | -2.0 | -0.3 | -1.0 | 1410 |
| 27 | NO | -3.6 | -2.5 | -0.2 | -0.9 | 1389 |
| 28 | LAC | -3.9 | -3.9 | +0.2 | -0.2 | 1376 |
| 29 | ARI | -5.1 | -2.1 | -2.0 | -1.0 | 1363 |
| 30 | MIA | -5.2 | -2.8 | -1.3 | -1.1 | 1325 |
| 31 | LV | -5.3 | -3.2 | -2.2 | +0.0 | 1391 |
| 32 | TEN | -6.4 | -3.0 | -3.2 | -0.1 | 1283 |

## Current model fit

- Fitted on 1867 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
