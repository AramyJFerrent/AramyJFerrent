# NHL score predictions

Updated Sun Dec 06, 2026 03:18 AM ET. Refreshed automatically several times a day during the season; each game's prediction is locked at puck drop and graded once the final score is in.

Each game is simulated 10,000 times minute by minute, with pulled goalies, empty-net goals, overtime and shootouts. The predicted score is the most common final score in which the likelier winner wins; as in the official result, a shootout winner gets one extra goal. Hockey is low-scoring and luck-heavy, so read the win chance and the ranges (80% of simulated outcomes for each team) before the single score.

Goalies marked with a percentage are projected from recent starts (the share is the chance he starts); "probable" or "confirmed" ones come from ESPN and replace the projection when available.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150. A sportsbook's price is a little worse on both sides because of its cut, so a book only offers value on a team when its price beats the fair line. The puck line is the favorite's chance to win by two or more.

The edge columns price each side of the puck line, moneyline and total with the final prediction: the model's goal rates blended with the market's, simulated against the posted lines, overtime and shootout included (the shootout winner gets one goal), and anchored to the market's own chances so only what the blend moves off the market counts. Each cell shows the side with the best expected value (EV) per $1 bet at the posted price. A side is an edge only if its EV is at least 3%: a pick shows its price, EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game; "no edge" means neither side clears the bar. A projected starting goalie is wrong about a third of the time and the market prices the real one, so edges wait until both starters are confirmed. A total with no posted price is assumed to be -110 (marked \*); the puck line and moneyline are never assumed, so without a price the cell shows the model's fair odds instead. Treat the edges as an experiment, not betting advice; see the backtest for how they have done on past seasons. Their record is tracked live below.

## Sunday, December 6

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | SJS @ PIT | SJS 3, PIT 4 | PIT 58% | SJS +135 / PIT -135 | 3.1 – 3.6 | 1–5 / 1–6 | 20% | PIT -1.5 37% | 6.6 / 6.5 (over 52%) | Yaroslav Askarov (expected) / Sergei Murashov (expected) | SJS +114 / PIT -135 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 5:00 PM | NSH @ STL | NSH 2, STL 3 | STL 59% | NSH +145 / STL -145 | 2.8 – 3.3 | 1–5 / 1–6 | 22% | STL -1.5 37% | 6.1 / 5.5 (over 55%) | Justus Annunen (expected) / Joel Hofer (expected) | NSH +130 / STL -155 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | OTT @ MTL | OTT 2, MTL 3 | MTL 51% | OTT +105 / MTL -105 | 3.0 – 3.1 | 1–5 / 1–5 | 23% | MTL -1.5 30% | 6.1 / 6.5 (over 44%) | Samuel Ersson (expected) / Jakub Dobes (expected) | OTT +105 / MTL -125 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 7:00 PM | EDM @ CHI | EDM 3, CHI 2 | EDM 64% | EDM -180 / CHI +180 | 3.5 – 2.6 | 1–6 / 1–5 | 21% | EDM -1.5 42% | 6.2 / 6.5 (over 45%) | Devon Levi (expected) / Spencer Knight (expected) | EDM -218 / CHI +180 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | WPG @ ANA | WPG 3, ANA 4 | ANA 55% | WPG +120 / ANA -120 | 3.2 – 3.5 | 1–6 / 1–6 | 20% | ANA -1.5 34% | 6.6 / 6.5 (over 51%) | Stuart Skinner (confirmed) / Lukas Dostal (expected) | WPG +120 / ANA -142 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |
| 8:00 PM | BUF @ SEA | BUF 4, SEA 3 | BUF 59% | BUF -140 / SEA +140 | 3.5 – 3.0 | 1–6 / 1–5 | 21% | BUF -1.5 38% | 6.5 / 6.5 (over 51%) | Ukko-Pekka Luukkonen (expected) / Joey Daccord (expected) | BUF -162 / SEA +136 | waiting for confirmed goalies | waiting for confirmed goalies | waiting for confirmed goalies |

