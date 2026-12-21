# NHL score predictions

Updated Mon Dec 21, 2026 01:30 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Monday, December 21

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | WSH @ TOR | WSH 4, TOR 3 | WSH 57% | WSH -135 / TOR +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | WSH -1.5 36% | 6.3 / 6.5 (over 47%) | Logan Thompson (expected) / Anthony Stolarz (expected) | WSH -148 / TOR +124 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | STL @ FLA | STL 3, FLA 4 | FLA 62% | STL +165 / FLA -165 | 2.8 – 3.5 | 1–5 / 1–6 | 21% | FLA -1.5 40% | 6.3 / 6.5 (over 47%) | Joel Hofer (expected) / Jacob Markstrom (expected) | STL +170 / FLA -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CBJ @ PHI | CBJ 3, PHI 2 | CBJ 51% | CBJ -105 / PHI +105 | 3.2 – 3.1 | 1–6 / 1–5 | 22% | CBJ -1.5 31% | 6.2 / 5.5 (over 56%) | Cam Talbot (expected) / Joseph Woll (expected) | CBJ -115 / PHI -105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | UTA @ VAN | UTA 4, VAN 3 | UTA 70% | UTA -235 / VAN +235 | 3.9 – 2.6 | 1–6 / 1–5 | 19% | UTA -1.5 49% | 6.4 / 6.5 (over 49%) | Karel Vejmelka (expected) / Leevi Meriläinen (expected) | UTA -278 / VAN +225 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | CAR @ VGK | CAR 4, VGK 3 | CAR 61% | CAR -155 / VGK +155 | 3.6 – 2.9 | 1–6 / 1–5 | 22% | CAR -1.5 39% | 6.4 / 6.5 (over 49%) | Pyotr Kochetkov (expected) / Carter Hart (expected) | CAR -162 / VGK +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | STL @ TBL | STL 3, TBL 4 | TBL 69% | STL +220 / TBL -220 | 2.6 – 3.8 | 1–5 / 1–6 | 20% | TBL -1.5 47% | 6.5 | Jordan Binnington (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +115 / STL +1.5 -115) | no line yet | no line yet |
| 7:00 PM | BOS @ NYI | BOS 3, NYI 4 | NYI 52% | BOS +110 / NYI -110 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | NYI -1.5 31% | 6.3 | Jeremy Swayman (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI -1.5 +225 / BOS +1.5 -225) | no line yet | no line yet |
| 7:00 PM | NJD @ NYR | NJD 4, NYR 3 | NJD 56% | NJD -130 / NYR +130 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | NJD -1.5 35% | 6.2 | Connor Hellebuyck (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR +1.5 -185 / NJD -1.5 +185) | no line yet | no line yet |
| 7:00 PM | BUF @ PIT | BUF 4, PIT 3 | BUF 51% | BUF -105 / PIT +105 | 3.3 – 3.2 | 1–6 / 1–6 | 22% | BUF -1.5 32% | 6.6 | Ukko-Pekka Luukkonen (expected) / Sergei Murashov (expected) | – | no line yet (model fair PIT +1.5 -215 / BUF -1.5 +215) | no line yet | no line yet |
| 7:00 PM | MTL @ CBJ | MTL 4, CBJ 3 | MTL 59% | MTL -140 / CBJ +140 | 3.4 – 2.9 | 1–6 / 1–5 | 22% | MTL -1.5 37% | 6.3 | Jacob Fowler (expected) / Jet Greaves (expected) | – | no line yet (model fair CBJ +1.5 -170 / MTL -1.5 +170) | no line yet | no line yet |
| 7:00 PM | TOR @ DET | TOR 3, DET 4 | DET 56% | TOR +130 / DET -130 | 2.9 – 3.3 | 1–5 / 1–6 | 22% | DET -1.5 35% | 6.2 | Sergei Bobrovsky (expected) / Daniil Tarasov (expected) | – | no line yet (model fair DET -1.5 +190 / TOR +1.5 -190) | no line yet | no line yet |
| 8:00 PM | WPG @ NSH | WPG 3, NSH 4 | NSH 54% | WPG +115 / NSH -115 | 3.1 – 3.4 | 1–5 / 1–6 | 22% | NSH -1.5 33% | 6.5 | Stuart Skinner (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +200 / WPG +1.5 -200) | no line yet | no line yet |
| 8:00 PM | CGY @ DAL | CGY 3, DAL 4 | DAL 67% | CGY +200 / DAL -200 | 2.6 – 3.7 | 1–5 / 1–6 | 21% | DAL -1.5 45% | 6.3 | Dustin Wolf (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +125 / CGY +1.5 -125) | no line yet | no line yet |
| 8:00 PM | LAK @ MIN | LAK 2, MIN 3 | MIN 62% | LAK +165 / MIN -165 | 2.6 – 3.3 | 1–5 / 1–6 | 22% | MIN -1.5 40% | 5.9 | Anton Forsberg (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +150 / LAK +1.5 -150) | no line yet | no line yet |
| 9:30 PM | VGK @ ANA | VGK 4, ANA 3 | VGK 52% | VGK -110 / ANA +110 | 3.2 – 3.1 | 1–6 / 1–5 | 22% | VGK -1.5 32% | 6.3 | Adin Hill (expected) / Ville Husso (expected) | – | no line yet (model fair ANA +1.5 -215 / VGK -1.5 +215) | no line yet | no line yet |
| 9:40 PM | SJS @ SEA | SJS 3, SEA 4 | SEA 54% | SJS +120 / SEA -120 | 3.2 – 3.4 | 1–6 / 1–6 | 22% | SEA -1.5 34% | 6.6 | Alex Nedeljkovic (expected) / Philipp Grubauer (expected) | – | no line yet (model fair SEA -1.5 +195 / SJS +1.5 -195) | no line yet | no line yet |

