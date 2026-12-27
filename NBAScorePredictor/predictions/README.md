# NBA score predictions

Updated Sun Dec 27, 2026 01:49 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Sunday, December 27

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:30 PM | OKC @ HOU | OKC 101, HOU 117 | HOU 88% | OKC +715 / HOU -715<br>posted OKC +620 / HOU -920 | HOU -15.5 / HOU -15.5 (fav covers 48%) | 218.2 / 218.5 (over 48%) | 87–116 / 103–131 | 3% | OKC: Shai Gilgeous-Alexander (out); Isaiah Hartenstein (out); Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (out) (-8.2)<br>HOU: Jabari Smith Jr. (day-to-day) (+0.1) | no edge | no edge | no edge |
| 6:00 PM | WAS @ CLE | WAS 109, CLE 120 | CLE 80% | WAS +410 / CLE -410<br>posted WAS +389 / CLE -511 | CLE -11.3 / CLE -11.5 (fav covers 48%) | 228.6 / 228.5 (over 49%) | 94–124 / 106–134 | 4% | WAS: Kyshawn George (day-to-day); Anthony Davis (day-to-day); Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (-0.8) | no edge | no edge | no edge |
| 6:00 PM | CHA @ MIA | CHA 105, MIA 114 | MIA 76% | CHA +310 / MIA -310<br>posted CHA +311 / MIA -393 | MIA -8.9 / MIA -9.5 (fav covers 48%) | 218.3 / 218.5 (over 49%) | 90–119 / 100–127 | 4% | CHA: Moussa Diabate (day-to-day); Grayson Allen (day-to-day); Coby White (day-to-day); Kon Knueppel (out) (-0.2) | no edge | no edge | no edge |
| 6:00 PM | BKN @ NYK | BKN 101, NYK 112 | NYK 81% | BKN +415 / NYK -415<br>posted BKN +396 / NYK -522 | NYK -11.3 / NYK -11.5 (fav covers 48%) | 213.3 / 213.5 (over 49%) | 87–115 / 98–126 | 4% | BKN: Nolan Traore (out) (+0.8)<br>NYK: Landry Shamet (out); Miles McBride (out) (-0.5) | no edge | no edge | no edge |
| 6:00 PM | MIL @ ORL | MIL 107, ORL 114 | ORL 71% | MIL +245 / ORL -245<br>posted MIL +250 / ORL -309 | ORL -7.2 / ORL -7.5 (fav covers 49%) | 220.4 / 220.5 (over 49%) | 92–121 / 100–128 | 5% | MIL: Kel'el Ware (day-to-day); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Ousmane Dieng (out); Myles Turner (out); Caris LeVert (out) (-0.5)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out); Kevin Porter Jr. (day-to-day) (-1.0) | no edge | no edge | no edge |
| 6:00 PM | UTA @ SAC | UTA 118, SAC 116 | UTA 57% | UTA -130 / SAC +130<br>posted UTA -142 / SAC +119 | UTA -2.4 / UTA -2.5 (fav covers 51%) | 234.5 / 234.5 (over 49%) | 104–133 / 101–131 | 5% | UTA: Darryn Peterson (out); Jusuf Nurkic (out); Josh Green (out) (-0.5)<br>SAC: Keegan Murray (out); Leaky Black (out) (-0.5) | no edge | no edge | no edge |
| 7:00 PM | POR @ DET | POR 107, DET 110 | DET 60% | POR +150 / DET -150<br>posted POR +127 / DET -151 | DET -3.4 / DET -3.5 (fav covers 51%) | 217.6 / 217.5 (over 50%) | 93–122 / 97–125 | 5% | POR: Damian Lillard (out) (-0.6)<br>DET: Cade Cunningham (out); John Collins (day-to-day); Jalen Duren (out) (-1.3) | no edge | no edge | no edge |
| 7:00 PM | ATL @ SAS | ATL 107, SAS 113 | SAS 68% | ATL +215 / SAS -215<br>posted ATL +196 / SAS -237 | SAS -6.2 / SAS -5.5 (fav covers 54%) | 219.7 / 219.5 (over 49%) | 92–121 / 99–127 | 5% | ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+1.0)<br>SAS: Victor Wembanyama (day-to-day); De'Aaron Fox (out); Keldon Johnson (out) (-0.7) | no edge | no edge | no edge |
| 8:00 PM | IND @ DEN | IND 112, DEN 121 | DEN 75% | IND +305 / DEN -305<br>posted IND +318 / DEN -404 | DEN -9.2 / DEN -9.5 (fav covers 49%) | 232.2 / 232.5 (over 49%) | 97–126 / 106–135 | 4% | IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (+0.3)<br>DEN: Rui Hachimura (day-to-day); Trevon Brazile (out); DeMar DeRozan (out) (+2.9) | no edge | no edge | no edge |
| 8:30 PM | MIN @ GSW | MIN 114, GSW 112 | MIN 56% | MIN -130 / GSW +130<br>posted MIN -123 / GSW +104 | MIN -2 / MIN -1.5 (fav covers 54%) | 226.7 / 226.5 (over 49%) | 100–129 / 98–127 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (day-to-day); Terrence Shannon Jr. (out); Bones Hyland (out); Donte DiVincenzo (out); Joan Beringer (out); Jaylen Clark (out) (+0.5)<br>GSW: Stephen Curry (day-to-day); Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out) (-2.5) | no edge | no edge | no edge |
| 9:00 PM | PHI @ LAC | PHI 115, LAC 107 | PHI 73% | PHI -270 / LAC +270<br>posted PHI -348 / LAC +279 | PHI -8.1 / PHI -8.5 (fav covers 49%) | 221.6 / 221.5 (over 49%) | 101–129 / 92–121 | 4% | PHI: Joel Embiid (out) (-1.7)<br>LAC: Jordan Miller (out); Darius Garland (day-to-day); Bradley Beal (out) (-0.4) | no edge | no edge | no edge |
| 9:00 PM | MEM @ LAL | MEM 109, LAL 112 | LAL 60% | MEM +145 / LAL -145<br>posted MEM +111 / LAL -131 | LAL -3 / LAL -2.5 (fav covers 54%) | 221.7 / 221.5 (over 50%) | 95–124 / 98–127 | 5% | MEM: Ty Jerome (out) (+0.0)<br>LAL: Luka Doncic (day-to-day) (-0.7) | no edge | no edge | no edge |

