# NFL score predictions

Updated Fri Jan 01, 2027 03:52 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 17

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 1/02 4:30 PM | WAS @ JAX | WAS 17, JAX 24 | JAX 70% | WAS +235 / JAX -235 | 18.4 – 25.1 | 7–30 / 13–37 | JAX -8.0 / JAX -6.5 | 45.1 / 43.5 | no edge | no edge | no edge | Jayden Daniels / Trevor Lawrence |  |
| Sat 1/02 8:00 PM | KC @ LAC | KC 24, LAC 17 | KC 70% | KC -240 / LAC +240 | 25.1 – 18.4 | 13–37 / 7–30 | KC -4.6 / KC -7.0 | 44.3 / 43.5 | no edge | no edge | no edge | Patrick Mahomes / Justin Herbert |  |
| Sun 1/03 1:00 PM | BUF @ MIA | BUF 30, MIA 13 | BUF 91% | BUF -1015 / MIA +1015 | 30.3 – 14.2 | 18–43 / 3–24 | BUF -12.2 / BUF -16.5 | 47.2 / 44.5 | no edge | no edge | no edge | Josh Allen / Kyle McCord |  |
| Sun 1/03 1:00 PM | IND @ CLE | IND 17, CLE 23 | CLE 69% | IND +220 / CLE -220 | 17.7 – 23.8 | 7–29 / 13–36 | CLE -2.2 / CLE -6.5 | 37.9 / 41.5 | no edge | no edge | no edge | Anthony Richardson / Shedeur Sanders |  |
| Sun 1/03 1:00 PM | LA @ TB | LA 20, TB 17 | LA 61% | LA -155 / TB +155 | 21.9 – 18.6 | 10–34 / 9–30 | LA -1.5 / LA -3.5 | 45.0 / 40.5 | no edge | no edge | no edge | Matthew Stafford / Baker Mayfield |  |
| Sun 1/03 1:00 PM | MIN @ NYJ | MIN 20, NYJ 17 | MIN 62% | MIN -165 / NYJ +165 | 20.7 – 17.4 | 10–33 / 7–28 | MIN -2.3 / MIN -3.5 | 41.4 / 38.5 | no edge | no edge | no edge | Kirk Cousins / Geno Smith | wind 12 mph |
| Sun 1/03 1:00 PM | NO @ ATL | NO 23, ATL 20 | NO 56% | NO -125 / ATL +125 | 23.8 – 21.7 | 13–35 / 10–34 | ATL -1.6 / NO -2.5 | 41.0 / 45.5 | no edge | no edge | no edge | Spencer Rattler / Daniel Jones |  |
| Sun 1/03 1:00 PM | NYG @ DAL | NYG 24, DAL 27 | DAL 59% | NYG +145 / DAL -145 | 25.2 – 28.3 | 13–38 / 17–41 | DAL -3.4 / DAL -3.0 | 52.4 / 53.5 | no edge | no edge | no edge | J.J. McCarthy / Dak Prescott |  |
| Sun 1/03 1:00 PM | PIT @ TEN | PIT 20, TEN 17 | PIT 57% | PIT -130 / TEN +130 | 20.3 – 18.2 | 10–32 / 7–30 | TEN -1.3 / PIT -2.5 | 38.2 / 38.5 | no edge | no edge | no edge | Will Howard / Cam Ward |  |
| Sun 1/03 1:00 PM | SEA @ CAR | SEA 23, CAR 20 | SEA 62% | SEA -160 / CAR +160 | 24.5 – 21.0 | 13–37 / 10–33 | SEA -4.1 / SEA -3.5 | 45.4 / 45.5 | no edge | no edge | no edge | Sam Darnold / Bryce Young |  |
| Sun 1/03 4:05 PM | LV @ ARI | LV 23, ARI 20 | LV 63% | LV -165 / ARI +165 | 25.3 – 21.2 | 13–37 / 10–33 | ARI -0.2 / LV -4.5 | 41.0 / 46.5 | no edge | no edge | no edge | Fernando Mendoza / Kedon Slovis |  |
| Sun 1/03 4:25 PM | DET @ CHI | DET 20, CHI 27 | CHI 68% | DET +210 / CHI -210 | 21.7 – 27.4 | 10–34 / 16–40 | CHI -2.3 / CHI -6.0 | 49.8 / 49.5 | no edge | no edge | no edge | Jared Goff / Caleb Williams | wind 12 mph |
| Sun 1/03 4:25 PM | PHI @ SF | PHI 10, SF 27 | SF 91% | PHI +980 / SF -980 | 11.7 – 26.8 | 3–21 / 15–39 | SF -11.1 / SF -15.5 | 46.4 / 38.5 | no edge | no edge | no edge | Joe Milton III / Brock Purdy |  |
| Sun 1/03 8:20 PM | DEN @ NE | DEN 20, NE 17 | DEN 59% | DEN -140 / NE +140 | 20.5 – 18.0 | 10–32 / 7–29 | DEN -3.0 / DEN -2.5 | 40.8 / 38.5 | no edge | no edge | no edge | Bo Nix / Tommy DeVito |  |
| Mon 1/04 8:15 PM | HOU @ GB | HOU 17, GB 20 | GB 61% | HOU +160 / GB -160 | 18.5 – 21.9 | 7–30 / 10–34 | GB -2.7 / GB -3.5 | 44.6 / 41.5 | no edge | no edge | no edge | C.J. Stroud / Jordan Love | wind 16 mph |

