# NBA score predictions

Updated Wed Dec 16, 2026 01:44 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Wednesday, December 16

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | WAS @ BOS | WAS 103, BOS 115 | BOS 82% | WAS +460 / BOS -460<br>posted WAS +447 / BOS -610 | BOS -12.1 / BOS -11.5 (fav covers 50%) | 218.4 / 218.5 (over 49%) | 89–118 / 102–129 | 4% | WAS: Jamir Watkins (out); Alex Sarr (day-to-day); Justin Champagnie (out); Tristan Vukcevic (out) (-0.2)<br>BOS: Derrick White (day-to-day); Payton Pritchard (day-to-day) (-0.1) | no edge | no edge | no edge |
| 7:00 PM | LAC @ CHA | LAC 105, CHA 108 | CHA 59% | LAC +145 / CHA -145<br>posted LAC +130 / CHA -154 | CHA -2.9 / CHA -3.5 (fav covers 50%) | 213.9 / 213.5 (over 49%) | 91–120 / 95–122 | 5% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.9)<br>CHA: Kon Knueppel (out) (+0.0) | no edge | no edge | no edge |
| 7:00 PM | PHX @ DET | PHX 106, DET 110 | DET 63% | PHX +175 / DET -175<br>posted PHX +163 / DET -195 | DET -4.3 / DET -4.5 (fav covers 51%) | 216.7 / 216.5 (over 49%) | 92–120 / 97–125 | 5% | PHX: Collin Gillespie (out); Mark Williams (out); Luke Kennard (out) (-0.4)<br>DET: Cade Cunningham (out); Jalen Duren (out); Paul Reed (out) (-2.7) | no edge | no edge | no edge |
| 7:00 PM | GSW @ IND | GSW 116, IND 117 | IND 55% | GSW +125 / IND -125<br>posted GSW +102 / IND -121 | IND -1.6 / IND -1.5 (fav covers 52%) | 232.6 / 232.5 (over 50%) | 101–130 / 102–132 | 5% | GSW: Moses Moody (out); Draymond Green (day-to-day); Jimmy Butler III (out); Kristaps Porzingis (out) (-1.1)<br>IND: Tyrese Haliburton (day-to-day); Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+1.3) | no edge | no edge | no edge |
| 7:00 PM | CLE @ ORL | CLE 107, ORL 111 | ORL 62% | CLE +160 / ORL -160<br>posted CLE +135 / ORL -161 | ORL -3.9 / ORL -3.5 (fav covers 53%) | 217.6 / 217.5 (over 50%) | 93–121 / 97–125 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out) (-0.3) | no edge | no edge | no edge |
| 7:30 PM | DAL @ BKN | DAL 115, BKN 111 | DAL 60% | DAL -150 / BKN +150<br>posted DAL -161 / BKN +136 | DAL -3.4 / DAL -3.5 (fav covers 51%) | 225.6 / 225.5 (over 49%) | 100–129 / 97–125 | 5% | DAL: Kyrie Irving (day-to-day); P.J. Washington (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+0.0)<br>BKN: Day'Ron Sharpe (day-to-day); Nolan Traore (out); Moritz Wagner (out) (+0.4) | no edge | no edge | no edge |
| 7:30 PM | SAS @ TOR | SAS 110, TOR 108 | SAS 56% | SAS -130 / TOR +130<br>posted SAS -123 / TOR +104 | SAS -2.1 / SAS -1.5 (fav covers 54%) | 218.7 / 218.5 (over 50%) | 96–125 / 94–123 | 5% | SAS: De'Aaron Fox (out); Dylan Harper (out); Keldon Johnson (out); Luke Kornet (out) (+0.9)<br>TOR: Kawhi Leonard (out); Collin Murray-Boyles (day-to-day) (-2.0) | no edge | no edge | no edge |
| 8:00 PM | UTA @ CHI | UTA 117, CHI 119 | CHI 56% | UTA +125 / CHI -125<br>posted UTA +110 / CHI -130 | CHI -1.9 / CHI -2.5 (fav covers 50%) | 235.6 / 235.5 (over 49%) | 102–132 / 104–133 | 5% | UTA: Darryn Peterson (out); Josh Green (out) (+0.4)<br>CHI: Caleb Wilson (out) (+1.3) | no edge | no edge | no edge |
| 8:00 PM | MIA @ MEM | MIA 115, MEM 114 | MIA 52% | MIA -110 / MEM +110<br>posted MIA -140 / MEM +118 | MIA -0.9 / MIA -1.5 (fav covers 49%) | 229.5 / 229.5 (over 49%) | 101–130 / 100–129 | 5% | MIA: Nikola Jovic (day-to-day) (+0.1)<br>MEM: Cameron Boozer (out); Ty Jerome (out) (+1.2) | no edge | no edge | no edge |
| 8:00 PM | NYK @ NOP | NYK 115, NOP 109 | NYK 68% | NYK -215 / NOP +215<br>posted NYK -242 / NOP +199 | NYK -6.2 / NYK -6.5 (fav covers 50%) | 224.3 / 224.5 (over 49%) | 101–129 / 95–123 | 5% | NYK: Miles McBride (out) (+0.3) | no edge | no edge | no edge |
| 8:00 PM | SAC @ OKC | SAC 107, OKC 121 | OKC 85% | SAC +575 / OKC -575<br>posted SAC +553 / OKC -790 | OKC -14.1 / OKC -14.5 (fav covers 47%) | 227.2 / 227.5 (over 49%) | 92–122 / 107–135 | 3% | SAC: Keegan Murray (day-to-day) (-0.3)<br>OKC: Chet Holmgren (out); Isaiah Hartenstein (day-to-day); Jalen Williams (out); Cason Wallace (out) (-0.6) | no edge | no edge | no edge |
| 8:30 PM | MIL @ HOU | MIL 107, HOU 121 | HOU 86% | MIL +595 / HOU -595<br>posted MIL +620 / HOU -920 | HOU -14.6 / HOU -14.5 (fav covers 49%) | 228.2 / 228.5 (over 49%) | 92–121 / 107–136 | 3% | MIL: Jaime Jaquez Jr. (out); Kyle Kuzma (day-to-day); Nate Ament (day-to-day); Myles Turner (out) (-0.4)<br>HOU: Alperen Sengun (day-to-day) (+0.0) | no edge | no edge | no edge |
| 9:30 PM | LAL @ MIN | LAL 112, MIN 114 | MIN 57% | LAL +135 / MIN -135<br>posted LAL +124 / MIN -147 | MIN -2.5 / MIN -2.5 (fav covers 51%) | 225.8 / 225.5 (over 50%) | 97–127 / 99–129 | 6% | LAL: Luka Doncic (day-to-day) (-0.9)<br>MIN: Anthony Edwards (out); Terrence Shannon Jr. (day-to-day); Donte DiVincenzo (out); Joan Beringer (day-to-day); Jaylen Clark (out) (+0.0) | no edge | no edge | no edge |

