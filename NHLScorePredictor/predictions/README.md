# NHL score predictions

Updated Sun Dec 13, 2026 11:31 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Monday, December 14

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | BUF @ OTT | BUF 2, OTT 3 | OTT 62% | BUF +165 / OTT -165 | 2.7 – 3.5 | 1–5 / 1–6 | 21% | OTT -1.5 40% | 6.1 / 5.5 (over 54%) | Colten Ellis (expected) / Linus Ullmark (expected) | BUF +145 / OTT -175 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | FLA @ PHI | FLA 3, PHI 2 | FLA 56% | FLA -125 / PHI +125 | 3.2 – 2.8 | 1–6 / 1–5 | 22% | FLA -1.5 34% | 6.0 / 5.5 (over 53%) | Jacob Markstrom (expected) / Joseph Woll (expected) | FLA -135 / PHI +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | EDM @ MTL | EDM 3, MTL 4 | MTL 51% | EDM +105 / MTL -105 | 3.1 – 3.2 | 1–6 / 1–6 | 22% | MTL -1.5 30% | 6.3 / 6.5 (over 46%) | Devon Levi (expected) / Jacob Fowler (expected) | EDM +102 / MTL -122 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | UTA @ COL | UTA 3, COL 4 | COL 57% | UTA +135 / COL -135 | 3.1 – 3.5 | 1–5 / 1–6 | 21% | COL -1.5 36% | 6.6 / 6.5 (over 51%) | Karel Vejmelka (expected) / Scott Wedgewood (expected) | UTA +124 / COL -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VAN @ SJS | VAN 3, SJS 4 | SJS 65% | VAN +190 / SJS -190 | 2.9 – 3.9 | 1–5 / 1–6 | 20% | SJS -1.5 45% | 6.9 / 6.5 (over 55%) | Leevi Meriläinen (expected) / Yaroslav Askarov (expected) | VAN +180 / SJS -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Tuesday, December 15

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ BOS | FLA 3, BOS 4 | BOS 56% | FLA +125 / BOS -125 | 2.9 – 3.3 | 1–5 / 1–6 | 22% | BOS -1.5 35% | 6.2 | Akira Schmid (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +185 / FLA +1.5 -185) | no line yet | no line yet |
| 7:00 PM | CGY @ BUF | CGY 3, BUF 4 | BUF 57% | CGY +135 / BUF -135 | 3.1 – 3.6 | 1–6 / 1–6 | 21% | BUF -1.5 37% | 6.7 | Dustin Wolf (expected) / Colten Ellis (expected) | – | no line yet (model fair BUF -1.5 +170 / CGY +1.5 -170) | no line yet | no line yet |
| 7:00 PM | NYR @ NJD | NYR 2, NJD 3 | NJD 65% | NYR +185 / NJD -185 | 2.6 – 3.6 | 1–5 / 1–6 | 22% | NJD -1.5 43% | 6.2 | Joonas Korpisalo (expected) / Connor Hellebuyck (expected) | – | no line yet (model fair NJD -1.5 +135 / NYR +1.5 -135) | no line yet | no line yet |
| 7:00 PM | TBL @ PIT | TBL 4, PIT 3 | TBL 57% | TBL -130 / PIT +130 | 3.3 – 2.9 | 1–6 / 1–5 | 21% | TBL -1.5 35% | 6.3 | Andrei Vasilevskiy (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT +1.5 -180 / TBL -1.5 +180) | no line yet | no line yet |
| 7:00 PM | CAR @ CBJ | CAR 4, CBJ 3 | CAR 70% | CAR -230 / CBJ +230 | 4.1 – 2.7 | 2–7 / 1–5 | 18% | CAR -1.5 50% | 6.8 | Pyotr Kochetkov (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 +100 / CAR -1.5 -100) | no line yet | no line yet |
| 7:30 PM | LAK @ DET | LAK 2, DET 3 | DET 51% | LAK +105 / DET -105 | 3.0 – 3.1 | 1–5 / 1–5 | 23% | DET -1.5 30% | 6.0 | Darcy Kuemper (expected) / John Gibson (expected) | – | no line yet (model fair DET -1.5 +230 / LAK +1.5 -230) | no line yet | no line yet |
| 8:00 PM | WPG @ STL | WPG 3, STL 4 | STL 57% | WPG +135 / STL -135 | 2.9 – 3.4 | 1–5 / 1–6 | 21% | STL -1.5 36% | 6.4 | Stuart Skinner (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +175 / WPG +1.5 -175) | no line yet | no line yet |
| 8:00 PM | SEA @ NSH | SEA 3, NSH 4 | NSH 63% | SEA +170 / NSH -170 | 2.9 – 3.7 | 1–5 / 1–6 | 21% | NSH -1.5 42% | 6.6 | Philipp Grubauer (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +140 / SEA +1.5 -140) | no line yet | no line yet |
| 8:00 PM | TOR @ MIN | TOR 2, MIN 3 | MIN 62% | TOR +165 / MIN -165 | 2.6 – 3.4 | 1–5 / 1–6 | 22% | MIN -1.5 41% | 6.0 | Anthony Stolarz (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +145 / TOR +1.5 -145) | no line yet | no line yet |
| 9:00 PM | NYI @ UTA | NYI 3, UTA 4 | UTA 54% | NYI +115 / UTA -115 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | UTA -1.5 33% | 6.4 | Ilya Sorokin (expected) / Sebastian Cossa (expected) | – | no line yet (model fair UTA -1.5 +205 / NYI +1.5 -205) | no line yet | no line yet |
| 9:30 PM | WSH @ DAL | WSH 2, DAL 3 | DAL 50% | WSH +100 / DAL -100 | 3.0 – 3.1 | 1–5 / 1–5 | 22% | DAL -1.5 30% | 6.1 | Logan Thompson (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +235 / WSH +1.5 -235) | no line yet | no line yet |

