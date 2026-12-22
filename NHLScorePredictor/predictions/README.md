# NHL score predictions

Updated Mon Dec 21, 2026 10:20 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | STL @ TBL | STL 2, TBL 3 | TBL 66% | STL +200 / TBL -200 | 2.6 – 3.6 | 1–5 / 1–6 | 20% | TBL -1.5 44% | 6.1 / 6.5 (over 44%) | Joel Hofer (confirmed) / Dennis Hildeby (expected) | STL +200 / TBL -245 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BOS @ NYI | BOS 3, NYI 4 | NYI 50% | BOS +100 / NYI -100 | 3.2 – 3.2 | 1–6 / 1–6 | 21% | NYI -1.5 30% | 6.3 / 6.5 (over 47%) | Jeremy Swayman (expected) / Semyon Varlamov (expected) | BOS -110 / NYI -110 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NJD @ NYR | NJD 4, NYR 3 | NJD 61% | NJD -155 / NYR +155 | 3.6 – 2.9 | 1–6 / 1–5 | 21% | NJD -1.5 40% | 6.5 / 6.5 (over 50%) | Connor Hellebuyck (expected) / Joonas Korpisalo (expected) | NJD -162 / NYR +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | BUF @ PIT | BUF 4, PIT 3 | BUF 52% | BUF -110 / PIT +110 | 3.5 – 3.3 | 1–6 / 1–6 | 22% | BUF -1.5 32% | 6.8 / 6.5 (over 54%) | Ukko-Pekka Luukkonen (expected) / Sergei Murashov (expected) | BUF -118 / PIT -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | MTL @ CBJ | MTL 3, CBJ 2 | MTL 60% | MTL -150 / CBJ +150 | 3.4 – 2.8 | 1–6 / 1–5 | 21% | MTL -1.5 39% | 6.3 / 6.5 (over 45%) | Jacob Fowler (expected) / Jet Greaves (expected) | MTL -162 / CBJ +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TOR @ DET | TOR 3, DET 4 | DET 58% | TOR +140 / DET -140 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | DET -1.5 36% | 6.1 / 5.5 (over 55%) | Anthony Stolarz (expected) / Michal Postava (confirmed) | TOR +130 / DET -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | WPG @ NSH | WPG 3, NSH 4 | NSH 57% | WPG +135 / NSH -135 | 2.9 – 3.4 | 1–5 / 1–6 | 21% | NSH -1.5 36% | 6.3 / 5.5 (over 57%) | Stuart Skinner (expected) / Juuse Saros (expected) | WPG +130 / NSH -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CGY @ DAL | CGY 2, DAL 3 | DAL 67% | CGY +205 / DAL -205 | 2.5 – 3.6 | 1–5 / 1–6 | 20% | DAL -1.5 46% | 6.1 / 5.5 (over 54%) | Dustin Wolf (expected) / Jake Oettinger (expected) | CGY +200 / DAL -245 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | LAK @ MIN | LAK 2, MIN 3 | MIN 64% | LAK +175 / MIN -175 | 2.6 – 3.5 | 1–5 / 1–6 | 22% | MIN -1.5 41% | 6.1 / 5.5 (over 53%) | Anton Forsberg (expected) / Jesper Wallstedt (confirmed) | LAK +160 / MIN -192 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:30 PM | VGK @ ANA | VGK 4, ANA 3 | VGK 53% | VGK -115 / ANA +115 | 3.4 – 3.2 | 1–6 / 1–6 | 21% | VGK -1.5 34% | 6.7 / 6.5 (over 53%) | Carter Hart (expected) / Ville Husso (expected) | VGK -122 / ANA +102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:40 PM | SJS @ SEA | SJS 4, SEA 3 | SJS 52% | SJS -105 / SEA +105 | 3.4 – 3.3 | 1–6 / 1–6 | 21% | SJS -1.5 32% | 6.7 / 6.5 (over 53%) | Alex Nedeljkovic (expected) / Philipp Grubauer (expected) | SJS -122 / SEA +102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Saturday, December 26

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6:00 PM | TBL @ FLA | TBL 2, FLA 3 | FLA 50% | TBL +100 / FLA -100 | 3.1 – 3.1 | 1–5 / 1–5 | 22% | FLA -1.5 29% | 6.2 | Dennis Hildeby (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +240 / TBL +1.5 -240) | no line yet | no line yet |
| 7:00 PM | NYI @ BOS | NYI 2, BOS 3 | BOS 54% | NYI +120 / BOS -120 | 2.9 – 3.2 | 1–5 / 1–6 | 22% | BOS -1.5 33% | 6.2 | Ilya Sorokin (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +205 / NYI +1.5 -205) | no line yet | no line yet |
| 7:00 PM | NJD @ BUF | NJD 4, BUF 3 | NJD 54% | NJD -120 / BUF +120 | 3.3 – 3.1 | 1–6 / 1–5 | 22% | NJD -1.5 33% | 6.4 | Connor Hellebuyck (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF +1.5 -205 / NJD -1.5 +205) | no line yet | no line yet |
| 7:00 PM | TOR @ MTL | TOR 2, MTL 3 | MTL 58% | TOR +140 / MTL -140 | 2.8 – 3.3 | 1–5 / 1–6 | 23% | MTL -1.5 37% | 6.1 | Anthony Stolarz (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +175 / TOR +1.5 -175) | no line yet | no line yet |
| 7:00 PM | PIT @ CAR | PIT 3, CAR 4 | CAR 74% | PIT +290 / CAR -290 | 2.5 – 4.2 | 1–5 / 2–7 | 18% | CAR -1.5 54% | 6.7 | Arturs Silovs (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -115 / PIT +1.5 +115) | no line yet | no line yet |
| 7:00 PM | DET @ NSH | DET 3, NSH 4 | NSH 56% | DET +125 / NSH -125 | 3.1 – 3.4 | 1–5 / 1–6 | 22% | NSH -1.5 34% | 6.5 | Daniil Tarasov (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +195 / DET +1.5 -195) | no line yet | no line yet |
| 7:00 PM | WPG @ MIN | WPG 2, MIN 3 | MIN 67% | WPG +200 / MIN -200 | 2.5 – 3.6 | 1–5 / 1–6 | 21% | MIN -1.5 44% | 6.1 | Stuart Skinner (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +125 / WPG +1.5 -125) | no line yet | no line yet |
| 8:00 PM | CBJ @ WSH | CBJ 3, WSH 4 | WSH 61% | CBJ +160 / WSH -160 | 2.8 – 3.6 | 1–5 / 1–6 | 20% | WSH -1.5 40% | 6.4 | Jet Greaves (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +150 / CBJ +1.5 -150) | no line yet | no line yet |
| 10:00 PM | VAN @ CGY | VAN 3, CGY 4 | CGY 65% | VAN +185 / CGY -185 | 2.9 – 3.9 | 1–5 / 1–6 | 20% | CGY -1.5 45% | 6.8 | Leevi Meriläinen (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY -1.5 +125 / VAN +1.5 -125) | no line yet | no line yet |
| 10:00 PM | UTA @ LAK | UTA 3, LAK 2 | UTA 52% | UTA -110 / LAK +110 | 3.1 – 3.0 | 1–5 / 1–5 | 23% | UTA -1.5 31% | 6.1 | Karel Vejmelka (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK +1.5 -220 / UTA -1.5 +220) | no line yet | no line yet |
| 10:00 PM | VGK @ SJS | VGK 4, SJS 3 | VGK 62% | VGK -165 / SJS +165 | 3.5 – 2.7 | 1–6 / 1–5 | 21% | VGK -1.5 40% | 6.2 | Carter Hart (expected) / Alex Nedeljkovic (expected) | – | no line yet (model fair SJS +1.5 -150 / VGK -1.5 +150) | no line yet | no line yet |

