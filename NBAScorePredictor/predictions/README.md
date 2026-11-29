# NBA score predictions

Updated Sun Nov 29, 2026 03:16 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Sunday, November 29

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:30 PM | MIA @ CLE | MIA 121, CLE 119 | MIA 54% | MIA -115 / CLE +115<br>posted MIA -115 / CLE -103 | MIA -1.2 / MIA -1.5 (fav covers 51%) | 239.9 / 239.5 (over 50%) | 106–135 / 105–134 | 5% | CLE: Evan Mobley (out) (-0.4) | no edge | no edge | no edge |
| 4:00 PM | LAL @ MEM | LAL 116, MEM 113 | LAL 59% | LAL -145 / MEM +145<br>posted LAL -174 / MEM +146 | LAL -2.9 / LAL -3.5 (fav covers 50%) | 228.6 / 228.5 (over 49%) | 101–130 / 99–127 | 5% | MEM: Cameron Boozer (out); Isaiah Stewart (day-to-day); Jerami Grant (out); Scotty Pippen Jr. (out); Zach Edey (day-to-day) (+2.2) | no edge | no edge | no edge |
| 4:00 PM | BOS @ SAS | BOS 105, SAS 109 | SAS 63% | BOS +170 / SAS -170<br>posted BOS +160 / SAS -191 | SAS -4.1 / SAS -4.5 (fav covers 50%) | 214.9 / 214.5 (over 50%) | 91–120 / 96–123 | 6% | BOS: Mitchell Robinson (out) (+0.4)<br>SAS: Tobias Harris (out); Keldon Johnson (day-to-day) (+1.0) | no edge | no edge | no edge |
| 5:00 PM | PHX @ UTA | PHX 114, UTA 110 | PHX 63% | PHX -170 / UTA +170<br>posted PHX -205 / UTA +171 | PHX -4.3 / PHX -4.5 (fav covers 51%) | 223.5 / 223.5 (over 49%) | 100–128 / 95–124 | 5% | PHX: Mark Williams (out) (+0.5)<br>UTA: Lauri Markkanen (out); Svi Mykhailiuk (day-to-day); Mo Bamba (day-to-day); Jaren Jackson Jr. (out) (-2.6) | no edge | no edge | no edge |
| 6:00 PM | ORL @ DET | ORL 102, DET 107 | DET 65% | ORL +185 / DET -185<br>posted ORL +164 / DET -197 | DET -4.8 / DET -4.5 (fav covers 53%) | 208.4 / 208.5 (over 49%) | 88–116 / 93–120 | 5% | ORL: Paolo Banchero (out); Anthony Black (day-to-day); Kevin Porter Jr. (day-to-day) (+1.7)<br>DET: Cade Cunningham (out); Duncan Robinson (out); Jalen Duren (out) (-1.0) | no edge | no edge | no edge |
| 6:00 PM | ATL @ NYK | ATL 106, NYK 112 | NYK 66% | ATL +195 / NYK -195<br>posted ATL +196 / NYK -237 | NYK -5.4 / NYK -5.5 (fav covers 51%) | 217.6 / 217.5 (over 50%) | 92–120 / 98–125 | 5% | ATL: CJ McCollum (out); Jock Landale (out) (+1.1)<br>NYK: OG Anunoby (out); Josh Hart (day-to-day); Andre Drummond (out) (-1.3) | no edge | no edge | no edge |
| 6:00 PM | DEN @ TOR | DEN 114, TOR 110 | DEN 61% | DEN -160 / TOR +160<br>posted DEN -169 / TOR +142 | DEN -3.7 / DEN -3.5 (fav covers 52%) | 223.7 / 223.5 (over 50%) | 100–128 / 96–125 | 5% | TOR: RJ Barrett (out); Immanuel Quickley (day-to-day); Ja'Kobe Walter (day-to-day); Kawhi Leonard (out); Collin Murray-Boyles (day-to-day) (-2.9) | no edge | no edge | no edge |
| 6:00 PM | NOP @ POR | NOP 109, POR 120 | POR 78% | NOP +350 / POR -350<br>posted NOP +351 / POR -452 | POR -10.5 / POR -10.5 (fav covers 49%) | 229.0 / 229.5 (over 48%) | 95–124 / 106–134 | 3% | NOP: Dejounte Murray (out); Bennedict Mathurin (out) (+0.8)<br>POR: Damian Lillard (out); Ja Morant (out); Chris Youngblood (out) (-0.4) | no edge | no edge | no edge |
| 8:30 PM | LAC @ GSW | LAC 107, GSW 109 | GSW 57% | LAC +135 / GSW -135<br>posted LAC +130 / GSW -155 | GSW -2.4 / GSW -2.5 (fav covers 52%) | 215.5 / 215.5 (over 49%) | 92–121 / 95–123 | 5% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (day-to-day) (+0.5)<br>GSW: Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out); Stephen Curry (out); Gui Santos (day-to-day) (-3.3) | no edge | no edge | no edge |
| 9:00 PM | MIN @ SAC | MIN 114, SAC 106 | MIN 72% | MIN -255 / SAC +255<br>posted MIN -310 / SAC +251 | MIN -7.7 / MIN -7.5 (fav covers 52%) | 220.7 / 220.5 (over 50%) | 100–128 / 92–121 | 5% | MIN: Anthony Edwards (out); Rudy Gobert (day-to-day); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.9)<br>SAC: Maxime Raynaud (out); Zach LaVine (day-to-day) (+0.6) | no edge | no edge | no edge |

