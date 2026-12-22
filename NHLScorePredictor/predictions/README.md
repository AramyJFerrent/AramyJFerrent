# NHL score predictions

Updated Tue Dec 22, 2026 02:59 PM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | STL @ TBL | STL 2, TBL 3 | TBL 66% | STL +190 / TBL -190 | 2.5 – 3.5 | 1–5 / 1–6 | 21% | TBL -1.5 44% | 6.0 / 5.5 (over 53%) | Joel Hofer (confirmed) / Andrei Vasilevskiy (confirmed) | STL +195 / TBL -238 | no edge | no edge | no edge |
| 7:00 PM | BOS @ NYI | BOS 4, NYI 3 | BOS 51% | BOS -105 / NYI +105 | 3.2 – 3.1 | 1–6 / 1–5 | 22% | BOS -1.5 30% | 6.3 / 6.5 (over 46%) | Jeremy Swayman (expected) / Semyon Varlamov (confirmed) | BOS -115 / NYI -105 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | NJD @ NYR | NJD 4, NYR 3 | NJD 61% | NJD -155 / NYR +155 | 3.6 – 2.9 | 1–6 / 1–5 | 21% | NJD -1.5 40% | 6.4 / 6.5 (over 48%) | Connor Hellebuyck (confirmed) / Joonas Korpisalo (confirmed) | NJD -162 / NYR +136 | no edge | no edge | no edge |
| 7:00 PM | BUF @ PIT | BUF 4, PIT 3 | BUF 52% | BUF -110 / PIT +110 | 3.5 – 3.3 | 1–6 / 1–6 | 21% | BUF -1.5 32% | 6.8 / 6.5 (over 54%) | Colten Ellis (confirmed) / Sergei Murashov (confirmed) | BUF -118 / PIT -102 | no edge | no edge | no edge |
| 7:00 PM | MTL @ CBJ | MTL 4, CBJ 3 | MTL 60% | MTL -150 / CBJ +150 | 3.4 – 2.8 | 1–6 / 1–5 | 22% | MTL -1.5 38% | 6.2 / 6.5 (over 45%) | Jacob Fowler (confirmed) / Jet Greaves (expected) | MTL -162 / CBJ +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | TOR @ DET | TOR 2, DET 3 | DET 59% | TOR +140 / DET -140 | 2.7 – 3.3 | 1–5 / 1–6 | 23% | DET -1.5 36% | 6.0 / 5.5 (over 52%) | Anthony Stolarz (confirmed) / Michal Postava (confirmed) | TOR +130 / DET -155 | no edge | no edge | no edge |
| 8:00 PM | WPG @ NSH | WPG 3, NSH 4 | NSH 59% | WPG +145 / NSH -145 | 2.9 – 3.5 | 1–5 / 1–6 | 21% | NSH -1.5 38% | 6.4 / 6.5 (over 48%) | Stuart Skinner (expected) / Juuse Saros (confirmed) | WPG +140 / NSH -166 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | CGY @ DAL | CGY 2, DAL 3 | DAL 67% | CGY +200 / DAL -200 | 2.5 – 3.6 | 1–5 / 1–6 | 21% | DAL -1.5 45% | 6.0 / 5.5 (over 53%) | Dustin Wolf (confirmed) / Jake Oettinger (confirmed) | CGY +190 / DAL -230 | no edge | no edge | no edge |
| 8:00 PM | LAK @ MIN | LAK 2, MIN 3 | MIN 63% | LAK +175 / MIN -175 | 2.6 – 3.5 | 1–5 / 1–6 | 22% | MIN -1.5 41% | 6.1 / 6.5 (over 43%) | Anton Forsberg (confirmed) / Jesper Wallstedt (confirmed) | LAK +170 / MIN -205 | no edge | no edge | no edge |
| 9:30 PM | VGK @ ANA | VGK 4, ANA 3 | VGK 53% | VGK -110 / ANA +110 | 3.5 – 3.2 | 1–6 / 1–6 | 22% | VGK -1.5 33% | 6.7 / 6.5 (over 53%) | Carter Hart (expected) / Ville Husso (confirmed) | VGK -118 / ANA -102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 9:40 PM | SJS @ SEA | SJS 4, SEA 3 | SJS 51% | SJS -105 / SEA +105 | 3.4 – 3.3 | 1–6 / 1–6 | 21% | SJS -1.5 32% | 6.8 / 6.5 (over 54%) | Alex Nedeljkovic (expected) / Philipp Grubauer (expected) | SJS -122 / SEA +102 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Saturday, December 26

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6:00 PM | TBL @ FLA | TBL 3, FLA 2 | TBL 52% | TBL -110 / FLA +110 | 3.1 – 3.0 | 1–5 / 1–5 | 22% | TBL -1.5 31% | 6.1 | Andrei Vasilevskiy (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA +1.5 -220 / TBL -1.5 +220) | no line yet | no line yet |
| 7:00 PM | NYI @ BOS | NYI 2, BOS 3 | BOS 54% | NYI +115 / BOS -115 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | BOS -1.5 32% | 6.1 | Ilya Sorokin (expected) / Jeremy Swayman (expected) | – | no line yet (model fair BOS -1.5 +210 / NYI +1.5 -210) | no line yet | no line yet |
| 7:00 PM | NJD @ BUF | NJD 4, BUF 3 | NJD 54% | NJD -120 / BUF +120 | 3.3 – 3.1 | 1–6 / 1–5 | 21% | NJD -1.5 33% | 6.4 | Connor Hellebuyck (expected) / Ukko-Pekka Luukkonen (expected) | – | no line yet (model fair BUF +1.5 -200 / NJD -1.5 +200) | no line yet | no line yet |
| 7:00 PM | TOR @ MTL | TOR 2, MTL 3 | MTL 59% | TOR +140 / MTL -140 | 2.8 – 3.4 | 1–5 / 1–6 | 22% | MTL -1.5 37% | 6.1 | Anthony Stolarz (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL -1.5 +170 / TOR +1.5 -170) | no line yet | no line yet |
| 7:00 PM | PIT @ CAR | PIT 3, CAR 4 | CAR 73% | PIT +275 / CAR -275 | 2.5 – 4.1 | 1–5 / 2–7 | 18% | CAR -1.5 54% | 6.7 | Arturs Silovs (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -115 / PIT +1.5 +115) | no line yet | no line yet |
| 7:00 PM | DET @ NSH | DET 3, NSH 4 | NSH 55% | DET +125 / NSH -125 | 3.1 – 3.4 | 1–5 / 1–6 | 21% | NSH -1.5 35% | 6.5 | Daniil Tarasov (expected) / Juuse Saros (expected) | – | no line yet (model fair NSH -1.5 +185 / DET +1.5 -185) | no line yet | no line yet |
| 7:00 PM | WPG @ MIN | WPG 2, MIN 3 | MIN 66% | WPG +195 / MIN -195 | 2.6 – 3.6 | 1–5 / 1–6 | 21% | MIN -1.5 44% | 6.2 | Stuart Skinner (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +125 / WPG +1.5 -125) | no line yet | no line yet |
| 8:00 PM | CBJ @ WSH | CBJ 3, WSH 4 | WSH 63% | CBJ +175 / WSH -175 | 2.8 – 3.6 | 1–5 / 1–6 | 21% | WSH -1.5 42% | 6.4 | Jet Greaves (expected) / Logan Thompson (expected) | – | no line yet (model fair WSH -1.5 +135 / CBJ +1.5 -135) | no line yet | no line yet |
| 10:00 PM | VAN @ CGY | VAN 3, CGY 4 | CGY 63% | VAN +175 / CGY -175 | 2.9 – 3.9 | 1–5 / 1–6 | 21% | CGY -1.5 42% | 6.8 | Leevi Meriläinen (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY -1.5 +135 / VAN +1.5 -135) | no line yet | no line yet |
| 10:00 PM | UTA @ LAK | UTA 3, LAK 2 | UTA 53% | UTA -115 / LAK +115 | 3.2 – 3.0 | 1–5 / 1–5 | 23% | UTA -1.5 32% | 6.1 | Karel Vejmelka (expected) / Anton Forsberg (expected) | – | no line yet (model fair LAK +1.5 -215 / UTA -1.5 +215) | no line yet | no line yet |
| 10:00 PM | VGK @ SJS | VGK 4, SJS 3 | VGK 65% | VGK -185 / SJS +185 | 3.6 – 2.7 | 1–6 / 1–5 | 21% | VGK -1.5 43% | 6.3 | Carter Hart (expected) / Alex Nedeljkovic (expected) | – | no line yet (model fair SJS +1.5 -135 / VGK -1.5 +135) | no line yet | no line yet |

