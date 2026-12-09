# NBA score predictions

Updated Wed Dec 09, 2026 07:18 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Thursday, December 10

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NYK @ CHA | NYK 106, CHA 101 | NYK 66% | NYK -190 / CHA +190<br>posted NYK -224 / CHA +186 | NYK -5.2 / NYK -5.5 (fav covers 51%) | 206.6 / 206.5 (over 50%) | 92–119 / 87–114 | 5% | NYK: OG Anunoby (day-to-day) (-0.2)<br>CHA: Kon Knueppel (out) (+0.0) | no edge | no edge | no edge |
| 7:00 PM | CHI @ ORL | CHI 105, ORL 116 | ORL 80% | CHI +400 / ORL -400 | ORL -11.1 | 220.8 | 91–119 / 102–130 | 4% | CHI: Norman Powell (out); Josh Giddey (day-to-day); Caleb Wilson (out) (-0.1)<br>ORL: Paolo Banchero (out) (+1.9) | no line yet | no line yet | no line yet |
| 7:00 PM | IND @ WAS | IND 118, WAS 114 | IND 63% | IND -170 / WAS +170<br>posted IND -180 / WAS +151 | IND -4.5 / IND -4.5 (fav covers 51%) | 231.7 / 231.5 (over 50%) | 104–132 / 99–128 | 5% | IND: Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+1.4)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.1) | no edge | no edge | no edge |
| 7:00 PM | DET @ PHI | DET 109, PHI 110 | PHI 51% | DET +105 / PHI -105 | pick'em | 217.4 | 94–123 / 94–123 | 6% | DET: Cade Cunningham (out); Jalen Duren (out); Paul Reed (day-to-day) (-1.5)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-0.6) | no line yet | no line yet | no line yet |
| 7:30 PM | NOP @ BKN | NOP 114, BKN 116 | BKN 55% | NOP +120 / BKN -120<br>posted NOP -104 / BKN -114 | BKN -1.6 / BKN -1.5 (fav covers 52%) | 230.5 / 230.5 (over 50%) | 100–129 / 102–130 | 5% | BKN: Nolan Traore (out); Moritz Wagner (out) (+1.2) | no edge | no edge | no edge |
| 7:30 PM | CLE @ MIA | CLE 118, MIA 121 | MIA 58% | CLE +140 / MIA -140 | MIA -2.7 | 239.0 | 103–133 / 106–136 | 6% | CLE: Evan Mobley (out); Meleek Thomas (day-to-day) (+0.0)<br>MIA: Giannis Antetokounmpo (day-to-day); Klay Thompson (day-to-day) (-0.7) | no line yet | no line yet | no line yet |
| 8:00 PM | TOR @ MIL | TOR 116, MIL 113 | TOR 59% | TOR -145 / MIL +145 | TOR -3.1 | 229.1 | 102–131 / 98–128 | 6% | TOR: RJ Barrett (out); Kawhi Leonard (out) (-2.2)<br>MIL: Myles Turner (out) (-0.3) | no line yet | no line yet | no line yet |
| 8:00 PM | POR @ DAL | POR 113, DAL 114 | DAL 52% | POR +105 / DAL -105 | DAL -0.6 | 227.5 | 99–128 / 100–128 | 5% | POR: Damian Lillard (out); Jrue Holiday (day-to-day) (-1.0)<br>DAL: Caleb Martin (out); Dereck Lively II (out); Sergio de Larrea (out) (+1.4) | no line yet | no line yet | no line yet |
| 9:00 PM | OKC @ PHX | OKC 112, PHX 110 | OKC 56% | OKC -125 / PHX +125<br>posted OKC -158 / PHX +133 | OKC -1.9 / OKC -2.5 (fav covers 50%) | 222.6 / 222.5 (over 49%) | 98–127 / 96–125 | 6% | OKC: Chet Holmgren (out); Jalen Williams (out); Cason Wallace (out); Jaylin Williams (out) (-0.2)<br>PHX: Dejounte Murray (out); Mark Williams (out) (+1.2) | no edge | no edge | no edge |
| 10:00 PM | DEN @ GSW | DEN 116, GSW 115 | DEN 52% | DEN -105 / GSW +105 | DEN -0.5 | 229.6 | 100–130 / 100–129 | 6% | DEN: Jamal Murray (day-to-day); Spencer Jones (out) (+0.6)<br>GSW: Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out); Gary Payton II (day-to-day) (-1.5) | no line yet | no line yet | no line yet |
| 10:00 PM | UTA @ LAL | UTA 108, LAL 120 | LAL 81% | UTA +425 / LAL -425 | LAL -12.1 | 227.6 | 93–123 / 106–134 | 4% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out); Josh Green (out) (-4.2)<br>LAL: Austin Reaves (day-to-day); Luka Doncic (day-to-day) (-2.0) | no line yet | no line yet | no line yet |
| 10:00 PM | MIN @ SAC | MIN 115, SAC 106 | MIN 76% | MIN -325 / SAC +325 | MIN -9.4 | 221.3 | 101–129 / 91–121 | 4% | MIN: Anthony Edwards (out); Jaden McDaniels (day-to-day); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.3)<br>SAC: Zach LaVine (out) (-0.7) | no line yet | no line yet | no line yet |
| 10:30 PM | HOU @ LAC | HOU 115, LAC 106 | HOU 75% | HOU -305 / LAC +305<br>posted HOU -405 / LAC +319 | HOU -9 / HOU -9.5 (fav covers 48%) | 220.5 / 220.5 (over 49%) | 101–129 / 91–120 | 4% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.9) | no edge | no edge | no edge |

