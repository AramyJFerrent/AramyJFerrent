# NBA score predictions

Updated Thu Dec 10, 2026 04:54 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Thursday, December 10

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NYK @ CHA | NYK 107, CHA 102 | NYK 63% | NYK -170 / CHA +170<br>posted NYK -197 / CHA +165 | NYK -4.4 / NYK -4.5 (fav covers 51%) | 208.8 / 208.5 (over 50%) | 93–120 / 88–116 | 6% | NYK: OG Anunoby (day-to-day) (-0.2)<br>CHA: Kon Knueppel (out) (+0.0) | no edge | no edge | no edge |
| 7:00 PM | CHI @ ORL | CHI 106, ORL 114 | ORL 72% | CHI +260 / ORL -260<br>posted CHI +276 / ORL -344 | ORL -7.8 / ORL -7.5 (fav covers 51%) | 220.8 / 220.5 (over 50%) | 92–121 / 100–128 | 5% | CHI: Josh Giddey (day-to-day); Caleb Wilson (out) (+0.8)<br>ORL: Paolo Banchero (out) (+1.9) | no edge | no edge | no edge |
| 7:00 PM | IND @ WAS | IND 119, WAS 114 | IND 62% | IND -165 / WAS +165<br>posted IND -197 / WAS +164 | IND -4.3 / IND -4.5 (fav covers 51%) | 232.7 / 232.5 (over 49%) | 104–133 / 100–129 | 5% | IND: Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+1.4)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.1) | no edge | no edge | no edge |
| 7:00 PM | DET @ PHI | DET 105, PHI 109 | PHI 64% | DET +175 / PHI -175<br>posted DET +171 / PHI -205 | PHI -4.5 / PHI -5.5 (fav covers 48%) | 213.7 / 213.5 (over 50%) | 90–119 / 95–123 | 5% | DET: Cade Cunningham (out); Jalen Duren (out); Paul Reed (out) (-2.5)<br>PHI: Dean Wade (out); Jaylen Brown (out); Adem Bona (day-to-day) (-0.5) | no edge | no edge | no edge |
| 7:30 PM | NOP @ BKN | NOP 115, BKN 117 | BKN 55% | NOP +120 / BKN -120<br>posted NOP -107 / BKN -111 | BKN -1.6 / BKN -1.5 (fav covers 52%) | 231.5 / 231.5 (over 49%) | 100–130 / 102–131 | 5% | BKN: Nolan Traore (out); Moritz Wagner (out) (+1.2) | no edge | no edge | no edge |
| 7:30 PM | CLE @ MIA | CLE 117, MIA 119 | MIA 55% | CLE +120 / MIA -120<br>posted CLE +106 / MIA -125 | MIA -1.7 / MIA -1.5 (fav covers 52%) | 235.8 / 235.5 (over 50%) | 103–132 / 104–133 | 6% | CLE: Evan Mobley (out); Meleek Thomas (day-to-day) (+0.0)<br>MIA: Giannis Antetokounmpo (day-to-day); Klay Thompson (day-to-day) (-0.7) | no edge | no edge | no edge |
| 8:00 PM | TOR @ MIL | TOR 116, MIL 110 | TOR 67% | TOR -200 / MIL +200<br>posted TOR -277 / MIL +227 | TOR -5.9 / TOR -6.5 (fav covers 49%) | 226.6 / 226.5 (over 49%) | 102–130 / 96–125 | 5% | TOR: RJ Barrett (out); Kawhi Leonard (out) (-2.2)<br>MIL: Myles Turner (out) (-0.3) | no edge | no edge | no edge |
| 8:00 PM | POR @ DAL | POR 113, DAL 114 | DAL 54% | POR +120 / DAL -120<br>posted POR +101 / DAL -119 | DAL -1.4 / DAL -1.5 (fav covers 52%) | 226.6 / 226.5 (over 50%) | 98–127 / 100–128 | 5% | POR: Damian Lillard (out); Jrue Holiday (out) (-2.1)<br>DAL: P.J. Washington (day-to-day); Dereck Lively II (out); Sergio de Larrea (out); Walter Clayton Jr. (day-to-day) (+1.0) | no edge | no edge | no edge |
| 9:00 PM | OKC @ PHX | OKC 112, PHX 109 | OKC 60% | OKC -150 / PHX +150<br>posted OKC -155 / PHX +131 | OKC -3.1 / OKC -3.5 (fav covers 51%) | 220.7 / 220.5 (over 50%) | 97–126 / 94–123 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Cason Wallace (out); Jaylin Williams (out) (-0.3)<br>PHX: Mark Williams (out) (+0.4) | no edge | no edge | no edge |
| 10:00 PM | DEN @ GSW | DEN 117, GSW 115 | DEN 54% | DEN -115 / GSW +115<br>posted DEN -115 / GSW -103 | DEN -1.5 / DEN -1.5 (fav covers 51%) | 231.8 / 231.5 (over 50%) | 102–131 / 101–130 | 5% | DEN: Spencer Jones (out) (+0.7)<br>GSW: Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out); Gary Payton II (day-to-day) (-1.5) | no edge | no edge | no edge |
| 10:00 PM | UTA @ LAL | UTA 108, LAL 115 | LAL 70% | UTA +240 / LAL -240<br>posted UTA +198 / LAL -239 | LAL -7.1 / LAL -6.5 (fav covers 53%) | 222.3 / 222.5 (over 49%) | 93–122 / 101–129 | 5% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out); Josh Green (out) (-4.2)<br>LAL: Luka Doncic (out) (-4.3) | no edge | no edge | no edge |
| 10:00 PM | MIN @ SAC | MIN 113, SAC 104 | MIN 76% | MIN -325 / SAC +325<br>posted MIN -424 / SAC +331 | MIN -9.5 / MIN -9.5 (fav covers 50%) | 217.3 / 217.5 (over 49%) | 100–127 / 90–118 | 4% | MIN: Anthony Edwards (out); Terrence Shannon Jr. (day-to-day); LaMelo Ball (out); Joan Beringer (day-to-day); Donte DiVincenzo (out); Jaylen Clark (out) (-1.3)<br>SAC: Zach LaVine (out) (-0.7) | no edge | no edge | no edge |
| 10:30 PM | HOU @ LAC | HOU 115, LAC 106 | HOU 75% | HOU -300 / LAC +300<br>posted HOU -410 / LAC +322 | HOU -9.2 / HOU -9.5 (fav covers 48%) | 221.7 / 221.5 (over 50%) | 101–129 / 92–121 | 4% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.9) | no edge | no edge | no edge |

