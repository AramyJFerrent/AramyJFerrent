# NBA score predictions

Updated Sun Dec 27, 2026 01:33 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Sunday, December 27

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:30 PM | OKC @ HOU | OKC 100, HOU 118 | HOU 90% | OKC +905 / HOU -905<br>posted OKC +800 / HOU -1320 | HOU -17.3 / HOU -17.5 (fav covers 48%) | 218.0 / 218.5 (over 48%) | 86–115 / 104–131 | 2% | OKC: Shai Gilgeous-Alexander (out); Isaiah Hartenstein (out); Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (out) (-8.2)<br>HOU: Jabari Smith Jr. (day-to-day) (+0.1) | no edge | no edge | no edge |
| 6:00 PM | WAS @ CLE | WAS 110, CLE 119 | CLE 76% | WAS +320 / CLE -320<br>posted WAS +313 / CLE -397 | CLE -9.5 / CLE -9.5 (fav covers 49%) | 228.7 / 228.5 (over 49%) | 95–124 / 105–133 | 4% | WAS: Kyshawn George (out); Will Riley (day-to-day); Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (-0.1) | no edge | no edge | no edge |
| 6:00 PM | CHA @ MIA | CHA 103, MIA 113 | MIA 78% | CHA +355 / MIA -355<br>posted CHA +341 / MIA -438 | MIA -10 / MIA -10.5 (fav covers 47%) | 216.5 / 216.5 (over 49%) | 89–117 / 100–127 | 4% | CHA: Naz Reid (out); Moussa Diabate (out); Coby White (out); Kon Knueppel (out) (-2.1) | no edge | no edge | no edge |
| 6:00 PM | BKN @ NYK | BKN 101, NYK 111 | NYK 79% | BKN +365 / NYK -365<br>posted BKN +343 / NYK -441 | NYK -10.3 / NYK -10.5 (fav covers 49%) | 212.3 / 212.5 (over 49%) | 87–115 / 97–125 | 4% | BKN: Nolan Traore (out) (+0.9)<br>NYK: Landry Shamet (out); Miles McBride (out) (-0.5) | no edge | no edge | no edge |
| 6:00 PM | MIL @ ORL | MIL 107, ORL 115 | ORL 73% | MIL +270 / ORL -270<br>posted MIL +272 / ORL -339 | ORL -7.9 / ORL -8.5 (fav covers 48%) | 221.5 / 221.5 (over 49%) | 92–121 / 101–129 | 5% | MIL: Jaime Jaquez Jr. (out); Kyle Kuzma (out); Ousmane Dieng (out); Myles Turner (out) (-0.1)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out); Kevin Porter Jr. (day-to-day) (-0.8) | no edge | no edge | no edge |
| 6:00 PM | UTA @ SAC | UTA 118, SAC 116 | UTA 57% | UTA -130 / SAC +130<br>posted UTA -142 / SAC +120 | UTA -2.4 / UTA -2.5 (fav covers 51%) | 234.5 / 234.5 (over 49%) | 104–133 / 101–131 | 5% | UTA: Darryn Peterson (out); Jusuf Nurkic (out); Josh Green (out) (-0.5)<br>SAC: Keegan Murray (out); Leaky Black (out) (-0.5) | no edge | no edge | no edge |
| 7:00 PM | POR @ DET | POR 108, DET 110 | DET 56% | POR +125 / DET -125<br>posted POR +105 / DET -124 | DET -1.9 / DET -1.5 (fav covers 53%) | 218.7 / 218.5 (over 50%) | 94–123 / 96–124 | 5% | POR: Damian Lillard (out); Robert Williams III (out) (-1.1)<br>DET: Cade Cunningham (out); Jalen Duren (out); John Collins (day-to-day) (-1.3) | no edge | no edge | no edge |
| 7:00 PM | ATL @ SAS | ATL 109, SAS 113 | SAS 64% | ATL +180 / SAS -180<br>posted ATL +160 / SAS -191 | SAS -4.7 / SAS -4.5 (fav covers 52%) | 221.8 / 221.5 (over 49%) | 94–123 / 99–127 | 6% | ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+0.9)<br>SAS: Victor Wembanyama (out); De'Aaron Fox (out); Keldon Johnson (out) (-4.6) | no edge | no edge | no edge |
| 8:00 PM | IND @ DEN | IND 112, DEN 122 | DEN 77% | IND +330 / DEN -330<br>posted IND +342 / DEN -440 | DEN -9.9 / DEN -10.5 (fav covers 48%) | 233.2 / 233.5 (over 49%) | 97–127 / 107–136 | 4% | IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (+0.3)<br>DEN: Rui Hachimura (day-to-day); Trevon Brazile (out); DeMar DeRozan (out) (+2.9) | no edge | no edge | no edge |
| 8:30 PM | MIN @ GSW | MIN 116, GSW 114 | MIN 56% | MIN -130 / GSW +130<br>posted MIN -115 / GSW -103 | MIN -2 / MIN -1.5 (fav covers 54%) | 230.6 / 230.5 (over 49%) | 102–131 / 100–129 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (day-to-day); Terrence Shannon Jr. (out); Bones Hyland (out); Donte DiVincenzo (out); Joan Beringer (out); Jaylen Clark (out) (+0.5)<br>GSW: Stephen Curry (day-to-day); Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out) (-2.5) | no edge | no edge | no edge |
| 9:00 PM | PHI @ LAC | PHI 115, LAC 106 | PHI 75% | PHI -300 / LAC +300<br>posted PHI -394 / LAC +311 | PHI -8.9 / PHI -9.5 (fav covers 48%) | 220.6 / 220.5 (over 50%) | 101–129 / 92–120 | 5% | PHI: Joel Embiid (out) (-1.8)<br>LAC: Jordan Miller (out); Darius Garland (day-to-day); Bradley Beal (out) (-0.4) | no edge | LAC ML (+311): EV +3.9%, 25%, stake 0.3u | no edge |
| 9:00 PM | MEM @ LAL | MEM 109, LAL 112 | LAL 59% | MEM +145 / LAL -145<br>posted MEM +111 / LAL -131 | LAL -3 / LAL -2.5 (fav covers 54%) | 221.7 / 221.5 (over 50%) | 95–124 / 98–127 | 5% | MEM: Ty Jerome (out) (+0.0)<br>LAL: Luka Doncic (day-to-day) (-0.7) | no edge | no edge | no edge |

