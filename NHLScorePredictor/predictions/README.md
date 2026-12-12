# NHL score predictions

Updated Sat Dec 12, 2026 01:41 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Saturday, December 12

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | NJD @ BOS | NJD 4, BOS 3 | NJD 58% | NJD -135 / BOS +135 | 3.4 – 2.9 | 1–6 / 1–5 | 21% | NJD -1.5 36% | 6.4 / 6.5 (over 48%) | Connor Hellebuyck (expected) / Jeremy Swayman (expected) | NJD -155 / BOS +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 1:00 PM | MTL @ CBJ | MTL 4, CBJ 3 | MTL 53% | MTL -115 / CBJ +115 | 3.3 – 3.1 | 1–6 / 1–5 | 21% | MTL -1.5 33% | 6.3 / 6.5 (over 47%) | Jakub Dobes (confirmed) / Cam Talbot (expected) | MTL -125 / CBJ +105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | PIT @ TBL | PIT 3, TBL 4 | TBL 60% | PIT +150 / TBL -150 | 2.9 – 3.5 | 1–5 / 1–6 | 20% | TBL -1.5 39% | 6.3 / 6.5 (over 47%) | Sergei Murashov (expected) / Andrei Vasilevskiy (expected) | PIT +130 / TBL -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | WPG @ MIN | WPG 3, MIN 4 | MIN 64% | WPG +180 / MIN -180 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | MIN -1.5 43% | 6.2 / 6.5 (over 45%) | Stuart Skinner (expected) / Jesper Wallstedt (confirmed) | WPG +164 / MIN -198 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | ANA @ BUF | ANA 3, BUF 4 | BUF 57% | ANA +135 / BUF -135 | 3.2 – 3.6 | 1–6 / 1–6 | 20% | BUF -1.5 37% | 6.8 / 6.5 (over 55%) | Lukas Dostal (expected) / Ukko-Pekka Luukkonen (expected) | ANA +110 / BUF -130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | VGK @ TOR | VGK 3, TOR 2 | VGK 60% | VGK -150 / TOR +150 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | VGK -1.5 38% | 6.2 / 6.5 (over 44%) | Carter Hart (expected) / Anthony Stolarz (expected) | VGK -155 / TOR +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | EDM @ OTT | EDM 2, OTT 3 | OTT 56% | EDM +125 / OTT -125 | 2.9 – 3.2 | 1–5 / 1–6 | 22% | OTT -1.5 35% | 6.1 / 5.5 (over 54%) | Devon Levi (expected) / Linus Ullmark (expected) | EDM +114 / OTT -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | FLA @ DET | FLA 3, DET 2 | FLA 64% | FLA -175 / DET +175 | 3.5 – 2.6 | 1–6 / 1–5 | 21% | FLA -1.5 42% | 6.1 / 5.5 (over 54%) | Jacob Markstrom (expected) / John Gibson (expected) | FLA -192 / DET +160 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | UTA @ CHI | UTA 4, CHI 3 | UTA 66% | UTA -195 / CHI +195 | 3.7 – 2.7 | 1–6 / 1–5 | 20% | UTA -1.5 45% | 6.4 / 6.5 (over 49%) | Karel Vejmelka (expected) / Spencer Knight (expected) | UTA -205 / CHI +170 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | STL @ DAL | STL 2, DAL 3 | DAL 61% | STL +160 / DAL -160 | 2.6 – 3.3 | 1–5 / 1–6 | 21% | DAL -1.5 39% | 5.9 / 5.5 (over 51%) | Joel Hofer (expected) / Jake Oettinger (expected) | STL +154 / DAL -185 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:00 PM | WSH @ COL | WSH 3, COL 4 | COL 57% | WSH +135 / COL -135 | 3.1 – 3.6 | 1–6 / 1–6 | 21% | COL -1.5 37% | 6.8 / 6.5 (over 54%) | Logan Thompson (expected) / Ilya Nabokov (expected) | WSH +130 / COL -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | VAN @ LAK | VAN 3, LAK 4 | LAK 69% | VAN +220 / LAK -220 | 2.5 – 3.7 | 1–5 / 1–6 | 20% | LAK -1.5 47% | 6.2 / 6.5 (over 45%) | Leevi Meriläinen (expected) / Anton Forsberg (expected) | VAN +215 / LAK -265 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | NSH @ SEA | NSH 4, SEA 3 | NSH 58% | NSH -140 / SEA +140 | 3.5 – 3.0 | 1–6 / 1–5 | 21% | NSH -1.5 38% | 6.5 / 6.5 (over 50%) | Juuse Saros (expected) / Philipp Grubauer (expected) | NSH -155 / SEA +130 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Sunday, December 13

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | BOS @ CAR | BOS 3, CAR 4 | CAR 75% | BOS +300 / CAR -300 | 2.5 – 4.2 | 1–5 / 2–7 | 17% | CAR -1.5 55% | 6.7 | Michael DiPietro (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -125 / BOS +1.5 +125) | no line yet | no line yet |
| 6:00 PM | CBJ @ NYR | CBJ 2, NYR 3 | NYR 54% | CBJ +120 / NYR -120 | 3.0 – 3.3 | 1–5 / 1–6 | 23% | NYR -1.5 33% | 6.2 | Jet Greaves (expected) / Joonas Korpisalo (expected) | – | no line yet (model fair NYR -1.5 +200 / CBJ +1.5 -200) | no line yet | no line yet |
| 7:00 PM | ANA @ TOR | ANA 3, TOR 4 | TOR 55% | ANA +120 / TOR -120 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | TOR -1.5 35% | 6.5 | Ville Husso (expected) / Sergei Bobrovsky (expected) | – | no line yet (model fair TOR -1.5 +190 / ANA +1.5 -190) | no line yet | no line yet |
| 8:00 PM | TBL @ STL | TBL 4, STL 3 | TBL 57% | TBL -130 / STL +130 | 3.4 – 3.0 | 1–6 / 1–5 | 22% | TBL -1.5 36% | 6.4 | Dennis Hildeby (expected) / Jordan Binnington (expected) | – | no line yet (model fair STL +1.5 -180 / TBL -1.5 +180) | no line yet | no line yet |

