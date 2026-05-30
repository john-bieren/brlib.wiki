Descriptive information about the DataFrames produced by brlib

### `all_players`

<details>
<summary>See sort</summary>

1. `Player ID`: alphabetical

</details>

<details>
<summary>See columns</summary>

* `Player ID`
* `Player`
* `Career Start`
* `Career End`
* `Active`

</details>

### `GameSet.records` and `TeamSet.records`

<details>
<summary>See sort</summary>

1. `Franchise`: alphabetical

</details>

<details>
<summary>See columns</summary>

* `Franchise`
* `Games`
* `Wins`
* `Losses`
* `Ties`
* `W-L%`

</details>

### `Game.info` and `GameSet.info`

<details>
<summary>See sort</summary>

1. Input order in `GameSet()` (only for `GameSet.info`)

</details>

<details>
<summary>See columns</summary>

* `Game`
* `Game ID`
* `Away Team`
* `Away Team ID`
    * Missing for All-Star teams
* `Home Team`
* `Home Team ID`
    * Missing for All-Star teams
* `Away Score`
* `Home Score`
* `Winning Team`
* `Winning Team ID`
* `Losing Team`
* `Losing Team ID`
* `Date`
* `Day of Week`
* `Start Time`
* `Attendance`
* `Venue`
* `Duration`
* `Surface`
* `Innings`
* `Field Condition`
* `Temperature`
* `Wind Speed`
* `Wind Direction`
* `Weather`
* `Precipitation`
* `Game Type`

</details>

### `Game.batting` and `GameSet.batting`

* Some stats are missing in All-Star Games, and the team totals for these stats are often
  incorrectly listed on Baseball Reference as 0

* If a player illegally returns to a game after being substituted out, their stats are combined into
  their first row, and their second row is omitted

<details>
<summary>See sort</summary>

1. Input order in `GameSet()` (only for `GameSet.batting`)
2. `Home/Away`: away -> home
3. Source order

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Position`
* `AB`
* `R`
* `H`
* `RBI`
* `BB`
* `SO`
* `PA`
* `BA`
    * For team totals, this is the team's BA in the game
    * For players, this is their BA in games of the same type, as of the conclusion of the game
* `OBP`
    * For team totals, this is the team's OBP in the game
    * For players, this is their OBP in games of the same type, as of the conclusion of the game
* `SLG`
    * For team totals, this is the team's SLG in the game
    * For players, this is their SLG in games of the same type, as of the conclusion of the game
* `OPS`
    * For team totals, this is the team's OPS in the game
    * For players, this is their OPS in games of the same type, as of the conclusion of the game
* `Pit`
* `Str`
* `WPA`
* `aLI`
* `WPA+`
* `WPA-`
* `cWPA`
* `acLI`
* `RE24`
* `2B`
* `3B`
* `HR`
* `TB`
* `SF`
* `SH`
* `HBP`
* `GDP`
* `IBB`
* `SB`
* `CS`
* `Pick`
* `2B SB`
* `3B SB`
* `HP SB`
* `2B CS`
* `3B CS`
* `HP CS`
* `1B Pick`
* `2B Pick`
* `3B Pick`
* `2-Out RBI`
* `LOB`
    * Only available on team totals
* `RISP`
    * Only available on team totals
* `Team ID`
    * Missing for All-Star teams
* `Opponent Team ID`
    * Missing for All-Star teams
* `Game ID`

</details>

### `Game.pitching` and `GameSet.pitching`

<details>
<summary>See sort</summary>

1. Input order in `GameSet()` (only for `GameSet.pitching`)
2. `Home/Away`: away -> home
3. Source order

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Position`
* `IP`
* `H`
* `R`
* `ER`
    * Team totals missing in All-Star Games
* `BB`
* `SO`
* `HR`
* `ERA`
    * For team totals, this is the team's ERA in the game
    * For players, this is their ERA in games of the same type, as of the conclusion of the game
