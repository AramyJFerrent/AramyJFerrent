# NFL score predictions

Updated Fri Dec 04, 2026 06:31 AM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/06 1:00 PM | CIN @ CLE | CIN 24, CLE 17 | CIN 72% | CIN -255 / CLE +255 | 24.1 – 17.2 | 13–37 / 7–28 | CIN -6.2 / CIN -7.0 | 44.9 / 42.5 | no edge | no edge | no edge | Joe Burrow / Shedeur Sanders | wind 16 mph |
| Sun 12/06 1:00 PM | DET @ ATL | DET 30, ATL 24 | DET 67% | DET -205 / ATL +205 | 30.0 – 24.4 | 17–42 / 13–37 | DET -7.5 / DET -5.5 | 47.3 / 54.5 | no edge | no edge | no edge | Jared Goff / Michael Penix Jr. |  |
| Sun 12/06 1:00 PM | GB @ NO | GB 23, NO 20 | GB 66% | GB -195 / NO +195 | 24.5 – 19.0 | 13–37 / 9–31 | GB -6.4 / GB -5.5 | 42.7 / 43.5 | no edge | no edge | no edge | Jordan Love / Spencer Rattler |  |
| Sun 12/06 1:00 PM | JAX @ CHI | JAX 20, CHI 23 | CHI 59% | JAX +145 / CHI -145 | 20.8 – 23.7 | 10–33 / 13–36 | CHI -1.6 / CHI -3.0 | 48.6 / 44.5 | no edge | no edge | no edge | Trevor Lawrence / Caleb Williams |  |
| Sun 12/06 1:00 PM | LAC @ TB | LAC 17, TB 23 | TB 69% | LAC +230 / TB -230 | 17.6 – 23.8 | 7–29 / 13–36 | TB -8.5 / TB -6.0 | 36.4 / 41.5 | no edge | no edge | no edge | DJ Uiagalelei / Baker Mayfield |  |
| Sun 12/06 1:00 PM | SF @ NYG | SF 27, NYG 20 | SF 69% | SF -220 / NYG +220 | 26.5 – 20.1 | 14–39 / 9–32 | SF -5.9 / SF -6.5 | 50.2 / 46.5 | no edge | no edge | no edge | Brock Purdy / J.J. McCarthy |  |
| Sun 12/06 1:00 PM | WAS @ TEN | WAS 23, TEN 20 | WAS 61% | WAS -160 / TEN +160 | 23.0 – 19.4 | 12–35 / 9–31 | WAS -4.5 / WAS -3.5 | 46.4 / 43.5 | no edge | no edge | no edge | Jayden Daniels / Cam Ward | wind 16 mph |
| Sun 12/06 4:05 PM | MIA @ DEN | MIA 10, DEN 27 | DEN 92% | MIA +1135 / DEN -1135 | 10.3 – 26.3 | 3–20 / 14–40 | DEN -11.1 / DEN -16.5 | 39.1 / 36.5 | no edge | MIA (+800): EV +3.8%, 12%, stake 0.1u | no edge | Kyle McCord / Bo Nix |  |
| Sun 12/06 4:05 PM | PHI @ ARI | PHI 20, ARI 17 | PHI 64% | PHI -175 / ARI +175 | 21.4 – 17.1 | 10–34 / 7–28 | PHI -3.1 / PHI -4.5 | 36.8 / 38.5 | no edge | no edge | no edge | Joe Milton III / Carson Beck |  |
| Sun 12/06 4:25 PM | BUF @ NE | BUF 27, NE 17 | BUF 74% | BUF -285 / NE +285 | 26.4 – 18.1 | 14–39 / 7–30 | BUF -7.1 / BUF -8.5 | 45.6 / 44.5 | no edge | no edge | no edge | Josh Allen / Tommy DeVito |  |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 20, MIN 27 | MIN 71% | CAR +250 / MIN -250 | 18.8 – 25.7 | 7–30 / 14–38 | MIN -6.1 / MIN -7.0 | 43.3 / 44.5 | no edge | no edge | no edge | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 20, PIT 17 | HOU 58% | HOU -140 / PIT +140 | 19.5 – 16.9 | 9–31 / 7–27 | HOU -4.0 / HOU -2.5 | 39.2 / 37.5 | no edge | no edge | no edge | C.J. Stroud / Mason Rudolph | wind 16 mph |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 27 | SEA 69% | DAL +225 / SEA -225 | 22.6 – 28.9 | 10–34 / 17–41 | SEA -4.6 / SEA -6.5 | 49.4 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold |  |

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 68% | MIN -215 / NE +215 | 22.7 – 16.8 | 10–34 / 6–27 | MIN -4.8 / MIN -6.0 | 38.5 / 39.5 | no edge | no edge | no edge | Kirk Cousins / Tommy DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 55% | ATL +120 / CLE -120 | 18.4 – 19.8 | 7–30 / 9–31 | CLE -0.9 / CLE -1.5 | 36.7 / 40.5 | no edge | no edge | Under 40.5 (-109): EV +9.4%, 57%, stake 2.6u | Michael Penix Jr. / Shedeur Sanders | wind 22 mph |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 30, MIA 13 | CHI 89% | CHI -820 / MIA +820 | 28.9 – 13.8 | 16–42 / 3–24 | CHI -10.9 / CHI -15.5 | 43.2 / 44.5 | no edge | no edge | Under 44.5 (-110): EV +6.8%, 56%, stake 1.9u | Caleb Williams / Kyle McCord | wind 19 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | DEN 60% | DEN -150 / NYJ +150 | 22.9 – 19.7 | 11–35 / 9–31 | DEN -0.1 / DEN -3.5 | 44.7 / 42.5 | no edge | no edge | no edge | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 58% | HOU -135 / WAS +135 | 24.4 – 22.0 | 13–37 / 10–34 | HOU -1.4 / HOU -2.5 | 45.0 / 46.5 | no edge | no edge | no edge | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 23 | PHI 60% | IND +150 / PHI -150 | 19.6 – 22.8 | 9–31 / 11–35 | PK / PHI -3.5 | 37.4 / 42.5 | no edge | no edge | no edge | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 27, CIN 24 | KC 54% | KC -115 / CIN +115 | 24.6 – 23.3 | 13–37 / 13–35 | CIN -0.5 / KC -1.5 | 53.2 / 48.5 | no edge | no edge | no edge | Patrick Mahomes / Joe Burrow | wind 14 mph |
| Sun 12/13 1:00 PM | NO @ CAR | NO 20, CAR 27 | CAR 69% | NO +230 / CAR -230 | 19.0 – 25.5 | 8–31 / 13–38 | CAR -6.4 / CAR -6.5 | 42.9 / 44.5 | no edge | no edge | no edge | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 55% | TB +120 / BAL -120 | 20.9 – 22.4 | 10–33 / 10–34 | BAL -2.2 / BAL -1.5 | 44.0 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 20, DET 34 | DET 83% | TEN +490 / DET -490 | 21.5 – 33.9 | 10–34 / 21–47 | DET -12.2 / DET -12.5 | 49.8 / 55.5 | no edge | no edge | no edge | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 23 | LV 60% | LAC +150 / LV -150 | 19.7 – 22.7 | 9–31 / 10–35 | LV -3.3 / LV -3.0 | 34.6 / 42.5 | no edge | no edge | no edge | DJ Uiagalelei / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 20, SF 23 | SF 60% | LA +150 / SF -150 | 21.5 – 25.1 | 10–34 / 13–37 | SF -3.9 / SF -3.5 | 52.4 / 46.5 | no edge | no edge | no edge | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 24 | SEA 71% | NYG +250 / SEA -250 | 17.3 – 24.2 | 7–28 / 13–37 | SEA -6.6 / SEA -7.0 | 40.8 / 41.5 | no edge | no edge | no edge | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 23, GB 20 | BUF 61% | BUF -155 / GB +155 | 24.2 – 21.3 | 13–37 / 10–33 | BUF -2.5 / BUF -3.0 | 50.3 / 46.5 | no edge | no edge | no edge | Josh Allen / Jordan Love | wind 16 mph |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 23 | JAX 72% | PIT +255 / JAX -255 | 17.6 – 24.9 | 7–29 / 13–37 | JAX -9.9 / JAX -7.0 | 41.7 / 42.5 | no edge | no edge | no edge | Mason Rudolph / Trevor Lawrence |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 180 | 9.31 | 10.52 | 7.28 | 68.7% | 0.210 | 84.4% |
| Model only (before blending) | 180 | 9.48 | 11.13 | 7.48 | 68.7% | – | – |
| Betting line when predicted | 180 | 9.30 | 10.53 | 7.28 | 68.7% | – | – |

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

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.5 | +4.0 | +0.6 | +0.9 | 1717 |
| 2 | SF | +5.0 | +5.3 | +0.2 | -0.5 | 1688 |
| 3 | JAX | +5.0 | +2.7 | +1.5 | +0.8 | 1632 |
| 4 | DET | +4.3 | +3.8 | -0.5 | +1.0 | 1618 |
| 5 | CHI | +4.1 | +2.2 | +0.4 | +1.4 | 1655 |
| 6 | SEA | +4.1 | -0.1 | +3.2 | +0.9 | 1637 |
| 7 | LA | +3.5 | +2.7 | +2.0 | -1.2 | 1611 |
| 8 | KC | +3.2 | +3.1 | +1.6 | -1.4 | 1620 |
| 9 | CIN | +2.3 | +3.3 | -1.3 | +0.3 | 1607 |
| 10 | HOU | +2.0 | -0.2 | +1.6 | +0.6 | 1549 |
| 11 | NE | +2.0 | +1.6 | +0.2 | +0.2 | 1558 |
| 12 | GB | +1.4 | +1.8 | +0.6 | -1.0 | 1530 |
| 13 | MIN | +1.3 | -3.0 | +2.9 | +1.5 | 1605 |
| 14 | DEN | +1.2 | -0.5 | +1.6 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.3 | 1459 |
| 16 | BAL | +0.2 | +1.4 | -0.3 | -1.0 | 1438 |
| 17 | NYG | -0.1 | -0.3 | +0.0 | +0.2 | 1506 |
| 18 | PIT | -0.6 | -1.2 | +0.6 | +0.1 | 1572 |
| 19 | TB | -0.6 | -1.5 | +0.6 | +0.3 | 1445 |
| 20 | CAR | -0.7 | +0.6 | -1.1 | -0.2 | 1490 |
| 21 | WAS | -0.9 | -0.4 | -0.9 | +0.4 | 1483 |
| 22 | PHI | -1.1 | -2.3 | +0.9 | +0.3 | 1426 |
| 23 | IND | -2.3 | -1.5 | -1.0 | +0.2 | 1369 |
| 24 | NYJ | -2.9 | -1.6 | -2.0 | +0.6 | 1377 |
| 25 | CLE | -3.0 | -3.7 | +1.0 | -0.3 | 1441 |
| 26 | ATL | -3.3 | -1.9 | -0.3 | -1.0 | 1410 |
| 27 | NO | -3.6 | -2.5 | -0.2 | -0.9 | 1389 |
| 28 | LAC | -4.3 | -4.1 | +0.0 | -0.3 | 1354 |
| 29 | MIA | -5.1 | -2.7 | -1.3 | -1.1 | 1325 |
| 30 | LV | -5.2 | -3.3 | -2.3 | +0.4 | 1411 |
| 31 | ARI | -5.5 | -2.6 | -1.8 | -1.1 | 1343 |
| 32 | TEN | -6.4 | -3.0 | -3.2 | -0.2 | 1283 |

## Current model fit

- Fitted on 1873 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.49 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
