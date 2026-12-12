# NHL score predictions

Updated Sat Dec 12, 2026 06:51 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Saturday, December 12

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | NJD @ BOS | NJD 4, BOS 3 | NJD 58% | NJD -135 / BOS +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | NJD -1.5 37% | 6.4 / 6.5 (over 48%) | Connor Hellebuyck (expected) / Jeremy Swayman (expected) | NJD -155 / BOS +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 1:00 PM | MTL @ CBJ | MTL 4, CBJ 3 | MTL 55% | MTL -120 / CBJ +120 | 3.3 – 3.0 | 1–6 / 1–5 | 22% | MTL -1.5 34% | 6.3 / 6.5 (over 46%) | Jakub Dobes (confirmed) / Cam Talbot (expected) | MTL -125 / CBJ +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | PIT @ TBL | PIT 3, TBL 4 | TBL 60% | PIT +150 / TBL -150 | 2.8 – 3.5 | 1–5 / 1–6 | 21% | TBL -1.5 39% | 6.3 / 6.5 (over 47%) | Sergei Murashov (expected) / Andrei Vasilevskiy (expected) | PIT +130 / TBL -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | WPG @ MIN | WPG 2, MIN 3 | MIN 65% | WPG +185 / MIN -185 | 2.6 – 3.6 | 1–5 / 1–6 | 20% | MIN -1.5 43% | 6.2 / 6.5 (over 45%) | Stuart Skinner (expected) / Jesper Wallstedt (confirmed) | WPG +164 / MIN -198 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | ANA @ BUF | ANA 3, BUF 4 | BUF 57% | ANA +130 / BUF -130 | 3.2 – 3.7 | 1–6 / 1–6 | 20% | BUF -1.5 37% | 6.9 / 6.5 (over 56%) | Lukas Dostal (expected) / Ukko-Pekka Luukkonen (expected) | ANA +114 / BUF -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | VGK @ TOR | VGK 3, TOR 2 | VGK 59% | VGK -145 / TOR +145 | 3.3 – 2.7 | 1–6 / 1–5 | 21% | VGK -1.5 38% | 6.1 / 6.5 (over 43%) | Carter Hart (expected) / Anthony Stolarz (expected) | VGK -155 / TOR +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | EDM @ OTT | EDM 2, OTT 3 | OTT 55% | EDM +120 / OTT -120 | 2.9 – 3.2 | 1–5 / 1–5 | 23% | OTT -1.5 33% | 6.0 / 5.5 (over 53%) | Devon Levi (expected) / Linus Ullmark (expected) | EDM +114 / OTT -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | FLA @ DET | FLA 3, DET 2 | FLA 63% | FLA -175 / DET +175 | 3.5 – 2.6 | 1–6 / 1–5 | 20% | FLA -1.5 42% | 6.1 / 5.5 (over 54%) | Jacob Markstrom (expected) / John Gibson (expected) | FLA -192 / DET +160 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | UTA @ CHI | UTA 4, CHI 3 | UTA 66% | UTA -190 / CHI +190 | 3.7 – 2.7 | 1–6 / 1–5 | 20% | UTA -1.5 45% | 6.4 / 6.5 (over 49%) | Karel Vejmelka (expected) / Spencer Knight (expected) | UTA -205 / CHI +170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | STL @ DAL | STL 2, DAL 3 | DAL 62% | STL +165 / DAL -165 | 2.6 – 3.4 | 1–5 / 1–6 | 20% | DAL -1.5 41% | 5.9 / 5.5 (over 52%) | Joel Hofer (expected) / Jake Oettinger (expected) | STL +154 / DAL -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | WSH @ COL | WSH 3, COL 4 | COL 55% | WSH +125 / COL -125 | 3.2 – 3.5 | 1–6 / 1–6 | 20% | COL -1.5 35% | 6.7 / 6.5 (over 53%) | Logan Thompson (expected) / Ilya Nabokov (expected) | WSH +124 / COL -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VAN @ LAK | VAN 3, LAK 4 | LAK 71% | VAN +240 / LAK -240 | 2.5 – 3.8 | 1–5 / 1–6 | 19% | LAK -1.5 49% | 6.3 / 6.5 (over 46%) | Leevi Meriläinen (expected) / Anton Forsberg (expected) | VAN +215 / LAK -265 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | NSH @ SEA | NSH 4, SEA 3 | NSH 59% | NSH -145 / SEA +145 | 3.6 – 3.0 | 1–6 / 1–5 | 21% | NSH -1.5 38% | 6.6 / 6.5 (over 51%) | Juuse Saros (expected) / Philipp Grubauer (expected) | NSH -155 / SEA +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Sunday, December 13

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | BOS @ CAR | BOS 3, CAR 4 | CAR 74% | BOS +290 / CAR -290 | 2.5 – 4.2 | 1–5 / 2–7 | 17% | CAR -1.5 55% | 6.7 | Michael DiPietro (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -120 / BOS +1.5 +120) | no line yet | no line yet |
| 6:00 PM | CBJ @ NYR | CBJ 3, NYR 4 | NYR 55% | CBJ +125 / NYR -125 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | NYR -1.5 34% | 6.3 | Jet Greaves (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR -1.5 +195 / CBJ +1.5 -195) | no line yet | no line yet |
| 7:00 PM | ANA @ TOR | ANA 3, TOR 4 | TOR 55% | ANA +120 / TOR -120 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | TOR -1.5 34% | 6.4 | Ville Husso (expected) / Sergei Bobrovsky (expected) | – | no line yet (model fair TOR -1.5 +195 / ANA +1.5 -195) | no line yet | no line yet |
| 8:00 PM | TBL @ STL | TBL 4, STL 3 | TBL 58% | TBL -135 / STL +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | TBL -1.5 36% | 6.4 | Dennis Hildeby (expected) / Jordan Binnington (expected) | – | no line yet (model fair STL +1.5 -180 / TBL -1.5 +180) | no line yet | no line yet |