* `BF`
* `Pit`
* `Str`
* `Ctct`
* `StS`
* `StL`
* `GB`
* `FB`
* `LD`
* `Unk`
* `GSc`
* `IR`
* `IS`
* `WPA`
* `aLI`
* `cWPA`
* `acLI`
* `RE24`
* `W`
* `L`
* `GS`
* `GF`
* `CG`
* `SHO`
* `SV`
* `BS`
* `Holds`
* `Balks`
* `WP`
* `HBP`
* `IBB`
* `NH`
    * i.e., No-Hitters
* `PG`
    * i.e., Perfect Games
* `CNH`
    * i.e., Combined No-Hitters
* `Team ID`
    * Missing for All-Star teams
* `Opponent Team ID`
    * Missing for All-Star teams
* `Game ID`

</details>

### `Game.fielding` and `GameSet.fielding`

* If a player illegally returns to a game after being substituted out, their stats are combined into
  their first row, and their second row is omitted

<details>
<summary>See sort</summary>

1. Input order in `GameSet()` (only for `GameSet.fielding`)
2. `Home/Away`: away -> home
3. Source order (batting table)

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Position`
* `PO`
* `A`
* `E`
* `DP`
* `TP`
* `OFA`
    * i.e., Outfield Assists
* `PB`
* `SB`
* `CS`
* `Pick`
* `2B SB`
* `3B SB`
* `HP SB`
* `2B CS`
* `3B CS`
* `HP CS`
* `1B Pick`
* `2B Pick`
* `3B Pick`
* `Team ID`
    * Missing for All-Star teams
* `Opponent Team ID`
    * Missing for All-Star teams
* `Game ID`

</details>

### `Game.team_info` and `GameSet.team_info`

<details>
<summary>See sort</summary>

1. Input order in `GameSet()` (only for `GameSet.team_info`)
2. `Team ID`: alphabetic

</details>

<details>
<summary>See columns</summary>

* `Team`
* `Team ID`
    * Missing for All-Star teams
* `Score`
* `Record`
    * As of the conclusion of the game
* `Previous Game ID`
* `Next Game ID`
* `Result`
* `Home/Away`
* `Game ID`

</details>

### `Game.ump_info` and `GameSet.ump_info`

<details>
<summary>See sort</summary>

1. Input order in `GameSet()` (only for `GameSet.ump_info`)
2. `Position`: HP -> 1B -> 2B -> 3B -> LF -> RF

</details>

<details>
<summary>See columns</summary>

* `Umpire`
* `Position`
* `Game ID`

</details>

### `Player.info` and `PlayerSet.info`

<details>
<summary>See sort</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.info`)

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Batting Hand`
* `Throwing Hand`
* `Height (in.)`
* `Weight (lbs.)`
* `Birth Date`
    * Incomplete dates are excluded
* `Birth City`
* `Birth State/Province`
* `Birth Country`
* `Death Date`
    * Incomplete dates are excluded
* `Age At Death`
* `Age At Death (Days)`
* `Death City`
* `Death State/Province`
* `Death Country`
* `Draft Team`
* `Draft Team ID`
* `Draft Round`
* `Draft Pick`
* `Draft Year`
* `Draft Type`
* `High Schools`
    * Semicolon-delimited list
* `Schools`
    * Semicolon-delimited list
* `Debut Date`
    * Incomplete dates are excluded
* `Debut Game ID`
* `Debut Age`
* `Debut Age (Days)`
* `Debut Rank`
* `Last Game`
    * Incomplete dates are excluded
* `Last Game ID`
* `Last Game Age`
* `Last Game Age (Days)`
* `HOF Year`
* `HOF Type`
* `HOF%`
* `Exceeded Rookie Limits`
* `Full Name`
* `bWAR`
* `Years Played`
* `Teams Played For`
* `Most Teams in a Year`

</details>

### `Player.bling` and `PlayerSet.bling`

<details>
<summary>See sort</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.bling`)

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `MVP`
* `CYA`
* `ROY`
* `AS`
* `ASG MVP`
* `HR Derby Champ`
* `WS Wins`
* `WS MVP`
* `LCS MVP`
* `SS`
* `GG`
* `Platinum Glove`
* `Rivera`
* `Hoffman`
* `Clemente`
* `BA Title`
* `ERA Title`
* `Triple Crown`
* `TSN POY`
* `Wilson ODP`
* `Rolaids`
* `Manager of the Year`

