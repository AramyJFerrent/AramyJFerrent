# NHL score predictions

Updated Sun Dec 20, 2026 12:44 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Sunday, December 20

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 AM | OTT @ CHI | OTT 3, CHI 2 | OTT 66% | OTT -195 / CHI +195 | 3.6 – 2.5 | 1–6 / 1–5 | 21% | OTT -1.5 44% | 6.1 | Linus Ullmark (70%?) / Spencer Knight (67%?) | – | no line yet (model fair CHI +1.5 -130 / OTT -1.5 +130) | no line yet | no line yet |
| 1:00 PM | PHI @ BOS | PHI 2, BOS 3 | BOS 51% | PHI +105 / BOS -105 | 3.0 – 3.1 | 1–5 / 1–5 | 22% | BOS -1.5 30% | 6.1 / 6.5 (over 44%) | Joseph Woll (expected) / Jeremy Swayman (expected) | PHI -115 / BOS -105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 5:00 PM | TBL @ DET | TBL 4, DET 3 | TBL 52% | TBL -110 / DET +110 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | TBL -1.5 31% | 6.2 / 6.5 (over 45%) | Mads Sogaard (expected) / John Gibson (expected) | TBL -122 / DET +102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 5:00 PM | DAL @ WPG | DAL 3, WPG 2 | DAL 53% | DAL -110 / WPG +110 | 3.1 – 2.9 | 1–5 / 1–5 | 22% | DAL -1.5 31% | 5.9 / 5.5 (over 51%) | Casey DeSmith (expected) / Nico Daws (expected) | DAL -125 / WPG +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 6:00 PM | LAK @ BUF | LAK 3, BUF 4 | BUF 60% | LAK +150 / BUF -150 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | BUF -1.5 38% | 6.2 / 6.5 (over 45%) | Darcy Kuemper (68%?) / Ukko-Pekka Luukkonen (expected) | LAK +136 / BUF -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NSH @ NJD | NSH 3, NJD 4 | NJD 59% | NSH +140 / NJD -140 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 37% | 6.3 / 6.5 (over 46%) | Juuse Saros (expected) / Connor Hellebuyck (expected) | NSH +130 / NJD -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NYR @ NYI | NYR 2, NYI 3 | NYI 52% | NYR +105 / NYI -105 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | NYI -1.5 31% | 6.2 / 5.5 (over 56%) | Joonas Korpisalo (expected) / Ilya Sorokin (expected) | NYR +105 / NYI -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | ANA @ EDM | ANA 3, EDM 4 | EDM 57% | ANA +130 / EDM -130 | 3.1 – 3.5 | 1–5 / 1–6 | 22% | EDM -1.5 36% | 6.6 / 6.5 (over 52%) | Lukas Dostal (expected) / Devon Levi (expected) | ANA +120 / EDM -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | SEA @ COL | SEA 3, COL 4 | COL 73% | SEA +275 / COL -275 | 2.5 – 4.1 | 1–5 / 2–7 | 18% | COL -1.5 53% | 6.6 / 6.5 (over 51%) | Philipp Grubauer (expected) / Ilya Nabokov (confirmed) | SEA +260 / COL -325 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

\* price not posted; assumed -110.

## Monday, December 21

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | WSH @ TOR | WSH 3, TOR 2 | WSH 56% | WSH -130 / TOR +130 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | WSH -1.5 35% | 6.2 | Logan Thompson (expected) / Anthony Stolarz (expected) | – | no line yet (model fair TOR +1.5 -185 / WSH -1.5 +185) | no line yet | no line yet |
| 7:00 PM | STL @ FLA | STL 3, FLA 4 | FLA 53% | STL +110 / FLA -110 | 3.0 – 3.2 | 1–5 / 1–6 | 23% | FLA -1.5 31% | 6.2 | Joel Hofer (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +220 / STL +1.5 -220) | no line yet | no line yet |
| 7:00 PM | CBJ @ PHI | CBJ 4, PHI 3 | CBJ 52% | CBJ -110 / PHI +110 | 3.2 – 3.1 | 1–6 / 1–5 | 22% | CBJ -1.5 32% | 6.3 | Cam Talbot (expected) / Aleksei Kolosov (expected) | – | no line yet (model fair PHI +1.5 -215 / CBJ -1.5 +215) | no line yet | no line yet |
| 9:00 PM | UTA @ VAN | UTA 4, VAN 3 | UTA 74% | UTA -285 / VAN +285 | 4.2 – 2.6 | 2–7 / 1–5 | 18% | UTA -1.5 54% | 6.7 | Karel Vejmelka (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 +115 / UTA -1.5 -115) | no line yet | no line yet |
| 10:00 PM | CAR @ VGK | CAR 4, VGK 3 | CAR 62% | CAR -165 / VGK +165 | 3.5 – 2.7 | 1–6 / 1–5 | 22% | CAR -1.5 40% | 6.2 | Pyotr Kochetkov (expected) / Carter Hart (expected) | – | no line yet (model fair VGK +1.5 -150 / CAR -1.5 +150) | no line yet | no line yet |

