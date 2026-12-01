# NBA score predictions

Updated Mon Nov 30, 2026 11:03 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | IND @ CLE | IND 117, CLE 120 | CLE 60% | IND +150 / CLE -150<br>posted IND +133 / CLE -158 | CLE -3.5 / CLE -3.5 (fav covers 52%) | 236.7 / 236.5 (over 50%) | 102–132 / 106–135 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); T.J. McConnell (day-to-day) (+0.0)<br>CLE: Evan Mobley (out) (-0.4) | no edge | no edge | no edge |
| 7:00 PM | MEM @ PHI | MEM 112, PHI 116 | PHI 61% | MEM +155 / PHI -155<br>posted MEM +169 / PHI -203 | PHI -3.8 / PHI -4.5 (fav covers 49%) | 227.6 / 227.5 (over 49%) | 97–127 / 102–130 | 5% | MEM: Cameron Boozer (out); Isaiah Stewart (day-to-day); Jerami Grant (out); Scotty Pippen Jr. (out); Zach Edey (out) (+1.4)<br>PHI: Dean Wade (out); Jaylen Brown (out); Dominick Barlow (day-to-day) (-0.8) | no edge | no edge | no edge |
| 7:30 PM | ATL @ MIA | ATL 117, MIA 120 | MIA 57% | ATL +135 / MIA -135<br>posted ATL +114 / MIA -135 | MIA -2.6 / MIA -2.5 (fav covers 52%) | 236.7 / 236.5 (over 49%) | 102–132 / 105–134 | 6% | ATL: CJ McCollum (out); Jock Landale (out) (+1.3)<br>MIA: Giannis Antetokounmpo (day-to-day); Pelle Larsson (day-to-day) (-1.0) | no edge | no edge | no edge |
| 8:00 PM | NYK @ CHI | NYK 114, CHI 107 | NYK 71% | NYK -245 / CHI +245<br>posted NYK -305 / CHI +247 | NYK -7.2 / NYK -7.5 (fav covers 50%) | 220.5 / 220.5 (over 49%) | 100–128 / 92–121 | 4% | NYK: Josh Hart (day-to-day); Andre Drummond (out) (+0.6)<br>CHI: Norman Powell (out); Josh Giddey (day-to-day); Caleb Wilson (out) (+0.3) | no edge | no edge | no edge |
| 8:30 PM | TOR @ HOU | TOR 107, HOU 114 | HOU 71% | TOR +245 / HOU -245<br>posted TOR +217 / HOU -264 | HOU -7.3 / HOU -7.5 (fav covers 50%) | 220.6 / 220.5 (over 49%) | 92–121 / 100–128 | 5% | TOR: RJ Barrett (out); Kawhi Leonard (out); Allen Graves (day-to-day) (-2.5) | no edge | no edge | no edge |
| 9:00 PM | LAC @ PHX | LAC 108, PHX 114 | PHX 69% | LAC +220 / PHX -220<br>posted LAC +193 / PHX -233 | PHX -6.4 / PHX -6.5 (fav covers 51%) | 221.5 / 221.5 (over 49%) | 93–122 / 100–128 | 5% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (day-to-day) (+0.6)<br>PHX: Mark Williams (out) (+0.5) | no edge | no edge | no edge |
| 10:00 PM | UTA @ GSW | UTA 106, GSW 110 | GSW 61% | UTA +155 / GSW -155<br>posted UTA +136 / GSW -162 | GSW -3.4 / GSW -3.5 (fav covers 52%) | 215.6 / 215.5 (over 49%) | 92–120 / 96–123 | 5% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out) (-3.0)<br>GSW: Brandin Podziemski (day-to-day); Moses Moody (out); De'Anthony Melton (day-to-day); Jimmy Butler III (out); Kristaps Porzingis (out); Stephen Curry (out); Gui Santos (day-to-day) (-3.6) | no edge | no edge | no edge |
| 11:00 PM | MIN @ POR | MIN 109, POR 112 | POR 59% | MIN +145 / POR -145<br>posted MIN +119 / POR -141 | POR -3.1 / POR -3.5 (fav covers 50%) | 220.7 / 220.5 (over 50%) | 95–123 / 98–126 | 5% | MIN: Anthony Edwards (out); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.3)<br>POR: Damian Lillard (out); Deni Avdija (day-to-day); Robert Williams III (day-to-day); Chris Youngblood (out) (-0.3) | no edge | no edge | no edge |

