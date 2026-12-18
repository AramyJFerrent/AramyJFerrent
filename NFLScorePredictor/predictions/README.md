# NFL score predictions

Updated Fri Dec 18, 2026 01:07 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 23, PHI 13 | SEA 82% | SEA -470 / PHI +470 | 24.8 – 13.7 | 13–37 / 3–24 | SEA -8.6 / SEA -11.5 | 38.6 / 38.5 | no edge | no edge | no edge | Sam Darnold / Joe Milton III |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 27, BUF 30 | BUF 59% | CHI +145 / BUF -145 | 26.7 – 29.7 | 14–39 / 17–42 | BUF -2.7 / BUF -3.0 | 50.1 / 56.5 | no edge | no edge | no edge | Caleb Williams / Josh Allen |  |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 17, WAS 23 | WAS 67% | ATL +205 / WAS -205 | 18.0 – 23.5 | 7–30 / 12–36 | WAS -5.5 / WAS -5.5 | 43.9 / 41.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 17, PIT 20 | PIT 57% | BAL +130 / PIT -130 | 18.6 – 20.8 | 7–30 / 10–32 | BAL -0.6 / PIT -2.5 | 41.7 / 39.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 30, CAR 27 | CIN 60% | CIN -150 / CAR +150 | 29.4 – 26.1 | 17–42 / 14–38 | CIN -1.5 / CIN -3.5 | 53.7 / 55.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 20, NYG 23 | NYG 60% | CLE +150 / NYG -150 | 19.3 – 22.2 | 9–31 / 10–34 | NYG -2.5 / NYG -3.0 | 39.8 / 41.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 27, TEN 24 | IND 54% | IND -115 / TEN +115 | 25.0 – 23.5 | 13–37 / 12–36 | IND -1.2 / IND -1.5 | 44.3 / 48.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 17, HOU 20 | HOU 59% | JAX +145 / HOU -145 | 18.7 – 21.8 | 9–30 / 10–34 | JAX -0.7 / HOU -3.5 | 43.8 / 40.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 13, GB 27 | GB 87% | MIA +665 / GB -665 | 14.3 – 27.7 | 6–25 / 16–41 | GB -11.9 / GB -13.5 | 44.4 / 42.5 | no edge | no edge | no edge | Kyle McCord / Jordan Love | wind 13 mph |
| Sun 12/20 1:00 PM | NO @ TB | NO 17, TB 23 | TB 70% | NO +235 / TB -235 | 17.9 – 24.5 | 7–30 / 13–37 | TB -7.5 / TB -6.5 | 41.6 / 42.5 | no edge | no edge | no edge | Spencer Rattler / Baker Mayfield |  |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 65% | NYJ -185 / ARI +185 | 24.3 – 19.2 | 13–37 / 9–31 | NYJ -1.8 / NYJ -5.5 | 43.9 / 43.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 61% | DAL +155 / LA -155 | 24.0 – 27.5 | 13–37 / 16–40 | LA -3.4 / LA -3.5 | 53.1 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 27, LV 20 | DEN 72% | DEN -255 / LV +255 | 26.3 – 19.2 | 14–38 / 9–31 | DEN -8.1 / DEN -7.0 | 40.2 / 45.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 64% | DET +180 / MIN -180 | 20.1 – 24.4 | 9–31 / 13–37 | MIN -2.5 / MIN -4.5 | 44.4 / 44.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 13, KC 23 | KC 80% | NE +400 / KC -400 | 12.7 – 22.8 | 3–23 / 10–35 | KC -6.7 / KC -10.5 | 43.3 / 37.5 | no edge | no edge | Under 37.5 (-110): EV +10.0%, 58%, stake 2.8u | Tommy DeVito / Patrick Mahomes | wind 21 mph |

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 24, PHI 17 | HOU 69% | HOU -225 / PHI +225 | 23.9 – 17.6 | 13–36 / 7–29 | HOU -4.3 / HOU -6.5 | 38.1 / 41.5 | no edge | no edge | no edge | C.J. Stroud / Joe Milton III |  |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 64% | GB +180 / CHI -180 | 22.1 – 26.6 | 10–34 / 15–38 | CHI -4.6 / CHI -4.5 | 48.8 / 49.5 | no edge | no edge | no edge | Jordan Love / Caleb Williams | wind 14 mph |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 58% | BUF -135 / DEN +135 | 25.0 – 22.5 | 13–37 / 10–34 | BUF -1.9 / BUF -2.5 | 47.2 / 47.5 | no edge | no edge | no edge | Josh Allen / Bo Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 17, SEA 20 | SEA 64% | LA +180 / SEA -180 | 18.0 – 22.5 | 7–29 / 10–34 | SEA -4.7 / SEA -4.5 | 43.3 / 40.5 | no edge | no edge | no edge | Matthew Stafford / Sam Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 30, IND 24 | CIN 71% | CIN -245 / IND +245 | 29.3 – 22.2 | 17–42 / 10–34 | CIN -3.7 / CIN -7.5 | 48.7 / 51.5 | no edge | IND (+368): EV +5.0%, 22%, stake 0.3u | no edge | Joe Burrow / Anthony Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 24 | MIN 70% | WAS +235 / MIN -235 | 18.5 – 25.0 | 7–30 / 13–37 | MIN -6.5 / MIN -6.5 | 42.0 / 43.5 | no edge | no edge | no edge | Jayden Daniels / Kirk Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 20, NO 23 | NO 61% | ARI +155 / NO -155 | 20.0 – 23.5 | 9–31 / 12–36 | NO -3.1 / NO -3.5 | 40.6 / 43.5 | no edge | no edge | no edge | Kedon Slovis / Spencer Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 20, PIT 23 | PIT 54% | CAR +120 / PIT -120 | 21.0 – 22.2 | 10–33 / 10–34 | CAR -0.8 / PIT -1.5 | 44.1 / 43.5 | no edge | no edge | no edge | Bryce Young / Mason Rudolph |  |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 20, BAL 23 | BAL 59% | CLE +145 / BAL -145 | 19.8 – 22.5 | 9–31 / 10–34 | BAL -3.8 / BAL -2.5 | 40.7 / 42.5 | no edge | no edge | no edge | Shedeur Sanders / Jacoby Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 20, MIA 17 | LAC 62% | LAC -165 / MIA +165 | 21.7 – 18.2 | 10–34 / 7–30 | LAC -3.7 / LAC -3.5 | 39.1 / 41.5 | no edge | no edge | Under 41.5 (-110): EV +5.0%, 55%, stake 1.4u | Justin Herbert / Kyle McCord | wind 18 mph |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 20, NYJ 23 | NYJ 58% | NE +135 / NYJ -135 | 19.3 – 21.8 | 9–31 / 10–34 | NYJ -2.1 / NYJ -2.5 | 42.2 / 41.5 | no edge | no edge | no edge | Tommy DeVito / Geno Smith | wind 12 mph |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 61% | TB -155 / ATL +155 | 23.4 – 20.0 | 13–35 / 9–31 | TB -2.7 / TB -3.5 | 41.7 / 43.5 | no edge | no edge | no edge | Baker Mayfield / Andy Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 56% | TEN +130 / LV -130 | 23.6 – 25.8 | 13–35 / 14–38 | TEN -0.5 / LV -2.5 | 43.4 / 49.5 | no edge | no edge | no edge | Cam Ward / Fernando Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 26, KC 23 | SF 58% | SF -135 / KC +135 | 25.5 – 23.0 | 14–38 / 12–35 | SF -2.3 / SF -2.5 | 54.1 / 48.5 | no edge | no edge | no edge | Brock Purdy / Patrick Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 30, DAL 27 | JAX 61% | JAX -155 / DAL +155 | 29.0 – 25.5 | 17–41 / 13–38 | JAX -3.2 / JAX -3.5 | 52.5 / 54.5 | no edge | no edge | no edge | Trevor Lawrence / Dak Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 70% | NYG +230 / DET -230 | 21.4 – 28.1 | 10–34 / 16–41 | DET -7.6 / DET -6.5 | 48.5 / 49.5 | no edge | no edge | no edge | J.J. McCarthy / Jared Goff |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 209 | 9.37 | 10.65 | 7.36 | 68.3% | 0.208 | 83.7% |
| Model only (before blending) | 209 | 9.48 | 11.18 | 7.54 | 69.2% | – | – |
| Betting line when predicted | 209 | 9.36 | 10.66 | 7.36 | 68.3% | – | – |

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

