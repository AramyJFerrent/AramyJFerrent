# NFL score predictions

Updated Tue Dec 08, 2026 03:09 AM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 67% | MIN -205 / NE +205 | 22.5 – 17.0 | 11–34 / 7–28 | MIN -4.5 / MIN -5.5 | 39.3 / 39.5 | no edge | no edge | no edge | Kirk Cousins / Tommy DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 65% | ATL +180 / CLE -180 | 15.8 – 20.1 | 6–27 / 10–31 | CLE -2.4 / CLE -4.5 | 36.2 / 36.5 | no edge | no edge | no edge | Michael Penix Jr. / Shedeur Sanders | wind 13 mph |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 30, MIA 13 | CHI 92% | CHI -1125 / MIA +1125 | 28.9 – 12.8 | 17–41 / 3–23 | CHI -11.8 / CHI -16.5 | 42.7 / 43.5 | no edge | no edge | Under 43.5 (-118): EV +8.3%, 59%, stake 2.4u | Caleb Williams / Kyle McCord | wind 19 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | DEN 59% | DEN -145 / NYJ +145 | 22.7 – 19.9 | 12–34 / 9–31 | DEN -0.6 / DEN -3.0 | 44.8 / 42.5 | no edge | no edge | no edge | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 58% | HOU -135 / WAS +135 | 23.4 – 21.0 | 13–35 / 10–33 | HOU -1.4 / HOU -2.5 | 45.2 / 44.5 | no edge | no edge | no edge | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 23 | PHI 58% | IND +135 / PHI -135 | 19.3 – 22.1 | 9–31 / 10–34 | PHI -0.3 / PHI -3.0 | 37.8 / 41.5 | no edge | no edge | no edge | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 27, CIN 24 | KC 59% | KC -140 / CIN +140 | 25.2 – 22.4 | 13–37 / 10–34 | KC -0.5 / KC -3.0 | 53.0 / 47.5 | no edge | no edge | no edge | Patrick Mahomes / Joe Burrow |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 20, CAR 27 | CAR 67% | NO +205 / CAR -205 | 20.0 – 25.5 | 9–31 / 14–38 | CAR -6.3 / CAR -5.5 | 43.6 / 45.5 | no edge | no edge | no edge | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 58% | TB +140 / BAL -140 | 20.5 – 23.0 | 10–32 / 12–35 | BAL -1.8 / BAL -2.5 | 44.2 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 23, DET 31 | DET 76% | TEN +315 / DET -315 | 22.8 – 31.6 | 10–35 / 20–44 | DET -12.0 / DET -8.5 | 49.5 / 54.5 | no edge | no edge | no edge | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 23 | LV 61% | LAC +155 / LV -155 | 20.1 – 23.3 | 10–31 / 13–35 | LV -0.2 / LV -3.5 | 38.2 / 43.5 | no edge | no edge | no edge | Justin Herbert / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 20, SF 27 | SF 66% | LA +195 / SF -195 | 20.6 – 26.0 | 10–32 / 14–38 | SF -4.1 / SF -5.5 | 52.8 / 46.5 | no edge | no edge | no edge | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 23 | SEA 74% | NYG +290 / SEA -290 | 16.5 – 24.0 | 6–27 / 13–36 | SEA -7.3 / SEA -7.5 | 41.5 / 40.5 | no edge | no edge | no edge | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 27, GB 24 | BUF 57% | BUF -130 / GB +130 | 26.0 – 23.5 | 14–38 / 13–35 | BUF -1.6 / BUF -2.5 | 50.2 / 49.5 | no edge | no edge | no edge | Josh Allen / Jordan Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 23 | JAX 71% | PIT +250 / JAX -250 | 16.9 – 23.6 | 6–27 / 13–35 | JAX -8.4 / JAX -6.5 | 41.3 / 40.5 | no edge | no edge | no edge | Mason Rudolph / Trevor Lawrence |  |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/17 8:15 PM | SF @ LAC | SF 27, LAC 20 | SF 77% | SF -340 / LAC +340 | 28.8 – 19.7 | 17–41 / 9–31 | SF -9.1 / – | 48.5 / – | no line yet | no line yet | no line yet | B.Purdy / J.Herbert |  |
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 20, PHI 17 | SEA 72% | SEA -260 / PHI +260 | 21.9 – 15.1 | 10–34 / 6–25 | SEA -6.8 / – | 37.0 / – | no line yet | no line yet | no line yet | S.Darnold / J.Milton |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 24, BUF 27 | BUF 56% | CHI +125 / BUF -125 | 24.0 – 25.9 | 13–36 / 14–38 | BUF -1.9 / – | 49.9 / – | no line yet | no line yet | no line yet | C.Williams / J.Allen |  |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 20, WAS 23 | WAS 63% | ATL +170 / WAS -170 | 19.3 – 23.5 | 9–31 / 13–35 | WAS -4.1 / – | 42.8 / – | no line yet | no line yet | no line yet | A.Dalton / M.Mariota |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 23, PIT 20 | BAL 50% | BAL -100 / PIT +100 | 20.6 – 20.9 | 10–32 / 10–33 | PIT -0.3 / – | 41.5 / – | no line yet | no line yet | no line yet | J.Brissett / M.Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 27, CAR 24 | CIN 57% | CIN -135 / CAR +135 | 27.6 – 25.4 | 16–40 / 13–37 | CIN -2.2 / – | 53.1 / – | no line yet | no line yet | no line yet | J.Burrow / B.Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 17, NYG 20 | NYG 63% | CLE +170 / NYG -170 | 17.4 – 21.2 | 7–28 / 10–33 | NYG -3.8 / – | 38.7 / – | no line yet | no line yet | no line yet | S.Sanders / J.McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 23, TEN 20 | IND 51% | IND -105 / TEN +105 | 22.0 – 21.8 | 10–34 / 10–34 | IND -0.2 / – | 43.8 / – | no line yet | no line yet | no line yet | A.Richardson / C.Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 20, HOU 23 | HOU 50% | JAX +100 / HOU -100 | 22.1 – 22.0 | 10–34 / 10–34 | JAX -0.1 / – | 44.2 / – | no line yet | no line yet | no line yet | T.Lawrence / C.Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 17, GB 27 | GB 84% | MIA +540 / GB -540 | 15.5 – 27.6 | 6–26 / 16–40 | GB -12.1 / – | 43.0 / – | no line yet | no line yet | no line yet | K.McCord / J.Love |  |
| Sun 12/20 1:00 PM | NO @ TB | NO 17, TB 24 | TB 74% | NO +285 / TB -285 | 16.3 – 23.9 | 6–27 / 13–36 | TB -7.6 / – | 40.2 / – | no line yet | no line yet | no line yet | S.Rattler / B.Mayfield |  |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 56% | NYJ -125 / ARI +125 | 23.2 – 21.3 | 13–35 / 10–33 | NYJ -2.0 / – | 44.5 / – | no line yet | no line yet | no line yet | G.Smith / K.Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 61% | DAL +160 / LA -160 | 24.8 – 28.5 | 13–37 / 17–41 | LA -3.7 / – | 53.2 / – | no line yet | no line yet | no line yet | D.Prescott / M.Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 24, LV 17 | DEN 74% | DEN -280 / LV +280 | 23.8 – 16.2 | 13–36 / 6–27 | DEN -7.5 / – | 40.0 / – | no line yet | no line yet | no line yet | B.Nix / F.Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 58% | DET +140 / MIN -140 | 21.5 – 24.0 | 10–34 / 13–36 | MIN -2.5 / – | 45.5 / – | no line yet | no line yet | no line yet | J.Goff / K.Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 20, KC 27 | KC 70% | NE +240 / KC -240 | 19.1 – 25.5 | 9–31 / 14–38 | KC -6.4 / – | 44.6 / – | no line yet | no line yet | no line yet | T.DeVito / P.Mahomes |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 193 | 9.33 | 10.56 | 7.31 | 68.2% | 0.211 | 84.5% |
| Model only (before blending) | 193 | 9.52 | 11.10 | 7.52 | 68.2% | – | – |
| Betting line when predicted | 193 | 9.32 | 10.58 | 7.31 | 68.2% | – | – |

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

