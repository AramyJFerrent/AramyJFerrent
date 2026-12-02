# NBA score predictions

Updated Wed Dec 02, 2026 06:56 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | MEM @ DET | MEM 105, DET 112 | DET 71% | MEM +250 / DET -250<br>posted MEM +216 / DET -263 | DET -7.2 / DET -7.5 (fav covers 50%) | 216.6 / 216.5 (over 50%) | 90–119 / 98–126 | 5% | MEM: Cameron Boozer (out); Jerami Grant (out); Scotty Pippen Jr. (out); Zach Edey (out) (+1.5)<br>DET: Cade Cunningham (out); Kevin Huerter (day-to-day); Jalen Duren (out); Paul Reed (day-to-day) (-1.2) | no edge | no edge | no edge |
| 7:00 PM | DEN @ PHI | DEN 116, PHI 110 | DEN 66% | DEN -195 / PHI +195<br>posted DEN -224 / PHI +186 | DEN -5.7 / DEN -6.5 (fav covers 49%) | 226.7 / 226.5 (over 50%) | 102–131 / 96–125 | 5% | DEN: Christian Braun (day-to-day); Spencer Jones (out) (+0.6)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-0.8) | no edge | no edge | no edge |
| 7:30 PM | CHA @ BOS | CHA 97, BOS 109 | BOS 82% | CHA +445 / BOS -445<br>posted CHA +448 / BOS -610 | BOS -11.8 / BOS -11.5 (fav covers 49%) | 206.3 / 206.5 (over 49%) | 83–111 / 96–122 | 4% | CHA: Dennis Schroder (out); Kon Knueppel (out) (-0.2) | no edge | no edge | no edge |
| 8:00 PM | ORL @ DAL | ORL 109, DAL 110 | DAL 52% | ORL +110 / DAL -110<br>posted ORL -101 / DAL -117 | DAL -1 / DAL -1.5 (fav covers 50%) | 218.8 / 218.5 (over 50%) | 95–123 / 95–124 | 6% | ORL: Paolo Banchero (out) (+1.6)<br>DAL: Caleb Martin (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+1.1) | no edge | no edge | no edge |
| 8:00 PM | NYK @ MIL | NYK 114, MIL 106 | NYK 73% | NYK -265 / MIL +265<br>posted NYK -310 / MIL +251 | NYK -7.9 / NYK -8.5 (fav covers 48%) | 220.3 / 220.5 (over 49%) | 100–128 / 92–120 | 4% | NYK: Josh Hart (out); Andre Drummond (out) (+0.7)<br>MIL: Jaime Jaquez Jr. (day-to-day); Myles Turner (out); Kasparas Jakucionis (out) (+0.0) | no edge | no edge | no edge |
| 8:00 PM | LAL @ NOP | LAL 118, NOP 110 | LAL 73% | LAL -270 / NOP +270<br>posted LAL -378 / NOP +299 | LAL -8.4 / LAL -8.5 (fav covers 50%) | 228.4 / 228.5 (over 49%) | 104–133 / 96–125 | 4% | LAL: Matisse Thybulle (day-to-day) (+0.0)<br>NOP: Trey Murphy III (day-to-day); Herbert Jones (day-to-day); Dejounte Murray (out); Yves Missi (day-to-day) (-0.1) | no edge | no edge | no edge |
| 8:00 PM | BKN @ OKC | BKN 105, OKC 116 | OKC 80% | BKN +400 / OKC -400<br>posted BKN +455 / OKC -620 | OKC -11.1 / OKC -11.5 (fav covers 48%) | 221.4 / 221.5 (over 49%) | 91–120 / 102–130 | 4% | BKN: Nolan Traore (out); Moritz Wagner (out) (+0.9)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Cason Wallace (out); Jaylin Williams (out) (-0.5) | no edge | no edge | no edge |
| 8:00 PM | IND @ ATL | IND 112, ATL 118 | ATL 67% | IND +205 / ATL -205<br>posted IND +196 / ATL -237 | ATL -6 / ATL -6.5 (fav covers 49%) | 229.5 / 229.5 (over 49%) | 97–127 / 103–132 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out) (+0.0)<br>ATL: CJ McCollum (out); Jock Landale (out) (+1.3) | no edge | no edge | no edge |
| 8:00 PM | TOR @ SAS | TOR 101, SAS 114 | SAS 85% | TOR +570 / SAS -570<br>posted TOR +471 / SAS -650 | SAS -13.6 / SAS -13.5 (fav covers 49%) | 215.2 / 215.5 (over 49%) | 87–115 / 100–128 | 3% | TOR: RJ Barrett (out); Kawhi Leonard (out) (-2.8)<br>SAS: Stephon Castle (out); Julian Champagnie (day-to-day); Tobias Harris (out) (+1.6) | no edge | no edge | no edge |
| 9:00 PM | SAC @ PHX | SAC 107, PHX 117 | PHX 77% | SAC +345 / PHX -345<br>posted SAC +320 / PHX -408 | PHX -10.1 / PHX -10.5 (fav covers 48%) | 223.5 / 223.5 (over 50%) | 92–121 / 103–131 | 4% | SAC: Zach LaVine (out) (-0.6)<br>PHX: Mark Williams (out) (+0.5) | no edge | no edge | no edge |
| 10:30 PM | MIN @ LAC | MIN 111, LAC 106 | MIN 64% | MIN -180 / LAC +180<br>posted MIN -200 / LAC +167 | MIN -5 / MIN -5.5 (fav covers 50%) | 216.6 / 216.5 (over 49%) | 97–125 / 92–120 | 6% | MIN: Anthony Edwards (out); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.2)<br>LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.9) | no edge | no edge | no edge |

