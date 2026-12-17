# NHL score predictions

Updated Thu Dec 17, 2026 01:42 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Thursday, December 17

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | STL @ BOS | STL 3, BOS 4 | BOS 54% | STL +115 / BOS -115 | 3.1 – 3.4 | 1–5 / 1–6 | 22% | BOS -1.5 33% | 6.5 / 6.5 (over 50%) | Joel Hofer (expected) / Jeremy Swayman (expected) | STL +110 / BOS -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CGY @ TBL | CGY 3, TBL 4 | TBL 68% | CGY +215 / TBL -215 | 2.5 – 3.7 | 1–5 / 1–6 | 20% | TBL -1.5 47% | 6.3 / 6.5 (over 46%) | Dustin Wolf (expected) / Andrei Vasilevskiy (expected) | CGY +195 / TBL -238 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | LAK @ PIT | LAK 3, PIT 4 | PIT 54% | LAK +120 / PIT -120 | 3.1 – 3.3 | 1–6 / 1–6 | 21% | PIT -1.5 33% | 6.4 / 6.5 (over 48%) | Darcy Kuemper (expected) / Sergei Murashov (expected) | LAK +102 / PIT -122 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DET @ WSH | DET 3, WSH 4 | WSH 65% | DET +180 / WSH -180 | 2.7 – 3.7 | 1–5 / 1–6 | 21% | WSH -1.5 43% | 6.4 / 6.5 (over 48%) | Michal Postava (confirmed) / Logan Thompson (expected) | DET +164 / WSH -198 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | SEA @ CBJ | SEA 3, CBJ 4 | CBJ 60% | SEA +150 / CBJ -150 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | CBJ -1.5 38% | 6.4 / 6.5 (over 48%) | Philipp Grubauer (expected) / Cam Talbot (expected) | SEA +142 / CBJ -170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | TOR @ NJD | TOR 3, NJD 4 | NJD 65% | TOR +185 / NJD -185 | 2.6 – 3.6 | 1–5 / 1–6 | 20% | NJD -1.5 44% | 6.3 / 6.5 (over 47%) | Anthony Stolarz (expected) / Connor Hellebuyck (expected) | TOR +190 / NJD -230 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | DAL @ EDM | DAL 2, EDM 3 | EDM 50% | DAL +100 / EDM -100 | 3.0 – 3.0 | 1–5 / 1–5 | 23% | EDM -1.5 29% | 6.0 / 5.5 (over 52%) | Jake Oettinger (expected) / Devon Levi (expected) | DAL -110 / EDM -110 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | CAR @ UTA | CAR 4, UTA 3 | CAR 62% | CAR -160 / UTA +160 | 3.7 – 2.9 | 1–6 / 1–5 | 20% | CAR -1.5 41% | 6.6 / 6.5 (over 51%) | Pyotr Kochetkov (expected) / Karel Vejmelka (expected) | CAR -192 / UTA +160 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Friday, December 18

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | CHI @ OTT | CHI 2, OTT 3 | OTT 70% | CHI +240 / OTT -240 | 2.4 – 3.7 | 0–5 / 1–6 | 20% | OTT -1.5 48% | 6.0 | Spencer Knight (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +110 / CHI +1.5 -110) | no line yet | no line yet |
| 7:00 PM | NSH @ NYR | NSH 3, NYR 4 | NYR 55% | NSH +125 / NYR -125 | 3.1 – 3.4 | 1–5 / 1–6 | 22% | NYR -1.5 34% | 6.5 | Juuse Saros (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR -1.5 +190 / NSH +1.5 -190) | no line yet | no line yet |
| 7:00 PM | DET @ PHI | DET 3, PHI 4 | PHI 58% | DET +135 / PHI -135 | 2.8 – 3.3 | 1–5 / 1–6 | 21% | PHI -1.5 36% | 6.2 | Daniil Tarasov (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI -1.5 +175 / DET +1.5 -175) | no line yet | no line yet |
| 7:00 PM | SEA @ PIT | SEA 3, PIT 4 | PIT 61% | SEA +155 / PIT -155 | 2.8 – 3.5 | 1–5 / 1–6 | 21% | PIT -1.5 40% | 6.4 | Joey Daccord (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT -1.5 +150 / SEA +1.5 -150) | no line yet | no line yet |
| 7:30 PM | MTL @ BUF | MTL 3, BUF 4 | BUF 52% | MTL +105 / BUF -105 | 3.2 – 3.3 | 1–6 / 1–6 | 21% | BUF -1.5 32% | 6.5 | Jacob Fowler (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF -1.5 +215 / MTL +1.5 -215) | no line yet | no line yet |
| 8:00 PM | ANA @ MIN | ANA 3, MIN 4 | MIN 68% | ANA +210 / MIN -210 | 2.7 – 3.8 | 1–5 / 1–6 | 19% | MIN -1.5 47% | 6.5 | Ville Husso (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +110 / ANA +1.5 -110) | no line yet | no line yet |
| 9:00 PM | CAR @ COL | CAR 4, COL 3 | CAR 53% | CAR -110 / COL +110 | 3.3 – 3.2 | 1–6 / 1–6 | 21% | CAR -1.5 32% | 6.5 | Brandon Bussi (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL +1.5 -210 / CAR -1.5 +210) | no line yet | no line yet |
| 10:00 PM | NYI @ VGK | NYI 2, VGK 3 | VGK 59% | NYI +145 / VGK -145 | 2.7 – 3.3 | 1–5 / 1–6 | 21% | VGK -1.5 37% | 6.0 | Ilya Sorokin (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +170 / NYI +1.5 -170) | no line yet | no line yet |