## Thursday, December 17

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | POR @ IND | POR 115, IND 117 | IND 55% | POR +120 / IND -120 | IND -1.6 | 231.6 | 100–130 / 102–131 | 5% | POR: Damian Lillard (out); Jrue Holiday (out) (-2.4)<br>IND: Tyrese Haliburton (day-to-day); Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+1.3) | no line yet | no line yet | no line yet |
| 7:00 PM | DAL @ PHI | DAL 112, PHI 114 | PHI 56% | DAL +130 / PHI -130 | PHI -2.2 | 226.1 | 97–126 / 100–129 | 6% | DAL: Kyrie Irving (day-to-day); P.J. Washington (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+0.0)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-1.2) | no line yet | no line yet | no line yet |
| 9:00 PM | ATL @ DEN | ATL 116, DEN 119 | DEN 61% | ATL +160 / DEN -160 | DEN -3.8 | 235.0 | 101–131 / 105–134 | 4% | ATL: CJ McCollum (out); Jalen Johnson (out) (+1.2)<br>DEN: Spencer Jones (out) (+0.7) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 381 | 10.84 | 14.23 | 9.18 | 0.606 | 0.210 | 66.4% | 81.5% |
| Model only (before blending) | 381 | 11.00 | 14.31 | 9.28 | 0.615 | 0.214 | 67.2% | – |
| Elo | 381 | 11.43 | – | – | 0.651 | 0.229 | 61.9% | – |
| Final prediction, games with a line | 381 | 10.84 | 14.23 | 9.18 | 0.606 | 0.210 | 66.4% | 81.5% |
| Model only, games with a line | 381 | 11.00 | 14.31 | 9.28 | 0.615 | 0.214 | 67.2% | – |
| Betting line | 381 | 10.83 | 14.23 | 9.18 | 0.605 | 0.209 | 66.4% | – |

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

