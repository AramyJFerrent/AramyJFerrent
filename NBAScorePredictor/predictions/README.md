# NBA score predictions

Updated Tue Dec 22, 2026 08:37 PM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 22

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10:30 PM | DAL @ GSW | DAL 112, GSW 109 | DAL 58% | DAL -140 / GSW +140<br>posted DAL -153 / GSW +129 | DAL -2.7 / DAL -3.5 (fav covers 49%) | 221.6 / 221.5 (over 49%) | 98–126 / 95–124 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.2)<br>GSW: Stephen Curry (out); Moses Moody (out); Draymond Green (out); Jimmy Butler III (out); De'Anthony Melton (out); Charles Bassey (day-to-day); Kristaps Porzingis (out); Gary Payton II (day-to-day); Al Horford (out) (-5.1) | no edge | no edge | no edge |

## Wednesday, December 23

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | DET @ ATL | DET 110, ATL 111 | ATL 52% | DET +105 / ATL -105 | ATL -0.5 | 221.3 | 96–125 / 97–125 | 5% | DET: Cade Cunningham (out); Jalen Duren (out) (-1.4)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+0.5) | no line yet | no line yet | no line yet |
| 7:00 PM | CHA @ ORL | CHA 102, ORL 106 | ORL 61% | CHA +160 / ORL -160<br>posted CHA +125 / ORL -148 | ORL -3.6 / ORL -3.5 (fav covers 52%) | 207.7 / 207.5 (over 49%) | 88–116 / 92–119 | 5% | CHA: Moussa Diabate (out); Kon Knueppel (out) (-0.2)<br>ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-1.0) | no edge | no edge | no edge |
| 7:00 PM | CLE @ WAS | CLE 118, WAS 112 | CLE 67% | CLE -210 / WAS +210 | CLE -6.3 | 230.2 | 104–133 / 97–127 | 5% | CLE: Peyton Watson (day-to-day) (+0.1)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.0) | no line yet | no line yet | no line yet |
| 7:30 PM | POR @ BOS | POR 104, BOS 113 | BOS 77% | POR +325 / BOS -325<br>posted POR +324 / BOS -413 | BOS -9.3 / BOS -9.5 (fav covers 48%) | 217.4 / 217.5 (over 49%) | 90–118 / 99–127 | 4% | POR: Ja Morant (day-to-day); Damian Lillard (out); Robert Williams III (day-to-day) (-1.0)<br>BOS: Neemias Queta (day-to-day) (-0.2) | no edge | no edge | no edge |
| 7:30 PM | SAS @ BKN | SAS 114, BKN 102 | SAS 81% | SAS -415 / BKN +415<br>posted SAS -524 / BKN +398 | SAS -11.2 / SAS -11.5 (fav covers 48%) | 216.2 / 216.5 (over 49%) | 100–128 / 88–117 | 3% | SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.5)<br>BKN: Day'Ron Sharpe (day-to-day); Nolan Traore (out) (+0.2) | no edge | no edge | no edge |
| 7:30 PM | CHI @ MIA | CHI 114, MIA 122 | MIA 72% | CHI +260 / MIA -260<br>posted CHI +268 / MIA -333 | MIA -8.3 / MIA -8.5 (fav covers 49%) | 236.4 / 236.5 (over 49%) | 99–129 / 108–137 | 4% | CHI: Jalen Smith (out); Caleb Wilson (out); Noa Essengue (day-to-day) (+0.3) | no edge | no edge | no edge |
| 7:30 PM | UTA @ NYK | UTA 107, NYK 115 | NYK 73% | UTA +270 / NYK -270<br>posted UTA +235 / NYK -289 | NYK -7.9 / NYK -8.5 (fav covers 48%) | 221.5 / 221.5 (over 49%) | 93–122 / 101–129 | 5% | UTA: Darryn Peterson (out); Josh Green (out) (+0.0)<br>NYK: Jalen Brunson (day-to-day); Landry Shamet (out); Miles McBride (out) (-0.8) | no edge | no edge | no edge |
| 7:30 PM | HOU @ PHI | HOU 115, PHI 110 | HOU 66% | HOU -190 / PHI +190<br>posted HOU -202 / PHI +169 | HOU -5.4 / HOU -5.5 (fav covers 51%) | 224.5 / 224.5 (over 49%) | 101–129 / 95–124 | 6% | HOU: Tari Eason (day-to-day); Jabari Smith Jr. (out); Marcus Smart (day-to-day) (-0.1)<br>PHI: LeBron James (out); Joel Embiid (out) (-2.2) | no edge | no edge | no edge |
| 8:00 PM | TOR @ MEM | TOR 108, MEM 115 | MEM 69% | TOR +230 / MEM -230 | MEM -6.9 | 222.6 | 93–123 / 101–129 | 5% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jakob Poeltl (out) (-4.5)<br>MEM: Cedric Coward (day-to-day); Ty Jerome (out); Jaylen Wells (day-to-day) (-0.5) | no line yet | no line yet | no line yet |
| 8:00 PM | MIN @ MIL | MIN 121, MIL 110 | MIN 79% | MIN -380 / MIL +380<br>posted MIN -503 / MIL +384 | MIN -10.9 / MIN -10.5 (fav covers 51%) | 230.4 / 230.5 (over 49%) | 106–135 / 95–125 | 4% | MIN: Anthony Edwards (out); Terrence Shannon Jr. (day-to-day); Bones Hyland (day-to-day); Donte DiVincenzo (out); Joan Beringer (out) (+0.0)<br>MIL: Tyler Herro (out); Jaime Jaquez Jr. (out); Myles Turner (out); Nate Ament (day-to-day); Caris LeVert (out) (-2.2) | no edge | no edge | no edge |
| 8:00 PM | OKC @ NOP | OKC 116, NOP 117 | NOP 52% | OKC +105 / NOP -105 | pick'em | 231.6 | 101–130 / 101–131 | 6% | OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (out) (-3.2) | no line yet | no line yet | no line yet |
| 9:00 PM | IND @ PHX | IND 112, PHX 114 | PHX 57% | IND +130 / PHX -130<br>posted IND +118 / PHX -140 | PHX -2.3 / PHX -2.5 (fav covers 51%) | 225.8 / 225.5 (over 50%) | 97–127 / 99–129 | 5% | IND: Ivica Zubac (day-to-day); Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out); Johnny Furphy (day-to-day) (+0.5)<br>PHX: Collin Gillespie (out); Dillon Brooks (out); Mark Williams (out) (+0.2) | no edge | no edge | no edge |
| 10:00 PM | DEN @ LAL | DEN 115, LAL 120 | LAL 63% | DEN +170 / LAL -170<br>posted DEN +142 / LAL -169 | LAL -4.6 / LAL -4.5 (fav covers 51%) | 235.4 / 235.5 (over 48%) | 101–130 / 105–135 | 5% | DEN: Trevon Brazile (out) (+1.5) | no edge | no edge | no edge |
| 10:00 PM | DAL @ SAC | DAL 116, SAC 113 | DAL 58% | DAL -140 / SAC +140 | DAL -2.8 | 228.6 | 101–130 / 98–128 | 5% | DAL: P.J. Washington (out); Kyrie Irving (out); Naji Marshall (day-to-day); Dereck Lively II (out); Sergio de Larrea (out) (-2.2)<br>SAC: Domantas Sabonis (day-to-day); Keegan Murray (out); Leaky Black (day-to-day) (-0.9) | no line yet | no line yet | no line yet |
| 10:30 PM | GSW @ LAC | GSW 112, LAC 115 | LAC 58% | GSW +135 / LAC -135 | LAC -2.4 | 226.8 | 97–127 / 100–129 | 5% | GSW: Stephen Curry (out); Moses Moody (out); Draymond Green (out); Jimmy Butler III (out); De'Anthony Melton (out); Charles Bassey (day-to-day); Kristaps Porzingis (out); Gary Payton II (day-to-day); Al Horford (out) (-5.2)<br>LAC: Keaton Wagler (out); Jordan Miller (out); Bradley Beal (out) (+0.9) | no line yet | no line yet | no line yet |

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
| 5 | MIN | +4.1 | +4.2 | +2.0 | +2.1 | 102.2 | +0.0 | 1597 |
| 6 | DET | +3.4 | +3.3 | +1.4 | +2.0 | 97.0 | -1.4 | 1588 |
| 7 | NYK | +2.7 | +2.6 | +0.0 | +2.7 | 95.9 | -0.7 | 1602 |
| 8 | MIA | +2.7 | +2.8 | +2.1 | +0.5 | 105.1 | +0.0 | 1583 |
| 9 | OKC | +2.0 | +2.0 | +0.0 | +2.0 | 98.4 | -3.1 | 1585 |
| 10 | CLE | +1.4 | +1.4 | +2.5 | -1.1 | 99.8 | +0.1 | 1501 |
| 11 | GSW | +1.3 | +1.3 | +0.7 | +0.6 | 100.4 | -5.1 | 1483 |
| 12 | POR | +1.3 | +1.3 | -0.3 | +1.6 | 102.2 | -1.0 | 1530 |
| 13 | ORL | +0.9 | +0.9 | -0.9 | +1.8 | 97.0 | -1.0 | 1543 |
| 14 | IND | +0.9 | +0.9 | +1.5 | -0.6 | 101.2 | +0.5 | 1468 |
| 15 | TOR | +0.8 | +0.8 | +0.8 | +0.0 | 99.0 | -4.5 | 1499 |
| 16 | DEN | +0.7 | +0.8 | +1.3 | -0.6 | 103.6 | +1.5 | 1544 |
| 17 | PHI | +0.6 | +0.6 | +0.6 | +0.0 | 97.0 | -2.2 | 1512 |
| 18 | PHX | +0.1 | +0.1 | +1.1 | -1.0 | 97.7 | +0.2 | 1537 |
| 19 | MEM | -0.1 | -0.1 | -0.1 | +0.1 | 98.8 | -0.5 | 1511 |
| 20 | DAL | -0.1 | -0.1 | +0.1 | -0.2 | 99.4 | -2.2 | 1513 |
| 21 | ATL | -1.8 | -1.8 | -1.9 | +0.1 | 102.2 | +0.5 | 1565 |
| 22 | CHA | -2.5 | -2.3 | -1.7 | -0.7 | 91.8 | -0.2 | 1471 |
| 23 | UTA | -2.8 | -2.9 | -1.7 | -1.1 | 104.6 | +0.0 | 1348 |
| 24 | CHI | -3.6 | -3.7 | -1.9 | -1.7 | 103.8 | +0.3 | 1432 |
| 25 | WAS | -4.9 | -4.9 | -2.2 | -2.7 | 100.4 | +0.0 | 1338 |
| 26 | NOP | -5.3 | -5.5 | -2.1 | -3.2 | 103.5 | +0.4 | 1336 |
| 27 | BKN | -5.9 | -5.8 | -2.9 | -3.0 | 98.4 | +0.2 | 1396 |
| 28 | LAC | -6.2 | -6.2 | -3.2 | -3.0 | 100.4 | +0.9 | 1372 |
| 29 | MIL | -7.1 | -7.3 | -2.7 | -4.3 | 103.0 | -2.2 | 1313 |
| 30 | SAC | -8.0 | -8.2 | -4.3 | -3.7 | 102.4 | -0.9 | 1294 |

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