## Monday, November 30

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | WAS @ CHA | WAS 109, CHA 110 | CHA 54% | WAS +120 / CHA -120 | CHA -1.2 | 218.4 | 94–123 / 96–124 | 6% | WAS: Anthony Davis (day-to-day); Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (-0.5)<br>CHA: Moussa Diabate (day-to-day); Dennis Schroder (out); Kon Knueppel (out) (-0.4) | no line yet | no line yet | no line yet |
| 7:00 PM | DEN @ DET | DEN 111, DET 113 | DET 56% | DEN +130 / DET -130 | DET -1.9 | 223.6 | 96–125 / 98–127 | 5% | DET: Cade Cunningham (out); Duncan Robinson (out); Jalen Duren (out) (-1.1) | no line yet | no line yet | no line yet |
| 7:30 PM | OKC @ BKN | OKC 118, BKN 110 | OKC 73% | OKC -275 / BKN +275 | OKC -8.4 | 227.8 | 104–132 / 95–124 | 4% | OKC: Chet Holmgren (out); Jalen Williams (out); Aday Mara (out); Cason Wallace (out); Jaylin Williams (out) (+1.7)<br>BKN: Nolan Traore (out); Moritz Wagner (out) (+0.8) | no line yet | no line yet | no line yet |
| 7:30 PM | LAL @ HOU | LAL 111, HOU 117 | HOU 67% | LAL +200 / HOU -200 | HOU -5.9 | 228.4 | 97–126 / 103–131 | 5% | HOU: Steven Adams (day-to-day) (-0.1) | no line yet | no line yet | no line yet |
| 8:00 PM | BOS @ DAL | BOS 112, DAL 105 | BOS 70% | BOS -235 / DAL +235 | BOS -6.9 | 217.7 | 98–126 / 91–120 | 5% | BOS: Mitchell Robinson (out) (+0.4)<br>DAL: Kyrie Irving (out); Caleb Martin (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.1) | no line yet | no line yet | no line yet |
| 8:00 PM | SAS @ MIL | SAS 120, MIL 107 | SAS 82% | SAS -465 / MIL +465 | SAS -12.3 | 226.7 | 105–134 / 92–122 | 4% | SAS: Tobias Harris (out); Keldon Johnson (day-to-day) (+1.1)<br>MIL: Tyler Herro (day-to-day); Jaime Jaquez Jr. (day-to-day); Kyle Kuzma (day-to-day); Myles Turner (day-to-day); Kasparas Jakucionis (day-to-day) (-0.5) | no line yet | no line yet | no line yet |
| 10:00 PM | NOP @ SAC | NOP 116, SAC 115 | NOP 54% | NOP -115 / SAC +115 | NOP -1.2 | 231.3 | 102–131 / 100–130 | 5% | NOP: Dejounte Murray (out); Bennedict Mathurin (out) (+0.8)<br>SAC: Maxime Raynaud (out); Zach LaVine (day-to-day) (+0.6) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 281 | 10.74 | 14.56 | 9.32 | 0.581 | 0.199 | 68.7% | 80.8% |
| Model only (before blending) | 281 | 10.95 | 14.57 | 9.39 | 0.594 | 0.205 | 68.7% | – |
| Elo | 281 | 11.32 | – | – | 0.621 | 0.217 | 63.7% | – |
| Final prediction, games with a line | 281 | 10.74 | 14.56 | 9.32 | 0.581 | 0.199 | 68.7% | 80.8% |
| Model only, games with a line | 281 | 10.95 | 14.57 | 9.39 | 0.594 | 0.205 | 68.7% | – |
| Betting line | 281 | 10.72 | 14.56 | 9.31 | 0.578 | 0.198 | 68.7% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 5.0%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Friday, November 27

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| MIA @ NYK | 110–113 | 108–105 | 41% | NYK -2.9 / NYK -2.5 | yes |
| MIL @ DET | 105–115 | 98–113 | 78% | DET -10.1 / DET -9.5 | yes |
| PHI @ IND | 116–113 | 111–87 | 59% | PHI -3.1 / PHI -3.5 | no |
| BKN @ TOR | 105–114 | 100–124 | 74% | TOR -8.6 / TOR -9.5 | yes |
| ATL @ BOS | 107–117 | 87–86 | 23% | BOS -9.7 / BOS -9.5 | no |
| MEM @ MIN | 108–111 | 114–109 | 42% | MIN -2.8 / MIN -2.5 | yes |
| DAL @ PHX | 111–115 | 113–109 | 38% | PHX -4.3 / PHX -4.5 | yes |
| LAL @ SAS | 110–116 | 96–99 | 67% | SAS -6.2 / SAS -6.5 | no |
| DEN @ UTA | 121–112 | 120–107 | 75% | DEN -8.9 / DEN -9.5 | yes |
| NOP @ LAC | 114–116 | 105–104 | 43% | LAC -2.4 / LAC -2.5 | yes |
| GSW @ POR | 104–112 | 94–116 | 73% | POR -8.2 / POR -8.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +7.7 | +7.7 | +2.6 | +5.1 | 99.7 | +1.0 | 1715 |
| 2 | BOS | +7.5 | +7.2 | +2.3 | +5.2 | 96.0 | +0.4 | 1632 |
| 3 | HOU | +6.6 | +6.5 | +4.4 | +2.2 | 98.2 | -0.1 | 1623 |
| 4 | MIN | +5.1 | +5.2 | +1.3 | +3.8 | 102.6 | -2.9 | 1614 |
| 5 | DET | +5.0 | +4.8 | +1.7 | +3.3 | 97.5 | -1.0 | 1642 |
| 6 | LAL | +4.3 | +4.3 | +3.1 | +1.2 | 101.3 | +0.0 | 1604 |
| 7 | NYK | +4.3 | +4.0 | +0.0 | +4.3 | 95.0 | -1.2 | 1691 |
| 8 | DEN | +4.1 | +4.1 | +4.5 | -0.4 | 101.2 | +0.0 | 1565 |
| 9 | POR | +3.7 | +3.8 | +1.9 | +1.8 | 102.6 | -0.4 | 1611 |
| 10 | PHI | +2.2 | +2.2 | +1.7 | +0.4 | 99.5 | -0.7 | 1581 |
| 11 | OKC | +2.1 | +2.1 | -0.4 | +2.5 | 101.3 | +1.7 | 1606 |
| 12 | MIA | +1.3 | +1.4 | +2.5 | -1.1 | 104.0 | +0.0 | 1563 |
| 13 | TOR | +0.9 | +0.9 | +0.9 | +0.0 | 96.5 | -2.8 | 1491 |
| 14 | PHX | +0.0 | +0.0 | +0.4 | -0.4 | 100.5 | +0.5 | 1523 |
| 15 | CLE | +0.0 | +0.0 | +1.7 | -1.7 | 101.3 | -0.4 | 1546 |
| 16 | GSW | -0.2 | -0.2 | -0.8 | +0.7 | 99.3 | -3.2 | 1472 |
| 17 | MEM | -0.7 | -0.7 | +1.0 | -1.7 | 99.4 | +2.1 | 1517 |
| 18 | ORL | -0.9 | -0.9 | -1.9 | +1.0 | 97.9 | +1.7 | 1485 |
| 19 | DAL | -1.1 | -1.1 | -0.8 | -0.2 | 101.3 | -2.1 | 1498 |
| 20 | ATL | -1.8 | -1.9 | -2.4 | +0.6 | 105.2 | +1.1 | 1567 |
| 21 | UTA | -2.0 | -2.0 | -2.3 | +0.2 | 100.6 | -2.6 | 1333 |
| 22 | IND | -2.4 | -2.5 | -1.1 | -1.3 | 104.6 | -0.1 | 1362 |
| 23 | CHI | -3.8 | -4.0 | -1.4 | -2.5 | 104.9 | +0.4 | 1419 |
| 24 | LAC | -4.1 | -4.1 | -2.0 | -2.2 | 99.8 | +0.5 | 1415 |
| 25 | WAS | -4.7 | -4.7 | -1.9 | -2.8 | 101.2 | -0.5 | 1345 |
| 26 | NOP | -5.1 | -5.2 | -1.8 | -3.3 | 102.7 | +0.8 | 1361 |
| 27 | CHA | -5.4 | -5.1 | -4.3 | -1.1 | 94.5 | -0.4 | 1444 |
| 28 | MIL | -6.7 | -6.9 | -2.8 | -3.9 | 103.1 | -0.5 | 1309 |
| 29 | BKN | -7.6 | -7.6 | -2.5 | -5.1 | 99.7 | +0.8 | 1309 |
| 30 | SAC | -8.1 | -8.2 | -3.7 | -4.4 | 101.0 | +0.6 | 1307 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.4 | +2.4 | +6.0 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.5 | +5.4 | +0.2 | 37 |
| 3 | Alex Caruso | OKC | +5.5 | +0.1 | +5.4 | 20 |
| 4 | Nikola Jokic | DEN | +5.1 | +4.7 | +0.4 | 37 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 6 | Giannis Antetokounmpo | MIA | +4.5 | +4.2 | +0.3 | 33 |
| 7 | Kyrie Irving | DAL | +4.2 | +3.9 | +0.3 | 32 |
| 8 | Luka Doncic | LAL | +3.7 | +4.6 | -0.9 | 37 |
| 9 | Joel Embiid | PHI | +3.2 | +1.9 | +1.2 | 31 |
| 10 | Derrick White | BOS | +2.8 | +0.3 | +2.4 | 31 |
| 11 | Dyson Daniels | ATL | +2.6 | +0.2 | +2.4 | 36 |
| 12 | Neemias Queta | BOS | +2.5 | +0.4 | +2.1 | 29 |
| 13 | Fred VanVleet | HOU | +2.4 | +1.8 | +0.6 | 32 |
| 14 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 15 | Bam Adebayo | MIA | +2.2 | +1.6 | +0.7 | 35 |
| 16 | Jrue Holiday | POR | +2.2 | +1.1 | +1.1 | 32 |
| 17 | Paul Reed | DET | +2.1 | +0.6 | +1.5 | 24 |
| 18 | Chet Holmgren | OKC | +2.1 | +0.0 | +2.1 | 30 |
| 19 | LaMelo Ball | MIN | +2.1 | +3.5 | -1.4 | 30 |
| 20 | Ausar Thompson | DET | +2.0 | +0.0 | +2.0 | 30 |
| 21 | Marcus Smart | HOU | +1.9 | +0.4 | +1.5 | 20 |
| 22 | Ty Jerome | MEM | +1.9 | +2.7 | -0.7 | 27 |
| 23 | Franz Wagner | ORL | +1.9 | +1.2 | +0.8 | 36 |
| 24 | De'Aaron Fox | SAS | +1.9 | +1.2 | +0.6 | 29 |
| 25 | Pascal Siakam | IND | +1.8 | +1.3 | +0.5 | 30 |
| 26 | Herbert Jones | NOP | +1.8 | -1.3 | +3.1 | 29 |
| 27 | Paul George | BOS | +1.8 | +0.6 | +1.2 | 31 |
| 28 | Damian Lillard | POR | +1.8 | +2.0 | -0.2 | 32 |
| 29 | Karl-Anthony Towns | NYK | +1.8 | +1.8 | +0.0 | 33 |
| 30 | Josh Green | UTA | +1.6 | +0.4 | +1.2 | 23 |

## Current model fit

- Fitted on 5563 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.15 (offense) and 0.15 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
