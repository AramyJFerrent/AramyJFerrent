# NHL score predictions

Updated Mon Nov 30, 2026 11:03 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CGY @ DET | CGY 2, DET 3 | DET 57% | CGY +135 / DET -135 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | DET -1.5 36% | 6.1 / 5.5 (over 55%) | Dustin Wolf (expected) / Daniil Tarasov (confirmed) | CGY +136 / DET -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | FLA @ NYI | FLA 3, NYI 2 | FLA 52% | FLA -110 / NYI +110 | 3.1 – 3.0 | 1–5 / 1–5 | 23% | FLA -1.5 31% | 6.0 / 5.5 (over 53%) | Jacob Markstrom (expected) / Ilya Sorokin (expected) | FLA -135 / NYI +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | VAN @ WSH | VAN 3, WSH 4 | WSH 75% | VAN +300 / WSH -300 | 2.5 – 4.3 | 1–5 / 2–7 | 17% | WSH -1.5 56% | 6.8 / 6.5 (over 55%) | Leevi Meriläinen (expected) / Logan Thompson (expected) | VAN +260 / WSH -325 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | SJS @ NJD | SJS 3, NJD 4 | NJD 70% | SJS +240 / NJD -240 | 2.6 – 4.0 | 1–5 / 2–7 | 19% | NJD -1.5 50% | 6.6 / 6.5 (over 51%) | Yaroslav Askarov (expected) / Connor Hellebuyck (expected) | SJS +215 / NJD -265 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | COL @ BOS | COL 4, BOS 3 | COL 51% | COL -105 / BOS +105 | 3.1 – 3.1 | 1–5 / 1–5 | 22% | COL -1.5 30% | 6.2 / 6.5 (over 46%) | Mackenzie Blackwood (expected) / Jeremy Swayman (expected) | COL -118 / BOS -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | BUF @ EDM | BUF 3, EDM 4 | EDM 56% | BUF +125 / EDM -125 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | EDM -1.5 35% | 6.3 / 6.5 (over 47%) | Alex Lyon (expected) / Devon Levi (confirmed) | BUF +124 / EDM -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:40 PM | DAL @ SEA | DAL 3, SEA 2 | DAL 58% | DAL -140 / SEA +140 | 3.3 – 2.7 | 1–6 / 1–5 | 22% | DAL -1.5 36% | 6.0 / 5.5 (over 52%) | Jake Oettinger (expected) / Joey Daccord (expected) | DAL -170 / SEA +142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | MIN @ ANA | MIN 4, ANA 3 | MIN 61% | MIN -160 / ANA +160 | 3.6 – 2.8 | 1–6 / 1–5 | 20% | MIN -1.5 40% | 6.4 / 6.5 (over 48%) | Jesper Wallstedt (expected) / Lukas Dostal (expected) | MIN -155 / ANA +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VGK @ LAK | VGK 3, LAK 2 | VGK 52% | VGK -110 / LAK +110 | 3.1 – 3.0 | 1–5 / 1–5 | 23% | VGK -1.5 31% | 6.1 / 6.5 (over 43%) | Carter Hart (expected) / Darcy Kuemper (expected) | VGK -125 / LAK +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | TBL @ MTL | TBL 4, MTL 3 | TBL 56% | TBL -130 / MTL +130 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | TBL -1.5 36% | 6.3 | Andrei Vasilevskiy (expected) / Jakub Dobes (expected) | – | no line yet (model fair MTL +1.5 -180 / TBL -1.5 +180) | no line yet | no line yet |
| 8:00 PM | PIT @ STL | PIT 3, STL 4 | STL 55% | PIT +125 / STL -125 | 3.0 – 3.3 | 1–5 / 1–6 | 21% | STL -1.5 34% | 6.4 | Arturs Silovs (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +190 / PIT +1.5 -190) | no line yet | no line yet |
| 9:30 PM | WPG @ UTA | WPG 3, UTA 4 | UTA 61% | WPG +155 / UTA -155 | 2.9 – 3.6 | 1–5 / 1–6 | 21% | UTA -1.5 40% | 6.5 | Stuart Skinner (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA -1.5 +155 / WPG +1.5 -155) | no line yet | no line yet |