\* price not posted; assumed -110.

## Sunday, December 27

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | PHI @ CHI | PHI 3, CHI 2 | PHI 55% | PHI -125 / CHI +125 | 3.2 – 2.9 | 1–6 / 1–5 | 22% | PHI -1.5 34% | 6.1 | Joseph Woll (expected) / Spencer Knight (expected) | – | no line yet (model fair CHI +1.5 -195 / PHI -1.5 +195) | no line yet | no line yet |
| 5:00 PM | NYR @ STL | NYR 3, STL 4 | STL 57% | NYR +135 / STL -135 | 2.9 – 3.4 | 1–5 / 1–6 | 21% | STL -1.5 36% | 6.3 | Joonas Korpisalo (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +180 / NYR +1.5 -180) | no line yet | no line yet |
| 6:00 PM | EDM @ CBJ | EDM 4, CBJ 3 | EDM 63% | EDM -175 / CBJ +175 | 3.6 – 2.7 | 1–6 / 1–5 | 21% | EDM -1.5 42% | 6.3 | Devon Levi (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -140 / EDM -1.5 +140) | no line yet | no line yet |
| 7:00 PM | DAL @ MTL | DAL 3, MTL 2 | DAL 54% | DAL -120 / MTL +120 | 3.0 – 2.8 | 1–5 / 1–5 | 23% | DAL -1.5 32% | 5.8 | Jake Oettinger (expected) / Jakub Dobes (expected) | – | no line yet (model fair MTL +1.5 -215 / DAL -1.5 +215) | no line yet | no line yet |
| 7:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 59% | BOS +145 / NJD -145 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 37% | 6.2 | Michael DiPietro (expected) / Jake Allen (expected) | – | no line yet (model fair NJD -1.5 +170 / BOS +1.5 -170) | no line yet | no line yet |
| 7:00 PM | OTT @ NYI | OTT 3, NYI 2 | OTT 64% | OTT -175 / NYI +175 | 3.4 – 2.6 | 1–6 / 1–5 | 22% | OTT -1.5 41% | 6.0 | Linus Ullmark (expected) / Semyon Varlamov (expected) | – | no line yet (model fair NYI +1.5 -145 / OTT -1.5 +145) | no line yet | no line yet |
| 8:00 PM | COL @ ANA | COL 4, ANA 3 | COL 65% | COL -190 / ANA +190 | 3.9 – 2.9 | 1–6 / 1–5 | 19% | COL -1.5 45% | 6.8 | Scott Wedgewood (expected) / Ville Husso (expected) | – | no line yet (model fair ANA +1.5 -120 / COL -1.5 +120) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 584 | 0.6561 | 0.2320 | 62.3% | 1.38 | 1.85 | 89.6% |
| Model only (before blending) | 584 | 0.6595 | 0.2337 | 61.0% | – | – | – |
| Elo | 584 | 0.6705 | 0.2389 | 58.6% | – | – | – |
| Final prediction, games with a line | 449 | 0.6592 | 0.2334 | 61.5% | 1.37 | 1.88 | 89.6% |
| Model only, games with a line | 449 | 0.6635 | 0.2357 | 59.7% | – | – | – |
| Betting market (de-vigged moneyline) | 449 | 0.6570 | 0.2324 | 61.9% | – | 1.89 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 58 of 98 games (59%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, December 20

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| OTT @ CHI | 3–2 | 5–2 | 66% | yes | Linus Ullmark / Spencer Knight |
| PHI @ BOS | 3–4 | 4–1 | 47% | yes | Aleksei Kolosov / Jeremy Swayman |
| TBL @ DET | 3–2 | 1–4 | 49% | yes | Mads Sogaard / John Gibson |
| DAL @ WPG | 3–2 | 5–3 | 54% | yes | Casey DeSmith / Nico Daws |
| LAK @ BUF | 3–4 | 2–5 | 60% | yes | Darcy Kuemper / Ukko-Pekka Luukkonen |
| NSH @ NJD | 3–4 | 3–2 | 41% | yes | Justus Annunen / Connor Hellebuyck |
| NYR @ NYI | 2–3 | 3–4 (OT) | 52% | yes | Dylan Garand / Ilya Sorokin |
| ANA @ EDM | 3–4 | 2–3 | 58% | yes | Lukas Dostal / Devon Levi |
| SEA @ COL | 3–4 | 4–5 (OT) | 73% | yes | Philipp Grubauer / Ilya Nabokov |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.80 | +0.52 | +0.28 | 3.50 | 2.37 | 8.38 | 6.90 | 1620 |
| 2 | MIN | +0.39 | +0.09 | +0.29 | 2.83 | 2.31 | 8.35 | 7.78 | 1558 |
| 3 | COL | +0.37 | +0.24 | +0.13 | 2.96 | 2.54 | 7.77 | 7.84 | 1569 |
| 4 | VGK | +0.31 | +0.04 | +0.27 | 2.62 | 2.32 | 9.01 | 7.62 | 1522 |
| 5 | UTA | +0.31 | +0.16 | +0.15 | 3.00 | 2.45 | 7.91 | 8.30 | 1505 |
| 6 | TBL | +0.30 | +0.12 | +0.18 | 2.84 | 2.46 | 7.99 | 7.40 | 1524 |
| 7 | WSH | +0.27 | +0.19 | +0.08 | 2.97 | 2.56 | 7.66 | 7.68 | 1516 |
| 8 | DAL | +0.19 | -0.02 | +0.22 | 2.60 | 2.42 | 9.52 | 7.02 | 1532 |
| 9 | NJD | +0.18 | +0.09 | +0.10 | 2.74 | 2.55 | 9.06 | 7.24 | 1563 |
| 10 | OTT | +0.17 | -0.00 | +0.17 | 2.68 | 2.47 | 7.55 | 7.71 | 1535 |
| 11 | PIT | +0.13 | +0.09 | +0.04 | 2.85 | 2.60 | 7.74 | 7.98 | 1482 |
| 12 | FLA | +0.13 | +0.03 | +0.09 | 2.63 | 2.58 | 9.22 | 7.41 | 1525 |
| 13 | EDM | +0.11 | +0.01 | +0.09 | 2.48 | 2.56 | 9.54 | 8.26 | 1558 |
| 14 | BUF | +0.06 | +0.12 | -0.07 | 2.83 | 2.75 | 7.82 | 8.30 | 1522 |
| 15 | LAK | +0.03 | -0.11 | +0.14 | 2.51 | 2.51 | 8.53 | 7.80 | 1466 |
| 16 | MTL | +0.01 | +0.02 | -0.01 | 2.80 | 2.71 | 7.75 | 8.19 | 1518 |
| 17 | STL | -0.00 | +0.05 | -0.05 | 2.72 | 2.75 | 6.94 | 7.98 | 1510 |
| 18 | TOR | -0.05 | -0.06 | +0.01 | 2.55 | 2.65 | 8.24 | 8.23 | 1445 |
| 19 | BOS | -0.07 | +0.00 | -0.07 | 2.65 | 2.77 | 7.34 | 8.08 | 1501 |
| 20 | NSH | -0.08 | +0.01 | -0.09 | 2.73 | 2.79 | 7.93 | 7.21 | 1510 |
| 21 | NYR | -0.08 | -0.04 | -0.04 | 2.61 | 2.73 | 8.41 | 8.18 | 1478 |
| 22 | PHI | -0.11 | -0.12 | +0.02 | 2.54 | 2.65 | 7.67 | 7.26 | 1488 |
| 23 | DET | -0.15 | -0.12 | -0.03 | 2.59 | 2.69 | 8.74 | 8.18 | 1467 |
| 24 | NYI | -0.17 | -0.07 | -0.10 | 2.67 | 2.83 | 7.24 | 8.88 | 1487 |
| 25 | CBJ | -0.19 | -0.03 | -0.16 | 2.69 | 2.85 | 7.27 | 8.03 | 1486 |
| 26 | WPG | -0.24 | -0.10 | -0.14 | 2.48 | 2.87 | 7.93 | 8.94 | 1493 |
| 27 | ANA | -0.26 | +0.02 | -0.28 | 2.70 | 2.96 | 7.57 | 7.82 | 1478 |
| 28 | CGY | -0.35 | -0.08 | -0.27 | 2.70 | 3.00 | 6.62 | 7.80 | 1439 |
| 29 | SEA | -0.38 | -0.14 | -0.24 | 2.30 | 2.95 | 6.92 | 8.11 | 1464 |
| 30 | CHI | -0.46 | -0.28 | -0.18 | 2.26 | 2.85 | 6.89 | 8.10 | 1422 |
| 31 | SJS | -0.50 | -0.18 | -0.32 | 2.41 | 2.99 | 7.32 | 9.42 | 1451 |
| 32 | VAN | -0.74 | -0.31 | -0.43 | 2.15 | 3.12 | 7.38 | 8.56 | 1368 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 70% | +0.53 | +0.22 |
| WSH | Logan Thompson | 86% | +0.29 | +0.12 |
| STL | Joel Hofer | 76% | +0.26 | +0.11 |
| MTL | Jacob Fowler | 57% | +0.26 | +0.11 |
| EDM | Devon Levi | 67% | +0.25 | +0.10 |
| OTT | Linus Ullmark | 73% | +0.24 | +0.10 |
| NJD | Connor Hellebuyck | 74% | +0.23 | +0.10 |
| TBL | Andrei Vasilevskiy | 60% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 69% | +0.16 | +0.07 |
| BOS | Jeremy Swayman | 69% | +0.11 | +0.05 |
| CBJ | Jet Greaves | 53% | +0.09 | +0.04 |
| TOR | Anthony Stolarz | 63% | +0.08 | +0.03 |
| MIN | Jesper Wallstedt | 72% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 60% | +0.08 | +0.03 |
| COL | Scott Wedgewood | 37% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 66% | +0.04 | +0.02 |
| NYR | Dylan Garand | 53% | -0.01 | -0.00 |
| BUF | Ukko-Pekka Luukkonen | 54% | -0.05 | -0.02 |
| CHI | Spencer Knight | 61% | -0.07 | -0.03 |
| PHI | Joseph Woll | 70% | -0.09 | -0.04 |
| DET | Daniil Tarasov | 41% | -0.10 | -0.04 |
| FLA | Jacob Markstrom | 70% | -0.11 | -0.05 |
| UTA | Karel Vejmelka | 69% | -0.12 | -0.05 |
| NSH | Juuse Saros | 73% | -0.15 | -0.06 |
| SEA | Philipp Grubauer | 45% | -0.15 | -0.06 |
| VGK | Carter Hart | 51% | -0.19 | -0.08 |
| CGY | Dustin Wolf | 52% | -0.20 | -0.08 |
| SJS | Yaroslav Askarov | 71% | -0.22 | -0.09 |
| ANA | Ville Husso | 41% | -0.25 | -0.11 |
| LAK | Darcy Kuemper | 58% | -0.26 | -0.11 |
| PIT | Arturs Silovs | 55% | -0.36 | -0.15 |
| VAN | Leevi Meriläinen | 66% | -0.48 | -0.20 |

## Current model fit

- Fitted on 6176 games from 2022-23 to 2026-27.
- Home ice: +2.2% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.3% goals scored, +3.4% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 73% on the betting line wherever there is one (fitted on 449 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
