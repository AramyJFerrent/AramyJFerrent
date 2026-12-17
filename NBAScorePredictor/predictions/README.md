# NBA score predictions

Updated Wed Dec 16, 2026 08:53 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Wednesday, December 16

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9:30 PM | LAL @ MIN | LAL 112, MIN 111 | LAL 52% | LAL -110 / MIN +110<br>posted LAL -111 / MIN -107 | LAL -0.6 / LAL -1.5 (fav covers 50%) | 223.5 / 223.5 (over 49%) | 98–126 / 97–126 | 5% | MIN: Anthony Edwards (out); Terrence Shannon Jr. (out); Bones Hyland (day-to-day); Donte DiVincenzo (out); Joan Beringer (out) (+1.3) | no edge | no edge | no edge |

## Thursday, December 17

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | POR @ IND | POR 115, IND 117 | IND 56% | POR +130 / IND -130 | IND -1.9 | 232.1 | 101–130 / 103–131 | 6% | POR: Jrue Holiday (out); Damian Lillard (out) (-2.1)<br>IND: Tyrese Haliburton (day-to-day); Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+1.3) | no line yet | no line yet | no line yet |
| 7:00 PM | DAL @ PHI | DAL 110, PHI 115 | PHI 64% | DAL +180 / PHI -180<br>posted DAL +185 / PHI -223 | PHI -4.9 / PHI -5.5 (fav covers 49%) | 224.7 / 224.5 (over 50%) | 95–124 / 101–129 | 5% | DAL: P.J. Washington (out); Dereck Lively II (out); Sergio de Larrea (out) (+0.4)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-1.1) | no edge | no edge | no edge |
| 9:00 PM | ATL @ DEN | ATL 113, DEN 120 | DEN 70% | ATL +230 / DEN -230<br>posted ATL +200 / DEN -242 | DEN -6.9 / DEN -7.5 (fav covers 49%) | 232.5 / 232.5 (over 48%) | 98–128 / 105–134 | 5% | ATL: CJ McCollum (out); Jalen Johnson (out) (+1.2)<br>DEN: Spencer Jones (out) (+0.8) | no edge | no edge | no edge |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 383 | 10.81 | 14.18 | 9.15 | 0.606 | 0.210 | 66.6% | 81.6% |
| Model only (before blending) | 383 | 10.98 | 14.25 | 9.25 | 0.614 | 0.213 | 67.1% | – |
| Elo | 383 | 11.40 | – | – | 0.651 | 0.229 | 61.9% | – |
| Final prediction, games with a line | 383 | 10.81 | 14.18 | 9.15 | 0.606 | 0.210 | 66.6% | 81.6% |
| Model only, games with a line | 383 | 10.98 | 14.25 | 9.25 | 0.614 | 0.213 | 67.1% | – |
| Betting line | 383 | 10.80 | 14.18 | 9.15 | 0.604 | 0.209 | 66.6% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.2%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 15

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| SAS @ CLE | 115–109 | 117–113 | 67% | SAS -6 / SAS -5.5 | yes |
| DEN @ POR | 118–117 | 120–111 | 53% | DEN -1 / DEN -1.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +7.5 | +7.2 | +2.0 | +5.4 | 96.3 | -2.6 | 1688 |
| 2 | SAS | +6.4 | +6.3 | +2.1 | +4.3 | 99.6 | +1.0 | 1713 |
| 3 | HOU | +6.0 | +6.0 | +3.9 | +2.1 | 100.1 | +0.0 | 1631 |
| 4 | LAL | +4.5 | +4.5 | +2.9 | +1.6 | 100.5 | +0.1 | 1611 |
| 5 | MIN | +4.0 | +4.1 | +1.3 | +2.7 | 102.4 | +1.3 | 1634 |
| 6 | NYK | +3.5 | +3.3 | +0.2 | +3.3 | 96.7 | +0.3 | 1620 |
| 7 | OKC | +3.2 | +3.2 | +0.0 | +3.1 | 99.8 | -0.9 | 1583 |
| 8 | DET | +3.1 | +3.0 | +0.9 | +2.2 | 96.4 | -2.8 | 1606 |
| 9 | MIA | +2.1 | +2.2 | +2.2 | -0.1 | 102.7 | +0.0 | 1582 |
| 10 | GSW | +1.6 | +1.6 | +0.8 | +0.8 | 100.8 | -4.3 | 1494 |
| 11 | ORL | +1.5 | +1.4 | -0.4 | +1.9 | 95.9 | -0.3 | 1565 |
| 12 | POR | +1.4 | +1.4 | +0.0 | +1.4 | 102.5 | -2.1 | 1530 |
| 13 | TOR | +1.2 | +1.2 | +1.1 | +0.1 | 99.0 | -1.3 | 1495 |
| 14 | DEN | +0.5 | +0.5 | +2.1 | -1.6 | 102.1 | +0.8 | 1542 |
| 15 | MEM | +0.4 | +0.4 | +0.8 | -0.4 | 98.3 | +1.3 | 1526 |
| 16 | DAL | +0.0 | +0.0 | -0.2 | +0.2 | 101.1 | +0.4 | 1501 |
| 17 | IND | -0.1 | -0.1 | +0.8 | -0.9 | 102.5 | +1.3 | 1453 |
| 18 | PHI | -0.2 | -0.2 | +0.1 | -0.4 | 98.4 | -1.1 | 1518 |
| 19 | PHX | -0.8 | -0.7 | +0.5 | -1.3 | 97.5 | -0.4 | 1486 |
| 20 | CLE | -1.1 | -1.1 | +0.7 | -1.8 | 101.5 | +0.1 | 1468 |
| 21 | UTA | -1.9 | -1.9 | -1.4 | -0.5 | 104.4 | +0.4 | 1367 |
| 22 | ATL | -2.1 | -2.1 | -2.1 | +0.0 | 103.7 | +1.2 | 1562 |
| 23 | CHA | -3.3 | -3.1 | -2.4 | -0.9 | 94.2 | +0.0 | 1445 |
| 24 | LAC | -3.3 | -3.3 | -2.0 | -1.3 | 99.2 | +0.9 | 1418 |
| 25 | NOP | -3.9 | -4.1 | -0.9 | -3.0 | 104.0 | +0.6 | 1367 |
| 26 | CHI | -4.9 | -5.0 | -2.3 | -2.6 | 102.4 | +1.2 | 1414 |
| 27 | WAS | -5.3 | -5.2 | -2.2 | -3.0 | 99.4 | +0.0 | 1332 |
| 28 | BKN | -5.7 | -5.6 | -2.2 | -3.5 | 97.0 | +1.0 | 1382 |
| 29 | MIL | -6.1 | -6.2 | -2.0 | -4.1 | 102.4 | +0.5 | 1331 |
| 30 | SAC | -8.2 | -8.3 | -4.5 | -3.7 | 101.7 | -0.1 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.6 | +2.5 | +6.1 | 35 |
| 2 | Giannis Antetokounmpo | MIA | +4.9 | +4.2 | +0.8 | 32 |
| 3 | Alex Caruso | OKC | +4.9 | +0.4 | +4.5 | 28 |
| 4 | Shai Gilgeous-Alexander | OKC | +4.6 | +4.9 | -0.3 | 36 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 6 | Luka Doncic | LAL | +4.5 | +4.9 | -0.4 | 37 |
| 7 | Nikola Jokic | DEN | +4.2 | +4.0 | +0.2 | 33 |
| 8 | Kyrie Irving | DAL | +3.7 | +3.4 | +0.3 | 33 |
| 9 | Stephen Curry | GSW | +3.7 | +5.5 | -1.8 | 29 |
| 10 | Dyson Daniels | ATL | +3.1 | +0.1 | +3.0 | 32 |
| 11 | Derrick White | BOS | +2.8 | +0.5 | +2.3 | 33 |
| 12 | Bam Adebayo | MIA | +2.6 | +1.9 | +0.7 | 32 |
| 13 | Ausar Thompson | DET | +2.5 | +0.5 | +2.0 | 31 |
| 14 | Franz Wagner | ORL | +2.4 | +1.1 | +1.3 | 30 |
| 15 | Pascal Siakam | IND | +2.3 | +1.7 | +0.6 | 29 |
| 16 | Paul George | BOS | +2.2 | +0.8 | +1.4 | 31 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 19 | Day'Ron Sharpe | BKN | +2.2 | +0.7 | +1.4 | 28 |
| 20 | Damian Lillard | POR | +2.1 | +2.2 | -0.1 | 20 |
| 21 | Neemias Queta | BOS | +2.0 | +0.4 | +1.6 | 25 |
| 22 | Karl-Anthony Towns | NYK | +2.0 | +2.7 | -0.7 | 31 |
| 23 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.5 | 30 |
| 24 | Herbert Jones | NOP | +1.9 | -1.4 | +3.4 | 23 |
| 25 | Joel Embiid | PHI | +1.9 | +1.2 | +0.7 | 31 |
| 26 | Zach Edey | MEM | +1.8 | +0.4 | +1.4 | 23 |
| 27 | De'Aaron Fox | SAS | +1.7 | +1.6 | +0.1 | 28 |
| 28 | Dean Wade | PHI | +1.7 | +0.7 | +1.0 | 28 |
| 29 | Kevin Durant | HOU | +1.6 | +3.4 | -1.8 | 36 |
| 30 | Jrue Holiday | POR | +1.6 | +0.8 | +0.8 | 30 |

## Current model fit

- Fitted on 5665 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.12 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
