# NFL score predictions

Updated Sun Dec 20, 2026 12:45 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 20, WAS 23 | WAS 66% | ATL +200 / WAS -200 | 19.0 – 24.5 | 9–30 / 13–37 | WAS -4.7 / WAS -5.5 | 44.6 / 43.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 17, PIT 20 | PIT 58% | BAL +140 / PIT -140 | 18.6 – 21.0 | 8–30 / 10–33 | PIT -1.7 / PIT -2.5 | 44.2 / 39.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 30, CAR 27 | CIN 61% | CIN -155 / CAR +155 | 30.0 – 26.5 | 17–42 / 14–39 | CIN -4.1 / CIN -3.5 | 54.8 / 56.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 17, NYG 20 | NYG 58% | CLE +135 / NYG -135 | 19.0 – 21.5 | 9–30 / 10–34 | NYG -2.2 / NYG -2.5 | 38.1 / 40.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 24, TEN 27 | TEN 54% | IND +120 / TEN -120 | 23.1 – 24.4 | 12–35 / 13–37 | IND -0.5 / TEN -1.5 | 44.1 / 47.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 17, HOU 20 | HOU 60% | JAX +150 / HOU -150 | 18.8 – 21.7 | 7–30 / 10–34 | JAX -2.3 / HOU -3.5 | 43.8 / 40.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 17, GB 31 | GB 85% | MIA +575 / GB -575 | 15.7 – 28.8 | 6–27 / 16–42 | GB -9.6 / GB -13.5 | 46.7 / 44.5 | no edge | MIA (+660): EV +3.7%, 14%, stake 0.1u | no edge | Kyle McCord / Jordan Love |  |
| Sun 12/20 1:00 PM | NO @ TB | NO 20, TB 27 | TB 70% | NO +235 / TB -235 | 18.4 – 25.1 | 7–30 / 13–38 | TB -7.5 / TB -6.5 | 43.9 / 43.5 | no edge | no edge | no edge | Spencer Rattler / Baker Mayfield |  |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 63% | NYJ -170 / ARI +170 | 23.3 – 19.2 | 13–36 / 9–31 | NYJ -1.5 / NYJ -4.5 | 44.0 / 42.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 62% | DAL +160 / LA -160 | 24.1 – 27.4 | 13–37 / 16–40 | LA -2.0 / LA -3.5 | 54.4 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 27, LV 20 | DEN 70% | DEN -230 / LV +230 | 25.6 – 18.9 | 13–38 / 9–30 | DEN -7.8 / DEN -6.5 | 40.6 / 44.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 62% | DET +165 / MIN -165 | 20.9 – 24.5 | 10–33 / 13–37 | MIN -4.4 / MIN -3.5 | 43.7 / 45.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 13, KC 23 | KC 81% | NE +425 / KC -425 | 12.2 – 22.3 | 3–22 / 10–34 | KC -6.6 / KC -10.5 | 43.0 / 36.5 | no edge | no edge | Under 36.5 (-101): EV +7.3%, 54%, stake 1.8u | Tommy DeVito / Patrick Mahomes | wind 20 mph |

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 24, PHI 17 | HOU 75% | HOU -295 / PHI +295 | 23.4 – 15.4 | 12–36 / 6–27 | HOU -3.9 / HOU -8.5 | 39.1 / 39.5 | no edge | no edge | no edge | C.J. Stroud / Joe Milton III | wind 13 mph |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 64% | GB +180 / CHI -180 | 22.2 – 26.7 | 10–34 / 14–39 | CHI -4.4 / CHI -4.5 | 49.4 / 49.5 | no edge | no edge | no edge | Jordan Love / Caleb Williams | wind 13 mph |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 58% | BUF -140 / DEN +140 | 25.7 – 22.8 | 13–38 / 11–35 | BUF -2.2 / BUF -3.0 | 47.9 / 48.5 | no edge | no edge | no edge | Josh Allen / Bo Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 20, SEA 23 | SEA 64% | LA +175 / SEA -175 | 18.5 – 23.0 | 8–30 / 12–35 | SEA -4.8 / SEA -4.5 | 43.8 / 41.5 | no edge | no edge | no edge | Matthew Stafford / Sam Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 30, IND 23 | CIN 71% | CIN -245 / IND +245 | 29.3 – 22.2 | 17–42 / 10–34 | CIN -3.7 / CIN -7.5 | 48.7 / 51.5 | no edge | no edge | no edge | Joe Burrow / Anthony Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 70% | WAS +235 / MIN -235 | 18.5 – 25.0 | 7–30 / 13–37 | MIN -6.5 / MIN -6.5 | 41.9 / 43.5 | no edge | no edge | no edge | Jayden Daniels / Kirk Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 20, NO 23 | NO 60% | ARI +150 / NO -150 | 20.0 – 23.5 | 9–31 / 12–36 | NO -3.1 / NO -3.5 | 40.4 / 43.5 | no edge | no edge | no edge | Kedon Slovis / Spencer Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 20, PIT 23 | PIT 54% | CAR +120 / PIT -120 | 20.9 – 22.1 | 10–33 / 10–34 | CAR -0.8 / PIT -1.5 | 44.0 / 43.5 | no edge | no edge | no edge | Bryce Young / Mason Rudolph | wind 12 mph |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 20, BAL 23 | BAL 57% | CLE +135 / BAL -135 | 19.9 – 22.5 | 10–31 / 10–34 | BAL -3.8 / BAL -2.5 | 40.5 / 42.5 | no edge | no edge | no edge | Shedeur Sanders / Jacoby Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 23, MIA 20 | LAC 61% | LAC -155 / MIA +155 | 22.8 – 19.3 | 10–35 / 9–31 | LAC -3.7 / LAC -3.5 | 38.9 / 42.5 | no edge | no edge | no edge | Justin Herbert / Kyle McCord | wind 12 mph |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 17, NYJ 20 | NYJ 57% | NE +135 / NYJ -135 | 19.1 – 21.5 | 9–30 / 10–34 | NYJ -2.1 / NYJ -2.5 | 42.1 / 41.5 | no edge | no edge | no edge | Tommy DeVito / Geno Smith | wind 14 mph |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 61% | TB -160 / ATL +160 | 23.4 – 20.0 | 13–36 / 9–31 | TB -2.6 / TB -3.5 | 41.6 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Andy Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 57% | TEN +135 / LV -135 | 23.6 – 25.8 | 12–36 / 14–38 | TEN -0.5 / LV -2.5 | 43.3 / 49.5 | no edge | no edge | no edge | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 58% | SF -140 / KC +140 | 25.5 – 23.0 | 13–38 / 11–35 | SF -2.3 / SF -2.5 | 53.9 / 48.5 | no edge | no edge | no edge | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 30, DAL 27 | JAX 61% | JAX -155 / DAL +155 | 29.0 – 25.5 | 17–41 / 13–38 | JAX -3.1 / JAX -3.5 | 52.3 / 54.5 | no edge | no edge | no edge | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 70% | NYG +230 / DET -230 | 21.4 – 28.1 | 10–33 / 16–41 | DET -7.6 / DET -6.5 | 48.4 / 49.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 211 | 9.31 | 10.59 | 7.32 | 68.6% | 0.207 | 83.9% |
| Model only (before blending) | 211 | 9.41 | 11.15 | 7.50 | 69.5% | – | – |
| Betting line when predicted | 211 | 9.31 | 10.60 | 7.32 | 68.6% | – | – |

