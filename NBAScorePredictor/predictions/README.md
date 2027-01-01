# NBA score predictions

Updated Fri Jan 01, 2027 02:51 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Friday, January 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5:00 PM | SAS @ WAS | SAS 115, WAS 103 | SAS 82% | SAS -455 / WAS +455<br>posted SAS -740 / WAS +522 | SAS -12.3 / SAS -12.5 (fav covers 48%) | 217.3 / 217.5 (over 49%) | 101–129 / 88–117 | 4% | SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.7)<br>WAS: Kyshawn George (out); Alex Sarr (day-to-day); Jamir Watkins (out); Moses Moody (out); Will Riley (day-to-day); Draymond Green (out); Kristaps Porzingis (out); Justin Champagnie (out); Tristan Vukcevic (out) (-2.6) | no edge | no edge | no edge |
| 7:30 PM | ORL @ DET | ORL 102, DET 109 | DET 70% | ORL +230 / DET -230<br>posted ORL +197 / DET -239 | DET -6.6 / DET -6.5 (fav covers 51%) | 210.8 / 210.5 (over 49%) | 88–116 / 95–122 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-1.0)<br>DET: Cade Cunningham (out); John Collins (out) (-0.1) | no edge | no edge | no edge |
| 7:30 PM | LAC @ TOR | LAC 105, TOR 113 | TOR 73% | LAC +270 / TOR -270<br>posted LAC +262 / TOR -326 | TOR -7.9 / TOR -8.5 (fav covers 48%) | 217.5 / 217.5 (over 49%) | 91–119 / 99–126 | 4% | LAC: Baba Miller (day-to-day); Jordan Miller (out); Bradley Beal (out) (+0.3)<br>TOR: Scottie Barnes (out); Immanuel Quickley (day-to-day); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-4.5) | no edge | no edge | no edge |
| 8:00 PM | PHI @ MIL | PHI 119, MIL 108 | PHI 79% | PHI -385 / MIL +385<br>posted PHI -610 / MIL +446 | PHI -11 / PHI -11.5 (fav covers 47%) | 226.3 / 226.5 (over 49%) | 105–133 / 93–123 | 4% | PHI: VJ Edgecombe (day-to-day); Kentavious Caldwell-Pope (day-to-day) (+0.1)<br>MIL: Ryan Rollins (day-to-day); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-1.0) | no edge | no edge | no edge |
| 8:30 PM | DAL @ HOU | DAL 103, HOU 117 | HOU 85% | DAL +560 / HOU -560<br>posted DAL +585 / HOU -850 | HOU -13.6 / HOU -14.5 (fav covers 45%) | 220.0 / 220.5 (over 49%) | 89–118 / 103–131 | 3% | DAL: Cooper Flagg (day-to-day); Daniel Gafford (day-to-day); P.J. Washington (out); Kyrie Irving (out); Caleb Martin (day-to-day); Dereck Lively II (out) (-3.6)<br>HOU: Tari Eason (day-to-day) (+0.0) | no edge | DAL ML (+585): EV +6.2%, 16%, stake 0.3u | no edge |
| 9:30 PM | BOS @ UTA | BOS 117, UTA 108 | BOS 74% | BOS -290 / UTA +290<br>posted BOS -323 / UTA +260 | BOS -8.7 / BOS -8.5 (fav covers 50%) | 225.3 / 225.5 (over 49%) | 103–131 / 94–123 | 4% | BOS: Jayson Tatum (day-to-day); Mitchell Robinson (day-to-day) (+0.0)<br>UTA: Ace Bailey (out); Darryn Peterson (out); Jaxson Hayes (out); Jusuf Nurkic (out); Josh Green (out) (-0.5) | no edge | no edge | no edge |

