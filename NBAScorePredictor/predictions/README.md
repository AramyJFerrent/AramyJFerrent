# NBA score predictions

Updated Sun Dec 20, 2026 12:52 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Sunday, December 20

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3:00 PM | WAS @ BKN | WAS 111, BKN 114 | BKN 59% | WAS +145 / BKN -145<br>posted WAS +129 / BKN -154 | BKN -3.3 / BKN -3.5 (fav covers 51%) | 224.8 / 224.5 (over 50%) | 96–125 / 100–128 | 5% | WAS: Anthony Davis (day-to-day); Jamir Watkins (out); Justin Champagnie (out); Tre Johnson (day-to-day); Tristan Vukcevic (out) (-0.6)<br>BKN: Nolan Traore (out) (+0.8) | no edge | no edge | no edge |
| 3:30 PM | HOU @ TOR | HOU 115, TOR 108 | HOU 72% | HOU -255 / TOR +255<br>posted HOU -268 / TOR +219 | HOU -7.4 / HOU -7.5 (fav covers 50%) | 223.4 / 223.5 (over 49%) | 101–130 / 94–122 | 4% | TOR: Scottie Barnes (out); Kawhi Leonard (out); Jamison Battle (day-to-day); Jamal Shead (day-to-day); Jakob Poeltl (day-to-day) (-4.1) | no edge | no edge | no edge |
| 4:00 PM | PHX @ MEM | PHX 109, MEM 113 | MEM 63% | PHX +170 / MEM -170<br>posted PHX +160 / MEM -191 | MEM -4.2 / MEM -4.5 (fav covers 51%) | 222.1 / 221.5 (over 50%) | 95–124 / 99–127 | 6% | PHX: Collin Gillespie (out); Dillon Brooks (day-to-day); Mark Williams (out); Luke Kennard (out) (-0.4)<br>MEM: Cameron Boozer (out); Ty Jerome (out) (+1.0) | no edge | no edge | no edge |
| 6:00 PM | UTA @ CLE | UTA 116, CLE 123 | CLE 70% | UTA +230 / CLE -230<br>posted UTA +231 / CLE -283 | CLE -7.1 / CLE -7.5 (fav covers 49%) | 238.6 / 238.5 (over 49%) | 101–131 / 108–138 | 5% | UTA: Darryn Peterson (out); Josh Green (out) (-0.1) | no edge | no edge | no edge |
| 6:00 PM | SAC @ MIA | SAC 110, MIA 123 | MIA 84% | SAC +535 / MIA -535<br>posted SAC +480 / MIA -660 | MIA -13.6 / MIA -13.5 (fav covers 48%) | 232.9 / 233.5 (over 48%) | 95–125 / 109–138 | 3% | SAC: Keegan Murray (out) (-0.6)<br>MIA: Davion Mitchell (day-to-day); Andrew Wiggins (day-to-day) (+0.1) | no edge | no edge | no edge |
| 7:00 PM | OKC @ ATL | OKC 113, ATL 112 | OKC 54% | OKC -115 / ATL +115<br>posted OKC -125 / ATL +106 | OKC -1.1 / OKC -1.5 (fav covers 51%) | 224.7 / 224.5 (over 49%) | 98–127 / 97–126 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Ajay Mitchell (out); Alex Caruso (out); Cason Wallace (out); Jaylin Williams (day-to-day) (-3.6)<br>ATL: CJ McCollum (out); Jalen Johnson (out); Aaron Wiggins (out) (+0.5) | no edge | no edge | no edge |
| 7:00 PM | SAS @ NOP | SAS 118, NOP 108 | SAS 78% | SAS -355 / NOP +355<br>posted SAS -422 / NOP +330 | SAS -10.3 / SAS -10.5 (fav covers 49%) | 225.5 / 225.5 (over 49%) | 104–132 / 93–122 | 4% | SAS: De'Aaron Fox (out); Tobias Harris (out); Keldon Johnson (out) (+0.5)<br>NOP: Trendon Watford (day-to-day); Bryce McGowens (day-to-day) (+0.5) | no edge | no edge | no edge |
| 8:00 PM | DET @ BOS | DET 103, BOS 110 | BOS 70% | DET +230 / BOS -230<br>posted DET +229 / BOS -280 | BOS -6.7 / BOS -6.5 (fav covers 51%) | 213.5 / 213.5 (over 49%) | 89–118 / 96–124 | 5% | DET: Cade Cunningham (out); Jalen Duren (day-to-day); Paul Reed (out) (-2.4)<br>BOS: Neemias Queta (day-to-day) (-0.2) | no edge | no edge | no edge |
| 8:00 PM | GSW @ MIL | GSW 118, MIL 113 | GSW 65% | GSW -185 / MIL +185<br>posted GSW -215 / MIL +179 | GSW -5.3 / GSW -5.5 (fav covers 50%) | 231.5 / 231.5 (over 49%) | 104–133 / 98–128 | 5% | GSW: Stephen Curry (day-to-day); Moses Moody (out); Draymond Green (day-to-day); Jimmy Butler III (out); Gui Santos (day-to-day); De'Anthony Melton (day-to-day); Kristaps Porzingis (out) (-2.3)<br>MIL: Jaime Jaquez Jr. (out); Nate Ament (day-to-day); Myles Turner (out); Caris LeVert (day-to-day) (-0.8) | no edge | no edge | no edge |
| 10:00 PM | IND @ LAC | IND 114, LAC 109 | IND 63% | IND -175 / LAC +175<br>posted IND -171 / LAC +143 | IND -4.5 / IND -4.5 (fav covers 51%) | 223.5 / 223.5 (over 49%) | 100–128 / 95–124 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+0.9)<br>LAC: Aaron Gordon (out); Brandon Ingram (day-to-day); Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out); Isaiah Jackson (day-to-day) (-1.2) | no edge | no edge | no edge |

