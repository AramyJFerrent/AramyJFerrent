# NBA score predictions

Updated Fri Dec 11, 2026 11:02 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Friday, December 11

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 PM | SAS @ BOS | SAS 108, BOS 106 | SAS 56% | SAS -130 / BOS +130<br>posted SAS -130 / BOS +110 | SAS -2.1 / SAS -2.5 (fav covers 50%) | 213.7 / 213.5 (over 50%) | 94–121 / 92–120 | 5% | SAS: Victor Wembanyama (day-to-day); Tobias Harris (out); Dylan Harper (day-to-day); Keldon Johnson (out); Luke Kornet (out) (+0.1) | no edge | no edge | no edge |

## Saturday, December 12

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5:00 PM | MIL @ MEM | MIL 110, MEM 118 | MEM 72% | MIL +260 / MEM -260 | MEM -8.1 | 227.4 | 95–124 / 104–132 | 4% | MIL: Myles Turner (out) (-0.2)<br>MEM: Cameron Boozer (out); Ty Jerome (out); Jerami Grant (out) (+0.8) | no line yet | no line yet | no line yet |
| 7:00 PM | CHA @ WAS | CHA 109, WAS 110 | WAS 54% | CHA +115 / WAS -115 | WAS -1.2 | 219.7 | 95–124 / 96–125 | 5% | CHA: Kon Knueppel (out) (+0.0)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.2) | no line yet | no line yet | no line yet |
| 7:30 PM | ORL @ PHI | ORL 108, PHI 107 | ORL 54% | ORL -115 / PHI +115 | ORL -1.3 | 215.2 | 94–122 / 93–121 | 6% | ORL: Paolo Banchero (out) (+1.9)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-0.8) | no line yet | no line yet | no line yet |
| 8:00 PM | GSW @ CLE | GSW 115, CLE 116 | CLE 54% | GSW +115 / CLE -115 | CLE -1.3 | 231.2 | 100–130 / 102–131 | 6% | GSW: Moses Moody (out); Jimmy Butler III (out); Draymond Green (day-to-day); De'Anthony Melton (day-to-day); Kristaps Porzingis (out) (-1.4)<br>CLE: Meleek Thomas (day-to-day) (+0.6) | no line yet | no line yet | no line yet |
| 8:30 PM | NYK @ MIA | NYK 113, MIA 112 | NYK 51% | NYK -105 / MIA +105 | pick'em | 224.4 | 98–127 / 98–126 | 5% | NYK: OG Anunoby (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 9:00 PM | MIN @ PHX | MIN 111, PHX 110 | MIN 50% | MIN -100 / PHX +100 | pick'em | 220.2 | 96–125 / 96–124 | 5% | MIN: Anthony Edwards (out); LaMelo Ball (out); Joan Beringer (day-to-day); Donte DiVincenzo (out); Jaylen Clark (out) (-2.0)<br>PHX: Mark Williams (out); Luke Kennard (day-to-day) (+0.3) | no line yet | no line yet | no line yet |
| 9:30 PM | DEN @ UTA | DEN 118, UTA 116 | DEN 57% | DEN -130 / UTA +130 | DEN -2.4 | 234.2 | 104–133 / 101–131 | 5% | DEN: Spencer Jones (out) (+0.7)<br>UTA: Svi Mykhailiuk (out); Jaren Jackson Jr. (out); Josh Green (out) (-2.2) | no line yet | no line yet | no line yet |
| 10:00 PM | ATL @ POR | ATL 111, POR 114 | POR 58% | ATL +140 / POR -140 | POR -2.8 | 225.7 | 97–126 / 100–129 | 5% | ATL: CJ McCollum (out); Luguentz Dort (out) (+1.2)<br>POR: Damian Lillard (out); Jrue Holiday (day-to-day) (-1.5) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 355 | 10.86 | 14.26 | 9.21 | 0.604 | 0.209 | 66.8% | 81.4% |
| Model only (before blending) | 355 | 11.05 | 14.34 | 9.30 | 0.615 | 0.214 | 67.3% | – |
| Elo | 355 | 11.47 | – | – | 0.652 | 0.229 | 62.3% | – |
| Final prediction, games with a line | 355 | 10.86 | 14.26 | 9.21 | 0.604 | 0.209 | 66.8% | 81.4% |
| Model only, games with a line | 355 | 11.05 | 14.34 | 9.30 | 0.615 | 0.214 | 67.3% | – |
| Betting line | 355 | 10.85 | 14.26 | 9.21 | 0.603 | 0.209 | 66.8% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.2%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Thursday, December 10

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| NYK @ CHA | 107–102 | 114–103 | 63% | NYK -4.4 / NYK -4.5 | yes |
| CHI @ ORL | 106–115 | 106–101 | 26% | ORL -8.7 / ORL -8.5 | yes |
| IND @ WAS | 119–115 | 105–106 | 37% | IND -4.4 / IND -4.5 | yes |
| DET @ PHI | 105–109 | 110–93 | 39% | PHI -3.7 / PHI -4.5 | no |
| NOP @ BKN | 115–117 | 116–121 (OT) | 55% | BKN -1.6 / BKN -1.5 | yes |
| CLE @ MIA | 117–119 | 89–139 | 55% | MIA -1.7 / MIA -1.5 | no |
| TOR @ MIL | 116–110 | 130–119 | 67% | TOR -5.9 / TOR -6.5 | yes |
| POR @ DAL | 113–114 | 95–129 | 54% | DAL -1.4 / DAL -1.5 | no |
| OKC @ PHX | 112–109 | 123–104 | 60% | OKC -3.1 / OKC -3.5 | yes |
| DEN @ GSW | 117–115 | 117–142 | 46% | DEN -1.5 / DEN -1.5 | no |
| UTA @ LAL | 108–115 | 120–119 | 30% | LAL -7.1 / LAL -6.5 | yes |
| MIN @ SAC | 112–103 | 106–109 | 24% | MIN -9.5 / MIN -9.5 | yes |
| HOU @ LAC | 115–106 | 127–113 | 75% | HOU -9.2 / HOU -9.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +8.2 | +8.2 | +3.4 | +4.8 | 100.5 | +0.1 | 1721 |
| 2 | BOS | +7.5 | +7.3 | +2.1 | +5.4 | 97.2 | +0.0 | 1669 |
| 3 | HOU | +6.8 | +6.7 | +4.8 | +2.0 | 98.7 | +0.0 | 1657 |
| 4 | LAL | +4.7 | +4.8 | +3.3 | +1.4 | 101.5 | -0.9 | 1609 |
| 5 | DET | +4.2 | +4.1 | +1.2 | +3.0 | 96.9 | -1.4 | 1637 |
| 6 | MIN | +3.7 | +3.8 | +0.8 | +2.8 | 102.7 | -2.1 | 1623 |
| 7 | NYK | +3.5 | +3.4 | +0.5 | +3.0 | 95.7 | -0.2 | 1617 |
| 8 | OKC | +3.1 | +3.0 | +0.1 | +3.0 | 99.0 | -0.1 | 1579 |
| 9 | POR | +2.1 | +2.1 | +0.4 | +1.6 | 102.5 | -1.5 | 1553 |
| 10 | TOR | +1.9 | +1.8 | +1.6 | +0.2 | 98.5 | -2.0 | 1510 |
| 11 | MIA | +1.2 | +1.3 | +1.8 | -0.6 | 103.8 | +0.0 | 1570 |
| 12 | ORL | +1.1 | +1.0 | -0.8 | +1.9 | 95.1 | +1.8 | 1527 |
| 13 | GSW | +0.7 | +0.7 | -0.1 | +0.8 | 101.5 | -1.4 | 1486 |
| 14 | PHI | +0.6 | +0.6 | +0.3 | +0.3 | 98.2 | -0.8 | 1556 |
| 15 | DAL | +0.1 | +0.1 | -0.2 | +0.3 | 102.2 | +1.1 | 1496 |
| 16 | DEN | -0.5 | -0.5 | +1.7 | -2.2 | 101.2 | +0.7 | 1519 |
| 17 | MEM | -0.6 | -0.6 | -0.3 | -0.3 | 97.5 | +0.8 | 1513 |
| 18 | IND | -0.7 | -0.7 | +0.4 | -1.1 | 102.3 | +0.7 | 1433 |
| 19 | PHX | -0.7 | -0.7 | +0.1 | -0.8 | 97.9 | +0.3 | 1477 |
| 20 | ATL | -1.4 | -1.4 | -2.1 | +0.7 | 103.4 | +1.2 | 1570 |
| 21 | UTA | -1.9 | -2.0 | -1.6 | -0.3 | 102.9 | -2.2 | 1380 |
| 22 | CLE | -2.0 | -2.0 | +0.3 | -2.3 | 101.4 | +0.6 | 1484 |
| 23 | NOP | -3.5 | -3.6 | -0.2 | -3.3 | 103.6 | +0.6 | 1357 |
| 24 | LAC | -3.6 | -3.6 | -1.9 | -1.7 | 99.7 | +0.9 | 1419 |
| 25 | CHA | -3.9 | -3.7 | -2.4 | -1.5 | 94.6 | +0.0 | 1427 |
| 26 | WAS | -4.9 | -4.9 | -2.1 | -2.8 | 100.6 | +0.2 | 1342 |
| 27 | CHI | -5.5 | -5.7 | -2.7 | -2.8 | 102.7 | +1.2 | 1403 |
| 28 | MIL | -5.6 | -5.7 | -1.6 | -4.0 | 103.1 | -0.2 | 1343 |
| 29 | BKN | -6.4 | -6.2 | -2.6 | -3.7 | 97.2 | +1.1 | 1375 |
| 30 | SAC | -8.2 | -8.2 | -4.2 | -4.0 | 100.6 | -0.5 | 1297 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.8 | +2.8 | +6.0 | 35 |
| 2 | Shai Gilgeous-Alexander | OKC | +4.9 | +5.3 | -0.3 | 35 |
| 3 | Alex Caruso | OKC | +4.8 | +0.4 | +4.4 | 27 |
| 4 | Giannis Antetokounmpo | MIA | +4.7 | +4.0 | +0.6 | 31 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 6 | Luka Doncic | LAL | +4.4 | +4.9 | -0.4 | 37 |
| 7 | Nikola Jokic | DEN | +3.9 | +3.9 | +0.0 | 35 |
| 8 | Kyrie Irving | DAL | +3.8 | +3.5 | +0.3 | 33 |
| 9 | Stephen Curry | GSW | +3.4 | +5.2 | -1.8 | 25 |
| 10 | Dyson Daniels | ATL | +3.4 | +0.4 | +2.9 | 36 |
| 11 | Derrick White | BOS | +3.1 | +0.8 | +2.4 | 31 |
| 12 | Ausar Thompson | DET | +2.6 | +0.5 | +2.1 | 32 |
| 13 | Bam Adebayo | MIA | +2.6 | +2.0 | +0.6 | 31 |
| 14 | Franz Wagner | ORL | +2.5 | +1.3 | +1.2 | 37 |
| 15 | Joel Embiid | PHI | +2.4 | +1.2 | +1.2 | 31 |
| 16 | Fred VanVleet | HOU | +2.2 | +2.1 | +0.1 | 28 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Pascal Siakam | IND | +2.2 | +1.6 | +0.5 | 29 |
| 19 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 20 | LaMelo Ball | MIN | +2.1 | +3.6 | -1.4 | 30 |
| 21 | Damian Lillard | POR | +2.1 | +2.2 | -0.1 | 32 |
| 22 | Neemias Queta | BOS | +2.1 | +0.3 | +1.8 | 24 |
| 23 | Paul George | BOS | +2.0 | +0.7 | +1.3 | 33 |
| 24 | Anthony Davis | WAS | +2.0 | +0.7 | +1.3 | 36 |
| 25 | Kevin Durant | HOU | +1.9 | +3.6 | -1.7 | 33 |
| 26 | Marcus Smart | HOU | +1.9 | +0.2 | +1.7 | 23 |
| 27 | Herbert Jones | NOP | +1.9 | -1.4 | +3.2 | 26 |
| 28 | De'Aaron Fox | SAS | +1.7 | +1.6 | +0.1 | 32 |
| 29 | Karl-Anthony Towns | NYK | +1.7 | +2.4 | -0.7 | 35 |
| 30 | Day'Ron Sharpe | BKN | +1.6 | +0.6 | +1.0 | 30 |

## Current model fit

- Fitted on 5637 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.12 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