\* price not posted; assumed -110.

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | STL @ TBL | STL 3, TBL 4 | TBL 68% | STL +210 / TBL -210 | 2.6 – 3.8 | 1–5 / 1–6 | 20% | TBL -1.5 47% | 6.4 | Jordan Binnington (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +115 / STL +1.5 -115) | no line yet | no line yet |
| 7:00 PM | BOS @ NYI | BOS 3, NYI 4 | NYI 52% | BOS +110 / NYI -110 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | NYI -1.5 30% | 6.3 | Jeremy Swayman (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI -1.5 +230 / BOS +1.5 -230) | no line yet | no line yet |
| 7:00 PM | NJD @ NYR | NJD 4, NYR 3 | NJD 57% | NJD -135 / NYR +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | NJD -1.5 37% | 6.2 | Connor Hellebuyck (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR +1.5 -170 / NJD -1.5 +170) | no line yet | no line yet |
| 7:00 PM | BUF @ PIT | BUF 4, PIT 3 | BUF 52% | BUF -110 / PIT +110 | 3.3 – 3.2 | 1–6 / 1–6 | 21% | BUF -1.5 31% | 6.5 | Ukko-Pekka Luukkonen (expected) / Sergei Murashov (expected) | – | no line yet (model fair PIT +1.5 -220 / BUF -1.5 +220) | no line yet | no line yet |
| 7:00 PM | MTL @ CBJ | MTL 3, CBJ 2 | MTL 58% | MTL -135 / CBJ +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | MTL -1.5 37% | 6.2 | Jacob Fowler (expected) / Jet Greaves (expected) | – | no line yet (model fair CBJ +1.5 -170 / MTL -1.5 +170) | no line yet | no line yet |
| 7:00 PM | TOR @ DET | TOR 2, DET 3 | DET 55% | TOR +125 / DET -125 | 2.9 – 3.3 | 1–5 / 1–6 | 22% | DET -1.5 34% | 6.2 | Sergei Bobrovsky (expected) / Daniil Tarasov (expected) | – | no line yet (model fair DET -1.5 +195 / TOR +1.5 -195) | no line yet | no line yet |
| 8:00 PM | WPG @ NSH | WPG 3, NSH 4 | NSH 54% | WPG +120 / NSH -120 | 3.1 – 3.4 | 1–6 / 1–6 | 21% | NSH -1.5 34% | 6.6 | Stuart Skinner (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +200 / WPG +1.5 -200) | no line yet | no line yet |
| 8:00 PM | CGY @ DAL | CGY 3, DAL 4 | DAL 67% | CGY +205 / DAL -205 | 2.6 – 3.7 | 1–5 / 1–6 | 20% | DAL -1.5 46% | 6.3 | Dustin Wolf (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +120 / CGY +1.5 -120) | no line yet | no line yet |
| 8:00 PM | LAK @ MIN | LAK 2, MIN 3 | MIN 62% | LAK +165 / MIN -165 | 2.5 – 3.3 | 1–5 / 1–6 | 22% | MIN -1.5 40% | 5.8 | Anton Forsberg (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +150 / LAK +1.5 -150) | no line yet | no line yet |
| 9:30 PM | VGK @ ANA | VGK 4, ANA 3 | VGK 53% | VGK -115 / ANA +115 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | VGK -1.5 32% | 6.3 | Adin Hill (expected) / Ville Husso (expected) | – | no line yet (model fair ANA +1.5 -210 / VGK -1.5 +210) | no line yet | no line yet |
| 9:40 PM | SJS @ SEA | SJS 3, SEA 4 | SEA 56% | SJS +130 / SEA -130 | 3.1 – 3.5 | 1–5 / 1–6 | 22% | SEA -1.5 36% | 6.6 | Yaroslav Askarov (expected) / Philipp Grubauer (expected) | – | no line yet (model fair SEA -1.5 +180 / SJS +1.5 -180) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 566 | 0.6567 | 0.2322 | 62.4% | 1.38 | 1.86 | 89.4% |
| Model only (before blending) | 566 | 0.6601 | 0.2340 | 61.0% | – | – | – |
| Elo | 566 | 0.6717 | 0.2395 | 58.3% | – | – | – |
| Final prediction, games with a line | 432 | 0.6595 | 0.2335 | 61.6% | 1.38 | 1.90 | 89.4% |
| Model only, games with a line | 432 | 0.6640 | 0.2359 | 59.7% | – | – | – |
| Betting market (de-vigged moneyline) | 432 | 0.6573 | 0.2325 | 62.0% | – | 1.91 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.6%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 58 of 96 games (60%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Friday, December 18

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| CHI @ OTT | 2–3 | 5–1 | 25% | no | Spencer Knight / Linus Ullmark |
| NSH @ NYR | 3–4 | 5–1 | 50% | yes | Juuse Saros / Joonas Korpisalo |
| DET @ PHI | 2–3 | 2–5 | 60% | yes | Daniil Tarasov / Joseph Woll |
| SEA @ PIT | 3–4 | 4–5 (OT) | 64% | yes | Joey Daccord / Arturs Silovs |
| MTL @ BUF | 4–3 | 3–4 (OT) | 49% | yes | Jakub Dobes / Colten Ellis |
| ANA @ MIN | 3–4 | 2–3 | 65% | yes | Ville Husso / Filip Gustavsson |
| CAR @ COL | 4–3 | 4–3 (OT) | 53% | yes | Pyotr Kochetkov / Scott Wedgewood |
| NYI @ VGK | 2–3 | 3–2 (OT) | 40% | yes | Ilya Sorokin / Carter Hart |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.53 | +0.28 | 3.50 | 2.36 | 8.38 | 6.88 | 1620 |
| 2 | COL | +0.37 | +0.23 | +0.13 | 2.94 | 2.54 | 7.85 | 7.83 | 1567 |
| 3 | TBL | +0.37 | +0.13 | +0.24 | 2.85 | 2.37 | 7.80 | 7.44 | 1525 |
| 4 | MIN | +0.37 | +0.09 | +0.28 | 2.81 | 2.33 | 8.33 | 7.80 | 1561 |
| 5 | VGK | +0.31 | +0.04 | +0.27 | 2.62 | 2.32 | 9.00 | 7.61 | 1522 |
| 6 | UTA | +0.31 | +0.16 | +0.15 | 3.00 | 2.45 | 7.94 | 8.36 | 1507 |
| 7 | WSH | +0.27 | +0.21 | +0.07 | 2.99 | 2.58 | 7.65 | 7.67 | 1522 |
| 8 | NJD | +0.22 | +0.09 | +0.14 | 2.73 | 2.49 | 8.94 | 7.24 | 1563 |
| 9 | DAL | +0.19 | -0.02 | +0.20 | 2.62 | 2.44 | 9.25 | 7.07 | 1532 |
| 10 | OTT | +0.18 | +0.01 | +0.17 | 2.70 | 2.46 | 7.47 | 7.73 | 1531 |
| 11 | EDM | +0.14 | +0.02 | +0.12 | 2.48 | 2.52 | 9.58 | 8.20 | 1554 |
| 12 | PIT | +0.13 | +0.09 | +0.04 | 2.85 | 2.60 | 7.72 | 7.98 | 1482 |
| 13 | FLA | +0.12 | +0.02 | +0.10 | 2.60 | 2.57 | 9.16 | 7.43 | 1522 |
| 14 | LAK | +0.04 | -0.13 | +0.17 | 2.46 | 2.46 | 8.50 | 7.86 | 1472 |
| 15 | BUF | +0.03 | +0.11 | -0.08 | 2.78 | 2.75 | 7.85 | 8.22 | 1517 |
| 16 | MTL | +0.03 | +0.03 | -0.00 | 2.82 | 2.69 | 7.77 | 8.16 | 1514 |
| 17 | STL | -0.01 | +0.06 | -0.07 | 2.73 | 2.76 | 6.93 | 7.98 | 1503 |
| 18 | BOS | -0.05 | +0.01 | -0.06 | 2.64 | 2.76 | 7.35 | 7.94 | 1512 |
| 19 | TOR | -0.07 | -0.08 | +0.01 | 2.48 | 2.64 | 8.27 | 8.07 | 1451 |
| 20 | NYR | -0.08 | -0.03 | -0.05 | 2.64 | 2.74 | 8.40 | 8.11 | 1481 |
| 21 | NSH | -0.10 | +0.00 | -0.10 | 2.69 | 2.79 | 7.92 | 7.22 | 1506 |
| 22 | PHI | -0.13 | -0.13 | -0.00 | 2.54 | 2.66 | 7.65 | 7.28 | 1482 |
| 23 | CBJ | -0.16 | -0.04 | -0.12 | 2.69 | 2.81 | 7.29 | 8.07 | 1483 |
| 24 | DET | -0.17 | -0.12 | -0.05 | 2.59 | 2.71 | 8.74 | 8.12 | 1461 |
| 25 | NYI | -0.20 | -0.07 | -0.13 | 2.68 | 2.86 | 7.17 | 8.87 | 1485 |
| 26 | WPG | -0.26 | -0.10 | -0.16 | 2.50 | 2.89 | 7.99 | 8.70 | 1493 |
| 27 | ANA | -0.27 | +0.02 | -0.29 | 2.66 | 2.96 | 7.48 | 7.77 | 1480 |
| 28 | CGY | -0.33 | -0.08 | -0.26 | 2.69 | 2.97 | 6.64 | 7.72 | 1443 |
| 29 | SEA | -0.39 | -0.15 | -0.24 | 2.30 | 2.94 | 6.91 | 8.20 | 1465 |
| 30 | CHI | -0.48 | -0.28 | -0.20 | 2.25 | 2.86 | 6.91 | 8.01 | 1426 |
| 31 | SJS | -0.53 | -0.18 | -0.35 | 2.39 | 3.01 | 7.35 | 9.46 | 1449 |
| 32 | VAN | -0.73 | -0.30 | -0.43 | 2.16 | 3.11 | 7.41 | 8.61 | 1370 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 67% | +0.53 | +0.22 |
| WSH | Logan Thompson | 85% | +0.31 | +0.13 |
| STL | Joel Hofer | 74% | +0.25 | +0.11 |
| OTT | Linus Ullmark | 70% | +0.24 | +0.10 |
| MTL | Jacob Fowler | 54% | +0.22 | +0.09 |
| NJD | Connor Hellebuyck | 78% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 70% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 73% | +0.17 | +0.07 |
| EDM | Devon Levi | 70% | +0.16 | +0.07 |
| MIN | Jesper Wallstedt | 69% | +0.14 | +0.06 |
| BOS | Jeremy Swayman | 73% | +0.13 | +0.05 |
| TOR | Anthony Stolarz | 59% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 60% | +0.08 | +0.03 |
| COL | Scott Wedgewood | 40% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 57% | +0.04 | +0.02 |
| CHI | Spencer Knight | 67% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 50% | -0.07 | -0.03 |
| PHI | Joseph Woll | 72% | -0.09 | -0.04 |
| NYR | Joonas Korpisalo | 51% | -0.09 | -0.04 |
| UTA | Karel Vejmelka | 66% | -0.10 | -0.04 |
| DET | Daniil Tarasov | 44% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 67% | -0.14 | -0.06 |
| NSH | Juuse Saros | 80% | -0.15 | -0.06 |
| VGK | Carter Hart | 51% | -0.18 | -0.08 |
| CBJ | Cam Talbot | 51% | -0.19 | -0.08 |
| SJS | Yaroslav Askarov | 68% | -0.22 | -0.09 |
| CGY | Dustin Wolf | 56% | -0.22 | -0.09 |
| ANA | Ville Husso | 44% | -0.25 | -0.11 |
| LAK | Darcy Kuemper | 68% | -0.26 | -0.11 |
| SEA | Joey Daccord | 44% | -0.29 | -0.12 |
| PIT | Arturs Silovs | 55% | -0.36 | -0.15 |
| VAN | Leevi Meriläinen | 63% | -0.50 | -0.21 |

## Current model fit

- Fitted on 6158 games from 2022-23 to 2026-27.
- Home ice: +2.3% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.4% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 73% on the betting line wherever there is one (fitted on 432 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
