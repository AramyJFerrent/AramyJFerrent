# NBA score predictions

Updated Fri Dec 18, 2026 01:11 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Friday, December 18

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | OKC @ CHA | OKC 108, CHA 104 | OKC 62% | OKC -160 / CHA +160<br>posted OKC -183 / CHA +153 | OKC -3.8 / OKC -4.5 (fav covers 50%) | 212.6 / 212.5 (over 49%) | 94–122 / 91–118 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Alex Caruso (out); Cason Wallace (out) (-2.6)<br>CHA: Coby White (out); Kon Knueppel (out) (-1.1) | no edge | no edge | no edge |
| 7:00 PM | NYK @ WAS | NYK 113, WAS 107 | NYK 69% | NYK -220 / WAS +220<br>posted NYK -263 / WAS +216 | NYK -6.5 / NYK -6.5 (fav covers 51%) | 219.8 / 219.5 (over 49%) | 99–127 / 92–121 | 5% | NYK: Miles McBride (out) (-0.2)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.0) | no edge | no edge | no edge |
| 7:00 PM | GSW @ TOR | GSW 111, TOR 113 | TOR 54% | GSW +115 / TOR -115<br>posted GSW -102 / TOR -116 | TOR -1.3 / TOR -1.5 (fav covers 51%) | 223.8 / 223.5 (over 50%) | 97–126 / 98–127 | 6% | GSW: Moses Moody (out); Stephen Curry (day-to-day); Draymond Green (day-to-day); Jimmy Butler III (out); De'Anthony Melton (day-to-day); Kristaps Porzingis (out) (-2.2)<br>TOR: Scottie Barnes (out); Kawhi Leonard (out); Jamison Battle (day-to-day); Collin Murray-Boyles (out) (-3.8) | no edge | no edge | no edge |
| 7:30 PM | UTA @ BOS | UTA 104, BOS 118 | BOS 84% | UTA +530 / BOS -530<br>posted UTA +528 / BOS -750 | BOS -13.5 / BOS -13.5 (fav covers 48%) | 222.1 / 222.5 (over 49%) | 90–119 / 104–132 | 3% | UTA: Darryn Peterson (out); Josh Green (out) (+0.1)<br>BOS: Payton Pritchard (out); Baylor Scheierman (day-to-day) (+1.1) | no edge | no edge | no edge |
| 7:30 PM | ORL @ BKN | ORL 109, BKN 107 | ORL 58% | ORL -140 / BKN +140<br>posted ORL -143 / BKN +121 | ORL -2.5 / ORL -2.5 (fav covers 52%) | 215.6 / 215.5 (over 49%) | 95–123 / 93–121 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out) (-0.5)<br>BKN: Nolan Traore (out); Moritz Wagner (out) (+1.0) | no edge | no edge | no edge |
| 7:30 PM | CLE @ DET | CLE 111, DET 112 | DET 54% | CLE +120 / DET -120<br>posted CLE -103 / DET -115 | DET -1.5 / DET -1.5 (fav covers 52%) | 222.6 / 222.5 (over 49%) | 96–125 / 98–126 | 5% | DET: Cade Cunningham (out); Isaiah Joe (day-to-day); Paul Reed (out) (-2.5) | no edge | no edge | no edge |
| 8:00 PM | LAC @ MIA | LAC 109, MIA 119 | MIA 78% | LAC +350 / MIA -350<br>posted LAC +339 / MIA -435 | MIA -10.4 / MIA -10.5 (fav covers 49%) | 227.4 / 227.5 (over 49%) | 94–123 / 105–133 | 4% | LAC: Aaron Gordon (out); Jordan Miller (out); Bradley Beal (out) (-1.2) | no edge | no edge | no edge |
| 8:00 PM | HOU @ MEM | HOU 114, MEM 110 | HOU 62% | HOU -165 / MEM +165<br>posted HOU -169 / MEM +142 | HOU -4.2 / HOU -4.5 (fav covers 50%) | 224.7 / 224.5 (over 49%) | 100–129 / 96–125 | 5% | MEM: Cameron Boozer (out); Ty Jerome (out) (+1.2) | no edge | no edge | no edge |
| 8:00 PM | PHX @ MIL | PHX 117, MIL 111 | PHX 67% | PHX -205 / MIL +205<br>posted PHX -248 / MIL +204 | PHX -6 / PHX -6.5 (fav covers 49%) | 227.4 / 227.5 (over 49%) | 102–131 / 96–126 | 5% | PHX: Collin Gillespie (out); Mark Williams (out); Luke Kennard (out) (-0.2)<br>MIL: Tyler Herro (day-to-day); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Nate Ament (day-to-day); Myles Turner (out) (-0.7) | no edge | no edge | no edge |
| 8:00 PM | LAL @ MIN | LAL 111, MIN 114 | MIN 57% | LAL +130 / MIN -130<br>posted LAL +110 / MIN -130 | MIN -2.6 / MIN -2.5 (fav covers 51%) | 225.6 / 225.5 (over 49%) | 97–126 / 100–128 | 5% | LAL: Luka Doncic (day-to-day) (-0.9)<br>MIN: Anthony Edwards (out); Jonathan Kuminga (day-to-day); Terrence Shannon Jr. (out); Bones Hyland (day-to-day); Donte DiVincenzo (out); Joan Beringer (out) (+1.2) | no edge | no edge | no edge |
| 8:00 PM | SAC @ NOP | SAC 113, NOP 121 | NOP 73% | SAC +270 / NOP -270<br>posted SAC +260 / NOP -322 | NOP -8.2 / NOP -8.5 (fav covers 49%) | 233.5 / 233.5 (over 49%) | 98–128 / 106–135 | 4% | SAC: Keegan Murray (out) (-0.7)<br>NOP: Bryce McGowens (day-to-day) (+0.6) | no edge | no edge | no edge |
| 8:00 PM | CHI @ SAS | CHI 106, SAS 119 | SAS 83% | CHI +490 / SAS -490<br>posted CHI +444 / SAS -599 | SAS -13.2 / SAS -13.5 (fav covers 48%) | 225.2 / 225.5 (over 49%) | 91–121 / 105–134 | 3% | CHI: Caleb Wilson (out); Noa Essengue (day-to-day) (+1.3)<br>SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.6) | no edge | no edge | no edge |

