# NFL score predictions

Updated Thu Dec 17, 2026 01:25 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 15

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/17 8:15 PM | SF @ LAC | SF 30, LAC 20 | SF 78% | SF -355 / LAC +355 | 30.2 – 20.3 | 17–43 / 9–32 | SF -8.6 / SF -10.0 | 50.9 / 50.5 | no edge | no edge | no edge | Brock Purdy / Justin Herbert |  |
| Sat 12/19 5:00 PM | SEA @ PHI | SEA 23, PHI 13 | SEA 83% | SEA -485 / PHI +485 | 24.8 – 13.7 | 13–37 / 3–24 | SEA -8.5 / SEA -11.5 | 36.9 / 38.5 | no edge | no edge | no edge | Sam Darnold / Joe Milton III |  |
| Sat 12/19 8:20 PM | CHI @ BUF | CHI 27, BUF 30 | BUF 59% | CHI +145 / BUF -145 | 26.6 – 29.4 | 14–39 / 17–42 | BUF -1.9 / BUF -3.0 | 50.5 / 56.5 | no edge | no edge | no edge | Caleb Williams / Josh Allen | wind 12 mph |
| Sun 12/20 1:00 PM | ATL @ WAS | ATL 20, WAS 23 | WAS 67% | ATL +200 / WAS -200 | 18.0 – 23.5 | 7–30 / 12–36 | WAS -5.5 / WAS -5.5 | 43.9 / 41.5 | no edge | no edge | no edge | Andy Dalton / Jayden Daniels |  |
| Sun 12/20 1:00 PM | BAL @ PIT | BAL 17, PIT 20 | PIT 57% | BAL +135 / PIT -135 | 18.7 – 20.8 | 7–30 / 10–33 | BAL -0.6 / PIT -2.5 | 41.7 / 39.5 | no edge | no edge | no edge | Jacoby Brissett / Mason Rudolph |  |
| Sun 12/20 1:00 PM | CIN @ CAR | CIN 30, CAR 27 | CIN 60% | CIN -150 / CAR +150 | 29.4 – 26.1 | 17–42 / 14–38 | CIN -1.5 / CIN -3.5 | 53.7 / 55.5 | no edge | no edge | no edge | Joe Burrow / Bryce Young |  |
| Sun 12/20 1:00 PM | CLE @ NYG | CLE 20, NYG 23 | NYG 59% | CLE +145 / NYG -145 | 19.2 – 22.2 | 9–31 / 10–34 | NYG -2.5 / NYG -3.0 | 39.8 / 41.5 | no edge | no edge | no edge | Shedeur Sanders / J.J. McCarthy |  |
| Sun 12/20 1:00 PM | IND @ TEN | IND 27, TEN 24 | IND 54% | IND -115 / TEN +115 | 25.0 – 23.5 | 13–37 / 12–35 | IND -1.3 / IND -1.5 | 44.3 / 48.5 | no edge | no edge | no edge | Anthony Richardson / Cam Ward |  |
| Sun 12/20 1:00 PM | JAX @ HOU | JAX 20, HOU 23 | HOU 58% | JAX +140 / HOU -140 | 20.0 – 22.6 | 9–31 / 10–34 | JAX -0.7 / HOU -3.0 | 43.9 / 42.5 | no edge | no edge | no edge | Trevor Lawrence / C.J. Stroud |  |
| Sun 12/20 1:00 PM | MIA @ GB | MIA 13, GB 27 | GB 87% | MIA +650 / GB -650 | 14.6 – 27.9 | 6–24 / 16–41 | GB -12.0 / GB -13.5 | 44.3 / 42.5 | no edge | no edge | no edge | Kyle McCord / Jordan Love |  |
| Sun 12/20 1:00 PM | NO @ TB | NO 17, TB 24 | TB 70% | NO +235 / TB -235 | 17.9 – 24.6 | 7–30 / 13–37 | TB -7.5 / TB -6.5 | 41.6 / 42.5 | no edge | no edge | no edge | Spencer Rattler / Baker Mayfield |  |
| Sun 12/20 4:05 PM | NYJ @ ARI | NYJ 23, ARI 20 | NYJ 66% | NYJ -190 / ARI +190 | 24.3 – 19.2 | 13–37 / 9–31 | NYJ -1.8 / NYJ -5.5 | 43.9 / 43.5 | no edge | no edge | no edge | Geno Smith / Kedon Slovis |  |
| Sun 12/20 4:25 PM | DAL @ LA | DAL 24, LA 27 | LA 61% | DAL +155 / LA -155 | 24.0 – 27.5 | 13–37 / 16–40 | LA -3.4 / LA -3.5 | 53.2 / 51.5 | no edge | no edge | no edge | Dak Prescott / Matthew Stafford |  |
| Sun 12/20 4:25 PM | DEN @ LV | DEN 27, LV 20 | DEN 72% | DEN -255 / LV +255 | 26.3 – 19.2 | 14–39 / 9–31 | DEN -8.1 / DEN -7.0 | 40.3 / 45.5 | no edge | no edge | no edge | Bo Nix / Fernando Mendoza |  |
| Sun 12/20 8:20 PM | DET @ MIN | DET 20, MIN 23 | MIN 63% | DET +170 / MIN -170 | 20.1 – 24.4 | 10–31 / 13–37 | MIN -2.5 / MIN -4.5 | 44.4 / 44.5 | no edge | no edge | no edge | Jared Goff / Kirk Cousins |  |
| Mon 12/21 8:15 PM | NE @ KC | NE 13, KC 23 | KC 81% | NE +420 / KC -420 | 12.5 – 22.6 | 3–23 / 10–35 | KC -6.8 / KC -10.5 | 43.3 / 37.5 | no edge | no edge | Under 37.5 (-110): EV +11.1%, 58%, stake 3.0u | Tommy DeVito / Patrick Mahomes | wind 23 mph |

