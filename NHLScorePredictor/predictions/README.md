# NHL score predictions

Updated Mon Dec 14, 2026 04:59 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Monday, December 14

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | BUF @ OTT | BUF 2, OTT 3 | OTT 61% | BUF +160 / OTT -160 | 2.7 – 3.5 | 1–5 / 1–6 | 22% | OTT -1.5 40% | 6.2 / 5.5 (over 54%) | Colten Ellis (expected) / Linus Ullmark (expected) | BUF +145 / OTT -175 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | FLA @ PHI | FLA 3, PHI 2 | FLA 56% | FLA -125 / PHI +125 | 3.2 – 2.8 | 1–6 / 1–5 | 22% | FLA -1.5 34% | 6.1 / 5.5 (over 53%) | Jacob Markstrom (expected) / Joseph Woll (expected) | FLA -135 / PHI +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | EDM @ MTL | EDM 3, MTL 2 | EDM 50% | EDM -100 / MTL +100 | 3.1 – 3.1 | 1–5 / 1–5 | 21% | EDM -1.5 30% | 6.2 / 6.5 (over 45%) | Devon Levi (expected) / Jacob Fowler (expected) | EDM -105 / MTL -115 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | UTA @ COL | UTA 3, COL 4 | COL 57% | UTA +135 / COL -135 | 3.0 – 3.5 | 1–5 / 1–6 | 21% | COL -1.5 36% | 6.5 / 6.5 (over 50%) | Karel Vejmelka (expected) / Scott Wedgewood (expected) | UTA +124 / COL -148 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VAN @ SJS | VAN 3, SJS 4 | SJS 66% | VAN +195 / SJS -195 | 2.9 – 4.0 | 1–5 / 2–6 | 19% | SJS -1.5 46% | 6.9 / 6.5 (over 56%) | Leevi Meriläinen (expected) / Yaroslav Askarov (expected) | VAN +180 / SJS -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Tuesday, December 15

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ BOS | FLA 3, BOS 4 | BOS 56% | FLA +130 / BOS -130 | 2.9 – 3.3 | 1–5 / 1–6 | 21% | BOS -1.5 35% | 6.2 | Akira Schmid (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +190 / FLA +1.5 -190) | no line yet | no line yet |
| 7:00 PM | CGY @ BUF | CGY 3, BUF 4 | BUF 57% | CGY +135 / BUF -135 | 3.1 – 3.6 | 1–6 / 1–6 | 21% | BUF -1.5 36% | 6.7 | Dustin Wolf (expected) / Colten Ellis (expected) | – | no line yet (model fair BUF -1.5 +175 / CGY +1.5 -175) | no line yet | no line yet |
| 7:00 PM | NYR @ NJD | NYR 3, NJD 4 | NJD 62% | NYR +165 / NJD -165 | 2.7 – 3.5 | 1–5 / 1–6 | 21% | NJD -1.5 41% | 6.2 | Joonas Korpisalo (expected) / Connor Hellebuyck (expected) | – | no line yet (model fair NJD -1.5 +145 / NYR +1.5 -145) | no line yet | no line yet |
| 7:00 PM | TBL @ PIT | TBL 4, PIT 3 | TBL 58% | TBL -135 / PIT +135 | 3.4 – 2.9 | 1–6 / 1–5 | 22% | TBL -1.5 37% | 6.3 | Andrei Vasilevskiy (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT +1.5 -175 / TBL -1.5 +175) | no line yet | no line yet |
| 7:00 PM | CAR @ CBJ | CAR 4, CBJ 3 | CAR 70% | CAR -230 / CBJ +230 | 4.0 – 2.7 | 2–7 / 1–5 | 19% | CAR -1.5 49% | 6.7 | Pyotr Kochetkov (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -105 / CAR -1.5 +105) | no line yet | no line yet |
| 7:30 PM | LAK @ DET | LAK 2, DET 3 | DET 51% | LAK +105 / DET -105 | 3.0 – 3.0 | 1–5 / 1–5 | 22% | DET -1.5 30% | 6.0 | Darcy Kuemper (expected) / John Gibson (expected) | – | no line yet (model fair DET -1.5 +235 / LAK +1.5 -235) | no line yet | no line yet |
| 8:00 PM | WPG @ STL | WPG 3, STL 4 | STL 58% | WPG +140 / STL -140 | 3.0 – 3.5 | 1–5 / 1–6 | 21% | STL -1.5 37% | 6.5 | Stuart Skinner (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +170 / WPG +1.5 -170) | no line yet | no line yet |
| 8:00 PM | SEA @ NSH | SEA 3, NSH 4 | NSH 63% | SEA +170 / NSH -170 | 2.9 – 3.7 | 1–5 / 1–6 | 20% | NSH -1.5 42% | 6.5 | Philipp Grubauer (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +140 / SEA +1.5 -140) | no line yet | no line yet |
| 8:00 PM | TOR @ MIN | TOR 2, MIN 3 | MIN 62% | TOR +165 / MIN -165 | 2.6 – 3.4 | 1–5 / 1–6 | 21% | MIN -1.5 40% | 6.0 | Anthony Stolarz (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +150 / TOR +1.5 -150) | no line yet | no line yet |
| 9:00 PM | NYI @ UTA | NYI 3, UTA 4 | UTA 54% | NYI +120 / UTA -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | UTA -1.5 33% | 6.4 | Ilya Sorokin (expected) / Sebastian Cossa (expected) | – | no line yet (model fair UTA -1.5 +205 / NYI +1.5 -205) | no line yet | no line yet |
| 9:30 PM | WSH @ DAL | WSH 2, DAL 3 | DAL 50% | WSH +100 / DAL -100 | 3.0 – 3.1 | 1–5 / 1–5 | 22% | DAL -1.5 29% | 6.1 | Logan Thompson (expected) / Jake Oettinger (expected) | – | no line yet (model fair DAL -1.5 +245 / WSH +1.5 -245) | no line yet | no line yet |

