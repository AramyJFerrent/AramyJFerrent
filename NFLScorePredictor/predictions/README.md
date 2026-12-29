# NFL score predictions

Updated Mon Dec 28, 2026 11:37 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 17

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/31 8:15 PM | BAL @ CIN | BAL 23, CIN 30 | CIN 75% | BAL +300 / CIN -300 | 21.7 – 29.8 | 10–34 / 17–42 | CIN -5.0 / CIN -8.5 | 50.8 / 51.5 | no edge | no edge | no edge | Jacoby Brissett / Joe Burrow |  |
| Sat 1/02 4:30 PM | WAS @ JAX | WAS 20, JAX 27 | JAX 71% | WAS +250 / JAX -250 | 19.3 – 26.2 | 9–31 / 14–38 | JAX -6.6 / JAX -7.0 | 45.5 / 45.5 | no edge | no edge | no edge | Jayden Daniels / Trevor Lawrence |  |
| Sat 1/02 8:00 PM | KC @ LAC | KC 24, LAC 17 | KC 71% | KC -245 / LAC +245 | 25.1 – 18.4 | 13–37 / 7–30 | KC -4.7 / KC -7.0 | 43.1 / 43.5 | no edge | no edge | no edge | Patrick Mahomes / Justin Herbert |  |
| Sun 1/03 1:00 PM | BUF @ MIA | BUF 30, MIA 13 | BUF 92% | BUF -1125 / MIA +1125 | 29.4 – 13.3 | 17–42 / 3–23 | BUF -12.3 / BUF -16.5 | 47.2 / 43.5 | no edge | no edge | no edge | Josh Allen / Kyle McCord | wind 14 mph |
| Sun 1/03 1:00 PM | IND @ CLE | IND 20, CLE 23 | CLE 64% | IND +180 / CLE -180 | 18.1 – 22.4 | 7–29 / 10–34 | CLE -2.3 / CLE -4.5 | 37.9 / 40.5 | no edge | no edge | no edge | Anthony Richardson / Shedeur Sanders |  |
| Sun 1/03 1:00 PM | LA @ TB | LA 20, TB 17 | LA 61% | LA -155 / TB +155 | 21.9 – 18.6 | 10–34 / 7–30 | LA -1.6 / LA -3.5 | 44.9 / 40.5 | no edge | no edge | no edge | Matthew Stafford / Baker Mayfield |  |
| Sun 1/03 1:00 PM | MIN @ NYJ | MIN 20, NYJ 17 | MIN 64% | MIN -180 / NYJ +180 | 20.9 – 16.6 | 10–33 / 6–27 | MIN -2.3 / MIN -4.5 | 41.2 / 37.5 | no edge | no edge | no edge | Kirk Cousins / Geno Smith |  |
| Sun 1/03 1:00 PM | NO @ ATL | NO 23, ATL 20 | NO 58% | NO -140 / ATL +140 | 23.5 – 21.0 | 13–35 / 10–33 | ATL -1.6 / NO -3.0 | 40.9 / 44.5 | no edge | no edge | no edge | Spencer Rattler / Daniel Jones |  |
| Sun 1/03 1:00 PM | NYG @ DAL | NYG 24, DAL 27 | DAL 59% | NYG +145 / DAL -145 | 25.1 – 28.0 | 13–37 / 17–40 | DAL -2.8 / – | 53.1 / – | no line yet | no line yet | no line yet | J.J. McCarthy / Dak Prescott |  |
| Sun 1/03 1:00 PM | PIT @ TEN | PIT 20, TEN 17 | PIT 54% | PIT -120 / TEN +120 | 19.4 – 18.1 | 9–31 / 7–29 | TEN -1.3 / PIT -1.5 | 38.1 / 37.5 | no edge | no edge | no edge | Will Howard / Cam Ward |  |
| Sun 1/03 1:00 PM | SEA @ CAR | SEA 23, CAR 20 | SEA 60% | SEA -155 / CAR +155 | 24.3 – 21.2 | 13–37 / 10–33 | SEA -4.2 / SEA -3.0 | 45.4 / 45.5 | no edge | no edge | no edge | Sam Darnold / Bryce Young |  |
| Sun 1/03 4:05 PM | LV @ ARI | LV 23, ARI 20 | LV 65% | LV -190 / ARI +190 | 25.7 – 20.8 | 14–38 / 10–32 | ARI -0.2 / LV -5.5 | 41.0 / 46.5 | no edge | no edge | no edge | Fernando Mendoza / Kedon Slovis |  |
| Sun 1/03 4:25 PM | DET @ CHI | DET 24, CHI 27 | CHI 58% | DET +140 / CHI -140 | 23.1 – 25.7 | 12–34 / 13–38 | CHI -2.6 / – | 50.2 / – | no line yet | no line yet | no line yet | Jared Goff / Caleb Williams | wind 13 mph |
| Sun 1/03 4:25 PM | PHI @ SF | PHI 13, SF 30 | SF 93% | PHI +1365 / SF -1365 | 12.3 – 29.2 | 3–22 / 17–41 | SF -11.1 / SF -17.5 | 46.3 / 41.5 | no edge | no edge | no edge | Joe Milton III / Brock Purdy |  |
| Sun 1/03 8:20 PM | DEN @ NE | DEN 20, NE 17 | DEN 60% | DEN -150 / NE +150 | 20.8 – 17.7 | 10–32 / 7–29 | DEN -3.0 / DEN -3.0 | 40.7 / 38.5 | no edge | no edge | no edge | Bo Nix / Tommy DeVito |  |
| Mon 1/04 8:15 PM | HOU @ GB | HOU 20, GB 23 | GB 62% | HOU +165 / GB -165 | 19.7 – 23.1 | 9–31 / 12–35 | GB -2.7 / GB -3.5 | 44.6 / 43.5 | no edge | no edge | no edge | C.J. Stroud / Jordan Love | wind 14 mph |

