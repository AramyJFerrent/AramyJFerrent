# NHL score predictions

Updated Sat Dec 19, 2026 12:47 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Saturday, December 19

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 65% | BOS +185 / NJD -185 | 2.7 – 3.7 | 1–5 / 1–6 | 21% | NJD -1.5 44% | 6.4 / 6.5 (over 47%) | Michael DiPietro (confirmed) / Connor Hellebuyck (expected) | BOS +170 / NJD -205 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 1:00 PM | CGY @ FLA | CGY 2, FLA 3 | FLA 66% | CGY +190 / FLA -190 | 2.5 – 3.6 | 1–5 / 1–6 | 21% | FLA -1.5 45% | 6.1 / 5.5 (over 54%) | Dustin Wolf (expected) / Jacob Markstrom (expected) | CGY +195 / FLA -238 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 3:30 PM | UTA @ EDM | UTA 3, EDM 4 | EDM 52% | UTA +110 / EDM -110 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | EDM -1.5 32% | 6.2 / 6.5 (over 46%) | Karel Vejmelka (expected) / Tristan Jarry (confirmed) | UTA +105 / EDM -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TBL @ TOR | TBL 3, TOR 2 | TBL 57% | TBL -130 / TOR +130 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | TBL -1.5 35% | 6.1 / 6.5 (over 44%) | Andrei Vasilevskiy (expected) / Anthony Stolarz (expected) | TBL -135 / TOR +114 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | STL @ WSH | STL 3, WSH 4 | WSH 60% | STL +150 / WSH -150 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | WSH -1.5 38% | 6.5 / 6.5 (over 49%) | Joel Hofer (expected) / Logan Thompson (expected) | STL +140 / WSH -166 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | LAK @ CBJ | LAK 2, CBJ 3 | CBJ 52% | LAK +110 / CBJ -110 | 3.0 – 3.1 | 1–5 / 1–5 | 22% | CBJ -1.5 30% | 6.0 / 5.5 (over 53%) | Anton Forsberg (expected) / Cam Talbot (expected) | LAK -105 / CBJ -115 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | MTL @ MIN | MTL 2, MIN 3 | MIN 58% | MTL +140 / MIN -140 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | MIN -1.5 37% | 6.1 / 5.5 (over 53%) | Jacob Fowler (confirmed) / Jesper Wallstedt (confirmed) | MTL +130 / MIN -155 | no edge | no edge | no edge |
| 7:00 PM | DAL @ WPG | DAL 3, WPG 2 | DAL 55% | DAL -125 / WPG +125 | 3.2 – 2.8 | 1–6 / 1–5 | 22% | DAL -1.5 34% | 6.0 / 5.5 (over 51%) | Jake Oettinger (expected) / Stuart Skinner (expected) | DAL -142 / WPG +120 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 10:00 PM | SJS @ VAN | SJS 4, VAN 3 | SJS 59% | SJS -145 / VAN +145 | 3.7 – 3.1 | 1–6 / 1–5 | 20% | SJS -1.5 39% | 6.8 / 6.5 (over 54%) | Yaroslav Askarov (expected) / Leevi Meriläinen (expected) | SJS -162 / VAN +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Sunday, December 20

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 AM | OTT @ CHI | OTT 3, CHI 2 | OTT 69% | OTT -220 / CHI +220 | 3.7 – 2.5 | 1–6 / 1–5 | 19% | OTT -1.5 48% | 6.1 | Linus Ullmark (63%?) / Spencer Knight (73%?) | – | no line yet (model fair CHI +1.5 -110 / OTT -1.5 +110) | no line yet | no line yet |
| 1:00 PM | PHI @ BOS | PHI 2, BOS 3 | BOS 52% | PHI +110 / BOS -110 | 3.0 – 3.1 | 1–5 / 1–6 | 22% | BOS -1.5 31% | 6.2 | Joseph Woll (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +225 / PHI +1.5 -225) | no line yet | no line yet |
| 5:00 PM | TBL @ DET | TBL 3, DET 2 | TBL 54% | TBL -115 / DET +115 | 3.2 – 3.0 | 1–6 / 1–5 | 21% | TBL -1.5 33% | 6.2 | Dennis Hildeby (expected) / John Gibson (expected) | – | no line yet (model fair DET +1.5 -200 / TBL -1.5 +200) | no line yet | no line yet |
| 5:00 PM | DAL @ WPG | DAL 3, WPG 2 | DAL 56% | DAL -125 / WPG +125 | 3.2 – 2.8 | 1–6 / 1–5 | 23% | DAL -1.5 34% | 6.0 | Casey DeSmith (expected) / Nico Daws (expected) | – | no line yet (model fair WPG +1.5 -195 / DAL -1.5 +195) | no line yet | no line yet |
| 6:00 PM | LAK @ BUF | LAK 2, BUF 3 | BUF 59% | LAK +145 / BUF -145 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | BUF -1.5 38% | 6.2 | Darcy Kuemper (68%?) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF -1.5 +165 / LAK +1.5 -165) | no line yet | no line yet |
| 7:00 PM | NSH @ NJD | NSH 3, NJD 4 | NJD 57% | NSH +130 / NJD -130 | 3.0 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 36% | 6.4 | Juuse Saros (expected) / Jake Allen (expected) | – | no line yet (model fair NJD -1.5 +180 / NSH +1.5 -180) | no line yet | no line yet |
| 7:00 PM | NYR @ NYI | NYR 3, NYI 4 | NYI 53% | NYR +110 / NYI -110 | 3.1 – 3.3 | 1–5 / 1–6 | 22% | NYI -1.5 32% | 6.3 | Joonas Korpisalo (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI -1.5 +215 / NYR +1.5 -215) | no line yet | no line yet |
| 7:00 PM | ANA @ EDM | ANA 3, EDM 4 | EDM 60% | ANA +150 / EDM -150 | 2.9 – 3.6 | 1–5 / 1–6 | 21% | EDM -1.5 38% | 6.5 | Ville Husso (expected) / Devon Levi (expected) | – | no line yet (model fair EDM -1.5 +160 / ANA +1.5 -160) | no line yet | no line yet |
| 8:00 PM | SEA @ COL | SEA 3, COL 4 | COL 71% | SEA +240 / COL -240 | 2.6 – 4.0 | 1–5 / 1–7 | 18% | COL -1.5 50% | 6.6 | Philipp Grubauer (expected) / Scott Wedgewood (expected) | – | no line yet (model fair COL -1.5 -100 / SEA +1.5 +100) | no line yet | no line yet |

