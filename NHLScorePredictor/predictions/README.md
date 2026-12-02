# NHL score predictions

Updated Wed Dec 02, 2026 01:30 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | TBL @ MTL | TBL 3, MTL 2 | TBL 51% | TBL -100 / MTL +100 | 3.1 – 3.0 | 1–5 / 1–5 | 22% | TBL -1.5 30% | 6.1 / 5.5 (over 55%) | Andrei Vasilevskiy (expected) / Jacob Fowler (confirmed) | TBL +114 / MTL -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | PIT @ STL | PIT 3, STL 4 | STL 55% | PIT +120 / STL -120 | 3.1 – 3.4 | 1–6 / 1–6 | 21% | STL -1.5 34% | 6.5 / 6.5 (over 50%) | Arturs Silovs (expected) / Joel Hofer (expected) | PIT +114 / STL -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | WPG @ UTA | WPG 2, UTA 3 | UTA 55% | WPG +120 / UTA -120 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | UTA -1.5 33% | 6.2 / 6.5 (over 45%) | Stuart Skinner (expected) / Karel Vejmelka (confirmed) | WPG +110 / UTA -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Thursday, December 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | FLA @ TOR | FLA 4, TOR 3 | FLA 57% | FLA -135 / TOR +135 | 3.4 – 2.9 | 1–6 / 1–5 | 23% | FLA -1.5 35% | 6.3 / 6.5 (over 47%) | Jacob Markstrom (expected) / Sergei Bobrovsky (confirmed) | FLA -148 / TOR +124 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NJD @ OTT | NJD 2, OTT 3 | OTT 54% | NJD +120 / OTT -120 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | OTT -1.5 32% | 6.2 / 6.5 (over 45%) | Connor Hellebuyck (expected) / Linus Ullmark (expected) | NJD +114 / OTT -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | COL @ DET | COL 4, DET 3 | COL 60% | COL -150 / DET +150 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | COL -1.5 38% | 6.2 / 5.5 (over 56%) | Mackenzie Blackwood (expected) / Daniil Tarasov (expected) | COL -155 / DET +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | SJS @ NYR | SJS 3, NYR 4 | NYR 63% | SJS +170 / NYR -170 | 2.8 – 3.6 | 1–5 / 1–6 | 20% | NYR -1.5 42% | 6.4 / 5.5 (over 59%) | Yaroslav Askarov (expected) / Dylan Garand (expected) | SJS +150 / NYR -180 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | CBJ @ CAR | CBJ 3, CAR 4 | CAR 73% | CBJ +270 / CAR -270 | 2.4 – 4.0 | 1–5 / 1–6 | 19% | CAR -1.5 52% | 6.4 / 5.5 (over 58%) | Cam Talbot (expected) / Pyotr Kochetkov (expected) | CBJ +250 / CAR -310 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:30 PM | NYI @ PHI | NYI 3, PHI 2 | NYI 51% | NYI -105 / PHI +105 | 3.0 – 3.0 | 1–5 / 1–5 | 23% | NYI -1.5 30% | 6.0 / 5.5 (over 52%) | Ilya Sorokin (expected) / Dan Vladar (expected) | NYI -112 / PHI -108 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CHI @ NSH | CHI 3, NSH 4 | NSH 65% | CHI +185 / NSH -185 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | NSH -1.5 43% | 6.2 / 5.5 (over 56%) | Spencer Knight (expected) / Juuse Saros (expected) | CHI +180 / NSH -218 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | BUF @ CGY | BUF 3, CGY 2 | BUF 55% | BUF -125 / CGY +125 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | BUF -1.5 33% | 6.2 / 6.5 (over 45%) | Ukko-Pekka Luukkonen (expected) / Dustin Wolf (expected) | BUF -142 / CGY +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | WSH @ EDM | WSH 3, EDM 4 | EDM 50% | WSH +100 / EDM -100 | 3.2 – 3.3 | 1–6 / 1–6 | 22% | EDM -1.5 30% | 6.5 / 6.5 (over 50%) | Logan Thompson (expected) / Devon Levi (expected) | WSH -105 / EDM -115 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | DAL @ SEA | DAL 3, SEA 2 | DAL 62% | DAL -160 / SEA +160 | 3.4 – 2.7 | 1–6 / 1–5 | 22% | DAL -1.5 39% | 6.1 / 5.5 (over 54%) | Jake Oettinger (expected) / Joey Daccord (expected) | DAL -175 / SEA +145 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | UTA @ VGK | UTA 3, VGK 4 | VGK 60% | UTA +150 / VGK -150 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | VGK -1.5 39% | 6.4 / 6.5 (over 48%) | Sebastian Cossa (expected) / Carter Hart (expected) | UTA +154 / VGK -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | MIN @ LAK | MIN 3, LAK 2 | MIN 58% | MIN -135 / LAK +135 | 3.2 – 2.7 | 1–6 / 1–5 | 22% | MIN -1.5 36% | 6.0 / 5.5 (over 52%) | Jesper Wallstedt (expected) / Darcy Kuemper (expected) | MIN -135 / LAK +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Friday, December 4

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | SJS @ NYI | SJS 3, NYI 4 | NYI 61% | SJS +155 / NYI -155 | 2.8 – 3.6 | 1–5 / 1–6 | 20% | NYI -1.5 40% | 6.4 | Alex Nedeljkovic (expected) / Semyon Varlamov (expected) | – | no line yet (model fair NYI -1.5 +150 / SJS +1.5 -150) | no line yet | no line yet |
| 8:00 PM | CHI @ STL | CHI 3, STL 4 | STL 69% | CHI +225 / STL -225 | 2.5 – 3.8 | 1–5 / 1–6 | 20% | STL -1.5 48% | 6.3 | Drew Commesso (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +105 / CHI +1.5 -105) | no line yet | no line yet |
| 9:00 PM | BUF @ VAN | BUF 4, VAN 3 | BUF 62% | BUF -165 / VAN +165 | 3.6 – 2.8 | 1–6 / 1–5 | 21% | BUF -1.5 40% | 6.5 | Alex Lyon (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 -145 / BUF -1.5 +145) | no line yet | no line yet |
| 10:00 PM | SEA @ ANA | SEA 3, ANA 4 | ANA 56% | SEA +130 / ANA -130 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | ANA -1.5 36% | 6.5 | Nikke Kokko (expected) / Laurent Brossoit (expected) | – | no line yet (model fair ANA -1.5 +180 / SEA +1.5 -180) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 444 | 0.6604 | 0.2340 | 62.2% | 1.37 | 1.85 | 89.5% |
| Model only (before blending) | 444 | 0.6625 | 0.2351 | 60.1% | – | – | – |
| Elo | 444 | 0.6742 | 0.2407 | 57.7% | – | – | – |
| Final prediction, games with a line | 310 | 0.6660 | 0.2366 | 61.0% | 1.37 | 1.89 | 89.5% |
| Model only, games with a line | 310 | 0.6689 | 0.2382 | 58.1% | – | – | – |
| Betting market (de-vigged moneyline) | 310 | 0.6641 | 0.2357 | 61.3% | – | 1.88 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 21.4%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 14 | 8-6-0 | 15.6 | +4.52 | +29.0% | +5.4% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 47 of 66 games (71%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 1

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| CGY @ DET | 2–3 | 3–1 | 41% | yes | Dustin Wolf / Daniil Tarasov |
| FLA @ NYI | 3–2 | 6–3 | 52% | no | Jacob Markstrom / Ilya Sorokin |
| VAN @ WSH | 3–4 | 0–3 | 76% | no | Leevi Meriläinen / Logan Thompson |
| SJS @ NJD | 3–4 | 2–5 | 73% | yes | Yaroslav Askarov / Connor Hellebuyck |
| COL @ BOS | 3–2 | 6–3 | 52% | no | Mackenzie Blackwood / Jeremy Swayman |
| BUF @ EDM | 3–4 | 2–3 (SO) | 57% | yes | Colten Ellis / Devon Levi |
| DAL @ SEA | 3–2 | 4–2 | 59% | yes | Jake Oettinger / Joey Daccord |
| MIN @ ANA | 4–3 | 5–4 (OT) | 63% | yes | Jesper Wallstedt / Lukas Dostal |
| VGK @ LAK | 3–2 | 3–4 (SO) | 47% | yes | Carter Hart / Darcy Kuemper |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.82 | +0.54 | +0.28 | 3.48 | 2.36 | 8.50 | 6.96 | 1609 |
| 2 | TBL | +0.46 | +0.21 | +0.24 | 2.95 | 2.35 | 7.95 | 7.60 | 1540 |
| 3 | UTA | +0.39 | +0.24 | +0.16 | 3.12 | 2.40 | 8.09 | 8.57 | 1501 |
| 4 | COL | +0.31 | +0.27 | +0.04 | 2.91 | 2.66 | 7.72 | 7.88 | 1573 |
| 5 | MIN | +0.31 | +0.08 | +0.23 | 2.74 | 2.40 | 8.43 | 7.75 | 1563 |
| 6 | OTT | +0.28 | +0.06 | +0.22 | 2.80 | 2.37 | 7.70 | 7.96 | 1534 |
| 7 | VGK | +0.24 | +0.06 | +0.19 | 2.63 | 2.43 | 9.41 | 7.47 | 1525 |
| 8 | NJD | +0.21 | +0.06 | +0.15 | 2.78 | 2.44 | 9.09 | 7.58 | 1536 |
| 9 | PIT | +0.18 | +0.15 | +0.03 | 2.97 | 2.57 | 7.86 | 7.90 | 1472 |
| 10 | WSH | +0.18 | +0.18 | +0.00 | 2.96 | 2.64 | 7.94 | 7.77 | 1506 |
| 11 | FLA | +0.15 | -0.00 | +0.15 | 2.56 | 2.48 | 9.12 | 7.62 | 1517 |
| 12 | DAL | +0.14 | -0.07 | +0.21 | 2.52 | 2.42 | 9.46 | 7.10 | 1533 |
| 13 | BUF | +0.08 | +0.10 | -0.02 | 2.74 | 2.67 | 8.04 | 8.36 | 1507 |
| 14 | STL | +0.06 | +0.06 | -0.00 | 2.71 | 2.68 | 7.19 | 8.10 | 1509 |
| 15 | EDM | +0.03 | +0.02 | +0.02 | 2.43 | 2.63 | 9.45 | 8.14 | 1532 |
| 16 | LAK | +0.02 | -0.16 | +0.18 | 2.39 | 2.44 | 8.43 | 7.94 | 1478 |
| 17 | BOS | +0.01 | +0.04 | -0.03 | 2.71 | 2.73 | 7.42 | 7.88 | 1516 |
| 18 | MTL | +0.01 | +0.01 | +0.00 | 2.76 | 2.67 | 7.52 | 8.27 | 1514 |
| 19 | NYR | +0.00 | -0.02 | +0.02 | 2.69 | 2.66 | 8.58 | 7.71 | 1491 |
| 20 | WPG | -0.08 | -0.10 | +0.02 | 2.49 | 2.65 | 8.35 | 8.99 | 1494 |
| 21 | NSH | -0.11 | -0.00 | -0.11 | 2.72 | 2.81 | 7.76 | 7.54 | 1505 |
| 22 | DET | -0.12 | -0.10 | -0.03 | 2.64 | 2.69 | 8.47 | 8.37 | 1472 |
| 23 | TOR | -0.13 | -0.07 | -0.06 | 2.43 | 2.71 | 8.59 | 8.32 | 1461 |
| 24 | CBJ | -0.15 | -0.07 | -0.08 | 2.62 | 2.74 | 7.55 | 8.47 | 1477 |
| 25 | PHI | -0.18 | -0.19 | +0.01 | 2.41 | 2.63 | 7.83 | 7.49 | 1471 |
| 26 | NYI | -0.20 | -0.04 | -0.16 | 2.68 | 2.90 | 6.97 | 8.65 | 1489 |
| 27 | CGY | -0.30 | -0.13 | -0.16 | 2.53 | 2.87 | 6.89 | 7.72 | 1459 |
| 28 | ANA | -0.34 | +0.01 | -0.36 | 2.65 | 3.02 | 7.66 | 8.08 | 1473 |
| 29 | SEA | -0.36 | -0.17 | -0.19 | 2.33 | 2.89 | 7.08 | 8.36 | 1468 |
| 30 | CHI | -0.57 | -0.28 | -0.29 | 2.19 | 2.96 | 7.01 | 8.07 | 1444 |
| 31 | SJS | -0.60 | -0.20 | -0.40 | 2.42 | 3.06 | 7.27 | 9.40 | 1441 |
| 32 | VAN | -0.79 | -0.29 | -0.50 | 2.16 | 3.18 | 7.30 | 8.63 | 1387 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 71% | +0.43 | +0.18 |
| WSH | Logan Thompson | 71% | +0.28 | +0.12 |
| BOS | Jeremy Swayman | 74% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 70% | +0.25 | +0.10 |
| MTL | Jacob Fowler | 63% | +0.25 | +0.10 |
| MIN | Jesper Wallstedt | 80% | +0.22 | +0.09 |
| OTT | Linus Ullmark | 59% | +0.20 | +0.08 |
| STL | Joel Hofer | 69% | +0.20 | +0.08 |
| TBL | Andrei Vasilevskiy | 70% | +0.18 | +0.08 |
| DAL | Jake Oettinger | 78% | +0.17 | +0.07 |
| NJD | Connor Hellebuyck | 65% | +0.13 | +0.06 |
| CHI | Spencer Knight | 77% | +0.12 | +0.05 |
| TOR | Anthony Stolarz | 58% | +0.06 | +0.03 |
| WPG | Stuart Skinner | 68% | +0.02 | +0.01 |
| EDM | Devon Levi | 57% | +0.01 | +0.01 |
| CAR | Pyotr Kochetkov | 57% | +0.00 | +0.00 |
| NYR | Dylan Garand | 54% | -0.03 | -0.01 |
| NSH | Juuse Saros | 70% | -0.10 | -0.04 |
| PHI | Dan Vladar | 51% | -0.11 | -0.04 |
| CBJ | Cam Talbot | 64% | -0.14 | -0.06 |
| VGK | Carter Hart | 57% | -0.14 | -0.06 |
| BUF | Ukko-Pekka Luukkonen | 52% | -0.15 | -0.06 |
| SEA | Joey Daccord | 56% | -0.17 | -0.07 |
| DET | John Gibson | 54% | -0.17 | -0.07 |
| SJS | Yaroslav Askarov | 62% | -0.18 | -0.08 |
| UTA | Karel Vejmelka | 58% | -0.18 | -0.08 |
| LAK | Darcy Kuemper | 64% | -0.20 | -0.08 |
| CGY | Dustin Wolf | 52% | -0.21 | -0.09 |
| FLA | Jacob Markstrom | 62% | -0.23 | -0.10 |
| ANA | Lukas Dostal | 40% | -0.33 | -0.14 |
| PIT | Arturs Silovs | 55% | -0.39 | -0.16 |
| VAN | Leevi Meriläinen | 69% | -0.42 | -0.18 |

## Current model fit

- Fitted on 6036 games from 2022-23 to 2026-27.
- Home ice: +2.8% goals for the home team relative to the visitor.
- Second night of a back-to-back: -5.8% goals scored, +2.8% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 59% on the betting line wherever there is one (fitted on 310 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
