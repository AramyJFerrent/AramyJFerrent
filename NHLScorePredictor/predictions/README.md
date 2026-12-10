# NHL score predictions

Updated Thu Dec 10, 2026 09:53 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Thursday, December 10

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | EDM @ BUF | EDM 4, BUF 3 | EDM 52% | EDM -105 / BUF +105 | 3.3 – 3.2 | 1–6 / 1–6 | 22% | EDM -1.5 31% | 6.5 / 6.5 (over 50%) | Devon Levi (expected) / Ukko-Pekka Luukkonen (expected) | EDM -118 / BUF -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | ANA @ MTL | ANA 3, MTL 4 | MTL 60% | ANA +150 / MTL -150 | 3.1 – 3.8 | 1–5 / 1–6 | 21% | MTL -1.5 40% | 6.9 / 6.5 (over 56%) | Lukas Dostal (expected) / Jacob Fowler (confirmed) | ANA +136 / MTL -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | VGK @ OTT | VGK 2, OTT 3 | OTT 55% | VGK +120 / OTT -120 | 2.8 – 3.2 | 1–5 / 1–5 | 22% | OTT -1.5 34% | 6.0 / 5.5 (over 52%) | Carter Hart (expected) / Linus Ullmark (expected) | VGK +110 / OTT -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BOS @ TBL | BOS 2, TBL 3 | TBL 59% | BOS +145 / TBL -145 | 2.7 – 3.3 | 1–5 / 1–6 | 22% | TBL -1.5 37% | 6.1 / 5.5 (over 54%) | Jeremy Swayman (expected) / Andrei Vasilevskiy (expected) | BOS +130 / TBL -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | PIT @ FLA | PIT 3, FLA 4 | FLA 60% | PIT +150 / FLA -150 | 3.0 – 3.6 | 1–5 / 1–6 | 21% | FLA -1.5 38% | 6.6 / 6.5 (over 51%) | Arturs Silovs (expected) / Jacob Markstrom (expected) | PIT +150 / FLA -180 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CGY @ NYI | CGY 2, NYI 3 | NYI 60% | CGY +145 / NYI -145 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | NYI -1.5 38% | 6.2 / 6.5 (over 45%) | Devin Cooley (expected) / Ilya Sorokin (confirmed) | CGY +145 / NYI -175 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | MIN @ CBJ | MIN 3, CBJ 2 | MIN 57% | MIN -135 / CBJ +135 | 3.2 – 2.8 | 1–6 / 1–5 | 22% | MIN -1.5 36% | 6.0 / 5.5 (over 52%) | Jesper Wallstedt (expected) / Cam Talbot (expected) | MIN -148 / CBJ +124 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CHI @ WPG | CHI 2, WPG 3 | WPG 64% | CHI +175 / WPG -175 | 2.6 – 3.5 | 1–5 / 1–6 | 20% | WPG -1.5 43% | 6.2 / 6.5 (over 44%) | Spencer Knight (expected) / Stuart Skinner (expected) | CHI +190 / WPG -230 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | STL @ UTA | STL 3, UTA 4 | UTA 56% | STL +130 / UTA -130 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | UTA -1.5 35% | 6.3 / 6.5 (over 47%) | Joel Hofer (expected) / Karel Vejmelka (expected) | STL +120 / UTA -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | NSH @ VAN | NSH 4, VAN 3 | NSH 70% | NSH -235 / VAN +235 | 4.0 – 2.6 | 2–7 / 1–5 | 19% | NSH -1.5 49% | 6.7 / 6.5 (over 52%) | Juuse Saros (expected) / Leevi Meriläinen (expected) | NSH -285 / VAN +230 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | WSH @ SEA | WSH 4, SEA 3 | WSH 62% | WSH -165 / SEA +165 | 3.7 – 2.9 | 1–6 / 1–5 | 21% | WSH -1.5 41% | 6.6 / 6.5 (over 51%) | Logan Thompson (expected) / Joey Daccord (expected) | WSH -180 / SEA +150 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Friday, December 11

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NYR @ DET | NYR 3, DET 4 | DET 51% | NYR +105 / DET -105 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | DET -1.5 31% | 6.3 | Joonas Korpisalo (expected) / John Gibson (expected) | – | no line yet (model fair DET -1.5 +225 / NYR +1.5 -225) | no line yet | no line yet |
| 7:00 PM | CGY @ PHI | CGY 3, PHI 4 | PHI 61% | CGY +155 / PHI -155 | 2.8 – 3.6 | 1–5 / 1–6 | 21% | PHI -1.5 40% | 6.4 | Dustin Wolf (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI -1.5 +155 / CGY +1.5 -155) | no line yet | no line yet |
| 7:00 PM | NYI @ CAR | NYI 2, CAR 5 | CAR 78% | NYI +360 / CAR -360 | 2.4 – 4.4 | 0–5 / 2–7 | 16% | CAR -1.5 59% | 6.8 | Semyon Varlamov (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -145 / NYI +1.5 +145) | no line yet | no line yet |
| 10:00 PM | LAK @ SJS | LAK 4, SJS 3 | LAK 63% | LAK -170 / SJS +170 | 3.5 – 2.7 | 1–6 / 1–5 | 21% | LAK -1.5 41% | 6.3 | Darcy Kuemper (expected) / Yaroslav Askarov (expected) | – | no line yet (model fair SJS +1.5 -145 / LAK -1.5 +145) | no line yet | no line yet |

