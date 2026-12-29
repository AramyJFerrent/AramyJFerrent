# NHL score predictions

Updated Mon Dec 28, 2026 11:24 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 29

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CBJ @ MTL | CBJ 2, MTL 3 | MTL 57% | CBJ +130 / MTL -130 | 2.8 – 3.2 | 1–5 / 1–6 | 22% | MTL -1.5 35% | 6.0 / 5.5 (over 52%) | Jet Greaves (expected) / Jacob Fowler (expected) | CBJ +124 / MTL -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DAL @ OTT | DAL 2, OTT 3 | OTT 56% | DAL +130 / OTT -130 | 2.6 – 3.0 | 1–5 / 1–5 | 23% | OTT -1.5 33% | 5.6 / 5.5 (over 47%) | Jake Oettinger (expected) / Linus Ullmark (expected) | DAL +124 / OTT -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NSH @ TBL | NSH 3, TBL 4 | TBL 59% | NSH +145 / TBL -145 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | TBL -1.5 37% | 6.2 / 6.5 (over 46%) | Juuse Saros (expected) / Dennis Hildeby (expected) | NSH +136 / TBL -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DET @ NYR | DET 2, NYR 3 | NYR 58% | DET +140 / NYR -140 | 2.8 – 3.3 | 1–5 / 1–6 | 23% | NYR -1.5 36% | 6.1 / 5.5 (over 54%) | Daniil Tarasov (expected) / Joonas Korpisalo (expected) | DET +130 / NYR -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CAR @ PIT | CAR 4, PIT 3 | CAR 64% | CAR -175 / PIT +175 | 3.7 – 2.8 | 1–6 / 1–5 | 21% | CAR -1.5 43% | 6.6 / 6.5 (over 51%) | Brandon Bussi (expected) / Arturs Silovs (expected) | CAR -205 / PIT +170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | VGK @ CHI | VGK 4, CHI 3 | VGK 62% | VGK -165 / CHI +165 | 3.5 – 2.8 | 1–6 / 1–5 | 22% | VGK -1.5 40% | 6.3 / 6.5 (over 46%) | Adin Hill (expected) / Spencer Knight (expected) | VGK -185 / CHI +154 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | SJS @ CGY | SJS 3, CGY 4 | CGY 56% | SJS +125 / CGY -125 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | CGY -1.5 35% | 6.5 / 6.5 (over 49%) | Eric Comrie (expected) / Dustin Wolf (expected) | SJS +105 / CGY -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | STL @ COL | STL 3, COL 4 | COL 63% | STL +170 / COL -170 | 2.8 – 3.7 | 1–5 / 1–6 | 21% | COL -1.5 42% | 6.5 / 6.5 (over 50%) | Joel Hofer (expected) / Scott Wedgewood (expected) | STL +170 / COL -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NJD @ UTA | NJD 4, UTA 3 | NJD 50% | NJD -100 / UTA +100 | 3.2 – 3.2 | 1–6 / 1–6 | 22% | NJD -1.5 30% | 6.4 / 6.5 (over 48%) | Connor Hellebuyck (expected) / Karel Vejmelka (expected) | NJD -115 / UTA -105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:40 PM | PHI @ SEA | PHI 4, SEA 3 | PHI 53% | PHI -110 / SEA +110 | 3.3 – 3.1 | 1–6 / 1–6 | 22% | PHI -1.5 31% | 6.4 / 6.5 (over 47%) | Dan Vladar (expected) / Philipp Grubauer (expected) | PHI -125 / SEA +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | TOR @ ANA | TOR 3, ANA 4 | ANA 51% | TOR +105 / ANA -105 | 3.2 – 3.3 | 1–6 / 1–6 | 22% | ANA -1.5 31% | 6.6 / 6.5 (over 51%) | Anthony Stolarz (expected) / Lukas Dostal (expected) | TOR +102 / ANA -122 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Wednesday, December 30

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4:00 PM | WSH @ NYI | WSH 3, NYI 2 | WSH 54% | WSH -120 / NYI +120 | 3.2 – 3.0 | 1–6 / 1–5 | 21% | WSH -1.5 33% | 6.2 | Logan Thompson (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI +1.5 -205 / WSH -1.5 +205) | no line yet | no line yet |
| 7:00 PM | BUF @ FLA | BUF 3, FLA 4 | FLA 52% | BUF +110 / FLA -110 | 3.2 – 3.3 | 1–6 / 1–6 | 21% | FLA -1.5 32% | 6.5 | Ukko-Pekka Luukkonen (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +210 / BUF +1.5 -210) | no line yet | no line yet |
| 7:30 PM | EDM @ BOS | EDM 3, BOS 2 | EDM 54% | EDM -115 / BOS +115 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | EDM -1.5 32% | 6.2 | Devon Levi (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS +1.5 -210 / EDM -1.5 +210) | no line yet | no line yet |
| 9:30 PM | SEA @ VAN | SEA 4, VAN 3 | SEA 54% | SEA -115 / VAN +115 | 3.4 – 3.1 | 1–6 / 1–6 | 22% | SEA -1.5 33% | 6.5 | Joey Daccord (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -200 / SEA -1.5 +200) | no line yet | no line yet |
| 10:00 PM | TOR @ LAK | TOR 2, LAK 3 | LAK 61% | TOR +160 / LAK -160 | 2.7 – 3.4 | 1–5 / 1–6 | 21% | LAK -1.5 39% | 6.1 | Sergei Bobrovsky (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK -1.5 +155 / TOR +1.5 -155) | no line yet | no line yet |