## Saturday, December 19

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6:00 PM | POR @ CHA | POR 109, CHA 106 | POR 59% | POR -140 / CHA +140 | POR -2.8 | 215.4 | 95–123 / 92–121 | 5% | POR: Jrue Holiday (out); Damian Lillard (out) (-2.0)<br>CHA: Coby White (out); Kon Knueppel (out) (-1.1) | no line yet | no line yet | no line yet |
| 7:00 PM | ORL @ ATL | ORL 109, ATL 112 | ATL 58% | ORL +140 / ATL -140 | ATL -2.8 | 221.3 | 95–124 / 98–126 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out) (-0.5)<br>ATL: Aaron Wiggins (day-to-day); CJ McCollum (out); Jalen Johnson (out) (+0.9) | no line yet | no line yet | no line yet |
| 8:00 PM | CHI @ DAL | CHI 111, DAL 118 | DAL 68% | CHI +210 / DAL -210 | DAL -6.2 | 229.0 | 97–126 / 103–132 | 5% | CHI: Caleb Wilson (out); Noa Essengue (day-to-day) (+1.3)<br>DAL: P.J. Washington (out); Kyrie Irving (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-0.6) | no line yet | no line yet | no line yet |
| 9:00 PM | LAL @ DEN | LAL 116, DEN 117 | DEN 53% | LAL +110 / DEN -110 | DEN -0.7 | 233.7 | 102–132 / 102–132 | 5% | LAL: Luka Doncic (day-to-day) (-0.9)<br>DEN: Rui Hachimura (day-to-day); Derrick Jones Jr. (day-to-day); Kris Dunn (day-to-day); Spencer Jones (out) (+0.6) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 396 | 10.84 | 14.12 | 9.11 | 0.603 | 0.209 | 66.7% | 81.6% |
| Model only (before blending) | 396 | 11.02 | 14.17 | 9.21 | 0.613 | 0.213 | 67.2% | – |
| Elo | 396 | 11.43 | – | – | 0.648 | 0.228 | 62.4% | – |
| Final prediction, games with a line | 396 | 10.84 | 14.12 | 9.11 | 0.603 | 0.209 | 66.7% | 81.6% |
| Model only, games with a line | 396 | 11.02 | 14.17 | 9.21 | 0.613 | 0.213 | 67.2% | – |
| Betting line | 396 | 10.83 | 14.12 | 9.11 | 0.602 | 0.208 | 66.7% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.0%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 16

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| WAS @ BOS | 103–115 | 114–119 | 82% | BOS -11.8 / BOS -11.5 | yes |
| LAC @ CHA | 103–107 | 86–109 | 62% | CHA -3.7 / CHA -4.5 | no |
| PHX @ DET | 104–109 | 120–108 | 35% | DET -5 / DET -5.5 | no |
| GSW @ IND | 110–116 | 106–129 | 68% | IND -6.2 / IND -6.5 | yes |
| CLE @ ORL | 109–112 | 130–112 | 41% | ORL -3 / ORL -2.5 | no |
| DAL @ BKN | 114–110 | 124–118 | 62% | DAL -4.2 / DAL -4.5 | yes |
| SAS @ TOR | 110–109 | 106–93 | 55% | SAS -1.5 / SAS -1.5 | no |
| UTA @ CHI | 119–118 | 96–131 | 46% | UTA -1.4 / UTA -1.5 | no |
| MIA @ MEM | 115–114 | 106–113 | 48% | MIA -0.8 / MIA -1.5 | yes |
| NYK @ NOP | 116–110 | 114–113 | 68% | NYK -6.2 / NYK -6.5 | yes |
| SAC @ OKC | 105–119 | 102–113 | 87% | OKC -14.9 / OKC -15.5 | yes |
| MIL @ HOU | 107–123 | 111–122 | 87% | HOU -15.3 / HOU -15.5 | yes |
| LAL @ MIN | 112–111 | 121–118 | 52% | LAL -0.6 / LAL -1.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +7.4 | +7.2 | +1.9 | +5.5 | 97.6 | +1.1 | 1689 |
| 2 | HOU | +6.1 | +6.1 | +3.7 | +2.3 | 100.6 | -0.1 | 1633 |
| 3 | SAS | +6.1 | +6.0 | +1.8 | +4.2 | 99.5 | +0.6 | 1719 |
| 4 | LAL | +5.0 | +5.1 | +3.4 | +1.6 | 100.7 | -0.9 | 1619 |
| 5 | MIN | +4.1 | +4.2 | +1.8 | +2.3 | 102.7 | +1.2 | 1627 |
| 6 | NYK | +3.8 | +3.6 | +0.7 | +3.1 | 96.5 | -0.2 | 1622 |
| 7 | MIA | +2.8 | +2.9 | +2.3 | +0.5 | 103.1 | +0.0 | 1574 |
| 8 | DET | +2.7 | +2.6 | +0.8 | +1.9 | 96.4 | -2.5 | 1585 |
| 9 | OKC | +2.4 | +2.4 | -0.4 | +2.8 | 100.0 | -2.7 | 1585 |
| 10 | POR | +1.5 | +1.5 | +0.0 | +1.5 | 102.4 | -2.1 | 1530 |
| 11 | GSW | +1.0 | +1.0 | +0.5 | +0.4 | 101.0 | -2.2 | 1478 |
| 12 | TOR | +0.7 | +0.7 | +0.8 | -0.1 | 99.0 | -3.8 | 1488 |
| 13 | ORL | +0.6 | +0.6 | -0.7 | +1.3 | 96.0 | -0.5 | 1539 |
| 14 | MEM | +0.6 | +0.6 | +0.7 | -0.1 | 98.8 | +1.2 | 1534 |
| 15 | CLE | +0.3 | +0.3 | +1.6 | -1.3 | 101.4 | +0.1 | 1493 |
| 16 | DEN | +0.3 | +0.3 | +1.4 | -1.1 | 102.0 | +0.6 | 1542 |
| 17 | IND | +0.1 | +0.1 | +0.8 | -0.8 | 102.6 | +1.3 | 1469 |
| 18 | PHI | -0.1 | -0.1 | +0.2 | -0.3 | 98.4 | +0.1 | 1518 |
| 19 | DAL | -0.1 | -0.1 | -0.2 | +0.0 | 100.4 | -0.6 | 1507 |
| 20 | PHX | -0.4 | -0.4 | +0.8 | -1.2 | 97.6 | -0.2 | 1507 |
| 21 | ATL | -1.8 | -1.9 | -1.9 | +0.1 | 103.5 | +0.9 | 1562 |
| 22 | CHA | -2.6 | -2.4 | -2.2 | -0.4 | 93.5 | -1.1 | 1457 |
| 23 | UTA | -2.8 | -2.9 | -2.0 | -0.8 | 104.5 | +0.1 | 1352 |
| 24 | NOP | -3.5 | -3.6 | -0.9 | -2.6 | 103.9 | +0.6 | 1365 |
| 25 | CHI | -4.3 | -4.5 | -2.2 | -2.1 | 102.5 | +1.3 | 1429 |
| 26 | LAC | -4.4 | -4.3 | -2.4 | -2.0 | 98.6 | -1.2 | 1405 |
| 27 | WAS | -5.1 | -5.1 | -2.1 | -3.0 | 100.8 | +0.0 | 1331 |
| 28 | BKN | -5.4 | -5.2 | -1.6 | -3.8 | 96.5 | +1.0 | 1376 |
| 29 | MIL | -6.6 | -6.8 | -2.3 | -4.3 | 102.8 | -0.7 | 1329 |
| 30 | SAC | -8.3 | -8.5 | -4.5 | -3.8 | 101.8 | -0.7 | 1284 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.7 | +2.6 | +6.1 | 32 |
| 2 | Giannis Antetokounmpo | MIA | +4.9 | +4.1 | +0.8 | 33 |
| 3 | Shai Gilgeous-Alexander | OKC | +4.8 | +4.9 | -0.1 | 34 |
| 4 | Alex Caruso | OKC | +4.7 | +0.4 | +4.3 | 21 |
| 5 | Luka Doncic | LAL | +4.7 | +5.1 | -0.4 | 36 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 7 | Nikola Jokic | DEN | +4.2 | +4.0 | +0.2 | 33 |
| 8 | Stephen Curry | GSW | +3.7 | +5.5 | -1.8 | 29 |
| 9 | Kyrie Irving | DAL | +3.5 | +3.5 | +0.0 | 28 |
| 10 | Dyson Daniels | ATL | +3.2 | +0.1 | +3.0 | 32 |
| 11 | Derrick White | BOS | +2.8 | +0.5 | +2.3 | 33 |
| 12 | Franz Wagner | ORL | +2.6 | +1.1 | +1.5 | 30 |
| 13 | Bam Adebayo | MIA | +2.6 | +1.7 | +0.9 | 34 |
| 14 | Ausar Thompson | DET | +2.5 | +0.6 | +1.9 | 30 |
| 15 | Fred VanVleet | HOU | +2.4 | +2.3 | +0.2 | 21 |
| 16 | Pascal Siakam | IND | +2.4 | +1.7 | +0.7 | 27 |
| 17 | Day'Ron Sharpe | BKN | +2.4 | +1.0 | +1.3 | 30 |
| 18 | Paul George | BOS | +2.3 | +0.9 | +1.4 | 31 |
| 19 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 20 | LaMelo Ball | MIN | +2.2 | +3.8 | -1.6 | 33 |
| 21 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 22 | Neemias Queta | BOS | +2.2 | +0.5 | +1.7 | 26 |
| 23 | Damian Lillard | POR | +2.1 | +2.2 | -0.1 | 20 |
| 24 | Karl-Anthony Towns | NYK | +1.9 | +2.7 | -0.8 | 33 |
| 25 | Joel Embiid | PHI | +1.8 | +1.2 | +0.7 | 31 |
| 26 | Zach Edey | MEM | +1.7 | +0.4 | +1.3 | 24 |
| 27 | Kevin Durant | HOU | +1.7 | +3.3 | -1.6 | 34 |
| 28 | Dean Wade | PHI | +1.7 | +0.7 | +1.0 | 28 |
| 29 | De'Aaron Fox | SAS | +1.6 | +1.6 | +0.0 | 28 |
| 30 | Zion Williamson | NOP | +1.6 | +2.2 | -0.7 | 35 |

## Current model fit

- Fitted on 5678 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.12 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
