# NHL score predictions

Updated Fri Jan 01, 2027 02:43 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Friday, January 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | FLA @ NSH | FLA 4, NSH 3 | FLA 55% | FLA -120 / NSH +120 | 3.3 – 3.0 | 1–6 / 1–5 | 22% | FLA -1.5 34% | 6.3 / 6.5 (over 46%) | Jacob Markstrom (expected) / Juuse Saros (expected) | FLA -125 / NSH +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:00 PM | BOS @ CHI | BOS 4, CHI 3 | BOS 59% | BOS -145 / CHI +145 | 3.4 – 2.9 | 1–6 / 1–5 | 22% | BOS -1.5 37% | 6.3 / 6.5 (over 46%) | Jeremy Swayman (expected) / Spencer Knight (expected) | BOS -155 / CHI +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 4:00 PM | NJD @ ANA | NJD 4, ANA 3 | NJD 57% | NJD -135 / ANA +135 | 3.6 – 3.1 | 1–6 / 1–6 | 21% | NJD -1.5 37% | 6.7 / 6.5 (over 53%) | Connor Hellebuyck (expected) / Laurent Brossoit (confirmed) | NJD -148 / ANA +124 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 4:00 PM | PHI @ SJS | PHI 4, SJS 3 | PHI 50% | PHI -100 / SJS +100 | 3.2 – 3.1 | 1–6 / 1–6 | 22% | PHI -1.5 30% | 6.3 / 6.5 (over 47%) | Joseph Woll (expected) / Alex Nedeljkovic (expected) | PHI -112 / SJS -108 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 6:00 PM | MIN @ PIT | MIN 4, PIT 3 | MIN 64% | MIN -180 / PIT +180 | 3.7 – 2.7 | 1–6 / 1–5 | 21% | MIN -1.5 42% | 6.4 / 6.5 (over 48%) | Jesper Wallstedt (confirmed) / Sergei Murashov (expected) | MIN -205 / PIT +170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Saturday, January 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | MTL @ FLA | MTL 2, FLA 3 | FLA 54% | MTL +115 / FLA -115 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | FLA -1.5 32% | 6.1 | Jacob Fowler (expected) / Akira Schmid (expected) | – | no line yet (model fair FLA -1.5 +210 / MTL +1.5 -210) | no line yet | no line yet |
| 3:30 PM | EDM @ DET | EDM 3, DET 2 | EDM 56% | EDM -125 / DET +125 | 3.2 – 2.8 | 1–6 / 1–5 | 23% | EDM -1.5 34% | 6.0 | Devon Levi (expected) / Michal Postava (expected) | – | no line yet (model fair DET +1.5 -195 / EDM -1.5 +195) | no line yet | no line yet |
| 7:00 PM | BUF @ TBL | BUF 3, TBL 4 | TBL 56% | BUF +125 / TBL -125 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | TBL -1.5 35% | 6.4 | Ukko-Pekka Luukkonen (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +185 / BUF +1.5 -185) | no line yet | no line yet |
| 7:00 PM | OTT @ WSH | OTT 3, WSH 4 | WSH 54% | OTT +115 / WSH -115 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | WSH -1.5 33% | 6.2 | Linus Ullmark (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +205 / OTT +1.5 -205) | no line yet | no line yet |
| 7:00 PM | NSH @ CAR | NSH 2, CAR 5 | CAR 78% | NSH +360 / CAR -360 | 2.3 – 4.4 | 0–4 / 2–7 | 16% | CAR -1.5 60% | 6.7 | Justus Annunen (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -150 / NSH +1.5 +150) | no line yet | no line yet |
| 7:00 PM | BOS @ CBJ | BOS 3, CBJ 4 | CBJ 54% | BOS +115 / CBJ -115 | 3.1 – 3.3 | 1–5 / 1–6 | 22% | CBJ -1.5 32% | 6.3 | Michael DiPietro (expected) / Jet Greaves (expected) | – | no line yet (model fair CBJ -1.5 +210 / BOS +1.5 -210) | no line yet | no line yet |
| 7:00 PM | STL @ MIN | STL 3, MIN 4 | MIN 57% | STL +130 / MIN -130 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | MIN -1.5 35% | 6.3 | Jordan Binnington (expected) / Filip Gustavsson (confirmed) | – | no line yet (model fair MIN -1.5 +185 / STL +1.5 -185) | no line yet | no line yet |
| 7:00 PM | CGY @ WPG | CGY 3, WPG 4 | WPG 56% | CGY +130 / WPG -130 | 3.1 – 3.5 | 1–5 / 1–6 | 21% | WPG -1.5 36% | 6.6 | Dustin Wolf (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG -1.5 +175 / CGY +1.5 -175) | no line yet | no line yet |
| 7:00 PM | TOR @ SJS | TOR 4, SJS 3 | TOR 62% | TOR -160 / SJS +160 | 3.5 – 2.8 | 1–6 / 1–5 | 21% | TOR -1.5 40% | 6.3 | Anthony Stolarz (expected) / Eric Comrie (expected) | – | no line yet (model fair SJS +1.5 -150 / TOR -1.5 +150) | no line yet | no line yet |
| 8:00 PM | CHI @ DAL | CHI 2, DAL 3 | DAL 72% | CHI +255 / DAL -255 | 2.3 – 3.7 | 0–4 / 1–6 | 19% | DAL -1.5 50% | 5.9 | Drew Commesso (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 -100 / CHI +1.5 +100) | no line yet | no line yet |
| 9:00 PM | NJD @ LAK | NJD 2, LAK 3 | LAK 53% | NJD +115 / LAK -115 | 3.0 – 3.1 | 1–5 / 1–6 | 23% | LAK -1.5 31% | 6.1 | Jake Allen (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK -1.5 +220 / NJD +1.5 -220) | no line yet | no line yet |
| 10:00 PM | VAN @ UTA | VAN 3, UTA 4 | UTA 76% | VAN +315 / UTA -315 | 2.4 – 4.2 | 1–5 / 2–7 | 17% | UTA -1.5 56% | 6.7 | Leevi Meriläinen (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA -1.5 -125 / VAN +1.5 +125) | no line yet | no line yet |
| 10:00 PM | COL @ VGK | COL 3, VGK 2 | COL 52% | COL -110 / VGK +110 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | COL -1.5 31% | 6.2 | Scott Wedgewood (expected) / Carter Hart (expected) | – | no line yet (model fair VGK +1.5 -225 / COL -1.5 +225) | no line yet | no line yet |
| 10:00 PM | NYI @ SEA | NYI 4, SEA 3 | NYI 56% | NYI -130 / SEA +130 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | NYI -1.5 35% | 6.3 | Ilya Sorokin (expected) / Philipp Grubauer (expected) | – | no line yet (model fair SEA +1.5 -185 / NYI -1.5 +185) | no line yet | no line yet |