## Wednesday, December 2

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | MEM @ DET | MEM 107, DET 112 | DET 65% | MEM +190 / DET -190 | DET -5.2 | 219.6 | 93–122 / 98–127 | 5% | MEM: Cameron Boozer (out); Isaiah Stewart (day-to-day); Jerami Grant (out); Scotty Pippen Jr. (out); Zach Edey (out) (+1.4)<br>DET: Cade Cunningham (out); Kevin Huerter (out); Paul Reed (out); Jalen Duren (out) (-2.7) | no line yet | no line yet | no line yet |
| 7:00 PM | DEN @ PHI | DEN 115, PHI 116 | PHI 52% | DEN +110 / PHI -110 | PHI -0.5 | 231.4 | 101–130 / 101–130 | 5% | DEN: Jamal Murray (out); Christian Braun (out); Aaron Gordon (out); DeMar DeRozan (out); Spencer Jones (out) (-4.4)<br>PHI: Dean Wade (out); Jaylen Brown (out); Dominick Barlow (day-to-day) (-0.8) | no line yet | no line yet | no line yet |
| 7:30 PM | CHA @ BOS | CHA 99, BOS 111 | BOS 84% | CHA +510 / BOS -510 | BOS -12.7 | 209.7 | 85–113 / 98–125 | 4% | CHA: Dennis Schroder (out); Kon Knueppel (out) (-0.2)<br>BOS: Paul George (out) (-0.9) | no line yet | no line yet | no line yet |
| 8:00 PM | ORL @ DAL | ORL 109, DAL 110 | DAL 52% | ORL +110 / DAL -110 | DAL -0.8 | 219.3 | 95–124 / 96–125 | 5% | ORL: Paolo Banchero (out); Kevin Porter Jr. (day-to-day) (+1.6)<br>DAL: Caleb Martin (out); Dereck Lively II (out); Sergio de Larrea (out) (+1.6) | no line yet | no line yet | no line yet |
| 8:00 PM | NYK @ MIL | NYK 114, MIL 107 | NYK 68% | NYK -215 / MIL +215 | NYK -6.7 | 221.7 | 100–128 / 93–122 | 5% | NYK: Josh Hart (day-to-day); Andre Drummond (out) (+0.6)<br>MIL: Jaime Jaquez Jr. (out); Myles Turner (out); Kasparas Jakucionis (out) (-0.7) | no line yet | no line yet | no line yet |
| 8:00 PM | LAL @ NOP | LAL 122, NOP 111 | LAL 78% | LAL -360 / NOP +360 | LAL -10.6 | 233.5 | 108–136 / 97–126 | 4% | NOP: Trey Murphy III (out); Herbert Jones (out); Dejounte Murray (out); Yves Missi (out) (-2.3) | no line yet | no line yet | no line yet |
| 8:00 PM | BKN @ OKC | BKN 108, OKC 120 | OKC 80% | BKN +400 / OKC -400 | OKC -11.7 | 227.9 | 94–123 / 106–134 | 4% | BKN: Nolan Traore (out); Moritz Wagner (out) (+0.9)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Aday Mara (out); Cason Wallace (out); Jaylin Williams (out) (+1.5) | no line yet | no line yet | no line yet |
| 8:00 PM | IND @ ATL | IND 114, ATL 118 | ATL 63% | IND +170 / ATL -170 | ATL -4.4 | 232.3 | 99–128 / 104–133 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); T.J. McConnell (day-to-day) (+0.0)<br>ATL: CJ McCollum (out); Jock Landale (out) (+1.3) | no line yet | no line yet | no line yet |
| 8:00 PM | TOR @ SAS | TOR 106, SAS 114 | SAS 72% | TOR +255 / SAS -255 | SAS -7.7 | 220.1 | 92–121 / 100–128 | 5% | TOR: RJ Barrett (out); Kawhi Leonard (out); Allen Graves (day-to-day) (-2.5)<br>SAS: Victor Wembanyama (out); Tobias Harris (out); Dylan Harper (out) (-5.1) | no line yet | no line yet | no line yet |
| 9:00 PM | SAC @ PHX | SAC 109, PHX 118 | PHX 74% | SAC +280 / PHX -280 | PHX -8.6 | 227.3 | 95–124 / 104–132 | 4% | SAC: Maxime Raynaud (out); Zach LaVine (out) (+0.2)<br>PHX: Mark Williams (out) (+0.5) | no line yet | no line yet | no line yet |
| 10:30 PM | MIN @ LAC | MIN 112, LAC 109 | MIN 61% | MIN -160 / LAC +160 | MIN -3.8 | 220.9 | 98–127 / 94–123 | 5% | MIN: Anthony Edwards (out); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.2)<br>LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (day-to-day) (+0.6) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 296 | 10.83 | 14.37 | 9.26 | 0.589 | 0.202 | 67.9% | 80.9% |
| Model only (before blending) | 296 | 11.06 | 14.42 | 9.37 | 0.603 | 0.208 | 67.9% | – |
| Elo | 296 | 11.44 | – | – | 0.629 | 0.220 | 63.2% | – |
| Final prediction, games with a line | 296 | 10.83 | 14.37 | 9.26 | 0.589 | 0.202 | 67.9% | 80.9% |
| Model only, games with a line | 296 | 11.06 | 14.42 | 9.37 | 0.603 | 0.208 | 67.9% | – |
| Betting line | 296 | 10.81 | 14.37 | 9.25 | 0.585 | 0.201 | 67.9% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.7%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, November 29

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| MIA @ CLE | 121–119 | 124–119 | 54% | MIA -1.2 / MIA -1.5 | yes |
| LAL @ MEM | 116–113 | 103–95 | 59% | LAL -2.9 / LAL -3.5 | no |
| BOS @ SAS | 105–109 | 105–126 | 63% | SAS -4.1 / SAS -4.5 | no |
| PHX @ UTA | 113–109 | 105–112 | 38% | PHX -4.3 / PHX -4.5 | yes |
| ORL @ DET | 101–106 | 108–101 | 36% | DET -4.7 / DET -4.5 | yes |
| ATL @ NYK | 106–112 | 132–108 | 33% | NYK -6 / NYK -5.5 | no |
| DEN @ TOR | 114–111 | 105–118 | 41% | DEN -2.9 / DEN -2.5 | yes |
| NOP @ POR | 108–119 | 109–112 | 80% | POR -11.2 / POR -11.5 | yes |
| LAC @ GSW | 106–110 | 103–105 | 60% | GSW -3.3 / GSW -3.5 | yes |
| MIN @ SAC | 115–106 | 116–98 | 75% | MIN -9.1 / MIN -9.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +8.0 | +8.0 | +3.0 | +5.0 | 100.3 | -5.2 | 1724 |
| 2 | HOU | +6.7 | +6.5 | +4.4 | +2.3 | 97.7 | +0.2 | 1639 |
| 3 | BOS | +6.5 | +6.3 | +1.9 | +4.5 | 96.8 | -0.9 | 1623 |
| 4 | LAL | +5.0 | +5.0 | +3.2 | +1.8 | 100.3 | +0.0 | 1613 |
| 5 | DET | +4.9 | +4.7 | +1.7 | +3.2 | 96.6 | -2.6 | 1627 |
| 6 | MIN | +4.8 | +4.9 | +1.2 | +3.6 | 103.0 | -2.3 | 1619 |
| 7 | DEN | +3.7 | +3.7 | +4.3 | -0.6 | 101.1 | -4.5 | 1552 |
| 8 | NYK | +3.4 | +3.2 | -0.2 | +3.6 | 95.3 | +0.5 | 1658 |
| 9 | POR | +3.4 | +3.5 | +1.2 | +2.1 | 103.3 | -0.3 | 1612 |
| 10 | OKC | +1.9 | +1.9 | -0.5 | +2.4 | 100.5 | +1.5 | 1589 |
| 11 | MIA | +1.9 | +1.9 | +2.7 | -0.8 | 104.3 | -1.0 | 1572 |
| 12 | TOR | +1.5 | +1.4 | +1.1 | +0.4 | 96.6 | -2.5 | 1504 |
| 13 | PHI | +0.5 | +0.5 | +0.9 | -0.3 | 99.1 | -0.8 | 1565 |
| 14 | ORL | +0.2 | +0.2 | -1.1 | +1.4 | 95.8 | +1.6 | 1515 |
| 15 | GSW | +0.1 | +0.1 | -0.8 | +0.9 | 98.7 | -3.6 | 1474 |
| 16 | CLE | +0.0 | +0.0 | +1.6 | -1.6 | 101.7 | -0.4 | 1537 |
| 17 | PHX | -0.2 | -0.2 | +0.4 | -0.5 | 99.6 | +0.5 | 1510 |
| 18 | MEM | -0.8 | -0.7 | +0.6 | -1.4 | 98.5 | +1.4 | 1509 |
| 19 | DAL | -1.0 | -1.0 | -0.9 | -0.1 | 101.4 | +1.7 | 1498 |
| 20 | ATL | -1.3 | -1.4 | -1.8 | +0.5 | 105.6 | +1.3 | 1600 |
| 21 | UTA | -1.7 | -1.7 | -1.6 | -0.1 | 99.8 | -3.0 | 1345 |
| 22 | IND | -2.0 | -2.1 | -0.8 | -1.2 | 103.4 | +0.0 | 1360 |
| 23 | LAC | -3.9 | -3.8 | -2.0 | -1.9 | 99.4 | +0.6 | 1412 |
| 24 | CHI | -4.1 | -4.2 | -1.6 | -2.5 | 103.5 | +0.3 | 1421 |
| 25 | NOP | -4.9 | -5.1 | -2.0 | -2.9 | 103.6 | -2.4 | 1360 |
| 26 | CHA | -5.4 | -5.1 | -4.1 | -1.4 | 94.6 | -0.2 | 1435 |
| 27 | WAS | -5.5 | -5.5 | -2.5 | -3.0 | 100.5 | +0.0 | 1330 |
| 28 | MIL | -6.1 | -6.3 | -2.4 | -3.8 | 102.4 | -0.7 | 1327 |
| 29 | BKN | -7.2 | -7.1 | -2.0 | -5.1 | 99.7 | +0.9 | 1318 |
| 30 | SAC | -8.3 | -8.4 | -4.0 | -4.3 | 101.4 | +0.2 | 1301 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.7 | +2.7 | +6.0 | 33 |
| 2 | Alex Caruso | OKC | +5.4 | +0.4 | +5.0 | 22 |
| 3 | Shai Gilgeous-Alexander | OKC | +4.9 | +5.0 | -0.1 | 36 |
| 4 | Giannis Antetokounmpo | MIA | +4.8 | +4.2 | +0.6 | 32 |
| 5 | Nikola Jokic | DEN | +4.7 | +4.5 | +0.3 | 38 |
| 6 | Kawhi Leonard | TOR | +4.5 | +3.6 | +0.9 | 30 |
| 7 | Kyrie Irving | DAL | +4.2 | +3.9 | +0.3 | 32 |
| 8 | Luka Doncic | LAL | +3.9 | +4.4 | -0.5 | 37 |
| 9 | Joel Embiid | PHI | +3.2 | +1.9 | +1.3 | 31 |
| 10 | Dyson Daniels | ATL | +3.0 | +0.3 | +2.7 | 34 |
| 11 | Derrick White | BOS | +2.6 | +0.3 | +2.3 | 30 |
| 12 | Fred VanVleet | HOU | +2.4 | +1.9 | +0.5 | 29 |
| 13 | Franz Wagner | ORL | +2.3 | +1.4 | +0.8 | 35 |
| 14 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 15 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 16 | Marcus Smart | HOU | +2.1 | +0.6 | +1.6 | 21 |
| 17 | Bam Adebayo | MIA | +2.1 | +1.6 | +0.5 | 36 |
| 18 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.5 | 30 |
| 19 | Neemias Queta | BOS | +2.0 | +0.0 | +2.0 | 26 |
| 20 | Ausar Thompson | DET | +2.0 | +0.0 | +2.0 | 32 |
| 21 | Josh Green | UTA | +2.0 | +0.7 | +1.3 | 25 |
| 22 | Damian Lillard | POR | +1.9 | +2.1 | -0.2 | 32 |
| 23 | Pascal Siakam | IND | +1.8 | +1.3 | +0.6 | 30 |
| 24 | Herbert Jones | NOP | +1.8 | -1.4 | +3.2 | 30 |
| 25 | Paul Reed | DET | +1.8 | +0.6 | +1.1 | 25 |
| 26 | Ty Jerome | MEM | +1.7 | +2.4 | -0.7 | 27 |
| 27 | Jrue Holiday | POR | +1.7 | +0.8 | +1.0 | 32 |
| 28 | Paul George | BOS | +1.7 | +0.5 | +1.2 | 29 |
| 29 | Kevin Durant | HOU | +1.7 | +3.5 | -1.8 | 30 |
| 30 | De'Aaron Fox | SAS | +1.6 | +1.3 | +0.4 | 28 |

## Current model fit

- Fitted on 5578 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.76 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