## Monday, December 7

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | COL @ NYI | COL 4, NYI 3 | COL 59% | COL -145 / NYI +145 | 3.5 – 3.0 | 1–6 / 1–5 | 21% | COL -1.5 38% | 6.5 | Scott Wedgewood (expected) / Ilya Sorokin (expected) | – | no line yet (model fair NYI +1.5 -160 / COL -1.5 +160) | no line yet | no line yet |
| 7:00 PM | CBJ @ TBL | CBJ 2, TBL 3 | TBL 63% | CBJ +175 / TBL -175 | 2.6 – 3.5 | 1–5 / 1–6 | 21% | TBL -1.5 42% | 6.1 | Cam Talbot (expected) / Andrei Vasilevskiy (expected) | – | no line yet (model fair TBL -1.5 +140 / CBJ +1.5 -140) | no line yet | no line yet |
| 7:00 PM | NJD @ NYR | NJD 3, NYR 2 | NJD 53% | NJD -115 / NYR +115 | 3.2 – 3.0 | 1–6 / 1–5 | 22% | NJD -1.5 32% | 6.1 | Connor Hellebuyck (expected) / Dylan Garand (expected) | – | no line yet (model fair NYR +1.5 -210 / NJD -1.5 +210) | no line yet | no line yet |
| 9:00 PM | WSH @ VAN | WSH 4, VAN 3 | WSH 74% | WSH -280 / VAN +280 | 4.2 – 2.6 | 2–7 / 1–5 | 17% | WSH -1.5 54% | 6.8 | Logan Thompson (expected) / Leevi Meriläinen (expected) | – | no line yet (model fair VAN +1.5 +115 / WSH -1.5 -115) | no line yet | no line yet |

\* price not posted; assumed -110.

## Tuesday, December 8

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Expected goals | 80% range | Overtime | Puck line | Total: model / line | Goalies | Posted moneyline | Puck line edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | VGK @ MTL | VGK 3, MTL 2 | VGK 50% | VGK -100 / MTL +100 | 3.1 – 3.1 | 1–5 / 1–5 | 22% | VGK -1.5 29% | 6.1 | Adin Hill (expected) / Jacob Fowler (expected) | – | no line yet (model fair MTL +1.5 -245 / VGK -1.5 +245) | no line yet | no line yet |
| 7:00 PM | ANA @ OTT | ANA 3, OTT 4 | OTT 68% | ANA +215 / OTT -215 | 2.7 – 3.9 | 1–5 / 1–6 | 20% | OTT -1.5 47% | 6.5 | Lukas Dostal (expected) / Linus Ullmark (expected) | – | no line yet (model fair OTT -1.5 +115 / ANA +1.5 -115) | no line yet | no line yet |
| 7:00 PM | BOS @ FLA | BOS 3, FLA 4 | FLA 53% | BOS +115 / FLA -115 | 3.0 – 3.2 | 1–5 / 1–6 | 22% | FLA -1.5 32% | 6.2 | Jeremy Swayman (expected) / Jacob Markstrom (expected) | – | no line yet (model fair FLA -1.5 +210 / BOS +1.5 -210) | no line yet | no line yet |
| 7:00 PM | NYR @ CAR | NYR 3, CAR 4 | CAR 72% | NYR +265 / CAR -265 | 2.6 – 4.1 | 1–5 / 2–7 | 18% | CAR -1.5 52% | 6.7 | Joonas Korpisalo (expected) / Pyotr Kochetkov (expected) | – | no line yet (model fair CAR -1.5 -110 / NYR +1.5 +110) | no line yet | no line yet |
| 7:00 PM | PHI @ WPG | PHI 2, WPG 3 | WPG 55% | PHI +125 / WPG -125 | 2.8 – 3.2 | 1–5 / 1–6 | 22% | WPG -1.5 34% | 6.0 | Joseph Woll (expected) / Stuart Skinner (expected) | – | no line yet (model fair WPG -1.5 +195 / PHI +1.5 -195) | no line yet | no line yet |
| 7:30 PM | CHI @ PIT | CHI 3, PIT 4 | PIT 66% | CHI +200 / PIT -200 | 2.8 – 3.9 | 1–5 / 1–6 | 20% | PIT -1.5 46% | 6.6 | Spencer Knight (expected) / Arturs Silovs (expected) | – | no line yet (model fair PIT -1.5 +120 / CHI +1.5 -120) | no line yet | no line yet |
| 8:00 PM | COL @ STL | COL 4, STL 3 | COL 53% | COL -110 / STL +110 | 3.3 – 3.1 | 1–6 / 1–5 | 21% | COL -1.5 32% | 6.3 | Mackenzie Blackwood (58%?) / Joel Hofer (expected) | – | no line yet (model fair STL +1.5 -210 / COL -1.5 +210) | no line yet | no line yet |
| 8:00 PM | NSH @ CGY | NSH 4, CGY 3 | NSH 56% | NSH -125 / CGY +125 | 3.5 – 3.1 | 1–6 / 1–5 | 22% | NSH -1.5 35% | 6.6 | Juuse Saros (expected) / Dustin Wolf (expected) | – | no line yet (model fair CGY +1.5 -190 / NSH -1.5 +190) | no line yet | no line yet |
| 8:00 PM | EDM @ MIN | EDM 2, MIN 3 | MIN 60% | EDM +145 / MIN -145 | 2.7 – 3.3 | 1–5 / 1–6 | 22% | MIN -1.5 37% | 6.0 | Devon Levi (expected) / Jesper Wallstedt (expected) | – | no line yet (model fair MIN -1.5 +170 / EDM +1.5 -170) | no line yet | no line yet |
| 10:00 PM | SEA @ SJS | SEA 4, SJS 3 | SEA 54% | SEA -115 / SJS +115 | 3.4 – 3.2 | 1–6 / 1–6 | 21% | SEA -1.5 34% | 6.6 | Joey Daccord (expected) / Yaroslav Askarov (expected) | – | no line yet (model fair SJS +1.5 -195 / SEA -1.5 +195) | no line yet | no line yet |