</details>

### `Player.batting` and `PlayerSet.batting`

<details>
<summary>See sort</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.batting`)
2. `Game Type`: regular season -> postseason
3. Source order

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Season`
* `Age`
    * Missing on career totals and 162 game avg
* `Team`
* `Team ID`
    * Missing on career totals, 162 game avg, and multi-team/league season summaries
* `League`
* `Game Type`
* `Batting bWAR`
* `G`
* `PA`
* `AB`
* `R`
* `H`
* `2B`
* `3B`
* `HR`
* `RBI`
* `SB`
* `CS`
* `BB`
* `SO`
* `BA`
* `OBP`
* `SLG`
* `OPS`
* `OPS+`
* `rOBA`
* `Rbat+`
* `TB`
* `GIDP`
* `HBP`
* `SH`
* `SF`
* `IBB`
* `Pos`
* `Rbat`
* `Rbaser`
* `Rdp`
* `Rfield`
* `Rpos`
* `RAA`
* `WAA`
* `Rrep`
* `RAR`
* `waaWL%`
* `162WL%`
* `oWAR`
* `dWAR`
* `oRAR`
* `BAbip`
* `ISO`
* `HR%`
* `SO%`
* `BB%`
* `EV`
* `HardH%`
* `LD%`
* `GB%`
* `FB%`
* `GB/FB`
* `Pull%`
* `Cent%`
* `Oppo%`
* `WPA`
* `cWPA`
* `RE24`
* `RS%`
* `SB%`
* `XBT%`
* `AS`
    * Career totals not calculated, can be found in `bling`
* `GG`
    * Career totals not calculated, can be found in `bling`
* `SS`
    * Career totals not calculated, can be found in `bling`
* `MVP Finish`
    * Career totals not calculated, career MVP wins can be found in `bling`
* `CYA Finish`
    * Career totals not calculated, career CYA wins can be found in `bling`
* `ROY Finish`
    * Career totals not calculated, career ROY wins can be found in `bling`
* `LCS MVP`
    * Career totals not calculated, can be found in `bling`
* `WS MVP`
    * Career totals not calculated, can be found in `bling`

</details>

### `Player.pitching` and `PlayerSet.pitching`

<details>
<summary>See sort</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.pitching`)
2. `Game Type`: regular season -> postseason
3. Source order

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Season`
* `Age`
    * Missing on career totals and 162 game avg
* `Team`
* `Team ID`
    * Missing on career totals, 162 game avg, and multi-team/league season summaries
* `League`
* `Game Type`
* `Pitching bWAR`
* `W`
* `L`
* `W-L%`
* `ERA`
* `G`
* `GS`
* `GF`
* `CG`
* `SHO`
* `SV`
* `IP`
* `H`
* `R`
* `ER`
* `HR`
* `BB`
* `IBB`
* `SO`
* `HBP`
* `BK`
* `WP`
* `BF`
* `ERA+`
* `FIP`
* `WHIP`
* `H9`
* `HR9`
* `BB9`
* `SO9`
* `SO/BB`
* `RA9`
* `RA9opp`
* `RA9def`
* `RA9role`
* `RA9extras`
* `PPFp`
* `RA9avg`
* `RAA`
* `WAA`
* `gmLI`
* `WAAadj`
* `RAR`
* `waaWL%`
* `162WL%`
* `BA`
* `OBP`
* `SLG`
* `OPS`
* `BAbip`
* `HR%`
* `K%`
* `BB%`
* `EV`
* `HardH%`
* `LD%`
* `GB%`
* `FB%`
* `GB/FB`
* `WPA`
* `cWPA`
* `RE24`
* `AS`
    * Career totals not calculated, can be found in `bling`
