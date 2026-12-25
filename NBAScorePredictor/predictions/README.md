# NBA score predictions

Updated Fri Dec 25, 2026 02:22 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Friday, December 25

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12:00 PM | SAS @ NYK | SAS 109, NYK 105 | SAS 65% | SAS -185 / NYK +185<br>posted SAS -205 / NYK +171 | SAS -4.7 / SAS -5.5 (fav covers 49%) | 213.7 / 213.5 (over 49%) | 95–123 / 91–119 | 5% | SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.5)<br>NYK: Landry Shamet (out); Miles McBride (out) (-0.6) | no edge | no edge | no edge |
| 2:30 PM | MIA @ BOS | MIA 110, BOS 117 | BOS 69% | MIA +225 / BOS -225<br>posted MIA +190 / BOS -229 | BOS -6.9 / BOS -6.5 (fav covers 51%) | 226.5 / 226.5 (over 50%) | 95–124 / 103–131 | 5% | – | no edge | no edge | no edge |
| 5:00 PM | PHI @ LAL | PHI 111, LAL 110 | PHI 52% | PHI -110 / LAL +110<br>posted PHI -114 / LAL -104 | PHI -0.6 / PHI -1.5 (fav covers 49%) | 219.9 / 219.5 (over 49%) | 96–125 / 96–124 | 5% | PHI: LeBron James (day-to-day); Joel Embiid (out); Adem Bona (day-to-day) (-1.9)<br>LAL: Luka Doncic (out) (-3.3) | no edge | no edge | no edge |
| 8:00 PM | OKC @ MIN | OKC 109, MIN 115 | MIN 66% | OKC +195 / MIN -195<br>posted OKC +177 / MIN -213 | MIN -5.5 / MIN -5.5 (fav covers 51%) | 223.5 / 223.5 (over 49%) | 95–124 / 100–129 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out); Jaylin Williams (out) (-1.0)<br>MIN: Anthony Edwards (out); Jonathan Kuminga (day-to-day); Terrence Shannon Jr. (out); Bones Hyland (out); Donte DiVincenzo (out); Joan Beringer (out) (+0.6) | no edge | no edge | no edge |
| 10:30 PM | DEN @ GSW | DEN 119, GSW 115 | DEN 63% | DEN -170 / GSW +170<br>posted DEN -191 / GSW +160 | DEN -4.5 / DEN -4.5 (fav covers 52%) | 233.6 / 233.5 (over 49%) | 105–134 / 100–129 | 5% | DEN: Trevon Brazile (out); DeMar DeRozan (out) (+2.6)<br>GSW: Stephen Curry (day-to-day); Moses Moody (out); Draymond Green (out); Jimmy Butler III (out); Kristaps Porzingis (out); De'Anthony Melton (out) (-3.0) | no edge | no edge | no edge |

