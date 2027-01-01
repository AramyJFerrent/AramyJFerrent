# NBA score predictions

Updated Fri Jan 01, 2027 03:58 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Friday, January 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5:00 PM | SAS @ WAS | SAS 114, WAS 102 | SAS 80% | SAS -405 / WAS +405<br>posted SAS -544 / WAS +410 | SAS -11.3 / SAS -11.5 (fav covers 48%) | 216.2 / 216.5 (over 49%) | 100–128 / 88–117 | 3% | SAS: Stephon Castle (out); Julian Champagnie (out); De'Aaron Fox (out); Keldon Johnson (out) (-0.7)<br>WAS: Kyshawn George (out); Alex Sarr (day-to-day); Jamir Watkins (out); Moses Moody (out); Will Riley (day-to-day); Draymond Green (out); Kristaps Porzingis (out); Justin Champagnie (out); Tristan Vukcevic (out) (-2.6) | no edge | no edge | no edge |
| 7:30 PM | ORL @ DET | ORL 104, DET 110 | DET 70% | ORL +230 / DET -230<br>posted ORL +212 / DET -259 | DET -6.5 / DET -6.5 (fav covers 51%) | 213.8 / 213.5 (over 49%) | 89–118 / 96–124 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-0.8)<br>DET: Cade Cunningham (out); John Collins (out) (-0.1) | no edge | no edge | no edge |
| 7:30 PM | LAC @ TOR | LAC 104, TOR 113 | TOR 75% | LAC +300 / TOR -300<br>posted LAC +302 / TOR -382 | TOR -8.8 / TOR -9.5 (fav covers 47%) | 217.2 / 217.5 (over 48%) | 90–118 / 99–127 | 3% | LAC: Darius Garland (out); Baba Miller (out); Jordan Miller (out); Bradley Beal (out) (+0.7)<br>TOR: Scottie Barnes (out); Immanuel Quickley (day-to-day); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-4.5) | no edge | LAC ML (+302): EV +3.2%, 26%, stake 0.3u | no edge |
| 8:00 PM | PHI @ MIL | PHI 121, MIL 109 | PHI 81% | PHI -435 / MIL +435<br>posted PHI -545 / MIL +411 | PHI -11.9 / PHI -12.5 (fav covers 47%) | 229.2 / 229.5 (over 49%) | 107–135 / 94–124 | 3% | PHI: VJ Edgecombe (day-to-day); Kentavious Caldwell-Pope (day-to-day) (+0.1)<br>MIL: Ryan Rollins (day-to-day); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-1.2) | no edge | no edge | no edge |
| 8:30 PM | DAL @ HOU | DAL 103, HOU 116 | HOU 83% | DAL +500 / HOU -500<br>posted DAL +510 / HOU -710 | HOU -12.7 / HOU -13.5 (fav covers 45%) | 219.2 / 219.5 (over 49%) | 89–118 / 102–130 | 4% | DAL: Cooper Flagg (day-to-day); Daniel Gafford (day-to-day); P.J. Washington (out); Kyrie Irving (out); Caleb Martin (day-to-day); Dereck Lively II (out) (-3.6)<br>HOU: Tari Eason (day-to-day); Marcus Smart (day-to-day) (-0.2) | no edge | DAL ML (+510): EV +4.8%, 17%, stake 0.2u | no edge |
| 9:30 PM | BOS @ UTA | BOS 116, UTA 108 | BOS 74% | BOS -285 / UTA +285<br>posted BOS -298 / UTA +242 | BOS -8.5 / BOS -8.5 (fav covers 50%) | 224.3 / 224.5 (over 49%) | 102–130 / 94–122 | 4% | BOS: Jayson Tatum (out); Mitchell Robinson (out) (-1.7)<br>UTA: Ace Bailey (out); Darryn Peterson (out); Jaxson Hayes (out); Jusuf Nurkic (out); Josh Green (out) (-0.5) | no edge | no edge | no edge |