## Saturday, January 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | CLE @ CHA | CLE 110, CHA 108 | CLE 57% | CLE -130 / CHA +130 | CLE -2.2 | 218.5 | 96–125 / 94–122 | 5% | CHA: Grant Williams (day-to-day); Coby White (out); Kon Knueppel (out) (-0.6) | no line yet | no line yet | no line yet |
| 5:00 PM | NYK @ DEN | NYK 112, DEN 113 | DEN 54% | NYK +120 / DEN -120 | DEN -1.3 | 225.6 | 98–127 / 99–128 | 5% | NYK: OG Anunoby (day-to-day); Landry Shamet (day-to-day); Miles McBride (out) (-0.4)<br>DEN: Rui Hachimura (out); Trevon Brazile (out); Derrick Jones Jr. (day-to-day) (+1.9) | no line yet | no line yet | no line yet |
| 7:00 PM | MIN @ IND | MIN 114, IND 113 | MIN 51% | MIN -105 / IND +105 | MIN -0.6 | 226.3 | 99–128 / 98–127 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (out); Joan Beringer (out); Terrence Shannon Jr. (out); Jaylen Clark (out); Bones Hyland (out) (+0.3)<br>IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (+0.1) | no line yet | no line yet | no line yet |
| 7:00 PM | MIA @ NOP | MIA 120, NOP 114 | MIA 68% | MIA -215 / NOP +215 | MIA -6.3 | 233.3 | 105–134 / 99–128 | 5% | NOP: Zion Williamson (day-to-day); Michael Porter Jr. (day-to-day); Herbert Jones (day-to-day) (-1.2) | no line yet | no line yet | no line yet |
| 7:30 PM | DAL @ ATL | DAL 111, ATL 116 | ATL 63% | DAL +175 / ATL -175 | ATL -4.6 | 226.6 | 96–126 / 101–130 | 5% | DAL: Cooper Flagg (day-to-day); Daniel Gafford (day-to-day); P.J. Washington (out); Kyrie Irving (out); Caleb Martin (day-to-day); Dereck Lively II (out) (-3.7)<br>ATL: Jalen Johnson (out); Aaron Wiggins (out); Jock Landale (day-to-day) (+0.8) | no line yet | no line yet | no line yet |
| 8:00 PM | LAL @ CHI | LAL 118, CHI 113 | LAL 63% | LAL -165 / CHI +165 | LAL -4.5 | 231.3 | 103–132 / 99–129 | 5% | LAL: Walker Kessler (out) (-1.2)<br>CHI: Jalen Smith (out) (-1.0) | no line yet | no line yet | no line yet |
| 8:00 PM | UTA @ OKC | UTA 110, OKC 118 | OKC 73% | UTA +275 / OKC -275 | OKC -8.4 | 228.4 | 95–125 / 104–133 | 4% | UTA: Ace Bailey (out); Darryn Peterson (out); Jaxson Hayes (out); Jusuf Nurkic (out); Josh Green (out) (-0.5)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out) (-0.9) | no line yet | no line yet | no line yet |
| 8:30 PM | BKN @ GSW | BKN 111, GSW 115 | GSW 60% | BKN +150 / GSW -150 | GSW -3.4 | 225.6 | 97–126 / 100–129 | 5% | BKN: Nolan Traore (out) (+0.9)<br>GSW: Anthony Davis (day-to-day); Brandin Podziemski (out); Stephen Curry (day-to-day); Jimmy Butler III (out); Gary Payton II (day-to-day) (-3.7) | no line yet | no line yet | no line yet |
| 9:00 PM | SAC @ PHX | SAC 108, PHX 120 | PHX 80% | SAC +405 / PHX -405 | PHX -11.6 | 227.7 | 93–123 / 105–134 | 4% | SAC: De'Andre Hunter (day-to-day); Leaky Black (out) (-0.2)<br>PHX: Dejounte Murray (day-to-day); Dillon Brooks (out); Mark Williams (out) (+0.5) | no line yet | no line yet | no line yet |
| 10:00 PM | BOS @ POR | BOS 114, POR 111 | BOS 59% | BOS -145 / POR +145 | BOS -3.2 | 224.4 | 99–129 / 96–126 | 5% | BOS: Jayson Tatum (day-to-day); Mitchell Robinson (day-to-day) (+0.0) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 497 | 10.89 | 14.08 | 9.05 | 0.605 | 0.209 | 67.2% | 81.4% |
| Model only (before blending) | 497 | 11.01 | 14.17 | 9.17 | 0.614 | 0.213 | 67.0% | – |
| Elo | 497 | 11.32 | – | – | 0.641 | 0.224 | 63.4% | – |
| Final prediction, games with a line | 497 | 10.89 | 14.08 | 9.05 | 0.605 | 0.209 | 67.2% | 81.4% |
| Model only, games with a line | 497 | 11.01 | 14.17 | 9.17 | 0.614 | 0.213 | 67.0% | – |
| Betting line | 497 | 10.89 | 14.08 | 9.04 | 0.603 | 0.208 | 67.2% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 3.6%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 2 | 2-0-0 | 2.2 | +1.92 | +87.2% | +3.9% |
| Moneyline | 21 | 5-16-0 | 8.3 | -1.21 | -14.6% | +6.2% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 6 of 7 games (86%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Wednesday, December 30

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| NOP @ DET | 103–114 | 97–115 | 79% | DET -10.7 / DET -10.5 | yes |
| WAS @ TOR | 105–112 | 100–113 | 70% | TOR -6.9 / TOR -7.5 | yes |
| BOS @ CHI | 119–106 | 115–100 | 83% | BOS -12.8 / BOS -12.5 | yes |
| PHI @ PHX | 109–113 | 117–123 | 61% | PHX -3.7 / PHX -3.5 | yes |
| NYK @ UTA | 115–110 | 115–111 | 65% | NYK -5.1 / NYK -5.5 | yes |
| HOU @ GSW | 112–108 | 105–106 | 38% | HOU -4.2 / HOU -4.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +9.2 | +9.1 | +3.2 | +6.0 | 98.9 | +0.0 | 1716 |
| 2 | SAS | +6.5 | +6.4 | +1.4 | +5.1 | 98.1 | +0.7 | 1733 |
| 3 | HOU | +5.6 | +5.6 | +3.4 | +2.1 | 100.4 | +0.0 | 1618 |
| 4 | NYK | +3.9 | +3.7 | +0.9 | +3.0 | 96.3 | -0.3 | 1576 |
| 5 | LAL | +3.8 | +3.8 | +3.2 | +0.7 | 99.6 | -1.2 | 1606 |
| 6 | DET | +3.5 | +3.4 | +1.5 | +1.9 | 97.3 | -0.1 | 1599 |
| 7 | MIN | +2.8 | +2.9 | +0.3 | +2.4 | 103.4 | +0.3 | 1599 |
| 8 | OKC | +2.4 | +2.3 | +0.4 | +2.0 | 96.3 | -0.8 | 1613 |
| 9 | CLE | +2.1 | +2.1 | +3.1 | -1.0 | 100.9 | +0.2 | 1512 |
| 10 | DAL | +1.5 | +1.5 | +1.5 | +0.0 | 97.2 | -3.6 | 1545 |
| 11 | POR | +1.5 | +1.6 | -0.1 | +1.6 | 103.6 | +0.5 | 1514 |
| 12 | MIA | +1.2 | +1.2 | +1.7 | -0.5 | 103.3 | +0.1 | 1507 |
| 13 | DEN | +1.1 | +1.2 | +1.2 | -0.1 | 103.3 | +2.0 | 1576 |
| 14 | GSW | +1.0 | +1.0 | +1.5 | -0.5 | 100.7 | -3.7 | 1463 |
| 15 | PHI | +0.7 | +0.7 | +0.6 | +0.1 | 99.2 | +0.1 | 1536 |
| 16 | TOR | +0.5 | +0.5 | +0.3 | +0.3 | 98.4 | -4.4 | 1474 |
| 17 | ORL | +0.3 | +0.3 | -1.6 | +1.9 | 96.4 | -1.0 | 1518 |
| 18 | IND | +0.3 | +0.3 | +1.0 | -0.8 | 100.2 | +0.1 | 1498 |
| 19 | MEM | +0.3 | +0.3 | +0.5 | -0.2 | 98.2 | -0.3 | 1525 |
| 20 | PHX | -0.3 | -0.3 | +1.1 | -1.4 | 96.5 | +0.5 | 1508 |
| 21 | CHA | -1.4 | -1.2 | -0.8 | -0.5 | 91.3 | -0.6 | 1528 |
| 22 | ATL | -2.0 | -2.1 | -1.8 | -0.2 | 102.8 | +0.8 | 1565 |
| 23 | UTA | -2.4 | -2.5 | -1.0 | -1.4 | 103.4 | -0.5 | 1374 |
| 24 | CHI | -2.8 | -2.9 | -1.5 | -1.3 | 103.9 | -1.1 | 1460 |
| 25 | BKN | -5.1 | -5.0 | -2.0 | -3.1 | 97.2 | +0.9 | 1388 |
| 26 | NOP | -5.7 | -5.9 | -2.9 | -2.8 | 102.2 | -1.2 | 1320 |
| 27 | WAS | -6.0 | -6.1 | -3.9 | -2.1 | 101.4 | -2.7 | 1345 |
| 28 | LAC | -6.3 | -6.4 | -3.4 | -2.9 | 101.6 | +0.3 | 1361 |
| 29 | MIL | -6.9 | -7.0 | -2.9 | -4.0 | 101.1 | -1.0 | 1303 |
| 30 | SAC | -9.2 | -9.5 | -4.9 | -4.3 | 103.1 | -0.2 | 1270 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.0 | +1.9 | +6.1 | 32 |
| 2 | Alex Caruso | OKC | +4.9 | +0.3 | +4.6 | 26 |
| 3 | Shai Gilgeous-Alexander | OKC | +4.9 | +5.4 | -0.5 | 36 |
| 4 | Nikola Jokic | DEN | +4.8 | +4.1 | +0.7 | 34 |
| 5 | Luka Doncic | LAL | +4.8 | +5.5 | -0.7 | 33 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.7 | +0.9 | 30 |
| 7 | Dyson Daniels | ATL | +3.8 | +0.4 | +3.4 | 33 |
| 8 | Giannis Antetokounmpo | MIA | +3.7 | +3.6 | +0.1 | 32 |
| 9 | Derrick White | BOS | +3.5 | +0.7 | +2.8 | 30 |
| 10 | Stephen Curry | GSW | +3.5 | +5.0 | -1.5 | 31 |
| 11 | Paul George | BOS | +3.2 | +1.6 | +1.6 | 33 |
| 12 | Kyrie Irving | DAL | +3.1 | +3.1 | +0.0 | 28 |
| 13 | Pascal Siakam | IND | +2.8 | +2.2 | +0.5 | 32 |
| 14 | Damian Lillard | POR | +2.6 | +2.6 | +0.0 | 22 |
| 15 | Franz Wagner | ORL | +2.6 | +1.4 | +1.2 | 30 |
| 16 | LaMelo Ball | MIN | +2.4 | +3.6 | -1.2 | 30 |
| 17 | Bam Adebayo | MIA | +2.4 | +1.6 | +0.8 | 33 |
| 18 | Ausar Thompson | DET | +2.3 | +0.8 | +1.5 | 28 |
| 19 | Joel Embiid | PHI | +2.3 | +1.6 | +0.7 | 30 |
| 20 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 21 | Fred VanVleet | HOU | +2.2 | +2.0 | +0.2 | 29 |
| 22 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 23 | Neemias Queta | BOS | +2.2 | +0.5 | +1.6 | 23 |
| 24 | Dean Wade | PHI | +2.1 | +0.7 | +1.4 | 22 |
| 25 | Day'Ron Sharpe | BKN | +2.0 | +1.0 | +1.0 | 28 |
| 26 | Devin Vassell | SAS | +1.8 | +0.9 | +1.0 | 31 |
| 27 | Karl-Anthony Towns | NYK | +1.8 | +2.7 | -0.9 | 36 |
| 28 | Zach Edey | MEM | +1.8 | +0.3 | +1.4 | 21 |
| 29 | De'Aaron Fox | SAS | +1.7 | +1.7 | -0.1 | 28 |
| 30 | Paul Reed | DET | +1.6 | +0.0 | +1.6 | 22 |

## Current model fit

- Fitted on 5779 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.13 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