\* price not posted; assumed -110.

## Wednesday, December 16

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | NYR @ PHI | NYR 3, PHI 4 | PHI 54% | NYR +120 / PHI -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | PHI -1.5 33% | 6.3 | Dylan Garand (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI -1.5 +205 / NYR +1.5 -205) | no line yet | no line yet |
| 9:00 PM | NYI @ COL | NYI 3, COL 4 | COL 71% | NYI +245 / COL -245 | 2.5 – 3.9 | 1–5 / 2–6 | 19% | COL -1.5 51% | 6.4 | Semyon Varlamov (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 -100 / NYI +1.5 +100) | no line yet | no line yet |
| 9:00 PM | VAN @ ANA | VAN 3, ANA 4 | ANA 67% | VAN +205 / ANA -205 | 3.0 – 4.2 | 1–5 / 2–7 | 19% | ANA -1.5 47% | 7.1 | Leevi Meriläinen (expected) / Lukas Dostal (expected) | – | no line yet (model fair ANA -1.5 +110 / VAN +1.5 -110) | no line yet | no line yet |
| 10:00 PM | SJS @ VGK | SJS 3, VGK 4 | VGK 70% | SJS +235 / VGK -235 | 2.6 – 3.9 | 1–5 / 1–6 | 19% | VGK -1.5 50% | 6.5 | Yaroslav Askarov (expected) / Carter Hart (expected) | – | no line yet (model fair VGK -1.5 +100 / SJS +1.5 -100) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 530 | 0.6530 | 0.2305 | 63.6% | 1.39 | 1.89 | 89.2% |
| Model only (before blending) | 530 | 0.6566 | 0.2323 | 61.5% | – | – | – |
| Elo | 530 | 0.6692 | 0.2382 | 58.9% | – | – | – |
| Final prediction, games with a line | 396 | 0.6548 | 0.2313 | 63.1% | 1.39 | 1.94 | 89.1% |
| Model only, games with a line | 396 | 0.6597 | 0.2338 | 60.4% | – | – | – |
| Betting market (de-vigged moneyline) | 396 | 0.6529 | 0.2304 | 63.1% | – | 1.93 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 21.1%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 54 of 83 games (65%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, December 13

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| BOS @ CAR | 2–4 | 1–4 | 77% | yes | Michael DiPietro / Pyotr Kochetkov |
| CBJ @ NYR | 2–3 | 1–2 | 57% | yes | Jet Greaves / Joonas Korpisalo |
| ANA @ TOR | 3–4 | 4–3 | 47% | yes | Lukas Dostal / Sergei Bobrovsky |
| TBL @ STL | 4–3 | 7–2 | 55% | no | Dennis Hildeby / Jordan Binnington |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.55 | +0.26 | 3.54 | 2.40 | 8.49 | 6.91 | 1616 |
| 2 | TBL | +0.38 | +0.16 | +0.22 | 2.91 | 2.40 | 7.85 | 7.60 | 1530 |
| 3 | COL | +0.37 | +0.25 | +0.12 | 2.96 | 2.56 | 7.66 | 8.00 | 1571 |
| 4 | MIN | +0.34 | +0.08 | +0.26 | 2.78 | 2.36 | 8.44 | 7.87 | 1558 |
| 5 | WSH | +0.32 | +0.22 | +0.10 | 3.01 | 2.53 | 7.78 | 7.71 | 1525 |
| 6 | UTA | +0.32 | +0.19 | +0.13 | 3.05 | 2.47 | 8.02 | 8.54 | 1503 |
| 7 | VGK | +0.31 | +0.05 | +0.25 | 2.64 | 2.35 | 9.03 | 7.64 | 1530 |
| 8 | NJD | +0.30 | +0.12 | +0.18 | 2.77 | 2.42 | 9.21 | 7.32 | 1565 |
| 9 | OTT | +0.25 | +0.03 | +0.22 | 2.75 | 2.41 | 7.59 | 7.85 | 1544 |
| 10 | PIT | +0.18 | +0.10 | +0.08 | 2.91 | 2.54 | 7.97 | 7.79 | 1476 |
| 11 | DAL | +0.17 | -0.03 | +0.20 | 2.56 | 2.45 | 9.37 | 7.06 | 1543 |
| 12 | EDM | +0.11 | +0.01 | +0.11 | 2.45 | 2.54 | 9.64 | 8.03 | 1554 |
| 13 | FLA | +0.11 | +0.01 | +0.10 | 2.58 | 2.57 | 9.27 | 7.57 | 1527 |
| 14 | MTL | +0.04 | +0.03 | +0.01 | 2.85 | 2.68 | 7.54 | 8.30 | 1511 |
| 15 | BUF | +0.04 | +0.09 | -0.05 | 2.73 | 2.72 | 8.03 | 8.39 | 1510 |
| 16 | LAK | +0.01 | -0.15 | +0.16 | 2.40 | 2.49 | 8.40 | 8.11 | 1474 |
| 17 | STL | -0.01 | +0.06 | -0.07 | 2.75 | 2.77 | 7.04 | 8.05 | 1501 |
| 18 | BOS | -0.04 | +0.01 | -0.05 | 2.65 | 2.75 | 7.35 | 8.03 | 1514 |
| 19 | NYR | -0.06 | -0.01 | -0.05 | 2.67 | 2.74 | 8.55 | 8.28 | 1488 |
| 20 | TOR | -0.07 | -0.08 | +0.01 | 2.47 | 2.65 | 8.37 | 8.34 | 1454 |
| 21 | NSH | -0.10 | +0.01 | -0.12 | 2.73 | 2.83 | 7.87 | 7.41 | 1509 |
| 22 | PHI | -0.14 | -0.14 | -0.00 | 2.55 | 2.67 | 7.89 | 7.34 | 1470 |
| 23 | DET | -0.17 | -0.13 | -0.04 | 2.60 | 2.70 | 8.89 | 8.31 | 1453 |
| 24 | NYI | -0.19 | -0.08 | -0.11 | 2.66 | 2.84 | 7.19 | 8.60 | 1481 |
| 25 | CBJ | -0.19 | -0.07 | -0.12 | 2.63 | 2.82 | 7.51 | 8.13 | 1486 |
| 26 | WPG | -0.27 | -0.10 | -0.18 | 2.49 | 2.91 | 8.07 | 8.78 | 1490 |
| 27 | ANA | -0.29 | +0.02 | -0.31 | 2.67 | 2.98 | 7.54 | 7.84 | 1479 |
| 28 | CGY | -0.32 | -0.08 | -0.24 | 2.68 | 2.96 | 6.75 | 7.84 | 1446 |
| 29 | SEA | -0.42 | -0.20 | -0.22 | 2.24 | 2.92 | 6.99 | 8.20 | 1460 |
| 30 | SJS | -0.54 | -0.17 | -0.37 | 2.45 | 3.03 | 7.38 | 9.46 | 1441 |
| 31 | CHI | -0.55 | -0.31 | -0.24 | 2.20 | 2.91 | 7.00 | 8.06 | 1417 |
| 32 | VAN | -0.75 | -0.29 | -0.46 | 2.18 | 3.14 | 7.35 | 8.67 | 1376 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 67% | +0.47 | +0.20 |
| WSH | Logan Thompson | 82% | +0.29 | +0.12 |
| OTT | Linus Ullmark | 69% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 45% | +0.25 | +0.10 |
| STL | Joel Hofer | 69% | +0.23 | +0.10 |
| MTL | Jacob Fowler | 63% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 74% | +0.21 | +0.09 |
| DAL | Jake Oettinger | 79% | +0.20 | +0.08 |
| BOS | Jeremy Swayman | 68% | +0.19 | +0.08 |
| NJD | Connor Hellebuyck | 74% | +0.18 | +0.07 |
| MIN | Jesper Wallstedt | 73% | +0.15 | +0.06 |
| EDM | Devon Levi | 64% | +0.12 | +0.05 |
| CGY | Devin Cooley | 51% | +0.09 | +0.04 |
| TOR | Anthony Stolarz | 52% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 58% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 54% | +0.02 | +0.01 |
| NYR | Dylan Garand | 54% | -0.00 | -0.00 |
| CHI | Spencer Knight | 73% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 55% | -0.08 | -0.03 |
| NSH | Juuse Saros | 76% | -0.08 | -0.04 |
| DET | Daniil Tarasov | 58% | -0.10 | -0.04 |
| PHI | Joseph Woll | 64% | -0.11 | -0.05 |
| FLA | Jacob Markstrom | 70% | -0.14 | -0.06 |
| CBJ | Cam Talbot | 51% | -0.14 | -0.06 |
| UTA | Karel Vejmelka | 66% | -0.15 | -0.06 |
| VGK | Carter Hart | 51% | -0.18 | -0.07 |
| LAK | Darcy Kuemper | 62% | -0.23 | -0.10 |
| SEA | Joey Daccord | 47% | -0.25 | -0.10 |
| SJS | Yaroslav Askarov | 63% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 52% | -0.38 | -0.16 |
| ANA | Lukas Dostal | 42% | -0.42 | -0.17 |
| VAN | Leevi Meriläinen | 65% | -0.52 | -0.22 |

## Current model fit

- Fitted on 6122 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 71% on the betting line wherever there is one (fitted on 396 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
