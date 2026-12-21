# MLB score predictions

Updated Mon Dec 21, 2026 05:11 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at first pitch and graded once the final score is in.

Each game is simulated 10,000 times inning by inning from tonight's starting pitchers, lineups and bullpens, with the home team skipping the bottom of the ninth when ahead, walk-offs, and the runner on second in regular-season extra innings. The predicted score is a common final score in which the likelier winner wins. Baseball is the most luck-driven of the major sports, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Lineups marked ✓ are the posted ones; "proj." is the lineup the team last used against a starter of the same hand, replaced once the real one posts (usually a few hours before first pitch).

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The run line is the favorite's chance to win by two or more.

The edge columns give the expected value of a bet per $1 staked at the posted price, from the final prediction: the model's runs blended with the market's, simulated against the posted run line and total (a push on a whole-number total returns the stake), and anchored to the market's own chances so only what the blend moves off the market counts. The model alone disagrees with the line in most games, but the blend keeps only the share of that disagreement the model has earned, so edges are rare. A side counts as an edge when its EV is 3% or more; each market shows its best side, as "pick (price): EV, its chance, its stake", the stake being a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. A total with no posted price is assumed to be -110 on both sides and marked -110*; run-line and moneyline prices are never assumed, so without one the run line shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Wednesday, March 24

| Time (ET) | Game | Starting pitchers | Predicted score | Win chance | Fair moneyline | Moneyline | Expected runs | 80% range | Run line | Total: model / line | First 5 (fair) | Extra innings | Lineups | Run line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:10 PM | BOS @ SEA | TBD / TBD | BOS 3, SEA 4 | SEA 53% | BOS +115 / SEA -115 | – | 4.0 – 4.1 | 1–8 / 1–8 | SEA -1.5 36% | 8.1 | SEA -120, 4.6 runs | 10% | proj. / proj. | no line yet; fair SEA -1.5 +180, BOS +1.5 -180 | no line yet | no line yet |

## Thursday, March 25

