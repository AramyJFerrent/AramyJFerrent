# NFL score predictions

Updated Wed Dec 09, 2026 11:09 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 65% | MIN -185 / NE +185 | 22.0 – 17.5 | 10–34 / 7–29 | MIN -4.5 / MIN -4.5 | 39.3 / 39.5 | no edge | no edge | no edge | Kirk Cousins / Tommy DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 60% | ATL +150 / CLE -150 | 16.1 – 19.1 | 6–27 / 9–31 | CLE -2.2 / CLE -3.0 | 36.3 / 35.5 | no edge | no edge | no edge | Andy Dalton / Shedeur Sanders |  |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 27, MIA 10 | CHI 90% | CHI -940 / MIA +940 | 26.9 – 11.7 | 15–40 / 3–21 | CHI -11.8 / CHI -15.5 | 42.7 / 40.5 | no edge | no edge | Under 40.5 (-106): EV +7.0%, 55%, stake 1.9u | Caleb Williams / Kyle McCord | wind 19 mph |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | DEN 59% | DEN -145 / NYJ +145 | 22.7 – 19.9 | 12–34 / 10–31 | DEN -0.6 / DEN -3.0 | 44.8 / 42.5 | no edge | no edge | no edge | Bo Nix / Geno Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 60% | HOU -150 / WAS +150 | 23.7 – 20.8 | 13–36 / 10–33 | HOU -1.4 / HOU -3.0 | 45.2 / 44.5 | no edge | no edge | no edge | C.J. Stroud / Jayden Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 23 | PHI 57% | IND +130 / PHI -130 | 19.6 – 21.9 | 9–31 / 10–34 | PHI -0.3 / PHI -2.5 | 37.8 / 41.5 | no edge | no edge | no edge | Anthony Richardson / Joe Milton III |  |
| Sun 12/13 1:00 PM | KC @ CIN | KC 27, CIN 24 | KC 57% | KC -135 / CIN +135 | 24.9 – 22.6 | 13–37 / 11–35 | KC -0.5 / KC -2.5 | 53.0 / 47.5 | no edge | no edge | no edge | Patrick Mahomes / Joe Burrow |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 20, CAR 27 | CAR 67% | NO +205 / CAR -205 | 20.0 – 25.5 | 9–31 / 14–38 | CAR -6.3 / CAR -5.5 | 43.6 / 45.5 | no edge | no edge | no edge | Spencer Rattler / Bryce Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 57% | TB +135 / BAL -135 | 20.5 – 23.0 | 10–32 / 12–35 | BAL -1.8 / BAL -2.5 | 44.2 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Jacoby Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 23, DET 31 | DET 79% | TEN +370 / DET -370 | 22.4 – 32.1 | 10–34 / 20–44 | DET -12.0 / DET -9.5 | 49.5 / 54.5 | no edge | no edge | no edge | Cam Ward / Jared Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 20, LV 23 | LV 59% | LAC +140 / LV -140 | 20.3 – 23.1 | 10–31 / 12–35 | LV -0.2 / LV -3.0 | 38.2 / 43.5 | no edge | no edge | no edge | Justin Herbert / Fernando Mendoza |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 20, SF 27 | SF 67% | LA +200 / SF -200 | 20.6 – 26.0 | 10–33 / 14–38 | SF -4.1 / SF -5.5 | 52.8 / 46.5 | no edge | no edge | no edge | Matthew Stafford / Brock Purdy |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 24 | SEA 73% | NYG +275 / SEA -275 | 16.5 – 24.0 | 6–27 / 13–36 | SEA -7.3 / SEA -7.5 | 41.5 / 40.5 | no edge | no edge | no edge | J.J. McCarthy / Sam Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 26, GB 23 | BUF 57% | BUF -130 / GB +130 | 26.0 – 23.5 | 14–38 / 13–35 | BUF -1.6 / BUF -2.5 | 50.2 / 49.5 | no edge | no edge | no edge | Josh Allen / Jordan Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 23 | JAX 70% | PIT +240 / JAX -240 | 15.8 – 22.5 | 6–27 / 10–34 | JAX -8.4 / JAX -6.5 | 41.3 / 38.5 | no edge | no edge | no edge | Mason Rudolph / Trevor Lawrence |  |

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/17 8:15 PM | SF @ LAC | SF 31, LAC 17 | SF 86% | SF -630 / LAC +630 | 29.8 – 16.7 | 18–43 / 6–28 | SF -9.1 / SF -13.5 | 48.5 / 46.5 | no edge | no edge | no edge | Brock Purdy / Justin Herbert |  |
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 24, PHI 17 | SEA 73% | SEA -275 / PHI +275 | 23.9 – 16.5 | 13–36 / 6–27 | SEA -6.8 / SEA -7.5 | 37.0 / 40.5 | no edge | no edge | no edge | Sam Darnold / Joe Milton III |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 24, BUF 27 | BUF 55% | CHI +120 / BUF -120 | 25.5 – 27.0 | 13–38 / 16–39 | BUF -1.9 / BUF -1.5 | 49.9 / 52.5 | no edge | no edge | no edge | Caleb Williams / Josh Allen |  |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 20, WAS 23 | WAS 68% | ATL +210 / WAS -210 | 18.5 – 24.0 | 7–30 / 13–36 | WAS -4.7 / WAS -5.5 | 43.3 / 42.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 17, PIT 20 | PIT 57% | BAL +135 / PIT -135 | 19.1 – 21.4 | 9–30 / 10–33 | PIT -0.3 / PIT -2.5 | 41.5 / 40.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 27, CAR 24 | CIN 61% | CIN -155 / CAR +155 | 27.0 – 23.6 | 16–39 / 13–35 | CIN -2.2 / CIN -3.5 | 53.1 / 50.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 17, NYG 20 | NYG 60% | CLE +150 / NYG -150 | 18.7 – 21.8 | 9–30 / 10–34 | NYG -3.8 / NYG -3.0 | 38.7 / 40.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 21, TEN 24 | TEN 56% | IND +130 / TEN -130 | 22.1 – 24.4 | 10–34 / 13–36 | IND -0.2 / TEN -2.5 | 43.8 / 46.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 27, HOU 24 | JAX 54% | JAX -115 / HOU +115 | 24.4 – 23.0 | 13–36 / 12–35 | JAX -0.1 / JAX -1.5 | 44.2 / 47.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 13, GB 27 | GB 89% | MIA +795 / GB -795 | 14.1 – 28.4 | 3–24 / 16–41 | GB -12.1 / GB -14.5 | 43.0 / 42.5 | no edge | no edge | no edge | Kyle McCord / Jordan Love |  |
| Sun 12/20 1:00 PM | NO @ TB | NO 20, TB 23 | TB 69% | NO +225 / TB -225 | 18.2 – 24.3 | 7–30 / 13–37 | TB -7.6 / TB -6.0 | 40.2 / 42.5 | no edge | no edge | no edge | Spencer Rattler / Baker Mayfield |  |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 60% | NYJ -150 / ARI +150 | 24.2 – 21.3 | 13–37 / 10–33 | NYJ -2.0 / NYJ -3.0 | 44.5 / 45.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 30 | LA 69% | DAL +220 / LA -220 | 22.6 – 28.9 | 12–34 / 17–41 | LA -3.7 / LA -6.5 | 53.2 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 23, LV 20 | DEN 65% | DEN -185 / LV +185 | 24.1 – 19.3 | 13–36 / 9–31 | DEN -7.5 / DEN -4.5 | 40.0 / 43.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 58% | DET +135 / MIN -135 | 21.5 – 24.0 | 10–34 / 13–36 | MIN -2.5 / MIN -2.5 | 45.5 / 45.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 17, KC 27 | KC 78% | NE +365 / KC -365 | 16.6 – 25.9 | 6–27 / 14–38 | KC -6.4 / KC -9.5 | 44.6 / 42.5 | no edge | no edge | no edge | Tommy DeVito / Patrick Mahomes |  |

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
