# NHL score predictions

Updated Thu Dec 17, 2026 09:43 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Friday, December 18

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | CHI @ OTT | CHI 2, OTT 3 | OTT 75% | CHI +295 / OTT -295 | 2.2 – 3.8 | 0–4 / 1–6 | 19% | OTT -1.5 53% | 5.9 / 5.5 (over 52%) | Spencer Knight (expected) / Linus Ullmark (expected) | CHI +280 / OTT -355 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NSH @ NYR | NSH 4, NYR 3 | NSH 50% | NSH -100 / NYR +100 | 3.2 – 3.2 | 1–6 / 1–6 | 22% | NSH -1.5 30% | 6.4 / 6.5 (over 48%) | Juuse Saros (expected) / Joonas Korpisalo (expected) | NSH -118 / NYR -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | DET @ PHI | DET 2, PHI 3 | PHI 60% | DET +150 / PHI -150 | 2.7 – 3.4 | 1–5 / 1–6 | 22% | PHI -1.5 38% | 6.1 / 5.5 (over 53%) | Daniil Tarasov (expected) / Joseph Woll (expected) | DET +145 / PHI -175 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | SEA @ PIT | SEA 3, PIT 4 | PIT 62% | SEA +165 / PIT -165 | 2.8 – 3.6 | 1–5 / 1–6 | 21% | PIT -1.5 41% | 6.4 / 6.5 (over 49%) | Joey Daccord (expected) / Arturs Silovs (expected) | SEA +154 / PIT -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | MTL @ BUF | MTL 4, BUF 3 | MTL 51% | MTL -105 / BUF +105 | 3.3 – 3.2 | 1–6 / 1–6 | 22% | MTL -1.5 30% | 6.5 / 6.5 (over 49%) | Jacob Fowler (expected) / Colten Ellis (expected) | MTL -118 / BUF -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | ANA @ MIN | ANA 3, MIN 4 | MIN 63% | ANA +175 / MIN -175 | 2.9 – 3.8 | 1–5 / 1–6 | 20% | MIN -1.5 43% | 6.6 / 6.5 (over 52%) | Ville Husso (expected) / Filip Gustavsson (confirmed) | ANA +160 / MIN -192 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | CAR @ COL | CAR 4, COL 3 | CAR 52% | CAR -105 / COL +105 | 3.3 – 3.2 | 1–6 / 1–6 | 21% | CAR -1.5 32% | 6.6 / 6.5 (over 51%) | Brandon Bussi (expected) / Scott Wedgewood (expected) | CAR -125 / COL +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | NYI @ VGK | NYI 2, VGK 3 | VGK 61% | NYI +155 / VGK -155 | 2.7 – 3.4 | 1–5 / 1–6 | 22% | VGK -1.5 39% | 6.2 / 6.5 (over 44%) | Ilya Sorokin (expected) / Carter Hart (expected) | NYI +154 / VGK -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Saturday, December 19

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 59% | BOS +140 / NJD -140 | 2.9 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 37% | 6.3 | Jeremy Swayman (expected) / Connor Hellebuyck (expected) | – | no line yet (model fair NJD -1.5 +170 / BOS +1.5 -170) | no line yet | no line yet |
| 1:00 PM | CGY @ FLA | CGY 3, FLA 4 | FLA 64% | CGY +180 / FLA -180 | 2.8 – 3.7 | 1–5 / 1–6 | 21% | FLA -1.5 43% | 6.5 | Dustin Wolf (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +130 / CGY +1.5 -130) | no line yet | no line yet |
| 3:30 PM | UTA @ EDM | UTA 2, EDM 3 | EDM 52% | UTA +110 / EDM -110 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | EDM -1.5 31% | 6.2 | Karel Vejmelka (expected) / Devon Levi (expected) | – | no line yet (model fair EDM -1.5 +220 / UTA +1.5 -220) | no line yet | no line yet |
| 7:00 PM | TBL @ TOR | TBL 3, TOR 2 | TBL 58% | TBL -140 / TOR +140 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | TBL -1.5 36% | 6.0 | Andrei Vasilevskiy (expected) / Anthony Stolarz (expected) | – | no line yet (model fair TOR +1.5 -175 / TBL -1.5 +175) | no line yet | no line yet |
| 7:00 PM | STL @ WSH | STL 3, WSH 4 | WSH 60% | STL +155 / WSH -155 | 2.8 – 3.5 | 1–5 / 1–6 | 22% | WSH -1.5 39% | 6.3 | Joel Hofer (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +155 / STL +1.5 -155) | no line yet | no line yet |
| 7:00 PM | LAK @ CBJ | LAK 4, CBJ 3 | LAK 50% | LAK -100 / CBJ +100 | 3.1 – 3.1 | 1–5 / 1–5 | 21% | LAK -1.5 30% | 6.2 | Darcy Kuemper (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -235 / LAK -1.5 +235) | no line yet | no line yet |
| 7:00 PM | MTL @ MIN | MTL 2, MIN 3 | MIN 59% | MTL +140 / MIN -140 | 2.7 – 3.2 | 1–5 / 1–6 | 23% | MIN -1.5 36% | 5.9 | Jakub Dobes (expected) / Jesper Wallstedt (confirmed) | – | no line yet (model fair MIN -1.5 +180 / MTL +1.5 -180) | no line yet | no line yet |
| 7:00 PM | DAL @ WPG | DAL 3, WPG 2 | DAL 58% | DAL -140 / WPG +140 | 3.3 – 2.8 | 1–6 / 1–5 | 22% | DAL -1.5 36% | 6.1 | Jake Oettinger (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG +1.5 -175 / DAL -1.5 +175) | no line yet | no line yet |
| 10:00 PM | SJS @ VAN | SJS 4, VAN 3 | SJS 55% | SJS -125 / VAN +125 | 3.6 – 3.2 | 1–6 / 1–6 | 21% | SJS -1.5 35% | 6.8 | Yaroslav Askarov (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -185 / SJS -1.5 +185) | no line yet | no line yet |

