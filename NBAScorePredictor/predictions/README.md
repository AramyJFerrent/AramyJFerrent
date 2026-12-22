# NBA score predictions

Updated Tue Dec 22, 2026 02:17 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | TOR @ WAS | TOR 110, WAS 111 | WAS 54% | TOR +120 / WAS -120<br>posted TOR -105 / WAS -112 | WAS -1.4 / WAS -1.5 (fav covers 51%) | 220.8 / 220.5 (over 50%) | 95–124 / 97–125 | 5% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-3.8)<br>WAS: Jamir Watkins (out); Will Riley (day-to-day); Justin Champagnie (out); Tre Johnson (day-to-day); Tristan Vukcevic (out) (+0.5) | no edge | no edge | no edge |
| 8:00 PM | DET @ OKC | DET 108, OKC 110 | OKC 56% | DET +125 / OKC -125<br>posted DET +111 / OKC -131 | OKC -1.8 / OKC -2.5 (fav covers 50%) | 218.7 / 218.5 (over 49%) | 95–123 / 96–124 | 5% | DET: Cade Cunningham (out); Jalen Duren (out) (-1.4)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (day-to-day) (-3.1) | no edge | no edge | no edge |
| 10:30 PM | DAL @ GSW | DAL 112, GSW 115 | GSW 59% | DAL +145 / GSW -145<br>posted DAL +125 / GSW -149 | GSW -3.4 / GSW -3.5 (fav covers 51%) | 226.8 / 226.5 (over 50%) | 97–126 / 101–129 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.2)<br>GSW: Moses Moody (out); Draymond Green (day-to-day); Jimmy Butler III (out); De'Anthony Melton (out); Kristaps Porzingis (out); Gary Payton II (day-to-day); Al Horford (day-to-day) (-2.1) | no edge | no edge | no edge |