\* price not posted; assumed -110.

## Sunday, December 27

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | PHI @ CHI | PHI 3, CHI 2 | PHI 55% | PHI -120 / CHI +120 | 3.2 – 2.9 | 1–6 / 1–5 | 23% | PHI -1.5 33% | 6.0 | Joseph Woll (expected) / Spencer Knight (expected) | – | no line yet (model fair CHI +1.5 -205 / PHI -1.5 +205) | no line yet | no line yet |
| 5:00 PM | NYR @ STL | NYR 3, STL 4 | STL 58% | NYR +140 / STL -140 | 2.9 – 3.4 | 1–5 / 1–6 | 22% | STL -1.5 37% | 6.4 | Joonas Korpisalo (expected) / Joel Hofer (expected) | – | no line yet (model fair STL -1.5 +170 / NYR +1.5 -170) | no line yet | no line yet |
| 6:00 PM | EDM @ CBJ | EDM 3, CBJ 2 | EDM 64% | EDM -180 / CBJ +180 | 3.6 – 2.7 | 1–6 / 1–5 | 20% | EDM -1.5 42% | 6.2 | Devon Levi (expected) / Cam Talbot (expected) | – | no line yet (model fair CBJ +1.5 -135 / EDM -1.5 +135) | no line yet | no line yet |
| 7:00 PM | DAL @ MTL | DAL 3, MTL 2 | DAL 54% | DAL -120 / MTL +120 | 3.1 – 2.8 | 1–5 / 1–5 | 22% | DAL -1.5 32% | 5.9 | Jake Oettinger (expected) / Jakub Dobes (expected) | – | no line yet (model fair MTL +1.5 -210 / DAL -1.5 +210) | no line yet | no line yet |
| 7:00 PM | BOS @ NJD | BOS 3, NJD 4 | NJD 59% | BOS +145 / NJD -145 | 2.8 – 3.4 | 1–5 / 1–6 | 21% | NJD -1.5 38% | 6.2 | Michael DiPietro (expected) / Jake Allen (expected) | – | no line yet (model fair NJD -1.5 +165 / BOS +1.5 -165) | no line yet | no line yet |
| 7:00 PM | OTT @ NYI | OTT 3, NYI 2 | OTT 64% | OTT -175 / NYI +175 | 3.4 – 2.6 | 1–6 / 1–5 | 22% | OTT -1.5 41% | 6.0 | Linus Ullmark (expected) / Semyon Varlamov (expected) | – | no line yet (model fair NYI +1.5 -145 / OTT -1.5 +145) | no line yet | no line yet |
| 8:00 PM | COL @ ANA | COL 4, ANA 3 | COL 66% | COL -190 / ANA +190 | 3.9 – 2.9 | 1–6 / 1–5 | 19% | COL -1.5 45% | 6.8 | Scott Wedgewood (expected) / Ville Husso (expected) | – | no line yet (model fair ANA +1.5 -120 / COL -1.5 +120) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 589 | 0.6582 | 0.2330 | 62.1% | 1.38 | 1.86 | 89.5% |
| Model only (before blending) | 589 | 0.6615 | 0.2347 | 60.8% | – | – | – |
| Elo | 589 | 0.6718 | 0.2396 | 58.2% | – | – | – |
| Final prediction, games with a line | 454 | 0.6619 | 0.2347 | 61.2% | 1.38 | 1.89 | 89.4% |
| Model only, games with a line | 454 | 0.6662 | 0.2369 | 59.5% | – | – | – |
| Betting market (de-vigged moneyline) | 454 | 0.6597 | 0.2336 | 61.7% | – | 1.90 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.4% of regular-season games, happened in 22.8%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 7 | 1-6-0 | 6.5 | -4.81 | -74.5% | +7.2% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 59 of 99 games (60%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, December 21

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| WSH @ TOR | 4–3 | 3–0 | 57% | no | Logan Thompson / Anthony Stolarz |
| STL @ FLA | 3–4 | 7–5 | 35% | no | Jordan Binnington / Jacob Markstrom |
| CBJ @ PHI | 3–2 | 4–3 (OT) | 51% | yes | Cam Talbot / Joseph Woll |
| UTA @ VAN | 4–3 | 1–5 | 28% | no | Karel Vejmelka / Leevi Meriläinen |
| CAR @ VGK | 4–3 | 1–4 | 38% | yes | Brandon Bussi / Adin Hill |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.78 | +0.51 | +0.27 | 3.50 | 2.38 | 8.37 | 6.87 | 1613 |
| 2 | MIN | +0.39 | +0.09 | +0.29 | 2.83 | 2.31 | 8.36 | 7.80 | 1558 |
| 3 | COL | +0.36 | +0.23 | +0.13 | 2.96 | 2.54 | 7.78 | 7.86 | 1569 |
| 4 | VGK | +0.32 | +0.04 | +0.28 | 2.63 | 2.32 | 8.99 | 7.61 | 1529 |
| 5 | TBL | +0.30 | +0.12 | +0.18 | 2.84 | 2.46 | 8.00 | 7.42 | 1524 |
| 6 | UTA | +0.28 | +0.14 | +0.15 | 2.98 | 2.46 | 7.84 | 8.32 | 1496 |
| 7 | WSH | +0.28 | +0.20 | +0.08 | 3.00 | 2.57 | 7.63 | 7.66 | 1521 |
| 8 | DAL | +0.20 | -0.02 | +0.22 | 2.60 | 2.42 | 9.52 | 7.03 | 1532 |
| 9 | NJD | +0.19 | +0.09 | +0.10 | 2.74 | 2.55 | 9.07 | 7.26 | 1563 |
| 10 | OTT | +0.17 | -0.00 | +0.17 | 2.68 | 2.47 | 7.55 | 7.72 | 1535 |
| 11 | PIT | +0.13 | +0.09 | +0.04 | 2.85 | 2.60 | 7.75 | 7.99 | 1482 |
| 12 | FLA | +0.11 | +0.04 | +0.08 | 2.62 | 2.60 | 9.39 | 7.65 | 1520 |
| 13 | EDM | +0.11 | +0.01 | +0.09 | 2.48 | 2.56 | 9.55 | 8.28 | 1558 |
| 14 | BUF | +0.06 | +0.12 | -0.07 | 2.83 | 2.75 | 7.83 | 8.31 | 1522 |
| 15 | LAK | +0.03 | -0.11 | +0.14 | 2.51 | 2.51 | 8.54 | 7.81 | 1466 |
| 16 | STL | +0.03 | +0.07 | -0.04 | 2.73 | 2.73 | 7.20 | 8.16 | 1515 |
| 17 | MTL | +0.01 | +0.02 | -0.02 | 2.80 | 2.71 | 7.76 | 8.20 | 1518 |
| 18 | BOS | -0.07 | +0.00 | -0.07 | 2.65 | 2.77 | 7.35 | 8.09 | 1501 |
| 19 | TOR | -0.08 | -0.07 | -0.01 | 2.56 | 2.67 | 8.23 | 8.21 | 1440 |
| 20 | NSH | -0.08 | +0.01 | -0.09 | 2.73 | 2.79 | 7.94 | 7.22 | 1510 |
| 21 | NYR | -0.08 | -0.04 | -0.04 | 2.61 | 2.73 | 8.43 | 8.19 | 1478 |
| 22 | PHI | -0.09 | -0.12 | +0.03 | 2.54 | 2.63 | 7.73 | 7.25 | 1485 |
| 23 | DET | -0.14 | -0.12 | -0.03 | 2.60 | 2.69 | 8.74 | 8.18 | 1467 |
| 24 | NYI | -0.17 | -0.07 | -0.10 | 2.67 | 2.83 | 7.25 | 8.89 | 1487 |
| 25 | CBJ | -0.19 | -0.04 | -0.15 | 2.67 | 2.85 | 7.27 | 8.10 | 1489 |
| 26 | WPG | -0.24 | -0.10 | -0.14 | 2.48 | 2.87 | 7.94 | 8.95 | 1493 |
| 27 | ANA | -0.25 | +0.02 | -0.28 | 2.70 | 2.96 | 7.59 | 7.83 | 1478 |
| 28 | CGY | -0.35 | -0.08 | -0.27 | 2.70 | 2.99 | 6.64 | 7.81 | 1439 |
| 29 | SEA | -0.38 | -0.14 | -0.24 | 2.30 | 2.95 | 6.94 | 8.13 | 1464 |
| 30 | CHI | -0.46 | -0.28 | -0.18 | 2.26 | 2.85 | 6.90 | 8.11 | 1422 |
| 31 | SJS | -0.49 | -0.18 | -0.32 | 2.41 | 2.99 | 7.33 | 9.43 | 1451 |
| 32 | VAN | -0.70 | -0.30 | -0.40 | 2.16 | 3.10 | 7.40 | 8.48 | 1376 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 70% | +0.53 | +0.22 |
| WSH | Logan Thompson | 87% | +0.34 | +0.14 |
| STL | Joel Hofer | 86% | +0.26 | +0.11 |
| MTL | Jacob Fowler | 57% | +0.26 | +0.11 |
| EDM | Devon Levi | 67% | +0.25 | +0.10 |
| OTT | Linus Ullmark | 73% | +0.24 | +0.10 |
| NJD | Connor Hellebuyck | 74% | +0.23 | +0.10 |
| TBL | Andrei Vasilevskiy | 60% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 69% | +0.16 | +0.07 |
| BOS | Jeremy Swayman | 69% | +0.11 | +0.05 |
| CBJ | Jet Greaves | 72% | +0.09 | +0.04 |
| TOR | Anthony Stolarz | 78% | +0.08 | +0.03 |
| MIN | Jesper Wallstedt | 72% | +0.08 | +0.03 |
| CAR | Pyotr Kochetkov | 55% | +0.08 | +0.03 |
| COL | Scott Wedgewood | 37% | +0.07 | +0.03 |
| WPG | Stuart Skinner | 66% | +0.04 | +0.02 |
| NYR | Dylan Garand | 53% | -0.01 | -0.00 |
| BUF | Ukko-Pekka Luukkonen | 54% | -0.05 | -0.02 |
| CHI | Spencer Knight | 61% | -0.07 | -0.03 |
| DET | Daniil Tarasov | 41% | -0.10 | -0.04 |
| PHI | Joseph Woll | 69% | -0.12 | -0.05 |
| FLA | Jacob Markstrom | 72% | -0.14 | -0.06 |
| NSH | Juuse Saros | 73% | -0.15 | -0.06 |
| SEA | Philipp Grubauer | 45% | -0.15 | -0.06 |
| UTA | Karel Vejmelka | 71% | -0.16 | -0.07 |
| VGK | Carter Hart | 70% | -0.19 | -0.08 |
| CGY | Dustin Wolf | 52% | -0.20 | -0.08 |
| SJS | Yaroslav Askarov | 71% | -0.22 | -0.09 |
| ANA | Ville Husso | 41% | -0.25 | -0.11 |
| LAK | Darcy Kuemper | 58% | -0.26 | -0.11 |
| PIT | Arturs Silovs | 55% | -0.36 | -0.15 |
| VAN | Leevi Meriläinen | 69% | -0.43 | -0.18 |

## Current model fit

- Fitted on 6181 games from 2022-23 to 2026-27.
- Home ice: +2.3% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.2% goals scored, +3.4% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 22%.
- Blend: 73% on the betting line wherever there is one (fitted on 454 logged games, shrunk toward the backtest value).
- Simulator: 22.4% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.03 goals per five minutes.