## 2026 Week 18

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 1/10 1:00 PM | ATL @ CAR | ATL 20, CAR 27 | CAR 71% | ATL +245 / CAR -245 | 19.2 – 26.2 | 9–31 / 14–38 | CAR -7.1 / – | 45.5 / – | no line yet | no line yet | no line yet | D.Jones / B.Young |  |
| Sun 1/10 1:00 PM | CHI @ MIN | CHI 20, MIN 23 | MIN 52% | CHI +110 / MIN -110 | 20.9 – 21.4 | 10–32 / 10–33 | MIN -0.5 / – | 42.3 / – | no line yet | no line yet | no line yet | C.Williams / K.Cousins |  |
| Sun 1/10 1:00 PM | CLE @ CIN | CLE 20, CIN 27 | CIN 74% | CLE +280 / CIN -280 | 19.3 – 27.2 | 9–31 / 16–40 | CIN -7.8 / – | 46.5 / – | no line yet | no line yet | no line yet | S.Sanders / J.Burrow |  |
| Sun 1/10 1:00 PM | DAL @ WAS | DAL 27, WAS 30 | WAS 57% | DAL +135 / WAS -135 | 26.1 – 28.2 | 14–38 / 16–41 | WAS -2.1 / – | 54.2 / – | no line yet | no line yet | no line yet | D.Prescott / J.Daniels |  |
| Sun 1/10 1:00 PM | DET @ GB | DET 23, GB 20 | DET 52% | DET -105 / GB +105 | 22.7 – 22.2 | 12–34 / 10–34 | DET -0.5 / – | 50.5 / – | no line yet | no line yet | no line yet | J.Goff / J.Love | wind 21 mph |
| Sun 1/10 1:00 PM | JAX @ IND | JAX 24, IND 17 | JAX 72% | JAX -260 / IND +260 | 24.5 – 17.4 | 13–37 / 7–28 | JAX -7.1 / – | 42.0 / – | no line yet | no line yet | no line yet | T.Lawrence / A.Richardson |  |
| Sun 1/10 1:00 PM | LAC @ DEN | LAC 17, DEN 24 | DEN 71% | LAC +250 / DEN -250 | 17.2 – 24.0 | 7–28 / 13–36 | DEN -6.7 / – | 41.2 / – | no line yet | no line yet | no line yet | J.Herbert / B.Nix |  |
| Sun 1/10 1:00 PM | LV @ KC | LV 13, KC 27 | KC 85% | LV +595 / KC -595 | 14.5 – 27.0 | 6–24 / 16–39 | KC -12.5 / – | 44.0 / – | no line yet | no line yet | no line yet | F.Mendoza / P.Mahomes | wind 15 mph |
| Sun 1/10 1:00 PM | MIA @ NE | MIA 17, NE 23 | NE 70% | MIA +235 / NE -235 | 17.2 – 23.3 | 7–28 / 13–35 | NE -6.1 / – | 40.6 / – | no line yet | no line yet | no line yet | M.Willis / T.DeVito |  |
| Sun 1/10 1:00 PM | NYJ @ BUF | NYJ 17, BUF 27 | BUF 78% | NYJ +355 / BUF -355 | 18.2 – 27.8 | 7–30 / 16–40 | BUF -9.6 / – | 49.4 / – | no line yet | no line yet | no line yet | C.Klubnik / J.Allen | wind 17 mph |
| Sun 1/10 1:00 PM | PHI @ NYG | PHI 17, NYG 20 | NYG 65% | PHI +190 / NYG -190 | 16.2 – 21.0 | 6–27 / 10–33 | NYG -4.8 / – | 39.4 / – | no line yet | no line yet | no line yet | T.McKee / J.McCarthy | wind 14 mph |
| Sun 1/10 1:00 PM | PIT @ BAL | PIT 17, BAL 23 | BAL 73% | PIT +275 / BAL -275 | 15.2 – 22.5 | 6–26 / 11–34 | BAL -7.3 / – | 37.7 / – | no line yet | no line yet | no line yet | W.Howard / J.Brissett |  |
| Sun 1/10 1:00 PM | SEA @ LA | SEA 23, LA 20 | SEA 55% | SEA -120 / LA +120 | 22.7 – 21.4 | 12–34 / 10–33 | SEA -1.3 / – | 44.0 / – | no line yet | no line yet | no line yet | S.Darnold / M.Stafford |  |
| Sun 1/10 1:00 PM | SF @ ARI | SF 31, ARI 17 | SF 86% | SF -615 / ARI +615 | 30.8 – 17.9 | 19–43 / 7–30 | SF -12.9 / – | 48.7 / – | no line yet | no line yet | no line yet | B.Purdy / C.Beck |  |
| Sun 1/10 1:00 PM | TB @ NO | TB 23, NO 20 | TB 57% | TB -135 / NO +135 | 22.1 – 19.8 | 10–34 / 9–31 | TB -2.3 / – | 41.9 / – | no line yet | no line yet | no line yet | B.Mayfield / S.Rattler |  |
| Sun 1/10 1:00 PM | TEN @ HOU | TEN 17, HOU 24 | HOU 77% | TEN +325 / HOU -325 | 17.1 – 25.8 | 6–28 / 14–38 | HOU -8.7 / – | 42.9 / – | no line yet | no line yet | no line yet | C.Ward / C.Stroud |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 241 | 9.21 | 10.51 | 7.23 | 69.0% | 0.208 | 84.2% |
| Model only (before blending) | 241 | 9.36 | 11.09 | 7.45 | 69.5% | – | – |
| Betting line when predicted | 241 | 9.21 | 10.52 | 7.23 | 69.0% | – | – |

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

