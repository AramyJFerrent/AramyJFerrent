# NFL score predictions

Updated Mon Nov 30, 2026 10:51 PM ET. Refreshed automatically every day of the season; each game's prediction is locked at kickoff and graded once the final score is in. Scores are the most likely real scoreline near the expected points; ranges cover 80% of simulated outcomes for each team.

Expected points blend the model with the betting line using the weight that has predicted best in recent seasons (see Current model fit). The spread and total columns show the model's own numbers next to the line, so you can see where it disagrees.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -200 means risk $200 to win $100, +200 means risk $100 to win $200. A sportsbook's price will be a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. Ties refund moneyline bets, so they are left out of these odds.

The edge columns price every side of the spread, moneyline and total with the final prediction, the model blended with the line: its expected points are run through the score simulator against the posted lines, and each side's expected value (EV) is what $1 staked returns on average at the posted price (pushes on whole-number lines and moneyline ties refund the stake). A side is an edge when its EV is at least +3%; the cell shows the best side, its price, its EV, its chance of winning and its stake. Stakes are a 25% share of the Kelly stake, in units of 1% of the bankroll, with at most 3 units on one game. Prices come from the nflverse schedule; a spread or total price marked * was not posted and is assumed to be -110. Moneylines are never assumed. Treat the edges as an experiment, not betting advice. The model's own numbers (the spread and total columns) often sit several points from the line, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. See the backtest for how they have done on past seasons; the live record is tracked below.

## 2026 Week 13

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/03 8:15 PM | KC @ LA | KC 23, LA 20 | KC 56% | KC -130 / LA +130 | 22.8 – 20.8 | 10–35 / 10–32 | LA -2.3 / KC -2.5 | 48.7 / 43.5 | no edge | no edge | no edge | Patrick Mahomes / Matthew Stafford |  |
| Sun 12/06 1:00 PM | CIN @ CLE | CIN 24, CLE 17 | CIN 70% | CIN -230 / CLE +230 | 24.7 – 17.8 | 13–37 / 7–30 | CIN -6.2 / CIN -7.0 | 45.0 / 42.5 | no edge | no edge | no edge | Joe Burrow / Shedeur Sanders |  |
| Sun 12/06 1:00 PM | DET @ ATL | DET 27, ATL 24 | DET 67% | DET -200 / ATL +200 | 29.1 – 23.4 | 17–41 / 12–35 | DET -7.6 / DET -5.5 | 47.5 / 52.5 | no edge | no edge | no edge | Jared Goff / Michael Penix Jr. |  |
| Sun 12/06 1:00 PM | GB @ NO | GB 27, NO 20 | GB 70% | GB -235 / NO +235 | 25.6 – 18.9 | 13–38 / 7–30 | GB -4.5 / GB -7.0 | 44.8 / 44.5 | no edge | no edge | no edge | Jordan Love / Tyler Shough |  |
| Sun 12/06 1:00 PM | JAX @ CHI | JAX 24, CHI 27 | CHI 60% | JAX +155 / CHI -155 | 22.1 – 25.4 | 10–34 / 13–38 | CHI -1.6 / CHI -3.5 | 48.6 / 47.5 | no edge | no edge | no edge | Trevor Lawrence / Caleb Williams |  |
| Sun 12/06 1:00 PM | LAC @ TB | LAC 13, TB 20 | TB 78% | LAC +350 / TB -350 | 13.4 – 22.4 | 3–24 / 10–34 | TB -9.0 / – | 35.8 / – | no line yet | no line yet | no line yet | DJ Uiagalelei / Baker Mayfield |  |
| Sun 12/06 1:00 PM | SF @ NYG | SF 27, NYG 20 | SF 68% | SF -210 / NYG +210 | 25.8 – 19.8 | 13–38 / 9–31 | SF -5.9 / SF -6.0 | 50.3 / 45.5 | no edge | no edge | no edge | Brock Purdy / J.J. McCarthy |  |
| Sun 12/06 1:00 PM | WAS @ TEN | WAS 27, TEN 20 | WAS 66% | WAS -195 / TEN +195 | 26.9 – 21.5 | 15–40 / 10–34 | WAS -4.5 / WAS -5.5 | 46.5 / 48.5 | no edge | no edge | no edge | Jayden Daniels / Cam Ward |  |
| Sun 12/06 4:05 PM | MIA @ DEN | MIA 10, DEN 24 | DEN 90% | MIA +865 / DEN -865 | 10.7 – 24.9 | 3–20 / 13–38 | DEN -11.2 / DEN -14.5 | 39.1 / 35.5 | no edge | no edge | no edge | Kyle McCord / Bo Nix |  |
| Sun 12/06 4:05 PM | PHI @ ARI | PHI 20, ARI 17 | PHI 63% | PHI -175 / ARI +175 | 21.4 – 17.1 | 10–34 / 7–28 | PHI -3.0 / PHI -4.5 | 36.8 / 38.5 | no edge | no edge | no edge | Joe Milton III / Carson Beck |  |
| Sun 12/06 4:25 PM | BUF @ NE | BUF 24, NE 17 | BUF 75% | BUF -305 / NE +305 | 25.7 – 16.9 | 13–38 / 6–28 | BUF -2.1 / BUF -9.5 | 50.7 / 42.5 | no edge | NE (+394): EV +8.8%, 22%, stake 0.6u | no edge | Josh Allen / Drake Maye |  |
| Sun 12/06 4:25 PM | CAR @ MIN | CAR 17, MIN 24 | MIN 70% | CAR +240 / MIN -240 | 18.0 – 24.6 | 7–30 / 13–37 | MIN -6.6 / – | 42.6 / – | no line yet | no line yet | no line yet | Bryce Young / Kirk Cousins |  |
| Sun 12/06 8:20 PM | HOU @ PIT | HOU 23, PIT 20 | HOU 59% | HOU -145 / PIT +145 | 21.5 – 18.4 | 10–33 / 7–30 | HOU -4.0 / HOU -3.0 | 39.3 / 40.5 | no edge | no edge | no edge | C.J. Stroud / Mason Rudolph | wind 13 mph |
| Mon 12/07 8:15 PM | DAL @ SEA | DAL 24, SEA 27 | SEA 69% | DAL +225 / SEA -225 | 22.6 – 28.9 | 10–34 / 17–41 | SEA -4.6 / SEA -6.5 | 49.5 / 51.5 | no edge | no edge | no edge | Dak Prescott / Sam Darnold |  |