## 2026 Week 16

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/24 8:15 PM | HOU @ PHI | HOU 24, PHI 17 | HOU 70% | HOU -230 / PHI +230 | 22.6 – 16.4 | 10–34 / 6–27 | HOU -4.3 / HOU -6.5 | 38.1 / 41.5 | no edge | no edge | Under 41.5 (-106): EV +12.7%, 58%, stake 3.0u | C.Stroud / J.Milton | wind 23 mph |
| Fri 12/25 1:00 PM | GB @ CHI | GB 24, CHI 27 | CHI 64% | GB +180 / CHI -180 | 21.7 – 26.2 | 10–33 / 14–38 | CHI -4.6 / CHI -4.5 | 48.7 / 49.5 | no edge | no edge | Under 49.5 (-110): EV +5.3%, 55%, stake 1.5u | J.Love / C.Williams | wind 18 mph |
| Fri 12/25 4:30 PM | BUF @ DEN | BUF 27, DEN 24 | BUF 57% | BUF -135 / DEN +135 | 25.5 – 23.0 | 13–38 / 12–35 | BUF -1.9 / BUF -2.5 | 47.2 / 48.5 | no edge | no edge | no edge | J.Allen / B.Nix |  |
| Fri 12/25 8:15 PM | LA @ SEA | LA 17, SEA 20 | SEA 64% | LA +175 / SEA -175 | 18.0 – 22.5 | 7–30 / 10–34 | SEA -4.7 / SEA -4.5 | 43.2 / 40.5 | no edge | no edge | no edge | M.Stafford / S.Darnold |  |
| Sat 12/26 4:30 PM | CIN @ IND | CIN 30, IND 24 | CIN 72% | CIN -250 / IND +250 | 29.3 – 22.2 | 17–42 / 10–34 | CIN -3.7 / CIN -7.5 | 48.7 / 51.5 | no edge | no edge | no edge | J.Burrow / A.Richardson |  |
| Sat 12/26 8:00 PM | WAS @ MIN | WAS 17, MIN 23 | MIN 69% | WAS +230 / MIN -230 | 18.5 – 25.0 | 7–30 / 13–38 | MIN -6.5 / MIN -6.5 | 42.0 / 43.5 | no edge | no edge | no edge | J.Daniels / K.Cousins |  |
| Sun 12/27 1:00 PM | ARI @ NO | ARI 20, NO 23 | NO 61% | ARI +155 / NO -155 | 20.0 – 23.5 | 9–31 / 13–35 | NO -3.1 / NO -3.5 | 40.6 / 43.5 | no edge | no edge | no edge | K.Slovis / S.Rattler |  |
| Sun 12/27 1:00 PM | CAR @ PIT | CAR 20, PIT 23 | PIT 57% | CAR +130 / PIT -130 | 20.7 – 22.8 | 10–33 / 12–34 | CAR -0.9 / PIT -2.5 | 44.1 / 43.5 | no edge | no edge | no edge | B.Young / M.Rudolph |  |
| Sun 12/27 1:00 PM | CLE @ BAL | CLE 20, BAL 23 | BAL 58% | CLE +140 / BAL -140 | 19.9 – 22.6 | 9–31 / 10–34 | BAL -3.7 / BAL -2.5 | 40.7 / 42.5 | no edge | no edge | no edge | S.Sanders / J.Brissett |  |
| Sun 12/27 1:00 PM | LAC @ MIA | LAC 20, MIA 17 | LAC 61% | LAC -160 / MIA +160 | 21.6 – 18.0 | 10–34 / 7–30 | LAC -3.9 / LAC -3.5 | 39.0 / 41.5 | no edge | no edge | Under 41.5 (-109): EV +7.9%, 56%, stake 2.2u | J.Herbert / K.McCord | wind 20 mph |
| Sun 12/27 1:00 PM | NE @ NYJ | NE 20, NYJ 23 | NYJ 58% | NE +135 / NYJ -135 | 19.5 – 22.0 | 9–31 / 10–34 | NYJ -2.1 / NYJ -2.5 | 42.2 / 41.5 | no edge | no edge | no edge | T.DeVito / G.Smith |  |
| Sun 12/27 1:00 PM | TB @ ATL | TB 23, ATL 20 | TB 60% | TB -150 / ATL +150 | 23.5 – 20.0 | 12–35 / 9–32 | TB -2.7 / TB -3.5 | 41.6 / 43.5 | no edge | no edge | no edge | B.Mayfield / A.Dalton |  |
| Sun 12/27 4:05 PM | TEN @ LV | TEN 24, LV 27 | LV 56% | TEN +130 / LV -130 | 23.6 – 25.8 | 13–36 / 13–38 | TEN -0.5 / LV -2.5 | 43.5 / 49.5 | no edge | no edge | no edge | C.Ward / F.Mendoza |  |
| Sun 12/27 4:25 PM | SF @ KC | SF 27, KC 24 | SF 57% | SF -135 / KC +135 | 25.5 – 23.0 | 13–38 / 12–35 | SF -2.2 / SF -2.5 | 53.9 / 48.5 | no edge | no edge | no edge | B.Purdy / P.Mahomes |  |
| Sun 12/27 8:20 PM | JAX @ DAL | JAX 30, DAL 27 | JAX 61% | JAX -155 / DAL +155 | 29.0 – 25.5 | 17–41 / 13–38 | JAX -3.2 / JAX -3.5 | 52.5 / 54.5 | no edge | no edge | no edge | T.Lawrence / D.Prescott |  |
| Mon 12/28 8:15 PM | NYG @ DET | NYG 20, DET 27 | DET 70% | NYG +235 / DET -235 | 21.4 – 28.1 | 10–34 / 16–41 | DET -7.6 / DET -6.5 | 48.6 / 49.5 | no edge | no edge | no edge | J.McCarthy / J.Goff |  |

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