\* price not posted; assumed -110.

## Monday, December 14

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | BUF @ OTT | BUF 3, OTT 4 | OTT 62% | BUF +160 / OTT -160 | 2.8 – 3.5 | 1–5 / 1–6 | 21% | OTT -1.5 40% | 6.3 | Ukko-Pekka Luukkonen (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +150 / BUF +1.5 -150) | no line yet | no line yet |
| 7:00 PM | FLA @ PHI | FLA 3, PHI 2 | FLA 55% | FLA -125 / PHI +125 | 3.2 – 2.9 | 1–6 / 1–5 | 22% | FLA -1.5 34% | 6.1 | Jacob Markstrom (expected) / Joseph Woll (expected) | – | no line yet (model fair PHI +1.5 -195 / FLA -1.5 +195) | no line yet | no line yet |
| 7:30 PM | EDM @ MTL | EDM 3, MTL 4 | MTL 50% | EDM +100 / MTL -100 | 3.1 – 3.1 | 1–5 / 1–6 | 21% | MTL -1.5 30% | 6.2 | Devon Levi (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +235 / EDM +1.5 -235) | no line yet | no line yet |
| 9:00 PM | UTA @ COL | UTA 3, COL 4 | COL 59% | UTA +145 / COL -145 | 3.0 – 3.6 | 1–5 / 1–6 | 21% | COL -1.5 38% | 6.7 | Karel Vejmelka (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 +160 / UTA +1.5 -160) | no line yet | no line yet |
| 10:00 PM | VAN @ SJS | VAN 3, SJS 4 | SJS 61% | VAN +155 / SJS -155 | 3.1 – 3.8 | 1–5 / 1–6 | 20% | SJS -1.5 40% | 6.9 | Leevi Meriläinen (expected) / Yaroslav Askarov (expected) | – | no line yet (model fair SJS -1.5 +150 / VAN +1.5 -150) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 509 | 0.6543 | 0.2311 | 63.7% | 1.39 | 1.88 | 89.4% |
| Model only (before blending) | 509 | 0.6574 | 0.2327 | 61.5% | – | – | – |
| Elo | 509 | 0.6685 | 0.2379 | 59.1% | – | – | – |
| Final prediction, games with a line | 375 | 0.6567 | 0.2322 | 63.2% | 1.39 | 1.92 | 89.3% |
| Model only, games with a line | 375 | 0.6609 | 0.2343 | 60.3% | – | – | – |
| Betting market (de-vigged moneyline) | 375 | 0.6544 | 0.2311 | 63.2% | – | 1.92 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 20.4%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 51 of 77 games (66%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Thursday, December 10

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| EDM @ BUF | 4–3 | 3–1 | 52% | yes | Devon Levi / Ukko-Pekka Luukkonen |
| ANA @ MTL | 3–4 | 4–3 (OT) | 40% | yes | Lukas Dostal / Jacob Fowler |
| VGK @ OTT | 2–3 | 2–5 | 55% | yes | Carter Hart / Linus Ullmark |
| BOS @ TBL | 2–3 | 5–1 | 41% | yes | Jeremy Swayman / Andrei Vasilevskiy |
| PIT @ FLA | 3–4 | 0–2 | 60% | no | Arturs Silovs / Jacob Markstrom |
| CGY @ NYI | 2–3 | 3–2 | 40% | yes | Devin Cooley / Ilya Sorokin |
| MIN @ CBJ | 3–2 | 4–7 | 43% | no | Jesper Wallstedt / Cam Talbot |
| CHI @ WPG | 2–3 | 2–5 | 64% | yes | Spencer Knight / Stuart Skinner |
| STL @ UTA | 3–4 | 1–3 | 56% | yes | Joel Hofer / Karel Vejmelka |
| NSH @ VAN | 4–3 | 5–1 | 70% | yes | Juuse Saros / Leevi Meriläinen |
| WSH @ SEA | 4–3 | 6–3 | 62% | yes | Logan Thompson / Joey Daccord |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.83 | +0.56 | +0.27 | 3.57 | 2.40 | 8.69 | 6.99 | 1611 |
| 2 | COL | +0.40 | +0.29 | +0.11 | 3.01 | 2.58 | 7.74 | 8.07 | 1576 |
| 3 | TBL | +0.39 | +0.15 | +0.23 | 2.92 | 2.39 | 8.03 | 7.61 | 1526 |
| 4 | MIN | +0.32 | +0.07 | +0.26 | 2.75 | 2.37 | 8.49 | 7.95 | 1555 |
| 5 | VGK | +0.32 | +0.07 | +0.25 | 2.68 | 2.37 | 9.11 | 7.69 | 1533 |
| 6 | UTA | +0.31 | +0.18 | +0.13 | 3.07 | 2.46 | 8.12 | 8.58 | 1496 |
| 7 | WSH | +0.29 | +0.24 | +0.06 | 3.03 | 2.59 | 7.85 | 7.78 | 1519 |
| 8 | NJD | +0.28 | +0.11 | +0.18 | 2.77 | 2.44 | 9.29 | 7.47 | 1560 |
| 9 | OTT | +0.28 | +0.05 | +0.22 | 2.78 | 2.40 | 7.73 | 7.91 | 1547 |
| 10 | DAL | +0.18 | -0.06 | +0.23 | 2.55 | 2.42 | 9.38 | 7.11 | 1537 |
| 11 | PIT | +0.17 | +0.11 | +0.06 | 2.92 | 2.57 | 7.90 | 7.90 | 1473 |
| 12 | EDM | +0.10 | +0.02 | +0.08 | 2.44 | 2.57 | 9.71 | 8.17 | 1551 |
| 13 | FLA | +0.09 | -0.01 | +0.10 | 2.56 | 2.59 | 9.37 | 7.56 | 1525 |
| 14 | LAK | +0.08 | -0.13 | +0.21 | 2.43 | 2.42 | 8.57 | 8.14 | 1484 |
| 15 | MTL | +0.04 | +0.03 | +0.02 | 2.86 | 2.67 | 7.72 | 8.34 | 1505 |
| 16 | BUF | +0.01 | +0.09 | -0.08 | 2.72 | 2.76 | 8.17 | 8.47 | 1507 |
| 17 | STL | +0.00 | +0.03 | -0.03 | 2.70 | 2.75 | 7.18 | 8.13 | 1514 |
| 18 | BOS | -0.01 | +0.03 | -0.04 | 2.68 | 2.75 | 7.52 | 8.18 | 1522 |
| 19 | NSH | -0.07 | +0.03 | -0.10 | 2.77 | 2.81 | 7.93 | 7.41 | 1506 |
| 20 | NYR | -0.08 | -0.02 | -0.06 | 2.66 | 2.76 | 8.70 | 8.08 | 1483 |
| 21 | TOR | -0.09 | -0.08 | -0.02 | 2.47 | 2.68 | 8.47 | 8.41 | 1454 |
| 22 | PHI | -0.15 | -0.15 | +0.01 | 2.54 | 2.65 | 7.95 | 7.43 | 1464 |
| 23 | DET | -0.15 | -0.13 | -0.03 | 2.62 | 2.69 | 8.63 | 8.46 | 1458 |
| 24 | CBJ | -0.17 | -0.05 | -0.12 | 2.65 | 2.82 | 7.55 | 8.39 | 1495 |
| 25 | NYI | -0.21 | -0.09 | -0.12 | 2.65 | 2.87 | 7.24 | 8.69 | 1482 |
| 26 | WPG | -0.23 | -0.09 | -0.14 | 2.49 | 2.87 | 8.15 | 8.85 | 1493 |
| 27 | ANA | -0.26 | +0.04 | -0.30 | 2.71 | 2.96 | 7.61 | 8.02 | 1479 |
| 28 | CGY | -0.31 | -0.09 | -0.23 | 2.66 | 2.95 | 6.83 | 7.91 | 1452 |
| 29 | SEA | -0.46 | -0.20 | -0.26 | 2.22 | 2.96 | 6.99 | 8.28 | 1463 |
| 30 | CHI | -0.56 | -0.31 | -0.25 | 2.19 | 2.93 | 7.03 | 8.16 | 1424 |
| 31 | SJS | -0.57 | -0.19 | -0.38 | 2.42 | 3.03 | 7.43 | 9.59 | 1435 |
| 32 | VAN | -0.80 | -0.31 | -0.49 | 2.14 | 3.17 | 7.37 | 8.76 | 1372 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 73% | +0.48 | +0.20 |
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
| EDM | Devon Levi | 61% | +0.08 | +0.03 |
| TOR | Anthony Stolarz | 52% | +0.07 | +0.03 |
| CAR | Pyotr Kochetkov | 60% | +0.05 | +0.02 |
| CHI | Spencer Knight | 71% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 58% | +0.02 | +0.01 |
| DET | Daniil Tarasov | 49% | -0.00 | -0.00 |
| NYR | Dylan Garand | 53% | -0.05 | -0.02 |
| BUF | Ukko-Pekka Luukkonen | 51% | -0.08 | -0.03 |
| NSH | Juuse Saros | 74% | -0.10 | -0.04 |
| CBJ | Cam Talbot | 52% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 68% | -0.14 | -0.06 |
| PHI | Joseph Woll | 61% | -0.17 | -0.07 |
| VGK | Carter Hart | 55% | -0.18 | -0.07 |
| UTA | Karel Vejmelka | 63% | -0.19 | -0.08 |
| CGY | Dustin Wolf | 51% | -0.21 | -0.09 |
| LAK | Darcy Kuemper | 65% | -0.21 | -0.09 |
| SEA | Joey Daccord | 51% | -0.25 | -0.11 |
| SJS | Yaroslav Askarov | 68% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 56% | -0.38 | -0.16 |
| ANA | Lukas Dostal | 49% | -0.42 | -0.18 |
| VAN | Leevi Meriläinen | 71% | -0.52 | -0.22 |

## Current model fit

- Fitted on 6101 games from 2022-23 to 2026-27.
- Home ice: +2.6% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.1% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 71% on the betting line wherever there is one (fitted on 375 logged games, shrunk toward the backtest value).
- Simulator: 22.1% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