## 2026 Week 14

| Kickoff (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected points | 80% range | Spread: model / line | Total: model / line | Spread edge | Moneyline edge | Total edge | QBs | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thu 12/10 8:15 PM | MIN @ NE | MIN 20, NE 17 | MIN 66% | MIN -190 / NE +190 | 21.6 – 16.8 | 10–34 / 7–28 | MIN -4.8 / – | 38.5 / – | no line yet | no line yet | no line yet | K.Cousins / T.DeVito |  |
| Sun 12/13 1:00 PM | ATL @ CLE | ATL 17, CLE 20 | CLE 62% | ATL +165 / CLE -165 | 17.9 – 21.7 | 7–29 / 10–34 | CLE -3.7 / – | 39.6 / – | no line yet | no line yet | no line yet | M.Penix / D.Watson |  |
| Sun 12/13 1:00 PM | CHI @ MIA | CHI 27, MIA 17 | CHI 82% | CHI -455 / MIA +455 | 27.1 – 16.1 | 16–40 / 6–27 | CHI -11.0 / – | 43.2 / – | no line yet | no line yet | no line yet | C.Williams / K.McCord |  |
| Sun 12/13 1:00 PM | DEN @ NYJ | DEN 23, NYJ 20 | NYJ 51% | DEN +105 / NYJ -105 | 22.4 – 22.4 | 10–34 / 10–34 | PK / – | 44.7 / – | no line yet | no line yet | no line yet | B.Nix / G.Smith |  |
| Sun 12/13 1:00 PM | HOU @ WAS | HOU 23, WAS 20 | HOU 55% | HOU -125 / WAS +125 | 23.2 – 21.8 | 12–35 / 10–34 | HOU -1.4 / – | 45.0 / – | no line yet | no line yet | no line yet | C.Stroud / J.Daniels |  |
| Sun 12/13 1:00 PM | IND @ PHI | IND 20, PHI 17 | PHI 50% | IND +100 / PHI -100 | 18.7 – 18.7 | 9–30 / 7–30 | PK / – | 37.5 / – | no line yet | no line yet | no line yet | A.Richardson / J.Milton |  |
| Sun 12/13 1:00 PM | NO @ CAR | NO 20, CAR 23 | CAR 62% | NO +165 / CAR -165 | 20.2 – 24.1 | 9–32 / 13–36 | CAR -3.9 / – | 44.3 / – | no line yet | no line yet | no line yet | T.Shough / B.Young |  |
| Sun 12/13 1:00 PM | TB @ BAL | TB 20, BAL 23 | BAL 55% | TB +120 / BAL -120 | 20.9 – 22.6 | 10–33 / 10–34 | BAL -1.7 / – | 43.5 / – | no line yet | no line yet | no line yet | B.Mayfield / J.Brissett |  |
| Sun 12/13 1:00 PM | TEN @ DET | TEN 17, DET 31 | DET 84% | TEN +510 / DET -510 | 18.9 – 31.1 | 7–31 / 19–44 | DET -12.2 / – | 50.0 / – | no line yet | no line yet | no line yet | C.Ward / J.Goff |  |
| Sun 12/13 4:05 PM | LAC @ LV | LAC 17, LV 20 | LV 61% | LAC +155 / LV -155 | 15.6 – 19.0 | 6–27 / 9–30 | LV -3.4 / – | 34.6 / – | no line yet | no line yet | no line yet | D.Uiagalelei / F.Mendoza |  |
| Sun 12/13 4:25 PM | KC @ CIN | KC 24, CIN 27 | CIN 52% | KC +110 / CIN -110 | 26.3 – 27.3 | 14–38 / 16–40 | CIN -0.9 / – | 53.6 / – | no line yet | no line yet | no line yet | P.Mahomes / J.Burrow |  |
| Sun 12/13 4:25 PM | LA @ SF | LA 27, SF 24 | LA 54% | LA -120 / SF +120 | 24.7 – 23.6 | 13–37 / 13–36 | LA -1.0 / – | 48.3 / – | no line yet | no line yet | no line yet | M.Stafford / M.Jones |  |
| Sun 12/13 4:25 PM | NYG @ SEA | NYG 17, SEA 23 | SEA 70% | NYG +235 / SEA -235 | 17.1 – 23.7 | 6–28 / 13–36 | SEA -6.6 / – | 40.8 / – | no line yet | no line yet | no line yet | J.McCarthy / S.Darnold |  |
| Sun 12/13 8:20 PM | BUF @ GB | BUF 27, GB 24 | BUF 58% | BUF -135 / GB +135 | 26.4 – 23.9 | 14–38 / 13–36 | BUF -2.5 / – | 50.3 / – | no line yet | no line yet | no line yet | J.Allen / J.Love |  |
| Mon 12/14 8:15 PM | PIT @ JAX | PIT 17, JAX 27 | JAX 79% | PIT +370 / JAX -370 | 15.9 – 25.9 | 6–27 / 14–38 | JAX -10.0 / – | 41.8 / – | no line yet | no line yet | no line yet | M.Rudolph / T.Lawrence |  |

## How the 2026 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-score MAE | Winners | Brier | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 178 | 9.26 | 10.46 | 7.25 | 68.9% | 0.209 | 84.6% |
| Model only (before blending) | 178 | 9.41 | 11.08 | 7.45 | 69.5% | – | – |
| Betting line when predicted | 178 | 9.25 | 10.47 | 7.25 | 68.9% | – | – |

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
| ATL @ MIN | 17–23 | 14–28 | 72% | yes |
| BAL @ HOU | 20–27 | 23–26 | 69% | yes |
| NO @ CIN | 20–27 | 9–19 | 76% | yes |
| NYG @ IND | 23–20 | 34–30 | 66% | no |
| NYJ @ MIA | 20–17 | 23–12 | 67% | yes |
| TEN @ JAX | 17–31 | 20–37 | 87% | yes |
| NE @ LAC | 20–17 | 35–10 | 62% | no |
| SEA @ SF | 20–17 | 17–20 | 44% | yes |
| WAS @ ARI | 24–17 | 27–17 | 68% | yes |
| LV @ CLE | 17–20 | 16–13 | 29% | yes |

## Power ratings

Points per game better than an average team on a neutral field, from opponent-adjusted EPA with this season's games weighted against a preseason prior. Defense is positive when it holds opponents below average.

| # | Team | Net | Offense | Defense | Special teams | Elo |
|---|---|---|---|---|---|---|
| 1 | BUF | +5.6 | +4.1 | +0.6 | +0.9 | 1717 |
| 2 | SF | +5.1 | +5.4 | +0.2 | -0.5 | 1688 |
| 3 | JAX | +5.0 | +2.7 | +1.5 | +0.8 | 1632 |
| 4 | DET | +4.3 | +3.9 | -0.6 | +1.0 | 1618 |
| 5 | CHI | +4.1 | +2.3 | +0.4 | +1.4 | 1655 |
| 6 | SEA | +4.1 | -0.1 | +3.2 | +0.9 | 1637 |
| 7 | LA | +4.0 | +3.1 | +2.1 | -1.2 | 1638 |
| 8 | KC | +2.8 | +3.0 | +1.3 | -1.6 | 1592 |
| 9 | CIN | +2.4 | +3.4 | -1.3 | +0.3 | 1607 |
| 10 | NE | +2.0 | +1.6 | +0.2 | +0.2 | 1558 |
| 11 | HOU | +2.0 | -0.2 | +1.5 | +0.6 | 1549 |
| 12 | GB | +1.5 | +1.8 | +0.6 | -1.0 | 1530 |
| 13 | MIN | +1.4 | -3.0 | +2.9 | +1.5 | 1605 |
| 14 | DEN | +1.1 | -0.5 | +1.5 | +0.1 | 1615 |
| 15 | DAL | +0.3 | +3.9 | -3.3 | -0.3 | 1459 |
| 16 | BAL | +0.2 | +1.4 | -0.3 | -1.0 | 1438 |
| 17 | NYG | -0.1 | -0.3 | +0.0 | +0.2 | 1506 |
| 18 | TB | -0.3 | -1.6 | +1.1 | +0.3 | 1482 |
| 19 | PIT | -0.5 | -1.2 | +0.6 | +0.1 | 1572 |
| 20 | WAS | -0.9 | -0.4 | -0.9 | +0.4 | 1483 |
| 21 | PHI | -1.1 | -2.3 | +0.8 | +0.3 | 1426 |
| 22 | CAR | -1.2 | -0.0 | -1.0 | -0.2 | 1453 |
| 23 | IND | -2.3 | -1.5 | -1.0 | +0.2 | 1369 |
| 24 | NYJ | -2.9 | -1.5 | -2.0 | +0.6 | 1377 |
| 25 | CLE | -3.0 | -3.7 | +1.0 | -0.3 | 1441 |
| 26 | ATL | -3.3 | -1.9 | -0.4 | -1.0 | 1410 |
| 27 | NO | -3.6 | -2.5 | -0.2 | -0.9 | 1389 |
| 28 | LAC | -4.4 | -4.2 | +0.0 | -0.3 | 1354 |
| 29 | LV | -5.2 | -3.2 | -2.3 | +0.4 | 1411 |
| 30 | MIA | -5.2 | -2.8 | -1.4 | -1.1 | 1325 |
| 31 | ARI | -5.5 | -2.6 | -1.8 | -1.1 | 1343 |
| 32 | TEN | -6.4 | -3.0 | -3.2 | -0.2 | 1283 |

## Current model fit

- Fitted on 1871 games from seasons 2020–2026.
- Home field: 1.5 points (1.9 in divisional games).
- QB adjustment: 0.84 points per point of QB value gap.
- Special teams: 0.48 points per point of net special-teams EPA.
- Weight on the betting line: 91% for the margin, 99% for the total.
- Wind: -0.20 total points per mph above 10 mph at open-air stadiums.
