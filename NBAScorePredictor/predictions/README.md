# NBA score predictions

Updated Sat Jan 02, 2027 02:28 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Saturday, January 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | CLE @ CHA | CLE 110, CHA 107 | CLE 59% | CLE -145 / CHA +145<br>posted CLE -147 / CHA +124 | CLE -3.1 / CLE -3.5 (fav covers 51%) | 217.8 / 217.5 (over 50%) | 96–125 / 93–122 | 5% | CLE: Jarrett Allen (day-to-day) (-0.1)<br>CHA: Coby White (out); Kon Knueppel (out) (-0.4) | no edge | no edge | no edge |
| 5:00 PM | NYK @ DEN | NYK 111, DEN 115 | DEN 61% | NYK +160 / DEN -160<br>posted NYK +160 / DEN -191 | DEN -3.8 / DEN -4.5 (fav covers 50%) | 225.6 / 225.5 (over 49%) | 97–125 / 101–129 | 5% | NYK: OG Anunoby (day-to-day); Landry Shamet (day-to-day); Miles McBride (out) (-0.5)<br>DEN: Kris Dunn (suspension); Rui Hachimura (out); Derrick Jones Jr. (out) (-0.7) | no edge | no edge | no edge |
| 7:00 PM | MIN @ IND | MIN 115, IND 113 | MIN 57% | MIN -130 / IND +130<br>posted MIN -147 / IND +124 | MIN -2.2 / MIN -2.5 (fav covers 51%) | 227.7 / 227.5 (over 50%) | 101–129 / 98–127 | 5% | MIN: Anthony Edwards (out); Jonathan Kuminga (out); Joan Beringer (out); Terrence Shannon Jr. (out); Jaylen Clark (out); Bones Hyland (out) (+0.1)<br>IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (-0.1) | no edge | no edge | no edge |
| 7:00 PM | MIA @ NOP | MIA 118, NOP 112 | MIA 68% | MIA -215 / NOP +215<br>posted MIA -249 / NOP +205 | MIA -6.5 / MIA -6.5 (fav covers 51%) | 230.3 / 230.5 (over 49%) | 104–133 / 97–127 | 4% | MIA: Pelle Larsson (day-to-day) (+0.2)<br>NOP: Zion Williamson (day-to-day); Michael Porter Jr. (day-to-day); Saddiq Bey (day-to-day); Herbert Jones (day-to-day) (-1.4) | no edge | no edge | no edge |
| 7:30 PM | DAL @ ATL | DAL 109, ATL 115 | ATL 68% | DAL +215 / ATL -215<br>posted DAL +196 / ATL -237 | ATL -6.2 / ATL -6.5 (fav covers 50%) | 224.5 / 224.5 (over 49%) | 95–124 / 101–130 | 4% | DAL: Cooper Flagg (day-to-day); Daniel Gafford (day-to-day); P.J. Washington (out); Kyrie Irving (out); Caleb Martin (day-to-day); Dereck Lively II (out) (-3.7)<br>ATL: Jalen Johnson (out); Aaron Wiggins (out); Jock Landale (out) (+1.3) | no edge | no edge | no edge |
| 8:00 PM | LAL @ CHI | LAL 120, CHI 113 | LAL 70% | LAL -235 / CHI +235<br>posted LAL -283 / CHI +231 | LAL -7.3 / LAL -7.5 (fav covers 50%) | 233.5 / 233.5 (over 49%) | 106–135 / 99–128 | 4% | LAL: Walker Kessler (day-to-day) (-0.2)<br>CHI: Jalen Smith (out); Josh Giddey (day-to-day) (-1.3) | no edge | no edge | no edge |
| 8:00 PM | UTA @ OKC | UTA 109, OKC 121 | OKC 81% | UTA +430 / OKC -430<br>posted UTA +453 / OKC -620 | OKC -11.8 / OKC -12.5 (fav covers 46%) | 230.1 / 230.5 (over 49%) | 94–124 / 107–135 | 4% | UTA: Ace Bailey (day-to-day); Darryn Peterson (out); Jaxson Hayes (day-to-day); Jusuf Nurkic (out); Josh Green (out) (-0.2)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out) (-0.8) | no edge | UTA ML (+453): EV +3.5%, 19%, stake 0.2u | no edge |
| 8:30 PM | BKN @ GSW | BKN 109, GSW 117 | GSW 71% | BKN +245 / GSW -245<br>posted BKN +268 / GSW -334 | GSW -7.5 / GSW -8.5 (fav covers 46%) | 226.4 / 226.5 (over 49%) | 95–124 / 103–131 | 5% | BKN: Nolan Traore (out) (+0.9)<br>GSW: Brandin Podziemski (out); Stephen Curry (day-to-day); Jimmy Butler III (out); Gary Payton II (out) (-3.6) | no edge | BKN ML (+268): EV +5.1%, 29%, stake 0.5u | no edge |
| 9:00 PM | SAC @ PHX | SAC 106, PHX 119 | PHX 83% | SAC +495 / PHX -495<br>posted SAC +483 / PHX -670 | PHX -13.1 / PHX -13.5 (fav covers 47%) | 225.4 / 225.5 (over 49%) | 92–121 / 105–133 | 3% | SAC: De'Andre Hunter (day-to-day); Leaky Black (out) (-0.3)<br>PHX: Dillon Brooks (out); Mark Williams (out) (+0.4) | no edge | no edge | no edge |
| 10:00 PM | BOS @ POR | BOS 111, POR 109 | BOS 55% | BOS -120 / POR +120<br>posted BOS -124 / POR +104 | BOS -1.7 / BOS -1.5 (fav covers 52%) | 220.6 / 220.5 (over 49%) | 97–125 / 95–124 | 5% | BOS: Jayson Tatum (day-to-day); Paul George (day-to-day); Mitchell Robinson (day-to-day) (-0.9)<br>POR: Ja Morant (day-to-day) (+0.4) | no edge | no edge | no edge |