| Time (ET) | Game | Starting pitchers | Predicted score | Win chance | Fair moneyline | Moneyline | Expected runs | 80% range | Run line | Total: model / line | First 5 (fair) | Extra innings | Lineups | Run line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4:33 AM | CLE @ CHC | TBD / TBD | CLE 3, CHC 4 | CHC 54% | CLE +115 / CHC -115 | – | 4.2 – 4.5 | 1–8 / 1–9 | CHC -1.5 37% | 8.7 | CHC -120, 4.9 runs | 9% | proj. / proj. | no line yet; fair CHC -1.5 +170, CLE +1.5 -170 | no line yet | no line yet |
| 6:33 AM | ATL @ LAD | TBD / TBD | ATL 4, LAD 5 | LAD 57% | ATL +135 / LAD -135 | – | 4.3 – 4.9 | 1–8 / 1–9 | LAD -1.5 40% | 9.2 | LAD -135, 5.3 runs | 8% | proj. / proj. | no line yet; fair LAD -1.5 +145, ATL +1.5 -145 | no line yet | no line yet |
| 1:10 PM | CWS @ DET | TBD / TBD | CWS 4, DET 5 | DET 52% | CWS +110 / DET -110 | – | 4.4 – 4.4 | 1–9 / 1–8 | DET -1.5 35% | 8.7 | DET -105, 5.0 runs | 9% | proj. / proj. | no line yet; fair DET -1.5 +190, CWS +1.5 -190 | no line yet | no line yet |
| 1:35 PM | TOR @ NYY | TBD / TBD | TOR 4, NYY 5 | NYY 54% | TOR +120 / NYY -120 | – | 4.3 – 4.5 | 1–8 / 1–9 | NYY -1.5 37% | 8.7 | NYY -120, 4.9 runs | 9% | proj. / proj. | no line yet; fair NYY -1.5 +170, TOR +1.5 -170 | no line yet | no line yet |
| 2:10 PM | LAA @ MIL | TBD / TBD | LAA 3, MIL 4 | MIL 66% | LAA +190 / MIL -190 | – | 3.4 – 4.8 | 0–7 / 1–9 | MIL -1.5 47% | 8.2 | MIL -175, 4.7 runs | 9% | proj. / proj. | no line yet; fair MIL -1.5 +115, LAA +1.5 -115 | no line yet | no line yet |
| 4:05 PM | PHI @ WSH | TBD / TBD | PHI 5, WSH 4 | PHI 52% | PHI -110 / WSH +110 | – | 4.8 – 4.2 | 1–9 / 1–8 | PHI -1.5 40% | 9.0 | PHI -100, 5.0 runs | 9% | proj. / proj. | no line yet; fair WSH +1.5 -150, PHI -1.5 +150 | no line yet | no line yet |
| 4:05 PM | COL @ SF | TBD / TBD | COL 3, SF 4 | SF 53% | COL +115 / SF -115 | – | 4.1 – 4.2 | 1–8 / 1–8 | SF -1.5 35% | 8.4 | SF -115, 4.6 runs | 9% | proj. / proj. | no line yet; fair SF -1.5 +185, COL +1.5 -185 | no line yet | no line yet |
| 4:10 PM | BAL @ TB | TBD / TBD | BAL 3, TB 4 | TB 55% | BAL +120 / TB -120 | – | 4.0 – 4.3 | 1–8 / 1–8 | TB -1.5 37% | 8.3 | TB -120, 4.7 runs | 9% | proj. / proj. | no line yet; fair TB -1.5 +175, BAL +1.5 -175 | no line yet | no line yet |
| 4:10 PM | ARI @ SD | TBD / TBD | ARI 4, SD 5 | SD 53% | ARI +115 / SD -115 | – | 4.3 – 4.5 | 1–8 / 1–9 | SD -1.5 36% | 8.7 | SD -115, 5.0 runs | 9% | proj. / proj. | no line yet; fair SD -1.5 +175, ARI +1.5 -175 | no line yet | no line yet |
| 4:10 PM | NYM @ MIA | TBD / TBD | NYM 5, MIA 4 | NYM 53% | NYM -110 / MIA +110 | – | 4.7 – 4.1 | 1–9 / 1–8 | NYM -1.5 41% | 8.7 | NYM -110, 4.8 runs | 9% | proj. / proj. | no line yet; fair MIA +1.5 -145, NYM -1.5 +145 | no line yet | no line yet |
| 4:10 PM | MIN @ KC | TBD / TBD | MIN 4, KC 5 | KC 54% | MIN +115 / KC -115 | – | 4.5 – 4.7 | 1–9 / 1–9 | KC -1.5 37% | 9.1 | KC -120, 5.2 runs | 9% | proj. / proj. | no line yet; fair KC -1.5 +170, MIN +1.5 -170 | no line yet | no line yet |
| 4:10 PM | TEX @ HOU | TBD / TBD | TEX 4, HOU 5 | HOU 56% | TEX +130 / HOU -130 | – | 4.2 – 4.6 | 1–8 / 1–9 | HOU -1.5 39% | 8.8 | HOU -125, 4.9 runs | 9% | proj. / proj. | no line yet; fair HOU -1.5 +155, TEX +1.5 -155 | no line yet | no line yet |
| 4:10 PM | STL @ CIN | TBD / TBD | STL 3, CIN 4 | CIN 53% | STL +110 / CIN -110 | – | 4.2 – 4.2 | 1–8 / 1–8 | CIN -1.5 35% | 8.3 | CIN -110, 4.7 runs | 9% | proj. / proj. | no line yet; fair CIN -1.5 +185, STL +1.5 -185 | no line yet | no line yet |
| 4:12 PM | ATH @ PIT | TBD / TBD | ATH 4, PIT 5 | PIT 57% | ATH +135 / PIT -135 | – | 4.2 – 4.7 | 1–8 / 1–9 | PIT -1.5 40% | 9.0 | PIT -130, 5.0 runs | 9% | proj. / proj. | no line yet; fair PIT -1.5 +155, ATH +1.5 -155 | no line yet | no line yet |

## How the 2027 predictions have done

Nothing graded yet; results appear here after the first predicted games finish.

## Power ratings

Runs per game better than an average team against an average opponent at a neutral park, from the run model. The lineup is the team's latest one against average pitching; the rotation is its last five starters, weighted by how deep they go, and the bullpen its relievers by recent use; "fielding and the rest" is what the team's runs allowed say beyond its pitchers' own numbers. Positive is better on every side of the ball.