\* price not posted; assumed -110.

## Sunday, December 20

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 AM | OTT @ CHI | OTT 3, CHI 2 | OTT 69% | OTT -225 / CHI +225 | 3.7 – 2.4 | 1–6 / 1–5 | 20% | OTT -1.5 48% | 6.1 | Linus Ullmark (63%?) / Spencer Knight (73%?) | – | no line yet (model fair CHI +1.5 -110 / OTT -1.5 +110) | no line yet | no line yet |
| 1:00 PM | PHI @ BOS | PHI 3, BOS 4 | BOS 52% | PHI +110 / BOS -110 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | BOS -1.5 31% | 6.3 | Joseph Woll (expected) / Michael DiPietro (expected) | – | no line yet (model fair BOS -1.5 +220 / PHI +1.5 -220) | no line yet | no line yet |
| 5:00 PM | TBL @ DET | TBL 4, DET 3 | TBL 54% | TBL -120 / DET +120 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | TBL -1.5 33% | 6.2 | Dennis Hildeby (expected) / John Gibson (expected) | – | no line yet (model fair DET +1.5 -200 / TBL -1.5 +200) | no line yet | no line yet |
| 5:00 PM | DAL @ WPG | DAL 3, WPG 2 | DAL 57% | DAL -130 / WPG +130 | 3.2 – 2.8 | 1–6 / 1–5 | 22% | DAL -1.5 35% | 6.0 | Casey DeSmith (expected) / Nico Daws (expected) | – | no line yet (model fair WPG +1.5 -180 / DAL -1.5 +180) | no line yet | no line yet |
| 6:00 PM | LAK @ BUF | LAK 2, BUF 3 | BUF 61% | LAK +160 / BUF -160 | 2.7 – 3.4 | 1–5 / 1–6 | 21% | BUF -1.5 40% | 6.2 | Anton Forsberg (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF -1.5 +150 / LAK +1.5 -150) | no line yet | no line yet |
| 7:00 PM | NSH @ NJD | NSH 3, NJD 4 | NJD 57% | NSH +135 / NJD -135 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 36% | 6.4 | Juuse Saros (expected) / Jake Allen (expected) | – | no line yet (model fair NJD -1.5 +180 / NSH +1.5 -180) | no line yet | no line yet |
| 7:00 PM | NYR @ NYI | NYR 3, NYI 4 | NYI 54% | NYR +115 / NYI -115 | 3.1 – 3.3 | 1–5 / 1–6 | 21% | NYI -1.5 32% | 6.4 | Joonas Korpisalo (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI -1.5 +210 / NYR +1.5 -210) | no line yet | no line yet |
| 7:00 PM | ANA @ EDM | ANA 3, EDM 4 | EDM 57% | ANA +135 / EDM -135 | 3.0 – 3.5 | 1–5 / 1–6 | 22% | EDM -1.5 36% | 6.5 | Ville Husso (expected) / Tristan Jarry (expected) | – | no line yet (model fair EDM -1.5 +175 / ANA +1.5 -175) | no line yet | no line yet |
| 8:00 PM | SEA @ COL | SEA 3, COL 4 | COL 70% | SEA +230 / COL -230 | 2.6 – 3.9 | 1–5 / 1–6 | 19% | COL -1.5 49% | 6.6 | Philipp Grubauer (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 +105 / SEA +1.5 -105) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 550 | 0.6551 | 0.2315 | 62.7% | 1.38 | 1.88 | 89.3% |
| Model only (before blending) | 550 | 0.6587 | 0.2333 | 61.1% | – | – | – |
| Elo | 550 | 0.6708 | 0.2390 | 58.4% | – | – | – |
| Final prediction, games with a line | 416 | 0.6575 | 0.2326 | 62.0% | 1.38 | 1.92 | 89.2% |
| Model only, games with a line | 416 | 0.6622 | 0.2350 | 59.9% | – | – | – |
| Betting market (de-vigged moneyline) | 416 | 0.6554 | 0.2316 | 62.3% | – | 1.92 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.0%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 56 of 89 games (63%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 16

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| NYR @ PHI | 2–3 | 2–4 | 56% | yes | Dylan Garand / Joseph Woll |
| NYI @ COL | 3–4 | 3–5 | 69% | yes | Semyon Varlamov / Ilya Nabokov |
| VAN @ ANA | 3–4 | 2–4 | 67% | yes | Leevi Meriläinen / Ville Husso |
| SJS @ VGK | 3–4 | 4–3 (SO) | 31% | yes | Yaroslav Askarov / Adin Hill |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.82 | +0.56 | +0.26 | 3.50 | 2.39 | 8.44 | 6.79 | 1621 |
| 2 | COL | +0.39 | +0.24 | +0.14 | 2.95 | 2.53 | 7.81 | 7.90 | 1570 |
| 3 | TBL | +0.38 | +0.15 | +0.22 | 2.89 | 2.39 | 7.84 | 7.51 | 1523 |
| 4 | MIN | +0.35 | +0.08 | +0.27 | 2.79 | 2.34 | 8.34 | 7.81 | 1559 |
| 5 | UTA | +0.31 | +0.17 | +0.14 | 3.01 | 2.46 | 7.92 | 8.39 | 1503 |
| 6 | VGK | +0.31 | +0.05 | +0.26 | 2.62 | 2.33 | 8.96 | 7.58 | 1526 |
| 7 | WSH | +0.28 | +0.21 | +0.07 | 2.98 | 2.58 | 7.71 | 7.70 | 1530 |
| 8 | NJD | +0.26 | +0.10 | +0.16 | 2.74 | 2.45 | 9.11 | 7.26 | 1561 |
| 9 | OTT | +0.25 | +0.03 | +0.22 | 2.74 | 2.41 | 7.47 | 7.80 | 1540 |
| 10 | DAL | +0.20 | -0.02 | +0.21 | 2.61 | 2.43 | 9.33 | 6.99 | 1538 |
| 11 | PIT | +0.20 | +0.11 | +0.09 | 2.90 | 2.53 | 7.88 | 7.76 | 1483 |
| 12 | EDM | +0.13 | +0.01 | +0.12 | 2.46 | 2.51 | 9.52 | 8.26 | 1548 |
| 13 | FLA | +0.12 | +0.02 | +0.10 | 2.61 | 2.57 | 9.20 | 7.45 | 1522 |
| 14 | BUF | +0.04 | +0.11 | -0.07 | 2.79 | 2.75 | 7.90 | 8.23 | 1515 |
| 15 | MTL | +0.02 | +0.03 | -0.00 | 2.82 | 2.69 | 7.78 | 8.20 | 1517 |
| 16 | LAK | +0.00 | -0.15 | +0.15 | 2.43 | 2.49 | 8.29 | 8.04 | 1469 |
| 17 | BOS | -0.03 | +0.02 | -0.05 | 2.66 | 2.74 | 7.36 | 8.02 | 1517 |
| 18 | STL | -0.03 | +0.04 | -0.08 | 2.72 | 2.77 | 7.00 | 8.00 | 1498 |
| 19 | NYR | -0.06 | -0.01 | -0.05 | 2.67 | 2.74 | 8.55 | 8.15 | 1487 |
| 20 | TOR | -0.09 | -0.09 | -0.00 | 2.45 | 2.66 | 8.30 | 8.23 | 1452 |
| 21 | NSH | -0.13 | -0.00 | -0.13 | 2.70 | 2.83 | 7.97 | 7.36 | 1499 |
| 22 | PHI | -0.14 | -0.13 | -0.01 | 2.56 | 2.67 | 7.69 | 7.33 | 1477 |
| 23 | DET | -0.18 | -0.12 | -0.06 | 2.60 | 2.72 | 8.82 | 8.21 | 1458 |
| 24 | CBJ | -0.18 | -0.07 | -0.11 | 2.61 | 2.78 | 7.39 | 8.10 | 1481 |
| 25 | NYI | -0.20 | -0.07 | -0.13 | 2.68 | 2.86 | 7.12 | 8.83 | 1481 |
| 26 | ANA | -0.25 | +0.03 | -0.28 | 2.67 | 2.94 | 7.49 | 7.78 | 1482 |
| 27 | WPG | -0.26 | -0.10 | -0.16 | 2.50 | 2.89 | 8.03 | 8.73 | 1493 |
| 28 | CGY | -0.36 | -0.07 | -0.29 | 2.72 | 3.01 | 6.71 | 7.76 | 1445 |
| 29 | SEA | -0.38 | -0.18 | -0.20 | 2.23 | 2.89 | 6.94 | 8.31 | 1470 |
| 30 | SJS | -0.54 | -0.19 | -0.35 | 2.39 | 3.01 | 7.37 | 9.50 | 1449 |
| 31 | CHI | -0.55 | -0.31 | -0.24 | 2.20 | 2.91 | 6.98 | 8.03 | 1417 |
| 32 | VAN | -0.74 | -0.31 | -0.43 | 2.16 | 3.11 | 7.42 | 8.64 | 1370 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 64% | +0.51 | +0.22 |
| WSH | Logan Thompson | 84% | +0.33 | +0.14 |
| STL | Joel Hofer | 72% | +0.26 | +0.11 |
| OTT | Linus Ullmark | 63% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 37% | +0.25 | +0.10 |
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
| NYR | Dylan Garand | 53% | +0.00 | +0.00 |
| CHI | Spencer Knight | 73% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 54% | -0.07 | -0.03 |
| PHI | Joseph Woll | 70% | -0.09 | -0.04 |
| DET | Daniil Tarasov | 53% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 67% | -0.14 | -0.06 |
| UTA | Karel Vejmelka | 64% | -0.15 | -0.06 |
| NSH | Juuse Saros | 78% | -0.17 | -0.07 |
| CGY | Dustin Wolf | 52% | -0.20 | -0.09 |
| SJS | Yaroslav Askarov | 68% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 66% | -0.24 | -0.10 |
| SEA | Joey Daccord | 43% | -0.25 | -0.10 |
| VGK | Adin Hill | 54% | -0.26 | -0.11 |
| ANA | Ville Husso | 40% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 56% | -0.35 | -0.15 |
| VAN | Leevi Meriläinen | 63% | -0.50 | -0.21 |

## Current model fit

- Fitted on 6142 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 72% on the betting line wherever there is one (fitted on 416 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
