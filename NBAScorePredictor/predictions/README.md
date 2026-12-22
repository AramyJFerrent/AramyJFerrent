# NBA score predictions

Updated Tue Dec 22, 2026 05:28 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | TOR @ WAS | TOR 110, WAS 112 | WAS 54% | TOR +115 / WAS -115<br>posted TOR -101 / WAS -117 | WAS -1.3 / WAS -1.5 (fav covers 51%) | 221.7 / 221.5 (over 50%) | 96–124 / 97–126 | 5% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-3.8)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tre Johnson (day-to-day); Tristan Vukcevic (out) (+0.1) | no edge | no edge | no edge |
| 8:00 PM | DET @ OKC | DET 109, OKC 110 | OKC 53% | DET +115 / OKC -115<br>posted DET +100 / OKC -118 | OKC -0.9 / OKC -1.5 (fav covers 50%) | 218.8 / 218.5 (over 50%) | 95–123 / 96–124 | 6% | DET: Cade Cunningham (out); John Collins (day-to-day); Jalen Duren (out) (-1.1)<br>OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (day-to-day) (-3.1) | no edge | no edge | no edge |
| 10:30 PM | DAL @ GSW | DAL 112, GSW 110 | DAL 56% | DAL -130 / GSW +130<br>posted DAL -145 / GSW +123 | DAL -2 / DAL -2.5 (fav covers 50%) | 221.8 / 221.5 (over 50%) | 98–126 / 96–124 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.2)<br>GSW: Stephen Curry (out); Moses Moody (out); Draymond Green (out); Jimmy Butler III (out); De'Anthony Melton (out); Charles Bassey (day-to-day); Kristaps Porzingis (out); Gary Payton II (day-to-day); Al Horford (out) (-5.1) | no edge | no edge | no edge |

