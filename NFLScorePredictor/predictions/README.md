# NFL score predictions

Updated Sat Nov 28, 2026 03:55 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 12

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 11/29 1:00 PM | ATL @ MIN | ATL 17, MIN 23 | MIN 72% | ATL +255 / MIN -255 | 17.2 – 24.2 | 6–28 / 13–37 | MIN -7.1 / MIN -7.0 | 37.8 / 41.5 | no edge | no edge | no edge | Michael Penix Jr. / Kirk Cousins |  |
| Sun 11/29 1:00 PM | BAL @ HOU | BAL 20, HOU 27 | HOU 69% | BAL +225 / HOU -225 | 20.5 – 27.0 | 10–33 / 16–39 | HOU -6.0 / HOU -6.5 | 45.4 / 47.5 | no edge | no edge | no edge | Jacoby Brissett / C.J. Stroud |  |
| Sun 11/29 1:00 PM | NO @ CIN | NO 20, CIN 27 | CIN 76% | NO +320 / CIN -320 | 19.2 – 28.4 | 9–31 / 16–41 | CIN -6.9 / CIN -9.5 | 49.2 / 48.5 | no edge | no edge | no edge | Tyler Shough / Joe Burrow | wind 15 mph |
| Sun 11/29 1:00 PM | NYG @ IND | NYG 23, IND 20 | NYG 66% | NYG -195 / IND +195 | 23.3 – 18.2 | 12–35 / 7–29 | NYG -1.6 / NYG -5.5 | 41.8 / 41.5 | no edge | no edge | no edge | J.J. McCarthy / Anthony Richardson |  |
| Sun 11/29 1:00 PM | NYJ @ MIA | NYJ 20, MIA 17 | NYJ 67% | NYJ -205 / MIA +205 | 22.4 – 17.1 | 10–34 / 6–28 | NYJ -3.1 / NYJ -5.5 | 44.9 / 39.5 | no edge | no edge | no edge | Geno Smith / Kyle McCord |  |
| Sun 11/29 1:00 PM | TEN @ JAX | TEN 17, JAX 31 | JAX 87% | TEN +660 / JAX -660 | 17.3 – 31.2 | 6–28 / 19–44 | JAX -12.2 / JAX -14.0 | 45.4 / 48.5 | no edge | no edge | no edge | Cam Ward / Trevor Lawrence |  |
| Sun 11/29 4:05 PM | NE @ LAC | NE 20, LAC 17 | NE 62% | NE -160 / LAC +160 | 19.6 – 16.0 | 9–31 / 6–27 | NE -10.6 / NE -3.0 | 40.9 / 35.5 | no edge | no edge | no edge | Drake Maye / DJ Uiagalelei |  |
| Sun 11/29 4:25 PM | SEA @ SF | SEA 23, SF 20 | SEA 55% | SEA -125 / SF +125 | 21.8 – 20.3 | 10–34 / 10–32 | SEA -1.8 / SEA -1.5 | 44.2 / 42.5 | no edge | no edge | no edge | Sam Darnold / Mac Jones | wind 12 mph |
| Sun 11/29 4:25 PM | WAS @ ARI | WAS 24, ARI 17 | WAS 69% | WAS -225 / ARI +225 | 23.9 – 17.7 | 13–36 / 7–29 | WAS -3.4 / WAS -6.5 | 47.4 / 41.5 | no edge | no edge | no edge | Jayden Daniels / Josh Johnson |  |
| Sun 11/29 8:20 PM | LV @ CLE | LV 17, CLE 20 | CLE 66% | LV +200 / CLE -200 | 16.1 – 21.1 | 6–27 / 10–33 | CLE -10.2 / CLE -4.5 | 39.0 / 38.5 | no edge | no edge | Under 38.5 (-106): EV +3.9%, 53%, stake 1.0u | Fernando Mendoza / Deshaun Watson | wind 17 mph |
| Mon 11/30 8:15 PM | CAR @ TB | CAR 20, TB 23 | TB 60% | CAR +150 / TB -150 | 20.2 – 23.3 | 10–31 / 12–35 | TB -3.4 / TB -3.0 | 44.0 / 43.5 | no edge | no edge | no edge | Bryce Young / Baker Mayfield |  |

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/03 8:15 PM | KC @ LA | KC 20, LA 23 | LA 55% | KC +120 / LA -120 | 21.5 – 23.1 | 10–33 / 12–35 | LA -2.3 / LA -1.5 | 48.6 / 44.5 | no edge | no edge | no edge | Patrick Mahomes / Matthew Stafford |  |
| Sun 12/06 1:00 PM | CIN @ CLE | CIN 27, CLE 20 | CIN 67% | CIN -200 / CLE +200 | 26.1 – 20.4 | 14–38 / 9–33 | CIN -3.0 / CIN -6.0 | 48.1 / 46.5 | no edge | no edge | no edge | Joe Burrow / Deshaun Watson |  |
| Sun 12/06 1:00 PM | DET @ ATL | DET 27, ATL 24 | DET 61% | DET -155 / ATL +155 | 26.7 – 22.8 | 15–38 / 11–35 | DET -7.4 / DET -3.5 | 47.2 / 49.5 | no edge | no edge | no edge | Jared Goff / Michael Penix Jr. |  |
| Sun 12/06 1:00 PM | GB @ NO | GB 23, NO 20 | GB 63% | GB -175 / NO +175 | 25.5 – 21.0 | 13–38 / 10–33 | GB -4.1 / GB -4.5 | 45.4 / 46.5 | no edge | no edge | no edge | Jordan Love / Tyler Shough |  |
| Sun 12/06 1:00 PM | JAX @ CHI | JAX 24, CHI 27 | CHI 59% | JAX +145 / CHI -145 | 23.2 – 26.1 | 12–35 / 14–38 | CHI -2.0 / CHI -3.0 | 48.2 / 49.5 | no edge | no edge | no edge | Trevor Lawrence / Caleb Williams |  |
| Sun 12/06 1:00 PM | LAC @ TB | LAC 17, TB 23 | TB 67% | LAC +200 / TB -200 | 17.5 – 23.0 | 7–29 / 12–35 | TB -5.3 / TB -5.5 | 39.3 / 40.5 | no edge | no edge | no edge | Justin Herbert / Baker Mayfield |  |
| Sun 12/06 1:00 PM | SF @ NYG | SF 27, NYG 20 | SF 69% | SF -220 / NYG +220 | 28.2 – 21.7 | 16–41 / 10–34 | SF -6.5 / – | 50.0 / – | no line yet | no line yet | no line yet | Brock Purdy / J.J. McCarthy |  |
| Sun 12/06 1:00 PM | WAS @ TEN | WAS 23, TEN 20 | WAS 63% | WAS -170 / TEN +170 | 25.8 – 21.4 | 13–38 / 10–34 | WAS -3.9 / WAS -4.5 | 46.8 / 47.5 | no edge | no edge | no edge | Jayden Daniels / Cam Ward |  |
| Sun 12/06 4:05 PM | MIA @ DEN | MIA 13, DEN 27 | DEN 80% | MIA +410 / DEN -410 | 14.6 – 25.2 | 6–24 / 13–38 | DEN -10.5 / – | 39.8 / – | no line yet | no line yet | no line yet | Kyle McCord / Bo Nix |  |
| Sun 12/06 4:05 PM | PHI @ ARI | PHI 20, ARI 17 | PHI 59% | PHI -145 / ARI +145 | 20.2 – 17.3 | 9–31 / 7–28 | PHI -2.6 / PHI -3.0 | 37.5 / 37.5 | no edge | no edge | no edge | Joe Milton III / Carson Beck |  |
| Sun 12/06 4:25 PM | BUF @ NE | BUF 27, NE 17 | BUF 83% | BUF -475 / NE +475 | 28.1 – 16.5 | 16–41 / 6–27 | BUF -2.7 / BUF -12.5 | 50.4 / 44.5 | no edge | NE (+554): EV +10.2%, 17%, stake 0.5u | no edge | Josh Allen / Drake Maye |  |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 20, MIN 23 | MIN 68% | CAR +210 / MIN -210 | 18.9 – 24.5 | 8–30 / 13–37 | MIN -6.7 / MIN -5.5 | 42.6 / 43.5 | no edge | no edge | no edge | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 20, PIT 17 | HOU 63% | HOU -170 / PIT +170 | 21.6 – 17.7 | 10–34 / 7–29 | HOU -3.9 / – | 39.3 / – | no line yet | no line yet | no line yet | C.J. Stroud / Mason Rudolph |  |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 27 | SEA 68% | DAL +210 / SEA -210 | 22.8 – 28.7 | 10–35 / 17–41 | SEA -4.4 / SEA -6.0 | 49.7 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 168 | 9.45 | 10.60 | 7.37 | 68.3% | 0.212 | 84.2% |
| Model only (before blending) | 168 | 9.57 | 11.16 | 7.54 | 68.9% | – | – |
| Betting line when predicted | 168 | 9.44 | 10.61 | 7.36 | 68.3% | – | – |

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

