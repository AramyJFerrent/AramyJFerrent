# NHL score predictions

Updated Wed Dec 09, 2026 07:04 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Wednesday, December 9

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | DET @ NJD | DET 2, NJD 3 | NJD 65% | DET +190 / NJD -190 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | NJD -1.5 44% | 6.1 / 5.5 (over 54%) | Daniil Tarasov (confirmed) / Connor Hellebuyck (expected) | DET +180 / NJD -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | TOR @ DAL | TOR 2, DAL 3 | DAL 63% | TOR +175 / DAL -175 | 2.6 – 3.4 | 1–5 / 1–6 | 22% | DAL -1.5 41% | 5.9 / 5.5 (over 51%) | Anthony Stolarz (expected) / Jake Oettinger (expected) | TOR +164 / DAL -198 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | SJS @ LAK | SJS 2, LAK 3 | LAK 67% | SJS +200 / LAK -200 | 2.6 – 3.6 | 1–5 / 1–6 | 20% | LAK -1.5 45% | 6.2 / 6.5 (over 45%) | Alex Nedeljkovic (expected) / Darcy Kuemper (expected) | SJS +180 / LAK -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Thursday, December 10

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | EDM @ BUF | EDM 4, BUF 3 | EDM 52% | EDM -105 / BUF +105 | 3.3 – 3.2 | 1–6 / 1–6 | 21% | EDM -1.5 31% | 6.5 | Devon Levi (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF +1.5 -220 / EDM -1.5 +220) | no line yet | no line yet |
| 7:00 PM | ANA @ MTL | ANA 3, MTL 4 | MTL 63% | ANA +170 / MTL -170 | 3.0 – 3.9 | 1–5 / 1–6 | 20% | MTL -1.5 42% | 6.9 | Lukas Dostal (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +140 / ANA +1.5 -140) | no line yet | no line yet |
| 7:00 PM | VGK @ OTT | VGK 2, OTT 3 | OTT 55% | VGK +125 / OTT -125 | 2.8 – 3.2 | 1–5 / 1–6 | 23% | OTT -1.5 33% | 6.0 | Carter Hart (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +200 / VGK +1.5 -200) | no line yet | no line yet |
| 7:00 PM | BOS @ TBL | BOS 3, TBL 4 | TBL 61% | BOS +155 / TBL -155 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | TBL -1.5 38% | 6.2 | Jeremy Swayman (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +160 / BOS +1.5 -160) | no line yet | no line yet |
| 7:00 PM | PIT @ FLA | PIT 3, FLA 4 | FLA 55% | PIT +120 / FLA -120 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | FLA -1.5 34% | 6.5 | Arturs Silovs (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +190 / PIT +1.5 -190) | no line yet | no line yet |
| 7:00 PM | CGY @ NYI | CGY 3, NYI 4 | NYI 57% | CGY +135 / NYI -135 | 2.9 – 3.4 | 1–5 / 1–6 | 22% | NYI -1.5 36% | 6.3 | Devin Cooley (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI -1.5 +180 / CGY +1.5 -180) | no line yet | no line yet |
| 7:00 PM | MIN @ CBJ | MIN 3, CBJ 2 | MIN 60% | MIN -150 / CBJ +150 | 3.4 – 2.8 | 1–6 / 1–5 | 21% | MIN -1.5 37% | 6.1 | Jesper Wallstedt (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -170 / MIN -1.5 +170) | no line yet | no line yet |
| 7:00 PM | CHI @ WPG | CHI 3, WPG 4 | WPG 60% | CHI +150 / WPG -150 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | WPG -1.5 39% | 6.2 | Spencer Knight (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG -1.5 +160 / CHI +1.5 -160) | no line yet | no line yet |
| 9:00 PM | STL @ UTA | STL 3, UTA 4 | UTA 53% | STL +115 / UTA -115 | 3.1 – 3.3 | 1–5 / 1–6 | 22% | UTA -1.5 32% | 6.4 | Joel Hofer (expected) / Karel Vejmelka (expected) | – | no line yet (model fair UTA -1.5 +210 / STL +1.5 -210) | no line yet | no line yet |
| 9:00 PM | NSH @ VAN | NSH 4, VAN 3 | NSH 67% | NSH -200 / VAN +200 | 3.9 – 2.8 | 2–6 / 1–5 | 20% | NSH -1.5 45% | 6.8 | Juuse Saros (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -120 / NSH -1.5 +120) | no line yet | no line yet |
| 9:30 PM | WSH @ SEA | WSH 4, SEA 3 | WSH 63% | WSH -165 / SEA +165 | 3.7 – 2.8 | 1–6 / 1–5 | 20% | WSH -1.5 42% | 6.5 | Logan Thompson (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA +1.5 -140 / WSH -1.5 +140) | no line yet | no line yet |

\* price not posted; assumed -110.