## Friday, December 11

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 PM | SAS @ BOS | SAS 107, BOS 104 | SAS 58% | SAS -135 / BOS +135<br>posted SAS -155 / BOS +130 | SAS -2.5 / SAS -2.5 (fav covers 51%) | 211.5 / 211.5 (over 49%) | 93–121 / 91–119 | 5% | SAS: Tobias Harris (out); Dylan Harper (day-to-day); Keldon Johnson (day-to-day); Luke Kornet (day-to-day) (+1.5) | no edge | no edge | no edge |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 342 | 10.68 | 14.32 | 9.17 | 0.597 | 0.206 | 67.3% | 81.6% |
| Model only (before blending) | 342 | 10.86 | 14.41 | 9.28 | 0.607 | 0.210 | 67.8% | – |
| Elo | 342 | 11.29 | – | – | 0.644 | 0.226 | 62.9% | – |
| Final prediction, games with a line | 342 | 10.68 | 14.32 | 9.17 | 0.597 | 0.206 | 67.3% | 81.6% |
| Model only, games with a line | 342 | 10.86 | 14.41 | 9.28 | 0.607 | 0.210 | 67.8% | – |
| Betting line | 342 | 10.68 | 14.32 | 9.17 | 0.596 | 0.205 | 67.3% | – |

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

