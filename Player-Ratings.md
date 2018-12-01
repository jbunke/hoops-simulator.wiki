## 1 Overview

All of a player's rating information is in the `int[] stats` field of the `Player` class. `stats.length` is always 11, and the indices of the array correspond to the following stats:

```java
stats[0] // Shooting (0 - 99)
stats[1] // Rebounding (0 - 99)
stats[2] // Athleticism (0 - 99)
stats[3] // Passing (0 - 99)
stats[4] // Vision (0 - 99)
stats[5] // Clutch (0 - 99)
stats[6] // Free throw (0 - 99)
stats[7] // Blocking (0 - 99)
stats[8] // Driving to the rim (0 - 99)
stats[9] // Proneness to injury (0 - 4)
stats[10] // Foul tendency (0 - 4)
```

Players can be constructed with their stats explicitly, and existing NBA players represented in the codebase can be constructed with their representative stats using their actual seasonal statistics.

### 1.1 Overall Rating
Players have an `int overall` field (0 - 99) that reflects their overall quality. `overall` is dependent on `stats` and the `Position position` enumeration field. Different `stats` components have different weightings for different positions. For example, the overall rating of a point guard (`position := Position.POINT_GUARD`) is more affected by the shooting stat than the overall rating of a center (`position := Position.CENTER`) is. The opposite is true for blocking.

## 2 NBA Player Ratings
NBA players have their regular season 'Per Game' stats pulled from [Basketball-Reference.com](https://www.basketball-reference.com) and saved into a local CSV in the `resources` directory. Data from the CSV is then converted into a `int[] stats` array.
### 2.1 Active Players
For active players, data for `stats` is taken from the current season provided that they have played 10+ games, or the most recent past season in which they played 50+ games (the NBA has 82 regular season games per team). 
### 2.2 Retired Players
For retired players, the `stats` array is computed for every season of their career, and the `stats` array with the highest element sum from indices [0,8] is returned. This should reflect their season of peak performance.
## 3 Conversion Methodology
Stats [0,8] are bounded by [0,99], and stats 9 & 10 are bounded by [0,4]. The idea is for the best player in a world at a particular trait to have a 99 rating and for the league average for each stat to be around 70.
### 3.1 Shooting
`stats[0] = ((((3P% * 6) + (2P% * 4)) / 10) * 196);`

Shooting takes 3P% and 2P% into account. Stat is calibrated with mult. by 196 to give Steph Curry a 99 shooting stat through 12 games in the 2018-2019 season.
### 3.2 Rebounding
`stats[1] = 50 + (int)(Math.sqrt(TRB) * 15);`

### 3.3 Athleticism
`stats[2] = 50 + (int)((PTS + MP) * (.7));`

### 3.4 Passing
`stats[3] = 50 + (int)(Math.sqrt(assists) * 15);`

### 3.5 Vision
`stats[4] = (int)(5 * pointsToTurnovers) + (int)(Math.sqrt(assists) * 15);`

### 3.6 Clutch
`stats[5] = 70;`

For now, clutch is set to 70 as it is intangible and incalculable without looking at 4th quarter-specific stats or playoff stats, etc.

### 3.7 Free throw
`stats[6] = (FT% * 100) + 6;`

### 3.8 Blocking:
`stats[7] = 50 + (int)(Math.sqrt(BLK) * 28);`

### 3.9 Driving to the rim
`stats[8] = 50 + (int)(PTS* Math.pow(2P, (1/4.0)));`

### Example: Michael Jordan (1992-1993)

| Season  | Age | Tm  | Lg  | Pos | G  | GS | MP   | FG   | FGA  | FG%  | 3P  | 3PA | 3P%  | 2P   | 2PA  | 2P%  | eFG% | FT  | FTA | FT%  | ORB | DRB | TRB | AST | STL | BLK | TOV | PF  | PTS  |
|---------|-----|-----|-----|-----|----|----|------|------|------|------|-----|-----|------|------|------|------|------|-----|-----|------|-----|-----|-----|-----|-----|-----|-----|-----|------|
| 1992-93 | 28  | CHI | NBA | SG  | 80 | 80 | 38.8 | 11.8 | 22.7 | .519 | 0.3 | 1.3 | .270 | 11.5 | 21.5 | .533 | .526 | 6.1 | 7.4 | .832 | 1.1 | 5.3 | 6.4 | 6.1 | 2.3 | 0.9 | 2.5 | 2.5 | 30.1 |

`stats := {81, 88, 99, 95, 95, 70, 89, 75, 99}`
`overall := 92`