| # | Team | Net | Lineup | Rotation | Bullpen | Fielding and the rest | Starter innings | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | LAD | +1.42 | +0.74 | +0.40 | +0.10 | +0.17 | 5.2 | 1551 |
| 2 | MIL | +0.81 | +0.33 | +0.16 | +0.13 | +0.18 | 4.9 | 1576 |
| 3 | ATL | +0.70 | +0.36 | +0.15 | +0.08 | +0.10 | 5.1 | 1519 |
| 4 | CHC | +0.61 | +0.53 | +0.03 | +0.00 | +0.04 | 5.3 | 1526 |
| 5 | PHI | +0.58 | +0.20 | +0.23 | +0.09 | +0.06 | 5.5 | 1521 |
| 6 | NYY | +0.56 | +0.16 | +0.20 | +0.06 | +0.14 | 5.2 | 1540 |
| 7 | SD | +0.55 | +0.36 | -0.03 | +0.13 | +0.08 | 5.0 | 1531 |
| 8 | TB | +0.55 | +0.09 | +0.23 | +0.12 | +0.12 | 5.2 | 1535 |
| 9 | SEA | +0.49 | +0.37 | +0.14 | +0.04 | -0.06 | 5.3 | 1483 |
| 10 | NYM | +0.48 | +0.49 | -0.02 | +0.03 | -0.03 | 5.2 | 1498 |
| 11 | ARI | +0.47 | +0.39 | +0.01 | +0.10 | -0.02 | 5.2 | 1508 |
| 12 | HOU | +0.46 | +0.38 | +0.04 | +0.06 | -0.03 | 4.9 | 1493 |
| 13 | CLE | +0.43 | +0.10 | +0.14 | +0.12 | +0.08 | 4.6 | 1509 |
| 14 | BOS | +0.25 | -0.01 | +0.08 | +0.07 | +0.11 | 5.0 | 1521 |
| 15 | PIT | +0.24 | +0.02 | +0.14 | +0.05 | +0.03 | 4.7 | 1505 |
| 16 | DET | +0.24 | +0.12 | -0.00 | +0.07 | +0.05 | 5.0 | 1508 |
| 17 | CWS | +0.16 | +0.18 | -0.04 | +0.03 | -0.01 | 4.4 | 1505 |
| 18 | TEX | +0.15 | +0.06 | +0.05 | +0.05 | -0.01 | 5.0 | 1492 |
| 19 | MIN | +0.13 | +0.08 | +0.09 | +0.02 | -0.07 | 5.3 | 1480 |
| 20 | TOR | +0.08 | -0.04 | +0.03 | +0.03 | +0.05 | 4.8 | 1501 |
| 21 | BAL | +0.01 | +0.02 | -0.08 | +0.06 | +0.02 | 5.4 | 1497 |
| 22 | KC | -0.15 | -0.01 | -0.04 | -0.03 | -0.06 | 5.2 | 1473 |
| 23 | WSH | -0.19 | +0.05 | -0.08 | -0.06 | -0.10 | 4.7 | 1483 |
| 24 | MIA | -0.31 | -0.24 | -0.05 | +0.01 | -0.02 | 4.8 | 1501 |
| 25 | STL | -0.33 | -0.20 | -0.10 | -0.01 | -0.02 | 5.1 | 1488 |
| 26 | CIN | -0.53 | -0.17 | -0.22 | +0.00 | -0.14 | 5.0 | 1470 |
| 27 | ATH | -0.54 | +0.01 | -0.18 | -0.06 | -0.31 | 4.8 | 1437 |
| 28 | LAA | -0.60 | -0.51 | -0.02 | -0.03 | -0.04 | 5.2 | 1456 |
| 29 | SF | -0.64 | -0.51 | -0.11 | -0.02 | -0.00 | 4.8 | 1474 |
| 30 | COL | -0.79 | -0.18 | -0.24 | -0.00 | -0.37 | 4.9 | 1419 |

## Current model fit

- Fitted on 7410 games from 2024 to 2026.
- Home field: +7.0% runs for the home team relative to the visitor.
- Park: each 10% of park run factor moves runs by +6.0%.
- Weather: +4.5% runs per 10°F above 70°F, +4.1% per 10 mph of wind blowing out (open-air parks).
- Matchups: a lineup's edge over the starter counts 0.93 times its face value and over the bullpen 0.72 times.
- Blend: 90% on the betting line wherever there is one (the value fitted on the archived 2015-2021 closing lines in the backtest, until enough logged games with lines exist to refit it).
- Simulator: games share a hot-or-cold factor with spread 1/√20, and 25% of walk-offs are home runs that count in full.
