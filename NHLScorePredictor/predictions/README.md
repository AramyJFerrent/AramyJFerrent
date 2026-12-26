# NHL score predictions

Updated Sat Dec 26, 2026 01:16 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Saturday, December 26

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6:00 PM | TBL @ FLA | TBL 2, FLA 3 | FLA 51% | TBL +105 / FLA -105 | 3.0 – 3.1 | 1–5 / 1–5 | 22% | FLA -1.5 30% | 6.1 / 5.5 (over 54%) | Andrei Vasilevskiy (expected) / Jacob Markstrom (confirmed) | TBL -105 / FLA -115 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NYI @ BOS | NYI 3, BOS 4 | BOS 55% | NYI +120 / BOS -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | BOS -1.5 34% | 6.4 / 6.5 (over 47%) | Semyon Varlamov (confirmed) / Michael DiPietro (confirmed) | NYI +110 / BOS -130 | no edge | no edge | no edge |
| 7:00 PM | NJD @ BUF | NJD 4, BUF 3 | NJD 56% | NJD -125 / BUF +125 | 3.5 – 3.1 | 1–6 / 1–5 | 21% | NJD -1.5 35% | 6.5 / 6.5 (over 50%) | Connor Hellebuyck (confirmed) / Colten Ellis (expected) | NJD -142 / BUF +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TOR @ MTL | TOR 3, MTL 4 | MTL 59% | TOR +140 / MTL -140 | 2.9 – 3.4 | 1–5 / 1–6 | 22% | MTL -1.5 37% | 6.2 / 6.5 (over 46%) | Anthony Stolarz (confirmed) / Jakub Dobes (confirmed) | TOR +130 / MTL -155 | no edge | no edge | no edge |
| 7:00 PM | PIT @ CAR | PIT 3, CAR 4 | CAR 75% | PIT +300 / CAR -300 | 2.4 – 4.1 | 1–5 / 2–7 | 18% | CAR -1.5 55% | 6.5 / 6.5 (over 50%) | Arturs Silovs (confirmed) / Pyotr Kochetkov (expected) | PIT +285 / CAR -360 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DET @ NSH | DET 3, NSH 4 | NSH 53% | DET +115 / NSH -115 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | NSH -1.5 33% | 6.3 / 6.5 (over 46%) | Michal Postava (expected) / Juuse Saros (expected) | DET +114 / NSH -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | WPG @ MIN | WPG 2, MIN 3 | MIN 65% | WPG +185 / MIN -185 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | MIN -1.5 43% | 6.2 / 6.5 (over 45%) | Stuart Skinner (expected) / Jesper Wallstedt (confirmed) | WPG +180 / MIN -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CBJ @ WSH | CBJ 3, WSH 4 | WSH 64% | CBJ +180 / WSH -180 | 2.7 – 3.6 | 1–5 / 1–6 | 21% | WSH -1.5 43% | 6.3 / 6.5 (over 47%) | Jet Greaves (expected) / Logan Thompson (confirmed) | CBJ +160 / WSH -192 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VAN @ CGY | VAN 3, CGY 4 | CGY 62% | VAN +160 / CGY -160 | 2.9 – 3.7 | 1–5 / 1–6 | 20% | CGY -1.5 41% | 6.6 / 6.5 (over 52%) | Leevi Meriläinen (expected) / Dustin Wolf (confirmed) | VAN +150 / CGY -180 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | UTA @ LAK | UTA 4, LAK 3 | UTA 54% | UTA -120 / LAK +120 | 3.3 – 3.0 | 1–6 / 1–5 | 22% | UTA -1.5 33% | 6.3 / 6.5 (over 46%) | Karel Vejmelka (expected) / Anton Forsberg (expected) | UTA -122 / LAK +102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VGK @ SJS | VGK 4, SJS 3 | VGK 61% | VGK -155 / SJS +155 | 3.5 – 2.8 | 1–6 / 1–5 | 21% | VGK -1.5 39% | 6.4 / 6.5 (over 48%) | Carter Hart (expected) / Alex Nedeljkovic (expected) | VGK -166 / SJS +140 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Sunday, December 27

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | PHI @ CHI | PHI 3, CHI 2 | PHI 59% | PHI -145 / CHI +145 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | PHI -1.5 38% | 6.1 / 5.5 (over 55%) | Joseph Woll (expected) / Spencer Knight (expected) | PHI -155 / CHI +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 5:00 PM | NYR @ STL | NYR 3, STL 4 | STL 55% | NYR +120 / STL -120 | 3.0 – 3.4 | 1–5 / 1–6 | 22% | STL -1.5 34% | 6.4 / 6.5 (over 48%) | Joonas Korpisalo (expected) / Joel Hofer (expected) | NYR +114 / STL -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 6:00 PM | EDM @ CBJ | EDM 4, CBJ 3 | EDM 61% | EDM -155 / CBJ +155 | 3.5 – 2.8 | 1–6 / 1–5 | 21% | EDM -1.5 39% | 6.2 / 6.5 (over 46%) | Devon Levi (expected) / Cam Talbot (expected) | EDM -162 / CBJ +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DAL @ MTL | DAL 3, MTL 2 | DAL 51% | DAL -105 / MTL +105 | 3.0 – 2.9 | 1–5 / 1–5 | 22% | DAL -1.5 30% | 6.0 / 5.5 (over 52%) | Jake Oettinger (expected) / Jakub Dobes (expected) | DAL -112 / MTL -108 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 63% | BOS +175 / NJD -175 | 2.8 – 3.7 | 1–5 / 1–6 | 20% | NJD -1.5 43% | 6.5 / 6.5 (over 49%) | Michael DiPietro (expected) / Jake Allen (expected) | BOS +170 / NJD -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | OTT @ NYI | OTT 3, NYI 2 | OTT 61% | OTT -155 / NYI +155 | 3.4 – 2.7 | 1–6 / 1–5 | 22% | OTT -1.5 39% | 6.1 / 5.5 (over 54%) | Linus Ullmark (expected) / Ilya Sorokin (expected) | OTT -162 / NYI +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | COL @ ANA | COL 4, ANA 3 | COL 61% | COL -160 / ANA +160 | 3.7 – 3.0 | 1–6 / 1–5 | 21% | COL -1.5 40% | 6.7 / 6.5 (over 52%) | Scott Wedgewood (expected) / Ville Husso (expected) | COL -175 / ANA +145 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Monday, December 28

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | VGK @ MIN | VGK 2, MIN 3 | MIN 56% | VGK +130 / MIN -130 | 2.8 – 3.2 | 1–5 / 1–5 | 23% | MIN -1.5 33% | 6.0 | Carter Hart (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +200 / VGK +1.5 -200) | no line yet | no line yet |
| 7:00 PM | DET @ BUF | DET 3, BUF 4 | BUF 57% | DET +135 / BUF -135 | 3.0 – 3.5 | 1–5 / 1–6 | 21% | BUF -1.5 36% | 6.5 | John Gibson (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF -1.5 +175 / DET +1.5 -175) | no line yet | no line yet |
| 7:00 PM | NSH @ FLA | NSH 3, FLA 4 | FLA 57% | NSH +135 / FLA -135 | 3.0 – 3.5 | 1–5 / 1–6 | 21% | FLA -1.5 37% | 6.5 | Juuse Saros (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +170 / NSH +1.5 -170) | no line yet | no line yet |
| 7:00 PM | EDM @ WSH | EDM 2, WSH 3 | WSH 61% | EDM +155 / WSH -155 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | WSH -1.5 39% | 6.2 | Tristan Jarry (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +155 / EDM +1.5 -155) | no line yet | no line yet |
| 7:00 PM | TBL @ CAR | TBL 3, CAR 4 | CAR 64% | TBL +175 / CAR -175 | 2.8 – 3.6 | 1–5 / 1–6 | 21% | CAR -1.5 42% | 6.4 | Andrei Vasilevskiy (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 +140 / TBL +1.5 -140) | no line yet | no line yet |
| 7:00 PM | SJS @ WPG | SJS 3, WPG 4 | WPG 62% | SJS +160 / WPG -160 | 2.8 – 3.6 | 1–5 / 1–6 | 22% | WPG -1.5 40% | 6.4 | Alex Nedeljkovic (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG -1.5 +150 / SJS +1.5 -150) | no line yet | no line yet |
| 9:30 PM | LAK @ VAN | LAK 4, VAN 3 | LAK 66% | LAK -195 / VAN +195 | 3.7 – 2.6 | 1–6 / 1–5 | 20% | LAK -1.5 45% | 6.3 | Anton Forsberg (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -125 / LAK -1.5 +125) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 600 | 0.6604 | 0.2340 | 61.7% | 1.38 | 1.85 | 89.6% |
| Model only (before blending) | 600 | 0.6637 | 0.2357 | 60.2% | – | – | – |
| Elo | 600 | 0.6731 | 0.2402 | 58.0% | – | – | – |
| Final prediction, games with a line | 465 | 0.6647 | 0.2360 | 60.6% | 1.38 | 1.89 | 89.6% |
| Model only, games with a line | 465 | 0.6688 | 0.2382 | 58.7% | – | – | – |
| Betting market (de-vigged moneyline) | 465 | 0.6625 | 0.2350 | 61.1% | – | 1.90 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 62 of 102 games (61%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 22

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| STL @ TBL | 2–3 | 2–1 (SO) | 34% | yes | Joel Hofer / Andrei Vasilevskiy |
| BOS @ NYI | 4–3 | 2–5 | 49% | yes | Jeremy Swayman / Semyon Varlamov |
| NJD @ NYR | 4–3 | 2–3 | 39% | yes | Connor Hellebuyck / Joonas Korpisalo |
| BUF @ PIT | 4–3 | 4–3 | 52% | yes | Colten Ellis / Sergei Murashov |
| MTL @ CBJ | 3–2 | 3–4 (OT) | 40% | yes | Jacob Fowler / Jet Greaves |
| TOR @ DET | 2–3 | 3–6 | 58% | yes | Anthony Stolarz / Michal Postava |
| WPG @ NSH | 3–4 | 3–2 (SO) | 41% | yes | Stuart Skinner / Juuse Saros |
| CGY @ DAL | 2–3 | 2–5 | 67% | yes | Dustin Wolf / Jake Oettinger |
| LAK @ MIN | 2–3 | 9–3 | 36% | no | Anton Forsberg / Jesper Wallstedt |
| VGK @ ANA | 4–3 | 1–3 | 47% | yes | Carter Hart / Ville Husso |
| SJS @ SEA | 4–3 | 5–2 | 51% | yes | Alex Nedeljkovic / Philipp Grubauer |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.76 | +0.51 | +0.26 | 3.50 | 2.39 | 8.37 | 6.86 | 1613 |
| 2 | MIN | +0.39 | +0.11 | +0.28 | 2.86 | 2.31 | 8.31 | 7.82 | 1547 |
| 3 | COL | +0.36 | +0.23 | +0.13 | 2.96 | 2.54 | 7.78 | 7.86 | 1569 |
| 4 | VGK | +0.29 | +0.03 | +0.26 | 2.62 | 2.34 | 9.00 | 7.55 | 1524 |
| 5 | UTA | +0.28 | +0.14 | +0.15 | 2.98 | 2.46 | 7.83 | 8.32 | 1496 |
| 6 | WSH | +0.28 | +0.19 | +0.08 | 2.99 | 2.57 | 7.63 | 7.67 | 1521 |
| 7 | TBL | +0.27 | +0.10 | +0.17 | 2.83 | 2.47 | 8.02 | 7.40 | 1521 |
| 8 | DAL | +0.24 | +0.02 | +0.22 | 2.69 | 2.42 | 9.53 | 7.11 | 1535 |
| 9 | NJD | +0.18 | +0.08 | +0.10 | 2.74 | 2.54 | 9.00 | 7.40 | 1560 |
| 10 | OTT | +0.17 | -0.00 | +0.17 | 2.68 | 2.47 | 7.57 | 7.73 | 1535 |
| 11 | PIT | +0.13 | +0.08 | +0.05 | 2.84 | 2.59 | 7.69 | 7.92 | 1480 |
| 12 | FLA | +0.11 | +0.04 | +0.08 | 2.62 | 2.60 | 9.39 | 7.64 | 1520 |
| 13 | EDM | +0.11 | +0.01 | +0.09 | 2.49 | 2.56 | 9.55 | 8.28 | 1558 |
| 14 | BUF | +0.06 | +0.12 | -0.06 | 2.81 | 2.74 | 7.77 | 8.23 | 1524 |
| 15 | STL | +0.04 | +0.07 | -0.03 | 2.74 | 2.72 | 7.18 | 8.17 | 1518 |
| 16 | MTL | +0.03 | +0.02 | +0.01 | 2.79 | 2.68 | 7.71 | 8.26 | 1515 |
| 17 | LAK | +0.02 | -0.09 | +0.11 | 2.50 | 2.54 | 8.54 | 7.77 | 1477 |
| 18 | BOS | -0.07 | -0.01 | -0.06 | 2.62 | 2.75 | 7.43 | 8.09 | 1496 |
| 19 | NYR | -0.09 | -0.04 | -0.04 | 2.60 | 2.74 | 8.55 | 8.12 | 1481 |
| 20 | TOR | -0.09 | -0.07 | -0.02 | 2.55 | 2.69 | 8.16 | 8.33 | 1436 |
| 21 | PHI | -0.09 | -0.12 | +0.03 | 2.54 | 2.63 | 7.73 | 7.25 | 1485 |
| 22 | DET | -0.13 | -0.11 | -0.03 | 2.60 | 2.69 | 8.86 | 8.11 | 1472 |
| 23 | NYI | -0.14 | -0.07 | -0.07 | 2.65 | 2.79 | 7.24 | 8.97 | 1492 |
| 24 | NSH | -0.14 | +0.00 | -0.15 | 2.71 | 2.86 | 7.92 | 7.23 | 1506 |
| 25 | CBJ | -0.19 | -0.05 | -0.14 | 2.63 | 2.83 | 7.32 | 8.07 | 1492 |
| 26 | WPG | -0.20 | -0.07 | -0.12 | 2.55 | 2.84 | 7.93 | 8.91 | 1496 |
| 27 | ANA | -0.24 | +0.03 | -0.26 | 2.72 | 2.95 | 7.53 | 7.86 | 1483 |
| 28 | SEA | -0.37 | -0.17 | -0.20 | 2.25 | 2.90 | 7.05 | 8.09 | 1457 |
| 29 | CGY | -0.42 | -0.08 | -0.34 | 2.70 | 3.07 | 6.72 | 7.84 | 1436 |
| 30 | CHI | -0.45 | -0.27 | -0.18 | 2.26 | 2.85 | 6.91 | 8.11 | 1422 |
| 31 | SJS | -0.46 | -0.19 | -0.27 | 2.37 | 2.94 | 7.31 | 9.50 | 1457 |
| 32 | VAN | -0.70 | -0.30 | -0.40 | 2.16 | 3.09 | 7.42 | 8.47 | 1376 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 64% | +0.52 | +0.22 |
| WSH | Logan Thompson | 87% | +0.33 | +0.14 |
| STL | Joel Hofer | 72% | +0.32 | +0.13 |
| EDM | Devon Levi | 67% | +0.25 | +0.10 |
| OTT | Linus Ullmark | 73% | +0.24 | +0.10 |
| NJD | Connor Hellebuyck | 76% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 63% | +0.21 | +0.09 |
| MTL | Jacob Fowler | 61% | +0.21 | +0.09 |
| DAL | Jake Oettinger | 72% | +0.18 | +0.07 |
| TOR | Anthony Stolarz | 53% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 55% | +0.08 | +0.03 |
| CBJ | Jet Greaves | 52% | +0.07 | +0.03 |
| COL | Scott Wedgewood | 37% | +0.06 | +0.03 |
| WPG | Stuart Skinner | 68% | +0.06 | +0.03 |
| BOS | Jeremy Swayman | 72% | +0.06 | +0.03 |
| MIN | Jesper Wallstedt | 74% | +0.01 | +0.01 |
| BUF | Ukko-Pekka Luukkonen | 50% | -0.05 | -0.02 |
| CHI | Spencer Knight | 61% | -0.07 | -0.03 |
| NYR | Joonas Korpisalo | 51% | -0.07 | -0.03 |
| DET | Daniil Tarasov | 38% | -0.10 | -0.04 |
| NSH | Juuse Saros | 75% | -0.11 | -0.05 |
| PHI | Joseph Woll | 69% | -0.12 | -0.05 |
| FLA | Jacob Markstrom | 72% | -0.14 | -0.06 |
| UTA | Karel Vejmelka | 71% | -0.16 | -0.07 |
| VGK | Carter Hart | 51% | -0.16 | -0.07 |
| CGY | Dustin Wolf | 56% | -0.19 | -0.08 |
| SEA | Philipp Grubauer | 49% | -0.21 | -0.09 |
| ANA | Ville Husso | 45% | -0.21 | -0.09 |
| SJS | Yaroslav Askarov | 65% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 53% | -0.26 | -0.11 |
| PIT | Arturs Silovs | 51% | -0.36 | -0.15 |
| VAN | Leevi Meriläinen | 69% | -0.43 | -0.18 |

## Current model fit

- Fitted on 6192 games from 2022-23 to 2026-27.
- Home ice: +2.3% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 74% on the betting line wherever there is one (fitted on 465 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
