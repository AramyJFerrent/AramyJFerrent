# NHL score predictions

Updated Wed Dec 30, 2026 10:00 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Thursday, December 31

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | PIT @ OTT | PIT 3, OTT 4 | OTT 64% | PIT +175 / OTT -175 | 2.7 – 3.6 | 1–5 / 1–6 | 22% | OTT -1.5 42% | 6.2 / 6.5 (over 46%) | Arturs Silovs (expected) / Linus Ullmark (expected) | PIT +170 / OTT -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 2:00 PM | CAR @ DET | CAR 4, DET 3 | CAR 71% | CAR -250 / DET +250 | 3.9 – 2.4 | 1–6 / 1–5 | 19% | CAR -1.5 51% | 6.3 / 6.5 (over 47%) | Pyotr Kochetkov (expected) / Michal Postava (expected) | CAR -278 / DET +225 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 2:00 PM | MTL @ TBL | MTL 2, TBL 3 | TBL 55% | MTL +120 / TBL -120 | 2.8 – 3.1 | 1–5 / 1–5 | 23% | TBL -1.5 33% | 5.9 / 5.5 (over 51%) | Jacob Fowler (expected) / Andrei Vasilevskiy (expected) | MTL -102 / TBL -118 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 2:00 PM | WSH @ CBJ | WSH 4, CBJ 3 | WSH 51% | WSH -105 / CBJ +105 | 3.3 – 3.3 | 1–6 / 1–6 | 21% | WSH -1.5 31% | 6.6 / 6.5 (over 51%) | Charlie Lindgren (confirmed) / Jet Greaves (expected) | WSH -118 / CBJ -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:00 PM | STL @ VGK | STL 3, VGK 4 | VGK 57% | STL +130 / VGK -130 | 2.9 – 3.4 | 1–5 / 1–6 | 22% | VGK -1.5 35% | 6.3 / 6.5 (over 46%) | Joel Hofer (expected) / Carter Hart (expected) | STL +130 / VGK -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 6:00 PM | COL @ UTA | COL 4, UTA 3 | COL 53% | COL -115 / UTA +115 | 3.3 – 3.0 | 1–6 / 1–5 | 21% | COL -1.5 34% | 6.3 / 6.5 (over 47%) | Scott Wedgewood (expected) / Karel Vejmelka (confirmed) | COL -130 / UTA +110 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | WPG @ CGY | WPG 4, CGY 3 | WPG 55% | WPG -120 / CGY +120 | 3.4 – 3.0 | 1–6 / 1–5 | 21% | WPG -1.5 34% | 6.4 / 6.5 (over 48%) | Stuart Skinner (expected) / Dustin Wolf (expected) | WPG -135 / CGY +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NYR @ DAL | NYR 2, DAL 3 | DAL 60% | NYR +150 / DAL -150 | 2.7 – 3.3 | 1–5 / 1–6 | 21% | DAL -1.5 38% | 5.9 / 5.5 (over 51%) | Joonas Korpisalo (expected) / Jake Oettinger (expected) | NYR +136 / DAL -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Friday, January 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | FLA @ NSH | FLA 4, NSH 3 | FLA 55% | FLA -120 / NSH +120 | 3.4 – 3.1 | 1–6 / 1–5 | 22% | FLA -1.5 34% | 6.5 | Jacob Markstrom (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH +1.5 -195 / FLA -1.5 +195) | no line yet | no line yet |
| 3:00 PM | BOS @ CHI | BOS 3, CHI 2 | BOS 59% | BOS -140 / CHI +140 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | BOS -1.5 37% | 6.2 | Jeremy Swayman (expected) / Spencer Knight (expected) | – | no line yet (model fair CHI +1.5 -170 / BOS -1.5 +170) | no line yet | no line yet |
| 4:00 PM | NJD @ ANA | NJD 4, ANA 3 | NJD 60% | NJD -150 / ANA +150 | 3.7 – 3.0 | 1–6 / 1–5 | 22% | NJD -1.5 39% | 6.8 | Connor Hellebuyck (expected) / Lukas Dostal (expected) | – | no line yet (model fair ANA +1.5 -155 / NJD -1.5 +155) | no line yet | no line yet |
| 4:00 PM | PHI @ SJS | PHI 4, SJS 3 | PHI 54% | PHI -115 / SJS +115 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | PHI -1.5 33% | 6.2 | Joseph Woll (expected) / Alex Nedeljkovic (expected) | – | no line yet (model fair SJS +1.5 -200 / PHI -1.5 +200) | no line yet | no line yet |
| 6:00 PM | MIN @ PIT | MIN 3, PIT 2 | MIN 61% | MIN -155 / PIT +155 | 3.4 – 2.7 | 1–6 / 1–5 | 21% | MIN -1.5 39% | 6.2 | Jesper Wallstedt (expected) / Sergei Murashov (expected) | – | no line yet (model fair PIT +1.5 -155 / MIN -1.5 +155) | no line yet | no line yet |