## Wednesday, December 23

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | DET @ ATL | DET 111, ATL 112 | ATL 51% | DET +105 / ATL -105 | ATL -0.3 | 221.4 | 96–125 / 96–126 | 6% | DET: Cade Cunningham (out); John Collins (day-to-day); Jalen Duren (out) (-1.2)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+0.5) | no line yet | no line yet | no line yet |
| 7:00 PM | CHA @ ORL | CHA 102, ORL 105 | ORL 59% | CHA +140 / ORL -140<br>posted CHA +115 / ORL -136 | ORL -2.7 / ORL -2.5 (fav covers 52%) | 206.7 / 206.5 (over 50%) | 88–116 / 91–118 | 6% | CHA: Moussa Diabate (out); Kon Knueppel (out) (-0.2)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-1.0) | no edge | no edge | no edge |
| 7:00 PM | CLE @ WAS | CLE 118, WAS 112 | CLE 68% | CLE -210 / WAS +210 | CLE -6.3 | 230.2 | 104–133 / 97–127 | 4% | CLE: Peyton Watson (day-to-day) (+0.1)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tre Johnson (day-to-day); Tristan Vukcevic (out) (+0.1) | no line yet | no line yet | no line yet |
| 7:30 PM | POR @ BOS | POR 106, BOS 115 | BOS 76% | POR +320 / BOS -320 | BOS -9.3 | 221.5 | 92–121 / 101–129 | 4% | POR: Ja Morant (day-to-day); Damian Lillard (out); Robert Williams III (day-to-day) (-1.0)<br>BOS: Neemias Queta (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 7:30 PM | SAS @ BKN | SAS 114, BKN 104 | SAS 78% | SAS -350 / BKN +350 | SAS -10 | 217.9 | 100–128 / 90–118 | 4% | SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.5)<br>BKN: Day'Ron Sharpe (day-to-day); Nolan Traore (out) (+0.2) | no line yet | no line yet | no line yet |
| 7:30 PM | CHI @ MIA | CHI 114, MIA 122 | MIA 72% | CHI +260 / MIA -260 | MIA -8.1 | 235.7 | 99–129 / 107–136 | 4% | CHI: Jalen Smith (out); Caleb Wilson (out); Noa Essengue (day-to-day) (+0.3) | no line yet | no line yet | no line yet |
| 7:30 PM | UTA @ NYK | UTA 108, NYK 115 | NYK 68% | UTA +215 / NYK -215 | NYK -6.5 | 223.1 | 94–123 / 101–129 | 5% | UTA: Darryn Peterson (out); Josh Green (out) (+0.0)<br>NYK: Jalen Brunson (day-to-day); Landry Shamet (out); Miles McBride (out) (-0.8) | no line yet | no line yet | no line yet |
| 7:30 PM | HOU @ PHI | HOU 115, PHI 109 | HOU 67% | HOU -200 / PHI +200<br>posted HOU -203 / PHI +169 | HOU -5.6 / HOU -5.5 (fav covers 52%) | 224.4 / 224.5 (over 49%) | 101–129 / 95–124 | 5% | HOU: Tari Eason (day-to-day); Jabari Smith Jr. (out); Marcus Smart (day-to-day) (-0.1)<br>PHI: LeBron James (out); Joel Embiid (out) (-2.2) | no edge | no edge | no edge |
| 8:00 PM | TOR @ MEM | TOR 108, MEM 115 | MEM 69% | TOR +225 / MEM -225 | MEM -6.6 | 222.9 | 94–123 / 100–129 | 5% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (day-to-day) (-3.8)<br>MEM: Ty Jerome (out); Jaylen Wells (day-to-day) (-0.2) | no line yet | no line yet | no line yet |
| 8:00 PM | MIN @ MIL | MIN 121, MIL 110 | MIN 80% | MIN -395 / MIL +395 | MIN -11.3 | 230.3 | 106–135 / 95–124 | 4% | MIN: Anthony Edwards (out); Bones Hyland (day-to-day); Donte DiVincenzo (out); Joan Beringer (out) (-0.4)<br>MIL: Tyler Herro (out); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out); Caris LeVert (out) (-2.2) | no line yet | no line yet | no line yet |
| 8:00 PM | OKC @ NOP | OKC 116, NOP 117 | OKC 50% | OKC -100 / NOP +100 | pick'em | 231.3 | 101–131 / 101–130 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (day-to-day) (-3.2) | no line yet | no line yet | no line yet |
| 9:00 PM | IND @ PHX | IND 114, PHX 115 | PHX 54% | IND +115 / PHX -115 | PHX -1.2 | 228.4 | 99–128 / 100–129 | 5% | IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (+0.4)<br>PHX: Collin Gillespie (out); Dillon Brooks (day-to-day); Mark Williams (out) (+0.4) | no line yet | no line yet | no line yet |
| 10:00 PM | DEN @ LAL | DEN 114, LAL 120 | LAL 67% | DEN +205 / LAL -205 | LAL -6 | 233.5 | 99–129 / 105–135 | 5% | DEN: Trevon Brazile (day-to-day) (+0.4) | no line yet | no line yet | no line yet |
| 10:00 PM | DAL @ SAC | DAL 115, SAC 113 | DAL 57% | DAL -130 / SAC +130 | DAL -2.4 | 228.5 | 101–130 / 98–128 | 6% | DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.2)<br>SAC: Keegan Murray (out) (-0.6) | no line yet | no line yet | no line yet |
| 10:30 PM | GSW @ LAC | GSW 112, LAC 113 | LAC 54% | GSW +115 / LAC -115 | LAC -1.3 | 225.3 | 98–126 / 99–127 | 5% | GSW: Stephen Curry (out); Moses Moody (out); Draymond Green (out); Jimmy Butler III (out); De'Anthony Melton (out); Charles Bassey (day-to-day); Kristaps Porzingis (out); Gary Payton II (day-to-day); Al Horford (out) (-5.2)<br>LAC: Darius Garland (day-to-day); Jordan Miller (out); Bradley Beal (out) (-0.2) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 435 | 10.72 | 14.10 | 9.04 | 0.607 | 0.210 | 66.7% | 81.8% |
| Model only (before blending) | 435 | 10.88 | 14.17 | 9.15 | 0.616 | 0.214 | 66.9% | – |
| Elo | 435 | 11.23 | – | – | 0.647 | 0.227 | 62.3% | – |
| Final prediction, games with a line | 435 | 10.72 | 14.10 | 9.04 | 0.607 | 0.210 | 66.7% | 81.8% |
| Model only, games with a line | 435 | 10.88 | 14.17 | 9.15 | 0.616 | 0.214 | 66.9% | – |
| Betting line | 435 | 10.71 | 14.10 | 9.04 | 0.605 | 0.209 | 66.7% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 3.9%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 1 | 1-0-0 | 1.0 | +0.90 | +89.3% | +3.6% |
| Moneyline | 18 | 4-14-0 | 6.7 | -0.94 | -14.1% | +6.1% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Monday, December 21

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| PHI @ CHA | 107–106 | 96–107 | 47% | PHI -1 / PHI -1.5 | yes |
| NYK @ CLE | 109–111 | 100–107 | 55% | CLE -1.9 / CLE -2.5 | yes |
| SAC @ ORL | 104–115 | 103–136 | 80% | ORL -11.2 / ORL -11.5 | no |
| POR @ BKN | 115–106 | 95–112 | 24% | POR -9.4 / POR -9.5 | no |
| CHI @ MIA | 114–121 | 122–128 | 70% | MIA -7.1 / MIA -7.5 | yes |
| PHX @ MIN | 106–114 | 119–113 | 26% | MIN -8.4 / MIN -8.5 | yes |
| MEM @ NOP | 116–112 | 102–90 | 62% | MEM -4.2 / MEM -4.5 | no |
| MIL @ SAS | 106–117 | 103–118 | 81% | SAS -11.6 / SAS -11.5 | yes |
| IND @ LAL | 111–121 | 108–109 | 77% | LAL -10.2 / LAL -10.5 | yes |
| DEN @ LAC | 119–109 | 126–88 | 77% | DEN -9.8 / DEN -10.5 | no |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +7.8 | +7.7 | +2.7 | +5.0 | 99.5 | -0.2 | 1693 |
| 2 | HOU | +6.6 | +6.6 | +4.2 | +2.4 | 100.4 | -0.1 | 1644 |
| 3 | SAS | +6.0 | +5.9 | +1.4 | +4.5 | 99.5 | +0.5 | 1708 |
| 4 | LAL | +4.9 | +4.9 | +3.6 | +1.3 | 99.7 | +0.2 | 1646 |
| 5 | MIN | +4.1 | +4.2 | +2.0 | +2.1 | 102.2 | -0.4 | 1597 |
| 6 | DET | +3.4 | +3.3 | +1.4 | +2.0 | 97.0 | -1.1 | 1588 |
| 7 | NYK | +2.7 | +2.6 | +0.0 | +2.7 | 95.9 | -0.7 | 1602 |
| 8 | MIA | +2.7 | +2.8 | +2.1 | +0.5 | 105.1 | +0.0 | 1583 |
| 9 | OKC | +2.0 | +2.0 | +0.0 | +2.0 | 98.4 | -3.1 | 1585 |
| 10 | CLE | +1.4 | +1.4 | +2.5 | -1.1 | 99.8 | +0.1 | 1501 |
| 11 | GSW | +1.3 | +1.3 | +0.7 | +0.6 | 100.4 | -5.1 | 1483 |
| 12 | POR | +1.3 | +1.3 | -0.3 | +1.6 | 102.2 | -1.0 | 1530 |
| 13 | ORL | +0.9 | +0.9 | -0.9 | +1.8 | 97.0 | -1.0 | 1543 |
| 14 | IND | +0.9 | +0.9 | +1.5 | -0.6 | 101.2 | +0.4 | 1468 |
| 15 | TOR | +0.8 | +0.8 | +0.8 | +0.0 | 99.0 | -3.8 | 1499 |
| 16 | DEN | +0.7 | +0.8 | +1.3 | -0.6 | 103.6 | +0.4 | 1544 |
| 17 | PHI | +0.6 | +0.6 | +0.6 | +0.0 | 97.0 | -2.2 | 1512 |
| 18 | PHX | +0.1 | +0.1 | +1.1 | -1.0 | 97.7 | +0.4 | 1537 |
| 19 | MEM | -0.1 | -0.1 | -0.1 | +0.1 | 98.8 | -0.2 | 1511 |
| 20 | DAL | -0.1 | -0.1 | +0.1 | -0.2 | 99.4 | -2.2 | 1513 |
| 21 | ATL | -1.8 | -1.8 | -1.9 | +0.1 | 102.2 | +0.5 | 1565 |
| 22 | CHA | -2.5 | -2.3 | -1.7 | -0.7 | 91.8 | -0.2 | 1471 |
| 23 | UTA | -2.8 | -2.9 | -1.7 | -1.1 | 104.6 | +0.0 | 1348 |
| 24 | CHI | -3.6 | -3.7 | -1.9 | -1.7 | 103.8 | +0.3 | 1432 |
| 25 | WAS | -4.9 | -4.9 | -2.2 | -2.7 | 100.4 | +0.1 | 1338 |
| 26 | NOP | -5.3 | -5.5 | -2.1 | -3.2 | 103.5 | +0.4 | 1336 |
| 27 | BKN | -5.9 | -5.8 | -2.9 | -3.0 | 98.4 | +0.2 | 1396 |
| 28 | LAC | -6.2 | -6.2 | -3.2 | -3.0 | 100.4 | -0.2 | 1372 |
| 29 | MIL | -7.1 | -7.3 | -2.7 | -4.3 | 103.0 | -2.2 | 1313 |
| 30 | SAC | -8.0 | -8.2 | -4.3 | -3.7 | 102.4 | -0.6 | 1294 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.3 | +2.3 | +6.0 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.0 | +5.2 | -0.2 | 36 |
| 3 | Giannis Antetokounmpo | MIA | +4.8 | +4.1 | +0.7 | 31 |
| 4 | Luka Doncic | LAL | +4.7 | +5.3 | -0.6 | 36 |
| 5 | Alex Caruso | OKC | +4.6 | +0.2 | +4.4 | 21 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.6 | +0.9 | 30 |
| 7 | Nikola Jokic | DEN | +4.5 | +3.9 | +0.6 | 33 |
| 8 | Stephen Curry | GSW | +3.9 | +5.7 | -1.8 | 31 |
| 9 | Kyrie Irving | DAL | +3.3 | +3.4 | -0.1 | 28 |
| 10 | Derrick White | BOS | +3.2 | +1.0 | +2.2 | 33 |
| 11 | Dyson Daniels | ATL | +3.2 | +0.1 | +3.1 | 33 |
| 12 | Paul George | BOS | +2.7 | +1.5 | +1.2 | 29 |
| 13 | Bam Adebayo | MIA | +2.5 | +1.6 | +0.9 | 35 |
| 14 | Franz Wagner | ORL | +2.5 | +1.2 | +1.3 | 30 |
| 15 | Neemias Queta | BOS | +2.4 | +0.6 | +1.8 | 21 |
| 16 | Pascal Siakam | IND | +2.3 | +1.8 | +0.5 | 34 |
| 17 | LaMelo Ball | MIN | +2.3 | +3.9 | -1.6 | 34 |
| 18 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 19 | Ausar Thompson | DET | +2.2 | +0.6 | +1.6 | 30 |
| 20 | Fred VanVleet | HOU | +2.2 | +2.2 | +0.0 | 27 |
| 21 | Joel Embiid | PHI | +2.2 | +1.6 | +0.6 | 31 |
| 22 | Damian Lillard | POR | +2.2 | +2.3 | -0.1 | 20 |
| 23 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.1 | 30 |
| 24 | Day'Ron Sharpe | BKN | +1.9 | +0.7 | +1.2 | 28 |
| 25 | Zach Edey | MEM | +1.8 | +0.2 | +1.6 | 20 |
| 26 | Karl-Anthony Towns | NYK | +1.8 | +2.8 | -1.0 | 34 |
| 27 | De'Aaron Fox | SAS | +1.8 | +1.8 | +0.0 | 28 |
| 28 | Dean Wade | PHI | +1.7 | +0.6 | +1.1 | 24 |
| 29 | Kevin Durant | HOU | +1.6 | +3.3 | -1.7 | 33 |
| 30 | Jrue Holiday | POR | +1.6 | +0.7 | +0.9 | 30 |

## Current model fit

- Fitted on 5717 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 10.9 with correlation 0.23; 5.1% of recent games went to overtime.