## 2026 Week 18

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 1/10 1:00 PM | ATL @ CAR | ATL 20, CAR 27 | CAR 73% | ATL +265 / CAR -265 | 19.2 – 26.3 | 9–30 / 15–38 | CAR -7.1 / – | 45.5 / – | no line yet | no line yet | no line yet | D.Jones / B.Young |  |
| Sun 1/10 1:00 PM | CHI @ MIN | CHI 20, MIN 23 | MIN 52% | CHI +105 / MIN -105 | 20.8 – 21.3 | 10–32 / 10–33 | MIN -0.4 / – | 42.1 / – | no line yet | no line yet | no line yet | C.Williams / K.Cousins |  |
| Sun 1/10 1:00 PM | CLE @ CIN | CLE 20, CIN 27 | CIN 73% | CLE +270 / CIN -270 | 19.1 – 26.9 | 9–30 / 15–39 | CIN -7.8 / – | 46.1 / – | no line yet | no line yet | no line yet | S.Sanders / J.Burrow |  |
| Sun 1/10 1:00 PM | DAL @ WAS | DAL 27, WAS 30 | WAS 57% | DAL +130 / WAS -130 | 26.0 – 28.2 | 14–38 / 16–41 | WAS -2.1 / – | 54.2 / – | no line yet | no line yet | no line yet | D.Prescott / J.Daniels |  |
| Sun 1/10 1:00 PM | DET @ GB | DET 27, GB 24 | DET 51% | DET -100 / GB +100 | 25.6 – 25.4 | 14–38 / 13–37 | DET -0.2 / – | 50.9 / – | no line yet | no line yet | no line yet | J.Goff / J.Love |  |
| Sun 1/10 1:00 PM | JAX @ IND | JAX 24, IND 17 | JAX 73% | JAX -265 / IND +265 | 24.5 – 17.4 | 13–37 / 7–28 | JAX -7.1 / – | 41.9 / – | no line yet | no line yet | no line yet | T.Lawrence / A.Richardson |  |
| Sun 1/10 1:00 PM | LAC @ DEN | LAC 17, DEN 24 | DEN 71% | LAC +250 / DEN -250 | 17.2 – 23.9 | 7–28 / 13–36 | DEN -6.8 / – | 41.1 / – | no line yet | no line yet | no line yet | J.Herbert / B.Nix |  |
| Sun 1/10 1:00 PM | LV @ KC | LV 13, KC 27 | KC 85% | LV +575 / KC -575 | 15.7 – 28.3 | 6–27 / 16–41 | KC -12.6 / – | 44.0 / – | no line yet | no line yet | no line yet | F.Mendoza / P.Mahomes |  |
| Sun 1/10 1:00 PM | MIA @ NE | MIA 17, NE 23 | NE 70% | MIA +240 / NE -240 | 17.2 – 23.3 | 7–28 / 13–35 | NE -6.2 / – | 40.5 / – | no line yet | no line yet | no line yet | M.Willis / T.DeVito |  |
| Sun 1/10 1:00 PM | NYJ @ BUF | NYJ 20, BUF 30 | BUF 79% | NYJ +375 / BUF -375 | 19.9 – 29.5 | 9–31 / 17–42 | BUF -9.6 / – | 49.4 / – | no line yet | no line yet | no line yet | C.Klubnik / J.Allen |  |
| Sun 1/10 1:00 PM | PHI @ NYG | PHI 17, NYG 23 | NYG 67% | PHI +200 / NYG -200 | 17.3 – 22.7 | 7–28 / 12–35 | NYG -5.4 / – | 40.0 / – | no line yet | no line yet | no line yet | T.McKee / J.McCarthy |  |
| Sun 1/10 1:00 PM | PIT @ BAL | PIT 13, BAL 20 | BAL 73% | PIT +270 / BAL -270 | 15.0 – 22.1 | 6–25 / 10–34 | BAL -7.1 / – | 37.1 / – | no line yet | no line yet | no line yet | W.Howard / J.Brissett |  |
| Sun 1/10 1:00 PM | SEA @ LA | SEA 23, LA 20 | SEA 54% | SEA -120 / LA +120 | 22.6 – 21.3 | 10–34 / 10–33 | SEA -1.3 / – | 43.9 / – | no line yet | no line yet | no line yet | S.Darnold / M.Stafford |  |
| Sun 1/10 1:00 PM | SF @ ARI | SF 31, ARI 17 | SF 86% | SF -600 / ARI +600 | 30.8 – 17.9 | 19–44 / 7–29 | SF -12.9 / – | 48.7 / – | no line yet | no line yet | no line yet | B.Purdy / C.Beck |  |
| Sun 1/10 1:00 PM | TB @ NO | TB 23, NO 20 | TB 57% | TB -135 / NO +135 | 22.1 – 19.7 | 10–34 / 9–31 | TB -2.4 / – | 41.8 / – | no line yet | no line yet | no line yet | B.Mayfield / S.Rattler |  |
| Sun 1/10 1:00 PM | TEN @ HOU | TEN 17, HOU 27 | HOU 77% | TEN +330 / HOU -330 | 17.1 – 25.8 | 6–28 / 14–38 | HOU -8.7 / – | 42.9 / – | no line yet | no line yet | no line yet | C.Ward / C.Stroud |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 240 | 9.24 | 10.49 | 7.23 | 68.9% | 0.208 | 84.0% |
| Model only (before blending) | 240 | 9.39 | 11.08 | 7.45 | 69.3% | – | – |
| Betting line when predicted | 240 | 9.23 | 10.50 | 7.23 | 68.9% | – | – |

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
| JAX @ DAL | 30–27 | 30–24 | 59% | yes |
| NYG @ DET | 20–27 | 10–17 | 71% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SEA | +5.7 | +1.1 | +3.3 | +1.4 | 1685 |
| 2 | BUF | +5.4 | +4.8 | -0.4 | +1.0 | 1739 |
| 3 | SF | +5.1 | +5.4 | +0.5 | -0.7 | 1692 |
| 4 | JAX | +4.7 | +1.4 | +2.6 | +0.7 | 1657 |
| 5 | DET | +4.6 | +3.6 | +0.2 | +0.9 | 1658 |
| 6 | CHI | +4.5 | +2.3 | +0.8 | +1.3 | 1673 |
| 7 | KC | +3.0 | +2.2 | +2.2 | -1.4 | 1611 |
| 8 | LA | +2.7 | +2.2 | +1.5 | -1.1 | 1591 |
| 9 | GB | +2.5 | +2.6 | +0.6 | -0.7 | 1543 |
| 10 | DEN | +1.9 | +0.1 | +1.4 | +0.5 | 1617 |
| 11 | MIN | +1.6 | -3.1 | +3.3 | +1.3 | 1575 |
| 12 | NE | +1.4 | +0.8 | +0.4 | +0.2 | 1532 |
| 13 | HOU | +1.1 | -1.3 | +2.0 | +0.4 | 1518 |
| 14 | CIN | +1.1 | +2.9 | -2.1 | +0.3 | 1572 |
| 15 | CAR | +0.6 | +1.5 | -0.8 | -0.1 | 1560 |
| 16 | BAL | +0.5 | +0.8 | +0.1 | -0.4 | 1449 |
| 17 | TB | -0.4 | -0.9 | +0.7 | -0.2 | 1456 |
| 18 | DAL | -0.5 | +3.6 | -3.8 | -0.3 | 1427 |
| 19 | NYG | -0.6 | +0.3 | -0.6 | -0.2 | 1488 |
| 20 | WAS | -0.9 | +0.0 | -1.1 | +0.2 | 1492 |
| 21 | PIT | -1.3 | -2.6 | +1.2 | +0.2 | 1525 |
| 22 | NYJ | -1.3 | -1.2 | -1.1 | +1.0 | 1457 |
| 23 | PHI | -2.0 | -2.6 | +0.3 | +0.3 | 1354 |
| 24 | CLE | -2.1 | -3.1 | +1.1 | -0.2 | 1464 |
| 25 | IND | -2.7 | -1.8 | -0.9 | +0.0 | 1371 |
| 26 | NO | -3.3 | -1.7 | -0.2 | -1.4 | 1414 |
| 27 | LAC | -3.4 | -3.3 | -0.1 | -0.0 | 1389 |
| 28 | ATL | -4.4 | -2.7 | -0.9 | -0.8 | 1362 |
| 29 | LV | -5.3 | -2.8 | -2.6 | +0.2 | 1378 |
| 30 | TEN | -5.6 | -2.4 | -3.0 | -0.2 | 1319 |
| 31 | MIA | -5.9 | -2.9 | -1.9 | -1.2 | 1293 |
| 32 | ARI | -6.6 | -3.2 | -2.5 | -0.9 | 1297 |

## Current model fit

- Fitted on 1933 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.85 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 100% for the total.
- Wind: -0.19 total points per mph above 10 mph at open-air stadiums.
