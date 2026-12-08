# NBA score predictions

Updated Tue Dec 08, 2026 03:12 AM ET. Refreshed automatically several times a day during the season, around the injury report's deadlines; each game's prediction is locked at tip-off and graded once the final score is in.

Each team's expected points are its expected possessions times its expected points per possession, from team efficiency ratings and the ratings of the players expected to play, blended with the betting line. Each game is then simulated 10,000 times, overtime included. The predicted score is the expected points rounded; the 80% range holds 80% of simulated outcomes for each team. Basketball is the most predictable major sport, but a team's score still varies by about ±14 points around the forecast, so read the win chance and the ranges too.

Missing players come from the injury report: out players are left out, and doubtful, questionable and probable ones count with the share of their minutes their chance of playing implies, and their minutes go mostly to the bench. The effect is how many points of margin the team gains or loses against its full-strength roster: negative when it is missing good players, positive when the minutes go to better ones. Predictions are rerun when the report changes, up to tip-off.

The fair moneyline is the American odds that match the win chance exactly, with no bookmaker margin: -150 means risk $150 to win $100, +150 means risk $100 to win $150.

The edge columns check every side of the spread, the moneyline and the total for expected value: the profit per $1 bet at the posted price, using the final prediction's chances (the model blended with the line, simulated against the posted lines, pushes returning the stake, and anchored to the market's own chances so only what the blend moves off the line counts). The model's own spread and total are shown alongside, but the blend keeps only the share of that disagreement the model has earned in past seasons, so edges are rare. A side is an edge when its EV is 3% or more; the best such side is shown with its price, its EV, its chance of winning the bet and its stake, a 25% share of the Kelly stake in units of 1% of the bankroll, with at most 3 units on one game. Where a spread or total price is not posted it is assumed to be -110 (marked \*); a moneyline is never assumed. Edges are logged with each prediction, locked at tip-off and graded below. Treat them as an experiment, not betting advice; see the backtest for how they have done on past seasons.

## Tuesday, December 8

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | BOS @ ATL | BOS 111, ATL 106 | BOS 66% | BOS -190 / ATL +190<br>posted BOS -205 / ATL +171 | BOS -5.4 / BOS -5.5 (fav covers 50%) | 216.8 / 216.5 (over 50%) | 97–125 / 92–120 | 5% | ATL: CJ McCollum (out); Luguentz Dort (out) (+1.2) | no edge | no edge | no edge |
| 9:30 PM | SAS @ MEM | SAS 114, MEM 106 | SAS 72% | SAS -260 / MEM +260<br>posted SAS -354 / MEM +283 | SAS -7.9 / SAS -8.5 (fav covers 48%) | 219.4 / 219.5 (over 49%) | 100–128 / 92–120 | 4% | SAS: Tobias Harris (out) (+1.0)<br>MEM: Cedric Coward (day-to-day); Cameron Boozer (out); Ty Jerome (day-to-day); Jerami Grant (out); Scotty Pippen Jr. (out) (+1.6) | no edge | no edge | no edge |

## Thursday, December 10

