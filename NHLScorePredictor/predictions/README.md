# NHL score predictions

Updated Thu Dec 03, 2026 11:00 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Thursday, December 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ TOR | FLA 4, TOR 3 | FLA 57% | FLA -135 / TOR +135 | 3.4 – 2.9 | 1–6 / 1–5 | 22% | FLA -1.5 35% | 6.3 / 6.5 (over 47%) | Jacob Markstrom (expected) / Sergei Bobrovsky (confirmed) | FLA -155 / TOR +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NJD @ OTT | NJD 2, OTT 3 | OTT 54% | NJD +115 / OTT -115 | 2.9 – 3.1 | 1–5 / 1–5 | 22% | OTT -1.5 32% | 6.0 / 5.5 (over 53%) | Connor Hellebuyck (expected) / Linus Ullmark (expected) | NJD +114 / OTT -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | COL @ DET | COL 4, DET 3 | COL 59% | COL -145 / DET +145 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | COL -1.5 38% | 6.2 / 5.5 (over 56%) | Mackenzie Blackwood (expected) / Daniil Tarasov (expected) | COL -148 / DET +124 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | SJS @ NYR | SJS 3, NYR 4 | NYR 63% | SJS +175 / NYR -175 | 2.8 – 3.7 | 1–5 / 1–6 | 21% | NYR -1.5 42% | 6.5 / 6.5 (over 50%) | Yaroslav Askarov (expected) / Dylan Garand (confirmed) | SJS +145 / NYR -175 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CBJ @ CAR | CBJ 3, CAR 4 | CAR 72% | CBJ +260 / CAR -260 | 2.4 – 3.9 | 1–5 / 2–6 | 19% | CAR -1.5 51% | 6.4 / 6.5 (over 48%) | Cam Talbot (expected) / Pyotr Kochetkov (expected) | CBJ +250 / CAR -310 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | NYI @ PHI | NYI 3, PHI 2 | NYI 50% | NYI -100 / PHI +100 | 3.0 – 3.0 | 1–5 / 1–5 | 22% | NYI -1.5 29% | 6.1 / 5.5 (over 54%) | Ilya Sorokin (expected) / Joseph Woll (confirmed) | NYI -108 / PHI -112 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CHI @ NSH | CHI 3, NSH 4 | NSH 65% | CHI +185 / NSH -185 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | NSH -1.5 43% | 6.2 / 5.5 (over 57%) | Spencer Knight (expected) / Juuse Saros (expected) | CHI +180 / NSH -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | BUF @ CGY | BUF 4, CGY 3 | BUF 57% | BUF -135 / CGY +135 | 3.4 – 3.0 | 1–6 / 1–5 | 22% | BUF -1.5 36% | 6.4 / 6.5 (over 48%) | Ukko-Pekka Luukkonen (expected) / Dustin Wolf (expected) | BUF -155 / CGY +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | WSH @ EDM | WSH 3, EDM 4 | EDM 52% | WSH +110 / EDM -110 | 3.2 – 3.3 | 1–6 / 1–6 | 22% | EDM -1.5 31% | 6.5 / 6.5 (over 50%) | Logan Thompson (expected) / Devon Levi (expected) | WSH -102 / EDM -118 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | DAL @ SEA | DAL 3, SEA 2 | DAL 64% | DAL -175 / SEA +175 | 3.4 – 2.6 | 1–6 / 1–5 | 22% | DAL -1.5 41% | 5.9 / 5.5 (over 52%) | Jake Oettinger (expected) / Joey Daccord (expected) | DAL -205 / SEA +170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | UTA @ VGK | UTA 3, VGK 4 | VGK 61% | UTA +155 / VGK -155 | 2.9 – 3.6 | 1–5 / 1–6 | 21% | VGK -1.5 39% | 6.4 / 6.5 (over 49%) | Sebastian Cossa (expected) / Carter Hart (expected) | UTA +154 / VGK -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | MIN @ LAK | MIN 3, LAK 2 | MIN 58% | MIN -140 / LAK +140 | 3.3 – 2.7 | 1–6 / 1–5 | 23% | MIN -1.5 36% | 6.0 / 5.5 (over 52%) | Jesper Wallstedt (expected) / Darcy Kuemper (expected) | MIN -142 / LAK +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Friday, December 4

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | SJS @ NYI | SJS 3, NYI 4 | NYI 61% | SJS +155 / NYI -155 | 2.9 – 3.6 | 1–5 / 1–6 | 21% | NYI -1.5 40% | 6.5 | Alex Nedeljkovic (expected) / Semyon Varlamov (expected) | – | no line yet (model fair NYI -1.5 +145 / SJS +1.5 -145) | no line yet | no line yet |
| 8:00 PM | CHI @ STL | CHI 3, STL 4 | STL 71% | CHI +245 / STL -245 | 2.5 – 3.8 | 1–5 / 1–6 | 20% | STL -1.5 49% | 6.3 | Drew Commesso (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +105 / CHI +1.5 -105) | no line yet | no line yet |
| 9:00 PM | BUF @ VAN | BUF 4, VAN 3 | BUF 62% | BUF -165 / VAN +165 | 3.7 – 2.9 | 1–6 / 1–5 | 21% | BUF -1.5 41% | 6.5 | Alex Lyon (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -145 / BUF -1.5 +145) | no line yet | no line yet |
| 10:00 PM | SEA @ ANA | SEA 3, ANA 4 | ANA 57% | SEA +135 / ANA -135 | 3.0 – 3.5 | 1–5 / 1–6 | 22% | ANA -1.5 36% | 6.5 | Nikke Kokko (expected) / Laurent Brossoit (expected) | – | no line yet (model fair ANA -1.5 +175 / SEA +1.5 -175) | no line yet | no line yet |

