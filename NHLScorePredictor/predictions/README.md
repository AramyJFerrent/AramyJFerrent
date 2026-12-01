# NHL score predictions

Updated Tue Dec 01, 2026 11:43 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CGY @ DET | CGY 2, DET 3 | DET 59% | CGY +145 / DET -145 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | DET -1.5 37% | 6.1 / 5.5 (over 55%) | Dustin Wolf (expected) / Daniil Tarasov (confirmed) | CGY +136 / DET -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | FLA @ NYI | FLA 3, NYI 2 | FLA 52% | FLA -110 / NYI +110 | 3.1 – 3.0 | 1–5 / 1–5 | 23% | FLA -1.5 30% | 6.0 / 5.5 (over 52%) | Jacob Markstrom (expected) / Ilya Sorokin (confirmed) | FLA -130 / NYI +110 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | VAN @ WSH | VAN 3, WSH 4 | WSH 76% | VAN +310 / WSH -310 | 2.5 – 4.4 | 1–5 / 2–7 | 17% | WSH -1.5 57% | 6.9 / 6.5 (over 56%) | Leevi Meriläinen (expected) / Logan Thompson (confirmed) | VAN +270 / WSH -340 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | SJS @ NJD | SJS 3, NJD 4 | NJD 73% | SJS +265 / NJD -265 | 2.5 – 4.0 | 1–5 / 2–7 | 19% | NJD -1.5 51% | 6.5 / 6.5 (over 50%) | Yaroslav Askarov (expected) / Connor Hellebuyck (confirmed) | SJS +230 / NJD -285 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | COL @ BOS | COL 3, BOS 2 | COL 52% | COL -110 / BOS +110 | 3.1 – 3.0 | 1–5 / 1–5 | 23% | COL -1.5 30% | 6.1 / 5.5 (over 54%) | Mackenzie Blackwood (expected) / Jeremy Swayman (confirmed) | COL -120 / BOS +100 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | BUF @ EDM | BUF 3, EDM 4 | EDM 57% | BUF +130 / EDM -130 | 3.0 – 3.4 | 1–5 / 1–6 | 22% | EDM -1.5 35% | 6.4 / 6.5 (over 48%) | Colten Ellis (confirmed) / Devon Levi (confirmed) | BUF +120 / EDM -142 | no edge | no edge | no edge |
| 9:40 PM | DAL @ SEA | DAL 3, SEA 2 | DAL 59% | DAL -145 / SEA +145 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | DAL -1.5 37% | 6.1 / 5.5 (over 53%) | Jake Oettinger (expected) / Joey Daccord (expected) | DAL -180 / SEA +150 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | MIN @ ANA | MIN 4, ANA 3 | MIN 63% | MIN -170 / ANA +170 | 3.6 – 2.8 | 1–6 / 1–5 | 21% | MIN -1.5 42% | 6.5 / 6.5 (over 50%) | Jesper Wallstedt (expected) / Lukas Dostal (expected) | MIN -162 / ANA +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VGK @ LAK | VGK 3, LAK 2 | VGK 53% | VGK -110 / LAK +110 | 3.1 – 3.0 | 1–6 / 1–5 | 23% | VGK -1.5 32% | 6.1 / 6.5 (over 43%) | Carter Hart (expected) / Darcy Kuemper (expected) | VGK -125 / LAK +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | TBL @ MTL | TBL 3, MTL 2 | TBL 51% | TBL -105 / MTL +105 | 3.1 – 3.0 | 1–6 / 1–5 | 22% | TBL -1.5 31% | 6.2 / 6.5 (over 45%) | Andrei Vasilevskiy (expected) / Jakub Dobes (expected) | TBL +110 / MTL -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | PIT @ STL | PIT 3, STL 4 | STL 54% | PIT +120 / STL -120 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | STL -1.5 34% | 6.4 / 6.5 (over 49%) | Arturs Silovs (expected) / Joel Hofer (expected) | PIT +120 / STL -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | WPG @ UTA | WPG 3, UTA 4 | UTA 55% | WPG +125 / UTA -125 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | UTA -1.5 34% | 6.3 / 6.5 (over 47%) | Stuart Skinner (expected) / Karel Vejmelka (expected) | WPG +114 / UTA -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Thursday, December 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ TOR | FLA 4, TOR 3 | FLA 55% | FLA -120 / TOR +120 | 3.3 – 3.0 | 1–6 / 1–5 | 22% | FLA -1.5 33% | 6.2 | Jacob Markstrom (expected) / Sergei Bobrovsky (expected) | – | no line yet (model fair TOR +1.5 -200 / FLA -1.5 +200) | no line yet | no line yet |
| 7:00 PM | NJD @ OTT | NJD 2, OTT 3 | OTT 54% | NJD +120 / OTT -120 | 2.8 – 3.1 | 1–5 / 1–5 | 24% | OTT -1.5 32% | 5.9 | Connor Hellebuyck (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +215 / NJD +1.5 -215) | no line yet | no line yet |
| 7:00 PM | COL @ DET | COL 3, DET 2 | COL 57% | COL -130 / DET +130 | 3.4 – 2.9 | 1–6 / 1–5 | 22% | COL -1.5 36% | 6.3 | Mackenzie Blackwood (expected) / Daniil Tarasov (expected) | – | no line yet (model fair DET +1.5 -180 / COL -1.5 +180) | no line yet | no line yet |
| 7:00 PM | SJS @ NYR | SJS 3, NYR 4 | NYR 64% | SJS +180 / NYR -180 | 2.8 – 3.8 | 1–5 / 1–6 | 20% | NYR -1.5 44% | 6.6 | Yaroslav Askarov (expected) / Dylan Garand (expected) | – | no line yet (model fair NYR -1.5 +130 / SJS +1.5 -130) | no line yet | no line yet |
| 7:00 PM | CBJ @ CAR | CBJ 3, CAR 4 | CAR 74% | CBJ +285 / CAR -285 | 2.5 – 4.1 | 1–5 / 2–7 | 18% | CAR -1.5 54% | 6.6 | Cam Talbot (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -115 / CBJ +1.5 +115) | no line yet | no line yet |
| 7:30 PM | NYI @ PHI | NYI 3, PHI 2 | NYI 52% | NYI -110 / PHI +110 | 3.0 – 2.9 | 1–5 / 1–5 | 22% | NYI -1.5 31% | 6.0 | Ilya Sorokin (expected) / Dan Vladar (expected) | – | no line yet (model fair PHI +1.5 -225 / NYI -1.5 +225) | no line yet | no line yet |
| 8:00 PM | CHI @ NSH | CHI 3, NSH 4 | NSH 61% | CHI +155 / NSH -155 | 2.8 – 3.6 | 1–5 / 1–6 | 20% | NSH -1.5 40% | 6.4 | Spencer Knight (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +150 / CHI +1.5 -150) | no line yet | no line yet |
| 8:00 PM | BUF @ CGY | BUF 4, CGY 3 | BUF 53% | BUF -115 / CGY +115 | 3.3 – 3.1 | 1–6 / 1–6 | 21% | BUF -1.5 33% | 6.5 | Ukko-Pekka Luukkonen (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY +1.5 -205 / BUF -1.5 +205) | no line yet | no line yet |
| 8:00 PM | WSH @ EDM | WSH 4, EDM 3 | WSH 52% | WSH -110 / EDM +110 | 3.3 – 3.1 | 1–6 / 1–6 | 22% | WSH -1.5 31% | 6.4 | Logan Thompson (expected) / Devon Levi (expected) | – | no line yet (model fair EDM +1.5 -220 / WSH -1.5 +220) | no line yet | no line yet |
| 10:00 PM | DAL @ SEA | DAL 3, SEA 2 | DAL 58% | DAL -135 / SEA +135 | 3.2 – 2.7 | 1–6 / 1–5 | 22% | DAL -1.5 36% | 6.0 | Jake Oettinger (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA +1.5 -175 / DAL -1.5 +175) | no line yet | no line yet |
| 10:00 PM | UTA @ VGK | UTA 2, VGK 3 | VGK 58% | UTA +140 / VGK -140 | 2.8 – 3.3 | 1–5 / 1–6 | 21% | VGK -1.5 37% | 6.1 | Sebastian Cossa (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +170 / UTA +1.5 -170) | no line yet | no line yet |
| 10:00 PM | MIN @ LAK | MIN 3, LAK 2 | MIN 57% | MIN -135 / LAK +135 | 3.1 – 2.6 | 1–5 / 1–5 | 23% | MIN -1.5 35% | 5.7 | Jesper Wallstedt (expected) / Darcy Kuemper (expected) | – | no line yet (model fair LAK +1.5 -190 / MIN -1.5 +190) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 435 | 0.6624 | 0.2349 | 61.8% | 1.38 | 1.85 | 89.7% |
| Model only (before blending) | 435 | 0.6645 | 0.2360 | 60.0% | – | – | – |
| Elo | 435 | 0.6755 | 0.2413 | 57.5% | – | – | – |
| Final prediction, games with a line | 301 | 0.6689 | 0.2380 | 60.5% | 1.37 | 1.89 | 89.7% |
| Model only, games with a line | 301 | 0.6719 | 0.2396 | 57.8% | – | – | – |
| Betting market (de-vigged moneyline) | 301 | 0.6668 | 0.2370 | 60.8% | – | 1.88 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 21.1%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 14 | 8-6-0 | 15.6 | +4.52 | +29.0% | +5.4% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 47 of 65 games (72%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, November 30

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| OTT @ NSH | 3–2 | 3–2 | 55% | yes | Linus Ullmark / Juuse Saros |
| CAR @ NYR | 4–3 | 5–0 | 66% | no | Pyotr Kochetkov / Dylan Garand |
| CBJ @ PIT | 3–4 | 5–3 | 46% | yes | Cam Talbot / Arturs Silovs |
| PHI @ TOR | 2–3 | 2–3 | 54% | yes | Dan Vladar / Anthony Stolarz |
| CHI @ WPG | 2–3 | 3–2 | 28% | yes | Drew Commesso / Stuart Skinner |
| MTL @ UTA | 3–4 | 0–1 (OT) | 54% | no | Jacob Fowler / Karel Vejmelka |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.83 | +0.54 | +0.29 | 3.48 | 2.35 | 8.51 | 6.97 | 1609 |
| 2 | TBL | +0.46 | +0.21 | +0.25 | 2.95 | 2.35 | 7.97 | 7.61 | 1540 |
| 3 | UTA | +0.40 | +0.24 | +0.16 | 3.12 | 2.40 | 8.10 | 8.59 | 1501 |
| 4 | MIN | +0.29 | +0.06 | +0.23 | 2.71 | 2.40 | 8.47 | 7.77 | 1561 |
| 5 | OTT | +0.29 | +0.06 | +0.22 | 2.80 | 2.37 | 7.71 | 7.98 | 1534 |
| 6 | COL | +0.26 | +0.23 | +0.03 | 2.84 | 2.68 | 7.78 | 7.94 | 1568 |
| 7 | VGK | +0.24 | +0.05 | +0.19 | 2.63 | 2.44 | 9.34 | 7.23 | 1528 |
| 8 | NJD | +0.21 | +0.06 | +0.14 | 2.78 | 2.45 | 9.16 | 7.60 | 1532 |
| 9 | PIT | +0.18 | +0.15 | +0.03 | 2.97 | 2.57 | 7.87 | 7.92 | 1472 |
| 10 | WSH | +0.18 | +0.21 | -0.03 | 3.01 | 2.68 | 8.00 | 7.91 | 1503 |
| 11 | FLA | +0.13 | -0.04 | +0.16 | 2.51 | 2.47 | 9.20 | 7.65 | 1511 |
| 12 | DAL | +0.11 | -0.08 | +0.19 | 2.51 | 2.46 | 9.52 | 7.20 | 1529 |
| 13 | BUF | +0.08 | +0.10 | -0.02 | 2.74 | 2.66 | 8.03 | 8.28 | 1510 |
| 14 | BOS | +0.07 | +0.04 | +0.03 | 2.72 | 2.65 | 7.48 | 7.95 | 1521 |
| 15 | STL | +0.05 | +0.06 | -0.00 | 2.71 | 2.68 | 7.20 | 8.11 | 1509 |
| 16 | EDM | +0.04 | +0.02 | +0.02 | 2.43 | 2.62 | 9.37 | 8.13 | 1530 |
| 17 | LAK | +0.02 | -0.16 | +0.18 | 2.40 | 2.44 | 8.19 | 7.86 | 1475 |
| 18 | NYR | +0.01 | -0.02 | +0.03 | 2.69 | 2.66 | 8.59 | 7.73 | 1491 |
| 19 | MTL | +0.00 | +0.00 | +0.00 | 2.76 | 2.67 | 7.54 | 8.28 | 1514 |
| 20 | WPG | -0.08 | -0.10 | +0.02 | 2.50 | 2.65 | 8.37 | 9.00 | 1494 |
| 21 | NSH | -0.12 | -0.00 | -0.11 | 2.72 | 2.81 | 7.77 | 7.55 | 1505 |
| 22 | TOR | -0.13 | -0.07 | -0.06 | 2.44 | 2.72 | 8.60 | 8.33 | 1461 |
| 23 | DET | -0.14 | -0.08 | -0.06 | 2.65 | 2.73 | 8.46 | 8.43 | 1477 |
| 24 | CBJ | -0.16 | -0.08 | -0.09 | 2.62 | 2.75 | 7.57 | 8.48 | 1477 |
| 25 | NYI | -0.17 | -0.05 | -0.12 | 2.68 | 2.85 | 7.01 | 8.74 | 1494 |
| 26 | PHI | -0.18 | -0.19 | +0.01 | 2.41 | 2.63 | 7.84 | 7.50 | 1471 |
| 27 | CGY | -0.29 | -0.11 | -0.18 | 2.58 | 2.89 | 6.94 | 7.71 | 1454 |
| 28 | ANA | -0.31 | +0.01 | -0.32 | 2.66 | 2.99 | 7.69 | 8.13 | 1475 |
| 29 | SEA | -0.33 | -0.16 | -0.17 | 2.36 | 2.86 | 7.19 | 8.42 | 1472 |
| 30 | CHI | -0.57 | -0.28 | -0.29 | 2.19 | 2.96 | 7.02 | 8.08 | 1444 |
| 31 | SJS | -0.60 | -0.19 | -0.41 | 2.42 | 3.08 | 7.29 | 9.48 | 1445 |
| 32 | VAN | -0.82 | -0.27 | -0.55 | 2.20 | 3.22 | 7.44 | 8.69 | 1390 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 68% | +0.48 | +0.20 |
| COL | Mackenzie Blackwood | 67% | +0.27 | +0.11 |
| BOS | Jeremy Swayman | 71% | +0.25 | +0.11 |
| WSH | Logan Thompson | 68% | +0.25 | +0.11 |
| MIN | Jesper Wallstedt | 78% | +0.25 | +0.10 |
| MTL | Jacob Fowler | 63% | +0.25 | +0.10 |
| OTT | Linus Ullmark | 59% | +0.20 | +0.08 |
| STL | Joel Hofer | 69% | +0.20 | +0.08 |
| TBL | Andrei Vasilevskiy | 70% | +0.18 | +0.08 |
| DAL | Jake Oettinger | 76% | +0.18 | +0.08 |
| CHI | Spencer Knight | 77% | +0.12 | +0.05 |
| NJD | Connor Hellebuyck | 62% | +0.12 | +0.05 |
| TOR | Anthony Stolarz | 58% | +0.06 | +0.03 |
| WPG | Stuart Skinner | 68% | +0.02 | +0.01 |
| CAR | Pyotr Kochetkov | 57% | +0.01 | +0.00 |
| EDM | Devon Levi | 54% | -0.03 | -0.01 |
| NYR | Dylan Garand | 54% | -0.03 | -0.01 |
| NSH | Juuse Saros | 70% | -0.10 | -0.04 |
| PHI | Dan Vladar | 51% | -0.10 | -0.04 |
| CBJ | Cam Talbot | 64% | -0.14 | -0.06 |
| BUF | Ukko-Pekka Luukkonen | 57% | -0.14 | -0.06 |
| SJS | Yaroslav Askarov | 58% | -0.16 | -0.07 |
| VGK | Carter Hart | 53% | -0.16 | -0.07 |
| DET | John Gibson | 59% | -0.17 | -0.07 |
| SEA | Joey Daccord | 52% | -0.17 | -0.07 |
| UTA | Karel Vejmelka | 58% | -0.18 | -0.08 |
| LAK | Darcy Kuemper | 60% | -0.20 | -0.09 |
| CGY | Dustin Wolf | 56% | -0.20 | -0.09 |
| FLA | Jacob Markstrom | 59% | -0.23 | -0.09 |
| ANA | Lukas Dostal | 43% | -0.33 | -0.14 |
| PIT | Arturs Silovs | 55% | -0.39 | -0.16 |
| VAN | Leevi Meriläinen | 75% | -0.42 | -0.18 |

## Current model fit

- Fitted on 6027 games from 2022-23 to 2026-27.
- Home ice: +2.9% goals for the home team relative to the visitor.
- Second night of a back-to-back: -5.8% goals scored, +2.8% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 55% on the betting line wherever there is one (fitted on 301 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