\* price not posted; assumed -110.

## Saturday, December 26

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6:00 PM | TBL @ FLA | TBL 4, FLA 3 | TBL 52% | TBL -105 / FLA +105 | 3.2 – 3.1 | 1–6 / 1–5 | 22% | TBL -1.5 31% | 6.2 | Dennis Hildeby (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA +1.5 -225 / TBL -1.5 +225) | no line yet | no line yet |
| 7:00 PM | NYI @ BOS | NYI 3, BOS 4 | BOS 53% | NYI +110 / BOS -110 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | BOS -1.5 33% | 6.3 | Ilya Sorokin (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +205 / NYI +1.5 -205) | no line yet | no line yet |
| 7:00 PM | NJD @ BUF | NJD 4, BUF 3 | NJD 53% | NJD -115 / BUF +115 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | NJD -1.5 32% | 6.4 | Connor Hellebuyck (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF +1.5 -215 / NJD -1.5 +215) | no line yet | no line yet |
| 7:00 PM | TOR @ MTL | TOR 2, MTL 3 | MTL 58% | TOR +140 / MTL -140 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | MTL -1.5 37% | 6.2 | Anthony Stolarz (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +175 / TOR +1.5 -175) | no line yet | no line yet |
| 7:00 PM | PIT @ CAR | PIT 3, CAR 4 | CAR 75% | PIT +295 / CAR -295 | 2.5 – 4.2 | 1–5 / 2–7 | 18% | CAR -1.5 55% | 6.7 | Arturs Silovs (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -125 / PIT +1.5 +125) | no line yet | no line yet |
| 7:00 PM | DET @ NSH | DET 3, NSH 4 | NSH 57% | DET +130 / NSH -130 | 3.0 – 3.5 | 1–5 / 1–6 | 22% | NSH -1.5 36% | 6.5 | John Gibson (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +175 / DET +1.5 -175) | no line yet | no line yet |
| 7:00 PM | WPG @ MIN | WPG 2, MIN 3 | MIN 66% | WPG +195 / MIN -195 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | MIN -1.5 44% | 6.2 | Stuart Skinner (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +125 / WPG +1.5 -125) | no line yet | no line yet |
| 8:00 PM | CBJ @ WSH | CBJ 3, WSH 4 | WSH 62% | CBJ +160 / WSH -160 | 2.8 – 3.6 | 1–5 / 1–6 | 21% | WSH -1.5 40% | 6.4 | Jet Greaves (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +145 / CBJ +1.5 -145) | no line yet | no line yet |
| 10:00 PM | VAN @ CGY | VAN 3, CGY 4 | CGY 66% | VAN +195 / CGY -195 | 2.9 – 4.0 | 1–5 / 2–6 | 20% | CGY -1.5 45% | 6.8 | Leevi Meriläinen (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY -1.5 +120 / VAN +1.5 -120) | no line yet | no line yet |
| 10:00 PM | UTA @ LAK | UTA 3, LAK 2 | UTA 51% | UTA -100 / LAK +100 | 3.0 – 3.0 | 1–5 / 1–5 | 23% | UTA -1.5 30% | 6.0 | Karel Vejmelka (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK +1.5 -235 / UTA -1.5 +235) | no line yet | no line yet |
| 10:00 PM | VGK @ SJS | VGK 4, SJS 3 | VGK 63% | VGK -170 / SJS +170 | 3.5 – 2.7 | 1–6 / 1–5 | 21% | VGK -1.5 41% | 6.2 | Carter Hart (expected) / Alex Nedeljkovic (expected) | – | no line yet (model fair SJS +1.5 -145 / VGK -1.5 +145) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 575 | 0.6569 | 0.2324 | 62.3% | 1.38 | 1.86 | 89.5% |
| Model only (before blending) | 575 | 0.6604 | 0.2342 | 60.9% | – | – | – |
| Elo | 575 | 0.6710 | 0.2391 | 58.4% | – | – | – |
| Final prediction, games with a line | 441 | 0.6598 | 0.2337 | 61.5% | 1.38 | 1.89 | 89.5% |
| Model only, games with a line | 441 | 0.6643 | 0.2360 | 59.6% | – | – | – |
| Betting market (de-vigged moneyline) | 441 | 0.6576 | 0.2326 | 61.9% | – | 1.90 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 58 of 97 games (60%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Saturday, December 19

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| BOS @ NJD | 3–4 | 2–5 | 65% | yes | Michael DiPietro / Connor Hellebuyck |
| CGY @ FLA | 2–3 | 1–4 | 68% | yes | Dustin Wolf / Jacob Markstrom |
| UTA @ EDM | 3–4 | 2–3 (OT) | 51% | yes | Karel Vejmelka / Tristan Jarry |
| TBL @ TOR | 4–3 | 5–1 | 55% | yes | Dennis Hildeby / Anthony Stolarz |
| STL @ WSH | 3–4 | 5–2 | 39% | yes | Joel Hofer / Logan Thompson |
| LAK @ CBJ | 3–2 | 5–6 (SO) | 49% | no | Anton Forsberg / Jet Greaves |
| MTL @ MIN | 2–3 | 4–3 (OT) | 40% | yes | Jacob Fowler / Jesper Wallstedt |
| DAL @ WPG | 3–2 | 2–4 | 42% | yes | Jake Oettinger / Stuart Skinner |
| SJS @ VAN | 4–3 | 2–1 | 58% | yes | Yaroslav Askarov / Leevi Meriläinen |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.53 | +0.28 | 3.50 | 2.37 | 8.37 | 6.88 | 1620 |
| 2 | MIN | +0.39 | +0.10 | +0.29 | 2.83 | 2.31 | 8.34 | 7.77 | 1558 |
| 3 | COL | +0.37 | +0.23 | +0.13 | 2.95 | 2.54 | 7.85 | 7.83 | 1567 |
| 4 | TBL | +0.32 | +0.13 | +0.19 | 2.86 | 2.45 | 7.95 | 7.40 | 1530 |
| 5 | VGK | +0.31 | +0.04 | +0.27 | 2.62 | 2.32 | 9.00 | 7.61 | 1522 |
| 6 | UTA | +0.31 | +0.16 | +0.15 | 3.01 | 2.45 | 7.91 | 8.29 | 1505 |
| 7 | WSH | +0.27 | +0.19 | +0.08 | 2.97 | 2.56 | 7.64 | 7.66 | 1516 |
| 8 | NJD | +0.21 | +0.09 | +0.12 | 2.74 | 2.52 | 9.07 | 7.24 | 1567 |
| 9 | DAL | +0.18 | -0.03 | +0.21 | 2.60 | 2.43 | 9.36 | 7.04 | 1528 |
| 10 | OTT | +0.18 | +0.00 | +0.18 | 2.70 | 2.46 | 7.47 | 7.73 | 1531 |
| 11 | PIT | +0.13 | +0.09 | +0.04 | 2.85 | 2.60 | 7.73 | 7.97 | 1482 |
| 12 | EDM | +0.13 | +0.01 | +0.12 | 2.48 | 2.53 | 9.50 | 8.18 | 1556 |
| 13 | FLA | +0.13 | +0.03 | +0.09 | 2.63 | 2.58 | 9.22 | 7.40 | 1525 |
| 14 | LAK | +0.06 | -0.11 | +0.17 | 2.51 | 2.46 | 8.44 | 7.83 | 1470 |
| 15 | BUF | +0.03 | +0.10 | -0.07 | 2.78 | 2.76 | 7.85 | 8.22 | 1517 |
| 16 | MTL | +0.01 | +0.02 | -0.02 | 2.80 | 2.71 | 7.74 | 8.17 | 1518 |
| 17 | STL | -0.00 | +0.05 | -0.05 | 2.72 | 2.75 | 6.93 | 7.97 | 1510 |
| 18 | BOS | -0.05 | +0.02 | -0.07 | 2.67 | 2.77 | 7.36 | 8.07 | 1508 |
| 19 | TOR | -0.05 | -0.06 | +0.01 | 2.55 | 2.65 | 8.22 | 8.22 | 1445 |
| 20 | NYR | -0.08 | -0.03 | -0.05 | 2.63 | 2.74 | 8.41 | 8.11 | 1481 |
| 21 | NSH | -0.09 | +0.00 | -0.10 | 2.70 | 2.79 | 7.93 | 7.22 | 1506 |
| 22 | PHI | -0.13 | -0.13 | +0.00 | 2.54 | 2.67 | 7.66 | 7.28 | 1482 |
| 23 | DET | -0.17 | -0.12 | -0.05 | 2.58 | 2.71 | 8.73 | 8.12 | 1461 |
| 24 | CBJ | -0.19 | -0.03 | -0.16 | 2.68 | 2.85 | 7.26 | 8.02 | 1486 |
| 25 | NYI | -0.19 | -0.07 | -0.12 | 2.68 | 2.86 | 7.17 | 8.87 | 1485 |
| 26 | WPG | -0.24 | -0.10 | -0.14 | 2.49 | 2.87 | 7.95 | 8.80 | 1497 |
| 27 | ANA | -0.26 | +0.02 | -0.28 | 2.67 | 2.96 | 7.48 | 7.78 | 1480 |
| 28 | CGY | -0.35 | -0.08 | -0.27 | 2.70 | 3.00 | 6.61 | 7.79 | 1439 |
| 29 | SEA | -0.39 | -0.15 | -0.24 | 2.30 | 2.94 | 6.91 | 8.21 | 1465 |
| 30 | CHI | -0.47 | -0.27 | -0.20 | 2.25 | 2.87 | 6.92 | 8.02 | 1426 |
| 31 | SJS | -0.50 | -0.18 | -0.32 | 2.41 | 2.99 | 7.30 | 9.41 | 1451 |
| 32 | VAN | -0.75 | -0.31 | -0.44 | 2.15 | 3.13 | 7.37 | 8.55 | 1368 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 67% | +0.53 | +0.22 |
| WSH | Logan Thompson | 86% | +0.29 | +0.12 |
| STL | Joel Hofer | 76% | +0.26 | +0.11 |
| MTL | Jacob Fowler | 57% | +0.26 | +0.11 |
| OTT | Linus Ullmark | 70% | +0.23 | +0.10 |
| NJD | Connor Hellebuyck | 72% | +0.21 | +0.09 |
| TBL | Andrei Vasilevskiy | 65% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 76% | +0.16 | +0.07 |
| EDM | Devon Levi | 64% | +0.15 | +0.06 |
| BOS | Jeremy Swayman | 67% | +0.12 | +0.05 |
| CBJ | Jet Greaves | 53% | +0.09 | +0.04 |
| TOR | Anthony Stolarz | 63% | +0.08 | +0.03 |
| MIN | Jesper Wallstedt | 72% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 60% | +0.08 | +0.03 |
| COL | Scott Wedgewood | 40% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 63% | +0.05 | +0.02 |
| CHI | Spencer Knight | 67% | -0.07 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 50% | -0.07 | -0.03 |
| PHI | Joseph Woll | 72% | -0.09 | -0.04 |
| NYR | Joonas Korpisalo | 51% | -0.10 | -0.04 |
| DET | Daniil Tarasov | 44% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 70% | -0.11 | -0.05 |
| UTA | Karel Vejmelka | 69% | -0.12 | -0.05 |
| NSH | Juuse Saros | 80% | -0.15 | -0.06 |
| VGK | Carter Hart | 51% | -0.19 | -0.08 |
| CGY | Dustin Wolf | 52% | -0.20 | -0.08 |
| SJS | Yaroslav Askarov | 71% | -0.22 | -0.09 |
| ANA | Ville Husso | 44% | -0.25 | -0.11 |
| LAK | Darcy Kuemper | 63% | -0.26 | -0.11 |
| SEA | Joey Daccord | 44% | -0.29 | -0.12 |
| PIT | Arturs Silovs | 55% | -0.36 | -0.15 |
| VAN | Leevi Meriläinen | 66% | -0.48 | -0.20 |

## Current model fit

- Fitted on 6167 games from 2022-23 to 2026-27.
- Home ice: +2.3% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.4% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 73% on the betting line wherever there is one (fitted on 441 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