### Week 17 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| BAL @ CIN | 20–30 | 30–37 | 79% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SEA | +5.7 | +1.1 | +3.2 | +1.4 | 1685 |
| 2 | BUF | +5.4 | +4.8 | -0.4 | +1.0 | 1739 |
| 3 | SF | +5.1 | +5.4 | +0.5 | -0.7 | 1692 |
| 4 | DET | +5.0 | +3.5 | +0.6 | +0.8 | 1658 |
| 5 | JAX | +4.7 | +1.4 | +2.6 | +0.7 | 1657 |
| 6 | CHI | +4.4 | +2.3 | +0.8 | +1.3 | 1673 |
| 7 | KC | +2.9 | +2.2 | +2.1 | -1.4 | 1611 |
| 8 | LA | +2.7 | +2.3 | +1.5 | -1.1 | 1591 |
| 9 | GB | +2.5 | +2.6 | +0.6 | -0.7 | 1543 |
| 10 | DEN | +1.9 | +0.1 | +1.4 | +0.5 | 1617 |
| 11 | MIN | +1.6 | -3.0 | +3.3 | +1.3 | 1575 |
| 12 | NE | +1.4 | +0.8 | +0.4 | +0.2 | 1532 |
| 13 | CIN | +1.2 | +3.1 | -2.3 | +0.3 | 1583 |
| 14 | HOU | +1.1 | -1.3 | +2.0 | +0.5 | 1518 |
| 15 | CAR | +0.6 | +1.5 | -0.8 | -0.1 | 1560 |
| 16 | BAL | +0.5 | +1.1 | -0.1 | -0.4 | 1439 |
| 17 | TB | -0.4 | -0.9 | +0.7 | -0.2 | 1456 |
| 18 | DAL | -0.5 | +3.6 | -3.8 | -0.3 | 1427 |
| 19 | WAS | -0.9 | +0.0 | -1.1 | +0.2 | 1492 |
| 20 | NYG | -1.1 | -0.3 | -0.6 | -0.1 | 1488 |
| 21 | PIT | -1.3 | -2.6 | +1.2 | +0.2 | 1525 |
| 22 | NYJ | -1.3 | -1.2 | -1.1 | +1.0 | 1457 |
| 23 | PHI | -2.0 | -2.6 | +0.3 | +0.3 | 1354 |
| 24 | CLE | -2.2 | -3.1 | +1.1 | -0.2 | 1464 |
| 25 | IND | -2.6 | -1.7 | -0.9 | +0.1 | 1371 |
| 26 | NO | -3.3 | -1.7 | -0.2 | -1.4 | 1414 |
| 27 | LAC | -3.4 | -3.3 | -0.1 | -0.0 | 1389 |
| 28 | ATL | -4.3 | -2.7 | -0.8 | -0.8 | 1362 |
| 29 | LV | -5.3 | -2.9 | -2.6 | +0.2 | 1378 |
| 30 | TEN | -5.6 | -2.4 | -3.0 | -0.2 | 1319 |
| 31 | MIA | -5.9 | -2.9 | -1.9 | -1.1 | 1293 |
| 32 | ARI | -6.6 | -3.1 | -2.5 | -0.9 | 1297 |

## Current model fit

- Fitted on 1934 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.85 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 90% for the margin, 100% for the total.
- Wind: -0.19 total points per mph above 10 mph at open-air stadiums.