MAE is mean absolute error in points (lower is better). Brier scores the win chances (lower is better, 0.25 is a coin flip). Even the closing betting line misses the final margin by about 10 points per game.

80 of these games were played before the predictor went live. They are backfilled walk-forward (each week predicted from earlier weeks only) but with closing lines and actual starters, so they flatter the model slightly. Every game since is graded on the prediction logged before kickoff.

### Betting edges

Every edge logged with the last prediction before kickoff, graded at the price and stake logged with it (live predictions only; backfilled games, and edges logged before edges were priced from the final prediction, are left out). Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised.

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 0 | 0-0-0 | 0.0 | +0.00 | – | – |
| Moneyline | 3 | 0-3-0 | 0.6 | -0.56 | -100.0% | +4.7% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread line moved toward the model's early spread edge before kickoff: 5 of 7 games (71%). Lines moving toward the edge (closing line value) is the quickest sign that the model knows something the market doesn't yet.

### Week 15 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| SF @ LAC | 30–20 | 31–21 | 78% | yes |
| SEA @ PHI | 27–13 | 25–17 | 82% | yes |
| CHI @ BUF | 27–30 | 28–34 | 59% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.6 | +6.0 | +0.4 | -0.9 | 1725 |
| 2 | SEA | +5.5 | +0.9 | +3.2 | +1.4 | 1672 |
| 3 | BUF | +5.4 | +4.4 | -0.2 | +1.1 | 1726 |
| 4 | JAX | +4.5 | +1.8 | +2.0 | +0.7 | 1632 |
| 5 | CHI | +4.4 | +2.2 | +0.8 | +1.4 | 1668 |
| 6 | DET | +4.4 | +3.4 | +0.0 | +1.0 | 1633 |
| 7 | KC | +3.2 | +2.7 | +1.9 | -1.4 | 1595 |
| 8 | LA | +3.0 | +2.3 | +1.9 | -1.2 | 1595 |
| 9 | MIN | +2.2 | -2.8 | +3.7 | +1.3 | 1626 |
| 10 | GB | +2.1 | +2.4 | +0.5 | -0.8 | 1539 |
| 11 | NE | +1.9 | +0.8 | +0.8 | +0.4 | 1566 |
| 12 | DEN | +1.9 | -0.4 | +2.0 | +0.3 | 1628 |
| 13 | CIN | +1.4 | +2.7 | -1.5 | +0.3 | 1591 |
| 14 | HOU | +1.3 | -0.6 | +1.3 | +0.6 | 1522 |
| 15 | BAL | +0.4 | +1.3 | -0.3 | -0.6 | 1431 |
| 16 | DAL | -0.3 | +3.4 | -3.4 | -0.3 | 1446 |
| 17 | TB | -0.5 | -1.1 | +0.6 | -0.0 | 1465 |
| 18 | PIT | -0.6 | -1.3 | +0.5 | +0.2 | 1560 |
| 19 | CAR | -0.7 | +1.2 | -1.6 | -0.2 | 1492 |
| 20 | NYG | -1.0 | -0.3 | -0.5 | -0.2 | 1478 |
| 21 | WAS | -1.1 | -0.4 | -1.0 | +0.3 | 1467 |
| 22 | IND | -1.6 | -1.3 | -0.4 | +0.1 | 1413 |
| 23 | CLE | -1.7 | -3.0 | +1.4 | -0.1 | 1498 |
| 24 | PHI | -1.9 | -2.4 | +0.4 | +0.1 | 1366 |
| 25 | NYJ | -3.0 | -2.0 | -1.7 | +0.7 | 1372 |
| 26 | LAC | -3.7 | -3.6 | -0.2 | +0.1 | 1379 |
| 27 | ATL | -4.1 | -2.7 | -0.4 | -1.0 | 1382 |
| 28 | NO | -4.4 | -2.4 | -0.8 | -1.2 | 1354 |
| 29 | ARI | -5.4 | -2.5 | -1.9 | -1.0 | 1351 |
| 30 | MIA | -5.6 | -2.8 | -1.6 | -1.2 | 1312 |
| 31 | LV | -5.9 | -3.5 | -2.6 | +0.3 | 1366 |
| 32 | TEN | -6.0 | -2.5 | -3.2 | -0.3 | 1310 |

## Current model fit

- Fitted on 1904 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.47 points per point of net special-teams EPA.
- Weight on the betting line: 89% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
