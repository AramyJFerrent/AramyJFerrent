# NFL score predictions

Updated Mon Dec 21, 2026 10:52 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 20, PHI 13 | HOU 72% | HOU -250 / PHI +250 | 21.6 – 14.9 | 10–34 / 6–25 | HOU -3.6 / HOU -7.0 | 38.1 / 36.5 | no edge | no edge | no edge | C.J. Stroud / Joe Milton III |  |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 61% | GB +160 / CHI -160 | 22.7 – 26.2 | 11–34 / 14–38 | CHI -4.0 / CHI -3.5 | 49.7 / 49.5 | no edge | no edge | no edge | Jordan Love / Caleb Williams | wind 13 mph |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 59% | BUF -145 / DEN +145 | 27.7 – 24.8 | 16–40 / 13–37 | BUF -2.2 / BUF -3.0 | 48.5 / 52.5 | no edge | no edge | no edge | Josh Allen / Bo Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 20, SEA 23 | SEA 61% | LA +155 / SEA -155 | 18.4 – 22.1 | 9–30 / 10–34 | SEA -4.8 / SEA -3.5 | 44.2 / 40.5 | no edge | no edge | no edge | Matthew Stafford / Sam Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 30, IND 24 | CIN 70% | CIN -230 / IND +230 | 30.1 – 23.4 | 18–42 / 12–35 | CIN -3.8 / CIN -7.0 | 48.9 / 53.5 | no edge | no edge | no edge | Joe Burrow / Anthony Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 72% | WAS +260 / MIN -260 | 17.3 – 24.2 | 7–28 / 13–37 | MIN -6.2 / MIN -7.0 | 41.5 / 41.5 | no edge | no edge | no edge | Jayden Daniels / Kirk Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 20, NO 27 | NO 68% | ARI +215 / NO -215 | 19.3 – 25.2 | 9–31 / 13–37 | NO -4.5 / NO -6.0 | 39.8 / 44.5 | no edge | no edge | no edge | Kedon Slovis / Spencer Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 23, PIT 20 | CAR 59% | CAR -145 / PIT +145 | 22.7 – 19.8 | 12–34 / 9–31 | CAR -2.7 / CAR -3.0 | 42.8 / 42.5 | no edge | no edge | no edge | Bryce Young / Will Howard |  |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 17, BAL 20 | BAL 60% | CLE +150 / BAL -150 | 18.7 – 21.8 | 9–30 / 10–34 | BAL -3.9 / BAL -3.0 | 40.2 / 40.5 | no edge | no edge | no edge | Shedeur Sanders / Jacoby Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 23, MIA 20 | LAC 64% | LAC -180 / MIA +180 | 22.6 – 18.2 | 12–34 / 7–30 | LAC -3.9 / LAC -4.5 | 39.2 / 41.5 | no edge | no edge | no edge | Justin Herbert / Kyle McCord | wind 14 mph |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 20, NYJ 23 | NYJ 59% | NE +145 / NYJ -145 | 19.6 – 22.4 | 9–31 / 10–34 | NYJ -2.8 / – | 41.9 / – | no line yet | no line yet | no line yet | Tommy DeVito / Geno Smith |  |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 59% | TB -145 / ATL +145 | 22.7 – 19.8 | 11–34 / 9–31 | TB -1.9 / TB -3.0 | 41.4 / 42.5 | no edge | no edge | no edge | Baker Mayfield / Andy Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 58% | TEN +140 / LV -140 | 24.4 – 27.1 | 13–37 / 16–39 | TEN -0.6 / LV -3.0 | 44.0 / 51.5 | no edge | no edge | no edge | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 58% | SF -135 / KC +135 | 28.1 – 25.8 | 16–40 / 14–38 | SF -2.2 / – | 53.9 / – | no line yet | no line yet | no line yet | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 27, DAL 24 | JAX 61% | JAX -155 / DAL +155 | 28.5 – 25.0 | 17–41 / 13–37 | JAX -3.2 / JAX -3.5 | 51.9 / 53.5 | no edge | no edge | no edge | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 69% | NYG +220 / DET -220 | 21.7 – 27.8 | 10–34 / 16–40 | DET -7.4 / DET -6.0 | 48.9 / 49.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## 2026 Week 17

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/31 8:15 PM | BAL @ CIN | BAL 24, CIN 27 | CIN 65% | BAL +185 / CIN -185 | 23.2 – 27.7 | 12–34 / 16–40 | CIN -4.6 / – | 50.9 / – | no line yet | no line yet | no line yet | J.Brissett / J.Burrow |  |
| Sun 1/03 1:00 PM | BUF @ MIA | BUF 30, MIA 20 | BUF 79% | BUF -380 / MIA +380 | 29.6 – 19.3 | 17–42 / 9–31 | BUF -10.4 / – | 48.9 / – | no line yet | no line yet | no line yet | J.Allen / M.Willis |  |
| Sun 1/03 1:00 PM | DEN @ NE | DEN 20, NE 17 | DEN 60% | DEN -150 / NE +150 | 21.3 – 18.5 | 10–33 / 7–30 | DEN -2.8 / – | 39.8 / – | no line yet | no line yet | no line yet | B.Nix / T.DeVito |  |
| Sun 1/03 1:00 PM | IND @ CLE | IND 17, CLE 20 | CLE 57% | IND +130 / CLE -130 | 17.9 – 20.2 | 7–29 / 10–31 | CLE -2.3 / – | 38.1 / – | no line yet | no line yet | no line yet | A.Richardson / S.Sanders |  |
| Sun 1/03 1:00 PM | KC @ LAC | KC 23, LAC 20 | KC 67% | KC -205 / LAC +205 | 24.7 – 19.4 | 13–37 / 9–31 | KC -5.2 / – | 44.1 / – | no line yet | no line yet | no line yet | P.Mahomes / J.Herbert |  |
| Sun 1/03 1:00 PM | LA @ TB | LA 23, TB 20 | LA 59% | LA -145 / TB +145 | 23.6 – 21.2 | 13–35 / 10–33 | LA -2.4 / – | 44.7 / – | no line yet | no line yet | no line yet | M.Stafford / B.Mayfield |  |
| Sun 1/03 1:00 PM | MIN @ NYJ | MIN 23, NYJ 20 | MIN 61% | MIN -155 / NYJ +155 | 22.2 – 18.7 | 10–34 / 7–30 | MIN -3.5 / – | 40.9 / – | no line yet | no line yet | no line yet | K.Cousins / G.Smith |  |
| Sun 1/03 1:00 PM | NO @ ATL | NO 17, ATL 20 | ATL 58% | NO +135 / ATL -135 | 18.7 – 21.3 | 8–30 / 10–33 | ATL -2.6 / – | 39.9 / – | no line yet | no line yet | no line yet | S.Rattler / A.Dalton |  |
| Sun 1/03 1:00 PM | NYG @ DAL | NYG 24, DAL 27 | DAL 60% | NYG +150 / DAL -150 | 25.1 – 28.2 | 13–37 / 16–41 | DAL -3.1 / – | 53.2 / – | no line yet | no line yet | no line yet | J.McCarthy / D.Prescott |  |
| Sun 1/03 1:00 PM | PIT @ TEN | PIT 23, TEN 20 | PIT 52% | PIT -105 / TEN +105 | 20.9 – 20.3 | 10–33 / 10–31 | PIT -0.6 / – | 41.1 / – | no line yet | no line yet | no line yet | M.Rudolph / C.Ward |  |
| Sun 1/03 1:00 PM | SEA @ CAR | SEA 23, CAR 20 | SEA 64% | SEA -180 / CAR +180 | 25.6 – 21.2 | 14–38 / 10–33 | SEA -4.4 / – | 46.8 / – | no line yet | no line yet | no line yet | S.Darnold / B.Young |  |
| Sun 1/03 1:00 PM | WAS @ JAX | WAS 20, JAX 23 | JAX 63% | WAS +170 / JAX -170 | 19.1 – 22.7 | 9–30 / 11–35 | JAX -3.6 / – | 41.8 / – | no line yet | no line yet | no line yet | J.Daniels / Q.Ewers |  |
| Sun 1/03 4:05 PM | LV @ ARI | LV 20, ARI 23 | ARI 53% | LV +115 / ARI -115 | 19.8 – 20.9 | 9–31 / 10–33 | ARI -1.1 / – | 40.7 / – | no line yet | no line yet | no line yet | F.Mendoza / C.Beck |  |
| Sun 1/03 4:25 PM | DET @ CHI | DET 24, CHI 27 | CHI 58% | DET +135 / CHI -135 | 24.0 – 26.6 | 13–36 / 15–38 | CHI -2.6 / – | 50.6 / – | no line yet | no line yet | no line yet | J.Goff / C.Williams |  |
| Sun 1/03 8:20 PM | PHI @ SF | PHI 17, SF 31 | SF 83% | PHI +490 / SF -490 | 18.0 – 29.6 | 7–29 / 17–42 | SF -11.7 / – | 47.6 / – | no line yet | no line yet | no line yet | J.Milton / B.Purdy |  |
| Mon 1/04 8:15 PM | HOU @ GB | HOU 20, GB 23 | GB 60% | HOU +150 / GB -150 | 21.2 – 24.0 | 10–33 / 13–36 | GB -2.8 / – | 45.3 / – | no line yet | no line yet | no line yet | C.Stroud / J.Love |  |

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