\* price not posted; assumed -110.

## Monday, December 14

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | BUF @ OTT | BUF 2, OTT 3 | OTT 62% | BUF +165 / OTT -165 | 2.7 – 3.5 | 1–5 / 1–6 | 20% | OTT -1.5 41% | 6.3 | Ukko-Pekka Luukkonen (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +145 / BUF +1.5 -145) | no line yet | no line yet |
| 7:00 PM | FLA @ PHI | FLA 3, PHI 2 | FLA 55% | FLA -120 / PHI +120 | 3.2 – 2.9 | 1–6 / 1–5 | 22% | FLA -1.5 33% | 6.2 | Jacob Markstrom (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI +1.5 -200 / FLA -1.5 +200) | no line yet | no line yet |
| 7:30 PM | EDM @ MTL | EDM 3, MTL 2 | EDM 50% | EDM -100 / MTL +100 | 3.1 – 3.1 | 1–6 / 1–5 | 22% | EDM -1.5 29% | 6.2 | Devon Levi (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL +1.5 -245 / EDM -1.5 +245) | no line yet | no line yet |
| 9:00 PM | UTA @ COL | UTA 3, COL 4 | COL 60% | UTA +150 / COL -150 | 3.0 – 3.7 | 1–5 / 1–6 | 21% | COL -1.5 39% | 6.7 | Karel Vejmelka (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 +160 / UTA +1.5 -160) | no line yet | no line yet |
| 10:00 PM | VAN @ SJS | VAN 3, SJS 4 | SJS 62% | VAN +165 / SJS -165 | 3.0 – 3.9 | 1–5 / 1–6 | 20% | SJS -1.5 42% | 6.9 | Leevi Meriläinen (expected) / Yaroslav Askarov (expected) | – | no line yet (model fair SJS -1.5 +140 / VAN +1.5 -140) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 513 | 0.6537 | 0.2308 | 63.5% | 1.39 | 1.87 | 89.4% |
| Model only (before blending) | 513 | 0.6571 | 0.2326 | 61.4% | – | – | – |
| Elo | 513 | 0.6680 | 0.2376 | 59.1% | – | – | – |
| Final prediction, games with a line | 379 | 0.6559 | 0.2318 | 63.1% | 1.39 | 1.92 | 89.3% |
| Model only, games with a line | 379 | 0.6605 | 0.2342 | 60.2% | – | – | – |
| Betting market (de-vigged moneyline) | 379 | 0.6535 | 0.2307 | 63.1% | – | 1.91 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 20.7%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 53 of 79 games (67%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Friday, December 11

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| NYR @ DET | 2–3 | 5–4 (OT) | 49% | yes | Joonas Korpisalo / Daniil Tarasov |
| CGY @ PHI | 2–3 | 0–4 | 62% | no | Devin Cooley / Joseph Woll |
| NYI @ CAR | 2–5 | 2–3 (OT) | 77% | yes | Semyon Varlamov / Pyotr Kochetkov |
| LAK @ SJS | 4–3 | 2–5 | 42% | yes | Darcy Kuemper / Yaroslav Askarov |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.79 | +0.54 | +0.25 | 3.54 | 2.42 | 8.63 | 6.99 | 1612 |
| 2 | COL | +0.40 | +0.28 | +0.11 | 3.01 | 2.58 | 7.74 | 8.07 | 1576 |
| 3 | TBL | +0.38 | +0.15 | +0.23 | 2.92 | 2.39 | 8.03 | 7.60 | 1526 |
| 4 | MIN | +0.33 | +0.06 | +0.26 | 2.75 | 2.36 | 8.50 | 7.95 | 1555 |
| 5 | VGK | +0.32 | +0.07 | +0.25 | 2.68 | 2.37 | 9.11 | 7.69 | 1533 |
| 6 | UTA | +0.31 | +0.18 | +0.13 | 3.07 | 2.46 | 8.12 | 8.58 | 1496 |
| 7 | WSH | +0.29 | +0.23 | +0.06 | 3.03 | 2.59 | 7.85 | 7.79 | 1519 |
| 8 | NJD | +0.28 | +0.11 | +0.18 | 2.77 | 2.44 | 9.29 | 7.47 | 1560 |
| 9 | OTT | +0.28 | +0.05 | +0.23 | 2.78 | 2.40 | 7.74 | 7.92 | 1547 |
| 10 | DAL | +0.18 | -0.06 | +0.23 | 2.55 | 2.42 | 9.38 | 7.11 | 1537 |
| 11 | PIT | +0.17 | +0.11 | +0.06 | 2.92 | 2.56 | 7.90 | 7.91 | 1473 |
| 12 | EDM | +0.10 | +0.02 | +0.08 | 2.44 | 2.57 | 9.71 | 8.17 | 1551 |
| 13 | FLA | +0.09 | -0.01 | +0.10 | 2.57 | 2.59 | 9.37 | 7.55 | 1525 |
| 14 | LAK | +0.05 | -0.14 | +0.19 | 2.43 | 2.45 | 8.49 | 8.14 | 1478 |
| 15 | MTL | +0.04 | +0.02 | +0.02 | 2.86 | 2.67 | 7.72 | 8.34 | 1505 |
| 16 | BUF | +0.01 | +0.09 | -0.08 | 2.72 | 2.76 | 8.17 | 8.48 | 1507 |
| 17 | STL | +0.00 | +0.03 | -0.03 | 2.70 | 2.75 | 7.18 | 8.13 | 1514 |
| 18 | BOS | -0.01 | +0.03 | -0.04 | 2.68 | 2.75 | 7.52 | 8.18 | 1522 |
| 19 | NSH | -0.07 | +0.03 | -0.10 | 2.77 | 2.81 | 7.94 | 7.42 | 1506 |
| 20 | NYR | -0.07 | -0.01 | -0.06 | 2.66 | 2.76 | 8.67 | 8.32 | 1485 |
| 21 | TOR | -0.09 | -0.08 | -0.01 | 2.47 | 2.68 | 8.47 | 8.41 | 1454 |
| 22 | PHI | -0.15 | -0.15 | -0.00 | 2.55 | 2.67 | 7.93 | 7.39 | 1470 |
| 23 | DET | -0.15 | -0.13 | -0.03 | 2.62 | 2.68 | 8.88 | 8.42 | 1455 |
| 24 | CBJ | -0.17 | -0.05 | -0.12 | 2.65 | 2.82 | 7.55 | 8.39 | 1495 |
| 25 | NYI | -0.18 | -0.08 | -0.10 | 2.67 | 2.84 | 7.24 | 8.65 | 1481 |
| 26 | WPG | -0.23 | -0.09 | -0.14 | 2.50 | 2.87 | 8.15 | 8.85 | 1493 |
| 27 | ANA | -0.26 | +0.04 | -0.30 | 2.71 | 2.96 | 7.61 | 8.02 | 1479 |
| 28 | CGY | -0.33 | -0.09 | -0.24 | 2.68 | 2.96 | 6.80 | 7.89 | 1446 |
| 29 | SEA | -0.46 | -0.20 | -0.25 | 2.22 | 2.96 | 6.99 | 8.28 | 1463 |
| 30 | SJS | -0.55 | -0.18 | -0.37 | 2.46 | 3.03 | 7.43 | 9.52 | 1441 |
| 31 | CHI | -0.56 | -0.31 | -0.25 | 2.19 | 2.93 | 7.03 | 8.16 | 1424 |
| 32 | VAN | -0.80 | -0.31 | -0.48 | 2.14 | 3.17 | 7.37 | 8.76 | 1372 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 67% | +0.47 | +0.20 |
| STL | Joel Hofer | 73% | +0.31 | +0.13 |
| COL | Mackenzie Blackwood | 49% | +0.25 | +0.10 |
| WSH | Logan Thompson | 80% | +0.24 | +0.10 |
| OTT | Linus Ullmark | 66% | +0.23 | +0.10 |
| MTL | Jacob Fowler | 69% | +0.22 | +0.09 |
| BOS | Jeremy Swayman | 71% | +0.22 | +0.09 |
| DAL | Jake Oettinger | 76% | +0.21 | +0.09 |
| NJD | Connor Hellebuyck | 71% | +0.19 | +0.08 |
| TBL | Andrei Vasilevskiy | 79% | +0.18 | +0.07 |
| MIN | Jesper Wallstedt | 71% | +0.13 | +0.06 |
| CGY | Devin Cooley | 51% | +0.09 | +0.04 |
| EDM | Devon Levi | 61% | +0.08 | +0.03 |
| TOR | Anthony Stolarz | 52% | +0.07 | +0.03 |
| CAR | Pyotr Kochetkov | 54% | +0.05 | +0.02 |
| CHI | Spencer Knight | 71% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 58% | +0.02 | +0.01 |
| NYR | Joonas Korpisalo | 51% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 51% | -0.08 | -0.03 |
| LAK | Anton Forsberg | 56% | -0.10 | -0.04 |
| NSH | Juuse Saros | 74% | -0.10 | -0.04 |
| CBJ | Cam Talbot | 52% | -0.10 | -0.04 |
| PHI | Joseph Woll | 64% | -0.11 | -0.05 |
| FLA | Jacob Markstrom | 68% | -0.14 | -0.06 |
| VGK | Carter Hart | 55% | -0.18 | -0.07 |
| UTA | Karel Vejmelka | 63% | -0.19 | -0.08 |
| DET | John Gibson | 69% | -0.25 | -0.10 |
| SEA | Joey Daccord | 51% | -0.25 | -0.11 |
| SJS | Yaroslav Askarov | 63% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 56% | -0.38 | -0.16 |
| ANA | Lukas Dostal | 49% | -0.42 | -0.18 |
| VAN | Leevi Meriläinen | 71% | -0.52 | -0.22 |

## Current model fit

- Fitted on 6105 games from 2022-23 to 2026-27.
- Home ice: +2.6% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.1% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 71% on the betting line wherever there is one (fitted on 379 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