\* price not posted; assumed -110.

## Saturday, January 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | MTL @ FLA | MTL 2, FLA 3 | FLA 54% | MTL +115 / FLA -115 | 2.9 – 3.2 | 1–5 / 1–6 | 23% | FLA -1.5 32% | 6.1 | Jacob Fowler (expected) / Akira Schmid (expected) | – | no line yet (model fair FLA -1.5 +215 / MTL +1.5 -215) | no line yet | no line yet |
| 3:30 PM | EDM @ DET | EDM 3, DET 2 | EDM 55% | EDM -125 / DET +125 | 3.2 – 2.8 | 1–6 / 1–5 | 22% | EDM -1.5 33% | 6.0 | Devon Levi (expected) / Michal Postava (expected) | – | no line yet (model fair DET +1.5 -200 / EDM -1.5 +200) | no line yet | no line yet |
| 7:00 PM | BUF @ TBL | BUF 3, TBL 4 | TBL 55% | BUF +120 / TBL -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | TBL -1.5 34% | 6.4 | Ukko-Pekka Luukkonen (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +200 / BUF +1.5 -200) | no line yet | no line yet |
| 7:00 PM | OTT @ WSH | OTT 2, WSH 3 | WSH 53% | OTT +115 / WSH -115 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | WSH -1.5 32% | 6.2 | Linus Ullmark (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +215 / OTT +1.5 -215) | no line yet | no line yet |
| 7:00 PM | NSH @ CAR | NSH 2, CAR 5 | CAR 79% | NSH +380 / CAR -380 | 2.4 – 4.4 | 0–5 / 2–7 | 16% | CAR -1.5 59% | 6.8 | Justus Annunen (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -145 / NSH +1.5 +145) | no line yet | no line yet |
| 7:00 PM | BOS @ CBJ | BOS 3, CBJ 4 | CBJ 54% | BOS +115 / CBJ -115 | 3.1 – 3.3 | 1–5 / 1–6 | 22% | CBJ -1.5 32% | 6.3 | Michael DiPietro (expected) / Jet Greaves (expected) | – | no line yet (model fair CBJ -1.5 +210 / BOS +1.5 -210) | no line yet | no line yet |
| 7:00 PM | STL @ MIN | STL 3, MIN 4 | MIN 56% | STL +130 / MIN -130 | 3.0 – 3.4 | 1–5 / 1–6 | 22% | MIN -1.5 35% | 6.4 | Jordan Binnington (expected) / Filip Gustavsson (expected) | – | no line yet (model fair MIN -1.5 +185 / STL +1.5 -185) | no line yet | no line yet |
| 7:00 PM | CGY @ WPG | CGY 3, WPG 4 | WPG 57% | CGY +135 / WPG -135 | 3.1 – 3.5 | 1–5 / 1–6 | 21% | WPG -1.5 37% | 6.6 | Dustin Wolf (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG -1.5 +175 / CGY +1.5 -175) | no line yet | no line yet |
| 7:00 PM | TOR @ SJS | TOR 4, SJS 3 | TOR 62% | TOR -160 / SJS +160 | 3.5 – 2.8 | 1–6 / 1–5 | 21% | TOR -1.5 40% | 6.3 | Anthony Stolarz (expected) / Eric Comrie (expected) | – | no line yet (model fair SJS +1.5 -150 / TOR -1.5 +150) | no line yet | no line yet |
| 8:00 PM | CHI @ DAL | CHI 2, DAL 3 | DAL 72% | CHI +260 / DAL -260 | 2.2 – 3.7 | 0–4 / 1–6 | 20% | DAL -1.5 50% | 5.9 | Drew Commesso (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +100 / CHI +1.5 -100) | no line yet | no line yet |
| 9:00 PM | NJD @ LAK | NJD 2, LAK 3 | LAK 54% | NJD +120 / LAK -120 | 3.0 – 3.2 | 1–5 / 1–6 | 21% | LAK -1.5 33% | 6.2 | Jake Allen (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK -1.5 +200 / NJD +1.5 -200) | no line yet | no line yet |
| 10:00 PM | VAN @ UTA | VAN 3, UTA 4 | UTA 76% | VAN +310 / UTA -310 | 2.4 – 4.2 | 1–5 / 2–7 | 17% | UTA -1.5 55% | 6.7 | Leevi Meriläinen (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA -1.5 -125 / VAN +1.5 +125) | no line yet | no line yet |
| 10:00 PM | COL @ VGK | COL 3, VGK 2 | COL 50% | COL -100 / VGK +100 | 3.1 – 3.1 | 1–5 / 1–5 | 22% | COL -1.5 29% | 6.2 | Scott Wedgewood (expected) / Carter Hart (expected) | – | no line yet (model fair VGK +1.5 -245 / COL -1.5 +245) | no line yet | no line yet |
| 10:00 PM | NYI @ SEA | NYI 4, SEA 3 | NYI 57% | NYI -130 / SEA +130 | 3.3 – 2.9 | 1–6 / 1–5 | 23% | NYI -1.5 35% | 6.2 | Ilya Sorokin (expected) / Philipp Grubauer (expected) | – | no line yet (model fair SEA +1.5 -185 / NYI -1.5 +185) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 636 | 0.6608 | 0.2342 | 61.3% | 1.38 | 1.84 | 89.8% |
| Model only (before blending) | 636 | 0.6647 | 0.2362 | 59.9% | – | – | – |
| Elo | 636 | 0.6730 | 0.2401 | 57.9% | – | – | – |
| Final prediction, games with a line | 501 | 0.6648 | 0.2361 | 60.3% | 1.37 | 1.87 | 89.8% |
| Model only, games with a line | 501 | 0.6697 | 0.2387 | 58.5% | – | – | – |
| Betting market (de-vigged moneyline) | 501 | 0.6623 | 0.2349 | 60.9% | – | 1.88 | – |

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

