# NBA score predictions

Updated Thu Dec 31, 2026 02:39 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Thursday, December 31

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1:00 PM | SAS @ CHA | SAS 107, CHA 99 | SAS 73% | SAS -275 / CHA +275<br>posted SAS -359 / CHA +287 | SAS -8.1 / SAS -8.5 (fav covers 48%) | 205.7 / 205.5 (over 50%) | 93–120 / 85–113 | 5% | SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.7)<br>CHA: Coby White (out); Kon Knueppel (out) (-0.4) | no edge | no edge | no edge |
| 3:00 PM | MIL @ ATL | MIL 110, ATL 120 | ATL 77% | MIL +340 / ATL -340<br>posted MIL +331 / ATL -423 | ATL -10.3 / ATL -10.5 (fav covers 48%) | 229.3 / 229.5 (over 49%) | 95–124 / 106–134 | 4% | MIL: Ryan Rollins (out); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-1.5)<br>ATL: Jalen Johnson (out); Aaron Wiggins (out) (+0.7) | no edge | no edge | no edge |
| 3:00 PM | LAC @ CLE | LAC 109, CLE 120 | CLE 80% | LAC +390 / CLE -390<br>posted LAC +407 / CLE -539 | CLE -11.2 / CLE -11.5 (fav covers 47%) | 229.5 / 229.5 (over 50%) | 94–124 / 106–134 | 4% | LAC: Keaton Wagler (day-to-day); Baba Miller (day-to-day); Jordan Miller (out); Darius Garland (out); Bradley Beal (out) (+0.4) | no edge | no edge | no edge |
| 3:00 PM | ORL @ IND | ORL 108, IND 110 | IND 58% | ORL +135 / IND -135<br>posted ORL +119 / IND -142 | IND -2.5 / IND -2.5 (fav covers 51%) | 217.8 / 217.5 (over 50%) | 93–122 / 96–125 | 6% | ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-1.0)<br>IND: Tyrese Haliburton (out); Ben Sheppard (out); Quenton Jackson (out) (+0.1) | no edge | no edge | no edge |
| 4:00 PM | DEN @ MIN | DEN 117, MIN 115 | DEN 54% | DEN -120 / MIN +120<br>posted DEN -135 / MIN +114 | DEN -1.5 / DEN -2.5 (fav covers 49%) | 231.7 / 231.5 (over 49%) | 102–131 / 100–130 | 6% | DEN: Rui Hachimura (out); Trevon Brazile (out); Derrick Jones Jr. (out) (+1.0)<br>MIN: Anthony Edwards (out); Jonathan Kuminga (out); Joan Beringer (out); Terrence Shannon Jr. (out); Jaylen Clark (out); Bones Hyland (out) (+0.3) | no edge | no edge | no edge |
| 6:00 PM | BKN @ SAC | BKN 115, SAC 111 | BKN 63% | BKN -170 / SAC +170<br>posted BKN -197 / SAC +164 | BKN -4.4 / BKN -4.5 (fav covers 52%) | 225.5 / 225.5 (over 50%) | 100–129 / 96–125 | 5% | BKN: Nolan Traore (out) (+0.9)<br>SAC: De'Andre Hunter (day-to-day); Keegan Murray (out); Leaky Black (out) (-0.9) | no edge | no edge | no edge |
| 8:00 PM | LAL @ NOP | LAL 119, NOP 107 | LAL 81% | LAL -425 / NOP +425<br>posted LAL -660 / NOP +479 | LAL -12 / LAL -12.5 (fav covers 46%) | 226.2 / 226.5 (over 48%) | 105–133 / 93–122 | 4% | NOP: Michael Porter Jr. (day-to-day); Saddiq Bey (day-to-day) (-0.4) | no edge | no edge | no edge |
| 8:00 PM | MIA @ OKC | MIA 114, OKC 116 | OKC 57% | MIA +130 / OKC -130<br>posted MIA +113 / OKC -134 | OKC -2.3 / OKC -2.5 (fav covers 51%) | 229.6 / 229.5 (over 49%) | 99–128 / 102–130 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Cason Wallace (out) (-0.9) | no edge | no edge | no edge |
| 9:00 PM | NYK @ PHX | NYK 108, PHX 106 | NYK 57% | NYK -130 / PHX +130<br>posted NYK -126 / PHX +106 | NYK -2.5 / NYK -2.5 (fav covers 51%) | 213.7 / 213.5 (over 49%) | 94–122 / 91–120 | 5% | NYK: Miles McBride (out) (+0.2)<br>PHX: Dillon Brooks (out); Mark Williams (out) (+0.2) | no edge | no edge | no edge |