\* price not posted; assumed -110.

## Thursday, December 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ TOR | FLA 3, TOR 2 | FLA 56% | FLA -125 / TOR +125 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | FLA -1.5 34% | 6.2 | Jacob Markstrom (expected) / Sergei Bobrovsky (expected) | – | no line yet (model fair TOR +1.5 -195 / FLA -1.5 +195) | no line yet | no line yet |
| 7:00 PM | NJD @ OTT | NJD 2, OTT 3 | OTT 53% | NJD +115 / OTT -115 | 2.9 – 3.1 | 1–5 / 1–5 | 24% | OTT -1.5 31% | 5.9 | Connor Hellebuyck (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +220 / NJD +1.5 -220) | no line yet | no line yet |
| 7:00 PM | COL @ DET | COL 4, DET 3 | COL 57% | COL -135 / DET +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | COL -1.5 36% | 6.3 | Mackenzie Blackwood (expected) / Daniil Tarasov (expected) | – | no line yet (model fair DET +1.5 -175 / COL -1.5 +175) | no line yet | no line yet |
| 7:00 PM | SJS @ NYR | SJS 3, NYR 4 | NYR 65% | SJS +185 / NYR -185 | 2.8 – 3.8 | 1–5 / 1–6 | 20% | NYR -1.5 44% | 6.5 | Yaroslav Askarov (expected) / Dylan Garand (expected) | – | no line yet (model fair NYR -1.5 +125 / SJS +1.5 -125) | no line yet | no line yet |
| 7:00 PM | CBJ @ CAR | CBJ 3, CAR 4 | CAR 75% | CBJ +295 / CAR -295 | 2.5 – 4.2 | 1–5 / 2–7 | 18% | CAR -1.5 55% | 6.7 | Cam Talbot (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -120 / CBJ +1.5 +120) | no line yet | no line yet |
| 7:30 PM | NYI @ PHI | NYI 3, PHI 2 | NYI 54% | NYI -115 / PHI +115 | 3.1 – 2.8 | 1–5 / 1–5 | 23% | NYI -1.5 32% | 5.9 | Ilya Sorokin (expected) / Dan Vladar (expected) | – | no line yet (model fair PHI +1.5 -215 / NYI -1.5 +215) | no line yet | no line yet |
| 8:00 PM | CHI @ NSH | CHI 3, NSH 4 | NSH 63% | CHI +170 / NSH -170 | 2.7 – 3.6 | 1–5 / 1–6 | 21% | NSH -1.5 42% | 6.4 | Spencer Knight (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +140 / CHI +1.5 -140) | no line yet | no line yet |
| 8:00 PM | BUF @ CGY | BUF 4, CGY 3 | BUF 52% | BUF -110 / CGY +110 | 3.3 – 3.2 | 1–6 / 1–6 | 22% | BUF -1.5 31% | 6.5 | Ukko-Pekka Luukkonen (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY +1.5 -220 / BUF -1.5 +220) | no line yet | no line yet |
| 8:00 PM | WSH @ EDM | WSH 4, EDM 3 | WSH 52% | WSH -105 / EDM +105 | 3.3 – 3.2 | 1–6 / 1–5 | 22% | WSH -1.5 31% | 6.4 | Logan Thompson (expected) / Devon Levi (expected) | – | no line yet (model fair EDM +1.5 -220 / WSH -1.5 +220) | no line yet | no line yet |
| 10:00 PM | DAL @ SEA | DAL 3, SEA 2 | DAL 57% | DAL -135 / SEA +135 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | DAL -1.5 36% | 6.0 | Jake Oettinger (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA +1.5 -180 / DAL -1.5 +180) | no line yet | no line yet |
| 10:00 PM | UTA @ VGK | UTA 3, VGK 4 | VGK 54% | UTA +120 / VGK -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | VGK -1.5 33% | 6.3 | Sebastian Cossa (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +200 / UTA +1.5 -200) | no line yet | no line yet |
| 10:00 PM | MIN @ LAK | MIN 3, LAK 2 | MIN 58% | MIN -135 / LAK +135 | 3.1 – 2.7 | 1–5 / 1–5 | 23% | MIN -1.5 35% | 5.8 | Jesper Wallstedt (expected) / Darcy Kuemper (expected) | – | no line yet (model fair LAK +1.5 -185 / MIN -1.5 +185) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 429 | 0.6616 | 0.2346 | 61.8% | 1.38 | 1.85 | 89.7% |
| Model only (before blending) | 429 | 0.6640 | 0.2358 | 59.9% | – | – | – |
| Elo | 429 | 0.6749 | 0.2410 | 57.6% | – | – | – |
| Final prediction, games with a line | 295 | 0.6679 | 0.2376 | 60.3% | 1.37 | 1.89 | 89.8% |
| Model only, games with a line | 295 | 0.6714 | 0.2394 | 57.6% | – | – | – |
| Betting market (de-vigged moneyline) | 295 | 0.6659 | 0.2366 | 60.7% | – | 1.88 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 21.2%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 14 | 8-6-0 | 15.6 | +4.52 | +29.0% | +5.4% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 45 of 63 games (71%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, November 29

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| MIN @ CHI | 3–2 | 2–3 | 30% | yes | Jesper Wallstedt / Spencer Knight |
| VAN @ BOS | 3–4 | 3–4 (OT) | 74% | yes | Leevi Meriläinen / Michael DiPietro |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.50 | +0.31 | 3.41 | 2.31 | 8.36 | 6.97 | 1604 |
| 2 | TBL | +0.46 | +0.21 | +0.25 | 2.95 | 2.34 | 7.97 | 7.61 | 1540 |
| 3 | UTA | +0.44 | +0.28 | +0.16 | 3.18 | 2.39 | 8.12 | 8.58 | 1498 |
| 4 | MIN | +0.30 | +0.06 | +0.24 | 2.70 | 2.39 | 8.48 | 7.76 | 1561 |
| 5 | OTT | +0.27 | +0.07 | +0.20 | 2.81 | 2.40 | 7.73 | 8.05 | 1532 |
| 6 | COL | +0.26 | +0.23 | +0.03 | 2.83 | 2.68 | 7.78 | 7.94 | 1568 |
| 7 | VGK | +0.24 | +0.05 | +0.19 | 2.62 | 2.43 | 9.35 | 7.23 | 1528 |
| 8 | NJD | +0.20 | +0.06 | +0.14 | 2.78 | 2.44 | 9.17 | 7.61 | 1532 |
| 9 | PIT | +0.18 | +0.13 | +0.05 | 2.93 | 2.55 | 7.78 | 7.96 | 1477 |
| 10 | WSH | +0.18 | +0.21 | -0.04 | 3.01 | 2.68 | 8.01 | 7.92 | 1503 |
| 11 | FLA | +0.13 | -0.04 | +0.17 | 2.50 | 2.46 | 9.20 | 7.66 | 1511 |
| 12 | DAL | +0.11 | -0.08 | +0.19 | 2.50 | 2.45 | 9.53 | 7.20 | 1529 |
| 13 | BUF | +0.08 | +0.10 | -0.03 | 2.74 | 2.66 | 8.04 | 8.29 | 1510 |
| 14 | BOS | +0.07 | +0.04 | +0.03 | 2.72 | 2.65 | 7.48 | 7.95 | 1521 |
| 15 | STL | +0.05 | +0.06 | -0.00 | 2.71 | 2.68 | 7.21 | 8.11 | 1509 |
| 16 | NYR | +0.05 | -0.03 | +0.08 | 2.64 | 2.59 | 8.60 | 7.57 | 1496 |
| 17 | EDM | +0.04 | +0.02 | +0.02 | 2.43 | 2.62 | 9.38 | 8.14 | 1530 |
| 18 | LAK | +0.02 | -0.16 | +0.18 | 2.39 | 2.44 | 8.19 | 7.87 | 1475 |
| 19 | MTL | -0.04 | +0.02 | -0.05 | 2.76 | 2.74 | 7.53 | 8.29 | 1517 |
| 20 | WPG | -0.09 | -0.09 | -0.00 | 2.51 | 2.68 | 8.44 | 9.11 | 1497 |
| 21 | NSH | -0.11 | +0.01 | -0.12 | 2.75 | 2.82 | 7.84 | 7.58 | 1508 |
| 22 | TOR | -0.11 | -0.08 | -0.03 | 2.41 | 2.67 | 8.62 | 8.40 | 1459 |
| 23 | DET | -0.14 | -0.09 | -0.06 | 2.65 | 2.72 | 8.46 | 8.43 | 1477 |
| 24 | CBJ | -0.15 | -0.09 | -0.07 | 2.60 | 2.72 | 7.61 | 8.39 | 1472 |
| 25 | NYI | -0.17 | -0.05 | -0.12 | 2.68 | 2.86 | 7.01 | 8.74 | 1494 |
| 26 | PHI | -0.18 | -0.21 | +0.02 | 2.37 | 2.60 | 7.91 | 7.51 | 1473 |
| 27 | CGY | -0.29 | -0.11 | -0.18 | 2.58 | 2.89 | 6.95 | 7.71 | 1454 |
| 28 | ANA | -0.31 | +0.01 | -0.33 | 2.65 | 2.98 | 7.69 | 8.13 | 1475 |
| 29 | SEA | -0.33 | -0.16 | -0.17 | 2.36 | 2.86 | 7.19 | 8.43 | 1472 |
| 30 | CHI | -0.58 | -0.27 | -0.31 | 2.22 | 2.98 | 7.12 | 8.15 | 1440 |
| 31 | SJS | -0.61 | -0.19 | -0.41 | 2.42 | 3.07 | 7.29 | 9.49 | 1445 |
| 32 | VAN | -0.82 | -0.27 | -0.55 | 2.20 | 3.23 | 7.44 | 8.70 | 1390 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 68% | +0.48 | +0.20 |
| COL | Mackenzie Blackwood | 67% | +0.27 | +0.11 |
| BOS | Jeremy Swayman | 71% | +0.25 | +0.11 |
| MIN | Jesper Wallstedt | 78% | +0.25 | +0.11 |
| WSH | Logan Thompson | 68% | +0.25 | +0.11 |
| MTL | Jacob Fowler | 59% | +0.23 | +0.10 |
| OTT | Linus Ullmark | 55% | +0.20 | +0.09 |
| STL | Joel Hofer | 69% | +0.20 | +0.08 |
| TBL | Andrei Vasilevskiy | 70% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 76% | +0.18 | +0.08 |
| CHI | Spencer Knight | 66% | +0.12 | +0.05 |
| NJD | Connor Hellebuyck | 62% | +0.12 | +0.05 |
| WPG | Stuart Skinner | 65% | +0.06 | +0.02 |
| TOR | Anthony Stolarz | 54% | +0.04 | +0.02 |
| CAR | Pyotr Kochetkov | 63% | +0.01 | +0.00 |
| EDM | Devon Levi | 54% | -0.02 | -0.01 |
| NYR | Dylan Garand | 60% | -0.03 | -0.01 |
| NSH | Juuse Saros | 67% | -0.08 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 57% | -0.14 | -0.06 |
| PHI | Joseph Woll | 54% | -0.14 | -0.06 |
| SJS | Yaroslav Askarov | 58% | -0.16 | -0.07 |
| VGK | Carter Hart | 53% | -0.16 | -0.07 |
| DET | John Gibson | 59% | -0.16 | -0.07 |
| SEA | Joey Daccord | 52% | -0.17 | -0.07 |
| CBJ | Cam Talbot | 60% | -0.17 | -0.07 |
| CGY | Dustin Wolf | 56% | -0.20 | -0.08 |
| LAK | Darcy Kuemper | 60% | -0.20 | -0.08 |
| FLA | Jacob Markstrom | 59% | -0.22 | -0.09 |
| UTA | Karel Vejmelka | 54% | -0.23 | -0.10 |
| ANA | Lukas Dostal | 43% | -0.33 | -0.14 |
| PIT | Arturs Silovs | 60% | -0.39 | -0.16 |
| VAN | Leevi Meriläinen | 75% | -0.41 | -0.17 |

## Current model fit

- Fitted on 6021 games from 2022-23 to 2026-27.
- Home ice: +2.9% goals for the home team relative to the visitor.
- Second night of a back-to-back: -5.9% goals scored, +2.8% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 57% on the betting line wherever there is one (fitted on 295 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