### Week 13 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| KC @ LA | 23–20 | 17–10 | 54% | yes |
| CIN @ CLE | 24–17 | 10–27 | 29% | no |
| DET @ ATL | 30–24 | 20–12 | 71% | yes |
| GB @ NO | 23–20 | 33–20 | 66% | yes |
| JAX @ CHI | 20–23 | 9–27 | 59% | yes |
| LAC @ TB | 17–23 | 12–20 | 69% | yes |
| SF @ NYG | 27–20 | 33–23 | 71% | yes |
| WAS @ TEN | 23–20 | 20–27 | 39% | yes |
| MIA @ DEN | 10–27 | 10–41 | 92% | no |
| PHI @ ARI | 20–17 | 38–39 | 39% | no |
| BUF @ NE | 27–20 | 24–26 | 25% | yes |
| CAR @ MIN | 20–27 | 17–30 | 69% | yes |
| HOU @ PIT | 20–17 | 10–13 | 41% | yes |
| DAL @ SEA | 20–27 | 10–36 | 69% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.2 | +3.9 | +0.6 | +0.8 | 1702 |
| 2 | SF | +5.2 | +5.7 | +0.1 | -0.6 | 1702 |
| 3 | SEA | +4.7 | +0.3 | +3.5 | +1.0 | 1650 |
| 4 | CHI | +4.7 | +2.0 | +1.1 | +1.5 | 1678 |
| 5 | DET | +4.4 | +3.5 | -0.0 | +0.9 | 1629 |
| 6 | JAX | +4.2 | +1.8 | +1.7 | +0.7 | 1609 |
| 7 | LA | +3.4 | +2.6 | +2.1 | -1.3 | 1611 |
| 8 | KC | +3.3 | +3.0 | +1.7 | -1.4 | 1620 |
| 9 | NE | +2.3 | +1.7 | +0.4 | +0.2 | 1573 |
| 10 | MIN | +2.1 | -2.4 | +3.0 | +1.4 | 1619 |
| 11 | GB | +2.0 | +1.9 | +0.7 | -0.7 | 1548 |
| 12 | DEN | +1.8 | -0.2 | +1.7 | +0.3 | 1623 |
| 13 | HOU | +1.6 | -0.2 | +1.4 | +0.5 | 1538 |
| 14 | CIN | +1.5 | +2.9 | -1.7 | +0.2 | 1567 |
| 15 | BAL | +0.1 | +1.3 | -0.3 | -1.0 | 1438 |
| 16 | PIT | -0.1 | -0.9 | +0.6 | +0.2 | 1583 |
| 17 | DAL | -0.2 | +3.6 | -3.6 | -0.3 | 1446 |
| 18 | TB | -0.3 | -1.3 | +0.6 | +0.4 | 1458 |
| 19 | NYG | -0.4 | -0.2 | -0.3 | +0.2 | 1492 |
| 20 | PHI | -1.1 | -2.1 | +0.8 | +0.2 | 1418 |
| 21 | CAR | -1.1 | +0.5 | -1.5 | -0.1 | 1476 |
| 22 | WAS | -1.4 | -0.6 | -1.3 | +0.4 | 1451 |
| 23 | CLE | -2.2 | -3.3 | +1.3 | -0.2 | 1481 |
| 24 | IND | -2.4 | -1.6 | -0.9 | +0.2 | 1369 |
| 25 | NYJ | -2.9 | -1.6 | -1.9 | +0.6 | 1377 |
| 26 | ATL | -3.6 | -2.6 | -0.1 | -0.9 | 1398 |
| 27 | NO | -4.0 | -2.5 | -0.2 | -1.2 | 1370 |
| 28 | LAC | -4.6 | -4.1 | -0.1 | -0.3 | 1342 |
| 29 | LV | -5.1 | -3.3 | -2.2 | +0.4 | 1411 |
| 30 | ARI | -5.4 | -2.5 | -2.0 | -1.0 | 1351 |
| 31 | MIA | -5.7 | -2.8 | -1.6 | -1.2 | 1317 |
| 32 | TEN | -6.0 | -2.6 | -3.3 | -0.2 | 1314 |

## Current model fit

- Fitted on 1886 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.83 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