### Week 12 results

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges |
|---|---|---|---|---|
| GB @ LA | 20–23 | 13–26 | 59% | yes |
| CHI @ DET | 30–27 | 39–35 | 54% | yes |
| PHI @ DAL | 20–27 | 39–38 | 24% | no |
| KC @ BUF | 20–23 | 10–13 | 59% | yes |
| DEN @ PIT | 20–17 | 5–27 | 35% | no |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.5 | +4.0 | +0.7 | +0.9 | 1717 |
| 2 | SF | +5.4 | +5.7 | +0.2 | -0.4 | 1677 |
| 3 | JAX | +4.6 | +2.4 | +1.6 | +0.7 | 1627 |
| 4 | DET | +4.3 | +3.8 | -0.5 | +1.0 | 1618 |
| 5 | CHI | +4.0 | +2.2 | +0.4 | +1.4 | 1655 |
| 6 | LA | +4.0 | +3.0 | +2.2 | -1.2 | 1638 |
| 7 | SEA | +3.8 | -0.0 | +3.0 | +0.8 | 1647 |
| 8 | KC | +2.8 | +3.0 | +1.4 | -1.5 | 1592 |
| 9 | CIN | +2.1 | +3.5 | -1.7 | +0.3 | 1599 |
| 10 | HOU | +2.0 | -0.2 | +1.6 | +0.6 | 1541 |
| 11 | NE | +1.5 | +1.4 | +0.1 | +0.1 | 1537 |
| 12 | GB | +1.4 | +1.8 | +0.7 | -1.0 | 1530 |
| 13 | MIN | +1.3 | -3.1 | +3.0 | +1.4 | 1595 |
| 14 | DEN | +1.2 | -0.5 | +1.6 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.2 | 1459 |
| 16 | BAL | +0.2 | +1.3 | -0.3 | -0.9 | 1446 |
| 17 | TB | -0.3 | -1.7 | +1.1 | +0.3 | 1482 |
| 18 | NYG | -0.4 | -0.6 | +0.2 | +0.0 | 1494 |
| 19 | PIT | -0.5 | -1.3 | +0.6 | +0.1 | 1572 |
| 20 | CAR | -1.2 | -0.1 | -1.0 | -0.2 | 1453 |
| 21 | PHI | -1.2 | -2.4 | +0.9 | +0.3 | 1426 |
| 22 | WAS | -1.2 | -0.3 | -1.3 | +0.3 | 1463 |
| 23 | IND | -2.1 | -1.7 | -0.8 | +0.4 | 1382 |
| 24 | CLE | -2.8 | -3.9 | +1.0 | +0.1 | 1460 |
| 25 | ATL | -3.2 | -2.1 | -0.3 | -0.9 | 1421 |
| 26 | NO | -3.2 | -2.1 | -0.3 | -0.8 | 1397 |
| 27 | NYJ | -3.5 | -1.5 | -2.4 | +0.4 | 1347 |
| 28 | LAC | -4.0 | -3.9 | +0.2 | -0.2 | 1376 |
| 29 | MIA | -4.4 | -2.1 | -1.4 | -0.9 | 1354 |
| 30 | ARI | -5.1 | -2.1 | -2.0 | -1.0 | 1363 |
| 31 | LV | -5.3 | -3.2 | -2.1 | +0.0 | 1391 |
| 32 | TEN | -6.1 | -3.1 | -3.0 | +0.0 | 1287 |

## Current model fit

- Fitted on 1861 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.46 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
