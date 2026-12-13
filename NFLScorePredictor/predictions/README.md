# NFL score predictions

Updated Sun Dec 13, 2026 12:13 AM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 61% | ATL +155 / CLE -155 | 16.7 – 19.7 | 6–27 / 9–31 | CLE -3.0 / CLE -3.0 | 36.4 / 36.5 | no edge | no edge | no edge | Andy Dalton / Shedeur Sanders |  |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 27, MIA 10 | CHI 92% | CHI -1150 / MIA +1150 | 27.3 – 11.2 | 16–41 / 3–20 | CHI -11.5 / CHI -16.5 | 41.6 / 39.5 | no edge | no edge | no edge | Caleb Williams / Kyle McCord | wind 15 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | DEN 59% | DEN -140 / NYJ +140 | 22.7 – 19.9 | 10–34 / 9–31 | DEN -1.0 / DEN -3.0 | 45.6 / 42.5 | no edge | no edge | no edge | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 59% | HOU -140 / WAS +140 | 24.2 – 21.3 | 13–37 / 10–34 | HOU -1.0 / HOU -3.0 | 44.7 / 45.5 | no edge | no edge | no edge | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 23 | PHI 58% | IND +140 / PHI -140 | 19.9 – 22.6 | 9–31 / 10–34 | IND -1.3 / PHI -3.0 | 39.5 / 42.5 | no edge | no edge | no edge | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 27, CIN 24 | KC 57% | KC -135 / CIN +135 | 25.4 – 23.1 | 13–38 / 12–35 | CIN -0.1 / KC -2.5 | 53.5 / 48.5 | no edge | no edge | no edge | Patrick Mahomes / Joe Burrow |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 20, CAR 23 | CAR 67% | NO +205 / CAR -205 | 20.0 – 25.5 | 9–31 / 13–38 | CAR -6.5 / CAR -5.5 | 45.1 / 45.5 | no edge | no edge | no edge | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 58% | TB +135 / BAL -135 | 20.6 – 22.9 | 10–33 / 12–35 | BAL -1.1 / BAL -2.5 | 44.9 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 20, DET 30 | DET 77% | TEN +340 / DET -340 | 21.9 – 31.6 | 10–34 / 20–44 | DET -11.3 / DET -9.5 | 49.9 / 53.5 | no edge | no edge | no edge | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 23 | LV 59% | LAC +145 / LV -145 | 20.3 – 23.2 | 10–31 / 12–35 | LV -1.3 / LV -3.0 | 38.7 / 43.5 | no edge | no edge | no edge | Justin Herbert / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 20, SF 27 | SF 67% | LA +205 / SF -205 | 20.6 – 26.0 | 10–32 / 14–38 | SF -5.1 / SF -5.5 | 54.2 / 46.5 | no edge | no edge | no edge | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 13, SEA 23 | SEA 77% | NYG +340 / SEA -340 | 15.2 – 24.4 | 6–26 / 13–37 | SEA -5.9 / SEA -9.5 | 41.9 / 39.5 | no edge | no edge | no edge | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 27, GB 24 | BUF 59% | BUF -145 / GB +145 | 26.5 – 24.0 | 15–38 / 13–36 | BUF -2.7 / BUF -2.5 | 50.6 / 50.5 | no edge | no edge | no edge | Josh Allen / Jordan Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 20 | JAX 71% | PIT +245 / JAX -245 | 15.4 – 22.1 | 6–27 / 10–34 | JAX -8.4 / JAX -6.5 | 41.3 / 37.5 | no edge | no edge | no edge | Mason Rudolph / Trevor Lawrence |  |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/17 8:15 PM | SF @ LAC | SF 30, LAC 16 | SF 85% | SF -575 / LAC +575 | 29.8 – 16.7 | 17–43 / 6–28 | SF -9.0 / SF -13.5 | 48.6 / 46.5 | no edge | no edge | no edge | Brock Purdy / Justin Herbert |  |
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 24, PHI 17 | SEA 72% | SEA -250 / PHI +250 | 23.7 – 16.7 | 13–36 / 6–27 | SEA -6.8 / SEA -7.0 | 37.0 / 40.5 | no edge | no edge | no edge | Sam Darnold / Joe Milton III |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 24, BUF 27 | BUF 55% | CHI +120 / BUF -120 | 25.5 – 27.0 | 13–38 / 15–40 | BUF -1.9 / BUF -1.5 | 50.0 / 52.5 | no edge | no edge | no edge | Caleb Williams / Josh Allen |  |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 20, WAS 23 | WAS 67% | ATL +205 / WAS -205 | 18.5 – 24.0 | 7–30 / 13–36 | WAS -4.7 / WAS -5.5 | 43.4 / 42.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 20, PIT 23 | PIT 57% | BAL +135 / PIT -135 | 19.1 – 21.4 | 9–31 / 10–34 | PIT -0.2 / PIT -2.5 | 41.6 / 40.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 27, CAR 24 | CIN 61% | CIN -155 / CAR +155 | 26.6 – 23.2 | 14–40 / 12–35 | CIN -2.2 / CIN -3.5 | 53.0 / 50.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young | wind 14 mph |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 17, NYG 20 | NYG 61% | CLE +155 / NYG -155 | 18.7 – 21.8 | 7–30 / 10–34 | NYG -3.8 / NYG -3.0 | 38.7 / 40.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 20, TEN 23 | TEN 57% | IND +135 / TEN -135 | 22.1 – 24.4 | 10–34 / 13–37 | IND -0.2 / TEN -2.5 | 43.8 / 46.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 27, HOU 24 | JAX 55% | JAX -120 / HOU +120 | 24.4 – 23.0 | 13–37 / 12–35 | PK / JAX -1.5 | 44.1 / 47.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 13, GB 27 | GB 88% | MIA +755 / GB -755 | 13.8 – 28.1 | 3–24 / 16–41 | GB -12.1 / GB -14.5 | 43.2 / 42.5 | no edge | no edge | no edge | Kyle McCord / Jordan Love | wind 13 mph |
| Sun 12/20 1:00 PM | NO @ TB | NO 17, TB 24 | TB 69% | NO +225 / TB -225 | 17.0 – 23.1 | 7–28 / 12–35 | TB -7.6 / TB -6.0 | 40.2 / 42.5 | no edge | no edge | Under 42.5 (-109): EV +9.7%, 57%, stake 2.7u | Spencer Rattler / Baker Mayfield | wind 22 mph |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 60% | NYJ -150 / ARI +150 | 24.2 – 21.3 | 13–37 / 10–33 | NYJ -2.0 / NYJ -3.0 | 44.5 / 45.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 68% | DAL +215 / LA -215 | 22.6 – 28.9 | 10–34 / 17–41 | LA -3.7 / LA -6.5 | 53.2 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 23, LV 20 | DEN 65% | DEN -190 / LV +190 | 24.1 – 19.4 | 13–37 / 9–31 | DEN -7.5 / DEN -4.5 | 40.0 / 43.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 58% | DET +135 / MIN -135 | 21.5 – 24.0 | 10–33 / 13–37 | MIN -2.5 / MIN -2.5 | 44.5 / 45.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 17, KC 24 | KC 75% | NE +295 / KC -295 | 16.6 – 24.9 | 6–27 / 13–38 | KC -6.8 / KC -8.5 | 43.7 / 41.5 | no edge | no edge | no edge | Tommy DeVito / Patrick Mahomes |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 194 | 9.30 | 10.61 | 7.33 | 68.4% | 0.210 | 84.5% |
| Model only (before blending) | 194 | 9.48 | 11.15 | 7.53 | 68.4% | – | – |
| Betting line when predicted | 194 | 9.29 | 10.63 | 7.33 | 68.4% | – | – |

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

