# NBA score predictions

Updated Mon Dec 14, 2026 10:14 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Monday, December 14

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | TOR @ CHA | TOR 107, CHA 106 | TOR 55% | TOR -120 / CHA +120<br>posted TOR -112 / CHA -105 | TOR -1.5 / TOR -1.5 (fav covers 53%) | 212.6 / 212.5 (over 49%) | 93–121 / 92–119 | 5% | TOR: Collin Murray-Boyles (out) (+0.8)<br>CHA: Kon Knueppel (out) (+0.0) | no edge | no edge | no edge |
| 7:00 PM | BKN @ DET | BKN 103, DET 111 | DET 74% | BKN +285 / DET -285<br>posted BKN +262 / DET -325 | DET -8.3 / DET -8.5 (fav covers 49%) | 213.7 / 213.5 (over 50%) | 88–117 / 98–125 | 5% | BKN: Nolan Traore (out); Grant Nelson (out); Moritz Wagner (out) (+1.4)<br>DET: Cade Cunningham (out); Jalen Duren (out); Paul Reed (day-to-day) (-1.6) | no edge | no edge | no edge |
| 7:00 PM | PHI @ ORL | PHI 106, ORL 105 | PHI 52% | PHI -110 / ORL +110<br>posted PHI -128 / ORL +108 | PHI -0.8 / PHI -1.5 (fav covers 50%) | 210.9 / 210.5 (over 50%) | 92–120 / 91–119 | 6% | PHI: Dean Wade (out); Jaylen Brown (out); Dominick Barlow (day-to-day) (-0.9)<br>ORL: Paolo Banchero (out); Franz Wagner (out) (-0.8) | no edge | no edge | no edge |
| 7:30 PM | WAS @ BOS | WAS 102, BOS 112 | BOS 76% | WAS +320 / BOS -320<br>posted WAS +309 / BOS -392 | BOS -9.6 / BOS -9.5 (fav covers 49%) | 214.3 / 214.5 (over 49%) | 88–117 / 98–126 | 4% | WAS: Kyshawn George (day-to-day); Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (-0.1)<br>BOS: Paul George (out); Payton Pritchard (out); Neemias Queta (out) (-2.6) | no edge | no edge | no edge |
| 8:00 PM | MIA @ CHI | MIA 122, CHI 114 | MIA 72% | MIA -260 / CHI +260<br>posted MIA -300 / CHI +243 | MIA -8.2 / MIA -8.5 (fav covers 50%) | 235.3 / 235.5 (over 49%) | 107–136 / 99–128 | 4% | MIA: Pelle Larsson (day-to-day) (+0.3)<br>CHI: Norman Powell (out); Caleb Wilson (out) (+0.5) | no edge | no edge | no edge |
| 8:00 PM | MIL @ DAL | MIL 112, DAL 120 | DAL 71% | MIL +250 / DAL -250<br>posted MIL +228 / DAL -279 | DAL -7.6 / DAL -7.5 (fav covers 51%) | 231.4 / 231.5 (over 49%) | 97–127 / 105–134 | 4% | MIL: Kyle Kuzma (day-to-day); Myles Turner (out) (+0.1)<br>DAL: Kyrie Irving (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (+0.3) | no edge | no edge | no edge |
| 8:00 PM | GSW @ MEM | GSW 112, MEM 111 | GSW 51% | GSW -105 / MEM +105<br>posted GSW -117 / MEM -101 | GSW -0.8 / GSW -1.5 (fav covers 49%) | 223.6 / 223.5 (over 49%) | 98–126 / 97–126 | 5% | GSW: Moses Moody (out); Jimmy Butler III (out); Draymond Green (day-to-day); Kristaps Porzingis (out); Gary Payton II (day-to-day) (-1.2)<br>MEM: Cameron Boozer (out); Ty Jerome (out) (+0.7) | no edge | no edge | no edge |
| 8:30 PM | NYK @ HOU | NYK 104, HOU 108 | HOU 62% | NYK +165 / HOU -165<br>posted NYK +150 / HOU -179 | HOU -4.3 / HOU -4.5 (fav covers 50%) | 212.7 / 212.5 (over 50%) | 90–118 / 95–122 | 5% | NYK: Jalen Brunson (day-to-day); Miles McBride (out) (-0.4) | no edge | no edge | no edge |
| 9:00 PM | ATL @ PHX | ATL 111, PHX 113 | PHX 55% | ATL +120 / PHX -120<br>posted ATL +105 / PHX -124 | PHX -1.5 / PHX -1.5 (fav covers 52%) | 223.6 / 223.5 (over 49%) | 97–125 / 98–127 | 5% | ATL: CJ McCollum (out); Jalen Johnson (out); Luguentz Dort (out) (+1.1)<br>PHX: Mark Williams (out); Khaman Maluach (day-to-day); Luke Kennard (out) (+0.2) | no edge | no edge | no edge |
| 9:00 PM | MIN @ UTA | MIN 115, UTA 111 | MIN 64% | MIN -175 / UTA +175<br>posted MIN -195 / UTA +163 | MIN -4.5 / MIN -4.5 (fav covers 52%) | 225.6 / 225.5 (over 50%) | 101–129 / 96–125 | 5% | MIN: Anthony Edwards (out); LaMelo Ball (out); Terrence Shannon Jr. (day-to-day); Joan Beringer (day-to-day); Donte DiVincenzo (out); Jaylen Clark (out) (-1.4)<br>UTA: Jaren Jackson Jr. (out); Josh Green (out) (-1.6) | no edge | no edge | no edge |
| 10:00 PM | NOP @ LAL | NOP 111, LAL 118 | LAL 71% | NOP +250 / LAL -250<br>posted NOP +217 / LAL -265 | LAL -7.4 / LAL -7.5 (fav covers 50%) | 228.5 / 228.5 (over 49%) | 96–125 / 104–132 | 4% | LAL: Luka Doncic (out) (-3.9) | no edge | no edge | no edge |

## Tuesday, December 15

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8:00 PM | SAS @ CLE | SAS 116, CLE 109 | SAS 69% | SAS -225 / CLE +225 | SAS -6.7 | 224.8 | 102–130 / 94–124 | 5% | SAS: De'Aaron Fox (out); Dylan Harper (out); Keldon Johnson (out) (+0.7) | no line yet | no line yet | no line yet |
| 11:00 PM | DEN @ POR | DEN 116, POR 117 | POR 53% | DEN +110 / POR -110 | POR -0.9 | 232.8 | 101–131 / 102–132 | 6% | DEN: Spencer Jones (out) (+0.7)<br>POR: Damian Lillard (out); Jrue Holiday (out) (-2.6) | no line yet | no line yet | no line yet |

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
| 1 | BOS | +8.0 | +7.7 | +2.0 | +6.0 | 96.7 | -2.5 | 1685 |
| 2 | SAS | +6.9 | +6.9 | +2.3 | +4.6 | 99.1 | +0.7 | 1709 |
| 3 | HOU | +6.7 | +6.6 | +4.7 | +2.0 | 98.8 | +0.0 | 1642 |
| 4 | LAL | +4.7 | +4.7 | +3.3 | +1.3 | 101.1 | -3.8 | 1609 |
| 5 | MIN | +3.7 | +3.8 | +1.3 | +2.4 | 102.1 | -1.4 | 1631 |
| 6 | DET | +3.6 | +3.5 | +1.0 | +2.6 | 97.1 | -1.6 | 1617 |
| 7 | NYK | +3.2 | +3.0 | +0.3 | +2.9 | 95.3 | -0.3 | 1610 |
| 8 | OKC | +3.1 | +3.1 | +0.0 | +3.0 | 99.6 | -0.9 | 1583 |
| 9 | POR | +2.0 | +2.1 | +0.5 | +1.5 | 102.3 | -2.6 | 1543 |
| 10 | TOR | +1.8 | +1.8 | +1.6 | +0.2 | 99.2 | +0.9 | 1506 |
| 11 | MIA | +1.5 | +1.5 | +1.8 | -0.3 | 103.1 | +0.3 | 1577 |
| 12 | GSW | +1.3 | +1.4 | +0.1 | +1.2 | 101.1 | -1.2 | 1499 |
| 13 | ORL | +1.1 | +1.1 | -0.7 | +1.8 | 95.6 | -0.8 | 1548 |
| 14 | PHI | +0.5 | +0.5 | +0.3 | +0.2 | 98.4 | -1.0 | 1535 |
| 15 | DAL | +0.1 | +0.1 | -0.2 | +0.3 | 102.3 | +0.3 | 1496 |
| 16 | DEN | +0.0 | +0.0 | +2.0 | -2.0 | 101.9 | +0.7 | 1529 |
| 17 | MEM | -0.1 | -0.1 | +0.0 | -0.1 | 98.3 | +0.7 | 1521 |
| 18 | IND | -0.2 | -0.2 | +0.9 | -1.0 | 102.5 | +0.5 | 1453 |
| 19 | PHX | -1.2 | -1.1 | +0.4 | -1.6 | 97.4 | +0.2 | 1468 |
| 20 | ATL | -1.7 | -1.7 | -1.9 | +0.2 | 103.5 | +1.1 | 1580 |
| 21 | CLE | -1.7 | -1.7 | +0.4 | -2.1 | 101.3 | +0.4 | 1471 |
| 22 | UTA | -2.5 | -2.6 | -1.9 | -0.6 | 104.0 | -1.6 | 1370 |
| 23 | LAC | -3.3 | -3.3 | -2.0 | -1.4 | 99.4 | +0.9 | 1418 |
| 24 | CHA | -3.6 | -3.4 | -2.5 | -1.1 | 94.2 | +0.0 | 1434 |
| 25 | NOP | -3.7 | -3.8 | -0.6 | -3.1 | 104.4 | +0.6 | 1369 |
| 26 | WAS | -4.9 | -4.9 | -2.3 | -2.6 | 100.0 | -0.1 | 1335 |
| 27 | CHI | -5.2 | -5.3 | -2.5 | -2.6 | 102.8 | +0.5 | 1419 |
| 28 | MIL | -6.0 | -6.2 | -1.7 | -4.3 | 103.5 | +0.1 | 1336 |
| 29 | BKN | -6.2 | -6.0 | -2.5 | -3.6 | 97.6 | +1.4 | 1371 |
| 30 | SAC | -8.3 | -8.4 | -4.5 | -3.8 | 101.7 | -0.8 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.8 | +2.7 | +6.2 | 37 |
| 2 | Alex Caruso | OKC | +4.9 | +0.4 | +4.4 | 28 |
| 3 | Giannis Antetokounmpo | MIA | +4.8 | +4.0 | +0.8 | 32 |
| 4 | Shai Gilgeous-Alexander | OKC | +4.6 | +4.9 | -0.3 | 36 |
| 5 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 6 | Luka Doncic | LAL | +4.4 | +4.9 | -0.5 | 37 |
| 7 | Nikola Jokic | DEN | +4.3 | +4.1 | +0.2 | 33 |
| 8 | Kyrie Irving | DAL | +3.9 | +3.5 | +0.3 | 33 |
| 9 | Stephen Curry | GSW | +3.7 | +5.3 | -1.7 | 27 |
| 10 | Dyson Daniels | ATL | +3.1 | +0.2 | +2.9 | 33 |
| 11 | Derrick White | BOS | +2.7 | +0.3 | +2.3 | 34 |
| 12 | Franz Wagner | ORL | +2.7 | +1.4 | +1.3 | 30 |
| 13 | Bam Adebayo | MIA | +2.6 | +2.0 | +0.7 | 31 |
| 14 | Ausar Thompson | DET | +2.4 | +0.4 | +2.0 | 31 |
| 15 | Fred VanVleet | HOU | +2.4 | +2.2 | +0.2 | 30 |
| 16 | Pascal Siakam | IND | +2.3 | +1.8 | +0.6 | 29 |
| 17 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 18 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 19 | Paul George | BOS | +2.2 | +0.7 | +1.5 | 34 |
| 20 | Neemias Queta | BOS | +2.1 | +0.1 | +2.0 | 23 |
| 21 | Herbert Jones | NOP | +2.1 | -1.2 | +3.3 | 25 |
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