## Saturday, December 12

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5:00 PM | MIL @ MEM | MIL 109, MEM 118 | MEM 76% | MIL +315 / MEM -315 | MEM -9.4 | 227.3 | 95–123 / 104–133 | 4% | MIL: Myles Turner (out) (-0.3)<br>MEM: Cameron Boozer (out); Ty Jerome (day-to-day); Jerami Grant (out) (+1.9) | no line yet | no line yet | no line yet |
| 7:00 PM | CHA @ WAS | CHA 110, WAS 111 | WAS 52% | CHA +105 / WAS -105 | WAS -0.7 | 219.8 | 95–124 / 96–125 | 5% | CHA: Kon Knueppel (out) (+0.0)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.1) | no line yet | no line yet | no line yet |
| 7:30 PM | ORL @ PHI | ORL 109, PHI 108 | ORL 51% | ORL -105 / PHI +105 | ORL -0.3 | 216.6 | 94–123 / 94–123 | 5% | ORL: Paolo Banchero (out) (+1.9)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-0.6) | no line yet | no line yet | no line yet |
| 8:00 PM | GSW @ CLE | GSW 114, CLE 117 | CLE 58% | GSW +140 / CLE -140 | CLE -2.7 | 230.9 | 99–129 / 102–131 | 5% | GSW: Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out); Gary Payton II (day-to-day) (-1.5)<br>CLE: Evan Mobley (out); Meleek Thomas (day-to-day) (+0.0) | no line yet | no line yet | no line yet |
| 8:30 PM | NYK @ MIA | NYK 113, MIA 112 | NYK 50% | NYK -100 / MIA +100 | pick'em | 225.2 | 98–127 / 98–127 | 5% | NYK: OG Anunoby (day-to-day) (-0.3)<br>MIA: Giannis Antetokounmpo (day-to-day); Klay Thompson (day-to-day) (-0.7) | no line yet | no line yet | no line yet |
| 9:00 PM | MIN @ PHX | MIN 110, PHX 111 | PHX 54% | MIN +115 / PHX -115 | PHX -0.9 | 221.8 | 96–125 / 97–126 | 6% | MIN: Anthony Edwards (out); Jaden McDaniels (day-to-day); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.3)<br>PHX: Dejounte Murray (out); Mark Williams (out) (+1.3) | no line yet | no line yet | no line yet |
| 9:30 PM | DEN @ UTA | DEN 118, UTA 113 | DEN 67% | DEN -200 / UTA +200 | DEN -5.5 | 231.3 | 104–133 / 99–128 | 5% | DEN: Jamal Murray (day-to-day); Spencer Jones (out) (+0.6)<br>UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out); Josh Green (out) (-4.2) | no line yet | no line yet | no line yet |
| 10:00 PM | ATL @ POR | ATL 111, POR 115 | POR 62% | ATL +165 / POR -165 | POR -4 | 225.4 | 96–125 / 100–129 | 5% | ATL: CJ McCollum (out); Luguentz Dort (out) (+1.2)<br>POR: Damian Lillard (out); Jrue Holiday (day-to-day) (-1.0) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 340 | 10.69 | 14.33 | 9.19 | 0.599 | 0.207 | 67.1% | 81.5% |
| Model only (before blending) | 340 | 10.87 | 14.40 | 9.29 | 0.608 | 0.211 | 67.6% | – |
| Elo | 340 | 11.28 | – | – | 0.644 | 0.226 | 62.6% | – |
| Final prediction, games with a line | 340 | 10.69 | 14.33 | 9.19 | 0.599 | 0.207 | 67.1% | 81.5% |
| Model only, games with a line | 340 | 10.87 | 14.40 | 9.29 | 0.608 | 0.211 | 67.6% | – |
| Betting line | 340 | 10.69 | 14.33 | 9.18 | 0.597 | 0.206 | 67.1% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.1%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, December 7

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| MIA @ IND | 118–119 | 110–138 | 55% | IND -1.5 / IND -1.5 | no |
| CHA @ TOR | 101–107 | 111–117 | 69% | TOR -6.3 / TOR -6.5 | yes |
| BKN @ CHI | 114–117 | 118–91 | 40% | CHI -3.4 / CHI -3.5 | no |
| GSW @ NOP | 117–114 | 120–119 | 58% | GSW -2.7 / GSW -3.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +8.1 | +8.1 | +3.5 | +4.5 | 100.9 | +1.5 | 1711 |
| 2 | BOS | +7.0 | +6.8 | +2.0 | +4.9 | 97.1 | +0.0 | 1657 |
| 3 | HOU | +6.8 | +6.6 | +4.8 | +2.0 | 97.4 | +0.0 | 1651 |
| 4 | LAL | +5.6 | +5.6 | +4.0 | +1.6 | 100.2 | -1.9 | 1619 |
| 5 | DET | +4.2 | +4.1 | +1.3 | +2.9 | 97.1 | -1.5 | 1621 |
| 6 | MIN | +4.0 | +4.1 | +1.2 | +2.8 | 102.5 | -2.3 | 1635 |
| 7 | NYK | +2.8 | +2.7 | -0.2 | +3.0 | 96.2 | -0.2 | 1610 |
| 8 | POR | +2.8 | +2.9 | +0.8 | +2.0 | 102.0 | -1.0 | 1581 |
| 9 | OKC | +2.8 | +2.8 | -0.2 | +3.0 | 100.1 | -0.2 | 1563 |
| 10 | TOR | +1.5 | +1.5 | +1.3 | +0.3 | 98.4 | -2.2 | 1502 |
| 11 | PHI | +1.4 | +1.3 | +0.9 | +0.5 | 98.5 | -0.6 | 1572 |
| 12 | ORL | +1.3 | +1.2 | -0.7 | +1.9 | 95.8 | +1.8 | 1541 |
| 13 | MIA | +1.0 | +1.1 | +2.0 | -1.0 | 104.0 | -0.7 | 1550 |
| 14 | DEN | +0.6 | +0.6 | +2.0 | -1.4 | 100.6 | +0.6 | 1539 |
| 15 | GSW | +0.3 | +0.3 | -0.6 | +0.9 | 101.0 | -1.5 | 1467 |
| 16 | MEM | -0.3 | -0.3 | -0.1 | -0.2 | 97.6 | +1.8 | 1522 |
| 17 | CLE | -0.5 | -0.6 | +1.1 | -1.6 | 101.2 | +0.0 | 1504 |
| 18 | IND | -0.6 | -0.6 | +0.6 | -1.2 | 102.3 | +1.4 | 1438 |
| 19 | PHX | -0.6 | -0.6 | -0.1 | -0.5 | 99.4 | +1.2 | 1493 |
| 20 | DAL | -1.0 | -1.0 | -0.8 | -0.2 | 101.8 | +1.4 | 1468 |
| 21 | ATL | -1.4 | -1.5 | -2.1 | +0.7 | 103.3 | +1.2 | 1582 |
| 22 | UTA | -2.2 | -2.3 | -1.7 | -0.5 | 101.8 | -4.2 | 1371 |
| 23 | LAC | -3.6 | -3.5 | -2.0 | -1.5 | 98.4 | +0.9 | 1425 |
| 24 | CHA | -4.0 | -3.8 | -2.8 | -1.2 | 95.2 | +0.0 | 1434 |
| 25 | NOP | -4.9 | -5.2 | -1.8 | -3.2 | 104.8 | +0.2 | 1362 |
| 26 | WAS | -5.4 | -5.4 | -2.2 | -3.2 | 100.4 | +0.1 | 1338 |
| 27 | MIL | -5.4 | -5.6 | -1.9 | -3.6 | 103.1 | -0.3 | 1351 |
| 28 | BKN | -5.6 | -5.5 | -1.3 | -4.3 | 97.8 | +1.1 | 1370 |
| 29 | CHI | -5.8 | -6.0 | -2.8 | -3.0 | 103.4 | -0.1 | 1390 |
| 30 | SAC | -8.8 | -8.8 | -4.4 | -4.3 | 100.0 | -0.7 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.6 | +2.8 | +5.8 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.3 | -0.2 | 37 |
| 3 | Alex Caruso | OKC | +5.0 | +0.4 | +4.6 | 26 |
| 4 | Kawhi Leonard | TOR | +4.5 | +3.6 | +0.9 | 30 |
| 5 | Giannis Antetokounmpo | MIA | +4.5 | +4.0 | +0.5 | 33 |
| 6 | Luka Doncic | LAL | +4.3 | +4.8 | -0.5 | 37 |
| 7 | Nikola Jokic | DEN | +4.3 | +4.1 | +0.2 | 37 |
| 8 | Kyrie Irving | DAL | +3.5 | +3.3 | +0.1 | 32 |
| 9 | Stephen Curry | GSW | +3.3 | +5.1 | -1.7 | 24 |
| 10 | Dyson Daniels | ATL | +3.3 | +0.3 | +3.0 | 36 |
| 11 | Joel Embiid | PHI | +3.0 | +1.6 | +1.4 | 33 |
| 12 | Derrick White | BOS | +2.8 | +0.6 | +2.2 | 31 |
| 13 | Franz Wagner | ORL | +2.5 | +1.3 | +1.2 | 36 |
| 14 | Neemias Queta | BOS | +2.4 | +0.3 | +2.2 | 22 |
| 15 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 16 | Pascal Siakam | IND | +2.2 | +1.7 | +0.5 | 29 |
| 17 | Fred VanVleet | HOU | +2.2 | +1.9 | +0.2 | 28 |
| 18 | Ausar Thompson | DET | +2.2 | +0.3 | +1.9 | 33 |
| 19 | Bam Adebayo | MIA | +2.2 | +1.7 | +0.5 | 35 |
| 20 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 21 | Damian Lillard | POR | +2.0 | +2.2 | -0.2 | 32 |
| 22 | Anthony Davis | WAS | +1.9 | +0.8 | +1.1 | 38 |
| 23 | LaMelo Ball | MIN | +1.9 | +3.4 | -1.5 | 30 |
| 24 | Kevin Durant | HOU | +1.9 | +3.6 | -1.7 | 32 |
| 25 | Herbert Jones | NOP | +1.8 | -1.4 | +3.3 | 24 |
| 26 | Marcus Smart | HOU | +1.8 | +0.3 | +1.6 | 25 |
| 27 | Day'Ron Sharpe | BKN | +1.7 | +0.7 | +1.0 | 28 |
| 28 | Paul George | BOS | +1.7 | +0.5 | +1.1 | 32 |
| 29 | Karl-Anthony Towns | NYK | +1.5 | +2.0 | -0.5 | 33 |
| 30 | Zion Williamson | NOP | +1.5 | +2.4 | -0.9 | 34 |

## Current model fit

- Fitted on 5622 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 10.9 with correlation 0.23; 5.1% of recent games went to overtime.
