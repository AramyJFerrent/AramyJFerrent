# NHL score predictions

Updated Fri Dec 04, 2026 04:34 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Friday, December 4

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | SJS @ NYI | SJS 3, NYI 4 | NYI 60% | SJS +155 / NYI -155 | 2.9 – 3.6 | 1–5 / 1–6 | 21% | NYI -1.5 40% | 6.6 / 6.5 (over 51%) | Yaroslav Askarov (expected) / Semyon Varlamov (confirmed) | SJS +136 / NYI -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CHI @ STL | CHI 2, STL 3 | STL 70% | CHI +240 / STL -240 | 2.4 – 3.8 | 0–5 / 1–6 | 19% | STL -1.5 50% | 6.2 / 6.5 (over 44%) | Drew Commesso (expected) / Joel Hofer (confirmed) | CHI +235 / STL -290 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | BUF @ VAN | BUF 4, VAN 3 | BUF 65% | BUF -180 / VAN +180 | 3.8 – 2.9 | 1–6 / 1–5 | 20% | BUF -1.5 44% | 6.7 / 6.5 (over 53%) | Colten Ellis (confirmed) / Leevi Meriläinen (expected) | BUF -198 / VAN +164 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | SEA @ ANA | SEA 3, ANA 4 | ANA 62% | SEA +160 / ANA -160 | 3.0 – 3.8 | 1–5 / 1–6 | 21% | ANA -1.5 41% | 6.7 / 6.5 (over 53%) | Joey Daccord (expected) / Lukas Dostal (confirmed) | SEA +164 / ANA -198 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Saturday, December 5

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | DET @ BOS | DET 2, BOS 3 | BOS 59% | DET +145 / BOS -145 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | BOS -1.5 37% | 6.1 / 5.5 (over 55%) | John Gibson (confirmed) / Jeremy Swayman (confirmed) | DET +145 / BOS -175 | no edge | no edge | no edge |
| 1:00 PM | FLA @ MTL | FLA 2, MTL 3 | MTL 51% | FLA +105 / MTL -105 | 3.0 – 3.0 | 1–5 / 1–5 | 22% | MTL -1.5 30% | 6.0 / 5.5 (over 53%) | Jacob Markstrom (expected) / Jacob Fowler (confirmed) | FLA -108 / MTL -112 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 2:00 PM | CBJ @ NSH | CBJ 3, NSH 4 | NSH 55% | CBJ +120 / NSH -120 | 3.0 – 3.3 | 1–5 / 1–6 | 22% | NSH -1.5 33% | 6.4 / 6.5 (over 48%) | Cam Talbot (expected) / Juuse Saros (expected) | CBJ +110 / NSH -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:00 PM | NJD @ PIT | NJD 4, PIT 3 | NJD 56% | NJD -125 / PIT +125 | 3.5 – 3.0 | 1–6 / 1–5 | 21% | NJD -1.5 36% | 6.5 / 6.5 (over 50%) | Connor Hellebuyck (expected) / Arturs Silovs (expected) | NJD -148 / PIT +124 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | WSH @ CGY | WSH 4, CGY 3 | WSH 60% | WSH -150 / CGY +150 | 3.5 – 2.9 | 1–6 / 1–5 | 21% | WSH -1.5 39% | 6.4 / 6.5 (over 48%) | Logan Thompson (expected) / Devin Cooley (confirmed) | WSH -155 / CGY +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TBL @ OTT | TBL 2, OTT 3 | OTT 52% | TBL +110 / OTT -110 | 2.9 – 3.0 | 1–5 / 1–5 | 23% | OTT -1.5 30% | 5.9 / 5.5 (over 51%) | Andrei Vasilevskiy (expected) / Linus Ullmark (expected) | TBL +105 / OTT -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | COL @ NYR | COL 4, NYR 3 | COL 57% | COL -130 / NYR +130 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | COL -1.5 36% | 6.3 / 6.5 (over 46%) | Mackenzie Blackwood (expected) / Joonas Korpisalo (expected) | COL -142 / NYR +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TOR @ CAR | TOR 3, CAR 4 | CAR 72% | TOR +255 / CAR -255 | 2.5 – 4.0 | 1–5 / 2–7 | 18% | CAR -1.5 51% | 6.5 / 6.5 (over 49%) | Anthony Stolarz (expected) / Pyotr Kochetkov (expected) | TOR +240 / CAR -298 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | WPG @ VGK | WPG 3, VGK 4 | VGK 59% | WPG +140 / VGK -140 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | VGK -1.5 37% | 6.4 / 6.5 (over 48%) | Stuart Skinner (expected) / Carter Hart (expected) | WPG +136 / VGK -162 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | PHI @ MIN | PHI 2, MIN 3 | MIN 67% | PHI +205 / MIN -205 | 2.5 – 3.6 | 1–5 / 1–6 | 21% | MIN -1.5 45% | 6.1 / 6.5 (over 43%) | Dan Vladar (expected) / Jesper Wallstedt (expected) | PHI +190 / MIN -230 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | UTA @ LAK | UTA 4, LAK 3 | UTA 50% | UTA -100 / LAK +100 | 3.1 – 3.1 | 1–5 / 1–5 | 22% | UTA -1.5 29% | 6.2 / 6.5 (over 45%) | Karel Vejmelka (expected) / Anton Forsberg (expected) | UTA -105 / LAK -115 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | DAL @ VAN | DAL 4, VAN 2 | DAL 76% | DAL -310 / VAN +310 | 4.0 – 2.3 | 2–6 / 0–4 | 18% | DAL -1.5 55% | 6.2 / 6.5 (over 45%) | Jake Oettinger (expected) / Kevin Lankinen (expected) | DAL -340 / VAN +270 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Sunday, December 6

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | SJS @ PIT | SJS 3, PIT 4 | PIT 62% | SJS +165 / PIT -165 | 3.0 – 3.8 | 1–5 / 1–6 | 20% | PIT -1.5 42% | 6.8 | Yaroslav Askarov (expected) / Sergei Murashov (expected) | – | no line yet (model fair PIT -1.5 +140 / SJS +1.5 -140) | no line yet | no line yet |
| 5:00 PM | NSH @ STL | NSH 3, STL 4 | STL 59% | NSH +145 / STL -145 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | STL -1.5 38% | 6.3 | Justus Annunen (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +165 / NSH +1.5 -165) | no line yet | no line yet |
| 7:00 PM | OTT @ MTL | OTT 3, MTL 2 | OTT 50% | OTT -100 / MTL +100 | 3.0 – 3.0 | 1–5 / 1–5 | 22% | OTT -1.5 29% | 6.0 | Samuel Ersson (expected) / Jakub Dobes (expected) | – | no line yet (model fair MTL +1.5 -245 / OTT -1.5 +245) | no line yet | no line yet |
| 7:00 PM | EDM @ CHI | EDM 4, CHI 3 | EDM 63% | EDM -170 / CHI +170 | 3.6 – 2.7 | 1–6 / 1–5 | 21% | EDM -1.5 41% | 6.3 | Devon Levi (expected) / Spencer Knight (expected) | – | no line yet (model fair CHI +1.5 -140 / EDM -1.5 +140) | no line yet | no line yet |
| 8:00 PM | WPG @ ANA | WPG 4, ANA 3 | WPG 52% | WPG -110 / ANA +110 | 3.3 – 3.2 | 1–6 / 1–6 | 21% | WPG -1.5 32% | 6.5 | Nico Daws (expected) / Lukas Dostal (expected) | – | no line yet (model fair ANA +1.5 -215 / WPG -1.5 +215) | no line yet | no line yet |
| 8:00 PM | BUF @ SEA | BUF 4, SEA 3 | BUF 58% | BUF -140 / SEA +140 | 3.5 – 3.0 | 1–6 / 1–5 | 21% | BUF -1.5 37% | 6.6 | Ukko-Pekka Luukkonen (expected) / Joey Daccord (expected) | – | no line yet (model fair SEA +1.5 -170 / BUF -1.5 +170) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 459 | 0.6610 | 0.2343 | 62.3% | 1.38 | 1.86 | 89.4% |
| Model only (before blending) | 459 | 0.6630 | 0.2353 | 60.3% | – | – | – |
| Elo | 459 | 0.6743 | 0.2407 | 57.7% | – | – | – |
| Final prediction, games with a line | 325 | 0.6666 | 0.2369 | 61.2% | 1.38 | 1.90 | 89.4% |
| Model only, games with a line | 325 | 0.6693 | 0.2383 | 58.5% | – | – | – |
| Betting market (de-vigged moneyline) | 325 | 0.6656 | 0.2364 | 61.2% | – | 1.88 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 20.9%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 48 of 69 games (70%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Thursday, December 3

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| FLA @ TOR | 4–3 | 2–1 | 57% | yes | Jacob Markstrom / Sergei Bobrovsky |
| NJD @ OTT | 2–3 | 5–1 | 45% | yes | Connor Hellebuyck / Linus Ullmark |
| COL @ DET | 3–2 | 4–0 | 58% | no | Scott Wedgewood / Daniil Tarasov |
| SJS @ NYR | 3–4 | 3–10 | 63% | no | Alex Nedeljkovic / Dylan Garand |
| CBJ @ CAR | 3–4 | 3–2 | 28% | yes | Jet Greaves / Pyotr Kochetkov |
| NYI @ PHI | 3–2 | 3–2 | 50% | yes | Ilya Sorokin / Joseph Woll |
| CHI @ NSH | 3–4 | 0–6 | 63% | no | Spencer Knight / Juuse Saros |
| BUF @ CGY | 4–3 | 4–0 | 57% | no | Ukko-Pekka Luukkonen / Dustin Wolf |
| WSH @ EDM | 3–4 | 2–4 | 52% | yes | Logan Thompson / Devon Levi |
| DAL @ SEA | 3–2 | 3–4 | 37% | yes | Casey DeSmith / Nikke Kokko |
| UTA @ VGK | 3–4 | 1–6 | 59% | yes | Sebastian Cossa / Adin Hill |
| MIN @ LAK | 3–2 | 5–3 | 58% | yes | Jesper Wallstedt / Darcy Kuemper |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.80 | +0.55 | +0.25 | 3.53 | 2.41 | 8.46 | 6.94 | 1605 |
| 2 | TBL | +0.46 | +0.20 | +0.26 | 2.95 | 2.34 | 8.02 | 7.56 | 1543 |
| 3 | UTA | +0.35 | +0.22 | +0.13 | 3.11 | 2.43 | 8.17 | 8.50 | 1497 |
| 4 | COL | +0.34 | +0.29 | +0.05 | 2.96 | 2.66 | 7.70 | 8.00 | 1578 |
| 5 | MIN | +0.34 | +0.08 | +0.26 | 2.75 | 2.37 | 8.44 | 7.76 | 1567 |
| 6 | VGK | +0.29 | +0.08 | +0.22 | 2.67 | 2.40 | 9.37 | 7.56 | 1531 |
| 7 | OTT | +0.28 | +0.05 | +0.23 | 2.79 | 2.35 | 7.65 | 7.97 | 1527 |
| 8 | NJD | +0.21 | +0.05 | +0.16 | 2.75 | 2.44 | 9.10 | 7.53 | 1543 |
| 9 | PIT | +0.18 | +0.14 | +0.05 | 2.94 | 2.56 | 7.84 | 7.85 | 1475 |
| 10 | WSH | +0.15 | +0.17 | -0.01 | 2.96 | 2.67 | 7.89 | 7.83 | 1503 |
| 11 | DAL | +0.15 | -0.07 | +0.21 | 2.54 | 2.43 | 9.37 | 7.12 | 1530 |
| 12 | FLA | +0.14 | -0.02 | +0.16 | 2.53 | 2.48 | 9.16 | 7.60 | 1520 |
| 13 | NYR | +0.07 | +0.03 | +0.04 | 2.73 | 2.65 | 8.61 | 7.73 | 1497 |
| 14 | STL | +0.06 | +0.05 | +0.02 | 2.70 | 2.66 | 7.15 | 8.08 | 1506 |
| 15 | EDM | +0.05 | +0.02 | +0.03 | 2.45 | 2.62 | 9.51 | 8.09 | 1536 |
| 16 | BOS | +0.01 | +0.03 | -0.02 | 2.71 | 2.74 | 7.42 | 7.89 | 1516 |
| 17 | LAK | +0.00 | -0.17 | +0.18 | 2.36 | 2.45 | 8.43 | 7.95 | 1475 |
| 18 | BUF | +0.00 | +0.11 | -0.11 | 2.75 | 2.79 | 8.09 | 8.35 | 1513 |
| 19 | MTL | -0.01 | -0.01 | +0.00 | 2.75 | 2.68 | 7.49 | 8.34 | 1512 |
| 20 | NSH | -0.08 | +0.01 | -0.08 | 2.72 | 2.79 | 7.86 | 7.51 | 1511 |
| 21 | WPG | -0.09 | -0.09 | +0.00 | 2.49 | 2.68 | 8.31 | 8.97 | 1491 |
| 22 | TOR | -0.11 | -0.08 | -0.03 | 2.43 | 2.69 | 8.56 | 8.37 | 1459 |
| 23 | DET | -0.16 | -0.11 | -0.05 | 2.65 | 2.73 | 8.59 | 8.35 | 1467 |
| 24 | CBJ | -0.17 | -0.05 | -0.11 | 2.67 | 2.80 | 7.53 | 8.43 | 1482 |
| 25 | PHI | -0.17 | -0.19 | +0.02 | 2.42 | 2.62 | 7.89 | 7.48 | 1468 |
| 26 | NYI | -0.21 | -0.05 | -0.16 | 2.68 | 2.92 | 6.97 | 8.71 | 1491 |
| 27 | CGY | -0.26 | -0.10 | -0.16 | 2.65 | 2.88 | 6.89 | 7.77 | 1453 |
| 28 | ANA | -0.34 | +0.01 | -0.35 | 2.66 | 3.02 | 7.67 | 8.08 | 1473 |
| 29 | SEA | -0.36 | -0.17 | -0.19 | 2.33 | 2.90 | 7.08 | 8.27 | 1471 |
| 30 | CHI | -0.59 | -0.30 | -0.28 | 2.16 | 2.95 | 6.97 | 8.18 | 1438 |
| 31 | SJS | -0.65 | -0.20 | -0.45 | 2.41 | 3.11 | 7.29 | 9.42 | 1435 |
| 32 | VAN | -0.78 | -0.29 | -0.49 | 2.17 | 3.18 | 7.31 | 8.63 | 1387 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 51% | +0.47 | +0.20 |
| WSH | Logan Thompson | 74% | +0.29 | +0.12 |
| MTL | Jacob Fowler | 66% | +0.28 | +0.12 |
| BOS | Jeremy Swayman | 74% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 64% | +0.24 | +0.10 |
| TBL | Andrei Vasilevskiy | 73% | +0.20 | +0.08 |
| MIN | Jesper Wallstedt | 81% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 72% | +0.18 | +0.08 |
| STL | Joel Hofer | 72% | +0.17 | +0.07 |
| OTT | Linus Ullmark | 62% | +0.16 | +0.07 |
| NJD | Connor Hellebuyck | 68% | +0.15 | +0.06 |
| CHI | Spencer Knight | 59% | +0.06 | +0.03 |
| TOR | Anthony Stolarz | 53% | +0.06 | +0.03 |
| EDM | Devon Levi | 61% | +0.05 | +0.02 |
| CAR | Pyotr Kochetkov | 61% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 70% | +0.01 | +0.00 |
| NYR | Dylan Garand | 59% | -0.03 | -0.01 |
| NSH | Juuse Saros | 73% | -0.08 | -0.03 |
| BUF | Colten Ellis | 37% | -0.11 | -0.05 |
| CBJ | Cam Talbot | 58% | -0.14 | -0.06 |
| VGK | Carter Hart | 52% | -0.14 | -0.06 |
| SEA | Joey Daccord | 54% | -0.15 | -0.06 |
| PHI | Joseph Woll | 53% | -0.16 | -0.07 |
| DET | John Gibson | 49% | -0.17 | -0.07 |
| FLA | Jacob Markstrom | 66% | -0.20 | -0.08 |
| CGY | Dustin Wolf | 56% | -0.21 | -0.09 |
| UTA | Karel Vejmelka | 57% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 67% | -0.22 | -0.09 |
| SJS | Yaroslav Askarov | 78% | -0.22 | -0.09 |
| ANA | Lukas Dostal | 40% | -0.33 | -0.14 |
| PIT | Arturs Silovs | 59% | -0.38 | -0.16 |
| VAN | Leevi Meriläinen | 69% | -0.42 | -0.18 |

## Current model fit

- Fitted on 6051 games from 2022-23 to 2026-27.
- Home ice: +2.7% goals for the home team relative to the visitor.
- Second night of a back-to-back: -5.9% goals scored, +2.9% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 20%.
- Blend: 59% on the betting line wherever there is one (fitted on 325 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.01 goals per five minutes.
