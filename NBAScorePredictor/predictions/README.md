# NBA score predictions

Updated Wed Dec 02, 2026 05:22 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | MEM @ DET | MEM 106, DET 110 | DET 62% | MEM +165 / DET -165<br>posted MEM +136 / DET -161 | DET -3.8 / DET -3.5 (fav covers 53%) | 215.6 / 215.5 (over 50%) | 92–120 / 96–124 | 5% | MEM: Cameron Boozer (out); Jerami Grant (out); Scotty Pippen Jr. (out) (+2.1)<br>DET: Cade Cunningham (out); Kevin Huerter (day-to-day); Jalen Duren (out); Paul Reed (day-to-day) (-1.3) | no edge | no edge | no edge |
| 7:00 PM | DEN @ PHI | DEN 118, PHI 110 | DEN 72% | DEN -255 / PHI +255<br>posted DEN -289 / PHI +235 | DEN -7.8 / DEN -8.5 (fav covers 48%) | 227.6 / 227.5 (over 50%) | 103–132 / 96–125 | 4% | DEN: Christian Braun (day-to-day); Spencer Jones (out) (+0.6)<br>PHI: LeBron James (day-to-day); Joel Embiid (out); Dean Wade (out); Jaylen Brown (out); Dominick Barlow (out) (-4.0) | no edge | no edge | no edge |
| 7:30 PM | CHA @ BOS | CHA 96, BOS 108 | BOS 84% | CHA +510 / BOS -510<br>posted CHA +443 / BOS -598 | BOS -12.6 / BOS -12.5 (fav covers 49%) | 204.3 / 204.5 (over 48%) | 82–110 / 95–122 | 4% | CHA: Dennis Schroder (out); Kon Knueppel (out) (-0.2) | no edge | no edge | no edge |
| 8:00 PM | ORL @ DAL | ORL 109, DAL 110 | DAL 52% | ORL +110 / DAL -110<br>posted ORL -108 / DAL -109 | DAL -1 / DAL -1.5 (fav covers 50%) | 219.6 / 219.5 (over 50%) | 95–124 / 96–125 | 5% | ORL: Paolo Banchero (out) (+1.6)<br>DAL: Caleb Martin (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+1.2) | no edge | no edge | no edge |
| 8:00 PM | NYK @ MIL | NYK 115, MIL 108 | NYK 70% | NYK -240 / MIL +240<br>posted NYK -284 / MIL +231 | NYK -7 / NYK -7.5 (fav covers 49%) | 222.4 / 222.5 (over 49%) | 101–129 / 93–122 | 4% | NYK: Josh Hart (day-to-day); Andre Drummond (out) (+0.6)<br>MIL: Jaime Jaquez Jr. (day-to-day); Myles Turner (out); Cormac Ryan (day-to-day); Kasparas Jakucionis (out) (+0.1) | no edge | no edge | no edge |
| 8:00 PM | LAL @ NOP | LAL 120, NOP 111 | LAL 73% | LAL -275 / NOP +275<br>posted LAL -326 / NOP +262 | LAL -8.6 / LAL -8.5 (fav covers 51%) | 230.5 / 230.5 (over 49%) | 106–134 / 96–126 | 4% | NOP: Trey Murphy III (day-to-day); Herbert Jones (out); Dejounte Murray (out); Yves Missi (day-to-day) (-1.3) | no edge | no edge | no edge |
| 8:00 PM | BKN @ OKC | BKN 106, OKC 118 | OKC 82% | BKN +445 / OKC -445<br>posted BKN +427 / OKC -570 | OKC -11.9 / OKC -12.5 (fav covers 47%) | 223.2 / 223.5 (over 48%) | 91–120 / 104–132 | 3% | BKN: Nolan Traore (out); Moritz Wagner (out) (+0.9)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Cason Wallace (out); Jaylin Williams (out) (-0.5) | no edge | no edge | no edge |
| 8:00 PM | IND @ ATL | IND 111, ATL 116 | ATL 65% | IND +180 / ATL -180<br>posted IND +196 / ATL -237 | ATL -5 / ATL -5.5 (fav covers 49%) | 227.5 / 227.5 (over 49%) | 97–126 / 102–131 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); T.J. McConnell (out) (+0.4)<br>ATL: CJ McCollum (out); Jock Landale (out) (+1.3) | no edge | no edge | no edge |
| 8:00 PM | TOR @ SAS | TOR 100, SAS 114 | SAS 87% | TOR +680 / SAS -680<br>posted TOR +580 / SAS -840 | SAS -14.8 / SAS -14.5 (fav covers 49%) | 214.2 / 214.5 (over 49%) | 85–114 / 101–128 | 3% | TOR: Scottie Barnes (day-to-day); RJ Barrett (out); Immanuel Quickley (out); Kawhi Leonard (out); Collin Murray-Boyles (out) (-4.5)<br>SAS: Stephon Castle (out); Julian Champagnie (day-to-day); Tobias Harris (out) (+1.7) | no edge | no edge | no edge |
| 9:00 PM | SAC @ PHX | SAC 106, PHX 115 | PHX 76% | SAC +315 / PHX -315<br>posted SAC +282 / PHX -352 | PHX -9.3 / PHX -9.5 (fav covers 49%) | 221.5 / 221.5 (over 50%) | 92–121 / 101–129 | 4% | SAC: Zach LaVine (out) (-0.6)<br>PHX: Jalen Green (day-to-day); Mark Williams (out) (+0.8) | no edge | no edge | no edge |
| 10:30 PM | MIN @ LAC | MIN 110, LAC 106 | MIN 62% | MIN -165 / LAC +165<br>posted MIN -197 / LAC +164 | MIN -4.3 / MIN -4.5 (fav covers 51%) | 216.4 / 216.5 (over 49%) | 96–124 / 92–120 | 5% | MIN: Anthony Edwards (out); LaMelo Ball (out); Rudy Gobert (day-to-day); Donte DiVincenzo (out); Jaylen Clark (out) (-2.5)<br>LAC: Rui Hachimura (day-to-day); Brandon Ingram (out); Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.1) | no edge | no edge | no edge |