## Sunday, January 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5:00 PM | DET @ DEN | DET 116, DEN 113 | DET 57% | DET -130 / DEN +130 | DET -2.2 | 229.0 | 101–130 / 99–128 | 5% | DET: Cade Cunningham (out); Paul Reed (day-to-day); John Collins (out) (-0.4)<br>DEN: Kris Dunn (suspension); Rui Hachimura (out); Derrick Jones Jr. (out) (-0.7) | no line yet | no line yet | no line yet |
| 5:30 PM | CHA @ MIL | CHA 111, MIL 108 | CHA 58% | CHA -135 / MIL +135 | CHA -2.7 | 218.4 | 96–125 / 94–122 | 5% | CHA: Coby White (out); Kon Knueppel (out) (-0.4)<br>MIL: Ryan Rollins (out); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-1.6) | no line yet | no line yet | no line yet |
| 6:00 PM | MEM @ ORL | MEM 108, ORL 109 | ORL 55% | MEM +125 / ORL -125 | ORL -1.7 | 217.2 | 93–122 / 95–123 | 6% | MEM: Ty Jerome (out); Kris Murray (day-to-day) (-0.3)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-0.8) | no line yet | no line yet | no line yet |
| 7:00 PM | LAL @ TOR | LAL 115, TOR 111 | LAL 60% | LAL -150 / TOR +150 | LAL -3.3 | 225.9 | 100–129 / 97–126 | 5% | LAL: Walker Kessler (day-to-day) (-0.2)<br>TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-4.0) | no line yet | no line yet | no line yet |
| 7:00 PM | LAC @ WAS | LAC 113, WAS 114 | WAS 51% | LAC +105 / WAS -105 | pick'em | 226.4 | 99–127 / 99–128 | 5% | LAC: Darius Garland (out); Baba Miller (day-to-day); Jordan Miller (out); Bradley Beal (out); Jalen Pickett (day-to-day) (-0.1)<br>WAS: Kyshawn George (out); Jamir Watkins (out); Moses Moody (out); Will Riley (day-to-day); Draymond Green (out); Kristaps Porzingis (out); Justin Champagnie (out) (-2.4) | no line yet | no line yet | no line yet |
| 7:00 PM | CLE @ HOU | CLE 113, HOU 120 | HOU 70% | CLE +230 / HOU -230 | HOU -7 | 233.7 | 99–128 / 106–135 | 4% | CLE: Jarrett Allen (day-to-day) (-0.2)<br>HOU: Marcus Smart (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 7:00 PM | SAS @ MIN | SAS 111, MIN 107 | SAS 65% | SAS -185 / MIN +185 | SAS -5 | 218.0 | 97–126 / 92–121 | 6% | SAS: Stephon Castle (day-to-day); Julian Champagnie (day-to-day); De'Aaron Fox (out); Keldon Johnson (out) (+0.7)<br>MIN: Anthony Edwards (out); Jonathan Kuminga (out); Joan Beringer (out); Terrence Shannon Jr. (out); Jaylen Clark (out); Bones Hyland (out) (+0.1) | no line yet | no line yet | no line yet |
| 8:00 PM | SAC @ OKC | SAC 106, OKC 120 | OKC 85% | SAC +565 / OKC -565 | OKC -13.9 | 225.4 | 91–120 / 105–134 | 3% | SAC: De'Andre Hunter (day-to-day); Leaky Black (out) (-0.3)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out) (-0.8) | no line yet | no line yet | no line yet |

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
| 1 | BOS | +9.2 | +9.1 | +3.2 | +6.1 | 98.9 | -0.9 | 1716 |
| 2 | SAS | +6.9 | +6.7 | +1.7 | +5.2 | 97.9 | +0.7 | 1743 |
| 3 | HOU | +5.6 | +5.6 | +3.4 | +2.2 | 100.4 | -0.2 | 1618 |
| 4 | LAL | +3.9 | +3.9 | +3.2 | +0.7 | 99.6 | -0.2 | 1609 |
| 5 | DET | +3.5 | +3.4 | +1.5 | +2.0 | 97.3 | -0.4 | 1599 |
| 6 | OKC | +2.7 | +2.6 | +0.4 | +2.2 | 96.2 | -0.8 | 1616 |
| 7 | NYK | +2.6 | +2.5 | +0.2 | +2.4 | 95.9 | -0.5 | 1561 |
| 8 | CLE | +2.5 | +2.6 | +3.6 | -1.0 | 100.9 | -0.2 | 1516 |
| 9 | MIN | +2.3 | +2.4 | +0.0 | +2.3 | 103.8 | +0.1 | 1585 |
| 10 | DEN | +1.7 | +1.8 | +1.4 | +0.3 | 103.6 | -0.7 | 1590 |
| 11 | DAL | +1.5 | +1.5 | +1.5 | +0.1 | 97.3 | -3.6 | 1545 |
| 12 | POR | +1.5 | +1.6 | -0.1 | +1.6 | 103.6 | +0.4 | 1514 |
| 13 | MIA | +1.3 | +1.4 | +1.7 | -0.4 | 103.1 | +0.2 | 1504 |
| 14 | GSW | +1.0 | +1.0 | +1.5 | -0.4 | 100.7 | -3.7 | 1463 |
| 15 | PHI | +0.7 | +0.7 | +0.5 | +0.2 | 99.2 | +0.1 | 1536 |
| 16 | ORL | +0.7 | +0.7 | -1.3 | +2.0 | 96.8 | -0.8 | 1541 |
| 17 | TOR | +0.6 | +0.6 | +0.2 | +0.3 | 98.4 | -4.0 | 1474 |
| 18 | MEM | +0.3 | +0.3 | +0.4 | -0.1 | 98.3 | -0.3 | 1525 |
| 19 | PHX | +0.0 | +0.0 | +1.4 | -1.3 | 96.0 | +0.4 | 1524 |
| 20 | IND | -0.4 | -0.4 | +0.7 | -1.1 | 100.6 | -0.1 | 1475 |
| 21 | ATL | -1.4 | -1.5 | -1.5 | +0.1 | 102.8 | +1.4 | 1568 |
| 22 | CHA | -1.5 | -1.4 | -1.0 | -0.5 | 91.0 | -0.4 | 1518 |
| 23 | UTA | -2.4 | -2.5 | -1.1 | -1.4 | 103.4 | -0.2 | 1374 |
| 24 | CHI | -2.7 | -2.8 | -1.5 | -1.2 | 103.9 | -1.4 | 1460 |
| 25 | BKN | -5.0 | -4.8 | -1.9 | -3.1 | 97.1 | +0.9 | 1404 |
| 26 | NOP | -5.7 | -5.9 | -2.9 | -2.8 | 102.4 | -1.4 | 1317 |
| 27 | WAS | -5.9 | -6.0 | -3.9 | -2.1 | 101.4 | -2.4 | 1345 |
| 28 | LAC | -6.6 | -6.7 | -3.3 | -3.3 | 101.5 | -0.1 | 1357 |
| 29 | MIL | -7.2 | -7.2 | -2.9 | -4.2 | 101.1 | -1.7 | 1300 |
| 30 | SAC | -9.7 | -10.0 | -5.1 | -4.6 | 102.9 | -0.3 | 1254 |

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
| 17 | Ausar Thompson | DET | +2.3 | +0.8 | +1.5 | 28 |
| 18 | LaMelo Ball | MIN | +2.3 | +3.7 | -1.4 | 31 |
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
| 29 | Karl-Anthony Towns | NYK | +1.6 | +2.5 | -0.9 | 34 |
| 30 | De'Aaron Fox | SAS | +1.6 | +1.7 | -0.1 | 28 |

## Current model fit

- Fitted on 5788 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