\* price not posted; assumed -110.

## How the 2026-27 predictions have done

| Predictor | Games | Log loss | Brier | Winners | Goals MAE | Total MAE | 80% range hit |
|---|---|---|---|---|---|---|---|
| Final prediction | 475 | 0.6573 | 0.2325 | 63.2% | 1.38 | 1.87 | 89.4% |
| Model only (before blending) | 475 | 0.6598 | 0.2338 | 61.1% | – | – | – |
| Elo | 475 | 0.6710 | 0.2391 | 58.7% | – | – | – |
| Final prediction, games with a line | 341 | 0.6611 | 0.2343 | 62.5% | 1.38 | 1.92 | 89.3% |
| Model only, games with a line | 341 | 0.6646 | 0.2361 | 59.5% | – | – | – |
| Betting market (de-vigged moneyline) | 341 | 0.6595 | 0.2335 | 62.5% | – | 1.91 | – |

Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). Hockey is close to a coin flip, so differences in the third decimal matter, and only over hundreds of games. Goals MAE is the average miss on each team's goals.

Overtime: predicted in 21.5% of regular-season games, happened in 20.6%.

134 of these games were played before the predictor went live. They are backfilled walk-forward (each day predicted from earlier days only) with the actual starting goalies and no betting line. Every game since is graded on the prediction logged before puck drop.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Puck line | 6 | 1-5-0 | 5.9 | -4.30 | -72.3% | +7.5% |
| Moneyline | 15 | 9-6-0 | 17.1 | +6.36 | +37.2% | +5.6% |
| Total | 2 | 1-1-0 | 1.7 | +0.04 | +2.4% | +3.4% |

Moneyline moved toward the model's edge on the first line seen before puck drop: 49 of 71 games (69%).

Each edge at the stake and price logged with the last prediction before puck drop (edges logged before edges were priced from the final prediction are left out); pushes return the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The moneyline moving toward the model's edge (closing line value) is the quickest sign that it knows something the market doesn't yet.

### Results, Saturday, December 5

| Game | Predicted | Final | Win chance for winner | Inside 80% ranges | Goalies |
|---|---|---|---|---|---|
| DET @ BOS | 2–3 | 3–6 | 58% | yes | John Gibson / Jeremy Swayman |
| FLA @ MTL | 2–3 | 2–4 | 51% | yes | Jacob Markstrom / Jacob Fowler |
| CBJ @ NSH | 3–4 | 2–1 | 45% | yes | Cam Talbot / Juuse Saros |
| NJD @ PIT | 4–3 | 7–4 | 55% | no | Connor Hellebuyck / Arturs Silovs |
| WSH @ CGY | 4–3 | 10–3 | 58% | no | Logan Thompson / Devin Cooley |
| TBL @ OTT | 2–3 | 0–4 | 56% | no | Andrei Vasilevskiy / Linus Ullmark |
| COL @ NYR | 3–2 | 4–3 (OT) | 56% | yes | Scott Wedgewood / Joonas Korpisalo |
| TOR @ CAR | 3–4 | 3–4 (OT) | 71% | yes | Anthony Stolarz / Brandon Bussi |
| WPG @ VGK | 2–3 | 2–3 | 58% | yes | Stuart Skinner / Carter Hart |
| PHI @ MIN | 2–3 | 1–2 | 65% | yes | Joseph Woll / Filip Gustavsson |
| UTA @ LAK | 2–3 | 1–4 | 51% | yes | Karel Vejmelka / Anton Forsberg |
| DAL @ VAN | 4–3 | 5–2 | 76% | yes | Jake Oettinger / Kevin Lankinen |