\* price not posted; assumed -110.

## Monday, December 21

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2:00 PM | WSH @ TOR | WSH 3, TOR 2 | WSH 56% | WSH -125 / TOR +125 | 3.3 – 2.9 | 1–6 / 1–5 | 22% | WSH -1.5 35% | 6.2 | Logan Thompson (expected) / Anthony Stolarz (expected) | – | no line yet (model fair TOR +1.5 -190 / WSH -1.5 +190) | no line yet | no line yet |
| 7:00 PM | STL @ FLA | STL 3, FLA 4 | FLA 53% | STL +110 / FLA -110 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | FLA -1.5 31% | 6.2 | Joel Hofer (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +220 / STL +1.5 -220) | no line yet | no line yet |
| 7:00 PM | CBJ @ PHI | CBJ 4, PHI 3 | CBJ 53% | CBJ -110 / PHI +110 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | CBJ -1.5 32% | 6.3 | Cam Talbot (expected) / Aleksei Kolosov (expected) | – | no line yet (model fair PHI +1.5 -210 / CBJ -1.5 +210) | no line yet | no line yet |
| 9:00 PM | UTA @ VAN | UTA 4, VAN 3 | UTA 73% | UTA -275 / VAN +275 | 4.2 – 2.6 | 2–7 / 1–5 | 18% | UTA -1.5 53% | 6.8 | Karel Vejmelka (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 +115 / UTA -1.5 -115) | no line yet | no line yet |
| 10:00 PM | CAR @ VGK | CAR 4, VGK 3 | CAR 61% | CAR -160 / VGK +160 | 3.5 – 2.8 | 1–6 / 1–5 | 21% | CAR -1.5 40% | 6.3 | Pyotr Kochetkov (expected) / Carter Hart (expected) | – | no line yet (model fair VGK +1.5 -150 / CAR -1.5 +150) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 558 | 0.6558 | 0.2318 | 62.5% | 1.38 | 1.88 | 89.3% |
| Model only (before blending) | 558 | 0.6595 | 0.2337 | 60.9% | – | – | – |
| Elo | 558 | 0.6713 | 0.2393 | 58.2% | – | – | – |
| Final prediction, games with a line | 424 | 0.6584 | 0.2331 | 61.8% | 1.38 | 1.92 | 89.3% |
| Model only, games with a line | 424 | 0.6632 | 0.2355 | 59.7% | – | – | – |
| Betting market (de-vigged moneyline) | 424 | 0.6561 | 0.2320 | 62.0% | – | 1.92 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.2%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 59 of 92 games (64%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Thursday, December 17

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| STL @ BOS | 3–4 | 5–3 | 43% | yes | Joel Hofer / Jeremy Swayman |
| CGY @ TBL | 3–4 | 3–4 (OT) | 67% | yes | Dustin Wolf / Dennis Hildeby |
| LAK @ PIT | 3–4 | 3–2 (OT) | 47% | yes | Darcy Kuemper / Sergei Murashov |
| DET @ WSH | 3–4 | 4–1 | 36% | yes | Michal Postava / Logan Thompson |
| SEA @ CBJ | 3–4 | 3–4 (OT) | 61% | yes | Philipp Grubauer / Cam Talbot |
| TOR @ NJD | 2–3 | 1–2 | 64% | yes | Anthony Stolarz / Connor Hellebuyck |
| DAL @ EDM | 2–3 | 1–5 | 52% | yes | Casey DeSmith / Devon Levi |
| CAR @ UTA | 4–3 | 0–1 | 37% | no | Brandon Bussi / Karel Vejmelka |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.81 | +0.53 | +0.28 | 3.50 | 2.37 | 8.43 | 6.82 | 1618 |
| 2 | COL | +0.38 | +0.24 | +0.14 | 2.95 | 2.53 | 7.79 | 7.88 | 1570 |
| 3 | TBL | +0.37 | +0.13 | +0.24 | 2.86 | 2.37 | 7.80 | 7.44 | 1525 |
| 4 | MIN | +0.35 | +0.08 | +0.27 | 2.80 | 2.34 | 8.32 | 7.80 | 1559 |
| 5 | VGK | +0.31 | +0.05 | +0.27 | 2.63 | 2.34 | 8.94 | 7.56 | 1526 |
| 6 | UTA | +0.31 | +0.16 | +0.15 | 3.00 | 2.45 | 7.94 | 8.37 | 1507 |
| 7 | WSH | +0.27 | +0.21 | +0.07 | 2.99 | 2.58 | 7.65 | 7.67 | 1522 |
| 8 | OTT | +0.25 | +0.03 | +0.22 | 2.74 | 2.41 | 7.47 | 7.78 | 1540 |
| 9 | NJD | +0.23 | +0.09 | +0.14 | 2.73 | 2.49 | 8.95 | 7.24 | 1563 |
| 10 | DAL | +0.18 | -0.02 | +0.20 | 2.62 | 2.44 | 9.26 | 7.07 | 1532 |
| 11 | PIT | +0.16 | +0.09 | +0.07 | 2.87 | 2.56 | 7.72 | 7.98 | 1480 |
| 12 | EDM | +0.14 | +0.02 | +0.12 | 2.48 | 2.52 | 9.59 | 8.20 | 1554 |
| 13 | FLA | +0.12 | +0.02 | +0.10 | 2.61 | 2.57 | 9.17 | 7.44 | 1522 |
| 14 | BUF | +0.04 | +0.11 | -0.07 | 2.79 | 2.75 | 7.88 | 8.21 | 1515 |
| 15 | LAK | +0.04 | -0.13 | +0.17 | 2.47 | 2.46 | 8.50 | 7.87 | 1472 |
| 16 | MTL | +0.02 | +0.03 | -0.00 | 2.82 | 2.69 | 7.76 | 8.18 | 1517 |
| 17 | STL | -0.01 | +0.06 | -0.07 | 2.73 | 2.76 | 6.93 | 7.99 | 1503 |
| 18 | BOS | -0.05 | +0.01 | -0.06 | 2.64 | 2.76 | 7.36 | 7.94 | 1512 |
| 19 | NYR | -0.06 | -0.01 | -0.05 | 2.67 | 2.74 | 8.53 | 8.13 | 1487 |
| 20 | TOR | -0.07 | -0.08 | +0.01 | 2.48 | 2.64 | 8.27 | 8.07 | 1451 |
| 21 | NSH | -0.13 | -0.00 | -0.13 | 2.70 | 2.83 | 7.95 | 7.35 | 1499 |
| 22 | PHI | -0.13 | -0.13 | -0.01 | 2.57 | 2.67 | 7.68 | 7.31 | 1477 |
| 23 | CBJ | -0.17 | -0.04 | -0.12 | 2.69 | 2.81 | 7.29 | 8.07 | 1483 |
| 24 | DET | -0.18 | -0.12 | -0.06 | 2.60 | 2.74 | 8.77 | 8.14 | 1466 |
| 25 | NYI | -0.19 | -0.06 | -0.13 | 2.69 | 2.86 | 7.11 | 8.81 | 1481 |
| 26 | ANA | -0.25 | +0.03 | -0.27 | 2.68 | 2.94 | 7.48 | 7.76 | 1482 |
| 27 | WPG | -0.26 | -0.10 | -0.16 | 2.50 | 2.89 | 8.00 | 8.71 | 1493 |
| 28 | CGY | -0.33 | -0.08 | -0.26 | 2.69 | 2.97 | 6.65 | 7.73 | 1443 |
| 29 | SEA | -0.43 | -0.17 | -0.25 | 2.26 | 2.96 | 6.90 | 8.21 | 1468 |
| 30 | SJS | -0.53 | -0.18 | -0.35 | 2.39 | 3.01 | 7.36 | 9.47 | 1449 |
| 31 | CHI | -0.54 | -0.30 | -0.24 | 2.20 | 2.91 | 6.96 | 8.01 | 1417 |
| 32 | VAN | -0.73 | -0.30 | -0.43 | 2.16 | 3.11 | 7.41 | 8.61 | 1370 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 64% | +0.51 | +0.21 |
| WSH | Logan Thompson | 85% | +0.31 | +0.13 |
| STL | Joel Hofer | 74% | +0.25 | +0.10 |
| OTT | Linus Ullmark | 63% | +0.25 | +0.10 |
| COL | Mackenzie Blackwood | 37% | +0.24 | +0.10 |
| MTL | Jacob Fowler | 59% | +0.22 | +0.09 |
| NJD | Connor Hellebuyck | 78% | +0.22 | +0.09 |
| TBL | Andrei Vasilevskiy | 70% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 73% | +0.17 | +0.07 |
| EDM | Devon Levi | 70% | +0.15 | +0.06 |
| MIN | Jesper Wallstedt | 75% | +0.13 | +0.06 |
| BOS | Jeremy Swayman | 73% | +0.13 | +0.05 |
| TOR | Anthony Stolarz | 59% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 57% | +0.06 | +0.03 |
| WPG | Stuart Skinner | 57% | +0.04 | +0.02 |
| NYR | Dylan Garand | 53% | -0.00 | -0.00 |
| CHI | Spencer Knight | 73% | -0.06 | -0.03 |
| BUF | Ukko-Pekka Luukkonen | 54% | -0.07 | -0.03 |
| PHI | Joseph Woll | 70% | -0.09 | -0.04 |
| UTA | Karel Vejmelka | 66% | -0.10 | -0.04 |
| DET | Daniil Tarasov | 48% | -0.10 | -0.04 |
| SEA | Philipp Grubauer | 44% | -0.11 | -0.05 |
| FLA | Jacob Markstrom | 67% | -0.15 | -0.06 |
| NSH | Juuse Saros | 78% | -0.17 | -0.07 |
| CBJ | Cam Talbot | 51% | -0.20 | -0.08 |
| CGY | Dustin Wolf | 56% | -0.22 | -0.09 |
| SJS | Yaroslav Askarov | 68% | -0.22 | -0.09 |
| VGK | Adin Hill | 54% | -0.26 | -0.11 |
| LAK | Darcy Kuemper | 68% | -0.26 | -0.11 |
| ANA | Ville Husso | 40% | -0.27 | -0.11 |
| PIT | Arturs Silovs | 51% | -0.35 | -0.15 |
| VAN | Leevi Meriläinen | 63% | -0.50 | -0.21 |

## Current model fit

- Fitted on 6150 games from 2022-23 to 2026-27.
- Home ice: +2.4% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.3% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 72% on the betting line wherever there is one (fitted on 424 logged games, shrunk toward the backtest value).
- Simulator: 22.3% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
