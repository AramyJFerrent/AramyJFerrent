# NBA score predictions

Updated Tue Dec 29, 2026 03:54 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 29

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CHI @ ATL | CHI 114, ATL 119 | ATL 65% | CHI +185 / ATL -185<br>posted CHI +180 / ATL -216 | ATL -5.2 / ATL -5.5 (fav covers 51%) | 233.6 / 233.5 (over 50%) | 99–129 / 105–134 | 4% | CHI: Nic Claxton (day-to-day); Jalen Smith (out) (-1.2)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out); Corey Kispert (day-to-day) (+0.5) | no edge | no edge | no edge |
| 7:00 PM | ORL @ CHA | ORL 101, CHA 102 | CHA 54% | ORL +115 / CHA -115<br>posted ORL -101 / CHA -117 | CHA -1.2 / CHA -1.5 (fav covers 51%) | 203.7 / 203.5 (over 50%) | 88–115 / 89–116 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-0.7)<br>CHA: Naz Reid (day-to-day); Moussa Diabate (out); Coby White (out); Kon Knueppel (out) (-0.7) | no edge | no edge | no edge |
| 7:00 PM | LAC @ IND | LAC 107, IND 115 | IND 74% | LAC +280 / IND -280<br>posted LAC +284 / IND -355 | IND -8.3 / IND -8.5 (fav covers 49%) | 221.7 / 221.5 (over 50%) | 92–121 / 101–129 | 5% | LAC: Baba Miller (day-to-day); Jordan Miller (out); Darius Garland (day-to-day); Bradley Beal (out) (+0.0)<br>IND: Pascal Siakam (day-to-day); Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (-0.4) | no edge | no edge | no edge |
| 8:00 PM | MIA @ DAL | MIA 116, DAL 115 | MIA 55% | MIA -120 / DAL +120<br>posted MIA -122 / DAL +103 | MIA -1.4 / MIA -1.5 (fav covers 52%) | 230.7 / 230.5 (over 50%) | 101–131 / 100–130 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Dereck Lively II (out) (-3.0) | no edge | no edge | no edge |
| 8:00 PM | SAS @ MEM | SAS 111, MEM 108 | SAS 61% | SAS -155 / MEM +155<br>posted SAS -173 / MEM +145 | SAS -3.5 / SAS -3.5 (fav covers 52%) | 218.6 / 218.5 (over 49%) | 97–125 / 93–122 | 5% | SAS: Victor Wembanyama (day-to-day); De'Aaron Fox (out); Keldon Johnson (out) (-0.6)<br>MEM: Ty Jerome (out); Kris Murray (day-to-day) (-0.2) | no edge | no edge | no edge |
| 8:00 PM | MIL @ OKC | MIL 107, OKC 119 | OKC 82% | MIL +455 / OKC -455<br>posted MIL +454 / OKC -620 | OKC -12.2 / OKC -12.5 (fav covers 47%) | 226.3 / 226.5 (over 49%) | 92–122 / 105–133 | 4% | MIL: Ryan Rollins (out); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-1.5)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out); Jaylin Williams (out) (-0.8) | no edge | no edge | no edge |
| 10:00 PM | BKN @ POR | BKN 107, POR 116 | POR 75% | BKN +295 / POR -295<br>posted BKN +296 / POR -373 | POR -8.9 / POR -9.5 (fav covers 48%) | 223.4 / 223.5 (over 49%) | 93–122 / 102–130 | 4% | BKN: Nolan Traore (out) (+0.9)<br>POR: Donovan Clingan (day-to-day); Damian Lillard (out) (-0.8) | no edge | no edge | no edge |
| 10:00 PM | PHI @ SAC | PHI 119, SAC 110 | PHI 75% | PHI -305 / SAC +305<br>posted PHI -396 / SAC +313 | PHI -9 / PHI -9.5 (fav covers 48%) | 228.4 / 228.5 (over 49%) | 105–133 / 95–125 | 4% | PHI: LeBron James (day-to-day); Joel Embiid (day-to-day); Jaylen Brown (day-to-day) (-0.3)<br>SAC: Keegan Murray (out); Leaky Black (out) (-0.4) | no edge | no edge | no edge |
| 10:30 PM | HOU @ LAL | HOU 113, LAL 111 | HOU 54% | HOU -120 / LAL +120<br>posted HOU -116 / LAL -102 | HOU -1.7 / HOU -1.5 (fav covers 52%) | 224.6 / 224.5 (over 50%) | 99–127 / 97–126 | 5% | HOU: Tari Eason (day-to-day) (+0.0)<br>LAL: Luka Doncic (day-to-day) (-0.4) | no edge | no edge | no edge |

