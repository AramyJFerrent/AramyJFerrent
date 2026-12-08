# NHL score predictions

Updated Tue Dec 08, 2026 12:18 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 8

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | VGK @ MTL | VGK 3, MTL 2 | VGK 51% | VGK -105 / MTL +105 | 3.1 – 3.1 | 1–6 / 1–5 | 23% | VGK -1.5 30% | 6.2 / 6.5 (over 45%) | Adin Hill (expected) / Jacob Fowler (expected) | VGK -112 / MTL -108 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | ANA @ OTT | ANA 3, OTT 4 | OTT 65% | ANA +185 / OTT -185 | 2.7 – 3.7 | 1–5 / 1–6 | 20% | OTT -1.5 44% | 6.4 / 6.5 (over 49%) | Lukas Dostal (expected) / Linus Ullmark (expected) | ANA +160 / OTT -192 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BOS @ FLA | BOS 2, FLA 3 | FLA 57% | BOS +130 / FLA -130 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | FLA -1.5 36% | 6.1 / 5.5 (over 54%) | Jeremy Swayman (expected) / Jacob Markstrom (expected) | BOS +130 / FLA -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NYR @ CAR | NYR 3, CAR 4 | CAR 73% | NYR +275 / CAR -275 | 2.4 – 3.9 | 0–5 / 2–6 | 18% | CAR -1.5 53% | 6.3 / 6.5 (over 46%) | Dylan Garand (expected) / Pyotr Kochetkov (expected) | NYR +250 / CAR -310 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | PHI @ WPG | PHI 2, WPG 3 | WPG 57% | PHI +130 / WPG -130 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | WPG -1.5 35% | 6.1 / 5.5 (over 54%) | Joseph Woll (expected) / Stuart Skinner (expected) | PHI +120 / WPG -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | CHI @ PIT | CHI 3, PIT 4 | PIT 64% | CHI +180 / PIT -180 | 2.7 – 3.6 | 1–5 / 1–6 | 20% | PIT -1.5 43% | 6.4 / 6.5 (over 47%) | Spencer Knight (expected) / Arturs Silovs (expected) | CHI +170 / PIT -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | COL @ STL | COL 4, STL 3 | COL 51% | COL -105 / STL +105 | 3.2 – 3.1 | 1–6 / 1–5 | 22% | COL -1.5 31% | 6.3 / 6.5 (over 48%) | Scott Wedgewood (expected) / Joel Hofer (expected) | COL -110 / STL -110 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | NSH @ CGY | NSH 4, CGY 3 | NSH 56% | NSH -125 / CGY +125 | 3.3 – 3.0 | 1–6 / 1–5 | 23% | NSH -1.5 34% | 6.3 / 5.5 (over 57%) | Juuse Saros (expected) / Dustin Wolf (expected) | NSH -142 / CGY +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | EDM @ MIN | EDM 2, MIN 3 | MIN 61% | EDM +155 / MIN -155 | 2.7 – 3.4 | 1–5 / 1–6 | 21% | MIN -1.5 39% | 6.1 / 6.5 (over 43%) | Devon Levi (expected) / Jesper Wallstedt (expected) | EDM +136 / MIN -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | SEA @ SJS | SEA 3, SJS 4 | SJS 52% | SEA +110 / SJS -110 | 3.2 – 3.4 | 1–6 / 1–6 | 22% | SJS -1.5 32% | 6.6 / 6.5 (over 51%) | Nikke Kokko (expected) / Yaroslav Askarov (expected) | SEA +114 / SJS -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Wednesday, December 9

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | DET @ NJD | DET 2, NJD 3 | NJD 62% | DET +165 / NJD -165 | 2.6 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 40% | 6.1 | John Gibson (expected) / Connor Hellebuyck (expected) | – | no line yet (model fair NJD -1.5 +150 / DET +1.5 -150) | no line yet | no line yet |
| 7:30 PM | TOR @ DAL | TOR 2, DAL 3 | DAL 61% | TOR +155 / DAL -155 | 2.6 – 3.3 | 1–5 / 1–6 | 23% | DAL -1.5 38% | 5.9 | Anthony Stolarz (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +160 / TOR +1.5 -160) | no line yet | no line yet |
| 9:30 PM | SJS @ LAK | SJS 2, LAK 3 | LAK 69% | SJS +220 / LAK -220 | 2.5 – 3.7 | 1–5 / 1–6 | 20% | LAK -1.5 47% | 6.2 | Alex Nedeljkovic (expected) / Darcy Kuemper (expected) | – | no line yet (model fair LAK -1.5 +115 / SJS +1.5 -115) | no line yet | no line yet |