## Friday, January 1

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5:00 PM | SAS @ WAS | SAS 116, WAS 105 | SAS 80% | SAS -405 / WAS +405 | SAS -11 | 220.1 | 102–130 / 90–119 | 3% | SAS: De'Aaron Fox (out); Keldon Johnson (out) (+0.7)<br>WAS: Kyshawn George (out); Jamir Watkins (out); Moses Moody (out); Will Riley (day-to-day); Draymond Green (out); Kristaps Porzingis (out); Justin Champagnie (out); Tristan Vukcevic (out) (-2.2) | no line yet | no line yet | no line yet |
| 7:30 PM | ORL @ DET | ORL 102, DET 110 | DET 72% | ORL +260 / DET -260 | DET -7.6 | 212.5 | 88–116 / 96–124 | 4% | ORL: Paolo Banchero (out); Franz Wagner (out); Goga Bitadze (out) (-1.0)<br>DET: Cade Cunningham (out); John Collins (out) (-0.1) | no line yet | no line yet | no line yet |
| 7:30 PM | LAC @ TOR | LAC 109, TOR 115 | TOR 67% | LAC +205 / TOR -205 | TOR -5.9 | 223.3 | 94–123 / 100–129 | 5% | LAC: Keaton Wagler (day-to-day); Baba Miller (day-to-day); Jordan Miller (out); Darius Garland (out); Bradley Beal (out) (+0.4)<br>TOR: Scottie Barnes (out); Immanuel Quickley (day-to-day); Kawhi Leonard (out) (-4.2) | no line yet | no line yet | no line yet |
| 8:00 PM | PHI @ MIL | PHI 119, MIL 111 | PHI 72% | PHI -255 / MIL +255 | PHI -8.1 | 229.5 | 104–133 / 96–126 | 5% | PHI: VJ Edgecombe (day-to-day); Joel Embiid (day-to-day); LeBron James (day-to-day) (-0.7)<br>MIL: Ryan Rollins (out); Jaime Jaquez Jr. (out); Kyle Kuzma (out); Myles Turner (out) (-1.5) | no line yet | no line yet | no line yet |
| 8:30 PM | DAL @ HOU | DAL 108, HOU 117 | HOU 75% | DAL +295 / HOU -295 | HOU -8.9 | 224.8 | 93–123 / 103–131 | 4% | DAL: Cooper Flagg (day-to-day); P.J. Washington (out); Kyrie Irving (out); Dereck Lively II (out) (-3.2)<br>HOU: Kevin Durant (day-to-day); Fred VanVleet (day-to-day); Tari Eason (day-to-day) (-0.6) | no line yet | no line yet | no line yet |
| 9:30 PM | BOS @ UTA | BOS 119, UTA 109 | BOS 77% | BOS -340 / UTA +340 | BOS -10.1 | 228.5 | 105–134 / 95–124 | 4% | UTA: Darryn Peterson (out); Jaxson Hayes (day-to-day); Jusuf Nurkic (out); Josh Green (out) (-0.4) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 491 | 10.97 | 14.15 | 9.10 | 0.607 | 0.210 | 67.0% | 81.2% |
| Model only (before blending) | 491 | 11.10 | 14.21 | 9.21 | 0.616 | 0.214 | 66.8% | – |
| Elo | 491 | 11.40 | – | – | 0.643 | 0.225 | 63.1% | – |
| Final prediction, games with a line | 491 | 10.97 | 14.15 | 9.10 | 0.607 | 0.210 | 67.0% | 81.2% |
| Model only, games with a line | 491 | 11.10 | 14.21 | 9.21 | 0.616 | 0.214 | 66.8% | – |
| Betting line | 491 | 10.97 | 14.15 | 9.10 | 0.605 | 0.209 | 67.0% | – |

MAE is the average miss in points; team-points MAE is the average miss on each team's score. Log loss and Brier score the win chances (lower is better; a coin flip scores 0.693 and 0.250). The closing line misses margins by about 10 points and totals by about 14.

Overtime: predicted in 4.7% of games, happened in 3.7%.

### Betting edges