## Monday, December 28

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | NOP @ TOR | NOP 112, TOR 115 | TOR 59% | NOP +145 / TOR -145 | TOR -3.1 | 227.5 | 98–127 / 100–130 | 6% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jamison Battle (day-to-day) (-3.9) | no line yet | no line yet | no line yet |
| 8:00 PM | CLE @ BOS | CLE 107, BOS 117 | BOS 79% | CLE +375 / BOS -375 | BOS -10.7 | 224.1 | 92–121 / 103–132 | 4% | – | no line yet | no line yet | no line yet |
| 9:00 PM | GSW @ PHX | GSW 110, PHX 115 | PHX 66% | GSW +195 / PHX -195 | PHX -5.5 | 224.5 | 95–124 / 101–129 | 6% | GSW: Stephen Curry (day-to-day); Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out) (-2.4)<br>PHX: Dillon Brooks (out); Mark Williams (out) (+0.3) | no line yet | no line yet | no line yet |
| 10:30 PM | MIN @ DEN | MIN 114, DEN 117 | DEN 58% | MIN +140 / DEN -140 | DEN -2.6 | 231.3 | 99–129 / 102–132 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (day-to-day); Terrence Shannon Jr. (out); Bones Hyland (out); Donte DiVincenzo (out); Joan Beringer (out); Jaylen Clark (out) (+0.5)<br>DEN: Rui Hachimura (day-to-day); Trevon Brazile (out); DeMar DeRozan (out) (+3.0) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 466 | 10.90 | 14.12 | 9.09 | 0.609 | 0.211 | 66.5% | 81.3% |
| Model only (before blending) | 466 | 11.06 | 14.19 | 9.21 | 0.619 | 0.216 | 66.5% | – |
| Elo | 466 | 11.44 | – | – | 0.653 | 0.230 | 62.0% | – |
| Final prediction, games with a line | 466 | 10.90 | 14.12 | 9.09 | 0.609 | 0.211 | 66.5% | 81.3% |
| Model only, games with a line | 466 | 11.06 | 14.19 | 9.21 | 0.619 | 0.216 | 66.5% | – |
| Betting line | 466 | 10.89 | 14.12 | 9.08 | 0.607 | 0.210 | 66.5% | – |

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

