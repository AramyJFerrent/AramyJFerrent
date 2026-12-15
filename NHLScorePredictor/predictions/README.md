# NHL score predictions

Updated Tue Dec 15, 2026 12:02 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 15

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ BOS | FLA 2, BOS 3 | BOS 51% | FLA +100 / BOS -100 | 3.1 – 3.1 | 1–5 / 1–5 | 22% | BOS -1.5 30% | 6.2 / 6.5 (over 45%) | Jacob Markstrom (confirmed) / Jeremy Swayman (confirmed) | FLA -120 / BOS +100 | no edge | no edge | no edge |
| 7:00 PM | CGY @ BUF | CGY 3, BUF 4 | BUF 59% | CGY +145 / BUF -145 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | BUF -1.5 37% | 6.4 / 6.5 (over 48%) | Dustin Wolf (expected) / Ukko-Pekka Luukkonen (expected) | CGY +136 / BUF -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NYR @ NJD | NYR 3, NJD 4 | NJD 66% | NYR +195 / NJD -195 | 2.6 – 3.7 | 1–5 / 1–6 | 20% | NJD -1.5 45% | 6.3 / 6.5 (over 46%) | Joonas Korpisalo (expected) / Connor Hellebuyck (expected) | NYR +195 / NJD -238 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TBL @ PIT | TBL 3, PIT 2 | TBL 55% | TBL -125 / PIT +125 | 3.2 – 2.9 | 1–6 / 1–5 | 23% | TBL -1.5 34% | 6.1 / 5.5 (over 55%) | Andrei Vasilevskiy (expected) / Arturs Silovs (confirmed) | TBL -130 / PIT +110 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CAR @ CBJ | CAR 4, CBJ 3 | CAR 67% | CAR -205 / CBJ +205 | 3.7 – 2.6 | 1–6 / 1–5 | 20% | CAR -1.5 46% | 6.3 / 6.5 (over 47%) | Pyotr Kochetkov (expected) / Jet Greaves (confirmed) | CAR -265 / CBJ +215 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | LAK @ DET | LAK 2, DET 3 | DET 51% | LAK +105 / DET -105 | 3.0 – 3.1 | 1–5 / 1–5 | 22% | DET -1.5 30% | 6.1 / 5.5 (over 54%) | Darcy Kuemper (expected) / Michal Postava (confirmed) | LAK -108 / DET -112 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | WPG @ STL | WPG 3, STL 4 | STL 55% | WPG +120 / STL -120 | 3.0 – 3.4 | 1–5 / 1–6 | 22% | STL -1.5 34% | 6.4 / 6.5 (over 48%) | Stuart Skinner (expected) / Joel Hofer (expected) | WPG +110 / STL -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | SEA @ NSH | SEA 3, NSH 4 | NSH 65% | SEA +190 / NSH -190 | 2.7 – 3.7 | 1–5 / 1–6 | 20% | NSH -1.5 44% | 6.4 / 6.5 (over 48%) | Philipp Grubauer (expected) / Juuse Saros (expected) | SEA +180 / NSH -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | TOR @ MIN | TOR 2, MIN 3 | MIN 62% | TOR +165 / MIN -165 | 2.6 – 3.4 | 1–5 / 1–6 | 21% | MIN -1.5 42% | 6.1 / 5.5 (over 54%) | Anthony Stolarz (expected) / Jesper Wallstedt (confirmed) | TOR +160 / MIN -192 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NYI @ UTA | NYI 3, UTA 4 | UTA 53% | NYI +110 / UTA -110 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | UTA -1.5 32% | 6.3 / 6.5 (over 46%) | Ilya Sorokin (expected) / Sebastian Cossa (expected) | NYI +100 / UTA -120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | WSH @ DAL | WSH 3, DAL 4 | DAL 51% | WSH +105 / DAL -105 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | DAL -1.5 31% | 6.3 / 6.5 (over 46%) | Logan Thompson (expected) / Jake Oettinger (expected) | WSH +100 / DAL -120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Wednesday, December 16

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | NYR @ PHI | NYR 2, PHI 3 | PHI 56% | NYR +130 / PHI -130 | 2.9 – 3.3 | 1–5 / 1–6 | 22% | PHI -1.5 35% | 6.2 / 5.5 (over 55%) | Dylan Garand (expected) / Joseph Woll (expected) | NYR +124 / PHI -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NYI @ COL | NYI 3, COL 4 | COL 68% | NYI +215 / COL -215 | 2.6 – 3.9 | 1–5 / 1–6 | 20% | COL -1.5 48% | 6.5 / 6.5 (over 49%) | Semyon Varlamov (expected) / Scott Wedgewood (expected) | NYI +195 / COL -238 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | VAN @ ANA | VAN 3, ANA 4 | ANA 68% | VAN +210 / ANA -210 | 2.9 – 4.2 | 1–5 / 2–7 | 19% | ANA -1.5 48% | 7.1 / 6.5 (over 59%) | Leevi Meriläinen (expected) / Lukas Dostal (expected) | VAN +215 / ANA -265 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | SJS @ VGK | SJS 3, VGK 4 | VGK 70% | SJS +230 / VGK -230 | 2.7 – 3.9 | 1–5 / 1–6 | 19% | VGK -1.5 48% | 6.6 / 6.5 (over 51%) | Yaroslav Askarov (expected) / Carter Hart (expected) | SJS +200 / VGK -245 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Thursday, December 17

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | STL @ BOS | STL 3, BOS 4 | BOS 53% | STL +115 / BOS -115 | 3.1 – 3.3 | 1–6 / 1–6 | 21% | BOS -1.5 33% | 6.4 | Joel Hofer (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +205 / STL +1.5 -205) | no line yet | no line yet |
| 7:00 PM | CGY @ TBL | CGY 3, TBL 4 | TBL 71% | CGY +245 / TBL -245 | 2.6 – 4.0 | 1–5 / 2–6 | 18% | TBL -1.5 50% | 6.5 | Dustin Wolf (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 -100 / CGY +1.5 +100) | no line yet | no line yet |
| 7:00 PM | LAK @ PIT | LAK 2, PIT 3 | PIT 58% | LAK +135 / PIT -135 | 2.8 – 3.3 | 1–5 / 1–6 | 23% | PIT -1.5 36% | 6.1 | Darcy Kuemper (expected) / Sergei Murashov (expected) | – | no line yet (model fair PIT -1.5 +180 / LAK +1.5 -180) | no line yet | no line yet |
| 7:00 PM | DET @ WSH | DET 3, WSH 4 | WSH 67% | DET +205 / WSH -205 | 2.7 – 3.8 | 1–5 / 1–6 | 20% | WSH -1.5 46% | 6.4 | John Gibson (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +120 / DET +1.5 -120) | no line yet | no line yet |
| 7:00 PM | SEA @ CBJ | SEA 3, CBJ 4 | CBJ 59% | SEA +140 / CBJ -140 | 2.9 – 3.5 | 1–5 / 1–6 | 20% | CBJ -1.5 38% | 6.4 | Philipp Grubauer (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ -1.5 +165 / SEA +1.5 -165) | no line yet | no line yet |
| 7:30 PM | TOR @ NJD | TOR 2, NJD 3 | NJD 62% | TOR +165 / NJD -165 | 2.6 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 40% | 6.1 | Anthony Stolarz (expected) / Connor Hellebuyck (expected) | – | no line yet (model fair NJD -1.5 +150 / TOR +1.5 -150) | no line yet | no line yet |
| 8:00 PM | DAL @ EDM | DAL 2, EDM 3 | EDM 52% | DAL +110 / EDM -110 | 2.9 – 3.0 | 1–5 / 1–5 | 23% | EDM -1.5 30% | 5.9 | Jake Oettinger (expected) / Devon Levi (expected) | – | no line yet (model fair EDM -1.5 +235 / DAL +1.5 -235) | no line yet | no line yet |
| 9:00 PM | CAR @ UTA | CAR 4, UTA 3 | CAR 59% | CAR -145 / UTA +145 | 3.6 – 3.0 | 1–6 / 1–5 | 21% | CAR -1.5 38% | 6.6 | Pyotr Kochetkov (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA +1.5 -160 / CAR -1.5 +160) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 535 | 0.6539 | 0.2309 | 63.2% | 1.39 | 1.88 | 89.3% |
| Model only (before blending) | 535 | 0.6576 | 0.2328 | 61.1% | – | – | – |
| Elo | 535 | 0.6701 | 0.2387 | 58.5% | – | – | – |
| Final prediction, games with a line | 401 | 0.6560 | 0.2319 | 62.6% | 1.39 | 1.93 | 89.3% |
| Model only, games with a line | 401 | 0.6609 | 0.2344 | 59.9% | – | – | – |
| Betting market (de-vigged moneyline) | 401 | 0.6540 | 0.2309 | 62.8% | – | 1.93 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 21.5%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 55 of 86 games (64%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, December 14

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| BUF @ OTT | 2–3 | 4–3 (OT) | 38% | yes | Colten Ellis / Linus Ullmark |
| FLA @ PHI | 3–2 | 3–4 (SO) | 45% | yes | Jacob Markstrom / Joseph Woll |
| EDM @ MTL | 3–2 | 1–4 | 49% | yes | Devon Levi / Jacob Fowler |
| UTA @ COL | 3–4 | 3–2 (OT) | 42% | yes | Karel Vejmelka / Scott Wedgewood |
| VAN @ SJS | 3–4 | 2–5 | 64% | yes | Leevi Meriläinen / Yaroslav Askarov |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.80 | +0.55 | +0.26 | 3.53 | 2.40 | 8.48 | 6.91 | 1616 |
| 2 | TBL | +0.38 | +0.16 | +0.22 | 2.91 | 2.40 | 7.85 | 7.59 | 1530 |
| 3 | COL | +0.37 | +0.23 | +0.15 | 2.93 | 2.53 | 7.58 | 7.93 | 1567 |
| 4 | MIN | +0.34 | +0.08 | +0.25 | 2.78 | 2.37 | 8.43 | 7.86 | 1558 |
| 5 | UTA | +0.33 | +0.18 | +0.15 | 3.01 | 2.44 | 7.95 | 8.45 | 1507 |
| 6 | WSH | +0.33 | +0.23 | +0.10 | 3.01 | 2.53 | 7.77 | 7.71 | 1525 |
| 7 | VGK | +0.31 | +0.06 | +0.25 | 2.64 | 2.36 | 9.02 | 7.62 | 1530 |
| 8 | NJD | +0.29 | +0.12 | +0.18 | 2.77 | 2.43 | 9.19 | 7.32 | 1565 |
| 9 | OTT | +0.25 | +0.03 | +0.22 | 2.74 | 2.41 | 7.49 | 7.82 | 1540 |
| 10 | PIT | +0.18 | +0.10 | +0.08 | 2.91 | 2.54 | 7.96 | 7.77 | 1476 |
| 11 | DAL | +0.17 | -0.03 | +0.20 | 2.56 | 2.45 | 9.36 | 7.05 | 1543 |
| 12 | EDM | +0.13 | +0.00 | +0.13 | 2.46 | 2.51 | 9.54 | 8.28 | 1548 |
| 13 | FLA | +0.13 | +0.02 | +0.10 | 2.62 | 2.56 | 9.20 | 7.45 | 1524 |
| 14 | BUF | +0.04 | +0.09 | -0.05 | 2.73 | 2.71 | 7.98 | 8.27 | 1513 |
| 15 | MTL | +0.02 | +0.02 | -0.00 | 2.81 | 2.69 | 7.80 | 8.21 | 1517 |
| 16 | LAK | +0.01 | -0.15 | +0.15 | 2.40 | 2.49 | 8.38 | 8.10 | 1474 |
| 17 | STL | -0.02 | +0.06 | -0.08 | 2.75 | 2.77 | 7.04 | 8.04 | 1501 |
| 18 | BOS | -0.04 | +0.01 | -0.05 | 2.65 | 2.75 | 7.35 | 8.01 | 1514 |
| 19 | NYR | -0.06 | -0.01 | -0.05 | 2.67 | 2.74 | 8.54 | 8.26 | 1488 |
| 20 | TOR | -0.07 | -0.07 | +0.00 | 2.47 | 2.65 | 8.36 | 8.33 | 1454 |
| 21 | NSH | -0.11 | +0.01 | -0.12 | 2.73 | 2.83 | 7.86 | 7.41 | 1509 |
| 22 | DET | -0.16 | -0.12 | -0.04 | 2.60 | 2.69 | 8.88 | 8.30 | 1453 |
| 23 | PHI | -0.17 | -0.14 | -0.03 | 2.55 | 2.70 | 7.76 | 7.27 | 1473 |
| 24 | NYI | -0.19 | -0.08 | -0.11 | 2.66 | 2.84 | 7.18 | 8.60 | 1481 |
| 25 | CBJ | -0.19 | -0.07 | -0.12 | 2.63 | 2.82 | 7.50 | 8.12 | 1486 |
| 26 | WPG | -0.28 | -0.10 | -0.18 | 2.49 | 2.91 | 8.06 | 8.77 | 1490 |
| 27 | ANA | -0.29 | +0.02 | -0.31 | 2.67 | 2.98 | 7.53 | 7.83 | 1479 |
| 28 | CGY | -0.32 | -0.08 | -0.24 | 2.68 | 2.95 | 6.75 | 7.83 | 1446 |
| 29 | SEA | -0.42 | -0.20 | -0.22 | 2.24 | 2.92 | 6.97 | 8.20 | 1460 |
| 30 | CHI | -0.55 | -0.31 | -0.24 | 2.20 | 2.91 | 7.00 | 8.05 | 1417 |
| 31 | SJS | -0.56 | -0.18 | -0.38 | 2.41 | 3.04 | 7.40 | 9.57 | 1445 |
| 32 | VAN | -0.72 | -0.29 | -0.43 | 2.19 | 3.10 | 7.47 | 8.68 | 1373 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 67% | +0.47 | +0.20 |
| WSH | Logan Thompson | 82% | +0.29 | +0.12 |
| OTT | Linus Ullmark | 63% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 41% | +0.25 | +0.10 |
| STL | Joel Hofer | 69% | +0.23 | +0.10 |
| MTL | Jacob Fowler | 59% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 74% | +0.21 | +0.09 |
| DAL | Jake Oettinger | 79% | +0.20 | +0.08 |
| BOS | Jeremy Swayman | 68% | +0.19 | +0.08 |
| NJD | Connor Hellebuyck | 74% | +0.18 | +0.07 |
| MIN | Jesper Wallstedt | 73% | +0.15 | +0.07 |
| EDM | Devon Levi | 67% | +0.12 | +0.05 |
| CGY | Devin Cooley | 51% | +0.09 | +0.04 |
| TOR | Anthony Stolarz | 52% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 58% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 54% | +0.02 | +0.01 |
| NYR | Dylan Garand | 54% | -0.00 | -0.00 |
| CHI | Spencer Knight | 73% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 66% | -0.08 | -0.03 |
| NSH | Juuse Saros | 76% | -0.08 | -0.03 |
| DET | Daniil Tarasov | 58% | -0.10 | -0.04 |
| PHI | Joseph Woll | 67% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 83% | -0.14 | -0.06 |
| CBJ | Cam Talbot | 51% | -0.14 | -0.06 |
| VGK | Carter Hart | 51% | -0.18 | -0.07 |
| SJS | Yaroslav Askarov | 66% | -0.21 | -0.09 |
| LAK | Darcy Kuemper | 62% | -0.23 | -0.09 |
| SEA | Joey Daccord | 47% | -0.25 | -0.10 |
| PIT | Arturs Silovs | 52% | -0.38 | -0.16 |
| UTA | Sebastian Cossa | 55% | -0.40 | -0.17 |
| ANA | Lukas Dostal | 42% | -0.42 | -0.17 |
| VAN | Leevi Meriläinen | 60% | -0.52 | -0.22 |

## Current model fit

- Fitted on 6127 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 72% on the betting line wherever there is one (fitted on 401 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