## Power ratings

Goals per game better than an average team, from the goal-rate model: offense and defense combine 5-on-5 expected goals (score and venue adjusted), special teams and actual goals, each weighted against a preseason prior. Defense is positive when it holds opponents below average. Goaltending is rated separately below.

| # | Team | Net | Offense | Defense | 5v5 xGF/60 | 5v5 xGA/60 | PP xGF/60 | PK xGA/60 | Elo |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CAR | +0.78 | +0.54 | +0.23 | 3.52 | 2.44 | 8.56 | 6.93 | 1607 |
| 2 | TBL | +0.44 | +0.18 | +0.26 | 2.93 | 2.34 | 7.99 | 7.54 | 1537 |
| 3 | COL | +0.38 | +0.30 | +0.07 | 2.99 | 2.63 | 7.72 | 8.06 | 1580 |
| 4 | MIN | +0.34 | +0.08 | +0.26 | 2.75 | 2.37 | 8.42 | 7.81 | 1569 |
| 5 | VGK | +0.33 | +0.09 | +0.24 | 2.70 | 2.37 | 9.28 | 7.55 | 1533 |
| 6 | UTA | +0.33 | +0.21 | +0.12 | 3.10 | 2.45 | 8.14 | 8.61 | 1492 |
| 7 | OTT | +0.30 | +0.05 | +0.25 | 2.79 | 2.34 | 7.63 | 7.94 | 1534 |
| 8 | WSH | +0.22 | +0.22 | -0.00 | 2.99 | 2.65 | 7.92 | 7.78 | 1511 |
| 9 | NJD | +0.22 | +0.07 | +0.15 | 2.76 | 2.45 | 9.09 | 7.54 | 1548 |
| 10 | PIT | +0.20 | +0.15 | +0.05 | 2.96 | 2.56 | 7.85 | 7.85 | 1470 |
| 11 | DAL | +0.18 | -0.05 | +0.23 | 2.56 | 2.41 | 9.46 | 7.14 | 1534 |
| 12 | FLA | +0.07 | -0.03 | +0.10 | 2.52 | 2.57 | 9.23 | 7.59 | 1516 |
| 13 | EDM | +0.05 | +0.02 | +0.03 | 2.45 | 2.63 | 9.52 | 8.10 | 1536 |
| 14 | STL | +0.04 | +0.05 | -0.00 | 2.72 | 2.69 | 7.21 | 8.14 | 1510 |
| 15 | LAK | +0.04 | -0.16 | +0.19 | 2.39 | 2.43 | 8.53 | 7.94 | 1480 |
| 16 | MTL | +0.04 | +0.03 | +0.01 | 2.84 | 2.67 | 7.49 | 8.41 | 1516 |
| 17 | NYR | +0.03 | +0.01 | +0.02 | 2.70 | 2.67 | 8.67 | 7.75 | 1495 |
| 18 | BOS | +0.01 | +0.03 | -0.02 | 2.68 | 2.73 | 7.49 | 7.99 | 1520 |
| 19 | BUF | -0.02 | +0.10 | -0.12 | 2.71 | 2.80 | 8.08 | 8.41 | 1516 |
| 20 | NSH | -0.07 | -0.01 | -0.05 | 2.70 | 2.75 | 7.83 | 7.45 | 1507 |
| 21 | TOR | -0.10 | -0.07 | -0.03 | 2.46 | 2.69 | 8.54 | 8.48 | 1457 |
| 22 | WPG | -0.12 | -0.11 | -0.01 | 2.46 | 2.70 | 8.29 | 8.88 | 1489 |
| 23 | DET | -0.15 | -0.11 | -0.04 | 2.65 | 2.70 | 8.70 | 8.42 | 1463 |
| 24 | CBJ | -0.16 | -0.07 | -0.09 | 2.63 | 2.77 | 7.47 | 8.40 | 1485 |
| 25 | PHI | -0.18 | -0.20 | +0.02 | 2.43 | 2.63 | 7.93 | 7.46 | 1466 |
| 26 | NYI | -0.24 | -0.07 | -0.17 | 2.63 | 2.92 | 7.12 | 8.72 | 1488 |
| 27 | ANA | -0.31 | +0.02 | -0.33 | 2.64 | 2.99 | 7.69 | 8.06 | 1478 |
| 28 | CGY | -0.32 | -0.11 | -0.21 | 2.64 | 2.92 | 6.84 | 7.80 | 1446 |
| 29 | SEA | -0.37 | -0.18 | -0.19 | 2.29 | 2.88 | 7.06 | 8.30 | 1466 |
| 30 | CHI | -0.60 | -0.31 | -0.30 | 2.19 | 2.97 | 7.04 | 8.23 | 1434 |
| 31 | SJS | -0.60 | -0.20 | -0.41 | 2.42 | 3.06 | 7.30 | 9.54 | 1439 |
| 32 | VAN | -0.78 | -0.29 | -0.49 | 2.16 | 3.16 | 7.38 | 8.69 | 1380 |

