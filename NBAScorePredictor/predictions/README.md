# NBA score predictions

Updated Tue Dec 29, 2026 02:52 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 29

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | CHI @ ATL | CHI 114, ATL 119 | ATL 65% | CHI +185 / ATL -185<br>posted CHI +170 / ATL -204 | ATL -5.2 / ATL -5.5 (fav covers 51%) | 232.7 / 232.5 (over 50%) | 99–129 / 105–133 | 5% | CHI: Nic Claxton (day-to-day); Jalen Smith (out) (-1.2)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out); Corey Kispert (day-to-day) (+0.5) | no edge | no edge | no edge |
| 7:00 PM | ORL @ CHA | ORL 102, CHA 103 | CHA 54% | ORL +115 / CHA -115<br>posted ORL -103 / CHA -115 | CHA -1.1 / CHA -1.5 (fav covers 51%) | 204.7 / 204.5 (over 49%) | 88–116 / 89–117 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-0.4)<br>CHA: Naz Reid (day-to-day); Moussa Diabate (out); Coby White (out); Kon Knueppel (out) (-0.7) | no edge | no edge | no edge |
| 7:00 PM | LAC @ IND | LAC 109, IND 116 | IND 72% | LAC +250 / IND -250<br>posted LAC +226 / IND -277 | IND -7.5 / IND -7.5 (fav covers 51%) | 224.6 / 224.5 (over 50%) | 94–123 / 102–130 | 4% | LAC: Baba Miller (day-to-day); Jordan Miller (out); Darius Garland (day-to-day); Bradley Beal (out) (+0.0)<br>IND: Pascal Siakam (day-to-day); Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (-0.4) | no edge | no edge | no edge |
| 8:00 PM | MIA @ DAL | MIA 117, DAL 116 | MIA 54% | MIA -120 / DAL +120<br>posted MIA -117 / DAL -101 | MIA -1.4 / MIA -1.5 (fav covers 52%) | 232.7 / 232.5 (over 50%) | 102–132 / 101–131 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Dereck Lively II (out) (-3.0) | no edge | no edge | no edge |
| 8:00 PM | SAS @ MEM | SAS 111, MEM 107 | SAS 63% | SAS -165 / MEM +165<br>posted SAS -184 / MEM +154 | SAS -4.3 / SAS -4.5 (fav covers 51%) | 217.9 / 217.5 (over 50%) | 97–125 / 93–121 | 6% | SAS: Victor Wembanyama (day-to-day); De'Aaron Fox (out); Keldon Johnson (out) (-0.6)<br>MEM: Ty Jerome (out); Kris Murray (day-to-day) (-0.2) | no edge | no edge | no edge |
| 8:00 PM | MIL @ OKC | MIL 106, OKC 118 | OKC 82% | MIL +450 / OKC -450<br>posted MIL +439 / OKC -591 | OKC -12.1 / OKC -12.5 (fav covers 47%) | 224.2 / 224.5 (over 49%) | 91–121 / 104–132 | 3% | MIL: Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-0.9)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out); Jaylin Williams (out) (-0.8) | no edge | no edge | no edge |
| 10:00 PM | BKN @ POR | BKN 108, POR 114 | POR 69% | BKN +220 / POR -220<br>posted BKN +206 / POR -251 | POR -6.4 / POR -6.5 (fav covers 51%) | 221.4 / 221.5 (over 49%) | 93–122 / 100–128 | 4% | BKN: Nolan Traore (out) (+0.9)<br>POR: Donovan Clingan (day-to-day); Damian Lillard (out) (-0.8) | no edge | no edge | no edge |
| 10:00 PM | PHI @ SAC | PHI 118, SAC 110 | PHI 73% | PHI -270 / SAC +270<br>posted PHI -343 / SAC +275 | PHI -8.1 / PHI -8.5 (fav covers 49%) | 227.5 / 227.5 (over 49%) | 104–132 / 95–124 | 4% | PHI: LeBron James (day-to-day); Joel Embiid (day-to-day) (-0.5)<br>SAC: Keegan Murray (out); Leaky Black (out) (-0.4) | no edge | no edge | no edge |
| 10:30 PM | HOU @ LAL | HOU 114, LAL 112 | HOU 57% | HOU -130 / LAL +130<br>posted HOU -140 / LAL +118 | HOU -2.5 / HOU -2.5 (fav covers 51%) | 225.8 / 225.5 (over 49%) | 100–128 / 97–126 | 5% | LAL: Luka Doncic (day-to-day) (-0.4) | no edge | no edge | no edge |