### Results, Saturday, December 26

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| POR @ WAS | 114–109 | 113–123 | 35% | POR -5.3 / POR -5.5 | yes |
| CHA @ ATL | 103–109 | 111–107 | 34% | ATL -5.4 / ATL -5.5 | yes |
| IND @ UTA | 118–115 | 118–114 | 57% | IND -2.3 / IND -2.5 | yes |
| NOP @ BKN | 111–113 | 110–113 | 55% | BKN -1.7 / BKN -1.5 | yes |
| TOR @ ORL | 106–110 | 84–94 | 62% | ORL -4.1 / ORL -3.5 | no |
| DET @ CHI | 115–111 | 115–106 | 62% | DET -4.3 / DET -4.5 | yes |
| PHX @ DAL | 109–111 | 109–117 | 56% | DAL -2 / DAL -2.5 | yes |
| MEM @ LAC | 115–107 | 122–100 | 74% | MEM -8.5 / MEM -9.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +8.5 | +8.5 | +2.5 | +6.0 | 99.3 | +0.0 | 1706 |
| 2 | HOU | +7.1 | +7.1 | +4.3 | +2.8 | 100.4 | +0.1 | 1660 |
| 3 | SAS | +6.7 | +6.7 | +1.2 | +5.5 | 99.1 | -4.5 | 1714 |
| 4 | MIN | +3.5 | +3.6 | +1.4 | +2.2 | 102.1 | +0.5 | 1589 |
| 5 | DET | +3.3 | +3.2 | +2.0 | +1.3 | 96.3 | -1.3 | 1591 |
| 6 | NYK | +3.2 | +3.1 | +0.3 | +2.9 | 96.1 | -0.5 | 1569 |
| 7 | LAL | +2.7 | +2.8 | +2.3 | +0.4 | 100.5 | -0.7 | 1585 |
| 8 | OKC | +2.6 | +2.6 | +0.5 | +2.1 | 97.3 | -8.1 | 1588 |
| 9 | DEN | +1.7 | +1.8 | +1.8 | -0.1 | 103.3 | +3.0 | 1582 |
| 10 | CLE | +1.6 | +1.6 | +2.7 | -1.1 | 99.6 | +0.2 | 1510 |
| 11 | IND | +1.3 | +1.3 | +1.6 | -0.3 | 100.5 | +0.3 | 1506 |
| 12 | DAL | +0.9 | +0.9 | +1.3 | -0.4 | 97.8 | -3.0 | 1535 |
| 13 | POR | +0.8 | +0.8 | -0.7 | +1.5 | 103.7 | -1.1 | 1512 |
| 14 | ORL | +0.7 | +0.6 | -1.1 | +1.8 | 97.5 | -0.8 | 1528 |
| 15 | MEM | +0.5 | +0.5 | +0.4 | +0.0 | 99.6 | +0.0 | 1542 |
| 16 | GSW | +0.4 | +0.4 | +0.5 | -0.1 | 100.0 | -2.5 | 1456 |
| 17 | PHI | +0.4 | +0.3 | +0.4 | -0.1 | 97.6 | -1.7 | 1527 |
| 18 | MIA | +0.4 | +0.4 | +0.8 | -0.4 | 104.7 | +0.0 | 1528 |
| 19 | TOR | -0.2 | -0.2 | +0.0 | -0.2 | 98.9 | -3.8 | 1464 |
| 20 | PHX | -0.5 | -0.5 | +0.6 | -1.2 | 96.2 | +0.3 | 1497 |
| 21 | ATL | -1.4 | -1.5 | -1.4 | +0.0 | 101.8 | +0.9 | 1572 |
| 22 | CHA | -2.2 | -2.0 | -1.4 | -0.8 | 91.6 | -2.0 | 1503 |
| 23 | UTA | -2.5 | -2.6 | -1.1 | -1.4 | 104.3 | -0.5 | 1371 |
| 24 | CHI | -3.0 | -3.1 | -1.4 | -1.6 | 103.5 | -1.0 | 1468 |
| 25 | WAS | -5.0 | -5.1 | -2.4 | -2.6 | 101.6 | -0.1 | 1356 |
| 26 | BKN | -5.0 | -4.9 | -2.4 | -2.6 | 97.1 | +0.9 | 1397 |
| 27 | NOP | -5.2 | -5.3 | -1.9 | -3.3 | 101.6 | +0.0 | 1328 |
| 28 | MIL | -6.4 | -6.6 | -2.7 | -3.7 | 102.8 | -0.1 | 1309 |
| 29 | LAC | -6.7 | -6.8 | -3.9 | -2.7 | 101.4 | -0.5 | 1367 |
| 30 | SAC | -8.1 | -8.3 | -4.1 | -4.0 | 102.7 | -0.5 | 1290 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.2 | +2.0 | +6.2 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.5 | -0.3 | 36 |
| 3 | Nikola Jokic | DEN | +4.9 | +4.3 | +0.6 | 34 |
| 4 | Alex Caruso | OKC | +4.9 | +0.4 | +4.5 | 24 |
| 5 | Luka Doncic | LAL | +4.7 | +5.4 | -0.7 | 32 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.7 | +0.9 | 30 |
| 7 | Giannis Antetokounmpo | MIA | +4.4 | +3.8 | +0.6 | 29 |
| 8 | Derrick White | BOS | +3.7 | +1.0 | +2.7 | 30 |
| 9 | Dyson Daniels | ATL | +3.6 | +0.4 | +3.3 | 33 |
| 10 | Stephen Curry | GSW | +3.2 | +4.9 | -1.8 | 31 |
| 11 | Kyrie Irving | DAL | +3.2 | +3.1 | +0.0 | 28 |
| 12 | Paul George | BOS | +2.8 | +1.2 | +1.6 | 31 |
| 13 | Franz Wagner | ORL | +2.5 | +1.2 | +1.3 | 30 |
| 14 | Neemias Queta | BOS | +2.4 | +0.5 | +1.9 | 25 |
| 15 | Fred VanVleet | HOU | +2.4 | +2.1 | +0.2 | 26 |
| 16 | Pascal Siakam | IND | +2.4 | +1.9 | +0.5 | 32 |
| 17 | Day'Ron Sharpe | BKN | +2.3 | +0.9 | +1.4 | 28 |
| 18 | Joel Embiid | PHI | +2.3 | +1.6 | +0.7 | 31 |
| 19 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 20 | Damian Lillard | POR | +2.2 | +2.4 | -0.2 | 20 |
| 21 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 22 | LaMelo Ball | MIN | +2.1 | +3.6 | -1.4 | 34 |
| 23 | Bam Adebayo | MIA | +2.0 | +1.3 | +0.8 | 29 |
| 24 | Ausar Thompson | DET | +2.0 | +0.9 | +1.2 | 26 |
| 25 | De'Aaron Fox | SAS | +1.9 | +1.9 | +0.0 | 28 |
| 26 | Kevin Durant | HOU | +1.8 | +3.3 | -1.5 | 32 |
| 27 | Karl-Anthony Towns | NYK | +1.8 | +2.8 | -1.0 | 35 |
| 28 | Dean Wade | PHI | +1.8 | +0.6 | +1.2 | 23 |
| 29 | Marcus Smart | HOU | +1.5 | -0.2 | +1.7 | 25 |
| 30 | Jayson Tatum | BOS | +1.5 | +0.9 | +0.5 | 35 |

## Current model fit

- Fitted on 5748 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.12 (defense); player lineup ratings 0.76 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