## Wednesday, December 23

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | DET @ ATL | DET 111, ATL 112 | ATL 51% | DET +105 / ATL -105 | ATL -0.6 | 221.6 | 96–125 / 97–126 | 6% | DET: Cade Cunningham (out); Jalen Duren (out) (-1.5)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+0.5) | no line yet | no line yet | no line yet |
| 7:00 PM | CHA @ ORL | CHA 102, ORL 106 | ORL 61% | CHA +160 / ORL -160 | ORL -3.5 | 207.9 | 88–116 / 92–119 | 6% | CHA: Kon Knueppel (out) (+0.0)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-1.3) | no line yet | no line yet | no line yet |
| 7:00 PM | CLE @ WAS | CLE 118, WAS 113 | CLE 65% | CLE -185 / WAS +185 | CLE -5.1 | 231.4 | 104–133 / 99–128 | 5% | CLE: Peyton Watson (out) (-0.3)<br>WAS: Jamir Watkins (out); Will Riley (day-to-day); Justin Champagnie (out); Tre Johnson (day-to-day); Tristan Vukcevic (out) (+0.5) | no line yet | no line yet | no line yet |
| 7:30 PM | POR @ BOS | POR 106, BOS 115 | BOS 74% | POR +285 / BOS -285 | BOS -8.5 | 221.3 | 92–121 / 101–129 | 5% | POR: Ja Morant (out); Damian Lillard (out); Robert Williams III (day-to-day) (-1.4)<br>BOS: Neemias Queta (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 7:30 PM | SAS @ BKN | SAS 113, BKN 107 | SAS 68% | SAS -215 / BKN +215 | SAS -6.2 | 220.3 | 99–127 / 93–122 | 5% | SAS: Victor Wembanyama (out); Devin Vassell (out); De'Aaron Fox (out); Keldon Johnson (out) (-5.8)<br>BKN: Trey Murphy III (out); Mikel Brown Jr. (out); Day'Ron Sharpe (out); Nolan Traore (out) (-2.1) | no line yet | no line yet | no line yet |
| 7:30 PM | CHI @ MIA | CHI 113, MIA 121 | MIA 73% | CHI +270 / MIA -270 | MIA -8.4 | 233.7 | 98–128 / 106–136 | 5% | CHI: Jalen Smith (out); Caleb Wilson (out) (+0.1) | no line yet | no line yet | no line yet |
| 7:30 PM | UTA @ NYK | UTA 108, NYK 114 | NYK 67% | UTA +200 / NYK -200 | NYK -5.9 | 222.6 | 94–123 / 100–128 | 5% | UTA: Darryn Peterson (out); Josh Green (out) (+0.0)<br>NYK: Jalen Brunson (out); Landry Shamet (out); Miles McBride (out) (-1.9) | no line yet | no line yet | no line yet |
| 7:30 PM | HOU @ PHI | HOU 115, PHI 110 | HOU 66% | HOU -195 / PHI +195 | HOU -5.4 | 225.2 | 101–130 / 96–124 | 5% | HOU: Jabari Smith Jr. (day-to-day) (+0.0)<br>PHI: Joel Embiid (out) (-1.3) | no line yet | no line yet | no line yet |
| 8:00 PM | TOR @ MEM | TOR 109, MEM 115 | MEM 69% | TOR +220 / MEM -220 | MEM -6.5 | 223.7 | 94–123 / 101–129 | 5% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-3.8)<br>MEM: Ty Jerome (out); Jaylen Wells (out) (-0.2) | no line yet | no line yet | no line yet |
| 8:00 PM | MIN @ MIL | MIN 121, MIL 109 | MIN 81% | MIN -435 / MIL +435 | MIN -12 | 229.3 | 106–135 / 94–123 | 3% | MIN: Anthony Edwards (out); Bones Hyland (out); Donte DiVincenzo (out); Joan Beringer (out) (+0.0)<br>MIL: Tyler Herro (out); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out); Caris LeVert (out) (-2.3) | no line yet | no line yet | no line yet |
| 8:00 PM | OKC @ NOP | OKC 116, NOP 117 | NOP 53% | OKC +110 / NOP -110 | NOP -1 | 232.4 | 101–131 / 102–131 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (day-to-day) (-3.2) | no line yet | no line yet | no line yet |
| 9:00 PM | IND @ PHX | IND 114, PHX 115 | PHX 52% | IND +110 / PHX -110 | PHX -0.6 | 228.8 | 100–129 / 100–129 | 5% | IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out); T.J. McConnell (out) (+0.6)<br>PHX: Collin Gillespie (out); Dillon Brooks (out); Mark Williams (out) (+0.0) | no line yet | no line yet | no line yet |
| 10:00 PM | DEN @ LAL | DEN 114, LAL 120 | LAL 66% | DEN +200 / LAL -200 | LAL -5.8 | 234.6 | 100–130 / 106–135 | 5% | DEN: Trevon Brazile (out) (+1.4) | no line yet | no line yet | no line yet |
| 10:00 PM | DAL @ SAC | DAL 114, SAC 113 | DAL 54% | DAL -115 / SAC +115 | DAL -1.3 | 227.7 | 100–129 / 99–128 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.2)<br>SAC: Keegan Murray (out) (-0.5) | no line yet | no line yet | no line yet |
| 10:30 PM | GSW @ LAC | GSW 113, LAC 112 | GSW 53% | GSW -110 / LAC +110 | GSW -0.9 | 225.2 | 99–127 / 98–127 | 5% | GSW: Moses Moody (out); Draymond Green (day-to-day); Jimmy Butler III (out); De'Anthony Melton (out); Kristaps Porzingis (out); Gary Payton II (day-to-day); Al Horford (day-to-day) (-2.1)<br>LAC: Darius Garland (out); Jordan Miller (out); Bradley Beal (out) (-0.5) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 425 | 10.67 | 14.07 | 9.03 | 0.607 | 0.210 | 66.6% | 81.9% |
| Model only (before blending) | 425 | 10.83 | 14.12 | 9.13 | 0.617 | 0.214 | 66.8% | – |
| Elo | 425 | 11.19 | – | – | 0.649 | 0.228 | 62.1% | – |
| Final prediction, games with a line | 425 | 10.67 | 14.07 | 9.03 | 0.607 | 0.210 | 66.6% | 81.9% |
| Model only, games with a line | 425 | 10.83 | 14.12 | 9.13 | 0.617 | 0.214 | 66.8% | – |
| Betting line | 425 | 10.66 | 14.07 | 9.03 | 0.605 | 0.210 | 66.6% | – |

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