* `GG`
    * Career totals not calculated, can be found in `bling`
* `SS`
    * Career totals not calculated, can be found in `bling`
* `MVP Finish`
    * Career totals not calculated, career MVP wins can be found in `bling`
* `CYA Finish`
    * Career totals not calculated, career CYA wins can be found in `bling`
* `ROY Finish`
    * Career totals not calculated, career ROY wins can be found in `bling`
* `LCS MVP`
    * Career totals not calculated, can be found in `bling`
* `WS MVP`
    * Career totals not calculated, can be found in `bling`
* `NH`
    * i.e., No-Hitters
    * Missing on league career totals and 162 game avg
* `PG`
    * i.e., Perfect Games
    * Missing on league career totals and 162 game avg
* `CNH`
    * i.e., Combined No-Hitters
    * Missing on league career totals and 162 game avg

</details>

### `Player.fielding` and `PlayerSet.fielding`

<details>
<summary>See sort</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.fielding`)
2. `Game Type`: regular season -> postseason
3. Source order

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Season`
* `Age`
    * Missing on career totals and 162 game avg
* `Team`
* `Team ID`
    * Missing on career totals, 162 game avg, and multi-team/league season summaries
* `League`
* `Game Type`
* `Position`
* `G`
* `GS`
* `CG`
* `Inn`
* `Ch`
* `PO`
* `A`
* `E`
* `DP`
* `Fld%`
* `lgFld%`
* `Rtot`
* `Rtot/yr`
* `Rdrs`
* `Rdrs/yr`
* `RF/9`
* `lgRF9`
* `RF/G`
* `lgRFG`
* `PB`
* `WP`
* `SB`
* `CS`
* `CS%`
* `lgCS%`
* `Pick`
* `AS`
    * Career totals not calculated, can be found in `bling`
* `GG`
    * Career totals not calculated, can be found in `bling`
* `SS`
    * Career totals not calculated, can be found in `bling`
* `MVP Finish`
    * Career totals not calculated, career MVP wins can be found in `bling`
* `CYA Finish`
    * Career totals not calculated, career CYA wins can be found in `bling`
* `ROY Finish`
    * Career totals not calculated, career ROY wins can be found in `bling`
* `LCS MVP`
    * Career totals not calculated, can be found in `bling`
* `WS MVP`
    * Career totals not calculated, can be found in `bling`

</details>

### `Player.salaries` and `PlayerSet.salaries`

<details>
<summary>See sort</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.salaries`)
2. Source order

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Year`
* `Age`
* `Team`
* `Salary`
* `Service Time`
* `Sources`
* `Notes/Other Sources`

</details>

### `Team.info` and `TeamSet.info`

<details>
<summary>See sort</summary>

1. Input order in `TeamSet()` (only for `TeamSet.info`)

</details>

<details>
<summary>See columns</summary>

* `Team`
* `Season`
* `Team ID`
* `Wins`
* `Losses`
* `Ties`
* `W-L%`
* `Division Finish`
* `Division`
* `Postseason Finish`
* `Managers`
    * Semicolon-delimited list
* `President`
* `General Manager`
* `Farm Director`
* `Scouting Director`
* `Venues`
    * Semicolon-delimited list
* `Attendance`
* `Attendance Rank`
* `Multi-Year Batting Park Factor`
* `Multi-Year Pitching Park Factor`
* `One-Year Batting Park Factor`
* `One-Year Pitching Park Factor`
* `Pythagorean Wins`
* `Pythagorean Losses`
* `Pythagorean W-L%`
* `Runs`
* `Runs Allowed`
* `Team Gold Glove`
* `Pennant`
* `World Series`
* `Number of Players`
* `Number of Pitchers`

