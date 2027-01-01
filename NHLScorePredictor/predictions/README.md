# NHL score predictions

Updated Fri Jan 01, 2027 03:58 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Friday, January 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4:00 PM | NJD @ ANA | NJD 4, ANA 3 | NJD 59% | NJD -145 / ANA +145 | 3.6 – 3.0 | 1–6 / 1–5 | 21% | NJD -1.5 38% | 6.7 / 6.5 (over 52%) | Connor Hellebuyck (confirmed) / Laurent Brossoit (confirmed) | NJD -148 / ANA +124 | no edge | no edge | no edge |
| 4:00 PM | PHI @ SJS | PHI 3, SJS 4 | SJS 51% | PHI +100 / SJS -100 | 3.1 – 3.2 | 1–6 / 1–6 | 22% | SJS -1.5 30% | 6.4 / 6.5 (over 47%) | Joseph Woll (confirmed) / Alex Nedeljkovic (confirmed) | PHI -102 / SJS -118 | no edge | no edge | no edge |
| 6:00 PM | MIN @ PIT | MIN 4, PIT 3 | MIN 67% | MIN -205 / PIT +205 | 3.7 – 2.6 | 1–6 / 1–5 | 20% | MIN -1.5 45% | 6.4 / 6.5 (over 48%) | Jesper Wallstedt (confirmed) / Sergei Murashov (expected) | MIN -230 / PIT +190 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Saturday, January 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | MTL @ FLA | MTL 3, FLA 4 | FLA 54% | MTL +115 / FLA -115 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | FLA -1.5 33% | 6.3 / 6.5 (over 46%) | Jacob Fowler (expected) / Jacob Markstrom (expected) | MTL +110 / FLA -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | EDM @ DET | EDM 3, DET 2 | EDM 57% | EDM -130 / DET +130 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | EDM -1.5 36% | 6.2 / 5.5 (over 55%) | Devon Levi (expected) / Michal Postava (confirmed) | EDM -142 / DET +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BUF @ TBL | BUF 3, TBL 4 | TBL 55% | BUF +120 / TBL -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | TBL -1.5 33% | 6.3 / 6.5 (over 47%) | Ukko-Pekka Luukkonen (expected) / Andrei Vasilevskiy (expected) | BUF +105 / TBL -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | OTT @ WSH | OTT 3, WSH 4 | WSH 55% | OTT +120 / WSH -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | WSH -1.5 33% | 6.3 / 6.5 (over 47%) | Linus Ullmark (expected) / Logan Thompson (expected) | OTT +114 / WSH -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NSH @ CAR | NSH 3, CAR 4 | CAR 73% | NSH +275 / CAR -275 | 2.5 – 4.1 | 1–5 / 2–7 | 18% | CAR -1.5 53% | 6.6 / 6.5 (over 51%) | Justus Annunen (expected) / Pyotr Kochetkov (expected) | NSH +245 / CAR -305 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BOS @ CBJ | BOS 3, CBJ 4 | CBJ 53% | BOS +115 / CBJ -115 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | CBJ -1.5 33% | 6.5 / 6.5 (over 50%) | Michael DiPietro (expected) / Jet Greaves (expected) | BOS +120 / CBJ -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | STL @ MIN | STL 3, MIN 4 | MIN 59% | STL +140 / MIN -140 | 2.9 – 3.4 | 1–5 / 1–6 | 22% | MIN -1.5 37% | 6.4 / 6.5 (over 48%) | Jordan Binnington (expected) / Filip Gustavsson (confirmed) | STL +136 / MIN -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CGY @ WPG | CGY 3, WPG 4 | WPG 59% | CGY +145 / WPG -145 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | WPG -1.5 38% | 6.4 / 6.5 (over 48%) | Dustin Wolf (expected) / Stuart Skinner (expected) | CGY +142 / WPG -170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TOR @ SJS | TOR 4, SJS 3 | TOR 57% | TOR -135 / SJS +135 | 3.5 – 3.0 | 1–6 / 1–5 | 21% | TOR -1.5 36% | 6.5 / 6.5 (over 49%) | Anthony Stolarz (expected) / Yaroslav Askarov (expected) | TOR -142 / SJS +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CHI @ DAL | CHI 2, DAL 3 | DAL 71% | CHI +240 / DAL -240 | 2.3 – 3.7 | 0–4 / 1–6 | 20% | DAL -1.5 49% | 6.0 / 5.5 (over 52%) | Drew Commesso (expected) / Jake Oettinger (expected) | CHI +250 / DAL -310 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NJD @ LAK | NJD 3, LAK 4 | LAK 52% | NJD +110 / LAK -110 | 3.1 – 3.3 | 1–6 / 1–6 | 21% | LAK -1.5 32% | 6.4 / 6.5 (over 48%) | Jake Allen (expected) / Anton Forsberg (expected) | NJD -105 / LAK -115 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VAN @ UTA | VAN 3, UTA 4 | UTA 73% | VAN +275 / UTA -275 | 2.5 – 4.0 | 1–5 / 2–7 | 18% | UTA -1.5 53% | 6.5 / 6.5 (over 48%) | Leevi Meriläinen (expected) / Karel Vejmelka (expected) | VAN +250 / UTA -310 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | COL @ VGK | COL 4, VGK 3 | COL 55% | COL -120 / VGK +120 | 3.3 – 3.0 | 1–6 / 1–5 | 21% | COL -1.5 34% | 6.4 / 6.5 (over 48%) | Scott Wedgewood (expected) / Carter Hart (expected) | COL -135 / VGK +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | NYI @ SEA | NYI 4, SEA 3 | NYI 56% | NYI -130 / SEA +130 | 3.3 – 2.9 | 1–6 / 1–5 | 21% | NYI -1.5 35% | 6.3 / 6.5 (over 46%) | Ilya Sorokin (expected) / Philipp Grubauer (expected) | NYI -125 / SEA +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Sunday, January 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | EDM @ PIT | EDM 3, PIT 4 | PIT 50% | EDM +100 / PIT -100 | 3.2 – 3.2 | 1–6 / 1–6 | 22% | PIT -1.5 30% | 6.4 | Tristan Jarry (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT -1.5 +235 / EDM +1.5 -235) | no line yet | no line yet |
| 6:00 PM | CBJ @ NYR | CBJ 3, NYR 4 | NYR 61% | CBJ +160 / NYR -160 | 2.9 – 3.6 | 1–5 / 1–6 | 22% | NYR -1.5 40% | 6.5 | Cam Talbot (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR -1.5 +155 / CBJ +1.5 -155) | no line yet | no line yet |
| 7:00 PM | CGY @ STL | CGY 3, STL 4 | STL 63% | CGY +175 / STL -175 | 2.7 – 3.6 | 1–5 / 1–6 | 20% | STL -1.5 42% | 6.4 | Devin Cooley (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +140 / CGY +1.5 -140) | no line yet | no line yet |
| 8:00 PM | PHI @ ANA | PHI 3, ANA 4 | ANA 51% | PHI +105 / ANA -105 | 3.2 – 3.3 | 1–6 / 1–6 | 21% | ANA -1.5 31% | 6.5 | Dan Vladar (expected) / Laurent Brossoit (expected) | – | no line yet (model fair ANA -1.5 +225 / PHI +1.5 -225) | no line yet | no line yet |
| 8:00 PM | VAN @ SEA | VAN 3, SEA 4 | SEA 64% | VAN +175 / SEA -175 | 2.8 – 3.7 | 1–5 / 1–6 | 20% | SEA -1.5 43% | 6.6 | Kevin Lankinen (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA -1.5 +135 / VAN +1.5 -135) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 649 | 0.6605 | 0.2341 | 61.2% | 1.38 | 1.84 | 89.9% |
| Model only (before blending) | 649 | 0.6648 | 0.2363 | 59.6% | – | – | – |
| Elo | 649 | 0.6732 | 0.2403 | 57.8% | – | – | – |
| Final prediction, games with a line | 514 | 0.6644 | 0.2359 | 60.1% | 1.37 | 1.86 | 90.0% |
| Model only, games with a line | 514 | 0.6697 | 0.2387 | 58.2% | – | – | – |
| Betting market (de-vigged moneyline) | 514 | 0.6618 | 0.2347 | 60.7% | – | 1.88 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.3%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 67 of 109 games (61%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Thursday, December 31

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| PIT @ OTT | 3–4 | 3–6 | 64% | yes | Arturs Silovs / Linus Ullmark |
| CAR @ DET | 4–3 | 5–3 | 72% | yes | Pyotr Kochetkov / Michal Postava |
| MTL @ TBL | 2–3 | 4–1 | 46% | yes | Jacob Fowler / Andrei Vasilevskiy |
| WSH @ CBJ | 4–3 | 8–3 | 51% | no | Charlie Lindgren / Jet Greaves |
| STL @ VGK | 3–4 | 4–2 | 43% | yes | Joel Hofer / Carter Hart |
| COL @ UTA | 4–3 | 1–2 | 45% | yes | Scott Wedgewood / Karel Vejmelka |
| WPG @ CGY | 4–3 | 2–5 | 44% | yes | Stuart Skinner / Dustin Wolf |
| NYR @ DAL | 2–3 | 5–4 | 44% | yes | Joonas Korpisalo / Casey DeSmith |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.88 | +0.58 | +0.30 | 3.51 | 2.32 | 8.19 | 6.88 | 1628 |
| 2 | COL | +0.39 | +0.23 | +0.16 | 2.96 | 2.49 | 7.65 | 7.65 | 1566 |
| 3 | MIN | +0.36 | +0.09 | +0.28 | 2.81 | 2.31 | 8.21 | 7.75 | 1546 |
| 4 | WSH | +0.34 | +0.26 | +0.08 | 3.07 | 2.57 | 7.49 | 7.59 | 1540 |
| 5 | UTA | +0.30 | +0.15 | +0.15 | 3.01 | 2.45 | 7.65 | 8.24 | 1499 |
| 6 | VGK | +0.25 | +0.02 | +0.23 | 2.59 | 2.38 | 8.82 | 7.71 | 1518 |
| 7 | DAL | +0.24 | +0.02 | +0.22 | 2.69 | 2.40 | 9.46 | 7.13 | 1524 |
| 8 | TBL | +0.20 | +0.06 | +0.14 | 2.75 | 2.50 | 7.68 | 7.39 | 1503 |
| 9 | OTT | +0.18 | +0.01 | +0.17 | 2.69 | 2.48 | 7.57 | 7.60 | 1541 |
| 10 | FLA | +0.17 | +0.08 | +0.09 | 2.73 | 2.59 | 9.34 | 7.94 | 1530 |
| 11 | NJD | +0.13 | +0.05 | +0.08 | 2.71 | 2.56 | 8.82 | 7.31 | 1540 |
| 12 | PIT | +0.11 | +0.06 | +0.05 | 2.79 | 2.57 | 7.47 | 7.80 | 1468 |
| 13 | EDM | +0.10 | +0.01 | +0.08 | 2.49 | 2.58 | 9.51 | 8.13 | 1561 |
| 14 | STL | +0.08 | +0.08 | +0.00 | 2.76 | 2.68 | 7.23 | 7.97 | 1514 |
| 15 | BUF | +0.05 | +0.14 | -0.09 | 2.83 | 2.78 | 8.08 | 7.91 | 1520 |
| 16 | LAK | -0.01 | -0.09 | +0.08 | 2.50 | 2.59 | 8.35 | 7.64 | 1487 |
| 17 | MTL | -0.02 | -0.00 | -0.02 | 2.74 | 2.72 | 7.59 | 7.98 | 1522 |
| 18 | TOR | -0.05 | -0.05 | +0.00 | 2.60 | 2.66 | 8.18 | 8.24 | 1439 |
| 19 | BOS | -0.05 | -0.02 | -0.04 | 2.60 | 2.73 | 7.33 | 8.12 | 1503 |
| 20 | NYR | -0.06 | -0.05 | -0.01 | 2.56 | 2.70 | 8.57 | 8.05 | 1493 |
| 21 | PHI | -0.12 | -0.16 | +0.04 | 2.49 | 2.62 | 7.60 | 7.22 | 1476 |
| 22 | NSH | -0.12 | +0.01 | -0.13 | 2.74 | 2.85 | 7.97 | 7.08 | 1511 |
| 23 | NYI | -0.15 | -0.07 | -0.08 | 2.66 | 2.81 | 7.23 | 8.85 | 1486 |
| 24 | DET | -0.17 | -0.12 | -0.05 | 2.57 | 2.71 | 8.66 | 8.05 | 1471 |
| 25 | WPG | -0.23 | -0.08 | -0.15 | 2.58 | 2.88 | 7.83 | 8.82 | 1485 |
| 26 | CBJ | -0.24 | -0.04 | -0.20 | 2.64 | 2.89 | 7.15 | 7.88 | 1482 |
| 27 | ANA | -0.27 | +0.01 | -0.29 | 2.69 | 2.97 | 7.37 | 7.83 | 1479 |
| 28 | SEA | -0.37 | -0.18 | -0.19 | 2.28 | 2.90 | 6.88 | 7.90 | 1456 |
| 29 | CGY | -0.38 | -0.07 | -0.31 | 2.71 | 3.06 | 6.57 | 7.74 | 1450 |
| 30 | CHI | -0.43 | -0.28 | -0.14 | 2.26 | 2.79 | 7.04 | 7.98 | 1423 |
| 31 | SJS | -0.44 | -0.20 | -0.25 | 2.35 | 2.91 | 7.32 | 9.41 | 1463 |
| 32 | VAN | -0.71 | -0.30 | -0.41 | 2.18 | 3.11 | 7.19 | 8.18 | 1378 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 58% | +0.53 | +0.22 |
| WSH | Logan Thompson | 83% | +0.33 | +0.14 |
| OTT | Linus Ullmark | 79% | +0.27 | +0.11 |
| EDM | Devon Levi | 68% | +0.26 | +0.11 |
| MTL | Jacob Fowler | 58% | +0.26 | +0.11 |
| STL | Joel Hofer | 71% | +0.25 | +0.11 |
| DET | Michal Postava | 42% | +0.22 | +0.09 |
| NJD | Connor Hellebuyck | 74% | +0.16 | +0.07 |
| TBL | Andrei Vasilevskiy | 66% | +0.15 | +0.06 |
| DAL | Jake Oettinger | 70% | +0.14 | +0.06 |
| TOR | Anthony Stolarz | 56% | +0.09 | +0.04 |
| CBJ | Jet Greaves | 51% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 61% | +0.08 | +0.03 |
| BOS | Jeremy Swayman | 56% | +0.06 | +0.03 |
| LAK | Anton Forsberg | 53% | +0.01 | +0.00 |
| MIN | Jesper Wallstedt | 72% | +0.01 | +0.00 |
| WPG | Stuart Skinner | 75% | +0.01 | +0.00 |
| COL | Scott Wedgewood | 53% | +0.00 | +0.00 |
| BUF | Ukko-Pekka Luukkonen | 47% | -0.00 | -0.00 |
| NYR | Joonas Korpisalo | 55% | -0.06 | -0.02 |
| FLA | Jacob Markstrom | 71% | -0.08 | -0.03 |
| CHI | Spencer Knight | 71% | -0.09 | -0.04 |
| CGY | Dustin Wolf | 66% | -0.09 | -0.04 |
| PHI | Joseph Woll | 66% | -0.11 | -0.05 |
| NSH | Juuse Saros | 73% | -0.13 | -0.06 |
| UTA | Karel Vejmelka | 78% | -0.13 | -0.06 |
| SEA | Philipp Grubauer | 49% | -0.18 | -0.07 |
| VGK | Carter Hart | 51% | -0.18 | -0.08 |
| ANA | Ville Husso | 46% | -0.19 | -0.08 |
| SJS | Yaroslav Askarov | 51% | -0.22 | -0.09 |
| PIT | Sergei Murashov | 69% | -0.32 | -0.14 |
| VAN | Leevi Meriläinen | 68% | -0.35 | -0.15 |

## Current model fit

- Fitted on 6241 games from 2022-23 to 2026-27.
- Home ice: +2.5% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 75% on the betting line wherever there is one (fitted on 514 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