## Monday, December 28

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | NOP @ TOR | NOP 113, TOR 116 | TOR 61% | NOP +155 / TOR -155 | TOR -3.5 | 228.8 | 98–128 / 101–131 | 5% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jamison Battle (day-to-day) (-3.9) | no line yet | no line yet | no line yet |
| 8:00 PM | CLE @ BOS | CLE 107, BOS 118 | BOS 79% | CLE +375 / BOS -375 | BOS -10.7 | 224.3 | 92–121 / 103–132 | 4% | – | no line yet | no line yet | no line yet |
| 9:00 PM | GSW @ PHX | GSW 110, PHX 115 | PHX 66% | GSW +195 / PHX -195 | PHX -5.5 | 225.1 | 95–124 / 101–130 | 5% | GSW: Stephen Curry (day-to-day); Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out) (-2.4)<br>PHX: Dillon Brooks (out); Mark Williams (out) (+0.3) | no line yet | no line yet | no line yet |
| 10:30 PM | MIN @ DEN | MIN 114, DEN 117 | DEN 58% | MIN +135 / DEN -135 | DEN -2.5 | 231.4 | 99–129 / 102–132 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (day-to-day); Terrence Shannon Jr. (out); Bones Hyland (out); Donte DiVincenzo (out); Joan Beringer (out); Jaylen Clark (out) (+0.5)<br>DEN: Rui Hachimura (day-to-day); Trevon Brazile (out); DeMar DeRozan (out) (+3.0) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 458 | 10.96 | 14.21 | 9.14 | 0.608 | 0.211 | 66.4% | 81.2% |
| Model only (before blending) | 458 | 11.13 | 14.29 | 9.26 | 0.618 | 0.215 | 66.6% | – |
| Elo | 458 | 11.49 | – | – | 0.653 | 0.230 | 61.8% | – |
| Final prediction, games with a line | 458 | 10.96 | 14.21 | 9.14 | 0.608 | 0.211 | 66.4% | 81.2% |
| Model only, games with a line | 458 | 11.13 | 14.29 | 9.26 | 0.618 | 0.215 | 66.6% | – |
| Betting line | 458 | 10.96 | 14.22 | 9.15 | 0.606 | 0.210 | 66.4% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 3.9%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 20 | 5-15-0 | 7.6 | -0.55 | -7.1% | +5.8% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Friday, December 25

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| SAS @ NYK | 109–105 | 93–91 | 65% | SAS -4.7 / SAS -5.5 | no |
| MIA @ BOS | 110–117 | 85–131 | 69% | BOS -6.8 / BOS -6.5 | no |
| PHI @ LAL | 109–111 | 126–104 | 44% | LAL -2 / LAL -1.5 | no |
| OKC @ MIN | 109–114 | 114–107 | 36% | MIN -4.7 / MIN -4.5 | yes |
| DEN @ GSW | 120–117 | 116–108 | 60% | DEN -3.2 / DEN -3.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +8.6 | +8.5 | +2.5 | +6.0 | 99.5 | +0.0 | 1706 |
| 2 | HOU | +7.2 | +7.2 | +4.3 | +2.8 | 100.4 | +0.1 | 1660 |
| 3 | SAS | +6.8 | +6.8 | +1.3 | +5.5 | 99.1 | -0.7 | 1714 |
| 4 | MIN | +3.6 | +3.7 | +1.4 | +2.2 | 102.1 | +0.5 | 1589 |
| 5 | NYK | +3.2 | +3.1 | +0.3 | +3.0 | 96.2 | -0.5 | 1569 |
| 6 | DET | +3.2 | +3.1 | +1.9 | +1.3 | 96.6 | -1.2 | 1583 |
| 7 | LAL | +2.8 | +2.9 | +2.4 | +0.4 | 100.5 | -0.7 | 1585 |
| 8 | OKC | +2.7 | +2.6 | +0.6 | +2.1 | 97.1 | -8.1 | 1588 |
| 9 | DEN | +1.8 | +1.9 | +1.9 | -0.1 | 103.3 | +3.0 | 1582 |
| 10 | CLE | +1.6 | +1.6 | +2.7 | -1.1 | 99.7 | +0.2 | 1510 |
| 11 | POR | +1.1 | +1.1 | -0.6 | +1.7 | 102.1 | -0.7 | 1528 |
| 12 | IND | +1.1 | +1.1 | +1.5 | -0.4 | 100.8 | +0.3 | 1501 |
| 13 | ORL | +0.8 | +0.8 | -0.6 | +1.4 | 97.2 | -1.0 | 1522 |
| 14 | GSW | +0.5 | +0.5 | +0.5 | +0.0 | 99.9 | -2.5 | 1456 |
| 15 | MEM | +0.4 | +0.4 | +0.5 | -0.1 | 99.0 | +0.0 | 1529 |
| 16 | PHI | +0.4 | +0.4 | +0.5 | -0.1 | 97.5 | -1.7 | 1527 |
| 17 | MIA | +0.4 | +0.4 | +0.8 | -0.4 | 104.8 | +0.0 | 1528 |
| 18 | DAL | +0.3 | +0.3 | +0.7 | -0.4 | 99.2 | -3.2 | 1529 |
| 19 | TOR | -0.3 | -0.3 | +0.3 | -0.6 | 98.9 | -3.8 | 1470 |
| 20 | PHX | -0.5 | -0.5 | +0.3 | -0.8 | 97.5 | +0.3 | 1503 |
| 21 | ATL | -1.3 | -1.3 | -1.4 | +0.1 | 102.1 | +1.0 | 1583 |
| 22 | UTA | -2.2 | -2.3 | -1.0 | -1.3 | 104.4 | -0.5 | 1377 |
| 23 | CHA | -2.4 | -2.2 | -1.6 | -0.8 | 92.2 | -0.2 | 1492 |
| 24 | CHI | -3.3 | -3.4 | -1.5 | -1.8 | 103.8 | -1.1 | 1477 |
| 25 | WAS | -4.7 | -4.7 | -2.3 | -2.5 | 100.1 | -0.8 | 1341 |
| 26 | BKN | -5.4 | -5.3 | -2.8 | -2.6 | 97.8 | +0.8 | 1394 |
| 27 | NOP | -5.7 | -5.8 | -2.3 | -3.4 | 102.3 | +0.0 | 1331 |
| 28 | LAC | -6.3 | -6.4 | -3.6 | -2.7 | 100.6 | -0.4 | 1380 |
| 29 | MIL | -6.4 | -6.5 | -2.7 | -3.7 | 102.7 | -0.5 | 1309 |
| 30 | SAC | -8.0 | -8.2 | -4.1 | -3.9 | 102.5 | -0.5 | 1290 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.2 | +2.0 | +6.2 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.5 | -0.3 | 36 |
| 3 | Nikola Jokic | DEN | +4.9 | +4.3 | +0.6 | 34 |
| 4 | Alex Caruso | OKC | +4.9 | +0.4 | +4.5 | 24 |
| 5 | Luka Doncic | LAL | +4.7 | +5.4 | -0.7 | 32 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.7 | +1.0 | 30 |
| 7 | Giannis Antetokounmpo | MIA | +4.4 | +3.8 | +0.6 | 29 |
| 8 | Dyson Daniels | ATL | +3.8 | +0.5 | +3.3 | 32 |
| 9 | Derrick White | BOS | +3.7 | +1.0 | +2.7 | 30 |
| 10 | Kyrie Irving | DAL | +3.2 | +3.2 | +0.0 | 28 |
| 11 | Stephen Curry | GSW | +3.2 | +4.9 | -1.8 | 31 |
| 12 | Paul George | BOS | +2.8 | +1.2 | +1.6 | 31 |
| 13 | Franz Wagner | ORL | +2.5 | +1.1 | +1.4 | 30 |
| 14 | Neemias Queta | BOS | +2.4 | +0.5 | +1.9 | 25 |
| 15 | Fred VanVleet | HOU | +2.4 | +2.1 | +0.2 | 26 |
| 16 | Pascal Siakam | IND | +2.3 | +1.8 | +0.5 | 31 |
| 17 | Joel Embiid | PHI | +2.2 | +1.6 | +0.7 | 31 |
| 18 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 19 | Ausar Thompson | DET | +2.2 | +0.9 | +1.3 | 28 |
| 20 | Day'Ron Sharpe | BKN | +2.2 | +0.8 | +1.4 | 27 |
| 21 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 22 | LaMelo Ball | MIN | +2.1 | +3.6 | -1.4 | 34 |
| 23 | Damian Lillard | POR | +2.1 | +2.3 | -0.2 | 20 |
| 24 | Zach Edey | MEM | +2.0 | +0.5 | +1.5 | 21 |
| 25 | Bam Adebayo | MIA | +2.0 | +1.3 | +0.8 | 29 |
| 26 | De'Aaron Fox | SAS | +1.9 | +1.9 | +0.0 | 28 |
| 27 | Kevin Durant | HOU | +1.8 | +3.3 | -1.5 | 32 |
| 28 | Karl-Anthony Towns | NYK | +1.8 | +2.8 | -1.0 | 35 |
| 29 | Dean Wade | PHI | +1.8 | +0.6 | +1.2 | 23 |
| 30 | Jrue Holiday | POR | +1.6 | +0.6 | +1.0 | 32 |

## Current model fit

- Fitted on 5740 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.12 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