### Results, Tuesday, December 8

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| BOS @ ATL | 111–105 | 111–97 | 66% | BOS -5.4 / BOS -5.5 | yes |
| SAS @ MEM | 113–104 | 109–91 | 76% | SAS -9.2 / SAS -9.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +8.2 | +8.2 | +3.4 | +4.7 | 100.7 | +1.5 | 1721 |
| 2 | BOS | +7.5 | +7.3 | +2.1 | +5.4 | 97.2 | +0.0 | 1669 |
| 3 | HOU | +6.8 | +6.6 | +4.8 | +2.0 | 97.4 | +0.0 | 1651 |
| 4 | LAL | +5.6 | +5.6 | +4.0 | +1.6 | 100.2 | -4.2 | 1619 |
| 5 | DET | +4.2 | +4.1 | +1.4 | +2.9 | 97.1 | -2.4 | 1621 |
| 6 | MIN | +4.0 | +4.1 | +1.2 | +2.8 | 102.5 | -1.3 | 1635 |
| 7 | NYK | +2.8 | +2.7 | -0.2 | +3.0 | 96.3 | -0.2 | 1610 |
| 8 | POR | +2.8 | +2.8 | +0.8 | +1.9 | 102.0 | -2.1 | 1581 |
| 9 | OKC | +2.8 | +2.8 | -0.2 | +3.0 | 100.1 | -0.3 | 1563 |
| 10 | TOR | +1.5 | +1.5 | +1.3 | +0.2 | 98.5 | -2.2 | 1502 |
| 11 | PHI | +1.3 | +1.3 | +0.9 | +0.5 | 98.5 | -0.5 | 1572 |
| 12 | ORL | +1.3 | +1.2 | -0.7 | +1.9 | 95.8 | +1.9 | 1541 |
| 13 | MIA | +1.0 | +1.1 | +2.0 | -1.0 | 104.0 | -0.7 | 1550 |
| 14 | DEN | +0.6 | +0.6 | +2.0 | -1.4 | 100.6 | +0.7 | 1539 |
| 15 | GSW | +0.2 | +0.2 | -0.6 | +0.9 | 101.0 | -1.5 | 1467 |
| 16 | MEM | -0.5 | -0.5 | -0.2 | -0.3 | 97.5 | +1.7 | 1513 |
| 17 | CLE | -0.6 | -0.6 | +1.1 | -1.6 | 101.2 | +0.0 | 1504 |
| 18 | IND | -0.6 | -0.6 | +0.6 | -1.2 | 102.3 | +1.4 | 1438 |
| 19 | PHX | -0.6 | -0.6 | -0.1 | -0.5 | 99.4 | +0.4 | 1493 |
| 20 | DAL | -1.0 | -1.0 | -0.8 | -0.2 | 101.8 | +1.0 | 1468 |
| 21 | ATL | -1.4 | -1.4 | -2.1 | +0.7 | 103.3 | +1.2 | 1570 |
| 22 | UTA | -2.2 | -2.3 | -1.7 | -0.5 | 101.8 | -4.2 | 1371 |
| 23 | LAC | -3.6 | -3.5 | -2.0 | -1.6 | 98.4 | +0.9 | 1425 |
| 24 | CHA | -4.0 | -3.8 | -2.8 | -1.2 | 95.2 | +0.0 | 1434 |
| 25 | NOP | -4.9 | -5.2 | -1.7 | -3.2 | 104.8 | +0.2 | 1362 |
| 26 | WAS | -5.4 | -5.4 | -2.2 | -3.2 | 100.4 | +0.1 | 1338 |
| 27 | MIL | -5.4 | -5.6 | -1.9 | -3.6 | 103.1 | -0.3 | 1351 |
| 28 | BKN | -5.6 | -5.5 | -1.3 | -4.4 | 97.8 | +1.1 | 1370 |
| 29 | CHI | -5.8 | -6.0 | -2.8 | -3.0 | 103.3 | +0.8 | 1390 |
| 30 | SAC | -8.8 | -8.8 | -4.4 | -4.4 | 100.0 | -0.7 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.8 | +2.8 | +6.0 | 35 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.3 | -0.2 | 37 |
| 3 | Alex Caruso | OKC | +5.0 | +0.4 | +4.6 | 26 |
| 4 | Kawhi Leonard | TOR | +4.5 | +3.6 | +0.9 | 30 |
| 5 | Giannis Antetokounmpo | MIA | +4.5 | +4.0 | +0.5 | 33 |
| 6 | Luka Doncic | LAL | +4.3 | +4.8 | -0.5 | 37 |
| 7 | Nikola Jokic | DEN | +4.3 | +4.1 | +0.2 | 37 |
| 8 | Kyrie Irving | DAL | +3.5 | +3.4 | +0.1 | 32 |
| 9 | Dyson Daniels | ATL | +3.4 | +0.4 | +2.9 | 36 |
| 10 | Stephen Curry | GSW | +3.3 | +5.1 | -1.7 | 24 |
| 11 | Derrick White | BOS | +3.1 | +0.8 | +2.4 | 31 |
| 12 | Joel Embiid | PHI | +3.0 | +1.6 | +1.4 | 33 |
| 13 | Franz Wagner | ORL | +2.5 | +1.4 | +1.2 | 36 |
| 14 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 15 | Pascal Siakam | IND | +2.2 | +1.7 | +0.5 | 29 |
| 16 | Fred VanVleet | HOU | +2.2 | +2.0 | +0.2 | 28 |
| 17 | Ausar Thompson | DET | +2.2 | +0.3 | +1.9 | 33 |
| 18 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 19 | Bam Adebayo | MIA | +2.2 | +1.7 | +0.5 | 35 |
| 20 | Neemias Queta | BOS | +2.1 | +0.3 | +1.8 | 24 |
| 21 | Damian Lillard | POR | +2.0 | +2.2 | -0.2 | 32 |
| 22 | Paul George | BOS | +2.0 | +0.7 | +1.3 | 33 |
| 23 | LaMelo Ball | MIN | +1.9 | +3.4 | -1.5 | 30 |
| 24 | Anthony Davis | WAS | +1.9 | +0.8 | +1.1 | 38 |
| 25 | Kevin Durant | HOU | +1.9 | +3.6 | -1.7 | 32 |
| 26 | Herbert Jones | NOP | +1.8 | -1.4 | +3.2 | 24 |
| 27 | Marcus Smart | HOU | +1.8 | +0.3 | +1.6 | 25 |
| 28 | Day'Ron Sharpe | BKN | +1.7 | +0.7 | +1.0 | 28 |
| 29 | De'Aaron Fox | SAS | +1.7 | +1.6 | +0.1 | 32 |
| 30 | Karl-Anthony Towns | NYK | +1.5 | +2.0 | -0.5 | 33 |

## Current model fit

- Fitted on 5624 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.12 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 10.9 with correlation 0.23; 5.1% of recent games went to overtime.
