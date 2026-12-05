# NBA score predictions

Updated Sat Dec 05, 2026 03:45 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Saturday, December 5

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:30 PM | BOS @ DET | BOS 105, DET 101 | BOS 62% | BOS -165 / DET +165<br>posted BOS -185 / DET +155 | BOS -3.8 / BOS -4.5 (fav covers 50%) | 206.6 / 206.5 (over 49%) | 92–119 / 88–115 | 5% | DET: Cade Cunningham (out); Jalen Duren (out) (-0.9) | no edge | no edge | no edge |
| 10:00 PM | MEM @ POR | MEM 111, POR 114 | POR 60% | MEM +145 / POR -145<br>posted MEM +136 / POR -162 | POR -3.3 / POR -3.5 (fav covers 51%) | 224.6 / 224.5 (over 49%) | 96–125 / 100–128 | 5% | MEM: Cameron Boozer (out); Jerami Grant (out); Scotty Pippen Jr. (out) (+2.2)<br>POR: Damian Lillard (out); Jrue Holiday (day-to-day); Robert Williams III (out) (-1.7) | no edge | no edge | no edge |

## Sunday, December 6

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:30 PM | PHX @ HOU | PHX 106, HOU 114 | HOU 74% | PHX +280 / HOU -280<br>posted PHX +300 / HOU -378 | HOU -8.4 / HOU -8.5 (fav covers 50%) | 220.4 / 220.5 (over 49%) | 92–121 / 101–128 | 4% | PHX: Dejounte Murray (out); Mark Williams (out) (+1.1) | no edge | no edge | no edge |
| 5:00 PM | MIL @ UTA | MIL 115, UTA 117 | UTA 56% | MIL +130 / UTA -130<br>posted MIL +119 / UTA -142 | UTA -2.1 / UTA -2.5 (fav covers 50%) | 232.7 / 232.5 (over 49%) | 100–130 / 103–132 | 5% | MIL: Myles Turner (out); Cormac Ryan (day-to-day); Kasparas Jakucionis (out) (+0.3)<br>UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out); Josh Green (day-to-day) (-3.6) | no edge | no edge | no edge |
| 6:00 PM | ORL @ CLE | ORL 109, CLE 112 | CLE 58% | ORL +140 / CLE -140<br>posted ORL +125 / CLE -148 | CLE -2.7 / CLE -3.5 (fav covers 49%) | 221.5 / 221.5 (over 49%) | 95–124 / 98–126 | 6% | ORL: Paolo Banchero (out) (+1.6)<br>CLE: Evan Mobley (out) (-0.3) | no edge | no edge | no edge |
| 6:00 PM | WAS @ NYK | WAS 102, NYK 114 | NYK 82% | WAS +460 / NYK -460<br>posted WAS +412 / NYK -546 | NYK -12.1 / NYK -12.5 (fav covers 47%) | 215.3 / 215.5 (over 49%) | 87–116 / 100–127 | 4% | WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.0)<br>NYK: Karl-Anthony Towns (day-to-day); Andre Drummond (out) (+0.1) | no edge | no edge | no edge |
| 7:00 PM | LAC @ MIN | LAC 106, MIN 113 | MIN 71% | LAC +245 / MIN -245 | MIN -7.3 | 219.5 | 92–121 / 99–127 | 5% | LAC: Rui Hachimura (day-to-day); Darius Garland (day-to-day); Brandon Ingram (day-to-day); Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.6)<br>MIN: Anthony Edwards (out); LaMelo Ball (out); Rudy Gobert (day-to-day); Donte DiVincenzo (out); Jaylen Clark (out) (-2.5) | no line yet | no line yet | no line yet |
| 7:00 PM | LAL @ OKC | LAL 113, OKC 111 | LAL 57% | LAL -130 / OKC +130<br>posted LAL -136 / OKC +115 | LAL -2.3 / LAL -2.5 (fav covers 51%) | 223.6 / 223.5 (over 49%) | 99–127 / 96–125 | 5% | LAL: Matisse Thybulle (day-to-day) (+0.0)<br>OKC: Ajay Mitchell (day-to-day); Chet Holmgren (out); Jalen Williams (out); Cason Wallace (out); Jaylin Williams (out) (-0.7) | no edge | no edge | no edge |
| 9:00 PM | SAC @ DEN | SAC 109, DEN 122 | DEN 84% | SAC +520 / DEN -520 | DEN -13.5 | 231.1 | 94–124 / 108–137 | 3% | SAC: Zach LaVine (out) (-0.7)<br>DEN: Spencer Jones (out) (+0.7) | no line yet | no line yet | no line yet |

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
| 1 | SAS | +7.6 | +7.6 | +3.1 | +4.5 | 100.6 | +0.8 | 1704 |
| 2 | HOU | +7.2 | +7.0 | +4.9 | +2.2 | 97.3 | +0.0 | 1647 |
| 3 | BOS | +6.5 | +6.3 | +1.8 | +4.7 | 97.2 | +0.0 | 1638 |
| 4 | LAL | +5.4 | +5.4 | +3.6 | +1.8 | 99.3 | +0.0 | 1608 |
| 5 | MIN | +4.9 | +5.0 | +1.3 | +3.6 | 102.7 | -2.5 | 1631 |
| 6 | DET | +4.3 | +4.2 | +1.3 | +3.0 | 97.3 | -0.9 | 1633 |
| 7 | NYK | +3.3 | +3.2 | -0.1 | +3.4 | 96.0 | +0.1 | 1645 |
| 8 | POR | +3.1 | +3.2 | +1.2 | +1.9 | 102.7 | -1.7 | 1600 |
| 9 | OKC | +2.3 | +2.3 | -0.3 | +2.6 | 99.4 | -0.7 | 1593 |
| 10 | MIA | +2.1 | +2.2 | +2.5 | -0.4 | 103.6 | +0.3 | 1578 |
| 11 | TOR | +1.7 | +1.6 | +1.3 | +0.4 | 97.0 | -3.4 | 1501 |
| 12 | PHI | +1.4 | +1.4 | +1.0 | +0.5 | 99.0 | -0.6 | 1570 |
| 13 | DEN | +1.3 | +1.3 | +2.6 | -1.3 | 101.4 | +0.7 | 1546 |
| 14 | ORL | +0.3 | +0.3 | -1.1 | +1.4 | 96.1 | +1.5 | 1515 |
| 15 | GSW | -0.1 | -0.1 | -0.9 | +0.8 | 99.9 | -3.2 | 1463 |
| 16 | PHX | -0.1 | -0.1 | +0.2 | -0.4 | 99.2 | +1.1 | 1493 |
| 17 | CLE | -0.5 | -0.5 | +1.4 | -1.9 | 101.2 | -0.4 | 1508 |
| 18 | MEM | -0.9 | -0.8 | +0.3 | -1.1 | 98.7 | +2.1 | 1504 |
| 19 | ATL | -1.2 | -1.3 | -2.0 | +0.8 | 105.0 | +1.1 | 1594 |
| 20 | IND | -1.4 | -1.4 | -0.4 | -0.9 | 103.1 | +0.4 | 1389 |
| 21 | DAL | -1.8 | -1.8 | -1.2 | -0.5 | 101.8 | +1.1 | 1483 |
| 22 | UTA | -2.1 | -2.1 | -1.7 | -0.4 | 101.1 | -3.5 | 1357 |
| 23 | LAC | -3.5 | -3.4 | -1.9 | -1.5 | 99.0 | +0.5 | 1429 |
| 24 | CHI | -3.9 | -4.1 | -1.3 | -2.7 | 104.1 | +0.6 | 1434 |
| 25 | NOP | -4.8 | -4.9 | -1.9 | -2.9 | 102.8 | -0.2 | 1369 |
| 26 | CHA | -4.8 | -4.5 | -3.4 | -1.4 | 93.9 | -0.2 | 1441 |
| 27 | MIL | -5.3 | -5.5 | -1.7 | -3.6 | 102.7 | +0.3 | 1346 |
| 28 | WAS | -5.4 | -5.4 | -2.3 | -3.2 | 99.4 | +0.0 | 1325 |
| 29 | BKN | -7.0 | -6.9 | -1.8 | -5.1 | 98.3 | +0.9 | 1315 |
| 30 | SAC | -8.6 | -8.7 | -4.3 | -4.3 | 100.7 | -0.6 | 1292 |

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
| 16 | Pascal Siakam | IND | +2.2 | +1.5 | +0.7 | 31 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Ausar Thompson | DET | +2.2 | +0.3 | +1.9 | 31 |
| 19 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 20 | Damian Lillard | POR | +2.0 | +2.1 | -0.1 | 32 |
| 21 | LaMelo Ball | MIN | +2.0 | +3.5 | -1.5 | 30 |
| 22 | Kevin Durant | HOU | +1.9 | +3.6 | -1.7 | 34 |
| 23 | Herbert Jones | NOP | +1.7 | -1.4 | +3.1 | 30 |
| 24 | Marcus Smart | HOU | +1.7 | +0.2 | +1.5 | 24 |
| 25 | Karl-Anthony Towns | NYK | +1.7 | +2.0 | -0.3 | 33 |
| 26 | Paul George | BOS | +1.6 | +0.4 | +1.2 | 29 |
| 27 | Ty Jerome | MEM | +1.5 | +2.0 | -0.5 | 27 |
| 28 | Jrue Holiday | POR | +1.5 | +0.7 | +0.7 | 32 |
| 29 | Austin Reaves | LAL | +1.4 | +2.7 | -1.2 | 37 |
| 30 | Anthony Davis | WAS | +1.4 | +0.5 | +0.9 | 36 |

## Current model fit

- Fitted on 5593 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.14 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