\* price not posted; assumed -110.

## Saturday, December 5

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | DET @ BOS | DET 2, BOS 3 | BOS 55% | DET +120 / BOS -120 | 2.9 – 3.2 | 1–5 / 1–6 | 22% | BOS -1.5 33% | 6.1 | Daniil Tarasov (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +200 / DET +1.5 -200) | no line yet | no line yet |
| 1:00 PM | FLA @ MTL | FLA 2, MTL 3 | MTL 51% | FLA +105 / MTL -105 | 3.0 – 3.1 | 1–5 / 1–5 | 23% | MTL -1.5 30% | 6.1 | Jacob Markstrom (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +230 / FLA +1.5 -230) | no line yet | no line yet |
| 2:00 PM | CBJ @ NSH | CBJ 3, NSH 4 | NSH 54% | CBJ +120 / NSH -120 | 3.1 – 3.4 | 1–6 / 1–6 | 21% | NSH -1.5 34% | 6.5 | Cam Talbot (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +195 / CBJ +1.5 -195) | no line yet | no line yet |
| 3:00 PM | NJD @ PIT | NJD 4, PIT 3 | NJD 54% | NJD -120 / PIT +120 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | NJD -1.5 33% | 6.4 | Connor Hellebuyck (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT +1.5 -200 / NJD -1.5 +200) | no line yet | no line yet |
| 3:30 PM | WSH @ CGY | WSH 4, CGY 3 | WSH 60% | WSH -150 / CGY +150 | 3.6 – 2.9 | 1–6 / 1–5 | 21% | WSH -1.5 39% | 6.5 | Logan Thompson (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY +1.5 -155 / WSH -1.5 +155) | no line yet | no line yet |
| 7:00 PM | TBL @ OTT | TBL 2, OTT 3 | OTT 51% | TBL +105 / OTT -105 | 2.9 – 3.0 | 1–5 / 1–5 | 24% | OTT -1.5 29% | 5.9 | Andrei Vasilevskiy (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +240 / TBL +1.5 -240) | no line yet | no line yet |
| 7:00 PM | COL @ NYR | COL 4, NYR 3 | COL 58% | COL -135 / NYR +135 | 3.5 – 3.0 | 1–6 / 1–5 | 22% | COL -1.5 37% | 6.5 | Mackenzie Blackwood (expected) / Dylan Garand (expected) | – | no line yet (model fair NYR +1.5 -175 / COL -1.5 +175) | no line yet | no line yet |
| 7:00 PM | TOR @ CAR | TOR 3, CAR 4 | CAR 74% | TOR +280 / CAR -280 | 2.5 – 4.1 | 1–5 / 2–7 | 18% | CAR -1.5 53% | 6.6 | Anthony Stolarz (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -115 / TOR +1.5 +115) | no line yet | no line yet |
| 7:00 PM | WPG @ VGK | WPG 2, VGK 3 | VGK 59% | WPG +140 / VGK -140 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | VGK -1.5 36% | 6.1 | Stuart Skinner (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +175 / WPG +1.5 -175) | no line yet | no line yet |
| 8:00 PM | PHI @ MIN | PHI 2, MIN 3 | MIN 65% | PHI +185 / MIN -185 | 2.5 – 3.4 | 1–5 / 1–6 | 21% | MIN -1.5 43% | 5.9 | Dan Vladar (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +135 / PHI +1.5 -135) | no line yet | no line yet |
| 10:00 PM | UTA @ LAK | UTA 3, LAK 2 | UTA 54% | UTA -120 / LAK +120 | 3.1 – 2.9 | 1–5 / 1–5 | 23% | UTA -1.5 32% | 6.0 | Karel Vejmelka (expected) / Darcy Kuemper (expected) | – | no line yet (model fair LAK +1.5 -210 / UTA -1.5 +210) | no line yet | no line yet |
| 10:00 PM | DAL @ VAN | DAL 4, VAN 3 | DAL 76% | DAL -315 / VAN +315 | 4.1 – 2.3 | 2–7 / 0–4 | 18% | DAL -1.5 55% | 6.4 | Jake Oettinger (expected) / Kevin Lankinen (expected) | – | no line yet (model fair VAN +1.5 +125 / DAL -1.5 -125) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 447 | 0.6607 | 0.2342 | 62.0% | 1.38 | 1.86 | 89.6% |
| Model only (before blending) | 447 | 0.6624 | 0.2351 | 60.2% | – | – | – |
| Elo | 447 | 0.6746 | 0.2409 | 57.5% | – | – | – |
| Final prediction, games with a line | 313 | 0.6663 | 0.2368 | 60.7% | 1.37 | 1.91 | 89.6% |
| Model only, games with a line | 313 | 0.6688 | 0.2381 | 58.1% | – | – | – |
| Betting market (de-vigged moneyline) | 313 | 0.6649 | 0.2361 | 61.0% | – | 1.89 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 21.5%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 47 of 67 games (70%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 2

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| TBL @ MTL | 2–3 | 2–1 | 50% | yes | Andrei Vasilevskiy / Jacob Fowler |
| PIT @ STL | 3–4 | 3–2 | 45% | yes | Arturs Silovs / Joel Hofer |
| WPG @ UTA | 3–4 | 5–6 (SO) | 54% | yes | Stuart Skinner / Karel Vejmelka |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.54 | +0.28 | 3.47 | 2.36 | 8.49 | 6.95 | 1609 |
| 2 | TBL | +0.46 | +0.21 | +0.25 | 2.95 | 2.33 | 8.01 | 7.56 | 1543 |
| 3 | UTA | +0.41 | +0.25 | +0.16 | 3.14 | 2.40 | 8.07 | 8.53 | 1503 |
| 4 | COL | +0.31 | +0.27 | +0.04 | 2.91 | 2.66 | 7.71 | 7.87 | 1573 |
| 5 | MIN | +0.31 | +0.08 | +0.23 | 2.74 | 2.40 | 8.42 | 7.74 | 1563 |
| 6 | OTT | +0.28 | +0.06 | +0.22 | 2.80 | 2.37 | 7.70 | 7.95 | 1534 |
| 7 | VGK | +0.24 | +0.06 | +0.19 | 2.63 | 2.43 | 9.40 | 7.46 | 1525 |
| 8 | NJD | +0.21 | +0.06 | +0.15 | 2.77 | 2.44 | 9.08 | 7.57 | 1536 |
| 9 | PIT | +0.19 | +0.14 | +0.05 | 2.94 | 2.56 | 7.83 | 7.84 | 1475 |
| 10 | WSH | +0.18 | +0.18 | +0.00 | 2.96 | 2.64 | 7.94 | 7.76 | 1506 |
| 11 | FLA | +0.15 | -0.00 | +0.15 | 2.56 | 2.48 | 9.11 | 7.61 | 1517 |
| 12 | DAL | +0.14 | -0.07 | +0.21 | 2.52 | 2.42 | 9.45 | 7.10 | 1533 |
| 13 | BUF | +0.08 | +0.10 | -0.03 | 2.74 | 2.67 | 8.03 | 8.35 | 1507 |
| 14 | STL | +0.06 | +0.05 | +0.01 | 2.70 | 2.66 | 7.14 | 8.07 | 1506 |
| 15 | EDM | +0.03 | +0.02 | +0.02 | 2.43 | 2.63 | 9.44 | 8.14 | 1532 |
| 16 | LAK | +0.02 | -0.16 | +0.18 | 2.39 | 2.44 | 8.42 | 7.93 | 1478 |
| 17 | BOS | +0.01 | +0.04 | -0.03 | 2.71 | 2.73 | 7.42 | 7.88 | 1516 |
| 18 | NYR | +0.01 | -0.02 | +0.02 | 2.69 | 2.66 | 8.57 | 7.71 | 1491 |
| 19 | MTL | -0.01 | -0.01 | -0.00 | 2.75 | 2.68 | 7.48 | 8.33 | 1512 |
| 20 | WPG | -0.09 | -0.09 | +0.00 | 2.49 | 2.67 | 8.31 | 8.96 | 1491 |
| 21 | NSH | -0.11 | -0.00 | -0.11 | 2.72 | 2.81 | 7.75 | 7.54 | 1505 |
| 22 | DET | -0.12 | -0.10 | -0.03 | 2.64 | 2.69 | 8.46 | 8.36 | 1472 |
| 23 | TOR | -0.13 | -0.07 | -0.06 | 2.43 | 2.71 | 8.58 | 8.31 | 1461 |
| 24 | CBJ | -0.15 | -0.07 | -0.08 | 2.62 | 2.74 | 7.55 | 8.47 | 1477 |
| 25 | PHI | -0.18 | -0.19 | +0.01 | 2.41 | 2.63 | 7.83 | 7.48 | 1471 |
| 26 | NYI | -0.20 | -0.04 | -0.16 | 2.68 | 2.90 | 6.97 | 8.64 | 1489 |
| 27 | CGY | -0.30 | -0.13 | -0.16 | 2.53 | 2.87 | 6.88 | 7.71 | 1459 |
| 28 | ANA | -0.34 | +0.01 | -0.36 | 2.65 | 3.02 | 7.66 | 8.07 | 1473 |
| 29 | SEA | -0.36 | -0.17 | -0.19 | 2.33 | 2.88 | 7.07 | 8.35 | 1468 |
| 30 | CHI | -0.57 | -0.28 | -0.29 | 2.19 | 2.96 | 7.00 | 8.07 | 1444 |
| 31 | SJS | -0.60 | -0.20 | -0.40 | 2.42 | 3.06 | 7.27 | 9.39 | 1441 |
| 32 | VAN | -0.79 | -0.29 | -0.50 | 2.16 | 3.18 | 7.30 | 8.62 | 1387 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 71% | +0.43 | +0.18 |
| WSH | Logan Thompson | 71% | +0.28 | +0.12 |
| MTL | Jacob Fowler | 66% | +0.28 | +0.12 |
| BOS | Jeremy Swayman | 74% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 70% | +0.25 | +0.10 |
| MIN | Jesper Wallstedt | 80% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 73% | +0.20 | +0.08 |
| OTT | Linus Ullmark | 59% | +0.20 | +0.08 |
| STL | Joel Hofer | 72% | +0.18 | +0.07 |
| DAL | Jake Oettinger | 78% | +0.17 | +0.07 |
| NJD | Connor Hellebuyck | 65% | +0.13 | +0.06 |
| CHI | Spencer Knight | 77% | +0.12 | +0.05 |
| TOR | Anthony Stolarz | 58% | +0.06 | +0.03 |
| EDM | Devon Levi | 57% | +0.01 | +0.01 |
| WPG | Stuart Skinner | 70% | +0.01 | +0.01 |
| CAR | Pyotr Kochetkov | 57% | +0.00 | +0.00 |
| NYR | Dylan Garand | 54% | -0.03 | -0.01 |
| NSH | Juuse Saros | 70% | -0.10 | -0.04 |
| PHI | Dan Vladar | 51% | -0.11 | -0.04 |
| CBJ | Cam Talbot | 64% | -0.14 | -0.06 |
| VGK | Carter Hart | 57% | -0.14 | -0.06 |
| BUF | Ukko-Pekka Luukkonen | 52% | -0.15 | -0.06 |
| SEA | Joey Daccord | 56% | -0.16 | -0.07 |
| DET | John Gibson | 54% | -0.17 | -0.07 |
| SJS | Yaroslav Askarov | 62% | -0.18 | -0.08 |
| LAK | Darcy Kuemper | 64% | -0.20 | -0.08 |
| CGY | Dustin Wolf | 52% | -0.21 | -0.09 |
| FLA | Jacob Markstrom | 62% | -0.23 | -0.10 |
| ANA | Lukas Dostal | 40% | -0.33 | -0.14 |
| UTA | Sebastian Cossa | 63% | -0.35 | -0.15 |
| PIT | Arturs Silovs | 59% | -0.38 | -0.16 |
| VAN | Leevi Meriläinen | 69% | -0.42 | -0.18 |

## Current model fit

- Fitted on 6039 games from 2022-23 to 2026-27.
- Home ice: +2.8% goals for the home team relative to the visitor.
- Second night of a back-to-back: -5.8% goals scored, +2.8% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 59% on the betting line wherever there is one (fitted on 313 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.01 goals per five minutes.