\* price not posted; assumed -110.

## Wednesday, December 16

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | NYR @ PHI | NYR 3, PHI 4 | PHI 56% | NYR +130 / PHI -130 | 2.9 – 3.3 | 1–5 / 1–6 | 21% | PHI -1.5 35% | 6.3 | Dylan Garand (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI -1.5 +185 / NYR +1.5 -185) | no line yet | no line yet |
| 9:00 PM | NYI @ COL | NYI 3, COL 4 | COL 71% | NYI +245 / COL -245 | 2.5 – 3.9 | 1–5 / 1–6 | 19% | COL -1.5 50% | 6.4 | Semyon Varlamov (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 +100 / NYI +1.5 -100) | no line yet | no line yet |
| 9:00 PM | VAN @ ANA | VAN 3, ANA 4 | ANA 67% | VAN +200 / ANA -200 | 3.0 – 4.1 | 1–5 / 2–7 | 19% | ANA -1.5 46% | 7.1 | Leevi Meriläinen (expected) / Lukas Dostal (expected) | – | no line yet (model fair ANA -1.5 +115 / VAN +1.5 -115) | no line yet | no line yet |
| 10:00 PM | SJS @ VGK | SJS 3, VGK 4 | VGK 70% | SJS +235 / VGK -235 | 2.6 – 3.9 | 1–5 / 1–6 | 19% | VGK -1.5 50% | 6.5 | Yaroslav Askarov (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 -100 / SJS +1.5 +100) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 526 | 0.6537 | 0.2308 | 63.5% | 1.39 | 1.89 | 89.3% |
| Model only (before blending) | 526 | 0.6574 | 0.2327 | 61.4% | – | – | – |
| Elo | 526 | 0.6695 | 0.2384 | 58.9% | – | – | – |
| Final prediction, games with a line | 392 | 0.6558 | 0.2318 | 63.0% | 1.39 | 1.94 | 89.2% |
| Model only, games with a line | 392 | 0.6607 | 0.2343 | 60.2% | – | – | – |
| Betting market (de-vigged moneyline) | 392 | 0.6538 | 0.2308 | 63.0% | – | 1.94 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 21.3%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 53 of 82 games (65%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Saturday, December 12

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| NJD @ BOS | 4–3 | 5–3 | 58% | yes | Connor Hellebuyck / Jeremy Swayman |
| MTL @ CBJ | 4–3 | 5–2 | 55% | yes | Jakub Dobes / Cam Talbot |
| PIT @ TBL | 2–3 | 2–1 (SO) | 42% | yes | Sergei Murashov / Andrei Vasilevskiy |
| WPG @ MIN | 3–4 | 1–3 | 65% | yes | Stuart Skinner / Jesper Wallstedt |
| ANA @ BUF | 3–4 | 2–3 (OT) | 57% | yes | Lukas Dostal / Ukko-Pekka Luukkonen |
| VGK @ TOR | 3–2 | 3–4 (OT) | 41% | yes | Carter Hart / Anthony Stolarz |
| EDM @ OTT | 2–3 | 1–0 (OT) | 44% | no | Devon Levi / Linus Ullmark |
| FLA @ DET | 3–2 | 5–4 (SO) | 64% | yes | Jacob Markstrom / John Gibson |
| UTA @ CHI | 4–3 | 7–1 | 66% | no | Karel Vejmelka / Spencer Knight |
| STL @ DAL | 2–3 | 4–8 | 63% | no | Joel Hofer / Jake Oettinger |
| WSH @ COL | 3–4 | 2–0 | 46% | no | Logan Thompson / Ilya Nabokov |
| VAN @ LAK | 3–4 | 3–2 | 30% | yes | Leevi Meriläinen / Anton Forsberg |
| NSH @ SEA | 4–3 | 3–2 (OT) | 60% | yes | Juuse Saros / Philipp Grubauer |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.79 | +0.54 | +0.25 | 3.54 | 2.42 | 8.59 | 6.96 | 1612 |
| 2 | TBL | +0.37 | +0.13 | +0.23 | 2.89 | 2.39 | 7.94 | 7.69 | 1522 |
| 3 | COL | +0.37 | +0.25 | +0.12 | 2.96 | 2.56 | 7.68 | 8.02 | 1571 |
| 4 | MIN | +0.34 | +0.08 | +0.26 | 2.79 | 2.36 | 8.46 | 7.89 | 1558 |
| 5 | WSH | +0.32 | +0.22 | +0.10 | 3.01 | 2.53 | 7.80 | 7.73 | 1525 |
| 6 | UTA | +0.32 | +0.19 | +0.13 | 3.05 | 2.47 | 8.04 | 8.56 | 1503 |
| 7 | VGK | +0.31 | +0.05 | +0.25 | 2.65 | 2.35 | 9.05 | 7.66 | 1530 |
| 8 | NJD | +0.30 | +0.12 | +0.18 | 2.77 | 2.42 | 9.23 | 7.34 | 1565 |
| 9 | OTT | +0.25 | +0.03 | +0.22 | 2.75 | 2.41 | 7.61 | 7.87 | 1544 |
| 10 | PIT | +0.18 | +0.10 | +0.08 | 2.91 | 2.54 | 7.98 | 7.81 | 1476 |
| 11 | DAL | +0.17 | -0.03 | +0.20 | 2.56 | 2.45 | 9.39 | 7.07 | 1543 |
| 12 | EDM | +0.11 | +0.01 | +0.10 | 2.45 | 2.54 | 9.66 | 8.04 | 1554 |
| 13 | FLA | +0.11 | +0.01 | +0.11 | 2.58 | 2.57 | 9.29 | 7.59 | 1527 |
| 14 | MTL | +0.04 | +0.03 | +0.01 | 2.85 | 2.68 | 7.55 | 8.31 | 1511 |
| 15 | BUF | +0.03 | +0.09 | -0.05 | 2.74 | 2.72 | 8.05 | 8.42 | 1510 |
| 16 | LAK | +0.01 | -0.15 | +0.16 | 2.40 | 2.48 | 8.42 | 8.14 | 1474 |
| 17 | STL | +0.00 | +0.06 | -0.06 | 2.74 | 2.76 | 7.13 | 8.14 | 1509 |
| 18 | BOS | -0.03 | +0.02 | -0.05 | 2.66 | 2.76 | 7.39 | 8.12 | 1518 |
| 19 | NYR | -0.07 | -0.01 | -0.06 | 2.66 | 2.76 | 8.64 | 8.28 | 1485 |
| 20 | TOR | -0.07 | -0.08 | +0.00 | 2.46 | 2.65 | 8.44 | 8.35 | 1457 |
| 21 | NSH | -0.10 | +0.01 | -0.12 | 2.73 | 2.83 | 7.89 | 7.43 | 1509 |
| 22 | PHI | -0.14 | -0.14 | -0.00 | 2.55 | 2.67 | 7.91 | 7.36 | 1470 |
| 23 | DET | -0.17 | -0.13 | -0.04 | 2.60 | 2.70 | 8.91 | 8.34 | 1453 |
| 24 | CBJ | -0.17 | -0.05 | -0.12 | 2.65 | 2.81 | 7.52 | 8.21 | 1489 |
| 25 | NYI | -0.19 | -0.08 | -0.11 | 2.66 | 2.84 | 7.21 | 8.62 | 1481 |
| 26 | WPG | -0.27 | -0.10 | -0.18 | 2.49 | 2.91 | 8.09 | 8.81 | 1490 |
| 27 | ANA | -0.28 | +0.02 | -0.30 | 2.67 | 2.97 | 7.56 | 7.91 | 1476 |
| 28 | CGY | -0.32 | -0.08 | -0.24 | 2.68 | 2.96 | 6.77 | 7.86 | 1446 |
| 29 | SEA | -0.42 | -0.20 | -0.22 | 2.24 | 2.92 | 7.01 | 8.23 | 1460 |
| 30 | SJS | -0.54 | -0.17 | -0.37 | 2.45 | 3.03 | 7.40 | 9.49 | 1441 |
| 31 | CHI | -0.55 | -0.31 | -0.25 | 2.20 | 2.91 | 7.01 | 8.08 | 1417 |
| 32 | VAN | -0.75 | -0.29 | -0.46 | 2.17 | 3.14 | 7.37 | 8.69 | 1376 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 67% | +0.47 | +0.20 |
| WSH | Logan Thompson | 82% | +0.29 | +0.12 |
| OTT | Linus Ullmark | 69% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 45% | +0.25 | +0.10 |
| STL | Joel Hofer | 53% | +0.23 | +0.10 |
| MTL | Jacob Fowler | 63% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 62% | +0.21 | +0.09 |
| DAL | Jake Oettinger | 79% | +0.20 | +0.08 |
| BOS | Jeremy Swayman | 52% | +0.19 | +0.08 |
| NJD | Connor Hellebuyck | 74% | +0.18 | +0.07 |
| CBJ | Jet Greaves | 68% | +0.17 | +0.07 |
| MIN | Jesper Wallstedt | 73% | +0.15 | +0.06 |
| EDM | Devon Levi | 64% | +0.12 | +0.05 |
| CGY | Devin Cooley | 51% | +0.09 | +0.04 |
| CAR | Pyotr Kochetkov | 54% | +0.05 | +0.02 |
| WPG | Stuart Skinner | 54% | +0.02 | +0.01 |
| NYR | Joonas Korpisalo | 51% | -0.06 | -0.03 |
| CHI | Spencer Knight | 73% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 55% | -0.08 | -0.04 |
| NSH | Juuse Saros | 76% | -0.08 | -0.04 |
| DET | Daniil Tarasov | 58% | -0.10 | -0.04 |
| PHI | Joseph Woll | 64% | -0.11 | -0.05 |
| FLA | Jacob Markstrom | 70% | -0.14 | -0.06 |
| UTA | Karel Vejmelka | 66% | -0.15 | -0.06 |
| VGK | Carter Hart | 51% | -0.18 | -0.07 |
| TOR | Sergei Bobrovsky | 67% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 62% | -0.23 | -0.10 |
| SEA | Joey Daccord | 47% | -0.25 | -0.11 |
| SJS | Yaroslav Askarov | 63% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 52% | -0.38 | -0.16 |
| ANA | Lukas Dostal | 56% | -0.42 | -0.18 |
| VAN | Leevi Meriläinen | 65% | -0.52 | -0.22 |

## Current model fit

- Fitted on 6118 games from 2022-23 to 2026-27.
- Home ice: +2.5% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.2% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 71% on the betting line wherever there is one (fitted on 392 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
