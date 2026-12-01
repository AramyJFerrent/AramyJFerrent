# NBA score predictions

Updated Tue Dec 01, 2026 11:59 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | IND @ CLE | IND 118, CLE 121 | CLE 60% | IND +155 / CLE -155<br>posted IND +131 / CLE -155 | CLE -3.5 / CLE -3.5 (fav covers 52%) | 238.7 / 238.5 (over 50%) | 103–133 / 107–136 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); T.J. McConnell (day-to-day) (+0.0)<br>CLE: Evan Mobley (out) (-0.4) | no edge | no edge | no edge |
| 7:00 PM | MEM @ PHI | MEM 111, PHI 114 | PHI 59% | MEM +145 / PHI -145<br>posted MEM +150 / PHI -179 | PHI -3 / PHI -3.5 (fav covers 50%) | 225.8 / 225.5 (over 49%) | 97–126 / 100–129 | 6% | MEM: Cameron Boozer (out); Isaiah Stewart (day-to-day); Jerami Grant (out); Scotty Pippen Jr. (out); Zach Edey (out) (+1.4)<br>PHI: Dean Wade (out); Jaylen Brown (out); Dominick Barlow (day-to-day) (-0.8) | no edge | no edge | no edge |
| 7:30 PM | ATL @ MIA | ATL 116, MIA 118 | MIA 55% | ATL +125 / MIA -125<br>posted ATL +100 / MIA -119 | MIA -1.8 / MIA -1.5 (fav covers 52%) | 233.6 / 233.5 (over 49%) | 101–131 / 103–132 | 5% | ATL: CJ McCollum (out); Jock Landale (out) (+1.3)<br>MIA: Giannis Antetokounmpo (day-to-day); Pelle Larsson (day-to-day) (-1.0) | no edge | no edge | no edge |
| 8:00 PM | NYK @ CHI | NYK 115, CHI 107 | NYK 73% | NYK -270 / CHI +270<br>posted NYK -324 / CHI +261 | NYK -8 / NYK -8.5 (fav covers 49%) | 222.4 / 222.5 (over 49%) | 101–129 / 93–122 | 5% | NYK: Josh Hart (day-to-day); Andre Drummond (out) (+0.6)<br>CHI: Norman Powell (out); Josh Giddey (day-to-day); Caleb Wilson (out) (+0.3) | no edge | no edge | no edge |
| 8:30 PM | TOR @ HOU | TOR 105, HOU 110 | HOU 67% | TOR +200 / HOU -200<br>posted TOR +180 / HOU -217 | HOU -5.6 / HOU -5.5 (fav covers 52%) | 214.8 / 214.5 (over 49%) | 90–119 / 96–124 | 5% | TOR: RJ Barrett (out); Kawhi Leonard (out); Allen Graves (day-to-day) (-2.5)<br>HOU: Fred VanVleet (day-to-day) (-0.3) | no edge | no edge | no edge |
| 9:00 PM | LAC @ PHX | LAC 108, PHX 114 | PHX 69% | LAC +220 / PHX -220<br>posted LAC +206 / PHX -249 | PHX -6.4 / PHX -6.5 (fav covers 51%) | 221.5 / 221.5 (over 49%) | 93–122 / 100–128 | 5% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (day-to-day) (+0.6)<br>PHX: Mark Williams (out) (+0.5) | no edge | no edge | no edge |
| 10:00 PM | UTA @ GSW | UTA 106, GSW 110 | GSW 63% | UTA +170 / GSW -170<br>posted UTA +155 / GSW -185 | GSW -4.2 / GSW -4.5 (fav covers 51%) | 215.6 / 215.5 (over 49%) | 91–120 / 96–124 | 5% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out) (-3.0)<br>GSW: Brandin Podziemski (day-to-day); Moses Moody (out); De'Anthony Melton (day-to-day); Jimmy Butler III (out); Kristaps Porzingis (out); Stephen Curry (out); Gui Santos (day-to-day) (-3.6) | no edge | no edge | no edge |
| 11:00 PM | MIN @ POR | MIN 107, POR 109 | POR 56% | MIN +130 / POR -130<br>posted MIN +125 / POR -148 | POR -2.3 / POR -2.5 (fav covers 50%) | 215.8 / 215.5 (over 50%) | 93–121 / 95–123 | 6% | MIN: Anthony Edwards (out); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.3)<br>POR: Damian Lillard (out); Deni Avdija (day-to-day); Robert Williams III (day-to-day); Chris Youngblood (out) (-0.3) | no edge | no edge | no edge |

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | MEM @ DET | MEM 107, DET 113 | DET 68% | MEM +210 / DET -210 | DET -6.1 | 220.3 | 93–121 / 99–127 | 5% | MEM: Cameron Boozer (out); Isaiah Stewart (day-to-day); Jerami Grant (out); Scotty Pippen Jr. (out); Zach Edey (out) (+1.4)<br>DET: Cade Cunningham (out); Kevin Huerter (day-to-day); Jalen Duren (out); Paul Reed (day-to-day) (-1.2) | no line yet | no line yet | no line yet |
| 7:00 PM | DEN @ PHI | DEN 117, PHI 116 | DEN 53% | DEN -115 / PHI +115 | DEN -1.2 | 232.6 | 102–132 / 101–130 | 6% | DEN: Jamal Murray (day-to-day); Christian Braun (day-to-day); Aaron Gordon (day-to-day); DeMar DeRozan (day-to-day); Spencer Jones (day-to-day) (-0.2)<br>PHI: Dean Wade (out); Jaylen Brown (out); Dominick Barlow (day-to-day) (-0.8) | no line yet | no line yet | no line yet |
| 7:30 PM | CHA @ BOS | CHA 98, BOS 111 | BOS 84% | CHA +520 / BOS -520 | BOS -12.8 | 209.2 | 84–112 / 97–125 | 4% | CHA: Dennis Schroder (out); Kon Knueppel (out) (-0.2)<br>BOS: Paul George (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 8:00 PM | ORL @ DAL | ORL 110, DAL 109 | ORL 52% | ORL -110 / DAL +110 | ORL -0.6 | 219.6 | 96–124 / 95–124 | 6% | ORL: Paolo Banchero (out); Kevin Porter Jr. (day-to-day) (+1.6)<br>DAL: Caleb Martin (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+1.1) | no line yet | no line yet | no line yet |
| 8:00 PM | NYK @ MIL | NYK 114, MIL 109 | NYK 64% | NYK -180 / MIL +180 | NYK -5.3 | 222.7 | 100–128 / 94–123 | 5% | NYK: Josh Hart (day-to-day); Andre Drummond (out) (+0.6)<br>MIL: Jaime Jaquez Jr. (day-to-day); Myles Turner (out); Kasparas Jakucionis (out) (+0.0) | no line yet | no line yet | no line yet |
| 8:00 PM | LAL @ NOP | LAL 119, NOP 111 | LAL 74% | LAL -280 / NOP +280 | LAL -8.5 | 230.5 | 105–134 / 96–126 | 4% | NOP: Trey Murphy III (day-to-day); Herbert Jones (day-to-day); Dejounte Murray (out); Yves Missi (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 8:00 PM | BKN @ OKC | BKN 106, OKC 119 | OKC 81% | BKN +430 / OKC -430 | OKC -12.2 | 225.0 | 92–121 / 104–133 | 4% | BKN: Nolan Traore (out); Moritz Wagner (out) (+0.9)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Aday Mara (out); Cason Wallace (out); Jaylin Williams (out) (+1.8) | no line yet | no line yet | no line yet |
| 8:00 PM | IND @ ATL | IND 114, ATL 119 | ATL 63% | IND +170 / ATL -170 | ATL -4.5 | 232.7 | 100–129 / 104–133 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); T.J. McConnell (day-to-day) (+0.0)<br>ATL: CJ McCollum (out); Jock Landale (out) (+1.3) | no line yet | no line yet | no line yet |
| 8:00 PM | TOR @ SAS | TOR 104, SAS 116 | SAS 82% | TOR +440 / SAS -440 | SAS -11.8 | 220.0 | 90–118 / 102–130 | 4% | TOR: RJ Barrett (out); Kawhi Leonard (out); Allen Graves (day-to-day) (-2.5)<br>SAS: Victor Wembanyama (day-to-day); Tobias Harris (out); Dylan Harper (day-to-day) (-0.6) | no line yet | no line yet | no line yet |
| 9:00 PM | SAC @ PHX | SAC 109, PHX 118 | PHX 75% | SAC +295 / PHX -295 | PHX -9 | 226.4 | 94–123 / 103–132 | 5% | SAC: Maxime Raynaud (out); Zach LaVine (out) (+0.1)<br>PHX: Mark Williams (out) (+0.5) | no line yet | no line yet | no line yet |
| 10:30 PM | MIN @ LAC | MIN 113, LAC 109 | MIN 61% | MIN -160 / LAC +160 | MIN -3.8 | 221.4 | 98–127 / 94–123 | 5% | MIN: Anthony Edwards (out); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.2)<br>LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (day-to-day) (+0.6) | no line yet | no line yet | no line yet |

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
| 1 | SAS | +7.6 | +7.7 | +3.1 | +4.5 | 100.6 | -0.6 | 1704 |
| 2 | HOU | +7.1 | +6.9 | +4.6 | +2.5 | 96.9 | -0.3 | 1644 |
| 3 | BOS | +6.6 | +6.4 | +1.8 | +4.8 | 97.2 | -0.2 | 1638 |
| 4 | LAL | +5.5 | +5.5 | +3.6 | +1.9 | 99.5 | +0.0 | 1608 |
| 5 | MIN | +4.8 | +4.9 | +1.2 | +3.6 | 103.2 | -2.3 | 1619 |
| 6 | DET | +4.3 | +4.2 | +1.3 | +3.0 | 97.2 | -1.2 | 1633 |
| 7 | NYK | +3.5 | +3.3 | -0.2 | +3.6 | 95.3 | +0.5 | 1658 |
| 8 | POR | +3.4 | +3.5 | +1.2 | +2.2 | 103.3 | -0.3 | 1612 |
| 9 | OKC | +2.4 | +2.3 | -0.3 | +2.6 | 99.1 | +1.8 | 1593 |
| 10 | MIA | +1.9 | +2.0 | +2.7 | -0.8 | 104.3 | -1.0 | 1572 |
| 11 | TOR | +1.5 | +1.5 | +1.1 | +0.4 | 96.6 | -2.5 | 1504 |
| 12 | DEN | +1.4 | +1.4 | +2.6 | -1.2 | 101.6 | -0.2 | 1546 |
| 13 | PHI | +0.6 | +0.6 | +0.9 | -0.3 | 99.1 | -0.8 | 1565 |
| 14 | ORL | +0.3 | +0.3 | -1.1 | +1.4 | 96.0 | +1.6 | 1515 |
| 15 | GSW | +0.1 | +0.1 | -0.8 | +0.9 | 98.8 | -3.6 | 1474 |
| 16 | CLE | +0.0 | +0.0 | +1.6 | -1.6 | 101.7 | -0.4 | 1537 |
| 17 | PHX | -0.1 | -0.1 | +0.4 | -0.5 | 99.7 | +0.5 | 1510 |
| 18 | MEM | -0.7 | -0.7 | +0.6 | -1.4 | 98.8 | +1.4 | 1509 |
| 19 | ATL | -1.2 | -1.3 | -1.8 | +0.6 | 105.8 | +1.3 | 1600 |
| 20 | UTA | -1.7 | -1.7 | -1.6 | -0.1 | 99.8 | -3.0 | 1345 |
| 21 | DAL | -1.7 | -1.8 | -1.3 | -0.5 | 101.9 | +1.2 | 1483 |
| 22 | IND | -2.0 | -2.1 | -0.8 | -1.2 | 103.5 | +0.0 | 1360 |
| 23 | LAC | -3.8 | -3.8 | -1.9 | -1.9 | 99.6 | +0.6 | 1412 |
| 24 | CHI | -4.0 | -4.2 | -1.6 | -2.4 | 103.6 | +0.3 | 1421 |
| 25 | NOP | -4.5 | -4.6 | -1.8 | -2.7 | 102.9 | -0.2 | 1369 |
| 26 | CHA | -4.8 | -4.5 | -3.5 | -1.4 | 93.5 | -0.2 | 1441 |
| 27 | MIL | -5.3 | -5.5 | -1.8 | -3.5 | 102.8 | +0.0 | 1346 |
| 28 | WAS | -5.4 | -5.4 | -2.3 | -3.2 | 99.3 | +0.0 | 1325 |
| 29 | BKN | -7.0 | -6.9 | -1.8 | -5.2 | 98.3 | +0.9 | 1315 |
| 30 | SAC | -8.6 | -8.7 | -4.3 | -4.3 | 100.7 | +0.1 | 1292 |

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
| 7 | Luka Doncic | LAL | +4.0 | +4.4 | -0.5 | 37 |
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
| 20 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.4 | 30 |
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