## Saturday, January 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | CLE @ CHA | CLE 111, CHA 108 | CLE 59% | CLE -140 / CHA +140 | CLE -2.9 | 218.9 | 97–125 / 94–122 | 5% | CHA: Grant Williams (day-to-day); Coby White (out); Kon Knueppel (out) (-0.7) | no line yet | no line yet | no line yet |
| 5:00 PM | NYK @ DEN | NYK 111, DEN 115 | DEN 61% | NYK +160 / DEN -160 | DEN -3.8 | 225.9 | 97–126 / 100–129 | 5% | NYK: OG Anunoby (day-to-day); Landry Shamet (day-to-day); Miles McBride (out) (-0.5)<br>DEN: Rui Hachimura (out); Trevon Brazile (out); Derrick Jones Jr. (day-to-day) (+2.4) | no line yet | no line yet | no line yet |
| 7:00 PM | MIN @ IND | MIN 114, IND 113 | MIN 52% | MIN -110 / IND +110 | MIN -0.9 | 227.2 | 100–128 / 99–128 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (out); Joan Beringer (out); Terrence Shannon Jr. (out); Jaylen Clark (out); Bones Hyland (out) (+0.1)<br>IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (-0.1) | no line yet | no line yet | no line yet |
| 7:00 PM | MIA @ NOP | MIA 120, NOP 114 | MIA 68% | MIA -215 / NOP +215 | MIA -6.4 | 233.5 | 105–134 / 99–128 | 4% | NOP: Zion Williamson (day-to-day); Michael Porter Jr. (day-to-day); Herbert Jones (day-to-day) (-1.1) | no line yet | no line yet | no line yet |
| 7:30 PM | DAL @ ATL | DAL 111, ATL 116 | ATL 66% | DAL +190 / ATL -190 | ATL -5.3 | 227.1 | 96–126 / 102–131 | 5% | DAL: Cooper Flagg (day-to-day); Daniel Gafford (day-to-day); P.J. Washington (out); Kyrie Irving (out); Caleb Martin (day-to-day); Dereck Lively II (out) (-3.7)<br>ATL: Jalen Johnson (out); Aaron Wiggins (out); Jock Landale (day-to-day) (+1.0) | no line yet | no line yet | no line yet |
| 8:00 PM | LAL @ CHI | LAL 118, CHI 113 | LAL 63% | LAL -170 / CHI +170 | LAL -4.7 | 231.6 | 104–133 / 99–129 | 5% | LAL: Walker Kessler (out) (-1.0)<br>CHI: Jalen Smith (out) (-1.0) | no line yet | no line yet | no line yet |
| 8:00 PM | UTA @ OKC | UTA 110, OKC 118 | OKC 74% | UTA +285 / OKC -285 | OKC -8.7 | 228.1 | 95–124 / 104–133 | 4% | UTA: Ace Bailey (out); Darryn Peterson (out); Jaxson Hayes (out); Jusuf Nurkic (out); Josh Green (out) (-0.5)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out) (-0.8) | no line yet | no line yet | no line yet |
| 8:30 PM | BKN @ GSW | BKN 111, GSW 115 | GSW 61% | BKN +160 / GSW -160 | GSW -3.8 | 225.5 | 96–125 / 100–129 | 5% | BKN: Nolan Traore (out) (+0.9)<br>GSW: Brandin Podziemski (out); Stephen Curry (day-to-day); Jimmy Butler III (out); Gary Payton II (day-to-day) (-3.1) | no line yet | no line yet | no line yet |
| 9:00 PM | SAC @ PHX | SAC 107, PHX 120 | PHX 82% | SAC +465 / PHX -465 | PHX -12.6 | 227.5 | 93–122 / 106–134 | 3% | SAC: De'Andre Hunter (day-to-day); Leaky Black (out) (-0.3)<br>PHX: Dejounte Murray (day-to-day); Dillon Brooks (out); Mark Williams (out) (+0.6) | no line yet | no line yet | no line yet |
| 10:00 PM | BOS @ POR | BOS 113, POR 111 | BOS 55% | BOS -120 / POR +120 | BOS -1.7 | 224.4 | 98–128 / 97–126 | 5% | BOS: Jayson Tatum (out); Mitchell Robinson (out) (-1.7) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 506 | 10.90 | 14.02 | 9.02 | 0.603 | 0.208 | 67.6% | 81.5% |
| Model only (before blending) | 506 | 11.04 | 14.09 | 9.14 | 0.613 | 0.212 | 67.2% | – |
| Elo | 506 | 11.34 | – | – | 0.638 | 0.223 | 63.6% | – |
| Final prediction, games with a line | 506 | 10.90 | 14.02 | 9.02 | 0.603 | 0.208 | 67.6% | 81.5% |
| Model only, games with a line | 506 | 11.04 | 14.09 | 9.14 | 0.613 | 0.212 | 67.2% | – |
| Betting line | 506 | 10.90 | 14.03 | 9.01 | 0.601 | 0.207 | 67.6% | – |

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