## Thursday, December 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | WAS @ MIA | WAS 112, MIA 122 | MIA 76% | WAS +310 / MIA -310 | MIA -9.6 | 234.1 | 97–127 / 107–136 | 4% | WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.0) | no line yet | no line yet | no line yet |
| 8:00 PM | CLE @ CHI | CLE 119, CHI 118 | CLE 54% | CLE -120 / CHI +120 | CLE -1.4 | 236.6 | 104–134 / 102–133 | 4% | CLE: James Harden (out); Evan Mobley (out) (-0.1)<br>CHI: Norman Powell (out); Caleb Wilson (out) (+0.6) | no line yet | no line yet | no line yet |
| 10:00 PM | UTA @ POR | UTA 107, POR 118 | POR 81% | UTA +430 / POR -430 | POR -11.6 | 225.2 | 92–122 / 104–132 | 4% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Josh Green (out); Jaren Jackson Jr. (out) (-4.9)<br>POR: Damian Lillard (out); Robert Williams III (out); Chris Youngblood (out) (-0.5) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 303 | 10.80 | 14.32 | 9.22 | 0.590 | 0.203 | 68.3% | 81.0% |
| Model only (before blending) | 303 | 11.04 | 14.39 | 9.34 | 0.604 | 0.209 | 68.0% | – |
| Elo | 303 | 11.39 | – | – | 0.630 | 0.220 | 63.4% | – |
| Final prediction, games with a line | 303 | 10.80 | 14.32 | 9.22 | 0.590 | 0.203 | 68.3% | 81.0% |
| Model only, games with a line | 303 | 11.04 | 14.39 | 9.34 | 0.604 | 0.209 | 68.0% | – |
| Betting line | 303 | 10.78 | 14.32 | 9.21 | 0.588 | 0.202 | 68.3% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.6%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, November 30

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| WAS @ CHA | 106–109 | 103–115 | 60% | CHA -3.1 / CHA -3.5 | yes |
| DEN @ DET | 109–110 | 99–112 | 55% | DET -1.5 / DET -1.5 | yes |
| OKC @ BKN | 117–108 | 109–101 | 74% | OKC -8.4 / OKC -8.5 | yes |
| LAL @ HOU | 108–114 | 105–110 | 68% | HOU -6.3 / HOU -6.5 | yes |
| BOS @ DAL | 110–107 | 125–101 | 61% | BOS -3.6 / BOS -3.5 | no |
| SAS @ MIL | 118–106 | 125–132 | 18% | SAS -12.3 / SAS -12.5 | no |
| NOP @ SAC | 115–113 | 113–105 | 55% | NOP -1.9 / NOP -2.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +7.6 | +7.7 | +3.1 | +4.5 | 100.6 | +1.7 | 1704 |
| 2 | HOU | +7.1 | +6.9 | +4.6 | +2.5 | 96.9 | -1.1 | 1644 |
| 3 | BOS | +6.6 | +6.4 | +1.8 | +4.8 | 97.2 | +0.0 | 1638 |
| 4 | LAL | +5.5 | +5.5 | +3.6 | +1.9 | 99.4 | +0.0 | 1608 |
| 5 | MIN | +4.8 | +4.9 | +1.2 | +3.6 | 103.2 | -2.3 | 1619 |
| 6 | DET | +4.3 | +4.2 | +1.3 | +3.0 | 97.2 | -1.2 | 1633 |
| 7 | NYK | +3.5 | +3.3 | -0.2 | +3.6 | 95.3 | +0.7 | 1658 |
| 8 | POR | +3.4 | +3.5 | +1.2 | +2.2 | 103.3 | -0.5 | 1612 |
| 9 | OKC | +2.4 | +2.3 | -0.3 | +2.6 | 99.1 | -0.5 | 1593 |
| 10 | MIA | +1.9 | +2.0 | +2.7 | -0.8 | 104.3 | +0.0 | 1572 |
| 11 | TOR | +1.5 | +1.5 | +1.1 | +0.4 | 96.7 | -2.7 | 1504 |
| 12 | DEN | +1.4 | +1.4 | +2.6 | -1.2 | 101.6 | +0.6 | 1546 |
| 13 | PHI | +0.6 | +0.6 | +0.9 | -0.3 | 99.1 | -0.8 | 1565 |
| 14 | ORL | +0.3 | +0.3 | -1.1 | +1.4 | 96.0 | +1.5 | 1515 |
| 15 | GSW | +0.1 | +0.1 | -0.8 | +0.9 | 98.8 | -3.1 | 1474 |
| 16 | CLE | +0.0 | +0.0 | +1.6 | -1.6 | 101.7 | -0.1 | 1537 |
| 17 | PHX | -0.1 | -0.1 | +0.4 | -0.5 | 99.7 | +0.5 | 1510 |
| 18 | MEM | -0.7 | -0.7 | +0.6 | -1.4 | 98.8 | +1.5 | 1509 |
| 19 | ATL | -1.2 | -1.3 | -1.8 | +0.6 | 105.7 | +1.3 | 1600 |
| 20 | UTA | -1.7 | -1.7 | -1.6 | -0.1 | 99.9 | -4.8 | 1345 |
| 21 | DAL | -1.7 | -1.8 | -1.3 | -0.5 | 101.9 | +1.2 | 1483 |
| 22 | IND | -2.0 | -2.1 | -0.8 | -1.2 | 103.5 | +0.0 | 1360 |
| 23 | LAC | -3.8 | -3.8 | -1.9 | -1.9 | 99.6 | +0.9 | 1412 |
| 24 | CHI | -4.0 | -4.2 | -1.6 | -2.4 | 103.6 | +0.6 | 1421 |
| 25 | NOP | -4.5 | -4.6 | -1.8 | -2.7 | 102.9 | -0.1 | 1369 |
| 26 | CHA | -4.8 | -4.5 | -3.4 | -1.4 | 93.6 | -0.2 | 1441 |
| 27 | MIL | -5.3 | -5.5 | -1.8 | -3.5 | 102.8 | +0.0 | 1346 |
| 28 | WAS | -5.4 | -5.4 | -2.3 | -3.2 | 99.3 | +0.0 | 1325 |
| 29 | BKN | -7.0 | -6.9 | -1.8 | -5.2 | 98.3 | +0.9 | 1315 |
| 30 | SAC | -8.6 | -8.7 | -4.3 | -4.3 | 100.7 | -0.6 | 1292 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.7 | +2.6 | +6.1 | 33 |
| 2 | Alex Caruso | OKC | +5.5 | +0.5 | +5.0 | 23 |
| 3 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.0 | +0.1 | 36 |
| 4 | Giannis Antetokounmpo | MIA | +4.8 | +4.2 | +0.6 | 32 |
| 5 | Nikola Jokic | DEN | +4.6 | +4.3 | +0.4 | 37 |
| 6 | Kawhi Leonard | TOR | +4.5 | +3.6 | +0.9 | 30 |
| 7 | Luka Doncic | LAL | +3.9 | +4.4 | -0.5 | 37 |
| 8 | Kyrie Irving | DAL | +3.9 | +3.6 | +0.3 | 31 |
| 9 | Joel Embiid | PHI | +3.2 | +1.9 | +1.3 | 31 |
| 10 | Dyson Daniels | ATL | +3.0 | +0.3 | +2.7 | 34 |
| 11 | Derrick White | BOS | +2.9 | +0.4 | +2.5 | 29 |
| 12 | Fred VanVleet | HOU | +2.4 | +2.0 | +0.4 | 30 |
| 13 | Neemias Queta | BOS | +2.4 | +0.3 | +2.1 | 24 |
| 14 | Franz Wagner | ORL | +2.3 | +1.4 | +0.9 | 35 |
| 15 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 16 | Ausar Thompson | DET | +2.2 | +0.3 | +1.9 | 31 |
| 17 | Chet Holmgren | OKC | +2.1 | +0.0 | +2.1 | 30 |
| 18 | Marcus Smart | HOU | +2.1 | +0.4 | +1.7 | 22 |
| 19 | Bam Adebayo | MIA | +2.1 | +1.6 | +0.5 | 36 |
| 20 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.5 | 30 |
| 21 | Josh Green | UTA | +1.9 | +0.7 | +1.3 | 25 |
| 22 | Damian Lillard | POR | +1.9 | +2.0 | -0.2 | 32 |
| 23 | Pascal Siakam | IND | +1.8 | +1.2 | +0.6 | 30 |
| 24 | Ty Jerome | MEM | +1.7 | +2.4 | -0.7 | 27 |
| 25 | Herbert Jones | NOP | +1.7 | -1.4 | +3.2 | 30 |
| 26 | Kevin Durant | HOU | +1.7 | +3.5 | -1.8 | 31 |
| 27 | Jrue Holiday | POR | +1.7 | +0.7 | +1.0 | 32 |
| 28 | Paul George | BOS | +1.6 | +0.4 | +1.2 | 29 |
| 29 | Karl-Anthony Towns | NYK | +1.5 | +1.8 | -0.3 | 33 |
| 30 | Austin Reaves | LAL | +1.5 | +2.7 | -1.2 | 37 |

## Current model fit

- Fitted on 5585 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