| Time (ET) | Game | Predicted score | Win chance | Fair moneyline | Spread: model / line | Total: model / line | 80% range | Overtime | Missing (effect on margin) | Spread edge | Moneyline edge | Total edge |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 7:00 PM | NYK @ CHA | NYK 107, CHA 102 | NYK 65% | NYK -190 / CHA +190 | NYK -4.9 | 208.7 | 93–120 / 88–116 | 5% | NYK: OG Anunoby (day-to-day) (-0.2)<br>CHA: Kon Knueppel (out) (-0.1) | no line yet | no line yet | no line yet |
| 7:00 PM | CHI @ ORL | CHI 106, ORL 116 | ORL 78% | CHI +345 / ORL -345 | ORL -9.9 | 222.4 | 92–121 / 102–130 | 4% | CHI: Norman Powell (out); Josh Giddey (day-to-day); Caleb Wilson (out) (+0.1)<br>ORL: Paolo Banchero (out) (+1.9) | no line yet | no line yet | no line yet |
| 7:00 PM | IND @ WAS | IND 118, WAS 115 | IND 59% | IND -145 / WAS +145 | IND -3.1 | 232.3 | 104–132 / 100–129 | 5% | IND: Johnny Furphy (out); Ben Sheppard (out); Quenton Jackson (out) (+1.2)<br>WAS: Jamir Watkins (out); Justin Champagnie (out); Tristan Vukcevic (out) (+0.2) | no line yet | no line yet | no line yet |
| 7:00 PM | DET @ PHI | DET 110, PHI 109 | DET 51% | DET -105 / PHI +105 | pick'em | 217.3 | 94–123 / 95–123 | 5% | DET: Cade Cunningham (out); Jalen Duren (out); Paul Reed (day-to-day) (-1.5)<br>PHI: Dean Wade (out); Jaylen Brown (out) (-0.6) | no line yet | no line yet | no line yet |
| 7:30 PM | NOP @ BKN | NOP 116, BKN 117 | BKN 54% | NOP +120 / BKN -120 | BKN -1.3 | 233.7 | 102–131 / 103–132 | 5% | BKN: Nolan Traore (out); Moritz Wagner (out) (+1.1) | no line yet | no line yet | no line yet |
| 7:30 PM | CLE @ MIA | CLE 118, MIA 121 | MIA 60% | CLE +150 / MIA -150 | MIA -3.5 | 238.6 | 103–133 / 106–136 | 5% | CLE: Evan Mobley (out); Meleek Thomas (day-to-day) (+0.0)<br>MIA: Giannis Antetokounmpo (day-to-day); Klay Thompson (day-to-day) (-1.1) | no line yet | no line yet | no line yet |
| 8:00 PM | TOR @ MIL | TOR 115, MIL 113 | TOR 57% | TOR -130 / MIL +130 | TOR -2.5 | 227.7 | 101–130 / 98–127 | 5% | TOR: RJ Barrett (out); Kawhi Leonard (out) (-2.2)<br>MIL: Myles Turner (out) (-0.3) | no line yet | no line yet | no line yet |
| 8:00 PM | POR @ DAL | POR 113, DAL 114 | DAL 52% | POR +110 / DAL -110 | DAL -0.7 | 227.6 | 99–128 / 100–128 | 5% | POR: Damian Lillard (out); Jrue Holiday (day-to-day) (-1.0)<br>DAL: Caleb Martin (out); Dereck Lively II (out); Sergio de Larrea (out) (+1.4) | no line yet | no line yet | no line yet |
| 9:00 PM | OKC @ PHX | OKC 112, PHX 113 | PHX 50% | OKC +100 / PHX -100 | pick'em | 224.1 | 98–126 / 98–126 | 5% | OKC: Chet Holmgren (out); Jalen Williams (out); Cason Wallace (out); Jaylin Williams (out) (-0.3)<br>PHX: Dejounte Murray (out); Mark Williams (out) (+1.3) | no line yet | no line yet | no line yet |
| 10:00 PM | DEN @ GSW | DEN 115, GSW 113 | DEN 54% | DEN -120 / GSW +120 | DEN -1.5 | 228.0 | 100–129 / 99–128 | 5% | DEN: Jamal Murray (day-to-day); Spencer Jones (out) (+0.6)<br>GSW: Moses Moody (out); Jimmy Butler III (out); Kristaps Porzingis (out); Gary Payton II (out) (-2.0) | no line yet | no line yet | no line yet |
| 10:00 PM | UTA @ LAL | UTA 108, LAL 122 | LAL 85% | UTA +560 / LAL -560 | LAL -14.3 | 229.4 | 93–122 / 107–136 | 3% | UTA: Lauri Markkanen (out); Svi Mykhailiuk (out); Jaren Jackson Jr. (out); Josh Green (out) (-4.2) | no line yet | no line yet | no line yet |
| 10:00 PM | MIN @ SAC | MIN 115, SAC 106 | MIN 76% | MIN -320 / SAC +320 | MIN -9.4 | 221.0 | 101–129 / 91–120 | 4% | MIN: Anthony Edwards (out); Jaden McDaniels (day-to-day); LaMelo Ball (out); Donte DiVincenzo (out); Jaylen Clark (out) (-2.3)<br>SAC: Zach LaVine (out) (-0.7) | no line yet | no line yet | no line yet |
| 10:30 PM | HOU @ LAC | HOU 115, LAC 107 | HOU 71% | HOU -240 / LAC +240 | HOU -7.1 | 222.0 | 100–129 / 93–122 | 4% | LAC: Jordan Miller (out); Bradley Beal (out); Yanic Konan Niederhauser (out) (+0.9) | no line yet | no line yet | no line yet |

## How the 2026-27 predictions have done

| Predictor | Games | Margin MAE | Total MAE | Team-points MAE | Log loss | Brier | Winners | 80% range hit |
|---|---|---|---|---|---|---|---|---|
| Final prediction | 336 | 10.65 | 14.32 | 9.18 | 0.599 | 0.207 | 67.0% | 81.5% |
| Model only (before blending) | 336 | 10.82 | 14.38 | 9.27 | 0.608 | 0.211 | 67.9% | – |
| Elo | 336 | 11.21 | – | – | 0.642 | 0.225 | 62.8% | – |
| Final prediction, games with a line | 336 | 10.65 | 14.32 | 9.18 | 0.599 | 0.207 | 67.0% | 81.5% |
| Model only, games with a line | 336 | 10.82 | 14.38 | 9.27 | 0.608 | 0.211 | 67.9% | – |
| Betting line | 336 | 10.64 | 14.32 | 9.17 | 0.597 | 0.206 | 67.0% | – |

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