### Week 15 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| SF @ LAC | 30–20 | 31–21 | 78% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | SF | +5.6 | +6.1 | +0.4 | -0.9 | 1725 |
| 2 | SEA | +5.4 | +0.6 | +3.5 | +1.3 | 1664 |
| 3 | BUF | +5.1 | +4.1 | +0.1 | +1.0 | 1711 |
| 4 | CHI | +4.6 | +1.9 | +1.1 | +1.5 | 1683 |
| 5 | JAX | +4.5 | +1.9 | +1.9 | +0.7 | 1632 |
| 6 | DET | +4.4 | +3.4 | -0.0 | +1.0 | 1633 |
| 7 | KC | +3.2 | +2.8 | +1.8 | -1.4 | 1595 |
| 8 | LA | +3.0 | +2.3 | +1.9 | -1.2 | 1595 |
| 9 | MIN | +2.2 | -2.7 | +3.7 | +1.3 | 1626 |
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
| 20 | NYG | -1.0 | -0.3 | -0.6 | -0.2 | 1478 |
| 21 | WAS | -1.0 | -0.3 | -1.0 | +0.3 | 1467 |
| 22 | IND | -1.5 | -1.2 | -0.5 | +0.1 | 1413 |
| 23 | CLE | -1.7 | -3.0 | +1.4 | -0.1 | 1498 |
| 24 | PHI | -1.9 | -2.7 | +0.6 | +0.2 | 1374 |
| 25 | NYJ | -3.0 | -2.0 | -1.8 | +0.7 | 1372 |
| 26 | LAC | -3.7 | -3.5 | -0.3 | +0.1 | 1379 |
| 27 | ATL | -4.1 | -2.6 | -0.4 | -1.0 | 1382 |
| 28 | NO | -4.4 | -2.4 | -0.8 | -1.2 | 1354 |
| 29 | ARI | -5.4 | -2.5 | -1.9 | -1.0 | 1351 |
| 30 | MIA | -5.6 | -2.7 | -1.6 | -1.2 | 1312 |
| 31 | LV | -5.9 | -3.4 | -2.7 | +0.3 | 1366 |
| 32 | TEN | -6.0 | -2.4 | -3.3 | -0.2 | 1310 |

## Current model fit

- Fitted on 1902 games from seasons 2020–2026.
- Home field: 1.6 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 89% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