\* price not posted; assumed -110.

## Saturday, December 12

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | NJD @ BOS | NJD 4, BOS 3 | NJD 53% | NJD -115 / BOS +115 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | NJD -1.5 32% | 6.2 | Connor Hellebuyck (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS +1.5 -210 / NJD -1.5 +210) | no line yet | no line yet |
| 1:00 PM | MTL @ CBJ | MTL 4, CBJ 3 | MTL 54% | MTL -115 / CBJ +115 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | MTL -1.5 33% | 6.4 | Jacob Fowler (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -205 / MTL -1.5 +205) | no line yet | no line yet |
| 3:30 PM | PIT @ TBL | PIT 3, TBL 4 | TBL 60% | PIT +155 / TBL -155 | 2.8 – 3.5 | 1–5 / 1–6 | 22% | TBL -1.5 39% | 6.3 | Sergei Murashov (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +155 / PIT +1.5 -155) | no line yet | no line yet |
| 3:30 PM | WPG @ MIN | WPG 2, MIN 3 | MIN 64% | WPG +180 / MIN -180 | 2.6 – 3.5 | 1–5 / 1–6 | 21% | MIN -1.5 42% | 6.2 | Stuart Skinner (expected) / Filip Gustavsson (expected) | – | no line yet (model fair MIN -1.5 +135 / WPG +1.5 -135) | no line yet | no line yet |
| 7:00 PM | ANA @ BUF | ANA 3, BUF 4 | BUF 61% | ANA +160 / BUF -160 | 3.2 – 3.9 | 1–6 / 1–6 | 20% | BUF -1.5 41% | 7.1 | Lukas Dostal (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF -1.5 +145 / ANA +1.5 -145) | no line yet | no line yet |
| 7:00 PM | VGK @ TOR | VGK 3, TOR 2 | VGK 58% | VGK -135 / TOR +135 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | VGK -1.5 36% | 6.1 | Carter Hart (expected) / Anthony Stolarz (expected) | – | no line yet (model fair TOR +1.5 -180 / VGK -1.5 +180) | no line yet | no line yet |
| 7:00 PM | EDM @ OTT | EDM 2, OTT 3 | OTT 57% | EDM +130 / OTT -130 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | OTT -1.5 35% | 6.1 | Devon Levi (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +185 / EDM +1.5 -185) | no line yet | no line yet |
| 7:00 PM | FLA @ DET | FLA 3, DET 2 | FLA 58% | FLA -140 / DET +140 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | FLA -1.5 37% | 6.2 | Jacob Markstrom (expected) / Daniil Tarasov (expected) | – | no line yet (model fair DET +1.5 -170 / FLA -1.5 +170) | no line yet | no line yet |
| 7:00 PM | UTA @ CHI | UTA 4, CHI 3 | UTA 64% | UTA -175 / CHI +175 | 3.6 – 2.8 | 1–6 / 1–5 | 21% | UTA -1.5 42% | 6.4 | Karel Vejmelka (expected) / Spencer Knight (expected) | – | no line yet (model fair CHI +1.5 -135 / UTA -1.5 +135) | no line yet | no line yet |
| 8:00 PM | STL @ DAL | STL 2, DAL 3 | DAL 56% | STL +130 / DAL -130 | 2.8 – 3.2 | 1–5 / 1–6 | 23% | DAL -1.5 34% | 6.0 | Joel Hofer (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +195 / STL +1.5 -195) | no line yet | no line yet |
| 9:00 PM | WSH @ COL | WSH 3, COL 4 | COL 57% | WSH +135 / COL -135 | 3.1 – 3.6 | 1–5 / 1–6 | 21% | COL -1.5 37% | 6.6 | Logan Thompson (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 +170 / WSH +1.5 -170) | no line yet | no line yet |
| 10:00 PM | VAN @ LAK | VAN 3, LAK 4 | LAK 69% | VAN +225 / LAK -225 | 2.5 – 3.7 | 1–5 / 1–6 | 19% | LAK -1.5 48% | 6.2 | Leevi Meriläinen (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK -1.5 +110 / VAN +1.5 -110) | no line yet | no line yet |
| 10:00 PM | NSH @ SEA | NSH 4, SEA 3 | NSH 54% | NSH -115 / SEA +115 | 3.4 – 3.1 | 1–6 / 1–6 | 21% | NSH -1.5 33% | 6.5 | Juuse Saros (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA +1.5 -205 / NSH -1.5 +205) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 498 | 0.6543 | 0.2311 | 63.7% | 1.39 | 1.88 | 89.4% |
| Model only (before blending) | 498 | 0.6569 | 0.2324 | 61.4% | – | – | – |
| Elo | 498 | 0.6683 | 0.2378 | 59.0% | – | – | – |
| Final prediction, games with a line | 364 | 0.6567 | 0.2322 | 63.2% | 1.39 | 1.92 | 89.3% |
| Model only, games with a line | 364 | 0.6603 | 0.2340 | 60.2% | – | – | – |
| Betting market (de-vigged moneyline) | 364 | 0.6547 | 0.2312 | 63.2% | – | 1.91 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 20.7%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 50 of 75 games (67%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 9

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| DET @ NJD | 2–3 | 1–7 | 65% | no | Daniil Tarasov / Connor Hellebuyck |
| TOR @ DAL | 2–3 | 0–3 | 63% | no | Anthony Stolarz / Jake Oettinger |
| SJS @ LAK | 2–3 | 3–6 | 67% | yes | Alex Nedeljkovic / Darcy Kuemper |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.84 | +0.57 | +0.27 | 3.57 | 2.40 | 8.70 | 7.00 | 1611 |
| 2 | TBL | +0.41 | +0.17 | +0.24 | 2.93 | 2.39 | 7.98 | 7.62 | 1533 |
| 3 | COL | +0.40 | +0.29 | +0.11 | 3.01 | 2.58 | 7.74 | 8.09 | 1576 |
| 4 | UTA | +0.32 | +0.20 | +0.13 | 3.09 | 2.46 | 8.16 | 8.63 | 1492 |
| 5 | VGK | +0.32 | +0.08 | +0.24 | 2.69 | 2.39 | 9.23 | 7.72 | 1538 |
| 6 | MIN | +0.30 | +0.04 | +0.25 | 2.71 | 2.39 | 8.50 | 7.96 | 1561 |
| 7 | NJD | +0.28 | +0.11 | +0.18 | 2.77 | 2.44 | 9.30 | 7.47 | 1560 |
| 8 | OTT | +0.28 | +0.06 | +0.22 | 2.81 | 2.41 | 7.74 | 8.03 | 1542 |
| 9 | WSH | +0.23 | +0.20 | +0.03 | 2.98 | 2.63 | 7.92 | 7.78 | 1514 |
| 10 | DAL | +0.18 | -0.06 | +0.24 | 2.55 | 2.42 | 9.40 | 7.11 | 1537 |
| 11 | PIT | +0.17 | +0.12 | +0.06 | 2.91 | 2.57 | 7.96 | 7.87 | 1476 |
| 12 | FLA | +0.11 | +0.00 | +0.10 | 2.57 | 2.58 | 9.34 | 7.62 | 1521 |
| 13 | EDM | +0.10 | +0.03 | +0.07 | 2.46 | 2.59 | 9.62 | 8.17 | 1547 |
| 14 | LAK | +0.08 | -0.14 | +0.21 | 2.42 | 2.42 | 8.58 | 8.15 | 1484 |
| 15 | MTL | +0.04 | +0.04 | +0.00 | 2.90 | 2.69 | 7.78 | 8.40 | 1508 |
| 16 | BUF | +0.01 | +0.10 | -0.09 | 2.74 | 2.78 | 8.18 | 8.39 | 1512 |
| 17 | STL | -0.02 | +0.04 | -0.06 | 2.70 | 2.78 | 7.23 | 8.17 | 1518 |
| 18 | BOS | -0.04 | +0.02 | -0.06 | 2.68 | 2.77 | 7.53 | 8.13 | 1514 |
| 19 | NYR | -0.08 | -0.02 | -0.06 | 2.67 | 2.76 | 8.72 | 8.09 | 1483 |
| 20 | TOR | -0.09 | -0.08 | -0.01 | 2.47 | 2.68 | 8.48 | 8.42 | 1454 |
| 21 | NSH | -0.10 | +0.01 | -0.11 | 2.75 | 2.82 | 7.85 | 7.45 | 1502 |
| 22 | CBJ | -0.14 | -0.06 | -0.08 | 2.67 | 2.78 | 7.56 | 8.39 | 1488 |
| 23 | PHI | -0.15 | -0.16 | +0.01 | 2.54 | 2.65 | 7.96 | 7.44 | 1464 |
| 24 | DET | -0.15 | -0.13 | -0.02 | 2.62 | 2.69 | 8.64 | 8.47 | 1458 |
| 25 | WPG | -0.22 | -0.10 | -0.12 | 2.50 | 2.85 | 8.18 | 8.91 | 1489 |
| 26 | NYI | -0.22 | -0.09 | -0.14 | 2.63 | 2.89 | 7.14 | 8.74 | 1486 |
| 27 | ANA | -0.28 | +0.04 | -0.32 | 2.73 | 3.00 | 7.69 | 8.06 | 1475 |
| 28 | CGY | -0.30 | -0.08 | -0.22 | 2.68 | 2.93 | 6.87 | 7.81 | 1449 |
| 29 | SEA | -0.40 | -0.19 | -0.21 | 2.26 | 2.91 | 6.99 | 8.35 | 1468 |
| 30 | SJS | -0.57 | -0.20 | -0.38 | 2.42 | 3.03 | 7.44 | 9.62 | 1435 |
| 31 | CHI | -0.57 | -0.32 | -0.26 | 2.17 | 2.94 | 7.08 | 8.18 | 1428 |
| 32 | VAN | -0.78 | -0.31 | -0.47 | 2.14 | 3.15 | 7.40 | 8.68 | 1377 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 70% | +0.50 | +0.21 |
| STL | Joel Hofer | 71% | +0.29 | +0.12 |
| WSH | Logan Thompson | 78% | +0.28 | +0.12 |
| MTL | Jacob Fowler | 66% | +0.27 | +0.11 |
| COL | Mackenzie Blackwood | 49% | +0.25 | +0.10 |
| OTT | Linus Ullmark | 63% | +0.23 | +0.10 |
| BOS | Jeremy Swayman | 79% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 77% | +0.21 | +0.09 |
| DAL | Jake Oettinger | 76% | +0.21 | +0.09 |
| NJD | Connor Hellebuyck | 71% | +0.19 | +0.08 |
| MIN | Jesper Wallstedt | 77% | +0.16 | +0.07 |
| CGY | Devin Cooley | 51% | +0.12 | +0.05 |
| EDM | Devon Levi | 66% | +0.08 | +0.03 |
| TOR | Anthony Stolarz | 52% | +0.07 | +0.03 |
| CAR | Pyotr Kochetkov | 60% | +0.05 | +0.02 |
| CHI | Spencer Knight | 77% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 62% | +0.02 | +0.01 |
| DET | Daniil Tarasov | 49% | -0.00 | -0.00 |
| NYR | Dylan Garand | 53% | -0.05 | -0.02 |
| BUF | Ukko-Pekka Luukkonen | 56% | -0.07 | -0.03 |
| CBJ | Cam Talbot | 57% | -0.10 | -0.04 |
| NSH | Juuse Saros | 72% | -0.12 | -0.05 |
| VGK | Carter Hart | 51% | -0.13 | -0.05 |
| PHI | Joseph Woll | 61% | -0.17 | -0.07 |
| FLA | Jacob Markstrom | 65% | -0.20 | -0.08 |
| LAK | Darcy Kuemper | 65% | -0.21 | -0.09 |
| UTA | Karel Vejmelka | 60% | -0.21 | -0.09 |
| SEA | Joey Daccord | 46% | -0.23 | -0.10 |
| SJS | Yaroslav Askarov | 68% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 53% | -0.42 | -0.17 |
| ANA | Lukas Dostal | 53% | -0.42 | -0.18 |
| VAN | Leevi Meriläinen | 68% | -0.49 | -0.21 |

## Current model fit

- Fitted on 6090 games from 2022-23 to 2026-27.
- Home ice: +2.7% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.1% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 70% on the betting line wherever there is one (fitted on 364 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
