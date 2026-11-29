# NFL score predictions

Updated Sun Nov 29, 2026 04:17 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 12

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 11/29 4:25 PM | SEA @ SF | SEA 20, SF 17 | SEA 56% | SEA -125 / SF +125 | 20.8 – 19.3 | 10–32 / 9–30 | SEA -1.8 / SEA -1.5 | 44.3 / 40.5 | no edge | no edge | no edge | Sam Darnold / Mac Jones | wind 13 mph |
| Sun 11/29 4:25 PM | WAS @ ARI | WAS 24, ARI 17 | WAS 68% | WAS -215 / ARI +215 | 23.7 – 17.9 | 13–35 / 7–29 | WAS -3.4 / WAS -6.0 | 47.4 / 41.5 | no edge | no edge | no edge | Jayden Daniels / Josh Johnson |  |
| Sun 11/29 8:20 PM | LV @ CLE | LV 17, CLE 20 | CLE 71% | LV +250 / CLE -250 | 15.2 – 21.6 | 6–26 / 10–34 | CLE -10.2 / CLE -6.0 | 39.2 / 37.5 | no edge | no edge | no edge | Fernando Mendoza / Deshaun Watson | wind 14 mph |
| Mon 11/30 8:15 PM | CAR @ TB | CAR 20, TB 23 | TB 61% | CAR +155 / TB -155 | 20.2 – 23.3 | 10–31 / 13–35 | TB -4.4 / TB -3.0 | 47.3 / 43.5 | no edge | no edge | no edge | Bryce Young / Baker Mayfield |  |

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/03 8:15 PM | KC @ LA | KC 23, LA 20 | KC 54% | KC -115 / LA +115 | 22.4 – 21.2 | 10–34 / 10–33 | LA -2.3 / KC -1.5 | 48.5 / 43.5 | no edge | no edge | no edge | Patrick Mahomes / Matthew Stafford |  |
| Sun 12/06 1:00 PM | CIN @ CLE | CIN 27, CLE 24 | CIN 60% | CIN -145 / CLE +145 | 25.6 – 22.6 | 13–37 / 12–34 | CIN -3.0 / – | 48.1 / – | no line yet | no line yet | no line yet | Joe Burrow / Deshaun Watson |  |
| Sun 12/06 1:00 PM | DET @ ATL | DET 27, ATL 20 | DET 73% | DET -265 / ATL +265 | 27.3 – 19.9 | 16–40 / 9–31 | DET -7.4 / – | 47.2 / – | no line yet | no line yet | no line yet | Jared Goff / Michael Penix Jr. |  |
| Sun 12/06 1:00 PM | GB @ NO | GB 23, NO 20 | GB 63% | GB -175 / NO +175 | 24.7 – 20.7 | 13–37 / 10–31 | GB -4.1 / – | 45.4 / – | no line yet | no line yet | no line yet | Jordan Love / Tyler Shough |  |
| Sun 12/06 1:00 PM | JAX @ CHI | JAX 24, CHI 27 | CHI 57% | JAX +130 / CHI -130 | 23.1 – 25.1 | 12–35 / 13–37 | CHI -2.0 / – | 48.2 / – | no line yet | no line yet | no line yet | Trevor Lawrence / Caleb Williams |  |
| Sun 12/06 1:00 PM | LAC @ TB | LAC 17, TB 20 | TB 67% | LAC +205 / TB -205 | 17.0 – 22.3 | 6–28 / 10–34 | TB -5.3 / – | 39.3 / – | no line yet | no line yet | no line yet | Justin Herbert / Baker Mayfield |  |
| Sun 12/06 1:00 PM | SF @ NYG | SF 27, NYG 20 | SF 70% | SF -240 / NYG +240 | 28.3 – 21.8 | 16–41 / 10–33 | SF -6.5 / – | 50.0 / – | no line yet | no line yet | no line yet | Brock Purdy / J.J. McCarthy |  |
| Sun 12/06 1:00 PM | WAS @ TEN | WAS 23, TEN 20 | WAS 63% | WAS -165 / TEN +165 | 25.4 – 21.5 | 14–37 / 10–33 | WAS -3.9 / – | 46.8 / – | no line yet | no line yet | no line yet | Jayden Daniels / Cam Ward |  |
| Sun 12/06 4:05 PM | MIA @ DEN | MIA 13, DEN 23 | DEN 82% | MIA +455 / DEN -455 | 14.7 – 25.2 | 6–25 / 13–38 | DEN -10.5 / – | 39.8 / – | no line yet | no line yet | no line yet | Kyle McCord / Bo Nix |  |
| Sun 12/06 4:05 PM | PHI @ ARI | PHI 20, ARI 17 | PHI 58% | PHI -140 / ARI +140 | 20.0 – 17.5 | 9–31 / 7–28 | PHI -2.6 / – | 37.5 / – | no line yet | no line yet | no line yet | Joe Milton III / Carson Beck |  |
| Sun 12/06 4:25 PM | BUF @ NE | BUF 27, NE 24 | BUF 59% | BUF -145 / NE +145 | 26.6 – 23.9 | 15–38 / 13–35 | BUF -2.7 / – | 50.5 / – | no line yet | no line yet | no line yet | Josh Allen / Drake Maye |  |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 17, MIN 24 | MIN 71% | CAR +245 / MIN -245 | 17.9 – 24.7 | 7–30 / 13–37 | MIN -6.8 / – | 42.6 / – | no line yet | no line yet | no line yet | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 20, PIT 17 | HOU 63% | HOU -175 / PIT +175 | 21.6 – 17.7 | 10–34 / 7–29 | HOU -3.9 / – | 39.3 / – | no line yet | no line yet | no line yet | C.J. Stroud / Mason Rudolph |  |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 27 | SEA 64% | DAL +175 / SEA -175 | 22.7 – 27.1 | 11–34 / 16–39 | SEA -4.4 / – | 49.8 / – | no line yet | no line yet | no line yet | Dak Prescott / Sam Darnold |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 172 | 9.30 | 10.66 | 7.36 | 69.0% | 0.209 | 84.3% |
| Model only (before blending) | 172 | 9.45 | 11.25 | 7.55 | 69.6% | – | – |
| Betting line when predicted | 172 | 9.29 | 10.66 | 7.36 | 69.0% | – | – |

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
| NO @ CIN | 20–27 | 9–19 | 76% | yes |
| NYG @ IND | 23–20 | 34–30 | 66% | no |
| TEN @ JAX | 17–31 | 20–37 | 87% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.5 | +4.0 | +0.7 | +0.9 | 1717 |
| 2 | SF | +5.4 | +5.7 | +0.2 | -0.5 | 1677 |
| 3 | JAX | +4.6 | +2.4 | +1.6 | +0.7 | 1632 |
| 4 | DET | +4.3 | +3.8 | -0.5 | +1.0 | 1618 |
| 5 | CHI | +4.1 | +2.2 | +0.4 | +1.4 | 1655 |
| 6 | LA | +4.0 | +3.0 | +2.2 | -1.2 | 1638 |
| 7 | SEA | +3.8 | -0.0 | +3.0 | +0.8 | 1647 |
| 8 | KC | +2.8 | +3.0 | +1.4 | -1.6 | 1592 |
| 9 | CIN | +2.1 | +3.5 | -1.7 | +0.3 | 1607 |
| 10 | HOU | +2.0 | -0.2 | +1.6 | +0.6 | 1541 |
| 11 | NE | +1.5 | +1.4 | +0.1 | +0.1 | 1537 |
| 12 | GB | +1.4 | +1.8 | +0.7 | -1.0 | 1530 |
| 13 | MIN | +1.3 | -3.1 | +3.0 | +1.4 | 1605 |
| 14 | DEN | +1.2 | -0.5 | +1.6 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.3 | 1459 |
| 16 | BAL | +0.2 | +1.3 | -0.3 | -0.9 | 1446 |
| 17 | TB | -0.3 | -1.7 | +1.1 | +0.3 | 1482 |
| 18 | NYG | -0.4 | -0.6 | +0.2 | +0.0 | 1506 |
| 19 | PIT | -0.5 | -1.3 | +0.6 | +0.1 | 1572 |
| 20 | CAR | -1.2 | -0.1 | -1.0 | -0.2 | 1453 |
| 21 | PHI | -1.2 | -2.4 | +0.9 | +0.3 | 1426 |
| 22 | WAS | -1.2 | -0.3 | -1.3 | +0.3 | 1463 |
| 23 | IND | -2.1 | -1.7 | -0.8 | +0.4 | 1369 |
| 24 | CLE | -2.8 | -3.9 | +1.0 | +0.1 | 1460 |
| 25 | ATL | -3.2 | -2.1 | -0.3 | -0.9 | 1410 |
| 26 | NO | -3.2 | -2.1 | -0.3 | -0.8 | 1389 |
| 27 | NYJ | -3.5 | -1.5 | -2.4 | +0.4 | 1347 |
| 28 | LAC | -4.0 | -3.9 | +0.2 | -0.2 | 1376 |
| 29 | MIA | -4.4 | -2.1 | -1.4 | -0.9 | 1354 |
| 30 | ARI | -5.1 | -2.1 | -2.0 | -1.0 | 1363 |
| 31 | LV | -5.3 | -3.2 | -2.1 | +0.0 | 1391 |
| 32 | TEN | -6.1 | -3.1 | -3.0 | +0.0 | 1283 |

## Current model fit

- Fitted on 1865 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