\* price not posted; assumed -110.

## Saturday, December 19

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 59% | BOS +140 / NJD -140 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | NJD -1.5 37% | 6.2 | Jeremy Swayman (expected) / Connor Hellebuyck (expected) | – | no line yet (model fair NJD -1.5 +175 / BOS +1.5 -175) | no line yet | no line yet |
| 1:00 PM | CGY @ FLA | CGY 3, FLA 4 | FLA 64% | CGY +180 / FLA -180 | 2.8 – 3.7 | 1–5 / 1–6 | 20% | FLA -1.5 43% | 6.5 | Dustin Wolf (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +130 / CGY +1.5 -130) | no line yet | no line yet |
| 3:30 PM | UTA @ EDM | UTA 3, EDM 4 | EDM 52% | UTA +110 / EDM -110 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | EDM -1.5 31% | 6.2 | Karel Vejmelka (expected) / Devon Levi (expected) | – | no line yet (model fair EDM -1.5 +220 / UTA +1.5 -220) | no line yet | no line yet |
| 7:00 PM | TBL @ TOR | TBL 3, TOR 2 | TBL 59% | TBL -145 / TOR +145 | 3.3 – 2.8 | 1–6 / 1–5 | 21% | TBL -1.5 38% | 6.1 | Andrei Vasilevskiy (expected) / Anthony Stolarz (expected) | – | no line yet (model fair TOR +1.5 -165 / TBL -1.5 +165) | no line yet | no line yet |
| 7:00 PM | STL @ WSH | STL 3, WSH 4 | WSH 62% | STL +160 / WSH -160 | 2.8 – 3.5 | 1–5 / 1–6 | 21% | WSH -1.5 40% | 6.3 | Joel Hofer (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +150 / STL +1.5 -150) | no line yet | no line yet |
| 7:00 PM | LAK @ CBJ | LAK 3, CBJ 4 | CBJ 50% | LAK +100 / CBJ -100 | 3.1 – 3.1 | 1–5 / 1–5 | 23% | CBJ -1.5 29% | 6.2 | Darcy Kuemper (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ -1.5 +240 / LAK +1.5 -240) | no line yet | no line yet |
| 7:00 PM | MTL @ MIN | MTL 2, MIN 3 | MIN 56% | MTL +130 / MIN -130 | 2.8 – 3.2 | 1–5 / 1–6 | 22% | MIN -1.5 35% | 6.0 | Jakub Dobes (expected) / Filip Gustavsson (expected) | – | no line yet (model fair MIN -1.5 +185 / MTL +1.5 -185) | no line yet | no line yet |
| 7:00 PM | DAL @ WPG | DAL 3, WPG 2 | DAL 58% | DAL -140 / WPG +140 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | DAL -1.5 37% | 6.1 | Jake Oettinger (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG +1.5 -170 / DAL -1.5 +170) | no line yet | no line yet |
| 10:00 PM | SJS @ VAN | SJS 4, VAN 3 | SJS 56% | SJS -130 / VAN +130 | 3.6 – 3.2 | 1–6 / 1–6 | 21% | SJS -1.5 36% | 6.7 | Yaroslav Askarov (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -175 / SJS -1.5 +175) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 546 | 0.6553 | 0.2316 | 62.6% | 1.39 | 1.89 | 89.2% |
| Model only (before blending) | 546 | 0.6586 | 0.2333 | 61.0% | – | – | – |
| Elo | 546 | 0.6711 | 0.2392 | 58.2% | – | – | – |
| Final prediction, games with a line | 412 | 0.6578 | 0.2328 | 61.9% | 1.39 | 1.93 | 89.1% |
| Model only, games with a line | 412 | 0.6622 | 0.2351 | 59.7% | – | – | – |
| Betting market (de-vigged moneyline) | 412 | 0.6559 | 0.2319 | 62.1% | – | 1.93 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.0%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 55 of 87 games (63%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 15

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| FLA @ BOS | 3–2 | 3–4 (OT) | 50% | yes | Jacob Markstrom / Jeremy Swayman |
| CGY @ BUF | 3–4 | 3–4 (OT) | 58% | yes | Dustin Wolf / Ukko-Pekka Luukkonen |
| NYR @ NJD | 3–4 | 3–2 | 34% | yes | Joonas Korpisalo / Connor Hellebuyck |
| TBL @ PIT | 3–2 | 2–6 | 43% | no | Andrei Vasilevskiy / Arturs Silovs |
| CAR @ CBJ | 4–3 | 8–2 | 67% | no | Pyotr Kochetkov / Jet Greaves |
| LAK @ DET | 2–3 | 0–3 | 51% | no | Darcy Kuemper / Michal Postava |
| WPG @ STL | 3–4 | 2–1 (SO) | 48% | yes | Stuart Skinner / Joel Hofer |
| SEA @ NSH | 3–4 | 8–2 | 35% | no | Philipp Grubauer / Juuse Saros |
| TOR @ MIN | 2–3 | 2–3 (OT) | 63% | yes | Anthony Stolarz / Jesper Wallstedt |
| NYI @ UTA | 3–4 | 3–2 (OT) | 48% | yes | Ilya Sorokin / Sebastian Cossa |
| WSH @ DAL | 3–4 | 3–1 | 48% | yes | Logan Thompson / Jake Oettinger |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.83 | +0.56 | +0.27 | 3.51 | 2.38 | 8.44 | 6.78 | 1621 |
| 2 | TBL | +0.38 | +0.15 | +0.23 | 2.89 | 2.39 | 7.83 | 7.50 | 1523 |
| 3 | COL | +0.37 | +0.23 | +0.14 | 2.92 | 2.53 | 7.56 | 7.90 | 1567 |
| 4 | MIN | +0.35 | +0.08 | +0.27 | 2.79 | 2.34 | 8.33 | 7.80 | 1559 |
| 5 | UTA | +0.31 | +0.17 | +0.14 | 3.01 | 2.46 | 7.91 | 8.39 | 1503 |
| 6 | VGK | +0.31 | +0.06 | +0.25 | 2.65 | 2.35 | 8.99 | 7.58 | 1530 |
| 7 | WSH | +0.28 | +0.21 | +0.07 | 2.98 | 2.58 | 7.70 | 7.69 | 1530 |
| 8 | NJD | +0.26 | +0.10 | +0.16 | 2.74 | 2.45 | 9.10 | 7.26 | 1561 |
| 9 | OTT | +0.25 | +0.03 | +0.22 | 2.74 | 2.41 | 7.47 | 7.79 | 1540 |
| 10 | DAL | +0.20 | -0.02 | +0.21 | 2.61 | 2.43 | 9.32 | 6.99 | 1538 |
| 11 | PIT | +0.20 | +0.11 | +0.09 | 2.90 | 2.53 | 7.87 | 7.75 | 1483 |
| 12 | EDM | +0.13 | +0.01 | +0.13 | 2.46 | 2.51 | 9.51 | 8.25 | 1548 |
| 13 | FLA | +0.12 | +0.02 | +0.10 | 2.61 | 2.57 | 9.19 | 7.44 | 1522 |
| 14 | BUF | +0.04 | +0.11 | -0.07 | 2.79 | 2.75 | 7.89 | 8.22 | 1515 |
| 15 | MTL | +0.02 | +0.03 | -0.00 | 2.82 | 2.69 | 7.77 | 8.19 | 1517 |
| 16 | LAK | +0.00 | -0.15 | +0.15 | 2.43 | 2.49 | 8.28 | 8.03 | 1469 |
| 17 | NYR | -0.03 | +0.00 | -0.03 | 2.69 | 2.72 | 8.47 | 8.18 | 1492 |
| 18 | BOS | -0.03 | +0.02 | -0.05 | 2.66 | 2.74 | 7.35 | 8.00 | 1517 |
| 19 | STL | -0.03 | +0.04 | -0.08 | 2.73 | 2.77 | 6.99 | 7.99 | 1498 |
| 20 | TOR | -0.09 | -0.09 | +0.00 | 2.45 | 2.66 | 8.30 | 8.22 | 1452 |
| 21 | NSH | -0.13 | -0.00 | -0.13 | 2.70 | 2.83 | 7.96 | 7.36 | 1499 |
| 22 | PHI | -0.17 | -0.14 | -0.03 | 2.54 | 2.70 | 7.73 | 7.24 | 1473 |
| 23 | DET | -0.17 | -0.12 | -0.05 | 2.60 | 2.72 | 8.81 | 8.20 | 1458 |
| 24 | CBJ | -0.18 | -0.07 | -0.11 | 2.61 | 2.79 | 7.38 | 8.09 | 1481 |
| 25 | NYI | -0.18 | -0.07 | -0.11 | 2.68 | 2.84 | 7.11 | 8.57 | 1484 |
| 26 | WPG | -0.26 | -0.10 | -0.16 | 2.50 | 2.89 | 8.02 | 8.72 | 1493 |
| 27 | ANA | -0.28 | +0.02 | -0.30 | 2.66 | 2.97 | 7.50 | 7.81 | 1479 |
| 28 | CGY | -0.36 | -0.07 | -0.29 | 2.71 | 3.01 | 6.70 | 7.75 | 1445 |
| 29 | SEA | -0.38 | -0.18 | -0.19 | 2.23 | 2.89 | 6.93 | 8.30 | 1470 |
| 30 | CHI | -0.55 | -0.31 | -0.24 | 2.20 | 2.91 | 6.97 | 8.02 | 1417 |
| 31 | SJS | -0.55 | -0.18 | -0.37 | 2.41 | 3.03 | 7.37 | 9.54 | 1445 |
| 32 | VAN | -0.72 | -0.30 | -0.42 | 2.19 | 3.10 | 7.45 | 8.64 | 1373 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 70% | +0.50 | +0.21 |
| WSH | Logan Thompson | 84% | +0.33 | +0.14 |
| STL | Joel Hofer | 72% | +0.26 | +0.11 |
| OTT | Linus Ullmark | 63% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 41% | +0.25 | +0.10 |
| MTL | Jacob Fowler | 59% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 76% | +0.19 | +0.08 |
| BOS | Jeremy Swayman | 70% | +0.19 | +0.08 |
| NJD | Connor Hellebuyck | 76% | +0.18 | +0.07 |
| DAL | Jake Oettinger | 80% | +0.18 | +0.07 |
| MIN | Jesper Wallstedt | 75% | +0.14 | +0.06 |
| CBJ | Jet Greaves | 53% | +0.12 | +0.05 |
| EDM | Devon Levi | 67% | +0.12 | +0.05 |
| TOR | Anthony Stolarz | 56% | +0.09 | +0.04 |
| CAR | Pyotr Kochetkov | 62% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 57% | +0.04 | +0.02 |
| CHI | Spencer Knight | 73% | -0.06 | -0.03 |
| NYR | Joonas Korpisalo | 51% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 54% | -0.07 | -0.03 |
| DET | Daniil Tarasov | 53% | -0.10 | -0.04 |
| PHI | Joseph Woll | 67% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 67% | -0.14 | -0.06 |
| UTA | Karel Vejmelka | 64% | -0.15 | -0.06 |
| NSH | Juuse Saros | 78% | -0.17 | -0.07 |
| VGK | Carter Hart | 51% | -0.18 | -0.07 |
| CGY | Dustin Wolf | 52% | -0.20 | -0.09 |
| SJS | Yaroslav Askarov | 66% | -0.21 | -0.09 |
| LAK | Darcy Kuemper | 66% | -0.24 | -0.10 |
| SEA | Joey Daccord | 43% | -0.25 | -0.10 |
| PIT | Arturs Silovs | 56% | -0.35 | -0.15 |
| ANA | Lukas Dostal | 42% | -0.41 | -0.17 |
| VAN | Leevi Meriläinen | 60% | -0.51 | -0.22 |

## Current model fit

- Fitted on 6138 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.2% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 72% on the betting line wherever there is one (fitted on 412 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