### Results, Sunday, December 20

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| WAS @ BKN | 111–113 | 102–105 | 57% | BKN -2.5 / BKN -2.5 | yes |
| HOU @ TOR | 116–108 | 106–108 | 26% | HOU -8.2 / HOU -8.5 | yes |
| PHX @ MEM | 108–113 | 105–96 | 35% | MEM -5.1 / MEM -5.5 | no |
| UTA @ CLE | 115–122 | 115–119 | 71% | CLE -7.3 / CLE -7.5 | yes |
| SAC @ MIA | 109–123 | 107–119 | 84% | MIA -13.5 / MIA -13.5 | yes |
| OKC @ ATL | 115–114 | 120–110 | 54% | OKC -1.1 / OKC -1.5 | yes |
| SAS @ NOP | 117–107 | 109–96 | 78% | SAS -10.2 / SAS -10.5 | yes |
| DET @ BOS | 102–111 | 115–118 | 74% | BOS -8.3 / BOS -8.5 | yes |
| GSW @ MIL | 121–113 | 116–101 | 72% | GSW -8 / GSW -8.5 | yes |
| IND @ LAC | 115–110 | 132–124 | 65% | IND -5.2 / IND -5.5 | no |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +7.6 | +7.5 | +2.6 | +5.0 | 99.5 | -0.2 | 1693 |
| 2 | SAS | +6.6 | +6.5 | +1.7 | +4.9 | 99.6 | -5.8 | 1707 |
| 3 | HOU | +6.5 | +6.5 | +4.0 | +2.5 | 100.5 | +0.0 | 1644 |
| 4 | LAL | +4.8 | +4.8 | +3.6 | +1.2 | 100.1 | +0.8 | 1645 |
| 5 | MIN | +4.0 | +4.1 | +1.7 | +2.3 | 102.4 | +0.0 | 1609 |
| 6 | DET | +3.2 | +3.1 | +1.2 | +2.0 | 97.0 | -1.4 | 1588 |
| 7 | NYK | +3.1 | +3.0 | +0.2 | +2.8 | 96.4 | -1.8 | 1612 |
| 8 | POR | +2.4 | +2.4 | +0.5 | +1.9 | 101.2 | -1.4 | 1550 |
| 9 | MIA | +2.3 | +2.4 | +1.8 | +0.5 | 104.3 | +0.0 | 1580 |
| 10 | OKC | +1.9 | +1.8 | -0.2 | +2.1 | 98.4 | -3.1 | 1585 |
| 11 | GSW | +1.2 | +1.2 | +0.5 | +0.7 | 100.4 | -2.1 | 1483 |
| 12 | ORL | +0.8 | +0.8 | -1.1 | +2.0 | 96.1 | -1.3 | 1538 |
| 13 | CLE | +0.8 | +0.8 | +2.2 | -1.4 | 100.4 | -0.3 | 1491 |
| 14 | TOR | +0.7 | +0.7 | +0.7 | +0.0 | 99.0 | -3.8 | 1499 |
| 15 | IND | +0.4 | +0.5 | +1.3 | -0.8 | 101.7 | +0.6 | 1469 |
| 16 | DEN | +0.4 | +0.4 | +1.3 | -0.9 | 102.8 | +1.4 | 1524 |
| 17 | PHI | +0.4 | +0.4 | +0.4 | -0.1 | 97.6 | -1.3 | 1522 |
| 18 | DAL | -0.2 | -0.2 | +0.0 | -0.2 | 99.6 | -2.2 | 1513 |
| 19 | MEM | -0.2 | -0.2 | +0.1 | -0.4 | 98.5 | -0.2 | 1503 |
| 20 | PHX | -0.3 | -0.3 | +0.6 | -0.9 | 97.8 | +0.0 | 1524 |
| 21 | ATL | -2.0 | -2.0 | -2.0 | +0.1 | 102.3 | +0.5 | 1565 |
| 22 | CHA | -2.6 | -2.4 | -1.8 | -0.7 | 92.3 | +0.0 | 1460 |
| 23 | UTA | -2.9 | -3.0 | -1.8 | -1.1 | 104.7 | +0.0 | 1348 |
| 24 | CHI | -4.1 | -4.2 | -2.3 | -1.8 | 102.9 | +0.1 | 1435 |
| 25 | NOP | -4.5 | -4.7 | -1.2 | -3.3 | 103.3 | +0.5 | 1344 |
| 26 | WAS | -5.1 | -5.1 | -2.4 | -2.7 | 100.4 | +0.5 | 1338 |
| 27 | LAC | -5.1 | -5.1 | -2.3 | -2.8 | 99.5 | -0.5 | 1392 |
| 28 | BKN | -5.5 | -5.4 | -2.4 | -3.1 | 97.6 | -2.1 | 1375 |
| 29 | SAC | -7.2 | -7.3 | -4.0 | -3.2 | 101.6 | -0.5 | 1299 |
| 30 | MIL | -7.4 | -7.6 | -2.9 | -4.5 | 103.0 | -2.3 | 1314 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.3 | +2.3 | +6.1 | 34 |
| 2 | Giannis Antetokounmpo | MIA | +5.0 | +4.1 | +0.9 | 33 |
| 3 | Shai Gilgeous-Alexander | OKC | +5.0 | +5.1 | -0.2 | 36 |
| 4 | Alex Caruso | OKC | +4.6 | +0.2 | +4.4 | 21 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +0.9 | 30 |
| 6 | Luka Doncic | LAL | +4.5 | +5.3 | -0.7 | 37 |
| 7 | Nikola Jokic | DEN | +4.2 | +3.8 | +0.4 | 36 |
| 8 | Stephen Curry | GSW | +3.9 | +5.6 | -1.8 | 31 |
| 9 | Kyrie Irving | DAL | +3.3 | +3.3 | +0.0 | 28 |
| 10 | Derrick White | BOS | +3.2 | +1.0 | +2.2 | 33 |
| 11 | Dyson Daniels | ATL | +3.1 | +0.0 | +3.1 | 33 |
| 12 | Franz Wagner | ORL | +2.7 | +1.3 | +1.3 | 30 |
| 13 | Paul George | BOS | +2.7 | +1.5 | +1.2 | 29 |
| 14 | Bam Adebayo | MIA | +2.5 | +1.6 | +0.9 | 35 |
| 15 | Neemias Queta | BOS | +2.4 | +0.6 | +1.8 | 21 |
| 16 | LaMelo Ball | MIN | +2.4 | +3.9 | -1.6 | 33 |
| 17 | Pascal Siakam | IND | +2.4 | +1.8 | +0.6 | 32 |
| 18 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 19 | Ausar Thompson | DET | +2.2 | +0.6 | +1.6 | 30 |
| 20 | Fred VanVleet | HOU | +2.2 | +2.1 | +0.0 | 27 |
| 21 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 22 | Joel Embiid | PHI | +2.1 | +1.6 | +0.6 | 31 |
| 23 | Dean Wade | PHI | +2.1 | +0.9 | +1.2 | 26 |
| 24 | Damian Lillard | POR | +2.0 | +2.1 | -0.1 | 20 |
| 25 | Day'Ron Sharpe | BKN | +2.0 | +0.7 | +1.3 | 28 |
| 26 | Karl-Anthony Towns | NYK | +1.9 | +2.7 | -0.9 | 33 |
| 27 | Jrue Holiday | POR | +1.8 | +1.0 | +0.8 | 31 |
| 28 | De'Aaron Fox | SAS | +1.8 | +1.8 | +0.0 | 28 |
| 29 | Austin Reaves | LAL | +1.7 | +3.0 | -1.3 | 37 |
| 30 | Zach Edey | MEM | +1.6 | +0.2 | +1.5 | 23 |

## Current model fit

- Fitted on 5707 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.12 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 10.9 with correlation 0.23; 5.1% of recent games went to overtime.