### Week 14 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| MIN @ NE | 20–17 | 10–9 | 65% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.2 | +3.9 | +0.5 | +0.8 | 1702 |
| 2 | SF | +5.2 | +5.7 | +0.0 | -0.6 | 1702 |
| 3 | SEA | +4.7 | +0.3 | +3.4 | +1.0 | 1650 |
| 4 | CHI | +4.7 | +2.1 | +1.0 | +1.5 | 1678 |
| 5 | DET | +4.4 | +3.5 | -0.0 | +0.9 | 1629 |
| 6 | JAX | +4.2 | +1.8 | +1.6 | +0.7 | 1609 |
| 7 | LA | +3.4 | +2.6 | +2.0 | -1.2 | 1611 |
| 8 | KC | +3.2 | +3.0 | +1.6 | -1.4 | 1620 |
| 9 | MIN | +2.2 | -2.6 | +3.6 | +1.3 | 1626 |
| 10 | GB | +2.0 | +2.0 | +0.7 | -0.7 | 1548 |
| 11 | NE | +1.9 | +1.0 | +0.6 | +0.3 | 1566 |
| 12 | DEN | +1.8 | -0.1 | +1.7 | +0.3 | 1623 |
| 13 | HOU | +1.6 | -0.2 | +1.4 | +0.5 | 1538 |
| 14 | CIN | +1.5 | +2.9 | -1.7 | +0.2 | 1567 |
| 15 | BAL | +0.1 | +1.4 | -0.3 | -1.0 | 1438 |
| 16 | PIT | -0.1 | -0.9 | +0.6 | +0.2 | 1583 |
| 17 | DAL | -0.2 | +3.6 | -3.6 | -0.3 | 1446 |
| 18 | TB | -0.3 | -1.2 | +0.6 | +0.4 | 1458 |
| 19 | NYG | -0.4 | -0.2 | -0.4 | +0.2 | 1492 |
| 20 | PHI | -1.0 | -2.1 | +0.8 | +0.2 | 1418 |
| 21 | CAR | -1.1 | +0.5 | -1.6 | -0.1 | 1476 |
| 22 | WAS | -1.4 | -0.5 | -1.3 | +0.4 | 1451 |
| 23 | CLE | -2.2 | -3.3 | +1.3 | -0.2 | 1481 |
| 24 | IND | -2.3 | -1.5 | -1.0 | +0.2 | 1369 |
| 25 | NYJ | -2.9 | -1.6 | -2.0 | +0.6 | 1377 |
| 26 | ATL | -3.5 | -2.5 | -0.1 | -0.9 | 1398 |
| 27 | NO | -3.9 | -2.5 | -0.3 | -1.2 | 1370 |
| 28 | LAC | -4.5 | -4.1 | -0.1 | -0.3 | 1342 |
| 29 | LV | -5.1 | -3.3 | -2.2 | +0.4 | 1411 |
| 30 | ARI | -5.4 | -2.4 | -2.0 | -1.0 | 1351 |
| 31 | MIA | -5.6 | -2.7 | -1.7 | -1.2 | 1317 |
| 32 | TEN | -6.0 | -2.5 | -3.3 | -0.2 | 1314 |

## Current model fit

- Fitted on 1887 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.83 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