## Wednesday, December 30

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NOP @ DET | NOP 107, DET 116 | DET 76% | NOP +320 / DET -320 | DET -9.3 | 223.1 | 92–122 / 102–130 | 4% | DET: Cade Cunningham (out); Jalen Duren (out); John Collins (day-to-day); Tolu Smith (day-to-day) (-1.1) | no line yet | no line yet | no line yet |
| 7:30 PM | WAS @ TOR | WAS 112, TOR 115 | TOR 59% | WAS +145 / TOR -145 | TOR -3 | 226.8 | 97–127 / 100–129 | 6% | WAS: Kyshawn George (day-to-day); Jamir Watkins (out); Will Riley (day-to-day); Justin Champagnie (out); Tristan Vukcevic (out) (+0.1)<br>TOR: Scottie Barnes (out); Kawhi Leonard (out) (-3.9) | no line yet | no line yet | no line yet |
| 8:00 PM | BOS @ CHI | BOS 119, CHI 106 | BOS 83% | BOS -505 / CHI +505 | BOS -13.1 | 224.8 | 105–133 / 91–121 | 4% | CHI: Nic Claxton (day-to-day); Jalen Smith (out) (-1.1) | no line yet | no line yet | no line yet |
| 9:00 PM | PHI @ PHX | PHI 109, PHX 113 | PHX 61% | PHI +160 / PHX -160 | PHX -3.7 | 222.6 | 95–124 / 99–127 | 5% | PHI: LeBron James (day-to-day); Joel Embiid (day-to-day) (-0.5)<br>PHX: Dillon Brooks (out); Mark Williams (out) (+0.3) | no line yet | no line yet | no line yet |
| 9:00 PM | NYK @ UTA | NYK 114, UTA 110 | NYK 62% | NYK -165 / UTA +165 | NYK -4 | 224.6 | 100–129 / 96–125 | 6% | NYK: Miles McBride (out) (+0.2)<br>UTA: Darryn Peterson (out); Jusuf Nurkic (day-to-day); Josh Green (out); Josh Okogie (day-to-day) (+0.0) | no line yet | no line yet | no line yet |
| 10:00 PM | HOU @ GSW | HOU 117, GSW 112 | HOU 66% | HOU -195 / GSW +195 | HOU -5.5 | 229.1 | 103–132 / 97–127 | 5% | GSW: Stephen Curry (out); Moses Moody (out); Jimmy Butler III (out); Draymond Green (out); Kristaps Porzingis (out); Al Horford (out); Will Richard (out) (-4.0) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 478 | 10.93 | 14.09 | 9.09 | 0.610 | 0.211 | 66.7% | 81.4% |
| Model only (before blending) | 478 | 11.07 | 14.14 | 9.20 | 0.620 | 0.216 | 66.7% | – |
| Elo | 478 | 11.40 | – | – | 0.650 | 0.228 | 62.3% | – |
| Final prediction, games with a line | 478 | 10.93 | 14.09 | 9.09 | 0.610 | 0.211 | 66.7% | 81.4% |
| Model only, games with a line | 478 | 11.07 | 14.14 | 9.20 | 0.620 | 0.216 | 66.7% | – |
| Betting line | 478 | 10.93 | 14.09 | 9.09 | 0.608 | 0.211 | 66.7% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 3.8%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 2 | 2-0-0 | 2.2 | +1.92 | +87.2% | +3.9% |
| Moneyline | 21 | 5-16-0 | 8.3 | -1.21 | -14.6% | +6.2% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, December 27

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| OKC @ HOU | 100–118 | 119–102 | 10% | HOU -17.3 / HOU -17.5 | no |
| WAS @ CLE | 109–119 | 104–123 | 78% | CLE -10.5 / CLE -10.5 | yes |
| CHA @ MIA | 103–113 | 129–123 | 22% | MIA -10.1 / MIA -10.5 | no |
| BKN @ NYK | 101–111 | 106–115 | 79% | NYK -10.4 / NYK -10.5 | yes |
| MIL @ ORL | 107–115 | 92–113 | 73% | ORL -8 / ORL -8.5 | yes |
| UTA @ SAC | 119–116 | 122–117 | 59% | UTA -3.2 / UTA -3.5 | yes |
| POR @ DET | 109–111 | 97–104 | 56% | DET -2 / DET -1.5 | yes |
| ATL @ SAS | 107–111 | 96–132 | 62% | SAS -3.9 / SAS -3.5 | no |
| IND @ DEN | 110–121 | 102–125 | 79% | DEN -11.2 / DEN -11.5 | yes |
| MIN @ GSW | 116–114 | 104–105 | 45% | MIN -2.1 / MIN -1.5 | yes |
| PHI @ LAC | 115–105 | 119–117 | 78% | PHI -10.1 / PHI -11.5 | yes |
| MEM @ LAL | 111–113 | 98–110 | 56% | LAL -2 / LAL -1.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +8.6 | +8.6 | +2.5 | +6.1 | 99.3 | +0.0 | 1706 |
| 2 | HOU | +6.6 | +6.6 | +4.2 | +2.4 | 100.3 | +0.0 | 1637 |
| 3 | SAS | +6.6 | +6.5 | +1.2 | +5.3 | 98.9 | -0.6 | 1723 |
| 4 | NYK | +3.5 | +3.4 | +0.5 | +3.0 | 96.2 | +0.2 | 1573 |
| 5 | DET | +3.4 | +3.3 | +1.8 | +1.6 | 96.7 | -1.1 | 1596 |
| 6 | LAL | +3.1 | +3.1 | +2.4 | +0.6 | 99.7 | -0.4 | 1593 |
| 7 | MIN | +2.7 | +2.8 | +0.8 | +1.9 | 102.8 | +0.5 | 1584 |
| 8 | DEN | +2.0 | +2.1 | +1.7 | +0.3 | 103.0 | +1.8 | 1592 |
| 9 | CLE | +2.0 | +2.0 | +2.8 | -0.8 | 100.2 | +0.2 | 1516 |
| 10 | OKC | +2.0 | +1.9 | +0.2 | +1.8 | 97.3 | -0.8 | 1611 |
| 11 | DAL | +1.0 | +1.0 | +1.3 | -0.3 | 97.9 | -2.9 | 1535 |
| 12 | GSW | +1.0 | +1.0 | +0.6 | +0.4 | 100.5 | -4.0 | 1461 |
| 13 | ORL | +0.8 | +0.8 | -1.1 | +2.0 | 96.7 | -0.4 | 1533 |
| 14 | MIA | +0.8 | +0.9 | +1.6 | -0.7 | 104.1 | +0.0 | 1517 |
| 15 | POR | +0.8 | +0.9 | -0.9 | +1.8 | 104.0 | -0.8 | 1508 |
| 16 | MEM | +0.5 | +0.5 | +0.4 | +0.2 | 98.9 | -0.2 | 1534 |
| 17 | PHI | +0.5 | +0.5 | +0.6 | -0.1 | 98.2 | -0.5 | 1530 |
| 18 | IND | +0.0 | +0.0 | +0.6 | -0.6 | 100.3 | -0.4 | 1496 |
| 19 | TOR | -0.1 | -0.1 | +0.0 | -0.1 | 99.1 | -3.8 | 1464 |
| 20 | PHX | -0.4 | -0.4 | +0.7 | -1.1 | 96.4 | +0.3 | 1497 |
| 21 | CHA | -1.8 | -1.6 | -0.8 | -1.0 | 91.2 | -0.7 | 1513 |
| 22 | ATL | -2.1 | -2.2 | -1.7 | -0.5 | 101.5 | +0.5 | 1563 |
| 23 | UTA | -2.3 | -2.4 | -0.7 | -1.6 | 103.5 | +0.0 | 1378 |
| 24 | CHI | -2.9 | -3.0 | -1.4 | -1.5 | 103.5 | -1.2 | 1468 |
| 25 | NOP | -5.0 | -5.1 | -1.8 | -3.2 | 101.8 | +0.0 | 1328 |
| 26 | BKN | -5.1 | -5.0 | -2.4 | -2.7 | 97.2 | +0.9 | 1394 |
| 27 | WAS | -5.2 | -5.3 | -2.7 | -2.5 | 102.1 | +0.1 | 1350 |
| 28 | LAC | -6.3 | -6.4 | -3.7 | -2.6 | 101.7 | +0.0 | 1363 |
| 29 | MIL | -7.0 | -7.1 | -3.0 | -4.0 | 101.9 | -0.9 | 1305 |
| 30 | SAC | -7.9 | -8.0 | -3.8 | -4.1 | 101.9 | -0.4 | 1283 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.0 | +1.8 | +6.1 | 34 |
| 2 | Nikola Jokic | DEN | +5.0 | +4.3 | +0.6 | 32 |
| 3 | Shai Gilgeous-Alexander | OKC | +4.9 | +5.3 | -0.5 | 36 |
| 4 | Alex Caruso | OKC | +4.8 | +0.3 | +4.5 | 24 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.7 | +0.9 | 30 |
| 6 | Luka Doncic | LAL | +4.5 | +5.3 | -0.8 | 32 |
| 7 | Giannis Antetokounmpo | MIA | +4.2 | +3.9 | +0.3 | 31 |
| 8 | Derrick White | BOS | +3.7 | +1.0 | +2.7 | 30 |
| 9 | Dyson Daniels | ATL | +3.7 | +0.4 | +3.3 | 31 |
| 10 | Stephen Curry | GSW | +3.5 | +5.0 | -1.5 | 31 |
| 11 | Kyrie Irving | DAL | +3.2 | +3.2 | +0.0 | 28 |
| 12 | Paul George | BOS | +2.8 | +1.2 | +1.6 | 31 |
| 13 | Pascal Siakam | IND | +2.4 | +1.9 | +0.5 | 32 |
| 14 | Franz Wagner | ORL | +2.4 | +1.2 | +1.2 | 30 |
| 15 | Neemias Queta | BOS | +2.4 | +0.5 | +1.9 | 25 |
| 16 | Damian Lillard | POR | +2.3 | +2.5 | -0.2 | 20 |
| 17 | LaMelo Ball | MIN | +2.2 | +3.5 | -1.2 | 32 |
| 18 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 19 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 20 | Day'Ron Sharpe | BKN | +2.2 | +1.0 | +1.2 | 28 |
| 21 | Fred VanVleet | HOU | +2.2 | +2.1 | +0.0 | 28 |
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

- Fitted on 5760 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