### Results, Sunday, December 6

| Game | Predicted | Final | Win chance for winner | Spread: model / line | Inside 80% ranges |
|---|---|---|---|---|---|
| PHX @ HOU | 106–115 | 110–121 | 76% | HOU -9.2 / HOU -9.5 | yes |
| MIL @ UTA | 115–117 | 109–136 | 57% | UTA -2.2 / UTA -2.5 | no |
| ORL @ CLE | 110–111 | 118–105 | 47% | CLE -1.1 / CLE -1.5 | yes |
| WAS @ NYK | 104–113 | 115–112 | 24% | NYK -9.4 / NYK -9.5 | yes |
| LAC @ MIN | 106–112 | 104–105 | 67% | MIN -5.6 / MIN -5.5 | yes |
| LAL @ OKC | 112–113 | 117–113 | 47% | OKC -1 / OKC -1.5 | yes |
| SAC @ DEN | 108–122 | 102–115 | 86% | DEN -14.4 / DEN -14.5 | yes |

## Power ratings

Points per 100 possessions better than an average team on a neutral floor, combining opponent-adjusted team efficiency (garbage time removed) with the ratings of the team's healthy roster, through the fitted points map. Net per game uses the team's pace. Injury effect now is what its current injury report does to its margin, in points.

| # | Team | Net per 100 | Net per game | Offense | Defense | Pace | Injury effect now | Elo |
|---|---|---|---|---|---|---|---|---|
| 1 | SAS | +8.1 | +8.2 | +3.6 | +4.6 | 101.0 | +1.0 | 1711 |
| 2 | BOS | +7.0 | +6.8 | +2.1 | +4.9 | 97.3 | +0.0 | 1657 |
| 3 | HOU | +6.8 | +6.7 | +4.8 | +2.0 | 97.4 | +0.0 | 1651 |
| 4 | LAL | +5.7 | +5.7 | +4.0 | +1.6 | 100.4 | +0.0 | 1619 |
| 5 | DET | +4.3 | +4.2 | +1.4 | +2.9 | 97.1 | -1.5 | 1621 |
| 6 | MIN | +4.1 | +4.2 | +1.3 | +2.8 | 102.4 | -2.3 | 1635 |
| 7 | NYK | +2.9 | +2.7 | -0.1 | +3.0 | 96.1 | -0.2 | 1610 |
| 8 | POR | +2.8 | +2.9 | +0.9 | +2.0 | 102.1 | -1.0 | 1581 |
| 9 | OKC | +2.8 | +2.8 | -0.2 | +2.9 | 99.9 | -0.3 | 1563 |
| 10 | MIA | +1.8 | +1.9 | +2.2 | -0.4 | 104.7 | -1.1 | 1579 |
| 11 | PHI | +1.4 | +1.4 | +0.9 | +0.4 | 98.3 | -0.6 | 1572 |
| 12 | ORL | +1.3 | +1.2 | -0.6 | +1.9 | 95.7 | +1.8 | 1541 |
| 13 | TOR | +1.0 | +0.9 | +0.9 | +0.1 | 97.5 | -2.2 | 1498 |
| 14 | DEN | +0.6 | +0.6 | +2.0 | -1.4 | 100.7 | +0.6 | 1539 |
| 15 | GSW | -0.3 | -0.3 | -1.0 | +0.8 | 99.9 | -1.9 | 1463 |
| 16 | MEM | -0.3 | -0.3 | -0.1 | -0.2 | 97.7 | +1.6 | 1522 |
| 17 | PHX | -0.6 | -0.6 | +0.0 | -0.5 | 99.4 | +1.3 | 1493 |
| 18 | CLE | -0.7 | -0.7 | +1.0 | -1.7 | 101.0 | +0.0 | 1504 |
| 19 | DAL | -1.0 | -1.0 | -0.8 | -0.2 | 101.8 | +1.4 | 1468 |
| 20 | IND | -1.1 | -1.2 | -0.1 | -1.0 | 102.7 | +1.3 | 1409 |
| 21 | ATL | -1.4 | -1.4 | -2.0 | +0.6 | 103.3 | +1.2 | 1582 |
| 22 | UTA | -2.2 | -2.2 | -1.7 | -0.5 | 101.8 | -4.2 | 1371 |
| 23 | LAC | -3.5 | -3.5 | -2.0 | -1.5 | 98.6 | +0.9 | 1425 |
| 24 | CHA | -4.4 | -4.2 | -3.2 | -1.2 | 94.1 | -0.1 | 1438 |
| 25 | CHI | -4.8 | -5.0 | -2.0 | -2.8 | 104.3 | +0.1 | 1423 |
| 26 | NOP | -4.9 | -5.1 | -1.8 | -3.1 | 103.9 | +0.4 | 1366 |
| 27 | WAS | -5.1 | -5.1 | -2.0 | -3.1 | 100.4 | +0.2 | 1338 |
| 28 | MIL | -5.4 | -5.6 | -1.8 | -3.6 | 103.1 | -0.3 | 1351 |
| 29 | BKN | -6.2 | -6.1 | -1.4 | -4.8 | 98.8 | +1.0 | 1337 |
| 30 | SAC | -8.7 | -8.7 | -4.4 | -4.4 | 100.1 | -0.7 | 1285 |