## Monday, December 21

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | PHI @ CHA | PHI 107, CHA 106 | PHI 54% | PHI -115 / CHA +115 | PHI -1.1 | 213.2 | 93–121 / 92–120 | 6% | CHA: Kon Knueppel (out) (+0.0) | no line yet | no line yet | no line yet |
| 7:00 PM | NYK @ CLE | NYK 113, CLE 111 | NYK 57% | NYK -130 / CLE +130 | NYK -2.3 | 223.4 | 98–127 / 96–125 | 5% | NYK: Landry Shamet (day-to-day); Miles McBride (out) (+0.0) | no line yet | no line yet | no line yet |
| 7:00 PM | SAC @ ORL | SAC 105, ORL 116 | ORL 81% | SAC +415 / ORL -415 | ORL -11.2 | 221.6 | 91–120 / 102–130 | 4% | SAC: Keegan Murray (out) (-0.6)<br>ORL: Paolo Banchero (out); Goga Bitadze (out); Franz Wagner (out) (-1.5) | no line yet | no line yet | no line yet |
| 7:30 PM | POR @ BKN | POR 114, BKN 109 | POR 67% | POR -200 / BKN +200 | POR -5.7 | 223.1 | 101–129 / 94–123 | 5% | POR: Damian Lillard (out) (-0.6)<br>BKN: Nolan Traore (out) (+0.8) | no line yet | no line yet | no line yet |
| 7:30 PM | CHI @ MIA | CHI 113, MIA 119 | MIA 67% | CHI +205 / MIA -205 | MIA -6.2 | 232.6 | 99–128 / 105–134 | 4% | CHI: Jalen Smith (out); Caleb Wilson (out); Noa Essengue (out) (+0.4)<br>MIA: Davion Mitchell (day-to-day); Andrew Wiggins (day-to-day) (+0.1) | no line yet | no line yet | no line yet |
| 8:00 PM | PHX @ MIN | PHX 107, MIN 117 | MIN 76% | PHX +325 / MIN -325 | MIN -9.8 | 224.0 | 93–122 / 103–131 | 4% | PHX: Collin Gillespie (out); Dillon Brooks (day-to-day); Mark Williams (out); Luke Kennard (out) (-0.4)<br>MIN: Anthony Edwards (out); Terrence Shannon Jr. (out); Donte DiVincenzo (out); Joan Beringer (out) (+1.0) | no line yet | no line yet | no line yet |
| 8:00 PM | MEM @ NOP | MEM 117, NOP 115 | MEM 56% | MEM -130 / NOP +130 | MEM -2.3 | 232.0 | 102–132 / 100–130 | 5% | MEM: Cameron Boozer (out); Ty Jerome (out) (+1.0)<br>NOP: Trendon Watford (day-to-day); Bryce McGowens (day-to-day) (+0.5) | no line yet | no line yet | no line yet |
| 8:00 PM | MIL @ SAS | MIL 105, SAS 123 | SAS 90% | MIL +860 / SAS -860 | SAS -17.4 | 228.3 | 91–120 / 109–137 | 3% | MIL: Jaime Jaquez Jr. (out); Nate Ament (day-to-day); Myles Turner (out); Caris LeVert (day-to-day) (-0.8)<br>SAS: De'Aaron Fox (out); Tobias Harris (out); Keldon Johnson (out) (+0.5) | no line yet | no line yet | no line yet |
| 10:00 PM | IND @ LAL | IND 114, LAL 117 | LAL 60% | IND +155 / LAL -155 | LAL -3.6 | 230.8 | 99–128 / 103–132 | 5% | IND: Tyrese Haliburton (out); Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+0.9)<br>LAL: Luka Doncic (out); Matisse Thybulle (out) (-4.5) | no line yet | no line yet | no line yet |
| 10:30 PM | DEN @ LAC | DEN 119, LAC 111 | DEN 73% | DEN -265 / LAC +265 | DEN -7.6 | 230.6 | 105–133 / 97–126 | 4% | DEN: Trevon Brazile (out) (+1.3)<br>LAC: Aaron Gordon (out); Brandon Ingram (day-to-day); Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out); Isaiah Jackson (day-to-day) (-1.2) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 411 | 10.79 | 14.05 | 9.07 | 0.608 | 0.211 | 66.2% | 81.6% |
| Model only (before blending) | 411 | 10.95 | 14.06 | 9.15 | 0.618 | 0.215 | 66.7% | – |
| Elo | 411 | 11.33 | – | – | 0.653 | 0.229 | 62.0% | – |
| Final prediction, games with a line | 411 | 10.79 | 14.05 | 9.07 | 0.608 | 0.211 | 66.2% | 81.6% |
| Model only, games with a line | 411 | 10.95 | 14.06 | 9.15 | 0.618 | 0.215 | 66.7% | – |
| Betting line | 411 | 10.78 | 14.06 | 9.07 | 0.607 | 0.210 | 66.2% | – |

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