## Saturday, December 26

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | POR @ WAS | POR 115, WAS 109 | POR 67% | POR -205 / WAS +205 | POR -5.9 | 224.7 | 101–129 / 95–124 | 5% | POR: Ja Morant (out); Damian Lillard (out) (-1.1)<br>WAS: Anthony Davis (out); Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (-2.5) | no line yet | no line yet | no line yet |
| 3:30 PM | CHA @ ATL | CHA 106, ATL 111 | ATL 63% | CHA +170 / ATL -170 | ATL -4.2 | 217.0 | 93–120 / 97–125 | 5% | CHA: Moussa Diabate (out); Grayson Allen (day-to-day); Coby White (day-to-day); Kon Knueppel (out) (-0.4)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+0.9) | no line yet | no line yet | no line yet |
| 5:00 PM | IND @ UTA | IND 118, UTA 116 | IND 56% | IND -125 / UTA +125 | IND -1.9 | 234.0 | 103–133 / 101–131 | 5% | IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (+0.7)<br>UTA: Darryn Peterson (out); Josh Green (out) (+0.2) | no line yet | no line yet | no line yet |
| 6:00 PM | NOP @ BKN | NOP 110, BKN 115 | BKN 65% | NOP +190 / BKN -190 | BKN -5.2 | 225.2 | 95–125 / 101–130 | 5% | NOP: Zion Williamson (out) (-2.3)<br>BKN: Nolan Traore (out) (+0.8) | no line yet | no line yet | no line yet |
| 7:00 PM | TOR @ ORL | TOR 106, ORL 113 | ORL 70% | TOR +235 / ORL -235 | ORL -7.1 | 219.6 | 92–121 / 99–127 | 4% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (out); Jamison Battle (out) (-4.9)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-0.7) | no line yet | no line yet | no line yet |
| 8:00 PM | DET @ CHI | DET 114, CHI 111 | DET 57% | DET -130 / CHI +130 | DET -2.3 | 224.8 | 99–128 / 97–126 | 6% | DET: Cade Cunningham (out); Jalen Duren (out) (-1.6)<br>CHI: Jalen Smith (out); Caleb Wilson (out); Patrick Williams (out); Noa Essengue (out) (+0.8) | no line yet | no line yet | no line yet |
| 8:00 PM | PHX @ DAL | PHX 112, DAL 113 | DAL 51% | PHX +105 / DAL -105 | DAL -0.4 | 224.3 | 98–126 / 98–127 | 6% | PHX: Collin Gillespie (out); Dillon Brooks (out); Mark Williams (out) (-0.1)<br>DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (out); Dereck Lively II (out) (-2.5) | no line yet | no line yet | no line yet |
| 10:30 PM | MEM @ LAC | MEM 113, LAC 110 | MEM 61% | MEM -155 / LAC +155 | MEM -3.7 | 223.1 | 99–128 / 95–125 | 6% | MEM: Ty Jerome (out) (+0.0)<br>LAC: Keaton Wagler (out); Jordan Miller (out); Darius Garland (day-to-day); Bradley Beal (out) (+0.9) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 453 | 10.90 | 14.22 | 9.12 | 0.608 | 0.211 | 66.4% | 81.3% |
| Model only (before blending) | 453 | 11.07 | 14.31 | 9.24 | 0.618 | 0.215 | 66.7% | – |
| Elo | 453 | 11.44 | – | – | 0.652 | 0.229 | 61.8% | – |
| Final prediction, games with a line | 453 | 10.90 | 14.22 | 9.12 | 0.608 | 0.211 | 66.4% | 81.3% |
| Model only, games with a line | 453 | 11.07 | 14.31 | 9.24 | 0.618 | 0.215 | 66.7% | – |
| Betting line | 453 | 10.90 | 14.23 | 9.12 | 0.606 | 0.210 | 66.4% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.0%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 20 | 5-15-0 | 7.6 | -0.55 | -7.1% | +5.8% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 23

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| DET @ ATL | 109–111 | 102–129 | 56% | ATL -2 / ATL -2.5 | no |
| CHA @ ORL | 103–106 | 129–114 | 38% | ORL -3.6 / ORL -3.5 | no |
| CLE @ WAS | 117–108 | 125–112 | 75% | CLE -9 / CLE -9.5 | yes |
| POR @ BOS | 103–113 | 104–107 (OT) | 78% | BOS -10.2 / BOS -10.5 | yes |
| SAS @ BKN | 113–102 | 94–90 | 80% | SAS -11 / SAS -11.5 | no |
| CHI @ MIA | 114–122 | 143–110 | 27% | MIA -8.4 / MIA -8.5 | no |
| UTA @ NYK | 109–115 | 127–114 | 32% | NYK -6.3 / NYK -6.5 | no |
| HOU @ PHI | 115–109 | 124–97 | 66% | HOU -5.6 / HOU -5.5 | yes |
| TOR @ MEM | 106–112 | 104–141 | 68% | MEM -6.3 / MEM -6.5 | no |
| MIN @ MIL | 119–108 | 104–96 | 81% | MIN -11.6 / MIN -11.5 | no |
| OKC @ NOP | 115–112 | 108–98 | 58% | OKC -2.6 / OKC -2.5 | yes |
| IND @ PHX | 111–113 | 111–82 | 44% | PHX -2.2 / PHX -2.5 | no |
| DEN @ LAL | 114–118 | 132–110 | 39% | LAL -3.8 / LAL -3.5 | no |
| DAL @ SAC | 117–110 | 117–111 | 68% | DAL -6.5 / DAL -7.5 | yes |
| GSW @ LAC | 117–113 | 109–114 | 37% | GSW -4.4 / GSW -5.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +8.4 | +8.4 | +2.5 | +5.9 | 99.5 | +0.0 | 1695 |
| 2 | HOU | +7.2 | +7.3 | +4.3 | +2.9 | 100.5 | +0.4 | 1660 |
| 3 | SAS | +6.3 | +6.2 | +1.4 | +4.9 | 98.9 | +0.6 | 1710 |
| 4 | MIN | +4.0 | +4.1 | +1.5 | +2.5 | 101.8 | +0.6 | 1600 |
| 5 | LAL | +3.3 | +3.3 | +2.7 | +0.6 | 100.2 | -3.4 | 1616 |
| 6 | DET | +3.2 | +3.1 | +1.8 | +1.4 | 96.6 | -1.5 | 1583 |
| 7 | NYK | +2.8 | +2.7 | +0.4 | +2.4 | 96.0 | -0.6 | 1573 |
| 8 | OKC | +1.9 | +1.8 | +0.2 | +1.6 | 96.7 | -1.0 | 1577 |
| 9 | MIA | +1.8 | +1.8 | +1.8 | -0.1 | 104.9 | +0.0 | 1538 |
| 10 | POR | +1.7 | +1.7 | -0.5 | +2.2 | 102.2 | -1.1 | 1528 |
| 11 | CLE | +1.7 | +1.6 | +2.7 | -1.0 | 99.7 | +0.2 | 1510 |
| 12 | DEN | +1.2 | +1.2 | +1.6 | -0.4 | 103.8 | +2.7 | 1574 |
| 13 | IND | +1.1 | +1.1 | +1.4 | -0.3 | 100.8 | +0.7 | 1501 |
| 14 | ORL | +0.8 | +0.8 | -0.6 | +1.4 | 97.2 | -0.7 | 1522 |
| 15 | GSW | +0.5 | +0.5 | +0.5 | +0.0 | 100.3 | -2.9 | 1464 |
| 16 | MEM | +0.5 | +0.5 | +0.5 | +0.0 | 98.9 | +0.0 | 1529 |
| 17 | DAL | +0.3 | +0.3 | +0.6 | -0.3 | 99.1 | -2.6 | 1529 |
| 18 | PHI | +0.1 | +0.1 | +0.2 | -0.1 | 97.2 | -1.9 | 1496 |
| 19 | TOR | -0.3 | -0.3 | +0.2 | -0.5 | 98.8 | -4.9 | 1470 |
| 20 | PHX | -0.5 | -0.4 | +0.3 | -0.8 | 97.5 | -0.1 | 1503 |
| 21 | ATL | -1.3 | -1.3 | -1.4 | +0.1 | 102.1 | +1.0 | 1583 |
| 22 | UTA | -2.2 | -2.3 | -1.0 | -1.2 | 104.5 | +0.2 | 1377 |
| 23 | CHA | -2.4 | -2.2 | -1.6 | -0.8 | 92.1 | -0.4 | 1492 |
| 24 | CHI | -3.3 | -3.4 | -1.6 | -1.7 | 103.8 | +0.8 | 1477 |
| 25 | WAS | -4.7 | -4.7 | -2.3 | -2.4 | 100.1 | -2.5 | 1341 |
| 26 | BKN | -5.4 | -5.3 | -2.8 | -2.6 | 97.8 | +0.8 | 1394 |
| 27 | NOP | -5.7 | -5.8 | -2.3 | -3.3 | 102.4 | -2.3 | 1331 |
| 28 | LAC | -6.2 | -6.3 | -3.6 | -2.6 | 100.6 | +0.9 | 1380 |
| 29 | MIL | -6.7 | -6.9 | -2.8 | -3.9 | 102.8 | -1.5 | 1309 |
| 30 | SAC | -8.0 | -8.2 | -4.1 | -3.9 | 102.6 | -0.5 | 1290 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.2 | +2.1 | +6.1 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.0 | +5.4 | -0.5 | 35 |
| 3 | Nikola Jokic | DEN | +4.9 | +4.3 | +0.7 | 32 |
| 4 | Giannis Antetokounmpo | MIA | +4.8 | +4.1 | +0.7 | 29 |
| 5 | Luka Doncic | LAL | +4.6 | +5.4 | -0.8 | 32 |
| 6 | Alex Caruso | OKC | +4.6 | +0.2 | +4.4 | 21 |
| 7 | Kawhi Leonard | TOR | +4.6 | +3.7 | +1.0 | 30 |
| 8 | Dyson Daniels | ATL | +3.8 | +0.5 | +3.3 | 32 |
| 9 | Stephen Curry | GSW | +3.8 | +5.5 | -1.7 | 31 |
| 10 | Derrick White | BOS | +3.4 | +1.1 | +2.4 | 35 |
| 11 | Kyrie Irving | DAL | +3.2 | +3.2 | +0.0 | 28 |
| 12 | Franz Wagner | ORL | +2.5 | +1.0 | +1.5 | 30 |
| 13 | Paul George | BOS | +2.4 | +1.1 | +1.3 | 34 |
| 14 | Fred VanVleet | HOU | +2.4 | +2.1 | +0.2 | 26 |
| 15 | Pascal Siakam | IND | +2.3 | +1.8 | +0.6 | 31 |
| 16 | Joel Embiid | PHI | +2.3 | +1.6 | +0.7 | 31 |
| 17 | Bam Adebayo | MIA | +2.3 | +1.5 | +0.8 | 32 |
| 18 | Neemias Queta | BOS | +2.3 | +0.5 | +1.8 | 23 |
| 19 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 20 | Ausar Thompson | DET | +2.2 | +0.9 | +1.3 | 28 |
| 21 | Day'Ron Sharpe | BKN | +2.2 | +0.8 | +1.4 | 27 |
| 22 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 23 | LaMelo Ball | MIN | +2.2 | +3.6 | -1.4 | 33 |
| 24 | Damian Lillard | POR | +2.1 | +2.3 | -0.2 | 20 |
| 25 | Zach Edey | MEM | +2.1 | +0.5 | +1.6 | 21 |
| 26 | Karl-Anthony Towns | NYK | +1.9 | +3.0 | -1.1 | 36 |
| 27 | Kevin Durant | HOU | +1.8 | +3.3 | -1.4 | 32 |
| 28 | De'Aaron Fox | SAS | +1.8 | +1.8 | +0.0 | 28 |
| 29 | Jrue Holiday | POR | +1.6 | +0.6 | +1.0 | 32 |
| 30 | Dean Wade | PHI | +1.5 | +0.4 | +1.1 | 24 |

## Current model fit

- Fitted on 5735 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.12 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