## Wednesday, December 30

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NOP @ DET | NOP 106, DET 116 | DET 77% | NOP +340 / DET -340 | DET -9.9 | 222.1 | 92–121 / 102–130 | 4% | DET: Cade Cunningham (out); Jalen Duren (out); John Collins (out); Tolu Smith (day-to-day) (-0.6) | no line yet | no line yet | no line yet |
| 7:30 PM | WAS @ TOR | WAS 110, TOR 115 | TOR 66% | WAS +195 / TOR -195 | TOR -5.4 | 225.3 | 95–125 / 101–130 | 5% | WAS: Kyshawn George (day-to-day); Jamir Watkins (out); Moses Moody (out); Will Riley (day-to-day); Draymond Green (day-to-day); Kristaps Porzingis (out); Justin Champagnie (out); Tristan Vukcevic (out) (-1.3)<br>TOR: Scottie Barnes (out); Kawhi Leonard (out) (-3.8) | no line yet | no line yet | no line yet |
| 8:00 PM | BOS @ CHI | BOS 120, CHI 106 | BOS 85% | BOS -560 / CHI +560 | BOS -13.9 | 225.9 | 106–134 / 91–121 | 3% | CHI: Nic Claxton (day-to-day); Jalen Smith (out) (-1.2) | no line yet | no line yet | no line yet |
| 9:00 PM | PHI @ PHX | PHI 110, PHX 113 | PHX 61% | PHI +155 / PHX -155 | PHX -3.3 | 222.7 | 95–124 / 98–127 | 5% | PHI: LeBron James (day-to-day); Joel Embiid (day-to-day); Jaylen Brown (day-to-day) (-0.3)<br>PHX: Dillon Brooks (out); Mark Williams (out) (+0.2) | no line yet | no line yet | no line yet |
| 9:00 PM | NYK @ UTA | NYK 114, UTA 110 | NYK 62% | NYK -165 / UTA +165 | NYK -4 | 224.5 | 100–129 / 96–125 | 6% | NYK: Miles McBride (out) (+0.2)<br>UTA: Darryn Peterson (out); Jusuf Nurkic (day-to-day); Josh Green (out); Josh Okogie (day-to-day) (+0.0) | no line yet | no line yet | no line yet |
| 10:00 PM | HOU @ GSW | HOU 117, GSW 114 | HOU 60% | HOU -150 / GSW +150 | HOU -3.5 | 230.6 | 102–132 / 99–128 | 6% | HOU: Tari Eason (day-to-day) (+0.0)<br>GSW: Anthony Davis (day-to-day); Stephen Curry (day-to-day); Jimmy Butler III (out); Al Horford (day-to-day); Will Richard (day-to-day) (-2.4) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 482 | 10.91 | 14.12 | 9.09 | 0.610 | 0.211 | 66.8% | 81.3% |
| Model only (before blending) | 482 | 11.04 | 14.19 | 9.21 | 0.619 | 0.215 | 66.8% | – |
| Elo | 482 | 11.36 | – | – | 0.648 | 0.228 | 62.4% | – |
| Final prediction, games with a line | 482 | 10.91 | 14.12 | 9.09 | 0.610 | 0.211 | 66.8% | 81.3% |
| Model only, games with a line | 482 | 11.04 | 14.19 | 9.21 | 0.619 | 0.215 | 66.8% | – |
| Betting line | 482 | 10.91 | 14.12 | 9.09 | 0.608 | 0.210 | 66.8% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 3.7%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 2 | 2-0-0 | 2.2 | +1.92 | +87.2% | +3.9% |
| Moneyline | 21 | 5-16-0 | 8.3 | -1.21 | -14.6% | +6.2% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, December 28

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| NOP @ TOR | 110–114 | 95–108 | 63% | TOR -4.3 / TOR -4.5 | yes |
| CLE @ BOS | 106–116 | 120–134 | 76% | BOS -9.6 / BOS -9.5 | no |
| GSW @ PHX | 106–114 | 107–110 | 74% | PHX -8.2 / PHX -8.5 | yes |
| MIN @ DEN | 112–118 | 113–101 | 34% | DEN -5.8 / DEN -6.5 | no |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +9.3 | +9.2 | +3.1 | +6.1 | 99.9 | +0.0 | 1710 |
| 2 | HOU | +6.6 | +6.6 | +4.2 | +2.3 | 100.3 | +0.0 | 1637 |
| 3 | SAS | +6.5 | +6.5 | +1.2 | +5.3 | 98.9 | -0.6 | 1723 |
| 4 | NYK | +3.5 | +3.4 | +0.5 | +3.0 | 96.2 | +0.2 | 1573 |
| 5 | DET | +3.4 | +3.3 | +1.8 | +1.6 | 96.7 | -0.6 | 1596 |
| 6 | LAL | +3.0 | +3.0 | +2.5 | +0.6 | 99.6 | -0.4 | 1593 |
| 7 | MIN | +2.8 | +2.9 | +0.4 | +2.5 | 103.3 | +0.3 | 1599 |
| 8 | CLE | +2.1 | +2.2 | +3.1 | -1.0 | 100.8 | +0.2 | 1512 |
| 9 | OKC | +1.9 | +1.9 | +0.2 | +1.7 | 97.2 | -0.8 | 1611 |
| 10 | GSW | +1.3 | +1.3 | +1.8 | -0.5 | 100.6 | -2.4 | 1457 |
| 11 | DEN | +1.2 | +1.2 | +1.2 | +0.0 | 103.6 | +1.9 | 1576 |
| 12 | DAL | +1.0 | +1.0 | +1.3 | -0.3 | 97.8 | -2.9 | 1535 |
| 13 | ORL | +0.8 | +0.8 | -1.1 | +2.0 | 96.7 | -0.7 | 1533 |
| 14 | MIA | +0.8 | +0.9 | +1.6 | -0.7 | 104.1 | +0.0 | 1517 |
| 15 | POR | +0.8 | +0.8 | -0.9 | +1.7 | 103.9 | -0.8 | 1508 |
| 16 | MEM | +0.5 | +0.5 | +0.4 | +0.1 | 98.9 | -0.2 | 1534 |
| 17 | PHI | +0.5 | +0.5 | +0.6 | -0.1 | 98.2 | -0.3 | 1530 |
| 18 | TOR | +0.5 | +0.5 | +0.1 | +0.3 | 98.9 | -3.7 | 1469 |
| 19 | IND | +0.0 | +0.0 | +0.6 | -0.6 | 100.2 | -0.4 | 1496 |
| 20 | PHX | -0.6 | -0.6 | +0.5 | -1.1 | 96.6 | +0.2 | 1501 |
| 21 | CHA | -1.8 | -1.6 | -0.8 | -1.0 | 91.3 | -0.7 | 1513 |
| 22 | ATL | -2.1 | -2.2 | -1.7 | -0.5 | 101.4 | +0.5 | 1563 |
| 23 | UTA | -2.3 | -2.4 | -0.7 | -1.6 | 103.4 | +0.0 | 1378 |
| 24 | CHI | -2.9 | -3.0 | -1.4 | -1.5 | 103.5 | -1.2 | 1468 |
| 25 | BKN | -5.1 | -4.9 | -2.4 | -2.7 | 97.2 | +0.9 | 1394 |
| 26 | NOP | -5.2 | -5.2 | -2.2 | -2.9 | 101.7 | +0.0 | 1323 |
| 27 | WAS | -5.6 | -5.7 | -3.6 | -1.9 | 102.0 | -1.3 | 1350 |
| 28 | LAC | -6.3 | -6.4 | -3.7 | -2.6 | 101.7 | +0.0 | 1363 |
| 29 | MIL | -6.9 | -7.1 | -2.9 | -4.0 | 101.8 | -1.6 | 1305 |
| 30 | SAC | -7.9 | -8.1 | -3.8 | -4.2 | 101.9 | -0.4 | 1283 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.0 | +1.8 | +6.1 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +4.9 | +5.3 | -0.5 | 36 |
| 3 | Alex Caruso | OKC | +4.8 | +0.3 | +4.5 | 24 |
| 4 | Nikola Jokic | DEN | +4.8 | +4.1 | +0.7 | 34 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.7 | +0.9 | 30 |
| 6 | Luka Doncic | LAL | +4.5 | +5.3 | -0.8 | 32 |
| 7 | Giannis Antetokounmpo | MIA | +4.2 | +3.9 | +0.4 | 31 |
| 8 | Derrick White | BOS | +3.8 | +1.0 | +2.8 | 31 |
| 9 | Dyson Daniels | ATL | +3.7 | +0.4 | +3.3 | 31 |
| 10 | Stephen Curry | GSW | +3.6 | +5.0 | -1.5 | 31 |
| 11 | Kyrie Irving | DAL | +3.2 | +3.1 | +0.0 | 28 |
| 12 | Paul George | BOS | +2.9 | +1.2 | +1.7 | 32 |
| 13 | Neemias Queta | BOS | +2.5 | +0.8 | +1.7 | 24 |
| 14 | Pascal Siakam | IND | +2.4 | +1.9 | +0.5 | 32 |
| 15 | LaMelo Ball | MIN | +2.4 | +3.6 | -1.2 | 30 |
| 16 | Franz Wagner | ORL | +2.4 | +1.2 | +1.2 | 30 |
| 17 | Damian Lillard | POR | +2.3 | +2.5 | -0.2 | 20 |
| 18 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 19 | Day'Ron Sharpe | BKN | +2.2 | +1.0 | +1.2 | 28 |
| 20 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 21 | Fred VanVleet | HOU | +2.1 | +2.1 | +0.0 | 28 |
| 22 | Ausar Thompson | DET | +2.1 | +0.8 | +1.3 | 30 |
| 23 | Bam Adebayo | MIA | +2.1 | +1.4 | +0.7 | 31 |
| 24 | Joel Embiid | PHI | +2.0 | +1.6 | +0.4 | 31 |
| 25 | Zach Edey | MEM | +2.0 | +0.4 | +1.6 | 21 |
| 26 | Dean Wade | PHI | +1.8 | +0.6 | +1.1 | 22 |
| 27 | Karl-Anthony Towns | NYK | +1.8 | +2.8 | -1.1 | 35 |
| 28 | De'Aaron Fox | SAS | +1.7 | +1.8 | -0.1 | 28 |
| 29 | Kevin Durant | HOU | +1.6 | +3.3 | -1.6 | 33 |
| 30 | Paul Reed | DET | +1.5 | +0.0 | +1.5 | 22 |

## Current model fit

- Fitted on 5764 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
