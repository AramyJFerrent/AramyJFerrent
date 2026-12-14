# NFL score predictions

Updated Sun Dec 13, 2026 11:23 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 20 | JAX 71% | PIT +245 / JAX -245 | 15.4 – 22.1 | 6–26 / 10–34 | JAX -8.2 / JAX -6.5 | 40.9 / 37.5 | no edge | no edge | no edge | Mason Rudolph / Trevor Lawrence |  |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/17 8:15 PM | SF @ LAC | SF 31, LAC 17 | SF 84% | SF -510 / LAC +510 | 29.8 – 17.7 | 17–42 / 7–29 | SF -8.3 / SF -12.5 | 49.2 / 47.5 | no edge | no edge | no edge | Brock Purdy / Justin Herbert |  |
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 24, PHI 14 | SEA 77% | SEA -340 / PHI +340 | 24.4 – 15.0 | 13–37 / 6–26 | SEA -8.5 / SEA -9.5 | 36.9 / 39.5 | no edge | no edge | no edge | Sam Darnold / Joe Milton III |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 24, BUF 27 | BUF 56% | CHI +130 / BUF -130 | 23.9 – 25.8 | 13–36 / 14–38 | BUF -1.9 / – | 49.7 / – | no line yet | no line yet | no line yet | Caleb Williams / Josh Allen |  |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 17, WAS 23 | WAS 69% | ATL +220 / WAS -220 | 17.3 – 23.2 | 7–28 / 12–35 | WAS -5.5 / WAS -6.0 | 43.9 / 40.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 20, PIT 23 | PIT 59% | BAL +145 / PIT -145 | 18.9 – 21.6 | 9–30 / 10–34 | BAL -0.2 / PIT -3.0 | 41.8 / 40.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 27, CAR 24 | CIN 59% | CIN -145 / CAR +145 | 27.7 – 24.4 | 16–40 / 13–37 | CIN -1.6 / CIN -3.5 | 53.7 / 52.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 17, NYG 20 | NYG 58% | CLE +140 / NYG -140 | 18.0 – 20.5 | 7–29 / 10–33 | NYG -2.5 / NYG -2.5 | 39.8 / 38.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 20, TEN 23 | TEN 53% | IND +110 / TEN -110 | 22.6 – 23.8 | 10–35 / 13–36 | IND -1.3 / TEN -1.5 | 44.3 / 46.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 27, HOU 24 | JAX 58% | JAX -135 / HOU +135 | 24.9 – 22.6 | 13–37 / 10–34 | JAX -0.3 / JAX -2.5 | 43.9 / 47.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 17, GB 27 | GB 83% | MIA +475 / GB -475 | 15.9 – 27.6 | 6–27 / 16–41 | GB -11.7 / – | 43.5 / – | no line yet | no line yet | no line yet | Kyle McCord / Jordan Love |  |
| Sun 12/20 1:00 PM | NO @ TB | NO 17, TB 24 | TB 70% | NO +235 / TB -235 | 18.0 – 24.6 | 7–29 / 13–37 | TB -7.5 / TB -6.5 | 41.6 / 44.5 | no edge | no edge | Under 44.5 (-110): EV +7.3%, 56%, stake 2.0u | Spencer Rattler / Baker Mayfield | wind 19 mph |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 60% | NYJ -150 / ARI +150 | 24.4 – 21.1 | 13–36 / 10–33 | NYJ -1.8 / NYJ -3.5 | 43.9 / 45.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 66% | DAL +195 / LA -195 | 23.1 – 28.4 | 11–35 / 16–41 | LA -3.4 / LA -5.5 | 53.2 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 23, LV 20 | DEN 67% | DEN -205 / LV +205 | 25.1 – 19.3 | 13–38 / 9–31 | DEN -8.1 / DEN -5.5 | 40.3 / 44.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 61% | DET +155 / MIN -155 | 21.5 – 24.9 | 10–34 / 13–37 | MIN -2.5 / MIN -3.5 | 44.4 / 46.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 13, KC 23 | KC 80% | NE +390 / KC -390 | 14.2 – 23.9 | 3–24 / 13–37 | KC -6.7 / KC -10.0 | 43.4 / 39.5 | no edge | no edge | Under 39.5 (-110): EV +5.9%, 55%, stake 1.6u | Tommy DeVito / Patrick Mahomes | wind 17 mph |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 206 | 9.44 | 10.66 | 7.38 | 67.8% | 0.210 | 84.0% |
| Model only (before blending) | 206 | 9.57 | 11.19 | 7.56 | 68.8% | – | – |
| Betting line when predicted | 206 | 9.44 | 10.67 | 7.38 | 67.8% | – | – |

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
| ATL @ CLE | 17–20 | 13–27 | 61% | yes |
| CHI @ MIA | 27–10 | 29–23 | 92% | no |
| DEN @ NYJ | 23–20 | 24–22 | 59% | yes |
| HOU @ WAS | 23–20 | 19–22 | 41% | yes |
| IND @ PHI | 20–23 | 27–0 | 42% | no |
| KC @ CIN | 27–24 | 20–30 | 43% | yes |
| NO @ CAR | 20–23 | 35–52 | 67% | no |
| TB @ BAL | 20–23 | 33–32 | 42% | yes |
| TEN @ DET | 20–30 | 24–31 | 77% | yes |
| LAC @ LV | 20–23 | 41–18 | 41% | no |
| LA @ SF | 20–27 | 12–27 | 67% | yes |
| NYG @ SEA | 13–23 | 10–38 | 77% | no |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.4 | +5.8 | +0.3 | -0.7 | 1718 |
| 2 | SEA | +5.4 | +0.6 | +3.5 | +1.3 | 1664 |
| 3 | BUF | +5.2 | +3.8 | +0.5 | +0.9 | 1702 |
| 4 | CHI | +4.6 | +2.0 | +1.1 | +1.5 | 1683 |
| 5 | DET | +4.4 | +3.5 | -0.1 | +1.0 | 1633 |
| 6 | JAX | +4.2 | +1.7 | +1.7 | +0.8 | 1609 |
| 7 | KC | +3.2 | +2.8 | +1.8 | -1.4 | 1595 |
| 8 | LA | +3.0 | +2.4 | +1.9 | -1.2 | 1595 |
| 9 | MIN | +2.3 | -2.7 | +3.7 | +1.3 | 1626 |
| 10 | NE | +1.9 | +0.9 | +0.6 | +0.3 | 1566 |
| 11 | DEN | +1.9 | -0.4 | +2.0 | +0.3 | 1628 |
| 12 | GB | +1.9 | +1.9 | +0.7 | -0.7 | 1548 |
| 13 | CIN | +1.4 | +2.7 | -1.6 | +0.3 | 1591 |
| 14 | HOU | +1.3 | -0.5 | +1.2 | +0.6 | 1522 |
| 15 | BAL | +0.4 | +1.4 | -0.4 | -0.6 | 1431 |
| 16 | PIT | -0.1 | -1.0 | +0.6 | +0.2 | 1583 |
| 17 | DAL | -0.3 | +3.5 | -3.6 | -0.3 | 1446 |
| 18 | TB | -0.4 | -1.0 | +0.6 | +0.0 | 1465 |
| 19 | CAR | -0.6 | +1.3 | -1.7 | -0.2 | 1492 |
| 20 | NYG | -1.0 | -0.2 | -0.6 | -0.1 | 1478 |
| 21 | WAS | -1.1 | -0.3 | -1.1 | +0.3 | 1467 |
| 22 | IND | -1.5 | -1.2 | -0.5 | +0.1 | 1413 |
| 23 | CLE | -1.6 | -2.9 | +1.4 | -0.1 | 1498 |
| 24 | PHI | -1.9 | -2.7 | +0.6 | +0.3 | 1374 |
| 25 | NYJ | -3.0 | -1.9 | -1.8 | +0.7 | 1372 |
| 26 | LAC | -3.6 | -3.4 | -0.1 | -0.1 | 1386 |
| 27 | ATL | -4.1 | -2.6 | -0.4 | -1.0 | 1382 |
| 28 | NO | -4.3 | -2.3 | -0.9 | -1.2 | 1354 |
| 29 | ARI | -5.4 | -2.5 | -2.0 | -1.0 | 1351 |
| 30 | MIA | -5.6 | -2.7 | -1.6 | -1.2 | 1312 |
| 31 | LV | -5.9 | -3.4 | -2.8 | +0.2 | 1366 |
| 32 | TEN | -6.0 | -2.4 | -3.3 | -0.3 | 1310 |

## Current model fit

- Fitted on 1899 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.83 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 90% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
