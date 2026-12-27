# NHL score predictions

Updated Sun Dec 27, 2026 01:33 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Sunday, December 27

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | PHI @ CHI | PHI 3, CHI 2 | PHI 56% | PHI -125 / CHI +125 | 3.2 – 2.8 | 1–6 / 1–5 | 23% | PHI -1.5 34% | 6.1 / 5.5 (over 54%) | Joseph Woll (confirmed) / Spencer Knight (expected) | PHI -142 / CHI +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 5:00 PM | NYR @ STL | NYR 3, STL 4 | STL 57% | NYR +135 / STL -135 | 3.0 – 3.4 | 1–5 / 1–6 | 22% | STL -1.5 36% | 6.4 / 6.5 (over 49%) | Joonas Korpisalo (expected) / Joel Hofer (expected) | NYR +114 / STL -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 6:00 PM | EDM @ CBJ | EDM 4, CBJ 3 | EDM 64% | EDM -180 / CBJ +180 | 3.6 – 2.7 | 1–6 / 1–5 | 21% | EDM -1.5 42% | 6.3 / 6.5 (over 46%) | Devon Levi (confirmed) / Cam Talbot (expected) | EDM -180 / CBJ +150 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DAL @ MTL | DAL 3, MTL 2 | DAL 51% | DAL -105 / MTL +105 | 3.0 – 2.9 | 1–5 / 1–5 | 23% | DAL -1.5 30% | 5.8 / 5.5 (over 50%) | Jake Oettinger (confirmed) / Jacob Fowler (expected) | DAL -118 / MTL -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 62% | BOS +165 / NJD -165 | 2.9 – 3.7 | 1–5 / 1–6 | 21% | NJD -1.5 41% | 6.6 / 6.5 (over 52%) | Michael DiPietro (expected) / Jake Allen (expected) | BOS +164 / NJD -198 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | OTT @ NYI | OTT 3, NYI 2 | OTT 63% | OTT -175 / NYI +175 | 3.4 – 2.6 | 1–6 / 1–5 | 22% | OTT -1.5 41% | 6.0 / 5.5 (over 52%) | Linus Ullmark (confirmed) / Semyon Varlamov (expected) | OTT -198 / NYI +164 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | COL @ ANA | COL 4, ANA 3 | COL 62% | COL -165 / ANA +165 | 3.8 – 2.9 | 1–6 / 1–5 | 20% | COL -1.5 42% | 6.7 / 6.5 (over 53%) | Scott Wedgewood (expected) / Ville Husso (expected) | COL -175 / ANA +145 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Monday, December 28

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | VGK @ MIN | VGK 3, MIN 4 | MIN 57% | VGK +130 / MIN -130 | 2.9 – 3.3 | 1–5 / 1–6 | 21% | MIN -1.5 35% | 6.2 / 6.5 (over 46%) | Carter Hart (expected) / Jesper Wallstedt (expected) | VGK +120 / MIN -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DET @ BUF | DET 3, BUF 4 | BUF 58% | DET +135 / BUF -135 | 3.0 – 3.5 | 1–5 / 1–6 | 21% | BUF -1.5 37% | 6.4 / 6.5 (over 48%) | Michal Postava (expected) / Ukko-Pekka Luukkonen (expected) | DET +124 / BUF -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NSH @ FLA | NSH 3, FLA 4 | FLA 61% | NSH +155 / FLA -155 | 2.8 – 3.5 | 1–5 / 1–6 | 21% | FLA -1.5 39% | 6.4 / 6.5 (over 48%) | Juuse Saros (expected) / Jacob Markstrom (expected) | NSH +145 / FLA -175 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | EDM @ WSH | EDM 3, WSH 4 | WSH 59% | EDM +145 / WSH -145 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | WSH -1.5 37% | 6.3 / 6.5 (over 46%) | Tristan Jarry (expected) / Logan Thompson (expected) | EDM +130 / WSH -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TBL @ CAR | TBL 3, CAR 4 | CAR 62% | TBL +165 / CAR -165 | 2.7 – 3.5 | 1–5 / 1–6 | 21% | CAR -1.5 40% | 6.2 / 6.5 (over 45%) | Andrei Vasilevskiy (expected) / Pyotr Kochetkov (expected) | TBL +154 / CAR -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | SJS @ WPG | SJS 3, WPG 4 | WPG 56% | SJS +125 / WPG -125 | 3.1 – 3.5 | 1–5 / 1–6 | 21% | WPG -1.5 35% | 6.6 / 6.5 (over 51%) | Alex Nedeljkovic (expected) / Stuart Skinner (expected) | SJS +120 / WPG -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | LAK @ VAN | LAK 4, VAN 3 | LAK 64% | LAK -180 / VAN +180 | 3.7 – 2.8 | 1–6 / 1–5 | 20% | LAK -1.5 44% | 6.5 / 6.5 (over 50%) | Anton Forsberg (expected) / Leevi Meriläinen (expected) | LAK -230 / VAN +190 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Tuesday, December 29

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CBJ @ MTL | CBJ 3, MTL 4 | MTL 60% | CBJ +145 / MTL -145 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | MTL -1.5 39% | 6.3 | Jet Greaves (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +160 / CBJ +1.5 -160) | no line yet | no line yet |
| 7:00 PM | DAL @ OTT | DAL 2, OTT 3 | OTT 53% | DAL +110 / OTT -110 | 2.8 – 3.0 | 1–5 / 1–5 | 23% | OTT -1.5 31% | 5.8 | Jake Oettinger (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +225 / DAL +1.5 -225) | no line yet | no line yet |
| 7:00 PM | NSH @ TBL | NSH 3, TBL 4 | TBL 60% | NSH +145 / TBL -145 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | TBL -1.5 38% | 6.3 | Justus Annunen (expected) / Dennis Hildeby (expected) | – | no line yet (model fair TBL -1.5 +165 / NSH +1.5 -165) | no line yet | no line yet |
| 7:00 PM | DET @ NYR | DET 2, NYR 3 | NYR 58% | DET +135 / NYR -135 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | NYR -1.5 37% | 6.2 | Daniil Tarasov (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR -1.5 +170 / DET +1.5 -170) | no line yet | no line yet |
| 7:00 PM | CAR @ PIT | CAR 4, PIT 3 | CAR 63% | CAR -175 / PIT +175 | 3.8 – 2.9 | 1–6 / 1–5 | 20% | CAR -1.5 43% | 6.6 | Brandon Bussi (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT +1.5 -130 / CAR -1.5 +130) | no line yet | no line yet |
| 8:00 PM | VGK @ CHI | VGK 3, CHI 2 | VGK 60% | VGK -150 / CHI +150 | 3.3 – 2.7 | 1–6 / 1–5 | 22% | VGK -1.5 38% | 6.0 | Adin Hill (expected) / Spencer Knight (expected) | – | no line yet (model fair CHI +1.5 -165 / VGK -1.5 +165) | no line yet | no line yet |
| 8:00 PM | SJS @ CGY | SJS 3, CGY 4 | CGY 59% | SJS +140 / CGY -140 | 3.0 – 3.6 | 1–5 / 1–6 | 21% | CGY -1.5 38% | 6.6 | Eric Comrie (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY -1.5 +165 / SJS +1.5 -165) | no line yet | no line yet |
| 9:00 PM | STL @ COL | STL 3, COL 4 | COL 60% | STL +150 / COL -150 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | COL -1.5 39% | 6.4 | Joel Hofer (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 +160 / STL +1.5 -160) | no line yet | no line yet |
| 9:00 PM | NJD @ UTA | NJD 4, UTA 3 | NJD 51% | NJD -105 / UTA +105 | 3.2 – 3.1 | 1–6 / 1–6 | 22% | NJD -1.5 30% | 6.3 | Connor Hellebuyck (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA +1.5 -235 / NJD -1.5 +235) | no line yet | no line yet |
| 9:40 PM | PHI @ SEA | PHI 3, SEA 2 | PHI 52% | PHI -105 / SEA +105 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | PHI -1.5 31% | 6.2 | Dan Vladar (expected) / Philipp Grubauer (expected) | – | no line yet (model fair SEA +1.5 -220 / PHI -1.5 +220) | no line yet | no line yet |
| 10:00 PM | TOR @ ANA | TOR 3, ANA 4 | ANA 51% | TOR +100 / ANA -100 | 3.3 – 3.3 | 1–6 / 1–6 | 22% | ANA -1.5 30% | 6.6 | Anthony Stolarz (expected) / Ville Husso (expected) | – | no line yet (model fair ANA -1.5 +230 / TOR +1.5 -230) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 611 | 0.6605 | 0.2341 | 61.5% | 1.38 | 1.86 | 89.6% |
| Model only (before blending) | 611 | 0.6638 | 0.2358 | 60.1% | – | – | – |
| Elo | 611 | 0.6718 | 0.2396 | 58.3% | – | – | – |
| Final prediction, games with a line | 476 | 0.6646 | 0.2360 | 60.5% | 1.38 | 1.89 | 89.6% |
| Model only, games with a line | 476 | 0.6689 | 0.2382 | 58.6% | – | – | – |
| Betting market (de-vigged moneyline) | 476 | 0.6623 | 0.2350 | 61.1% | – | 1.90 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.7%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 64 of 104 games (62%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Saturday, December 26

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| TBL @ FLA | 3–2 | 1–4 | 49% | yes | Andrei Vasilevskiy / Jacob Markstrom |
| NYI @ BOS | 3–4 | 2–5 | 55% | yes | Semyon Varlamov / Michael DiPietro |
| NJD @ BUF | 4–3 | 1–5 | 44% | yes | Connor Hellebuyck / Colten Ellis |
| TOR @ MTL | 3–4 | 2–3 (OT) | 58% | yes | Anthony Stolarz / Jakub Dobes |
| PIT @ CAR | 3–4 | 2–8 | 75% | no | Arturs Silovs / Pyotr Kochetkov |
| DET @ NSH | 3–4 | 1–3 | 54% | yes | Michal Postava / Juuse Saros |
| WPG @ MIN | 2–3 | 3–2 | 35% | yes | Stuart Skinner / Jesper Wallstedt |
| CBJ @ WSH | 3–4 | 4–6 | 64% | yes | Jet Greaves / Logan Thompson |
| VAN @ CGY | 3–4 | 1–2 | 61% | yes | Leevi Meriläinen / Dustin Wolf |
| UTA @ LAK | 3–2 | 0–4 | 47% | no | Karel Vejmelka / Anton Forsberg |
| VGK @ SJS | 4–3 | 3–4 (SO) | 39% | yes | Adin Hill / Alex Nedeljkovic |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.80 | +0.52 | +0.28 | 3.47 | 2.37 | 8.34 | 6.81 | 1617 |
| 2 | MIN | +0.37 | +0.10 | +0.27 | 2.84 | 2.32 | 8.27 | 7.78 | 1543 |
| 3 | COL | +0.36 | +0.23 | +0.13 | 2.96 | 2.54 | 7.76 | 7.84 | 1569 |
| 4 | VGK | +0.29 | +0.03 | +0.26 | 2.61 | 2.34 | 8.95 | 7.52 | 1521 |
| 5 | WSH | +0.28 | +0.22 | +0.06 | 3.03 | 2.59 | 7.61 | 7.62 | 1524 |
| 6 | UTA | +0.28 | +0.14 | +0.14 | 3.00 | 2.46 | 7.78 | 8.31 | 1490 |
| 7 | DAL | +0.24 | +0.02 | +0.22 | 2.69 | 2.42 | 9.51 | 7.10 | 1535 |
| 8 | TBL | +0.22 | +0.08 | +0.14 | 2.80 | 2.52 | 7.86 | 7.48 | 1516 |
| 9 | OTT | +0.17 | -0.00 | +0.17 | 2.68 | 2.47 | 7.55 | 7.71 | 1535 |
| 10 | FLA | +0.16 | +0.06 | +0.10 | 2.67 | 2.57 | 9.45 | 7.48 | 1525 |
| 11 | NJD | +0.16 | +0.07 | +0.08 | 2.74 | 2.56 | 8.90 | 7.38 | 1553 |
| 12 | PIT | +0.13 | +0.07 | +0.06 | 2.82 | 2.56 | 7.64 | 7.90 | 1476 |
| 13 | EDM | +0.11 | +0.02 | +0.09 | 2.49 | 2.56 | 9.53 | 8.26 | 1558 |
| 14 | BUF | +0.08 | +0.14 | -0.05 | 2.83 | 2.74 | 7.75 | 8.12 | 1531 |
| 15 | STL | +0.04 | +0.06 | -0.02 | 2.74 | 2.71 | 7.16 | 8.15 | 1518 |
| 16 | LAK | +0.01 | -0.09 | +0.09 | 2.50 | 2.57 | 8.53 | 7.72 | 1483 |
| 17 | MTL | -0.00 | +0.01 | -0.01 | 2.76 | 2.70 | 7.71 | 8.24 | 1517 |
| 18 | BOS | -0.05 | -0.01 | -0.05 | 2.61 | 2.74 | 7.44 | 8.11 | 1501 |
| 19 | TOR | -0.07 | -0.06 | -0.00 | 2.58 | 2.67 | 8.14 | 8.33 | 1434 |
| 20 | NYR | -0.09 | -0.05 | -0.04 | 2.60 | 2.74 | 8.53 | 8.11 | 1481 |
| 21 | PHI | -0.09 | -0.12 | +0.03 | 2.54 | 2.63 | 7.71 | 7.23 | 1485 |
| 22 | DET | -0.14 | -0.11 | -0.03 | 2.60 | 2.69 | 8.77 | 8.13 | 1468 |
| 23 | NSH | -0.14 | -0.00 | -0.14 | 2.72 | 2.86 | 7.93 | 7.15 | 1510 |
| 24 | NYI | -0.14 | -0.07 | -0.07 | 2.64 | 2.79 | 7.26 | 8.97 | 1487 |
| 25 | WPG | -0.18 | -0.07 | -0.11 | 2.57 | 2.83 | 7.89 | 8.86 | 1500 |
| 26 | CBJ | -0.21 | -0.04 | -0.17 | 2.66 | 2.87 | 7.27 | 8.04 | 1488 |
| 27 | ANA | -0.24 | +0.03 | -0.26 | 2.72 | 2.95 | 7.51 | 7.84 | 1483 |
| 28 | SEA | -0.37 | -0.17 | -0.20 | 2.25 | 2.90 | 7.03 | 8.07 | 1457 |
| 29 | CGY | -0.41 | -0.09 | -0.32 | 2.69 | 3.06 | 6.62 | 7.79 | 1438 |
| 30 | CHI | -0.46 | -0.27 | -0.18 | 2.26 | 2.85 | 6.89 | 8.09 | 1422 |
| 31 | SJS | -0.46 | -0.19 | -0.27 | 2.38 | 2.94 | 7.30 | 9.45 | 1460 |
| 32 | VAN | -0.69 | -0.31 | -0.39 | 2.15 | 3.08 | 7.38 | 8.36 | 1374 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 79% | +0.52 | +0.22 |
| STL | Joel Hofer | 72% | +0.31 | +0.13 |
| WSH | Logan Thompson | 88% | +0.31 | +0.13 |
| TBL | Andrei Vasilevskiy | 66% | +0.25 | +0.10 |
| EDM | Devon Levi | 67% | +0.24 | +0.10 |
| OTT | Linus Ullmark | 73% | +0.24 | +0.10 |
| MTL | Jacob Fowler | 77% | +0.20 | +0.09 |
| NJD | Connor Hellebuyck | 57% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 72% | +0.18 | +0.07 |
| WPG | Stuart Skinner | 71% | +0.07 | +0.03 |
| TOR | Anthony Stolarz | 57% | +0.07 | +0.03 |
| CAR | Pyotr Kochetkov | 59% | +0.06 | +0.03 |
| COL | Scott Wedgewood | 37% | +0.06 | +0.03 |
| BOS | Jeremy Swayman | 84% | +0.06 | +0.03 |
| MIN | Jesper Wallstedt | 78% | +0.00 | +0.00 |
| CHI | Spencer Knight | 61% | -0.07 | -0.03 |
| NYR | Joonas Korpisalo | 51% | -0.07 | -0.03 |
| NSH | Juuse Saros | 77% | -0.10 | -0.04 |
| DET | Daniil Tarasov | 35% | -0.10 | -0.04 |
| BUF | Colten Ellis | 46% | -0.10 | -0.04 |
| PHI | Joseph Woll | 69% | -0.12 | -0.05 |
| FLA | Jacob Markstrom | 75% | -0.14 | -0.06 |
| CGY | Dustin Wolf | 59% | -0.16 | -0.07 |
| UTA | Karel Vejmelka | 73% | -0.16 | -0.07 |
| CBJ | Cam Talbot | 67% | -0.20 | -0.08 |
| SEA | Philipp Grubauer | 49% | -0.21 | -0.09 |
| ANA | Ville Husso | 45% | -0.21 | -0.09 |
| VGK | Adin Hill | 53% | -0.22 | -0.09 |
| SJS | Yaroslav Askarov | 60% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 49% | -0.26 | -0.11 |
| VAN | Leevi Meriläinen | 71% | -0.42 | -0.17 |
| PIT | Arturs Silovs | 55% | -0.46 | -0.20 |

## Current model fit

- Fitted on 6203 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 74% on the betting line wherever there is one (fitted on 476 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