### Results, Thursday, December 31

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| SAS @ CHA | 107–99 | 115–93 | 73% | SAS -8.1 / SAS -8.5 | yes |
| MIL @ ATL | 110–120 | 111–128 | 77% | ATL -10.3 / ATL -10.5 | yes |
| LAC @ CLE | 109–120 | 123–135 | 80% | CLE -11.2 / CLE -11.5 | no |
| ORL @ IND | 108–110 | 135–110 | 42% | IND -2.5 / IND -2.5 | no |
| DEN @ MIN | 116–115 | 123–114 | 52% | DEN -0.6 / DEN -1.5 | yes |
| BKN @ SAC | 115–110 | 129–105 | 64% | BKN -4.9 / BKN -5.5 | yes |
| LAL @ NOP | 118–107 | 116–111 | 79% | LAL -10.8 / LAL -10.5 | yes |
| MIA @ OKC | 112–115 | 109–114 | 56% | OKC -2.4 / OKC -2.5 | yes |
| NYK @ PHX | 105–106 | 102–121 | 55% | PHX -1.5 / PHX -1.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +9.3 | +9.2 | +3.2 | +6.1 | 98.9 | -1.6 | 1716 |
| 2 | SAS | +6.9 | +6.7 | +1.7 | +5.2 | 97.9 | -0.6 | 1743 |
| 3 | HOU | +5.6 | +5.6 | +3.4 | +2.2 | 100.4 | -0.2 | 1618 |
| 4 | LAL | +3.9 | +3.9 | +3.2 | +0.7 | 99.6 | -1.0 | 1609 |
| 5 | DET | +3.5 | +3.4 | +1.5 | +2.0 | 97.3 | -0.1 | 1599 |
| 6 | OKC | +2.7 | +2.6 | +0.5 | +2.2 | 96.1 | -0.8 | 1616 |
| 7 | NYK | +2.6 | +2.5 | +0.2 | +2.4 | 95.9 | -0.5 | 1561 |
| 8 | CLE | +2.5 | +2.6 | +3.6 | -1.0 | 100.9 | +0.2 | 1516 |
| 9 | MIN | +2.4 | +2.4 | +0.0 | +2.3 | 103.8 | +0.1 | 1585 |
| 10 | DEN | +1.7 | +1.8 | +1.4 | +0.3 | 103.7 | +2.4 | 1590 |
| 11 | DAL | +1.6 | +1.5 | +1.5 | +0.1 | 97.3 | -3.6 | 1545 |
| 12 | POR | +1.5 | +1.6 | -0.1 | +1.6 | 103.6 | +0.5 | 1514 |
| 13 | MIA | +1.3 | +1.4 | +1.7 | -0.4 | 103.2 | +0.1 | 1504 |
| 14 | GSW | +1.0 | +1.0 | +1.5 | -0.4 | 100.7 | -3.2 | 1463 |
| 15 | PHI | +0.7 | +0.7 | +0.5 | +0.2 | 99.2 | +0.1 | 1536 |
| 16 | ORL | +0.7 | +0.7 | -1.3 | +2.0 | 96.8 | -0.8 | 1541 |
| 17 | TOR | +0.6 | +0.6 | +0.2 | +0.3 | 98.4 | -4.4 | 1474 |
| 18 | MEM | +0.3 | +0.3 | +0.4 | -0.1 | 98.3 | -0.3 | 1525 |
| 19 | PHX | +0.0 | +0.0 | +1.4 | -1.3 | 96.0 | +0.6 | 1524 |
| 20 | IND | -0.4 | -0.4 | +0.7 | -1.1 | 100.6 | -0.1 | 1475 |
| 21 | ATL | -1.4 | -1.5 | -1.5 | +0.1 | 102.9 | +1.1 | 1568 |
| 22 | CHA | -1.5 | -1.4 | -0.9 | -0.5 | 90.9 | -0.6 | 1518 |
| 23 | UTA | -2.4 | -2.5 | -1.0 | -1.4 | 103.4 | -0.5 | 1374 |
| 24 | CHI | -2.7 | -2.8 | -1.5 | -1.2 | 103.9 | -1.1 | 1460 |
| 25 | BKN | -5.0 | -4.8 | -1.9 | -3.1 | 97.1 | +0.9 | 1404 |
| 26 | NOP | -5.7 | -5.9 | -2.9 | -2.8 | 102.4 | -1.1 | 1317 |
| 27 | WAS | -6.0 | -6.1 | -3.9 | -2.0 | 101.4 | -2.7 | 1345 |
| 28 | LAC | -6.6 | -6.7 | -3.3 | -3.3 | 101.6 | +0.7 | 1357 |
| 29 | MIL | -7.2 | -7.2 | -2.9 | -4.2 | 101.1 | -1.2 | 1300 |
| 30 | SAC | -9.7 | -10.0 | -5.1 | -4.6 | 103.0 | -0.3 | 1254 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.1 | +1.9 | +6.2 | 30 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.0 | +5.4 | -0.4 | 36 |
| 3 | Alex Caruso | OKC | +5.0 | +0.4 | +4.5 | 27 |
| 4 | Nikola Jokic | DEN | +4.6 | +3.9 | +0.7 | 32 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.7 | +0.9 | 30 |
| 6 | Luka Doncic | LAL | +4.6 | +5.4 | -0.8 | 34 |
| 7 | Dyson Daniels | ATL | +3.8 | +0.3 | +3.5 | 34 |
| 8 | Giannis Antetokounmpo | MIA | +3.6 | +3.5 | +0.1 | 32 |
| 9 | Derrick White | BOS | +3.5 | +0.7 | +2.8 | 30 |
| 10 | Stephen Curry | GSW | +3.5 | +5.0 | -1.5 | 31 |
| 11 | Paul George | BOS | +3.2 | +1.6 | +1.6 | 33 |
| 12 | Kyrie Irving | DAL | +3.1 | +3.1 | +0.0 | 28 |
| 13 | Damian Lillard | POR | +2.6 | +2.6 | +0.0 | 22 |
| 14 | Bam Adebayo | MIA | +2.6 | +1.8 | +0.8 | 35 |
| 15 | Pascal Siakam | IND | +2.4 | +2.2 | +0.2 | 30 |
| 16 | Franz Wagner | ORL | +2.4 | +1.2 | +1.2 | 30 |
| 17 | LaMelo Ball | MIN | +2.3 | +3.7 | -1.4 | 31 |
| 18 | Ausar Thompson | DET | +2.3 | +0.8 | +1.5 | 28 |
| 19 | Joel Embiid | PHI | +2.3 | +1.6 | +0.7 | 30 |
| 20 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 21 | Fred VanVleet | HOU | +2.2 | +2.0 | +0.2 | 29 |
| 22 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 23 | Neemias Queta | BOS | +2.2 | +0.5 | +1.6 | 23 |
| 24 | Dean Wade | PHI | +2.1 | +0.7 | +1.4 | 22 |
| 25 | Devin Vassell | SAS | +2.0 | +0.9 | +1.1 | 31 |
| 26 | Day'Ron Sharpe | BKN | +1.9 | +1.1 | +0.8 | 27 |
| 27 | Zach Edey | MEM | +1.8 | +0.3 | +1.4 | 21 |
| 28 | Jarrett Allen | CLE | +1.7 | +1.5 | +0.2 | 29 |
| 29 | Karl-Anthony Towns | NYK | +1.7 | +2.5 | -0.9 | 34 |
| 30 | De'Aaron Fox | SAS | +1.6 | +1.7 | -0.1 | 28 |

## Current model fit

- Fitted on 5788 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