### Results, Friday, December 18

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| OKC @ CHA | 108–104 | 109–121 | 38% | OKC -3.8 / OKC -4.5 | no |
| NYK @ WAS | 114–106 | 105–108 | 29% | NYK -7.5 / NYK -7.5 | yes |
| GSW @ TOR | 114–112 | 112–115 | 44% | GSW -1.9 / GSW -2.5 | yes |
| UTA @ BOS | 105–117 | 129–144 | 83% | BOS -12.6 / BOS -12.5 | no |
| ORL @ BKN | 109–105 | 101–97 | 62% | ORL -4.1 / ORL -4.5 | yes |
| CLE @ DET | 111–112 | 109–118 | 54% | DET -1.5 / DET -1.5 | yes |
| LAC @ MIA | 111–121 | 106–117 | 76% | MIA -9.5 / MIA -9.5 | yes |
| HOU @ MEM | 114–109 | 131–104 | 64% | HOU -4.8 / HOU -5.5 | no |
| PHX @ MIL | 115–108 | 119–113 | 70% | PHX -7.1 / PHX -7.5 | yes |
| LAL @ MIN | 112–114 | 131–116 | 45% | MIN -1.7 / MIN -1.5 | no |
| SAC @ NOP | 112–120 | 123–112 | 27% | NOP -8.4 / NOP -8.5 | yes |
| CHI @ SAS | 107–119 | 111–107 | 18% | SAS -12.3 / SAS -12.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | BOS | +7.2 | +7.1 | +2.3 | +5.0 | 98.4 | -0.2 | 1691 |
| 2 | HOU | +6.6 | +6.6 | +4.1 | +2.5 | 100.4 | -0.3 | 1651 |
| 3 | SAS | +6.5 | +6.5 | +1.8 | +4.7 | 99.8 | +0.5 | 1703 |
| 4 | LAL | +5.2 | +5.3 | +4.0 | +1.2 | 100.3 | -4.5 | 1637 |
| 5 | MIN | +4.0 | +4.1 | +1.7 | +2.3 | 102.3 | +1.0 | 1609 |
| 6 | NYK | +3.2 | +3.1 | +0.3 | +2.9 | 96.3 | +0.0 | 1612 |
| 7 | DET | +2.9 | +2.8 | +1.0 | +2.0 | 95.9 | -2.4 | 1590 |
| 8 | MIA | +2.5 | +2.6 | +1.9 | +0.6 | 104.1 | +0.1 | 1578 |
| 9 | OKC | +2.0 | +2.0 | -0.3 | +2.3 | 99.1 | -3.5 | 1571 |
| 10 | POR | +1.6 | +1.6 | +0.0 | +1.6 | 101.6 | -0.6 | 1539 |
| 11 | GSW | +1.2 | +1.2 | +0.6 | +0.6 | 100.6 | -2.2 | 1474 |
| 12 | TOR | +0.9 | +0.9 | +0.9 | +0.0 | 98.8 | -4.1 | 1492 |
| 13 | ORL | +0.9 | +0.9 | -0.9 | +1.8 | 97.2 | -1.5 | 1544 |
| 14 | CLE | +0.7 | +0.7 | +2.0 | -1.3 | 100.9 | +0.1 | 1488 |
| 15 | PHI | +0.5 | +0.5 | +0.5 | +0.0 | 97.4 | +0.1 | 1522 |
| 16 | IND | +0.2 | +0.2 | +0.8 | -0.6 | 101.9 | +0.9 | 1460 |
| 17 | DEN | +0.2 | +0.2 | +1.2 | -1.1 | 103.0 | +1.3 | 1532 |
| 18 | DAL | -0.2 | -0.2 | +0.1 | -0.2 | 99.3 | -2.4 | 1503 |
| 19 | MEM | -0.2 | -0.2 | +0.3 | -0.5 | 98.9 | +1.0 | 1516 |
| 20 | PHX | -0.5 | -0.5 | +0.6 | -1.2 | 98.1 | -0.4 | 1512 |
| 21 | ATL | -1.6 | -1.7 | -1.9 | +0.3 | 104.4 | +0.6 | 1572 |
| 22 | CHA | -2.5 | -2.3 | -1.7 | -0.8 | 92.6 | +0.0 | 1472 |
| 23 | UTA | -3.3 | -3.5 | -2.0 | -1.3 | 105.3 | -0.1 | 1351 |
| 24 | CHI | -3.6 | -3.6 | -1.9 | -1.6 | 102.6 | +0.4 | 1445 |
| 25 | NOP | -4.1 | -4.2 | -1.0 | -3.1 | 103.4 | +0.6 | 1347 |
| 26 | WAS | -4.9 | -4.9 | -2.2 | -2.7 | 100.5 | -0.7 | 1342 |
| 27 | LAC | -5.2 | -5.2 | -3.0 | -2.2 | 99.7 | -1.2 | 1402 |
| 28 | BKN | -5.6 | -5.5 | -2.3 | -3.3 | 97.7 | +0.8 | 1372 |
| 29 | MIL | -7.0 | -7.2 | -2.7 | -4.3 | 103.2 | -0.8 | 1324 |
| 30 | SAC | -7.6 | -7.7 | -4.2 | -3.5 | 101.4 | -0.6 | 1301 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.5 | +2.4 | +6.1 | 33 |
| 2 | Giannis Antetokounmpo | MIA | +5.1 | +4.1 | +0.9 | 33 |
| 3 | Shai Gilgeous-Alexander | OKC | +4.8 | +4.9 | -0.1 | 34 |
| 4 | Alex Caruso | OKC | +4.7 | +0.3 | +4.4 | 21 |
| 5 | Luka Doncic | LAL | +4.6 | +5.3 | -0.7 | 37 |
| 6 | Kawhi Leonard | TOR | +4.6 | +3.6 | +1.0 | 30 |
| 7 | Nikola Jokic | DEN | +4.0 | +3.7 | +0.3 | 36 |
| 8 | Stephen Curry | GSW | +3.8 | +5.5 | -1.7 | 31 |
| 9 | Kyrie Irving | DAL | +3.4 | +3.4 | +0.0 | 28 |
| 10 | Dyson Daniels | ATL | +3.3 | +0.1 | +3.3 | 33 |
| 11 | Derrick White | BOS | +3.1 | +0.9 | +2.3 | 31 |
| 12 | Paul George | BOS | +2.8 | +1.3 | +1.4 | 28 |
| 13 | Bam Adebayo | MIA | +2.6 | +1.7 | +0.9 | 35 |
| 14 | Franz Wagner | ORL | +2.6 | +1.2 | +1.4 | 30 |
| 15 | Pascal Siakam | IND | +2.4 | +1.7 | +0.7 | 30 |
| 16 | Fred VanVleet | HOU | +2.4 | +2.3 | +0.1 | 23 |
| 17 | LaMelo Ball | MIN | +2.4 | +3.9 | -1.5 | 33 |
| 18 | Neemias Queta | BOS | +2.4 | +0.6 | +1.8 | 21 |
| 19 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 20 | Day'Ron Sharpe | BKN | +2.2 | +0.7 | +1.5 | 29 |
| 21 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 22 | Joel Embiid | PHI | +2.1 | +1.6 | +0.6 | 31 |
| 23 | Dean Wade | PHI | +2.1 | +0.9 | +1.2 | 26 |
| 24 | Ausar Thompson | DET | +2.1 | +0.4 | +1.7 | 30 |
| 25 | Damian Lillard | POR | +2.0 | +2.1 | -0.1 | 20 |
| 26 | Kevin Durant | HOU | +1.9 | +3.4 | -1.5 | 32 |
| 27 | Karl-Anthony Towns | NYK | +1.9 | +2.7 | -0.8 | 33 |
| 28 | De'Aaron Fox | SAS | +1.7 | +1.7 | +0.1 | 28 |
| 29 | Zion Williamson | NOP | +1.6 | +2.3 | -0.7 | 36 |
| 30 | Austin Reaves | LAL | +1.6 | +2.9 | -1.3 | 38 |

## Current model fit

- Fitted on 5693 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.12 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 10.9 with correlation 0.23; 5.1% of recent games went to overtime.