| Market | Edges | Record (W-L-P) | Staked | Units won | ROI | Expected ROI |
|---|---|---|---|---|---|---|
| Spread | 2 | 2-0-0 | 2.2 | +1.92 | +87.2% | +3.9% |
| Moneyline | 21 | 5-16-0 | 8.3 | -1.21 | -14.6% | +6.2% |
| Total | 0 | 0-0-0 | 0.0 | +0.00 | – | – |

Spread moved toward the model's first spread edge before tip-off: 5 of 6 games (83%).

Live predictions only, each edge at the stake and price logged with the last prediction before tip-off (edges logged before edges were priced from the final prediction are left out); a push returns the stake. Units are 1% of the bankroll; ROI is units won per unit staked, and expected ROI is what the edges' EVs promised. The line moving toward the model's edge before tip-off is the quickest sign that it knows something the market doesn't yet.

### Results, Tuesday, December 29

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| CHI @ ATL | 114–119 | 111–112 | 65% | ATL -5.2 / ATL -5.5 | yes |
| ORL @ CHA | 102–103 | 79–102 | 54% | CHA -1.2 / CHA -1.5 | no |
| LAC @ IND | 106–115 | 118–120 | 76% | IND -9.1 / IND -9.5 | yes |
| MIA @ DAL | 116–114 | 99–115 | 43% | MIA -2.2 / MIA -2.5 | no |
| SAS @ MEM | 111–108 | 123–104 | 61% | SAS -3.5 / SAS -3.5 | yes |
| MIL @ OKC | 107–119 | 104–116 | 82% | OKC -12.2 / OKC -12.5 | yes |
| BKN @ POR | 107–116 | 118–132 | 76% | POR -9.1 / POR -9.5 | no |
| PHI @ SAC | 118–110 | 128–85 | 72% | PHI -8 / PHI -8.5 | no |
| HOU @ LAL | 114–111 | 113–131 | 43% | HOU -2.3 / HOU -2.5 | no |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +9.2 | +9.2 | +3.1 | +6.1 | 99.9 | +0.1 | 1710 |
| 2 | SAS | +6.5 | +6.4 | +1.4 | +5.1 | 98.0 | +0.7 | 1733 |
| 3 | HOU | +5.9 | +5.9 | +4.0 | +2.0 | 100.2 | -0.6 | 1623 |
| 4 | LAL | +3.8 | +3.8 | +3.1 | +0.7 | 99.7 | +0.1 | 1606 |
| 5 | NYK | +3.5 | +3.3 | +0.5 | +2.9 | 96.3 | +0.2 | 1573 |
| 6 | DET | +3.4 | +3.3 | +1.8 | +1.6 | 96.6 | -0.1 | 1596 |
| 7 | MIN | +2.7 | +2.8 | +0.3 | +2.4 | 103.4 | +0.3 | 1599 |
| 8 | OKC | +2.4 | +2.3 | +0.4 | +2.0 | 96.4 | -0.8 | 1613 |
| 9 | CLE | +2.1 | +2.1 | +3.1 | -1.0 | 100.8 | +0.2 | 1512 |
| 10 | DAL | +1.5 | +1.4 | +1.5 | +0.0 | 97.1 | -3.2 | 1545 |
| 11 | POR | +1.5 | +1.5 | -0.1 | +1.6 | 103.7 | +0.5 | 1514 |
| 12 | GSW | +1.3 | +1.3 | +1.7 | -0.4 | 100.7 | -3.0 | 1457 |
| 13 | MIA | +1.2 | +1.2 | +1.7 | -0.5 | 103.2 | +0.0 | 1507 |
| 14 | DEN | +1.1 | +1.1 | +1.1 | +0.0 | 103.3 | +1.0 | 1576 |
| 15 | PHI | +0.5 | +0.5 | +0.4 | +0.2 | 99.4 | -0.7 | 1543 |
| 16 | TOR | +0.4 | +0.4 | +0.1 | +0.3 | 99.2 | -4.2 | 1469 |
| 17 | ORL | +0.3 | +0.3 | -1.7 | +1.9 | 96.3 | -1.0 | 1518 |
| 18 | MEM | +0.3 | +0.2 | +0.4 | -0.2 | 98.2 | -0.3 | 1525 |
| 19 | IND | +0.3 | +0.3 | +1.0 | -0.8 | 100.2 | +0.1 | 1498 |
| 20 | PHX | -0.7 | -0.6 | +0.5 | -1.1 | 96.7 | +0.2 | 1501 |
| 21 | CHA | -1.4 | -1.2 | -0.9 | -0.5 | 91.1 | -0.4 | 1528 |
| 22 | ATL | -2.0 | -2.1 | -1.9 | -0.2 | 102.8 | +0.7 | 1565 |
| 23 | UTA | -2.5 | -2.6 | -0.8 | -1.7 | 103.3 | -0.4 | 1378 |
| 24 | CHI | -2.7 | -2.8 | -1.4 | -1.3 | 104.9 | -1.1 | 1466 |
| 25 | BKN | -5.1 | -5.0 | -2.1 | -3.0 | 97.2 | +0.9 | 1388 |
| 26 | NOP | -5.2 | -5.3 | -2.3 | -2.9 | 101.7 | -0.4 | 1323 |
| 27 | WAS | -5.6 | -5.8 | -3.7 | -2.0 | 102.0 | -2.3 | 1350 |
| 28 | LAC | -6.3 | -6.4 | -3.5 | -2.8 | 101.7 | +0.4 | 1361 |
| 29 | MIL | -6.9 | -7.0 | -2.9 | -4.0 | 101.1 | -1.5 | 1303 |
| 30 | SAC | -9.2 | -9.5 | -4.9 | -4.3 | 103.2 | -0.9 | 1270 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.0 | +1.9 | +6.1 | 32 |
| 2 | Alex Caruso | OKC | +4.9 | +0.3 | +4.6 | 26 |
| 3 | Shai Gilgeous-Alexander | OKC | +4.9 | +5.4 | -0.5 | 36 |
| 4 | Nikola Jokic | DEN | +4.8 | +4.1 | +0.7 | 34 |
| 5 | Luka Doncic | LAL | +4.8 | +5.5 | -0.7 | 33 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.7 | +0.9 | 30 |
| 7 | Dyson Daniels | ATL | +3.8 | +0.4 | +3.4 | 33 |
| 8 | Derrick White | BOS | +3.8 | +1.0 | +2.8 | 31 |
| 9 | Giannis Antetokounmpo | MIA | +3.7 | +3.6 | +0.1 | 32 |
| 10 | Stephen Curry | GSW | +3.5 | +5.0 | -1.5 | 31 |
| 11 | Kyrie Irving | DAL | +3.1 | +3.1 | +0.0 | 28 |
| 12 | Paul George | BOS | +2.9 | +1.2 | +1.7 | 32 |
| 13 | Pascal Siakam | IND | +2.8 | +2.2 | +0.5 | 32 |
| 14 | Damian Lillard | POR | +2.6 | +2.6 | +0.0 | 22 |
| 15 | Franz Wagner | ORL | +2.6 | +1.4 | +1.2 | 30 |
| 16 | Neemias Queta | BOS | +2.5 | +0.8 | +1.7 | 24 |
| 17 | LaMelo Ball | MIN | +2.4 | +3.6 | -1.2 | 30 |
| 18 | Bam Adebayo | MIA | +2.4 | +1.6 | +0.8 | 33 |
| 19 | Joel Embiid | PHI | +2.3 | +1.7 | +0.6 | 30 |
| 20 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 21 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 22 | Fred VanVleet | HOU | +2.1 | +1.9 | +0.2 | 29 |
| 23 | Ausar Thompson | DET | +2.1 | +0.8 | +1.3 | 30 |
| 24 | Day'Ron Sharpe | BKN | +2.0 | +1.0 | +1.0 | 28 |
| 25 | Devin Vassell | SAS | +1.8 | +0.9 | +1.0 | 31 |
| 26 | Karl-Anthony Towns | NYK | +1.8 | +2.8 | -1.0 | 35 |
| 27 | Zach Edey | MEM | +1.8 | +0.3 | +1.4 | 21 |
| 28 | De'Aaron Fox | SAS | +1.7 | +1.7 | -0.1 | 28 |
| 29 | Paul Reed | DET | +1.6 | +0.0 | +1.5 | 22 |
| 30 | Jaden McDaniels | MIN | +1.5 | +0.4 | +1.1 | 34 |

## Current model fit

- Fitted on 5773 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.8 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.14 (offense) and 0.13 (defense); player lineup ratings 0.76 and 0.76.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 11.0 with correlation 0.23; 5.0% of recent games went to overtime.