### Results, Monday, December 14

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| TOR @ CHA | 107–106 | 99–110 | 45% | TOR -1.5 / TOR -1.5 | yes |
| BKN @ DET | 103–111 | 108–106 | 26% | DET -8.3 / DET -8.5 | yes |
| PHI @ ORL | 106–105 | 101–133 | 48% | PHI -0.8 / PHI -1.5 | no |
| WAS @ BOS | 102–112 | 103–134 | 76% | BOS -9.6 / BOS -9.5 | no |
| MIA @ CHI | 122–114 | 125–120 | 72% | MIA -8.2 / MIA -8.5 | yes |
| MIL @ DAL | 112–120 | 104–119 | 71% | DAL -7.6 / DAL -7.5 | yes |
| GSW @ MEM | 112–111 | 129–135 | 49% | GSW -0.8 / GSW -1.5 | no |
| NYK @ HOU | 104–108 | 113–107 | 38% | HOU -4.3 / HOU -4.5 | yes |
| ATL @ PHX | 111–113 | 106–124 | 55% | PHX -1.5 / PHX -1.5 | yes |
| MIN @ UTA | 115–111 | 119–115 | 64% | MIN -4.5 / MIN -4.5 | yes |
| NOP @ LAL | 111–118 | 103–111 | 71% | LAL -7.4 / LAL -7.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +7.4 | +7.2 | +2.0 | +5.4 | 96.3 | -0.1 | 1688 |
| 2 | SAS | +7.0 | +6.9 | +2.3 | +4.7 | 99.4 | +0.9 | 1709 |
| 3 | HOU | +6.0 | +6.0 | +3.9 | +2.1 | 100.1 | +0.0 | 1631 |
| 4 | LAL | +4.5 | +4.5 | +2.9 | +1.6 | 100.5 | -0.9 | 1611 |
| 5 | MIN | +4.0 | +4.1 | +1.3 | +2.7 | 102.4 | +0.0 | 1634 |
| 6 | NYK | +3.4 | +3.3 | +0.2 | +3.3 | 96.7 | +0.3 | 1620 |
| 7 | OKC | +3.2 | +3.1 | +0.0 | +3.1 | 99.8 | -0.6 | 1583 |
| 8 | DET | +3.1 | +3.0 | +0.9 | +2.2 | 96.5 | -2.7 | 1606 |
| 9 | MIA | +2.1 | +2.2 | +2.2 | -0.1 | 102.8 | +0.1 | 1582 |
| 10 | POR | +2.1 | +2.1 | +0.5 | +1.6 | 102.3 | -2.4 | 1543 |
| 11 | GSW | +1.6 | +1.6 | +0.8 | +0.8 | 100.9 | -1.1 | 1494 |
| 12 | ORL | +1.5 | +1.4 | -0.4 | +1.8 | 95.9 | -0.3 | 1565 |
| 13 | TOR | +1.2 | +1.2 | +1.1 | +0.1 | 99.0 | -2.0 | 1495 |
| 14 | MEM | +0.4 | +0.4 | +0.7 | -0.4 | 98.3 | +1.2 | 1526 |
| 15 | DEN | +0.1 | +0.1 | +1.9 | -1.9 | 101.9 | +0.7 | 1529 |
| 16 | DAL | +0.0 | +0.0 | -0.2 | +0.2 | 101.1 | +0.0 | 1501 |
| 17 | IND | -0.1 | -0.1 | +0.8 | -0.9 | 102.5 | +1.3 | 1453 |
| 18 | PHI | -0.3 | -0.3 | +0.1 | -0.4 | 98.4 | -1.2 | 1518 |
| 19 | PHX | -0.8 | -0.8 | +0.5 | -1.3 | 97.5 | -0.4 | 1486 |
| 20 | CLE | -1.6 | -1.6 | +0.4 | -2.0 | 101.2 | +0.0 | 1471 |
| 21 | UTA | -1.9 | -1.9 | -1.4 | -0.5 | 104.4 | +0.4 | 1367 |
| 22 | ATL | -2.1 | -2.2 | -2.1 | +0.0 | 103.7 | +1.2 | 1562 |
| 23 | CHA | -3.3 | -3.1 | -2.4 | -0.9 | 94.2 | +0.0 | 1445 |
| 24 | LAC | -3.3 | -3.3 | -2.0 | -1.3 | 99.3 | +0.9 | 1418 |
| 25 | NOP | -3.9 | -4.1 | -0.9 | -3.0 | 104.0 | +0.6 | 1367 |
| 26 | CHI | -4.9 | -5.0 | -2.3 | -2.6 | 102.4 | +1.3 | 1414 |
| 27 | WAS | -5.3 | -5.3 | -2.2 | -3.1 | 99.4 | -0.2 | 1332 |
| 28 | BKN | -5.7 | -5.6 | -2.2 | -3.5 | 97.0 | +0.4 | 1382 |
| 29 | MIL | -6.1 | -6.2 | -2.0 | -4.1 | 102.4 | -0.4 | 1331 |
| 30 | SAC | -8.2 | -8.3 | -4.5 | -3.7 | 101.7 | -0.3 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.8 | +2.6 | +6.2 | 37 |
| 2 | Giannis Antetokounmpo | MIA | +4.9 | +4.2 | +0.8 | 32 |
| 3 | Alex Caruso | OKC | +4.9 | +0.4 | +4.5 | 28 |
| 4 | Shai Gilgeous-Alexander | OKC | +4.6 | +4.9 | -0.3 | 36 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 6 | Luka Doncic | LAL | +4.5 | +4.9 | -0.4 | 37 |
| 7 | Nikola Jokic | DEN | +4.3 | +4.1 | +0.2 | 33 |
| 8 | Kyrie Irving | DAL | +3.7 | +3.4 | +0.3 | 33 |
| 9 | Stephen Curry | GSW | +3.7 | +5.5 | -1.8 | 29 |
| 10 | Dyson Daniels | ATL | +3.1 | +0.1 | +3.0 | 32 |
| 11 | Derrick White | BOS | +2.8 | +0.5 | +2.3 | 33 |
| 12 | Bam Adebayo | MIA | +2.6 | +1.9 | +0.7 | 32 |
| 13 | Ausar Thompson | DET | +2.5 | +0.5 | +2.0 | 31 |
| 14 | Franz Wagner | ORL | +2.4 | +1.1 | +1.3 | 30 |
| 15 | Pascal Siakam | IND | +2.3 | +1.7 | +0.6 | 29 |
| 16 | Paul George | BOS | +2.2 | +0.9 | +1.4 | 31 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 19 | Day'Ron Sharpe | BKN | +2.2 | +0.7 | +1.4 | 28 |
| 20 | Neemias Queta | BOS | +2.0 | +0.4 | +1.6 | 25 |
| 21 | Damian Lillard | POR | +2.0 | +2.1 | -0.1 | 32 |
| 22 | Karl-Anthony Towns | NYK | +2.0 | +2.7 | -0.7 | 31 |
| 23 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.5 | 30 |
| 24 | Herbert Jones | NOP | +1.9 | -1.4 | +3.4 | 23 |
| 25 | Joel Embiid | PHI | +1.9 | +1.2 | +0.7 | 31 |
| 26 | Zach Edey | MEM | +1.8 | +0.4 | +1.4 | 23 |
| 27 | Dean Wade | PHI | +1.7 | +0.7 | +1.0 | 28 |
| 28 | Kevin Durant | HOU | +1.6 | +3.4 | -1.8 | 36 |
| 29 | De'Aaron Fox | SAS | +1.6 | +1.6 | +0.0 | 28 |
| 30 | Jrue Holiday | POR | +1.5 | +0.7 | +0.8 | 30 |

## Current model fit

- Fitted on 5663 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