\* price not posted; assumed -110.

## Thursday, December 31

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | PIT @ OTT | PIT 3, OTT 4 | OTT 60% | PIT +145 / OTT -145 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | OTT -1.5 38% | 6.2 | Arturs Silovs (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +165 / PIT +1.5 -165) | no line yet | no line yet |
| 2:00 PM | CAR @ DET | CAR 4, DET 3 | CAR 69% | CAR -225 / DET +225 | 3.8 – 2.5 | 1–6 / 1–5 | 19% | CAR -1.5 48% | 6.3 | Pyotr Kochetkov (expected) / Michal Postava (expected) | – | no line yet (model fair DET +1.5 -110 / CAR -1.5 +110) | no line yet | no line yet |
| 2:00 PM | MTL @ TBL | MTL 2, TBL 3 | TBL 60% | MTL +150 / TBL -150 | 2.7 – 3.3 | 1–5 / 1–6 | 22% | TBL -1.5 37% | 6.1 | Jacob Fowler (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +170 / MTL +1.5 -170) | no line yet | no line yet |
| 2:00 PM | WSH @ CBJ | WSH 3, CBJ 4 | CBJ 50% | WSH +100 / CBJ -100 | 3.3 – 3.3 | 1–6 / 1–6 | 21% | CBJ -1.5 30% | 6.6 | Charlie Lindgren (expected) / Jet Greaves (expected) | – | no line yet (model fair CBJ -1.5 +230 / WSH +1.5 -230) | no line yet | no line yet |
| 3:00 PM | STL @ VGK | STL 2, VGK 3 | VGK 54% | STL +120 / VGK -120 | 2.9 – 3.2 | 1–5 / 1–6 | 23% | VGK -1.5 32% | 6.1 | Joel Hofer (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +210 / STL +1.5 -210) | no line yet | no line yet |
| 6:00 PM | COL @ UTA | COL 4, UTA 3 | COL 53% | COL -115 / UTA +115 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | COL -1.5 32% | 6.4 | Scott Wedgewood (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA +1.5 -210 / COL -1.5 +210) | no line yet | no line yet |
| 8:00 PM | WPG @ CGY | WPG 4, CGY 3 | WPG 54% | WPG -120 / CGY +120 | 3.4 – 3.1 | 1–6 / 1–6 | 22% | WPG -1.5 34% | 6.6 | Stuart Skinner (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY +1.5 -195 / WPG -1.5 +195) | no line yet | no line yet |
| 9:00 PM | NYR @ DAL | NYR 2, DAL 3 | DAL 61% | NYR +155 / DAL -155 | 2.7 – 3.4 | 1–5 / 1–6 | 22% | DAL -1.5 38% | 6.1 | Joonas Korpisalo (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +160 / NYR +1.5 -160) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 618 | 0.6623 | 0.2350 | 61.0% | 1.38 | 1.85 | 89.7% |
| Model only (before blending) | 618 | 0.6655 | 0.2366 | 59.5% | – | – | – |
| Elo | 618 | 0.6731 | 0.2402 | 57.9% | – | – | – |
| Final prediction, games with a line | 483 | 0.6669 | 0.2372 | 59.8% | 1.38 | 1.88 | 89.8% |
| Model only, games with a line | 483 | 0.6710 | 0.2393 | 58.0% | – | – | – |
| Betting market (de-vigged moneyline) | 483 | 0.6648 | 0.2362 | 60.5% | – | 1.89 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 65 of 106 games (61%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, December 27

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| PHI @ CHI | 3–2 | 1–3 | 44% | yes | Joseph Woll / Spencer Knight |
| NYR @ STL | 3–4 | 4–2 | 44% | yes | Joonas Korpisalo / Joel Hofer |
| EDM @ CBJ | 4–3 | 4–3 (OT) | 63% | yes | Devon Levi / Cam Talbot |
| DAL @ MTL | 3–2 | 2–3 (OT) | 47% | yes | Jake Oettinger / Jacob Fowler |
| BOS @ NJD | 3–4 | 4–1 | 38% | yes | Michael DiPietro / Jake Allen |
| OTT @ NYI | 3–2 | 1–2 | 37% | yes | Linus Ullmark / Semyon Varlamov |
| COL @ ANA | 4–3 | 3–4 | 38% | yes | Scott Wedgewood / Ville Husso |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.79 | +0.52 | +0.27 | 3.47 | 2.37 | 8.32 | 6.80 | 1617 |
| 2 | COL | +0.37 | +0.23 | +0.14 | 2.96 | 2.52 | 7.73 | 7.73 | 1566 |
| 3 | MIN | +0.37 | +0.10 | +0.27 | 2.84 | 2.32 | 8.25 | 7.77 | 1543 |
| 4 | VGK | +0.29 | +0.03 | +0.26 | 2.61 | 2.34 | 8.93 | 7.50 | 1521 |
| 5 | WSH | +0.28 | +0.22 | +0.06 | 3.03 | 2.59 | 7.59 | 7.61 | 1524 |
| 6 | UTA | +0.28 | +0.14 | +0.14 | 3.00 | 2.46 | 7.77 | 8.29 | 1490 |
| 7 | DAL | +0.24 | +0.02 | +0.22 | 2.68 | 2.41 | 9.42 | 7.03 | 1533 |
| 8 | TBL | +0.22 | +0.09 | +0.14 | 2.80 | 2.51 | 7.84 | 7.46 | 1516 |
| 9 | FLA | +0.16 | +0.06 | +0.10 | 2.67 | 2.57 | 9.43 | 7.46 | 1525 |
| 10 | OTT | +0.16 | +0.00 | +0.16 | 2.69 | 2.48 | 7.48 | 7.70 | 1532 |
| 11 | NJD | +0.16 | +0.06 | +0.09 | 2.73 | 2.54 | 8.87 | 7.38 | 1546 |
| 12 | PIT | +0.13 | +0.08 | +0.06 | 2.82 | 2.56 | 7.63 | 7.88 | 1476 |
| 13 | EDM | +0.12 | +0.02 | +0.10 | 2.49 | 2.55 | 9.45 | 8.23 | 1560 |
| 14 | BUF | +0.08 | +0.14 | -0.06 | 2.83 | 2.74 | 7.73 | 8.11 | 1531 |
| 15 | STL | +0.06 | +0.06 | -0.00 | 2.73 | 2.68 | 7.13 | 8.11 | 1512 |
| 16 | LAK | +0.01 | -0.08 | +0.09 | 2.50 | 2.57 | 8.51 | 7.70 | 1483 |
| 17 | MTL | -0.01 | +0.00 | -0.01 | 2.76 | 2.70 | 7.64 | 8.17 | 1519 |
| 18 | BOS | -0.05 | -0.01 | -0.04 | 2.59 | 2.73 | 7.44 | 8.08 | 1508 |
| 19 | TOR | -0.07 | -0.06 | -0.01 | 2.57 | 2.66 | 8.12 | 8.31 | 1434 |
| 20 | NYR | -0.09 | -0.06 | -0.03 | 2.56 | 2.72 | 8.49 | 8.08 | 1487 |
| 21 | PHI | -0.11 | -0.14 | +0.03 | 2.50 | 2.62 | 7.67 | 7.29 | 1480 |
| 22 | DET | -0.14 | -0.11 | -0.03 | 2.60 | 2.69 | 8.75 | 8.11 | 1468 |
| 23 | NSH | -0.14 | +0.00 | -0.14 | 2.71 | 2.86 | 7.91 | 7.14 | 1510 |
| 24 | NYI | -0.15 | -0.07 | -0.08 | 2.65 | 2.80 | 7.26 | 8.90 | 1490 |
| 25 | WPG | -0.18 | -0.07 | -0.11 | 2.57 | 2.83 | 7.88 | 8.84 | 1500 |
| 26 | CBJ | -0.22 | -0.05 | -0.17 | 2.64 | 2.86 | 7.24 | 7.95 | 1486 |
| 27 | ANA | -0.24 | +0.03 | -0.27 | 2.70 | 2.95 | 7.40 | 7.82 | 1486 |
| 28 | SEA | -0.37 | -0.17 | -0.20 | 2.25 | 2.90 | 7.01 | 8.06 | 1457 |
| 29 | CGY | -0.41 | -0.09 | -0.32 | 2.69 | 3.06 | 6.61 | 7.78 | 1438 |
| 30 | CHI | -0.43 | -0.28 | -0.16 | 2.26 | 2.81 | 6.95 | 8.05 | 1427 |
| 31 | SJS | -0.46 | -0.18 | -0.28 | 2.37 | 2.94 | 7.28 | 9.43 | 1460 |
| 32 | VAN | -0.70 | -0.31 | -0.39 | 2.15 | 3.08 | 7.36 | 8.34 | 1374 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 55% | +0.52 | +0.22 |
| WSH | Logan Thompson | 88% | +0.31 | +0.13 |
| STL | Joel Hofer | 74% | +0.28 | +0.12 |
| OTT | Linus Ullmark | 75% | +0.26 | +0.11 |
| TBL | Andrei Vasilevskiy | 66% | +0.25 | +0.10 |
| MTL | Jacob Fowler | 59% | +0.21 | +0.09 |
| NJD | Connor Hellebuyck | 72% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 74% | +0.17 | +0.07 |
| WPG | Stuart Skinner | 71% | +0.07 | +0.03 |
| TOR | Anthony Stolarz | 57% | +0.07 | +0.03 |
| CAR | Pyotr Kochetkov | 59% | +0.06 | +0.03 |
| BOS | Jeremy Swayman | 61% | +0.06 | +0.03 |
| CBJ | Jet Greaves | 52% | +0.06 | +0.02 |
| COL | Scott Wedgewood | 43% | +0.01 | +0.00 |
| MIN | Jesper Wallstedt | 78% | +0.00 | +0.00 |
| NYR | Joonas Korpisalo | 55% | -0.05 | -0.02 |
| CHI | Spencer Knight | 68% | -0.06 | -0.02 |
| NSH | Juuse Saros | 77% | -0.10 | -0.04 |
| DET | Daniil Tarasov | 35% | -0.10 | -0.04 |
| BUF | Colten Ellis | 46% | -0.10 | -0.04 |
| PHI | Joseph Woll | 72% | -0.11 | -0.05 |
| EDM | Tristan Jarry | 51% | -0.14 | -0.06 |
| FLA | Jacob Markstrom | 75% | -0.14 | -0.06 |
| CGY | Dustin Wolf | 59% | -0.16 | -0.07 |
| UTA | Karel Vejmelka | 73% | -0.16 | -0.07 |
| ANA | Ville Husso | 50% | -0.20 | -0.08 |
| SEA | Philipp Grubauer | 49% | -0.21 | -0.09 |
| VGK | Adin Hill | 53% | -0.22 | -0.09 |
| SJS | Yaroslav Askarov | 60% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 49% | -0.26 | -0.11 |
| VAN | Leevi Meriläinen | 71% | -0.41 | -0.17 |
| PIT | Arturs Silovs | 55% | -0.46 | -0.20 |

## Current model fit

- Fitted on 6210 games from 2022-23 to 2026-27.
- Home ice: +2.5% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 74% on the betting line wherever there is one (fitted on 483 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