\* price not posted; assumed -110.

## Thursday, December 10

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | EDM @ BUF | EDM 4, BUF 3 | EDM 50% | EDM -100 / BUF +100 | 3.3 – 3.3 | 1–6 / 1–6 | 22% | EDM -1.5 30% | 6.5 | Devon Levi (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF +1.5 -230 / EDM -1.5 +230) | no line yet | no line yet |
| 7:00 PM | ANA @ MTL | ANA 3, MTL 4 | MTL 62% | ANA +165 / MTL -165 | 3.0 – 3.8 | 1–5 / 1–6 | 20% | MTL -1.5 41% | 6.7 | Lukas Dostal (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +145 / ANA +1.5 -145) | no line yet | no line yet |
| 7:00 PM | VGK @ OTT | VGK 2, OTT 3 | OTT 54% | VGK +120 / OTT -120 | 2.8 – 3.1 | 1–5 / 1–5 | 22% | OTT -1.5 33% | 5.9 | Carter Hart (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +205 / VGK +1.5 -205) | no line yet | no line yet |
| 7:00 PM | BOS @ TBL | BOS 2, TBL 3 | TBL 58% | BOS +140 / TBL -140 | 2.8 – 3.3 | 1–5 / 1–6 | 21% | TBL -1.5 37% | 6.0 | Jeremy Swayman (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +170 / BOS +1.5 -170) | no line yet | no line yet |
| 7:00 PM | PIT @ FLA | PIT 3, FLA 4 | FLA 55% | PIT +120 / FLA -120 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | FLA -1.5 34% | 6.4 | Arturs Silovs (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +190 / PIT +1.5 -190) | no line yet | no line yet |
| 7:00 PM | CGY @ NYI | CGY 3, NYI 4 | NYI 57% | CGY +135 / NYI -135 | 2.9 – 3.4 | 1–5 / 1–6 | 22% | NYI -1.5 36% | 6.3 | Devin Cooley (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI -1.5 +180 / CGY +1.5 -180) | no line yet | no line yet |
| 7:00 PM | MIN @ CBJ | MIN 3, CBJ 2 | MIN 62% | MIN -160 / CBJ +160 | 3.4 – 2.7 | 1–6 / 1–5 | 22% | MIN -1.5 39% | 6.1 | Jesper Wallstedt (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -160 / MIN -1.5 +160) | no line yet | no line yet |
| 7:00 PM | CHI @ WPG | CHI 2, WPG 3 | WPG 63% | CHI +170 / WPG -170 | 2.7 – 3.5 | 1–5 / 1–6 | 21% | WPG -1.5 41% | 6.2 | Spencer Knight (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG -1.5 +145 / CHI +1.5 -145) | no line yet | no line yet |
| 9:00 PM | STL @ UTA | STL 3, UTA 4 | UTA 55% | STL +125 / UTA -125 | 3.0 – 3.3 | 1–5 / 1–6 | 21% | UTA -1.5 34% | 6.3 | Joel Hofer (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA -1.5 +195 / STL +1.5 -195) | no line yet | no line yet |
| 9:00 PM | NSH @ VAN | NSH 4, VAN 3 | NSH 69% | NSH -225 / VAN +225 | 4.0 – 2.7 | 2–6 / 1–5 | 19% | NSH -1.5 48% | 6.7 | Juuse Saros (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -105 / NSH -1.5 +105) | no line yet | no line yet |
| 9:30 PM | WSH @ SEA | WSH 4, SEA 3 | WSH 62% | WSH -165 / SEA +165 | 3.7 – 2.9 | 1–6 / 1–5 | 20% | WSH -1.5 41% | 6.5 | Logan Thompson (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA +1.5 -145 / WSH -1.5 +145) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 481 | 0.6571 | 0.2324 | 63.2% | 1.38 | 1.87 | 89.5% |
| Model only (before blending) | 481 | 0.6593 | 0.2336 | 61.1% | – | – | – |
| Elo | 481 | 0.6704 | 0.2388 | 58.8% | – | – | – |
| Final prediction, games with a line | 347 | 0.6607 | 0.2341 | 62.5% | 1.37 | 1.92 | 89.5% |
| Model only, games with a line | 347 | 0.6638 | 0.2357 | 59.7% | – | – | – |
| Betting market (de-vigged moneyline) | 347 | 0.6590 | 0.2333 | 62.5% | – | 1.90 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 20.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 49 of 73 games (67%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, December 6

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| SJS @ PIT | 3–4 | 2–3 (OT) | 58% | yes | Yaroslav Askarov / Sergei Murashov |
| NSH @ STL | 3–4 | 4–5 (OT) | 55% | yes | Justus Annunen / Jordan Binnington |
| OTT @ MTL | 2–3 | 2–1 | 48% | yes | Samuel Ersson / Jakub Dobes |
| EDM @ CHI | 3–2 | 4–2 | 64% | yes | Devon Levi / Spencer Knight |
| WPG @ ANA | 3–4 | 3–4 | 54% | yes | Stuart Skinner / Lukas Dostal |
| BUF @ SEA | 4–3 | 3–5 | 42% | yes | Ukko-Pekka Luukkonen / Nikke Kokko |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.77 | +0.54 | +0.23 | 3.52 | 2.44 | 8.56 | 6.94 | 1607 |
| 2 | TBL | +0.44 | +0.18 | +0.26 | 2.93 | 2.34 | 8.00 | 7.55 | 1537 |
| 3 | COL | +0.38 | +0.30 | +0.08 | 2.99 | 2.63 | 7.73 | 8.07 | 1580 |
| 4 | MIN | +0.34 | +0.08 | +0.26 | 2.75 | 2.38 | 8.43 | 7.82 | 1569 |
| 5 | VGK | +0.33 | +0.08 | +0.25 | 2.70 | 2.37 | 9.28 | 7.55 | 1533 |
| 6 | UTA | +0.33 | +0.21 | +0.12 | 3.10 | 2.45 | 8.14 | 8.62 | 1492 |
| 7 | OTT | +0.29 | +0.05 | +0.23 | 2.82 | 2.38 | 7.67 | 8.06 | 1536 |
| 8 | NJD | +0.22 | +0.06 | +0.16 | 2.76 | 2.45 | 9.10 | 7.56 | 1548 |
| 9 | WSH | +0.22 | +0.21 | +0.00 | 3.00 | 2.65 | 7.93 | 7.79 | 1511 |
| 10 | DAL | +0.18 | -0.05 | +0.23 | 2.57 | 2.41 | 9.46 | 7.16 | 1534 |
| 11 | PIT | +0.17 | +0.13 | +0.04 | 2.94 | 2.57 | 7.98 | 7.86 | 1473 |
| 12 | FLA | +0.07 | -0.03 | +0.10 | 2.52 | 2.58 | 9.23 | 7.60 | 1516 |
| 13 | EDM | +0.05 | +0.01 | +0.03 | 2.44 | 2.63 | 9.50 | 8.11 | 1539 |
| 14 | LAK | +0.04 | -0.16 | +0.20 | 2.40 | 2.43 | 8.53 | 7.95 | 1480 |
| 15 | NYR | +0.04 | +0.01 | +0.02 | 2.70 | 2.68 | 8.67 | 7.77 | 1495 |
| 16 | STL | +0.03 | +0.06 | -0.03 | 2.74 | 2.73 | 7.19 | 8.16 | 1512 |
| 17 | MTL | +0.03 | +0.03 | -0.00 | 2.88 | 2.70 | 7.62 | 8.44 | 1513 |
| 18 | BOS | +0.01 | +0.03 | -0.02 | 2.68 | 2.73 | 7.50 | 8.01 | 1520 |
| 19 | BUF | +0.01 | +0.11 | -0.10 | 2.74 | 2.78 | 8.16 | 8.37 | 1512 |
| 20 | NSH | -0.07 | +0.00 | -0.07 | 2.74 | 2.78 | 7.85 | 7.44 | 1505 |
| 21 | TOR | -0.10 | -0.07 | -0.03 | 2.46 | 2.69 | 8.55 | 8.48 | 1457 |
| 22 | DET | -0.15 | -0.11 | -0.04 | 2.65 | 2.70 | 8.70 | 8.43 | 1463 |
| 23 | WPG | -0.15 | -0.11 | -0.04 | 2.47 | 2.75 | 8.21 | 8.90 | 1487 |
| 24 | CBJ | -0.16 | -0.07 | -0.09 | 2.63 | 2.78 | 7.49 | 8.41 | 1485 |
| 25 | PHI | -0.18 | -0.20 | +0.02 | 2.43 | 2.63 | 7.94 | 7.47 | 1466 |
| 26 | NYI | -0.24 | -0.08 | -0.17 | 2.63 | 2.92 | 7.14 | 8.74 | 1488 |
| 27 | ANA | -0.29 | +0.04 | -0.33 | 2.69 | 3.00 | 7.72 | 7.99 | 1480 |
| 28 | CGY | -0.32 | -0.11 | -0.21 | 2.64 | 2.92 | 6.86 | 7.81 | 1446 |
| 29 | SEA | -0.39 | -0.19 | -0.21 | 2.28 | 2.91 | 7.04 | 8.38 | 1471 |
| 30 | SJS | -0.57 | -0.20 | -0.38 | 2.43 | 3.03 | 7.32 | 9.64 | 1436 |
| 31 | CHI | -0.59 | -0.31 | -0.28 | 2.19 | 2.96 | 7.06 | 8.21 | 1431 |
| 32 | VAN | -0.78 | -0.29 | -0.48 | 2.16 | 3.16 | 7.40 | 8.70 | 1380 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 68% | +0.47 | +0.20 |
| MTL | Jacob Fowler | 63% | +0.30 | +0.13 |
| WSH | Logan Thompson | 76% | +0.28 | +0.12 |
| BOS | Jeremy Swayman | 76% | +0.26 | +0.11 |
| STL | Joel Hofer | 68% | +0.25 | +0.10 |
| COL | Mackenzie Blackwood | 58% | +0.24 | +0.10 |
| OTT | Linus Ullmark | 60% | +0.19 | +0.08 |
| MIN | Jesper Wallstedt | 75% | +0.19 | +0.08 |
| TBL | Andrei Vasilevskiy | 75% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 74% | +0.17 | +0.07 |
| NJD | Connor Hellebuyck | 62% | +0.15 | +0.06 |
| TOR | Anthony Stolarz | 57% | +0.07 | +0.03 |
| CHI | Spencer Knight | 75% | +0.06 | +0.03 |
| EDM | Devon Levi | 64% | +0.05 | +0.02 |
| CAR | Pyotr Kochetkov | 56% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 67% | +0.01 | +0.01 |
| NYR | Dylan Garand | 53% | -0.03 | -0.01 |
| BUF | Ukko-Pekka Luukkonen | 56% | -0.08 | -0.03 |
| NSH | Juuse Saros | 69% | -0.09 | -0.04 |
| CBJ | Cam Talbot | 62% | -0.11 | -0.04 |
| VGK | Carter Hart | 56% | -0.13 | -0.06 |
| PHI | Joseph Woll | 57% | -0.15 | -0.06 |
| SJS | Yaroslav Askarov | 63% | -0.18 | -0.08 |
| FLA | Jacob Markstrom | 60% | -0.20 | -0.08 |
| UTA | Karel Vejmelka | 60% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 61% | -0.22 | -0.09 |
| DET | John Gibson | 54% | -0.23 | -0.09 |
| SEA | Joey Daccord | 51% | -0.23 | -0.10 |
| CGY | Dustin Wolf | 51% | -0.27 | -0.12 |
| ANA | Lukas Dostal | 49% | -0.37 | -0.15 |
| PIT | Arturs Silovs | 57% | -0.42 | -0.18 |
| VAN | Leevi Meriläinen | 66% | -0.49 | -0.21 |

## Current model fit

- Fitted on 6073 games from 2022-23 to 2026-27.
- Home ice: +2.7% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.1% goals scored, +3.0% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 69% on the betting line wherever there is one (fitted on 347 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