## Thursday, December 3

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | WAS @ MIA | WAS 111, MIA 121 | MIA 76% | WAS +320 / MIA -320 | MIA -9.8 | 232.7 | 97–126 / 107–136 | 4% | WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.0) | no line yet | no line yet | no line yet |
| 8:00 PM | CLE @ CHI | CLE 120, CHI 119 | CLE 52% | CLE -110 / CHI +110 | CLE -0.7 | 238.7 | 105–134 / 104–134 | 5% | CLE: James Harden (day-to-day); Evan Mobley (out) (-0.3)<br>CHI: Norman Powell (out); Caleb Wilson (out) (+0.6) | no line yet | no line yet | no line yet |
| 10:00 PM | UTA @ POR | UTA 108, POR 118 | POR 77% | UTA +340 / POR -340 | POR -9.8 | 226.6 | 94–123 / 104–132 | 4% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (day-to-day); Jaren Jackson Jr. (out); Josh Green (day-to-day) (-2.8)<br>POR: Damian Lillard (out); Robert Williams III (day-to-day); Chris Youngblood (out) (-0.2) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 311 | 10.77 | 14.37 | 9.23 | 0.597 | 0.206 | 67.5% | 81.0% |
| Model only (before blending) | 311 | 11.00 | 14.45 | 9.36 | 0.609 | 0.211 | 67.2% | – |
| Elo | 311 | 11.36 | – | – | 0.638 | 0.224 | 62.7% | – |
| Final prediction, games with a line | 311 | 10.77 | 14.37 | 9.23 | 0.597 | 0.206 | 67.5% | 81.0% |
| Model only, games with a line | 311 | 11.00 | 14.45 | 9.36 | 0.609 | 0.211 | 67.2% | – |
| Betting line | 311 | 10.75 | 14.37 | 9.22 | 0.595 | 0.205 | 67.5% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.5%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 1

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| IND @ CLE | 118–121 | 124–107 | 40% | CLE -3.5 / CLE -3.5 | yes |
| MEM @ PHI | 111–114 | 97–103 | 59% | PHI -3 / PHI -3.5 | yes |
| ATL @ MIA | 116–118 | 100–105 | 55% | MIA -1.8 / MIA -1.5 | no |
| NYK @ CHI | 115–107 | 117–123 | 27% | NYK -8 / NYK -8.5 | no |
| TOR @ HOU | 105–110 | 114–119 | 67% | HOU -5.6 / HOU -5.5 | yes |
| LAC @ PHX | 108–114 | 104–94 | 31% | PHX -6.4 / PHX -6.5 | no |
| UTA @ GSW | 106–110 | 114–110 | 37% | GSW -4.2 / GSW -4.5 | yes |
| MIN @ POR | 107–109 | 113–104 | 44% | POR -2.3 / POR -2.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +7.6 | +7.6 | +3.1 | +4.5 | 100.6 | +1.7 | 1704 |
| 2 | HOU | +7.2 | +7.0 | +5.0 | +2.2 | 97.3 | -0.3 | 1647 |
| 3 | BOS | +6.5 | +6.4 | +1.8 | +4.8 | 97.2 | +0.0 | 1638 |
| 4 | LAL | +5.4 | +5.4 | +3.6 | +1.8 | 99.3 | +0.0 | 1608 |
| 5 | MIN | +4.9 | +5.1 | +1.3 | +3.6 | 102.7 | -2.5 | 1631 |
| 6 | DET | +4.3 | +4.2 | +1.3 | +3.0 | 97.3 | -1.2 | 1633 |
| 7 | NYK | +3.3 | +3.2 | -0.1 | +3.4 | 95.9 | +0.6 | 1645 |
| 8 | POR | +3.1 | +3.2 | +1.2 | +1.9 | 102.8 | -0.2 | 1600 |
| 9 | OKC | +2.3 | +2.3 | -0.3 | +2.6 | 99.3 | -0.5 | 1593 |
| 10 | MIA | +2.1 | +2.2 | +2.5 | -0.4 | 103.7 | +0.0 | 1578 |
| 11 | TOR | +1.7 | +1.6 | +1.3 | +0.4 | 96.9 | -4.4 | 1501 |
| 12 | PHI | +1.5 | +1.4 | +1.0 | +0.5 | 98.9 | -4.0 | 1570 |
| 13 | DEN | +1.3 | +1.3 | +2.6 | -1.3 | 101.4 | +0.6 | 1546 |
| 14 | ORL | +0.3 | +0.3 | -1.1 | +1.4 | 95.9 | +1.5 | 1515 |
| 15 | GSW | -0.1 | -0.1 | -0.9 | +0.8 | 99.9 | -3.2 | 1463 |
| 16 | CLE | -0.5 | -0.5 | +1.4 | -1.9 | 101.3 | -0.3 | 1508 |
| 17 | PHX | -0.5 | -0.5 | +0.0 | -0.5 | 99.2 | +0.8 | 1493 |
| 18 | MEM | -0.8 | -0.8 | +0.3 | -1.1 | 98.6 | +2.1 | 1504 |
| 19 | ATL | -1.2 | -1.3 | -2.0 | +0.8 | 105.1 | +1.4 | 1594 |
| 20 | IND | -1.4 | -1.4 | -0.5 | -0.9 | 103.1 | +0.4 | 1389 |
| 21 | DAL | -1.8 | -1.8 | -1.2 | -0.5 | 101.8 | +1.2 | 1483 |
| 22 | UTA | -2.1 | -2.1 | -1.7 | -0.4 | 101.0 | -2.8 | 1357 |
| 23 | LAC | -3.5 | -3.5 | -2.0 | -1.5 | 99.0 | +0.1 | 1429 |
| 24 | CHI | -3.9 | -4.1 | -1.3 | -2.7 | 104.2 | +0.6 | 1434 |
| 25 | NOP | -4.5 | -4.6 | -1.7 | -2.8 | 102.9 | -1.3 | 1369 |
| 26 | CHA | -4.8 | -4.5 | -3.4 | -1.4 | 93.7 | -0.2 | 1441 |
| 27 | MIL | -5.3 | -5.5 | -1.8 | -3.6 | 102.8 | +0.1 | 1346 |
| 28 | WAS | -5.5 | -5.4 | -2.3 | -3.2 | 99.3 | +0.0 | 1325 |
| 29 | BKN | -7.0 | -6.9 | -1.8 | -5.2 | 98.3 | +0.9 | 1315 |
| 30 | SAC | -8.6 | -8.7 | -4.3 | -4.4 | 100.7 | -0.6 | 1292 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.7 | +2.6 | +6.1 | 33 |
| 2 | Alex Caruso | OKC | +5.5 | +0.5 | +5.0 | 23 |
| 3 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.0 | +0.1 | 36 |
| 4 | Giannis Antetokounmpo | MIA | +4.7 | +4.2 | +0.5 | 32 |
| 5 | Nikola Jokic | DEN | +4.6 | +4.3 | +0.3 | 37 |
| 6 | Kawhi Leonard | TOR | +4.5 | +3.6 | +0.9 | 30 |
| 7 | Luka Doncic | LAL | +3.9 | +4.4 | -0.5 | 37 |
| 8 | Kyrie Irving | DAL | +3.9 | +3.6 | +0.3 | 31 |
| 9 | Joel Embiid | PHI | +3.2 | +1.7 | +1.5 | 33 |
| 10 | Derrick White | BOS | +2.9 | +0.4 | +2.5 | 29 |
| 11 | Dyson Daniels | ATL | +2.8 | +0.0 | +2.8 | 34 |
| 12 | Fred VanVleet | HOU | +2.4 | +2.0 | +0.4 | 30 |
| 13 | Bam Adebayo | MIA | +2.4 | +1.6 | +0.8 | 36 |
| 14 | Neemias Queta | BOS | +2.4 | +0.3 | +2.1 | 24 |
| 15 | Franz Wagner | ORL | +2.3 | +1.4 | +0.9 | 35 |
| 16 | Pascal Siakam | IND | +2.3 | +1.5 | +0.7 | 31 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Ausar Thompson | DET | +2.2 | +0.3 | +1.9 | 31 |
| 19 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 20 | Damian Lillard | POR | +2.0 | +2.1 | -0.1 | 32 |
| 21 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.5 | 30 |
| 22 | Kevin Durant | HOU | +2.0 | +3.7 | -1.7 | 34 |
| 23 | Herbert Jones | NOP | +1.7 | -1.4 | +3.1 | 30 |
| 24 | Marcus Smart | HOU | +1.7 | +0.2 | +1.5 | 24 |
| 25 | Karl-Anthony Towns | NYK | +1.7 | +2.0 | -0.3 | 33 |
| 26 | Paul George | BOS | +1.6 | +0.4 | +1.2 | 29 |
| 27 | Ty Jerome | MEM | +1.5 | +2.0 | -0.5 | 27 |
| 28 | Jrue Holiday | POR | +1.5 | +0.8 | +0.7 | 32 |
| 29 | Austin Reaves | LAL | +1.4 | +2.7 | -1.2 | 37 |
| 30 | Anthony Davis | WAS | +1.4 | +0.5 | +0.9 | 36 |

## Current model fit

- Fitted on 5593 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
