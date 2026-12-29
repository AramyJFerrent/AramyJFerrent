# NHL score predictions

Updated Tue Dec 29, 2026 03:55 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 29

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CBJ @ MTL | CBJ 2, MTL 3 | MTL 54% | CBJ +115 / MTL -115 | 2.9 – 3.2 | 1–5 / 1–6 | 22% | MTL -1.5 33% | 6.1 / 5.5 (over 54%) | Jet Greaves (confirmed) / Jakub Dobes (confirmed) | CBJ +114 / MTL -135 | no edge | no edge | no edge |
| 7:00 PM | DAL @ OTT | DAL 2, OTT 3 | OTT 57% | DAL +135 / OTT -135 | 2.6 – 3.0 | 1–5 / 1–5 | 23% | OTT -1.5 34% | 5.6 / 5.5 (over 46%) | Jake Oettinger (confirmed) / Linus Ullmark (confirmed) | DAL +130 / OTT -155 | no edge | no edge | no edge |
| 7:00 PM | NSH @ TBL | NSH 2, TBL 3 | TBL 54% | NSH +115 / TBL -115 | 2.9 – 3.2 | 1–5 / 1–6 | 22% | TBL -1.5 33% | 6.1 / 5.5 (over 55%) | Juuse Saros (expected) / Dennis Hildeby (confirmed) | NSH +105 / TBL -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DET @ NYR | DET 2, NYR 3 | NYR 58% | DET +140 / NYR -140 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | NYR -1.5 37% | 6.2 / 5.5 (over 55%) | Daniil Tarasov (expected) / Dylan Garand (confirmed) | DET +130 / NYR -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CAR @ PIT | CAR 4, PIT 3 | CAR 66% | CAR -195 / PIT +195 | 3.8 – 2.7 | 1–6 / 1–5 | 20% | CAR -1.5 45% | 6.5 / 6.5 (over 51%) | Brandon Bussi (expected) / Sergei Murashov (confirmed) | CAR -225 / PIT +185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | VGK @ CHI | VGK 4, CHI 3 | VGK 60% | VGK -155 / CHI +155 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | VGK -1.5 38% | 6.2 / 6.5 (over 45%) | Adin Hill (expected) / Spencer Knight (expected) | VGK -166 / CHI +140 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | SJS @ CGY | SJS 3, CGY 4 | CGY 54% | SJS +115 / CGY -115 | 3.2 – 3.4 | 1–6 / 1–6 | 21% | CGY -1.5 34% | 6.6 / 6.5 (over 51%) | Eric Comrie (expected) / Dustin Wolf (confirmed) | SJS +105 / CGY -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | STL @ COL | STL 3, COL 4 | COL 62% | STL +165 / COL -165 | 2.8 – 3.6 | 1–5 / 1–6 | 20% | COL -1.5 41% | 6.5 / 6.5 (over 49%) | Joel Hofer (expected) / Scott Wedgewood (confirmed) | STL +170 / COL -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NJD @ UTA | NJD 3, UTA 4 | UTA 50% | NJD +100 / UTA -100 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | UTA -1.5 30% | 6.3 / 6.5 (over 46%) | Connor Hellebuyck (confirmed) / Karel Vejmelka (confirmed) | NJD -102 / UTA -118 | no edge | no edge | no edge |
| 9:40 PM | PHI @ SEA | PHI 4, SEA 3 | PHI 57% | PHI -135 / SEA +135 | 3.4 – 3.0 | 1–6 / 1–5 | 22% | PHI -1.5 35% | 6.4 / 6.5 (over 47%) | Dan Vladar (confirmed) / Philipp Grubauer (expected) | PHI -135 / SEA +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | TOR @ ANA | TOR 4, ANA 3 | TOR 51% | TOR -100 / ANA +100 | 3.4 – 3.3 | 1–6 / 1–6 | 21% | TOR -1.5 31% | 6.6 / 6.5 (over 52%) | Anthony Stolarz (expected) / Lukas Dostal (confirmed) | TOR -108 / ANA -112 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Wednesday, December 30

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4:00 PM | WSH @ NYI | WSH 3, NYI 2 | WSH 55% | WSH -120 / NYI +120 | 3.3 – 2.9 | 1–6 / 1–5 | 23% | WSH -1.5 33% | 6.2 / 5.5 (over 56%) | Logan Thompson (confirmed) / Ilya Sorokin (confirmed) | WSH -135 / NYI +114 | no edge | no edge | no edge |
| 7:00 PM | BUF @ FLA | BUF 3, FLA 4 | FLA 59% | BUF +145 / FLA -145 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | FLA -1.5 38% | 6.4 / 6.5 (over 48%) | Ukko-Pekka Luukkonen (expected) / Jacob Markstrom (expected) | BUF +142 / FLA -170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | EDM @ BOS | EDM 4, BOS 3 | EDM 57% | EDM -130 / BOS +130 | 3.4 – 2.9 | 1–6 / 1–5 | 22% | EDM -1.5 36% | 6.3 / 6.5 (over 47%) | Devon Levi (expected) / Michael DiPietro (confirmed) | EDM -135 / BOS +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | SEA @ VAN | SEA 4, VAN 3 | SEA 51% | SEA -105 / VAN +105 | 3.3 – 3.2 | 1–6 / 1–6 | 21% | SEA -1.5 32% | 6.6 / 6.5 (over 51%) | Joey Daccord (expected) / Leevi Meriläinen (expected) | SEA -112 / VAN -108 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | TOR @ LAK | TOR 2, LAK 3 | LAK 62% | TOR +165 / LAK -165 | 2.7 – 3.5 | 1–5 / 1–6 | 21% | LAK -1.5 41% | 6.2 / 6.5 (over 44%) | Sergei Bobrovsky (expected) / Anton Forsberg (expected) | TOR +160 / LAK -192 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Thursday, December 31

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | PIT @ OTT | PIT 3, OTT 4 | OTT 61% | PIT +155 / OTT -155 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | OTT -1.5 38% | 6.2 | Arturs Silovs (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +160 / PIT +1.5 -160) | no line yet | no line yet |
| 2:00 PM | CAR @ DET | CAR 4, DET 3 | CAR 69% | CAR -220 / DET +220 | 3.8 – 2.6 | 1–6 / 1–5 | 20% | CAR -1.5 48% | 6.4 | Pyotr Kochetkov (expected) / Michal Postava (expected) | – | no line yet (model fair DET +1.5 -110 / CAR -1.5 +110) | no line yet | no line yet |
| 2:00 PM | MTL @ TBL | MTL 2, TBL 3 | TBL 57% | MTL +135 / TBL -135 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | TBL -1.5 35% | 6.1 | Jacob Fowler (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +185 / MTL +1.5 -185) | no line yet | no line yet |
| 2:00 PM | WSH @ CBJ | WSH 3, CBJ 4 | CBJ 51% | WSH +105 / CBJ -105 | 3.3 – 3.3 | 1–6 / 1–6 | 21% | CBJ -1.5 31% | 6.6 | Charlie Lindgren (confirmed) / Jet Greaves (expected) | – | no line yet (model fair CBJ -1.5 +225 / WSH +1.5 -225) | no line yet | no line yet |
| 3:00 PM | STL @ VGK | STL 2, VGK 3 | VGK 55% | STL +120 / VGK -120 | 2.9 – 3.2 | 1–5 / 1–5 | 23% | VGK -1.5 33% | 6.0 | Joel Hofer (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +205 / STL +1.5 -205) | no line yet | no line yet |
| 6:00 PM | COL @ UTA | COL 4, UTA 3 | COL 53% | COL -115 / UTA +115 | 3.3 – 3.1 | 1–6 / 1–6 | 22% | COL -1.5 33% | 6.4 | Scott Wedgewood (expected) / Karel Vejmelka (confirmed) | – | no line yet (model fair UTA +1.5 -205 / COL -1.5 +205) | no line yet | no line yet |
| 8:00 PM | WPG @ CGY | WPG 4, CGY 3 | WPG 53% | WPG -110 / CGY +110 | 3.4 – 3.2 | 1–6 / 1–6 | 21% | WPG -1.5 33% | 6.6 | Stuart Skinner (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY +1.5 -205 / WPG -1.5 +205) | no line yet | no line yet |
| 9:00 PM | NYR @ DAL | NYR 2, DAL 3 | DAL 61% | NYR +160 / DAL -160 | 2.7 – 3.4 | 1–5 / 1–6 | 22% | DAL -1.5 38% | 6.0 | Joonas Korpisalo (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +165 / NYR +1.5 -165) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 625 | 0.6613 | 0.2345 | 61.1% | 1.38 | 1.84 | 89.7% |
| Model only (before blending) | 625 | 0.6649 | 0.2364 | 59.7% | – | – | – |
| Elo | 625 | 0.6730 | 0.2401 | 57.9% | – | – | – |
| Final prediction, games with a line | 490 | 0.6656 | 0.2365 | 60.0% | 1.37 | 1.87 | 89.7% |
| Model only, games with a line | 490 | 0.6702 | 0.2389 | 58.2% | – | – | – |
| Betting market (de-vigged moneyline) | 490 | 0.6633 | 0.2355 | 60.6% | – | 1.88 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.9%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 66 of 107 games (62%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, December 28

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| VGK @ MIN | 3–4 | 3–4 (OT) | 56% | yes | Carter Hart / Filip Gustavsson |
| DET @ BUF | 3–4 | 6–2 | 45% | no | Michal Postava / Colten Ellis |
| NSH @ FLA | 3–4 | 2–3 (OT) | 60% | yes | Justus Annunen / Akira Schmid |
| EDM @ WSH | 3–4 | 2–4 | 60% | yes | Tristan Jarry / Logan Thompson |
| TBL @ CAR | 3–4 | 2–6 | 67% | yes | Andrei Vasilevskiy / Pyotr Kochetkov |
| SJS @ WPG | 3–4 | 5–0 | 42% | no | Alex Nedeljkovic / Stuart Skinner |
| LAK @ VAN | 4–3 | 3–2 | 68% | yes | Anton Forsberg / Kevin Lankinen |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.53 | +0.28 | 3.47 | 2.36 | 8.26 | 6.81 | 1621 |
| 2 | COL | +0.37 | +0.23 | +0.14 | 2.96 | 2.52 | 7.72 | 7.72 | 1566 |
| 3 | MIN | +0.36 | +0.09 | +0.28 | 2.82 | 2.31 | 8.21 | 7.74 | 1546 |
| 4 | VGK | +0.30 | +0.03 | +0.27 | 2.60 | 2.32 | 8.91 | 7.46 | 1519 |
| 5 | WSH | +0.29 | +0.23 | +0.06 | 3.05 | 2.60 | 7.56 | 7.62 | 1529 |
| 6 | UTA | +0.28 | +0.14 | +0.14 | 3.00 | 2.46 | 7.75 | 8.28 | 1490 |
| 7 | DAL | +0.24 | +0.02 | +0.22 | 2.68 | 2.41 | 9.40 | 7.01 | 1533 |
| 8 | TBL | +0.21 | +0.08 | +0.13 | 2.79 | 2.51 | 7.86 | 7.41 | 1512 |
| 9 | FLA | +0.17 | +0.07 | +0.10 | 2.70 | 2.57 | 9.42 | 7.52 | 1528 |
| 10 | OTT | +0.16 | -0.00 | +0.16 | 2.69 | 2.48 | 7.47 | 7.69 | 1532 |
| 11 | NJD | +0.15 | +0.06 | +0.09 | 2.73 | 2.54 | 8.85 | 7.37 | 1546 |
| 12 | PIT | +0.13 | +0.08 | +0.06 | 2.82 | 2.56 | 7.62 | 7.86 | 1476 |
| 13 | EDM | +0.10 | +0.02 | +0.09 | 2.49 | 2.57 | 9.45 | 8.20 | 1556 |
| 14 | BUF | +0.07 | +0.13 | -0.06 | 2.82 | 2.74 | 7.62 | 7.99 | 1522 |
| 15 | STL | +0.06 | +0.06 | -0.00 | 2.73 | 2.68 | 7.11 | 8.09 | 1512 |
| 16 | LAK | -0.00 | -0.08 | +0.08 | 2.51 | 2.59 | 8.41 | 7.59 | 1485 |
| 17 | MTL | -0.01 | +0.00 | -0.01 | 2.76 | 2.70 | 7.62 | 8.15 | 1519 |
| 18 | BOS | -0.05 | -0.01 | -0.04 | 2.59 | 2.73 | 7.42 | 8.06 | 1508 |
| 19 | TOR | -0.07 | -0.06 | -0.01 | 2.57 | 2.67 | 8.11 | 8.30 | 1434 |
| 20 | NYR | -0.09 | -0.06 | -0.03 | 2.56 | 2.72 | 8.47 | 8.06 | 1487 |
| 21 | PHI | -0.11 | -0.14 | +0.03 | 2.50 | 2.62 | 7.65 | 7.27 | 1480 |
| 22 | DET | -0.12 | -0.11 | -0.02 | 2.60 | 2.68 | 8.62 | 8.00 | 1477 |
| 23 | NYI | -0.15 | -0.07 | -0.08 | 2.65 | 2.80 | 7.24 | 8.88 | 1490 |
| 24 | NSH | -0.16 | +0.00 | -0.17 | 2.72 | 2.89 | 7.97 | 7.13 | 1507 |
| 25 | WPG | -0.20 | -0.08 | -0.12 | 2.56 | 2.83 | 7.89 | 8.85 | 1491 |
| 26 | CBJ | -0.22 | -0.05 | -0.17 | 2.64 | 2.86 | 7.22 | 7.94 | 1486 |
| 27 | ANA | -0.24 | +0.03 | -0.27 | 2.70 | 2.95 | 7.39 | 7.81 | 1486 |
| 28 | SEA | -0.37 | -0.17 | -0.20 | 2.25 | 2.90 | 6.99 | 8.04 | 1457 |
| 29 | CGY | -0.41 | -0.09 | -0.32 | 2.69 | 3.06 | 6.60 | 7.77 | 1438 |
| 30 | CHI | -0.43 | -0.28 | -0.16 | 2.26 | 2.81 | 6.93 | 8.04 | 1427 |
| 31 | SJS | -0.44 | -0.17 | -0.26 | 2.38 | 2.94 | 7.30 | 9.44 | 1469 |
| 32 | VAN | -0.69 | -0.30 | -0.39 | 2.17 | 3.09 | 7.26 | 8.24 | 1372 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 55% | +0.52 | +0.22 |
| WSH | Logan Thompson | 89% | +0.32 | +0.13 |
| STL | Joel Hofer | 74% | +0.28 | +0.12 |
| OTT | Linus Ullmark | 75% | +0.26 | +0.11 |
| EDM | Devon Levi | 66% | +0.22 | +0.09 |
| MTL | Jacob Fowler | 59% | +0.21 | +0.09 |
| TBL | Andrei Vasilevskiy | 45% | +0.20 | +0.08 |
| NJD | Connor Hellebuyck | 72% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 74% | +0.17 | +0.07 |
| CAR | Brandon Bussi | 61% | +0.09 | +0.04 |
| TOR | Anthony Stolarz | 57% | +0.07 | +0.03 |
| BOS | Jeremy Swayman | 61% | +0.06 | +0.03 |
| CBJ | Jet Greaves | 52% | +0.06 | +0.02 |
| COL | Scott Wedgewood | 43% | +0.01 | +0.00 |
| WPG | Stuart Skinner | 73% | +0.01 | +0.00 |
| MIN | Jesper Wallstedt | 72% | +0.00 | +0.00 |
| LAK | Anton Forsberg | 49% | -0.02 | -0.01 |
| NYR | Joonas Korpisalo | 55% | -0.05 | -0.02 |
| CHI | Spencer Knight | 68% | -0.06 | -0.03 |
| NSH | Juuse Saros | 87% | -0.10 | -0.04 |
| DET | Daniil Tarasov | 42% | -0.10 | -0.04 |
| PHI | Joseph Woll | 72% | -0.11 | -0.05 |
| FLA | Jacob Markstrom | 68% | -0.14 | -0.06 |
| BUF | Colten Ellis | 50% | -0.15 | -0.06 |
| CGY | Dustin Wolf | 59% | -0.16 | -0.07 |
| UTA | Karel Vejmelka | 73% | -0.16 | -0.07 |
| ANA | Ville Husso | 50% | -0.20 | -0.08 |
| SEA | Philipp Grubauer | 49% | -0.21 | -0.09 |
| VGK | Adin Hill | 72% | -0.22 | -0.09 |
| SJS | Yaroslav Askarov | 77% | -0.22 | -0.09 |
| VAN | Leevi Meriläinen | 66% | -0.41 | -0.17 |
| PIT | Arturs Silovs | 55% | -0.46 | -0.19 |

## Current model fit

- Fitted on 6217 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 74% on the betting line wherever there is one (fitted on 490 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