### Results, Tuesday, December 29

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| CBJ @ MTL | 2–3 | 4–3 | 45% | yes | Jet Greaves / Jakub Dobes |
| DAL @ OTT | 2–3 | 2–5 | 56% | yes | Jake Oettinger / Linus Ullmark |
| NSH @ TBL | 2–3 | 5–4 (SO) | 45% | yes | Juuse Saros / Dennis Hildeby |
| DET @ NYR | 2–3 | 4–5 | 59% | yes | Daniil Tarasov / Dylan Garand |
| CAR @ PIT | 4–3 | 7–4 | 66% | no | Brandon Bussi / Sergei Murashov |
| VGK @ CHI | 4–3 | 5–2 | 60% | yes | Adin Hill / Spencer Knight |
| SJS @ CGY | 3–4 | 1–5 | 54% | yes | Eric Comrie / Dustin Wolf |
| STL @ COL | 3–4 | 3–5 | 62% | yes | Joel Hofer / Scott Wedgewood |
| NJD @ UTA | 3–4 | 2–5 | 51% | yes | Connor Hellebuyck / Karel Vejmelka |
| PHI @ SEA | 4–3 | 1–3 | 43% | yes | Dan Vladar / Philipp Grubauer |
| TOR @ ANA | 4–3 | 5–2 | 51% | yes | Anthony Stolarz / Lukas Dostal |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.85 | +0.55 | +0.29 | 3.47 | 2.33 | 8.20 | 6.74 | 1625 |
| 2 | COL | +0.39 | +0.24 | +0.16 | 2.95 | 2.49 | 7.62 | 7.68 | 1569 |
| 3 | MIN | +0.36 | +0.09 | +0.28 | 2.81 | 2.30 | 8.20 | 7.73 | 1546 |
| 4 | UTA | +0.31 | +0.16 | +0.15 | 3.01 | 2.44 | 7.69 | 8.22 | 1496 |
| 5 | VGK | +0.29 | +0.02 | +0.27 | 2.58 | 2.32 | 8.84 | 7.55 | 1523 |
| 6 | WSH | +0.29 | +0.24 | +0.05 | 3.05 | 2.60 | 7.54 | 7.61 | 1529 |
| 7 | DAL | +0.24 | +0.02 | +0.22 | 2.69 | 2.40 | 9.39 | 7.10 | 1528 |
| 8 | TBL | +0.19 | +0.07 | +0.11 | 2.76 | 2.54 | 7.80 | 7.39 | 1509 |
| 9 | FLA | +0.16 | +0.07 | +0.09 | 2.69 | 2.57 | 9.40 | 7.50 | 1528 |
| 10 | OTT | +0.16 | +0.01 | +0.15 | 2.68 | 2.49 | 7.56 | 7.68 | 1537 |
| 11 | NJD | +0.13 | +0.05 | +0.08 | 2.71 | 2.55 | 8.80 | 7.29 | 1540 |
| 12 | PIT | +0.12 | +0.08 | +0.05 | 2.80 | 2.56 | 7.54 | 7.79 | 1472 |
| 13 | EDM | +0.10 | +0.02 | +0.08 | 2.49 | 2.57 | 9.44 | 8.19 | 1556 |
| 14 | BUF | +0.07 | +0.13 | -0.06 | 2.81 | 2.74 | 7.60 | 7.97 | 1522 |
| 15 | STL | +0.05 | +0.05 | +0.00 | 2.70 | 2.67 | 7.08 | 7.99 | 1509 |
| 16 | LAK | -0.01 | -0.08 | +0.08 | 2.51 | 2.59 | 8.39 | 7.57 | 1485 |
| 17 | MTL | -0.02 | +0.01 | -0.03 | 2.77 | 2.72 | 7.60 | 8.09 | 1516 |
| 18 | TOR | -0.05 | -0.05 | +0.00 | 2.60 | 2.65 | 8.11 | 8.26 | 1441 |
| 19 | BOS | -0.05 | -0.01 | -0.04 | 2.59 | 2.73 | 7.41 | 8.05 | 1508 |
| 20 | NYR | -0.07 | -0.05 | -0.02 | 2.55 | 2.70 | 8.54 | 7.99 | 1489 |
| 21 | PHI | -0.13 | -0.16 | +0.03 | 2.49 | 2.62 | 7.58 | 7.21 | 1476 |
| 22 | NSH | -0.13 | +0.01 | -0.14 | 2.74 | 2.85 | 7.96 | 7.06 | 1511 |
| 23 | DET | -0.14 | -0.11 | -0.02 | 2.58 | 2.67 | 8.53 | 8.07 | 1474 |
| 24 | NYI | -0.15 | -0.07 | -0.08 | 2.65 | 2.80 | 7.23 | 8.86 | 1490 |
| 25 | WPG | -0.20 | -0.08 | -0.12 | 2.56 | 2.83 | 7.87 | 8.83 | 1491 |
| 26 | CBJ | -0.22 | -0.03 | -0.19 | 2.66 | 2.88 | 7.16 | 7.92 | 1489 |
| 27 | ANA | -0.28 | +0.02 | -0.30 | 2.69 | 2.97 | 7.35 | 7.82 | 1479 |
| 28 | SEA | -0.36 | -0.17 | -0.19 | 2.25 | 2.88 | 6.93 | 7.97 | 1462 |
| 29 | CGY | -0.39 | -0.09 | -0.31 | 2.66 | 3.04 | 6.56 | 7.78 | 1444 |
| 30 | CHI | -0.43 | -0.28 | -0.15 | 2.26 | 2.79 | 7.03 | 7.97 | 1423 |
| 31 | SJS | -0.44 | -0.19 | -0.25 | 2.35 | 2.91 | 7.31 | 9.40 | 1463 |
| 32 | VAN | -0.70 | -0.30 | -0.40 | 2.17 | 3.09 | 7.25 | 8.22 | 1372 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 55% | +0.52 | +0.22 |
| WSH | Logan Thompson | 89% | +0.32 | +0.14 |
| OTT | Linus Ullmark | 77% | +0.28 | +0.12 |
| STL | Joel Hofer | 76% | +0.25 | +0.11 |
| EDM | Devon Levi | 66% | +0.23 | +0.09 |
| MTL | Jacob Fowler | 55% | +0.21 | +0.09 |
| TBL | Andrei Vasilevskiy | 63% | +0.20 | +0.08 |
| NJD | Connor Hellebuyck | 74% | +0.16 | +0.07 |
| DAL | Jake Oettinger | 77% | +0.14 | +0.06 |
| CBJ | Jet Greaves | 56% | +0.11 | +0.04 |
| CAR | Pyotr Kochetkov | 58% | +0.08 | +0.03 |
| BOS | Jeremy Swayman | 61% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 73% | +0.01 | +0.00 |
| MIN | Jesper Wallstedt | 72% | +0.01 | +0.00 |
| COL | Scott Wedgewood | 48% | -0.01 | -0.00 |
| LAK | Anton Forsberg | 49% | -0.02 | -0.01 |
| NYR | Joonas Korpisalo | 51% | -0.05 | -0.02 |
| CHI | Spencer Knight | 71% | -0.09 | -0.04 |
| PHI | Joseph Woll | 66% | -0.11 | -0.04 |
| CGY | Dustin Wolf | 63% | -0.12 | -0.05 |
| NSH | Juuse Saros | 73% | -0.13 | -0.06 |
| FLA | Jacob Markstrom | 68% | -0.14 | -0.06 |
| DET | Daniil Tarasov | 37% | -0.14 | -0.06 |
| BUF | Colten Ellis | 50% | -0.15 | -0.06 |
| UTA | Karel Vejmelka | 76% | -0.16 | -0.07 |
| ANA | Ville Husso | 46% | -0.19 | -0.08 |
| VGK | Adin Hill | 53% | -0.19 | -0.08 |
| SJS | Yaroslav Askarov | 51% | -0.22 | -0.09 |
| TOR | Sergei Bobrovsky | 63% | -0.24 | -0.10 |
| SEA | Joey Daccord | 52% | -0.29 | -0.12 |
| VAN | Leevi Meriläinen | 66% | -0.41 | -0.17 |
| PIT | Arturs Silovs | 50% | -0.46 | -0.19 |

## Current model fit

- Fitted on 6228 games from 2022-23 to 2026-27.
- Home ice: +2.5% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.4% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 75% on the betting line wherever there is one (fitted on 501 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