## Top players

Regularized adjusted plus-minus from every lineup this season and past ones: points per 100 possessions a player adds on offense and saves on defense, against an average player, shrunk toward last season's rating. Players expected to play 20 minutes or more.

| # | Player | Team | Net impact per 100 | Offense | Defense | Expected minutes |
|---|---|---|---|---|---|---|
| 1 | Victor Wembanyama | SAS | +8.6 | +2.8 | +5.8 | 34 |
| 2 | Shai Gilgeous-Alexander | OKC | +5.1 | +5.3 | -0.2 | 37 |
| 3 | Alex Caruso | OKC | +5.0 | +0.4 | +4.6 | 26 |
| 4 | Kawhi Leonard | TOR | +4.5 | +3.6 | +0.9 | 30 |
| 5 | Giannis Antetokounmpo | MIA | +4.4 | +4.1 | +0.3 | 33 |
| 6 | Luka Doncic | LAL | +4.3 | +4.8 | -0.5 | 37 |
| 7 | Nikola Jokic | DEN | +4.3 | +4.1 | +0.2 | 37 |
| 8 | Kyrie Irving | DAL | +3.4 | +3.3 | +0.1 | 32 |
| 9 | Dyson Daniels | ATL | +3.3 | +0.3 | +2.9 | 36 |
| 10 | Joel Embiid | PHI | +3.0 | +1.6 | +1.4 | 33 |
| 11 | Derrick White | BOS | +2.8 | +0.6 | +2.2 | 31 |
| 12 | Franz Wagner | ORL | +2.5 | +1.3 | +1.1 | 36 |
| 13 | Neemias Queta | BOS | +2.4 | +0.3 | +2.2 | 22 |
| 14 | Bam Adebayo | MIA | +2.4 | +1.7 | +0.7 | 36 |
| 15 | Jimmy Butler III | GSW | +2.2 | +2.1 | +0.1 | 27 |
| 16 | Fred VanVleet | HOU | +2.2 | +2.0 | +0.2 | 28 |
| 17 | Ausar Thompson | DET | +2.2 | +0.3 | +1.9 | 33 |
| 18 | Chet Holmgren | OKC | +2.2 | +0.0 | +2.2 | 30 |
| 19 | Damian Lillard | POR | +2.0 | +2.2 | -0.2 | 32 |
| 20 | Pascal Siakam | IND | +2.0 | +1.4 | +0.5 | 32 |
| 21 | Anthony Davis | WAS | +1.9 | +0.8 | +1.1 | 38 |
| 22 | LaMelo Ball | MIN | +1.9 | +3.4 | -1.5 | 30 |
| 23 | Kevin Durant | HOU | +1.9 | +3.6 | -1.7 | 32 |
| 24 | Marcus Smart | HOU | +1.8 | +0.3 | +1.6 | 25 |
| 25 | Herbert Jones | NOP | +1.7 | -1.4 | +3.1 | 30 |
| 26 | Paul George | BOS | +1.7 | +0.5 | +1.1 | 32 |
| 27 | Karl-Anthony Towns | NYK | +1.5 | +2.0 | -0.5 | 33 |
| 28 | Zion Williamson | NOP | +1.4 | +2.4 | -1.0 | 35 |
| 29 | De'Aaron Fox | SAS | +1.4 | +1.5 | -0.1 | 32 |
| 30 | Austin Reaves | LAL | +1.3 | +2.6 | -1.2 | 38 |

## Current model fit

- Fitted on 5618 games from 2022-23 to 2026-27.
- Home court: +2.0 points per 100 possessions for the home team over the visitor (about 2.0 points a game).
- Second night of a back-to-back: -0.7 points per 100 scored, +1.2 allowed.
- Weights: team efficiency ratings 0.13 (offense) and 0.13 (defense); player lineup ratings 0.77 and 0.77.
- Blend: 82% on the betting line for the margin and 100% for the total, wherever there is a line (fitted on past closing lines).
- Simulator: each team's points vary by 10.9 with correlation 0.23; 5.1% of recent games went to overtime.