\* price not posted; assumed -110.

## Sunday, January 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | EDM @ PIT | EDM 3, PIT 4 | PIT 51% | EDM +105 / PIT -105 | 3.1 – 3.2 | 1–6 / 1–6 | 22% | PIT -1.5 31% | 6.4 | Tristan Jarry (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT -1.5 +225 / EDM +1.5 -225) | no line yet | no line yet |
| 6:00 PM | CBJ @ NYR | CBJ 3, NYR 4 | NYR 60% | CBJ +150 / NYR -150 | 2.9 – 3.6 | 1–5 / 1–6 | 20% | NYR -1.5 39% | 6.5 | Cam Talbot (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR -1.5 +155 / CBJ +1.5 -155) | no line yet | no line yet |
| 7:00 PM | CGY @ STL | CGY 3, STL 4 | STL 63% | CGY +170 / STL -170 | 2.7 – 3.6 | 1–5 / 1–6 | 21% | STL -1.5 41% | 6.3 | Devin Cooley (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +140 / CGY +1.5 -140) | no line yet | no line yet |
| 8:00 PM | PHI @ ANA | PHI 3, ANA 4 | ANA 51% | PHI +100 / ANA -100 | 3.2 – 3.3 | 1–6 / 1–6 | 22% | ANA -1.5 31% | 6.5 | Dan Vladar (expected) / Laurent Brossoit (expected) | – | no line yet (model fair ANA -1.5 +225 / PHI +1.5 -225) | no line yet | no line yet |
| 8:00 PM | VAN @ SEA | VAN 3, SEA 4 | SEA 64% | VAN +175 / SEA -175 | 2.8 – 3.7 | 1–5 / 1–6 | 21% | SEA -1.5 42% | 6.6 | Kevin Lankinen (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA -1.5 +140 / VAN +1.5 -140) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 641 | 0.6602 | 0.2339 | 61.5% | 1.37 | 1.83 | 89.9% |
| Model only (before blending) | 641 | 0.6643 | 0.2360 | 60.1% | – | – | – |
| Elo | 641 | 0.6729 | 0.2401 | 58.0% | – | – | – |
| Final prediction, games with a line | 506 | 0.6640 | 0.2358 | 60.5% | 1.37 | 1.86 | 89.9% |
| Model only, games with a line | 506 | 0.6692 | 0.2384 | 58.7% | – | – | – |
| Betting market (de-vigged moneyline) | 506 | 0.6615 | 0.2345 | 61.1% | – | 1.87 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.6%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 67 of 109 games (61%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 30

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| WSH @ NYI | 3–2 | 4–2 | 57% | yes | Logan Thompson / Ilya Sorokin |
| BUF @ FLA | 3–4 | 3–4 (SO) | 60% | yes | Ukko-Pekka Luukkonen / Jacob Markstrom |
| EDM @ BOS | 3–2 | 4–1 | 55% | yes | Devon Levi / Michael DiPietro |
| SEA @ VAN | 4–3 | 1–3 | 48% | yes | Joey Daccord / Leevi Meriläinen |
| TOR @ LAK | 3–4 | 2–3 | 58% | yes | Sergei Bobrovsky / Anton Forsberg |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.85 | +0.55 | +0.29 | 3.47 | 2.33 | 8.21 | 6.76 | 1625 |
| 2 | COL | +0.39 | +0.24 | +0.16 | 2.96 | 2.50 | 7.64 | 7.70 | 1569 |
| 3 | MIN | +0.36 | +0.09 | +0.28 | 2.81 | 2.31 | 8.21 | 7.75 | 1546 |
| 4 | UTA | +0.31 | +0.16 | +0.15 | 3.01 | 2.44 | 7.70 | 8.24 | 1496 |
| 5 | VGK | +0.29 | +0.02 | +0.27 | 2.58 | 2.32 | 8.86 | 7.56 | 1523 |
| 6 | WSH | +0.29 | +0.24 | +0.05 | 3.05 | 2.60 | 7.54 | 7.61 | 1533 |
| 7 | DAL | +0.24 | +0.02 | +0.22 | 2.69 | 2.40 | 9.40 | 7.11 | 1528 |
| 8 | TBL | +0.19 | +0.07 | +0.12 | 2.76 | 2.54 | 7.80 | 7.41 | 1509 |
| 9 | FLA | +0.17 | +0.09 | +0.08 | 2.73 | 2.59 | 9.34 | 7.94 | 1530 |
| 10 | OTT | +0.16 | +0.01 | +0.15 | 2.68 | 2.49 | 7.57 | 7.69 | 1537 |
| 11 | NJD | +0.13 | +0.05 | +0.08 | 2.71 | 2.56 | 8.82 | 7.31 | 1540 |
| 12 | PIT | +0.12 | +0.08 | +0.05 | 2.80 | 2.56 | 7.56 | 7.80 | 1472 |
| 13 | EDM | +0.10 | +0.01 | +0.08 | 2.49 | 2.58 | 9.52 | 8.13 | 1561 |
| 14 | STL | +0.05 | +0.05 | +0.00 | 2.70 | 2.67 | 7.08 | 8.01 | 1509 |
| 15 | BUF | +0.05 | +0.14 | -0.09 | 2.83 | 2.77 | 8.08 | 7.91 | 1520 |
| 16 | LAK | -0.00 | -0.09 | +0.08 | 2.50 | 2.59 | 8.35 | 7.64 | 1487 |
| 17 | MTL | -0.02 | +0.01 | -0.03 | 2.78 | 2.73 | 7.61 | 8.10 | 1516 |
| 18 | TOR | -0.05 | -0.05 | +0.00 | 2.60 | 2.65 | 8.18 | 8.24 | 1439 |
| 19 | BOS | -0.05 | -0.01 | -0.04 | 2.60 | 2.73 | 7.34 | 8.13 | 1503 |
| 20 | NYR | -0.07 | -0.05 | -0.01 | 2.56 | 2.70 | 8.56 | 8.00 | 1489 |
| 21 | PHI | -0.12 | -0.16 | +0.04 | 2.49 | 2.62 | 7.60 | 7.22 | 1476 |
| 22 | NSH | -0.12 | +0.01 | -0.14 | 2.75 | 2.85 | 7.97 | 7.09 | 1511 |
| 23 | DET | -0.13 | -0.12 | -0.02 | 2.58 | 2.67 | 8.54 | 8.08 | 1474 |
| 24 | NYI | -0.16 | -0.07 | -0.09 | 2.66 | 2.81 | 7.23 | 8.85 | 1486 |
| 25 | WPG | -0.20 | -0.08 | -0.11 | 2.57 | 2.83 | 7.87 | 8.84 | 1491 |
| 26 | CBJ | -0.22 | -0.03 | -0.18 | 2.66 | 2.88 | 7.18 | 7.93 | 1489 |
| 27 | ANA | -0.27 | +0.02 | -0.29 | 2.69 | 2.97 | 7.37 | 7.83 | 1479 |
| 28 | SEA | -0.37 | -0.17 | -0.20 | 2.28 | 2.90 | 6.89 | 7.90 | 1456 |
| 29 | CGY | -0.39 | -0.09 | -0.30 | 2.66 | 3.04 | 6.58 | 7.79 | 1444 |
| 30 | CHI | -0.43 | -0.28 | -0.15 | 2.26 | 2.80 | 7.04 | 7.98 | 1423 |
| 31 | SJS | -0.44 | -0.19 | -0.25 | 2.36 | 2.91 | 7.32 | 9.41 | 1463 |
| 32 | VAN | -0.71 | -0.30 | -0.41 | 2.18 | 3.11 | 7.20 | 8.18 | 1378 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 58% | +0.53 | +0.22 |
| WSH | Logan Thompson | 90% | +0.32 | +0.14 |
| OTT | Linus Ullmark | 77% | +0.28 | +0.12 |
| EDM | Devon Levi | 68% | +0.26 | +0.11 |
| STL | Joel Hofer | 76% | +0.25 | +0.10 |
| MTL | Jacob Fowler | 55% | +0.21 | +0.09 |
| TBL | Andrei Vasilevskiy | 63% | +0.20 | +0.08 |
| NJD | Connor Hellebuyck | 74% | +0.16 | +0.07 |
| DAL | Jake Oettinger | 77% | +0.14 | +0.06 |
| CBJ | Jet Greaves | 56% | +0.10 | +0.04 |
| TOR | Anthony Stolarz | 56% | +0.08 | +0.04 |
| CAR | Pyotr Kochetkov | 58% | +0.08 | +0.03 |
| BOS | Jeremy Swayman | 56% | +0.06 | +0.03 |
| LAK | Anton Forsberg | 53% | +0.01 | +0.00 |
| WPG | Stuart Skinner | 73% | +0.01 | +0.00 |
| MIN | Jesper Wallstedt | 72% | +0.01 | +0.00 |
| BUF | Ukko-Pekka Luukkonen | 47% | -0.01 | -0.00 |
| COL | Scott Wedgewood | 48% | -0.01 | -0.00 |
| NYR | Joonas Korpisalo | 51% | -0.05 | -0.02 |
| FLA | Jacob Markstrom | 71% | -0.08 | -0.04 |
| CHI | Spencer Knight | 71% | -0.09 | -0.04 |
| PHI | Joseph Woll | 66% | -0.11 | -0.05 |
| CGY | Dustin Wolf | 63% | -0.12 | -0.05 |
| NSH | Juuse Saros | 73% | -0.14 | -0.06 |
| DET | Daniil Tarasov | 37% | -0.15 | -0.06 |
| UTA | Karel Vejmelka | 76% | -0.16 | -0.07 |
| SEA | Philipp Grubauer | 49% | -0.18 | -0.08 |
| ANA | Ville Husso | 46% | -0.19 | -0.08 |
| VGK | Adin Hill | 53% | -0.20 | -0.08 |
| SJS | Yaroslav Askarov | 51% | -0.22 | -0.09 |
| VAN | Leevi Meriläinen | 68% | -0.35 | -0.15 |
| PIT | Arturs Silovs | 50% | -0.46 | -0.19 |

## Current model fit

- Fitted on 6233 games from 2022-23 to 2026-27.
- Home ice: +2.5% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.4% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 75% on the betting line wherever there is one (fitted on 506 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