</details>

### `Team.batting` and `TeamSet.batting`

<details>
<summary>See sort</summary>

1. Input order in `TeamSet()` (only for `TeamSet.batting`)
2. `Game Type`: regular season -> postseason
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Team`
* `Season`
* `Team ID`
* `Game Type`
* `Age`
* `Position`
* `Batting bWAR`
* `G`
* `PA`
* `AB`
* `R`
* `H`
* `2B`
* `3B`
* `HR`
* `RBI`
* `SB`
* `CS`
* `BB`
* `SO`
* `BA`
* `OBP`
* `SLG`
* `OPS`
* `OPS+`
* `rOBA`
* `Rbat+`
* `TB`
* `GIDP`
* `HBP`
* `SH`
* `SF`
* `IBB`
* `Pos`
* `Rbat`
* `Rbaser`
* `Rdp`
* `Rfield`
* `Rpos`
* `RAA`
* `WAA`
* `Rrep`
* `RAR`
* `waaWL%`
* `162WL%`
* `oWAR`
* `dWAR`
* `oRAR`
* `AS`
* `GG`
* `SS`
* `MVP Finish`
* `CYA Finish`
* `ROY Finish`
* `LCS MVP`
* `WS MVP`

</details>

### `Team.pitching` and `TeamSet.pitching`

<details>
<summary>See sort</summary>

1. Input order in `TeamSet()` (only for `TeamSet.pitching`)
2. `Game Type`: regular season -> postseason
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Team`
* `Season`
* `Team ID`
* `Game Type`
* `Age`
* `Position`
* `Pitching bWAR`
* `W`
* `L`
* `W-L%`
* `ERA`
* `G`
* `GS`
* `GF`
* `CG`
* `SHO`
* `SV`
* `IP`
* `H`
* `R`
* `ER`
* `HR`
* `BB`
* `IBB`
* `SO`
* `HBP`
* `BK`
* `WP`
* `BF`
* `ERA+`
* `FIP`
* `WHIP`
* `H9`
* `HR9`
* `BB9`
* `SO9`
* `SO/BB`
* `RA9`
* `RA9opp`
* `RA9def`
* `RA9role`
* `RA9extras`
* `PPFp`
* `RA9avg`
* `RAA`
* `WAA`
* `gmLI`
* `WAAadj`
* `RAR`
* `waaWL%`
* `162WL%`
* `AS`
* `GG`
* `SS`
* `MVP Finish`
* `CYA Finish`
* `ROY Finish`
* `LCS MVP`
* `WS MVP`
* `NH`
    * i.e., No-Hitters
* `PG`
    * i.e., Perfect Games
* `CNH`
    * i.e., Combined No-Hitters

</details>

### `Team.fielding` and `TeamSet.fielding`

<details>
<summary>See sort</summary>

1. Input order in `TeamSet()` (only for `TeamSet.fielding`)
2. `Game Type`: regular season -> postseason
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns</summary>

* `Player`
* `Player ID`
* `Team`
* `Season`
* `Team ID`
* `Game Type`
* `Age`
* `G`
* `GS`
* `CG`
* `Inn`
* `Ch`
* `PO`
* `A`
* `E`
* `DP`
* `Fld%`
* `Rtot`
* `Rtot/yr`
* `Rdrs`
* `Rdrs/yr`
* `RF/9`
* `lgRF9`
* `RF/G`
* `lgRFG`
* `PB`
* `WP`
* `SB`
* `CS`
* `CS%`
* `Pick`
* `Pos`
* `AS`
* `GG`
* `SS`
* `MVP Finish`
* `CYA Finish`
* `ROY Finish`
* `LCS MVP`
* `WS MVP`

</details>