## Friday, December 11

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NYR @ DET | NYR 3, DET 4 | DET 52% | NYR +110 / DET -110 | 3.1 – 3.2 | 1–5 / 1–6 | 22% | DET -1.5 31% | 6.3 | Joonas Korpisalo (expected) / John Gibson (expected) | – | no line yet (model fair DET -1.5 +220 / NYR +1.5 -220) | no line yet | no line yet |
| 7:00 PM | CGY @ PHI | CGY 3, PHI 4 | PHI 61% | CGY +160 / PHI -160 | 2.8 – 3.5 | 1–5 / 1–6 | 20% | PHI -1.5 40% | 6.3 | Dustin Wolf (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI -1.5 +150 / CGY +1.5 -150) | no line yet | no line yet |
| 7:00 PM | NYI @ CAR | NYI 2, CAR 5 | CAR 78% | NYI +360 / CAR -360 | 2.4 – 4.4 | 1–5 / 2–7 | 16% | CAR -1.5 59% | 6.8 | Semyon Varlamov (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -145 / NYI +1.5 +145) | no line yet | no line yet |
| 10:00 PM | LAK @ SJS | LAK 3, SJS 2 | LAK 60% | LAK -155 / SJS +155 | 3.4 – 2.7 | 1–6 / 1–5 | 21% | LAK -1.5 39% | 6.2 | Darcy Kuemper (expected) / Yaroslav Askarov (expected) | – | no line yet (model fair SJS +1.5 -155 / LAK -1.5 +155) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 495 | 0.6556 | 0.2317 | 63.4% | 1.38 | 1.87 | 89.5% |
| Model only (before blending) | 495 | 0.6581 | 0.2330 | 61.2% | – | – | – |
| Elo | 495 | 0.6696 | 0.2384 | 58.8% | – | – | – |
| Final prediction, games with a line | 361 | 0.6586 | 0.2331 | 62.9% | 1.38 | 1.92 | 89.5% |
| Model only, games with a line | 361 | 0.6620 | 0.2349 | 59.8% | – | – | – |
| Betting market (de-vigged moneyline) | 361 | 0.6565 | 0.2321 | 62.9% | – | 1.91 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 20.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 50 of 75 games (67%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 8

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| VGK @ MTL | 3–2 | 5–3 | 52% | yes | Adin Hill / Jacob Fowler |
| ANA @ OTT | 3–4 | 1–6 | 64% | yes | Lukas Dostal / Linus Ullmark |
| BOS @ FLA | 3–4 | 3–7 | 57% | no | Jeremy Swayman / Jacob Markstrom |
| NYR @ CAR | 3–4 | 0–6 | 75% | yes | Dylan Garand / Pyotr Kochetkov |
| PHI @ WPG | 2–3 | 3–4 | 55% | yes | Joseph Woll / Stuart Skinner |
| CHI @ PIT | 3–4 | 3–5 | 65% | yes | Spencer Knight / Sergei Murashov |
| COL @ STL | 4–3 | 2–5 | 47% | yes | Scott Wedgewood / Joel Hofer |
| NSH @ CGY | 4–3 | 5–6 | 44% | no | Juuse Saros / Devin Cooley |
| EDM @ MIN | 2–3 | 5–1 | 40% | yes | Devon Levi / Jesper Wallstedt |
| SEA @ SJS | 3–4 | 4–5 (OT) | 53% | yes | Nikke Kokko / Yaroslav Askarov |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.84 | +0.57 | +0.27 | 3.58 | 2.40 | 8.71 | 7.00 | 1611 |
| 2 | TBL | +0.41 | +0.17 | +0.24 | 2.94 | 2.39 | 7.98 | 7.62 | 1533 |
| 3 | COL | +0.40 | +0.29 | +0.12 | 3.01 | 2.58 | 7.74 | 8.09 | 1576 |
| 4 | UTA | +0.33 | +0.20 | +0.13 | 3.10 | 2.46 | 8.16 | 8.64 | 1492 |
| 5 | VGK | +0.32 | +0.08 | +0.24 | 2.69 | 2.39 | 9.24 | 7.72 | 1538 |
| 6 | MIN | +0.30 | +0.04 | +0.25 | 2.71 | 2.39 | 8.50 | 7.96 | 1561 |
| 7 | OTT | +0.28 | +0.06 | +0.22 | 2.81 | 2.41 | 7.75 | 8.04 | 1542 |
| 8 | NJD | +0.26 | +0.10 | +0.16 | 2.79 | 2.46 | 9.29 | 7.56 | 1556 |
| 9 | WSH | +0.23 | +0.20 | +0.03 | 2.98 | 2.63 | 7.92 | 7.78 | 1514 |
| 10 | DAL | +0.18 | -0.05 | +0.23 | 2.57 | 2.42 | 9.48 | 7.19 | 1534 |
| 11 | PIT | +0.17 | +0.12 | +0.06 | 2.91 | 2.57 | 7.96 | 7.88 | 1476 |
| 12 | FLA | +0.11 | +0.00 | +0.10 | 2.57 | 2.58 | 9.35 | 7.62 | 1521 |
| 13 | EDM | +0.10 | +0.03 | +0.07 | 2.46 | 2.59 | 9.62 | 8.18 | 1547 |
| 14 | LAK | +0.04 | -0.16 | +0.20 | 2.40 | 2.44 | 8.55 | 7.97 | 1480 |
| 15 | MTL | +0.04 | +0.04 | +0.01 | 2.90 | 2.69 | 7.78 | 8.40 | 1508 |
| 16 | BUF | +0.01 | +0.10 | -0.09 | 2.74 | 2.78 | 8.18 | 8.39 | 1512 |
| 17 | STL | -0.01 | +0.04 | -0.05 | 2.70 | 2.78 | 7.23 | 8.17 | 1518 |
| 18 | BOS | -0.03 | +0.02 | -0.05 | 2.68 | 2.77 | 7.53 | 8.13 | 1514 |
| 19 | NYR | -0.08 | -0.02 | -0.06 | 2.67 | 2.76 | 8.72 | 8.09 | 1483 |
| 20 | TOR | -0.09 | -0.07 | -0.02 | 2.47 | 2.69 | 8.58 | 8.50 | 1457 |
| 21 | NSH | -0.10 | +0.01 | -0.11 | 2.75 | 2.82 | 7.85 | 7.45 | 1502 |
| 22 | CBJ | -0.14 | -0.06 | -0.08 | 2.67 | 2.78 | 7.56 | 8.39 | 1488 |
| 23 | DET | -0.14 | -0.12 | -0.03 | 2.65 | 2.71 | 8.73 | 8.45 | 1463 |
| 24 | PHI | -0.15 | -0.16 | +0.01 | 2.54 | 2.65 | 7.96 | 7.44 | 1464 |
| 25 | WPG | -0.22 | -0.10 | -0.12 | 2.50 | 2.85 | 8.18 | 8.91 | 1489 |
| 26 | NYI | -0.22 | -0.09 | -0.14 | 2.63 | 2.89 | 7.14 | 8.75 | 1486 |
| 27 | ANA | -0.28 | +0.04 | -0.33 | 2.73 | 3.00 | 7.70 | 8.06 | 1475 |
| 28 | CGY | -0.30 | -0.08 | -0.22 | 2.68 | 2.93 | 6.87 | 7.82 | 1449 |
| 29 | SEA | -0.40 | -0.19 | -0.21 | 2.26 | 2.91 | 6.99 | 8.35 | 1468 |
| 30 | SJS | -0.55 | -0.19 | -0.35 | 2.44 | 3.02 | 7.29 | 9.59 | 1439 |
| 31 | CHI | -0.58 | -0.32 | -0.26 | 2.17 | 2.94 | 7.08 | 8.18 | 1428 |
| 32 | VAN | -0.78 | -0.31 | -0.47 | 2.14 | 3.15 | 7.40 | 8.69 | 1377 |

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
| NJD | Connor Hellebuyck | 69% | +0.18 | +0.07 |
| DAL | Jake Oettinger | 74% | +0.17 | +0.07 |
| MIN | Jesper Wallstedt | 77% | +0.16 | +0.07 |
| CGY | Devin Cooley | 51% | +0.12 | +0.05 |
| EDM | Devon Levi | 66% | +0.08 | +0.03 |
| TOR | Anthony Stolarz | 57% | +0.07 | +0.03 |
| CAR | Pyotr Kochetkov | 60% | +0.05 | +0.02 |
| CHI | Spencer Knight | 77% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 62% | +0.02 | +0.01 |
| NYR | Dylan Garand | 53% | -0.05 | -0.02 |
| BUF | Ukko-Pekka Luukkonen | 56% | -0.08 | -0.03 |
| CBJ | Cam Talbot | 57% | -0.10 | -0.04 |
| NSH | Juuse Saros | 72% | -0.12 | -0.05 |
| VGK | Carter Hart | 51% | -0.13 | -0.06 |
| PHI | Joseph Woll | 61% | -0.17 | -0.07 |
| SJS | Alex Nedeljkovic | 58% | -0.18 | -0.08 |
| FLA | Jacob Markstrom | 65% | -0.20 | -0.08 |
| UTA | Karel Vejmelka | 60% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 61% | -0.22 | -0.09 |
| DET | John Gibson | 54% | -0.22 | -0.09 |
| SEA | Joey Daccord | 46% | -0.23 | -0.10 |
| PIT | Arturs Silovs | 53% | -0.42 | -0.18 |
| ANA | Lukas Dostal | 53% | -0.42 | -0.18 |
| VAN | Leevi Meriläinen | 68% | -0.50 | -0.21 |

## Current model fit

- Fitted on 6087 games from 2022-23 to 2026-27.
- Home ice: +2.7% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.0% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 70% on the betting line wherever there is one (fitted on 361 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
