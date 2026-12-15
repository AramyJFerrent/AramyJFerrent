# NFL score predictions

Updated Tue Dec 15, 2026 11:43 AM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/17 8:15 PM | SF @ LAC | SF 30, LAC 20 | SF 79% | SF -370 / LAC +370 | 30.4 – 20.1 | 19–44 / 9–31 | SF -8.3 / SF -10.5 | 49.2 / 50.5 | no edge | no edge | no edge | Brock Purdy / Justin Herbert |  |
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 27, PHI 13 | SEA 82% | SEA -475 / PHI +475 | 25.3 – 14.1 | 13–38 / 3–24 | SEA -8.5 / SEA -11.5 | 36.9 / 39.5 | no edge | no edge | no edge | Sam Darnold / Joe Milton III |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 27, BUF 30 | BUF 58% | CHI +135 / BUF -135 | 27.0 – 29.4 | 16–40 / 17–42 | BUF -1.9 / BUF -2.5 | 50.5 / 56.5 | no edge | no edge | no edge | Caleb Williams / Josh Allen |  |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 20, WAS 23 | WAS 67% | ATL +200 / WAS -200 | 18.0 – 23.5 | 7–30 / 12–36 | WAS -5.5 / WAS -5.5 | 43.9 / 41.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 17, PIT 20 | PIT 57% | BAL +130 / PIT -130 | 18.2 – 20.3 | 7–30 / 10–32 | BAL -0.6 / PIT -2.5 | 41.7 / 38.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 30, CAR 27 | CIN 60% | CIN -150 / CAR +150 | 29.4 – 26.1 | 17–42 / 14–38 | CIN -1.5 / CIN -3.5 | 53.7 / 55.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 17, NYG 20 | NYG 60% | CLE +150 / NYG -150 | 18.3 – 21.2 | 7–30 / 10–33 | NYG -2.5 / NYG -3.0 | 39.8 / 39.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 24, TEN 27 | TEN 53% | IND +115 / TEN -115 | 23.6 – 24.8 | 13–36 / 13–37 | IND -1.3 / TEN -1.5 | 44.3 / 48.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 20, HOU 23 | HOU 60% | JAX +150 / HOU -150 | 19.7 – 22.8 | 9–31 / 12–35 | JAX -0.7 / HOU -3.5 | 43.9 / 42.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 13, GB 27 | GB 87% | MIA +665 / GB -665 | 13.9 – 27.2 | 3–24 / 15–40 | GB -12.0 / GB -13.5 | 44.3 / 42.5 | no edge | no edge | Under 42.5 (-108): EV +5.3%, 55%, stake 1.4u | Kyle McCord / Jordan Love | wind 18 mph |
| Sun 12/20 1:00 PM | NO @ TB | NO 17, TB 23 | TB 70% | NO +230 / TB -230 | 17.9 – 24.6 | 7–30 / 13–37 | TB -7.5 / TB -6.5 | 41.6 / 42.5 | no edge | no edge | no edge | Spencer Rattler / Baker Mayfield |  |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 60% | NYJ -150 / ARI +150 | 23.4 – 20.1 | 12–35 / 9–31 | NYJ -1.8 / NYJ -3.5 | 43.9 / 43.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 60% | DAL +150 / LA -150 | 24.0 – 27.5 | 13–36 / 16–40 | LA -3.4 / LA -3.5 | 53.2 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 27, LV 20 | DEN 70% | DEN -230 / LV +230 | 25.6 – 18.9 | 13–38 / 9–30 | DEN -8.1 / DEN -6.5 | 40.3 / 44.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 60% | DET +155 / MIN -155 | 21.0 – 24.4 | 10–33 / 13–37 | MIN -2.5 / MIN -3.5 | 44.4 / 45.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 13, KC 23 | KC 81% | NE +430 / KC -430 | 13.2 – 23.3 | 3–23 / 12–35 | KC -6.8 / KC -10.5 | 43.3 / 38.5 | no edge | no edge | Under 38.5 (-107): EV +6.6%, 55%, stake 1.8u | Tommy DeVito / Patrick Mahomes | wind 21 mph |

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 20, PHI 17 | HOU 64% | HOU -180 / PHI +180 | 20.0 – 15.7 | 9–31 / 6–27 | HOU -4.3 / – | 38.1 / – | no line yet | no line yet | no line yet | C.Stroud / J.Milton | wind 15 mph |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 65% | GB +185 / CHI -185 | 22.0 – 26.7 | 10–34 / 15–39 | CHI -4.6 / – | 48.7 / – | no line yet | no line yet | no line yet | J.Love / C.Williams |  |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 56% | BUF -130 / DEN +130 | 24.6 – 22.6 | 13–37 / 10–34 | BUF -1.9 / – | 47.2 / – | no line yet | no line yet | no line yet | J.Allen / B.Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 20, SEA 23 | SEA 64% | LA +180 / SEA -180 | 19.3 – 24.0 | 9–31 / 13–36 | SEA -4.7 / – | 43.2 / – | no line yet | no line yet | no line yet | M.Stafford / S.Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 27, IND 24 | CIN 61% | CIN -160 / IND +160 | 26.2 – 22.5 | 14–38 / 10–34 | CIN -3.7 / – | 48.7 / – | no line yet | no line yet | no line yet | J.Burrow / A.Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 70% | WAS +235 / MIN -235 | 17.7 – 24.3 | 7–29 / 13–37 | MIN -6.5 / – | 42.0 / – | no line yet | no line yet | no line yet | J.Daniels / K.Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 17, NO 20 | NO 60% | ARI +150 / NO -150 | 18.8 – 21.8 | 9–30 / 10–34 | NO -3.1 / – | 40.6 / – | no line yet | no line yet | no line yet | K.Slovis / S.Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 23, PIT 20 | CAR 53% | CAR -110 / PIT +110 | 22.5 – 21.6 | 10–34 / 10–34 | CAR -0.9 / – | 44.1 / – | no line yet | no line yet | no line yet | B.Young / M.Rudolph |  |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 20, BAL 23 | BAL 62% | CLE +160 / BAL -160 | 18.5 – 22.2 | 7–30 / 10–34 | BAL -3.7 / – | 40.7 / – | no line yet | no line yet | no line yet | S.Sanders / J.Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 20, MIA 17 | LAC 62% | LAC -165 / MIA +165 | 21.5 – 17.6 | 10–34 / 7–29 | LAC -3.9 / – | 39.0 / – | no line yet | no line yet | no line yet | J.Herbert / K.McCord |  |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 20, NYJ 23 | NYJ 56% | NE +125 / NYJ -125 | 20.1 – 22.2 | 10–31 / 10–34 | NYJ -2.1 / – | 42.2 / – | no line yet | no line yet | no line yet | T.DeVito / G.Smith |  |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 58% | TB -140 / ATL +140 | 22.2 – 19.5 | 10–34 / 9–31 | TB -2.7 / – | 41.6 / – | no line yet | no line yet | no line yet | B.Mayfield / A.Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 23, LV 20 | TEN 52% | TEN -105 / LV +105 | 22.0 – 21.5 | 10–34 / 10–34 | TEN -0.5 / – | 43.5 / – | no line yet | no line yet | no line yet | C.Ward / F.Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 57% | SF -130 / KC +130 | 28.1 – 25.9 | 16–41 / 14–38 | SF -2.2 / – | 53.9 / – | no line yet | no line yet | no line yet | B.Purdy / P.Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 27, DAL 24 | JAX 60% | JAX -150 / DAL +150 | 27.9 – 24.6 | 16–40 / 13–37 | JAX -3.2 / – | 52.5 / – | no line yet | no line yet | no line yet | T.Lawrence / D.Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 73% | NYG +270 / DET -270 | 20.5 – 28.1 | 9–33 / 16–41 | DET -7.6 / – | 48.6 / – | no line yet | no line yet | no line yet | J.McCarthy / J.Goff |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 208 | 9.41 | 10.69 | 7.40 | 68.1% | 0.209 | 83.7% |
| Model only (before blending) | 208 | 9.52 | 11.23 | 7.57 | 69.1% | – | – |
| Betting line when predicted | 208 | 9.41 | 10.71 | 7.40 | 68.1% | – | – |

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
| BUF @ GB | 27–24 | 40–37 | 59% | no |
| PIT @ JAX | 17–20 | 9–27 | 70% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.4 | +5.8 | +0.3 | -0.7 | 1718 |
| 2 | SEA | +5.4 | +0.6 | +3.5 | +1.3 | 1664 |
| 3 | BUF | +5.1 | +4.1 | +0.1 | +1.0 | 1711 |
| 4 | CHI | +4.6 | +1.9 | +1.1 | +1.5 | 1683 |
| 5 | JAX | +4.6 | +1.9 | +1.9 | +0.7 | 1632 |
| 6 | DET | +4.4 | +3.5 | -0.0 | +1.0 | 1633 |
| 7 | KC | +3.2 | +2.8 | +1.8 | -1.4 | 1595 |
| 8 | LA | +3.0 | +2.3 | +1.9 | -1.2 | 1595 |
| 9 | MIN | +2.3 | -2.7 | +3.7 | +1.3 | 1626 |
| 10 | GB | +2.1 | +2.4 | +0.5 | -0.8 | 1539 |
| 11 | NE | +1.9 | +0.9 | +0.7 | +0.4 | 1566 |
| 12 | DEN | +1.9 | -0.4 | +2.0 | +0.3 | 1628 |
| 13 | CIN | +1.4 | +2.7 | -1.6 | +0.3 | 1591 |
| 14 | HOU | +1.3 | -0.6 | +1.3 | +0.6 | 1522 |
| 15 | BAL | +0.4 | +1.4 | -0.3 | -0.6 | 1431 |
| 16 | DAL | -0.3 | +3.5 | -3.5 | -0.3 | 1446 |
| 17 | TB | -0.5 | -1.0 | +0.6 | +0.0 | 1465 |
| 18 | PIT | -0.6 | -1.3 | +0.5 | +0.2 | 1560 |
| 19 | CAR | -0.6 | +1.2 | -1.7 | -0.2 | 1492 |
| 20 | NYG | -1.0 | -0.2 | -0.6 | -0.1 | 1478 |
| 21 | WAS | -1.1 | -0.3 | -1.0 | +0.3 | 1467 |
| 22 | IND | -1.6 | -1.2 | -0.5 | +0.1 | 1413 |
| 23 | CLE | -1.6 | -3.0 | +1.4 | -0.1 | 1498 |
| 24 | PHI | -1.9 | -2.7 | +0.6 | +0.3 | 1374 |
| 25 | NYJ | -3.0 | -1.9 | -1.8 | +0.7 | 1372 |
| 26 | LAC | -3.6 | -3.5 | -0.0 | -0.1 | 1386 |
| 27 | ATL | -4.1 | -2.7 | -0.4 | -1.0 | 1382 |
| 28 | NO | -4.4 | -2.4 | -0.8 | -1.2 | 1354 |
| 29 | ARI | -5.4 | -2.5 | -1.9 | -1.0 | 1351 |
| 30 | MIA | -5.6 | -2.8 | -1.6 | -1.2 | 1312 |
| 31 | LV | -5.9 | -3.4 | -2.7 | +0.2 | 1366 |
| 32 | TEN | -6.0 | -2.4 | -3.3 | -0.3 | 1310 |

## Current model fit

- Fitted on 1901 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 89% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