## Goalies

Each team's likeliest next starter. GSAx is goals saved above expected (from this predictor's own shot model), shrunk hard toward a slightly below-average prior, since goaltending repeats poorly from season to season.

| Team | Likely next starter | Share of recent starts | GSAx per 100 shots | Goals per game vs average |
|---|---|---|---|---|
| NYI | Ilya Sorokin | 68% | +0.47 | +0.20 |
| WSH | Logan Thompson | 76% | +0.28 | +0.12 |
| BOS | Jeremy Swayman | 76% | +0.27 | +0.11 |
| STL | Joel Hofer | 74% | +0.25 | +0.11 |
| COL | Mackenzie Blackwood | 58% | +0.25 | +0.10 |
| MIN | Jesper Wallstedt | 75% | +0.19 | +0.08 |
| TBL | Andrei Vasilevskiy | 75% | +0.19 | +0.08 |
| DAL | Jake Oettinger | 74% | +0.17 | +0.07 |
| NJD | Connor Hellebuyck | 62% | +0.16 | +0.07 |
| MTL | Jakub Dobes | 55% | +0.14 | +0.06 |
| TOR | Anthony Stolarz | 57% | +0.07 | +0.03 |
| CHI | Spencer Knight | 73% | +0.07 | +0.03 |
| EDM | Devon Levi | 61% | +0.05 | +0.02 |
| CAR | Pyotr Kochetkov | 56% | +0.02 | +0.01 |
| WPG | Stuart Skinner | 80% | +0.01 | +0.01 |
| NYR | Dylan Garand | 53% | -0.03 | -0.01 |
| BUF | Ukko-Pekka Luukkonen | 52% | -0.03 | -0.01 |
| NSH | Juuse Saros | 53% | -0.09 | -0.04 |
| CBJ | Cam Talbot | 62% | -0.11 | -0.04 |
| VGK | Carter Hart | 56% | -0.13 | -0.06 |
| PHI | Joseph Woll | 57% | -0.15 | -0.06 |
| SJS | Yaroslav Askarov | 60% | -0.19 | -0.08 |
| FLA | Jacob Markstrom | 60% | -0.20 | -0.08 |
| UTA | Karel Vejmelka | 60% | -0.22 | -0.09 |
| LAK | Darcy Kuemper | 61% | -0.22 | -0.09 |
| DET | John Gibson | 54% | -0.22 | -0.09 |
| SEA | Joey Daccord | 56% | -0.23 | -0.10 |
| CGY | Dustin Wolf | 51% | -0.27 | -0.11 |
| PIT | Sergei Murashov | 62% | -0.30 | -0.12 |
| ANA | Lukas Dostal | 45% | -0.37 | -0.15 |
| VAN | Leevi Meriläinen | 66% | -0.49 | -0.21 |
| OTT | Samuel Ersson | 44% | -0.55 | -0.23 |

## Current model fit

- Fitted on 6067 games from 2022-23 to 2026-27.
- Home ice: +2.7% goals for the home team relative to the visitor.
- Second night of a back-to-back: -6.0% goals scored, +3.0% goals allowed.
- Starting goalie: each goal per game he saves above average lowers the opponent's rate by 21%.
- Blend: 69% on the betting line wherever there is one (fitted on 341 logged games, shrunk toward the backtest value).
- Simulator: 22.2% of recent regular-season games reached overtime; trailing teams usually have the goalie pulled with 2 minutes left when down one and 3 when down two; empty-net goals come at 0.40 a minute with the net empty; three-on-three overtime produces 1.02 goals per five minutes.
