# NBA score predictions

Updated Tue Dec 15, 2026 05:56 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 15

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 PM | SAS @ CLE | SAS 115, CLE 110 | SAS 64% | SAS -180 / CLE +180<br>posted SAS -194 / CLE +162 | SAS -5.2 / SAS -4.5 (fav covers 53%) | 225.8 / 225.5 (over 50%) | 101–130 / 96–125 | 5% | SAS: De'Aaron Fox (out); Dylan Harper (day-to-day); Keldon Johnson (out); Luke Kornet (out) (+1.6) | no edge | no edge | no edge |
| 11:00 PM | DEN @ POR | DEN 116, POR 115 | DEN 53% | DEN -115 / POR +115<br>posted DEN -121 / POR +102 | DEN -1 / DEN -1.5 (fav covers 50%) | 231.7 / 231.5 (over 49%) | 102–131 / 101–130 | 5% | DEN: Spencer Jones (out) (+0.7)<br>POR: Toumani Camara (day-to-day); Damian Lillard (out); Jrue Holiday (out) (-2.9) | no edge | no edge | no edge |

## Wednesday, December 16

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | WAS @ BOS | WAS 101, BOS 116 | BOS 87% | WAS +650 / BOS -650 | BOS -14.8 | 217.2 | 87–116 / 102–130 | 3% | WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.1)<br>BOS: Jayson Tatum (day-to-day); Payton Pritchard (day-to-day); Mitchell Robinson (day-to-day) (+0.2) | no line yet | no line yet | no line yet |
| 7:00 PM | LAC @ CHA | LAC 107, CHA 108 | CHA 53% | LAC +115 / CHA -115 | CHA -1.2 | 215.0 | 93–121 / 94–122 | 5% | LAC: Jordan Miller (out); Bradley Beal (out) (+0.5)<br>CHA: Kon Knueppel (out) (+0.0) | no line yet | no line yet | no line yet |
| 7:00 PM | PHX @ DET | PHX 107, DET 111 | DET 62% | PHX +165 / DET -165 | DET -4 | 217.4 | 93–121 / 97–125 | 5% | PHX: Collin Gillespie (day-to-day); Mark Williams (out); Luke Kennard (out) (-0.1)<br>DET: Cade Cunningham (out); Jalen Duren (out); Paul Reed (out) (-2.5) | no line yet | no line yet | no line yet |
| 7:00 PM | GSW @ IND | GSW 114, IND 116 | IND 56% | GSW +125 / IND -125 | IND -2 | 230.7 | 100–129 / 102–131 | 5% | GSW: Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out) (-1.1)<br>IND: Tyrese Haliburton (day-to-day); Ben Sheppard (out); Quenton Jackson (out) (+0.5) | no line yet | no line yet | no line yet |
| 7:00 PM | CLE @ ORL | CLE 108, ORL 113 | ORL 67% | CLE +200 / ORL -200 | ORL -5.6 | 221.3 | 94–122 / 99–128 | 5% | ORL: Paolo Banchero (out); Franz Wagner (out) (-0.8) | no line yet | no line yet | no line yet |
| 7:30 PM | DAL @ BKN | DAL 114, BKN 111 | DAL 61% | DAL -155 / BKN +155 | DAL -3.5 | 225.3 | 100–129 / 96–126 | 5% | DAL: Kyrie Irving (day-to-day); P.J. Washington (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+0.0)<br>BKN: Trey Murphy III (day-to-day); Nolan Traore (out); Moritz Wagner (out) (+0.9) | no line yet | no line yet | no line yet |
| 7:30 PM | SAS @ TOR | SAS 112, TOR 110 | SAS 56% | SAS -130 / TOR +130 | SAS -2.4 | 221.8 | 98–126 / 95–124 | 5% | SAS: De'Aaron Fox (out); Dylan Harper (day-to-day); Keldon Johnson (out); Luke Kornet (out) (+1.6)<br>TOR: RJ Barrett (day-to-day); Collin Murray-Boyles (day-to-day) (+0.5) | no line yet | no line yet | no line yet |
| 8:00 PM | UTA @ CHI | UTA 115, CHI 116 | CHI 54% | UTA +115 / CHI -115 | CHI -1.2 | 231.4 | 100–130 / 102–131 | 6% | UTA: Darryn Peterson (day-to-day); Josh Green (out) (-0.5)<br>CHI: Caleb Wilson (out) (+1.3) | no line yet | no line yet | no line yet |
| 8:00 PM | MIA @ MEM | MIA 113, MEM 114 | MEM 54% | MIA +115 / MEM -115 | MEM -1.2 | 227.3 | 99–128 / 100–129 | 5% | MEM: Cameron Boozer (out); Ty Jerome (out) (+0.8) | no line yet | no line yet | no line yet |
| 8:00 PM | NYK @ NOP | NYK 115, NOP 110 | NYK 63% | NYK -175 / NOP +175 | NYK -4.5 | 224.9 | 100–129 / 96–125 | 5% | NYK: Miles McBride (day-to-day); Mohamed Diawara (day-to-day) (+0.1) | no line yet | no line yet | no line yet |
| 8:00 PM | SAC @ OKC | SAC 106, OKC 119 | OKC 84% | SAC +505 / OKC -505 | OKC -13.3 | 224.7 | 91–120 / 105–133 | 3% | SAC: Keegan Murray (day-to-day) (-0.3)<br>OKC: Chet Holmgren (out); Isaiah Hartenstein (day-to-day); Jalen Williams (out); Cason Wallace (out) (-0.6) | no line yet | no line yet | no line yet |
| 8:30 PM | MIL @ HOU | MIL 109, HOU 124 | HOU 86% | MIL +625 / HOU -625 | HOU -14.9 | 233.0 | 94–124 / 110–138 | 4% | MIL: Jaime Jaquez Jr. (day-to-day); Kyle Kuzma (day-to-day); Myles Turner (out) (-0.3)<br>HOU: Alperen Sengun (day-to-day); Fred VanVleet (day-to-day) (-0.4) | no line yet | no line yet | no line yet |
| 9:30 PM | LAL @ MIN | LAL 112, MIN 114 | MIN 56% | LAL +125 / MIN -125 | MIN -2 | 226.3 | 98–127 / 100–129 | 5% | LAL: Luka Doncic (day-to-day) (-0.9)<br>MIN: Anthony Edwards (out); Terrence Shannon Jr. (day-to-day); Joan Beringer (day-to-day); Donte DiVincenzo (out); Jaylen Clark (out) (+0.0) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 370 | 10.83 | 14.26 | 9.20 | 0.605 | 0.210 | 66.8% | 81.5% |
| Model only (before blending) | 370 | 11.03 | 14.34 | 9.29 | 0.616 | 0.214 | 67.0% | – |
| Elo | 370 | 11.45 | – | – | 0.653 | 0.230 | 61.9% | – |
| Final prediction, games with a line | 370 | 10.83 | 14.26 | 9.20 | 0.605 | 0.210 | 66.8% | 81.5% |
| Model only, games with a line | 370 | 11.03 | 14.34 | 9.29 | 0.616 | 0.214 | 67.0% | – |
| Betting line | 370 | 10.82 | 14.26 | 9.20 | 0.604 | 0.209 | 66.8% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 4.3%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Sunday, December 13

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| BOS @ BKN | 111–101 | 115–105 | 77% | BOS -9.6 / BOS -9.5 | yes |
| TOR @ OKC | 110–114 | 110–116 | 64% | OKC -4.5 / OKC -4.5 | yes |
| DET @ IND | 109–110 | 108–122 | 53% | IND -1.2 / IND -1.5 | yes |
| HOU @ CHI | 118–108 | 107–115 | 22% | HOU -10.5 / HOU -10.5 | yes |
| LAC @ SAS | 107–114 | 106–111 (OT) | 70% | SAS -7.1 / SAS -6.5 | yes |
| NOP @ SAC | 118–114 | 122–110 | 63% | NOP -4.4 / NOP -4.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +8.0 | +7.7 | +2.0 | +6.0 | 96.7 | +0.2 | 1685 |
| 2 | SAS | +6.9 | +6.9 | +2.3 | +4.6 | 99.2 | +1.6 | 1709 |
| 3 | HOU | +6.7 | +6.6 | +4.7 | +2.0 | 98.8 | -0.3 | 1642 |
| 4 | LAL | +4.7 | +4.7 | +3.3 | +1.3 | 101.1 | -0.9 | 1609 |
| 5 | MIN | +3.7 | +3.8 | +1.3 | +2.4 | 102.1 | +0.0 | 1631 |
| 6 | DET | +3.6 | +3.5 | +1.0 | +2.6 | 97.1 | -2.5 | 1617 |
| 7 | NYK | +3.2 | +3.1 | +0.3 | +2.9 | 95.3 | +0.1 | 1610 |
| 8 | OKC | +3.1 | +3.1 | +0.1 | +3.1 | 99.6 | -0.6 | 1583 |
| 9 | POR | +2.0 | +2.1 | +0.5 | +1.5 | 102.3 | -2.9 | 1543 |
| 10 | TOR | +1.8 | +1.8 | +1.6 | +0.2 | 99.2 | +0.5 | 1506 |
| 11 | MIA | +1.5 | +1.5 | +1.8 | -0.3 | 103.1 | +0.0 | 1577 |
| 12 | GSW | +1.3 | +1.4 | +0.1 | +1.2 | 101.0 | -1.1 | 1499 |
| 13 | ORL | +1.1 | +1.1 | -0.7 | +1.8 | 95.7 | -0.8 | 1548 |
| 14 | PHI | +0.5 | +0.5 | +0.3 | +0.2 | 98.4 | -1.0 | 1535 |
| 15 | DAL | +0.1 | +0.1 | -0.2 | +0.3 | 102.3 | +0.0 | 1496 |
| 16 | DEN | +0.0 | +0.0 | +2.0 | -2.0 | 101.9 | +0.7 | 1529 |
| 17 | MEM | -0.1 | -0.1 | +0.0 | -0.1 | 98.3 | +0.8 | 1521 |
| 18 | IND | -0.2 | -0.2 | +0.9 | -1.0 | 102.5 | +0.5 | 1453 |
| 19 | PHX | -1.2 | -1.1 | +0.4 | -1.6 | 97.4 | -0.1 | 1468 |
| 20 | ATL | -1.7 | -1.7 | -1.9 | +0.2 | 103.4 | +1.4 | 1580 |
| 21 | CLE | -1.7 | -1.7 | +0.4 | -2.1 | 101.2 | +0.0 | 1471 |
| 22 | UTA | -2.5 | -2.6 | -1.9 | -0.6 | 104.0 | -0.5 | 1370 |
| 23 | LAC | -3.3 | -3.3 | -2.0 | -1.4 | 99.4 | +0.5 | 1418 |
| 24 | CHA | -3.6 | -3.3 | -2.5 | -1.1 | 94.2 | +0.0 | 1434 |
| 25 | NOP | -3.7 | -3.8 | -0.6 | -3.1 | 104.4 | +0.6 | 1369 |
| 26 | WAS | -4.9 | -4.9 | -2.3 | -2.6 | 100.0 | +0.1 | 1335 |
| 27 | CHI | -5.2 | -5.3 | -2.5 | -2.6 | 102.8 | +1.3 | 1419 |
| 28 | MIL | -6.0 | -6.2 | -1.7 | -4.3 | 103.4 | -0.3 | 1336 |
| 29 | BKN | -6.2 | -6.0 | -2.5 | -3.6 | 97.6 | +0.8 | 1371 |
| 30 | SAC | -8.3 | -8.4 | -4.4 | -3.8 | 101.7 | -0.3 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.8 | +2.7 | +6.2 | 37 |
| 2 | Alex Caruso | OKC | +4.9 | +0.4 | +4.4 | 28 |
| 3 | Giannis Antetokounmpo | MIA | +4.8 | +4.0 | +0.8 | 32 |
| 4 | Shai Gilgeous-Alexander | OKC | +4.6 | +5.0 | -0.3 | 36 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 6 | Luka Doncic | LAL | +4.4 | +4.9 | -0.5 | 37 |
| 7 | Nikola Jokic | DEN | +4.3 | +4.1 | +0.2 | 33 |
| 8 | Kyrie Irving | DAL | +3.9 | +3.5 | +0.3 | 33 |
| 9 | Stephen Curry | GSW | +3.7 | +5.3 | -1.7 | 27 |
| 10 | Dyson Daniels | ATL | +3.1 | +0.2 | +2.9 | 33 |
| 11 | Derrick White | BOS | +2.7 | +0.3 | +2.3 | 34 |
| 12 | Franz Wagner | ORL | +2.7 | +1.4 | +1.3 | 30 |
| 13 | Bam Adebayo | MIA | +2.6 | +2.0 | +0.7 | 31 |
| 14 | Ausar Thompson | DET | +2.5 | +0.5 | +2.0 | 31 |
| 15 | Fred VanVleet | HOU | +2.4 | +2.2 | +0.2 | 30 |
| 16 | Pascal Siakam | IND | +2.3 | +1.8 | +0.6 | 29 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 19 | Paul George | BOS | +2.2 | +0.7 | +1.5 | 34 |
| 20 | Herbert Jones | NOP | +2.1 | -1.2 | +3.3 | 25 |
| 21 | Neemias Queta | BOS | +2.1 | +0.1 | +2.0 | 23 |
| 22 | Kevin Durant | HOU | +2.0 | +3.8 | -1.7 | 35 |
| 23 | Joel Embiid | PHI | +2.0 | +1.0 | +1.0 | 33 |
| 24 | Damian Lillard | POR | +2.0 | +2.1 | -0.1 | 32 |
| 25 | LaMelo Ball | MIN | +1.9 | +3.3 | -1.4 | 30 |
| 26 | Karl-Anthony Towns | NYK | +1.9 | +2.5 | -0.7 | 33 |
| 27 | Day'Ron Sharpe | BKN | +1.8 | +0.6 | +1.1 | 29 |
| 28 | De'Aaron Fox | SAS | +1.6 | +1.6 | +0.0 | 28 |
| 29 | Dean Wade | PHI | +1.6 | +0.7 | +0.9 | 28 |
| 30 | Anthony Davis | WAS | +1.6 | +0.5 | +1.1 | 35 |

## Current model fit

- Fitted on 5652 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.1% of recent games went to overtime.
