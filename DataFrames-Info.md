Descriptive information about the DataFrames produced by brlib

### `all_players`

<details>
<summary>See sort order</summary>

1. `Player ID`: alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Career Start`: `Int64`
* `Career End`: `Int64`
* `Active`: `boolean`
* `Player ID`: `string`

</details>

### `GameSet.records` and `TeamSet.records`

<details>
<summary>See sort order</summary>

1. `Franchise`: alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Franchise`: `string`
* `Games`: `Int64`
* `Wins`: `Int64`
* `Losses`: `Int64`
* `Ties`: `Int64`
* `W-L%`: `Float64`

</details>

### `Game.linescore`

<details>
<summary>See sort order</summary>

1. `Team`: away -> home

</details>

<details>
<summary>See columns and dtypes</summary>

* `Team`: `string`
* Innings (e.g., `9`): `Int64`
* `R`: `Int64`
* `H`: `Int64`
* `E`: `Int64`

</details>

### `Game.info` and `GameSet.info`

<details>
<summary>See sort order</summary>

1. Input order in `GameSet()` (only for `GameSet.info`)

</details>

<details>
<summary>See columns and dtypes</summary>

* `Game ID`: `string`
* `Game`: `string`
* `Away Team`: `string`
* `Home Team`: `string`
* `Away Score`: `Int64`
* `Home Score`: `Int64`
* `Winning Team`: `string`
* `Losing Team`: `string`
* `Date`: `string`
* `Day of Week`: `string`
* `Start Time`: `string`
* `Attendance`: `Int64`
* `Venue`: `string`
* `Duration`: `Int64`
* `Surface`: `string`
* `Innings`: `Int64`
* `Field Condition`: `string`
* `Temperature`: `Int64`
* `Wind Speed`: `Int64`
* `Wind Direction`: `string`
* `Weather`: `string`
* `Precipitation`: `string`
* `Game Type`: `string`
* `Away Team ID`: `string`
    * Missing for All-Star teams
* `Home Team ID`: `string`
    * Missing for All-Star teams
* `Winning Team ID`: `string`
* `Losing Team ID`: `string`

</details>

### `Game.batting` and `GameSet.batting`

* Some stats are missing in All-Star Games, and the team totals for these stats are often
  incorrectly listed on Baseball Reference as 0

* If a player illegally returns to a game after being substituted out, their stats are combined into
  their first row, and their second row is omitted

<details>
<summary>See sort order</summary>

1. Input order in `GameSet()` (only for `GameSet.batting`)
2. `Home/Away`: away -> home
3. Source order

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Position`: `string`
* `AB`: `Int64`
* `R`: `Int64`
* `H`: `Int64`
* `RBI`: `Int64`
* `BB`: `Int64`
* `SO`: `Int64`
* `PA`: `Int64`
* `BA`: `Float64`
    * For team totals, this is the team's BA in the game
    * For players, this is their BA in games of the same type, as of the conclusion of the game
* `OBP`: `Float64`
    * For team totals, this is the team's OBP in the game
    * For players, this is their OBP in games of the same type, as of the conclusion of the game
* `SLG`: `Float64`
    * For team totals, this is the team's SLG in the game
    * For players, this is their SLG in games of the same type, as of the conclusion of the game
* `OPS`: `Float64`
    * For team totals, this is the team's OPS in the game
    * For players, this is their OPS in games of the same type, as of the conclusion of the game
* `Pit`: `Int64`
* `Str`: `Int64`
* `WPA`: `Float64`
* `aLI`: `Float64`
* `WPA+`: `Float64`
* `WPA-`: `Float64`
* `cWPA`: `Float64`
* `acLI`: `Float64`
* `RE24`: `Float64`
* `2B`: `Int64`
* `3B`: `Int64`
* `HR`: `Int64`
* `TB`: `Int64`
* `SF`: `Int64`
* `SH`: `Int64`
* `HBP`: `Int64`
* `GDP`: `Int64`
* `IBB`: `Int64`
* `SB`: `Int64`
    * To be removed in version 2
* `CS`: `Int64`
    * To be removed in version 2
* `Pick`: `Int64`
* `OFA`: `Int64`
    * i.e., Outfield Assists
* `2B SB`: `Int64`
    * To be removed in version 2
* `3B SB`: `Int64`
    * To be removed in version 2
* `HP SB`: `Int64`
    * To be removed in version 2
* `2B CS`: `Int64`
    * To be removed in version 2
* `3B CS`: `Int64`
    * To be removed in version 2
* `HP CS`: `Int64`
    * To be removed in version 2
* `1B Pick`: `Int64`
* `2B Pick`: `Int64`
* `3B Pick`: `Int64`
* `1B OFA`: `Int64`
* `2B OFA`: `Int64`
* `3B OFA`: `Int64`
* `HP OFA`: `Int64`
* `2-Out RBI`: `Int64`
* `LOB`: `Int64`
    * Only available as team totals
* `RISP`: `string`
    * Only available as team totals
* `Game ID`: `string`
* `Player ID`: `string`
* `Team ID`: `string`
    * Missing for All-Star teams
* `Opponent Team ID`: `string`
    * Missing for All-Star teams

</details>

### `Game.pitching` and `GameSet.pitching`

<details>
<summary>See sort order</summary>

1. Input order in `GameSet()` (only for `GameSet.pitching`)
2. `Home/Away`: away -> home
3. Source order

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Position`: `string`
* `IP`: `Float64`
* `H`: `Int64`
* `R`: `Int64`
* `ER`: `Int64`
    * Team totals missing in All-Star Games
* `BB`: `Int64`
* `SO`: `Int64`
* `HR`: `Int64`
* `ERA`: `Float64`
    * For team totals, this is the team's ERA in the game
    * For players, this is their ERA in games of the same type, as of the conclusion of the game
* `BF`: `Int64`
* `Pit`: `Int64`
* `Str`: `Int64`
* `Ctct`: `Int64`
* `StS`: `Int64`
* `StL`: `Int64`
* `GB`: `Int64`
* `FB`: `Int64`
* `LD`: `Int64`
* `Unk`: `Int64`
* `GSc`: `Int64`
* `IR`: `Int64`
* `IS`: `Int64`
* `WPA`: `Float64`
* `aLI`: `Float64`
* `cWPA`: `Float64`
* `acLI`: `Float64`
* `RE24`: `Float64`
* `W`: `Int64`
* `L`: `Int64`
* `GS`: `Int64`
* `GF`: `Int64`
* `CG`: `Int64`
* `SHO`: `Int64`
* `SV`: `Int64`
* `BS`: `Int64`
* `Holds`: `Int64`
* `Balks`: `Int64`
* `WP`: `Int64`
* `HBP`: `Int64`
* `IBB`: `Int64`
* `NH`: `Int64`
    * i.e., No-Hitters
    * Missing unless `add_no_hitters` is used
* `PG`: `Int64`
    * i.e., Perfect Games
    * Missing unless `add_no_hitters` is used
* `CNH`: `Int64`
    * i.e., Combined No-Hitters
    * Missing unless `add_no_hitters` is used
* `Game ID`: `string`
* `Player ID`: `string`
* `Team ID`: `string`
    * Missing for All-Star teams
* `Opponent Team ID`: `string`
    * Missing for All-Star teams

</details>

### `Game.fielding` and `GameSet.fielding`

* If a player illegally returns to a game after being substituted out, their stats are combined into
  their first row, and their second row is omitted

<details>
<summary>See sort order</summary>

1. Input order in `GameSet()` (only for `GameSet.fielding`)
2. `Home/Away`: away -> home
3. Source order (batting table)

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Position`: `string`
* `PO`: `Int64`
* `A`: `Int64`
* `E`: `Int64`
* `DP`: `Int64`
* `TP`: `Int64`
* `PB`: `Int64`
* `SB (C)`: `Int64`
    * SB for catchers
* `CS (C)`: `Int64`
    * CS for catchers
* `SB (P)`: `Int64`
    * SB for pitchers
* `CS (P)`: `Int64`
    * CS for pitchers
* `Pick`: `Int64`
* `OFA`: `Int64`
    * i.e., Outfield Assists
* `2B SB (C)`: `Int64`
    * 2B SB for catchers
* `3B SB (C)`: `Int64`
    * 3B SB for catchers
* `HP SB (C)`: `Int64`
    * HP SB for catchers
* `2B CS (C)`: `Int64`
    * 2B CS for catchers
* `3B CS (C)`: `Int64`
    * 3B CS for catchers
* `HP CS (C)`: `Int64`
    * HP CS for catchers
* `2B SB (P)`: `Int64`
    * 2B SB for pitchers
* `3B SB (P)`: `Int64`
    * 3B SB for pitchers
* `HP SB (P)`: `Int64`
    * HP SB for pitchers
* `2B CS (P)`: `Int64`
    * 2B CS for pitchers
* `3B CS (P)`: `Int64`
    * 3B CS for pitchers
* `HP CS (P)`: `Int64`
    * HP CS for pitchers
* `1B Pick`: `Int64`
* `2B Pick`: `Int64`
* `3B Pick`: `Int64`
* `1B OFA`: `Int64`
* `2B OFA`: `Int64`
* `3B OFA`: `Int64`
* `HP OFA`: `Int64`
* `Game ID`: `string`
* `Player ID`: `string`
* `Team ID`: `string`
    * Missing for All-Star teams
* `Opponent Team ID`: `string`
    * Missing for All-Star teams

</details>

### `Game.team_info` and `GameSet.team_info`

<details>
<summary>See sort order</summary>

1. Input order in `GameSet()` (only for `GameSet.team_info`)
2. `Team ID`: alphabetic

</details>

<details>
<summary>See columns and dtypes</summary>

* `Team`: `string`
* `Score`: `Int64`
* `Record`: `string`
    * As of the conclusion of the game
* `Result`: `string`
* `Home/Away`: `string`
* `Game ID`: `string`
* `Team ID`: `string`
    * Missing for All-Star teams
* `Previous Game ID`: `string`
* `Next Game ID`: `string`

</details>

### `Game.ump_info` and `GameSet.ump_info`

<details>
<summary>See sort order</summary>

1. Input order in `GameSet()` (only for `GameSet.ump_info`)
2. `Position`: HP -> 1B -> 2B -> 3B -> LF -> RF

</details>

<details>
<summary>See columns and dtypes</summary>

* `Umpire`: `string`
* `Position`: `string`
* `Game ID`: `string`

</details>

### `Player.info` and `PlayerSet.info`

<details>
<summary>See sort order</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.info`)

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player ID`: `string`
* `Player`: `string`
* `Batting Hand`: `string`
* `Throwing Hand`: `string`
* `Height (in.)`: `Int64`
* `Weight (lbs.)`: `Int64`
* `Birth Date`: `string`
    * Incomplete dates are excluded
* `Birth City`: `string`
* `Birth State/Province`: `string`
* `Birth Country`: `string`
* `Death Date`: `string`
    * Incomplete dates are excluded
* `Age At Death`: `string`
* `Age At Death (Days)`: `Int64`
* `Death City`: `string`
* `Death State/Province`: `string`
* `Death Country`: `string`
* `Draft Team`: `string`
* `Draft Franchise`: `string`
* `Draft Round`: `Int64`
* `Draft Pick`: `Int64`
* `Draft Year`: `Int64`
* `Draft Type`: `string`
* `High Schools`: `string`
    * Semicolon-delimited list
* `Schools`: `string`
    * Semicolon-delimited list
* `Debut`: `string`
    * Incomplete dates are excluded
* `Debut Age`: `string`
* `Debut Age (Days)`: `Int64`
* `Debut Rank`: `Int64`
* `Last Game`: `string`
    * Incomplete dates are excluded
* `Last Game Age`: `string`
* `Last Game Age (Days)`: `Int64`
* `HOF Year`: `Int64`
* `HOF Type`: `string`
* `HOF%`: `Float64`
* `Exceeded Rookie Limits`: `Int64`
* `Full Name`: `string`
* `bWAR`: `Float64`
* `Years Played`: `Int64`
* `Teams Played For`: `Int64`
* `Most Teams in a Year`: `Int64`
* `Debut Game ID`: `string`
* `Last Game ID`: `string`

</details>

### `Player.bling` and `PlayerSet.bling`

<details>
<summary>See sort order</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.bling`)
2. `Season`: alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Season`: `string`
* `AS`: `Int64`
* `SS`: `Int64`
* `GG`: `Int64`
* `MVP`: `Int64`
* `MVP Finish`: `Int64`
* `CYA`: `Int64`
* `CYA Finish`: `Int64`
* `ROY`: `Int64`
* `ROY Finish`: `Int64`
* `WS Wins`: `Int64`
* `WS MVP`: `Int64`
* `LCS MVP`: `Int64`
* `ASG MVP`: `Int64`
* `HR Derby Champ`: `Int64`
* `Platinum Glove`: `Int64`
* `Rivera`: `Int64`
* `Hoffman`: `Int64`
* `Clemente`: `Int64`
* `BA Title`: `Int64`
* `ERA Title`: `Int64`
* `Triple Crown`: `Int64`
* `TSN POY`: `Int64`
* `Wilson ODP`: `Int64`
* `Rolaids`: `Int64`
* `Manager of the Year`: `Int64`
* `Player ID`: `string`

</details>

### `Player.batting` and `PlayerSet.batting`

<details>
<summary>See sort order</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.batting`)
2. `Game Type`: regular season -> postseason
3. Source order

</details>

<details>
<summary>See columns and dtypes</summary>

* `Season`: `string`
* `Age`: `string`
    * Missing on career totals and 162 game avg
* `Team`: `string`
* `League`: `string`
* `Batting bWAR`: `Float64`
* `G`: `Int64`
* `PA`: `Int64`
* `AB`: `Int64`
* `R`: `Int64`
* `H`: `Int64`
* `2B`: `Int64`
* `3B`: `Int64`
* `HR`: `Int64`
* `RBI`: `Int64`
* `SB`: `Int64`
* `CS`: `Int64`
* `BB`: `Int64`
* `SO`: `Int64`
* `BA`: `Float64`
* `OBP`: `Float64`
* `SLG`: `Float64`
* `OPS`: `Float64`
* `OPS+`: `Int64`
* `rOBA`: `Float64`
* `Rbat+`: `Int64`
* `TB`: `Int64`
* `GIDP`: `Int64`
* `HBP`: `Int64`
* `SH`: `Int64`
* `SF`: `Int64`
* `IBB`: `Int64`
* `Pos`: `string`
* `Rbat`: `Int64`
* `Rbaser`: `Int64`
* `Rdp`: `Int64`
* `Rfield`: `Int64`
* `Rpos`: `Int64`
* `RAA`: `Int64`
* `WAA`: `Float64`
* `Rrep`: `Int64`
* `RAR`: `Int64`
* `waaWL%`: `Float64`
* `162WL%`: `Float64`
* `oWAR`: `Float64`
* `dWAR`: `Float64`
* `oRAR`: `Int64`
* `BAbip`: `Float64`
* `ISO`: `Float64`
* `HR%`: `Float64`
* `SO%`: `Float64`
* `BB%`: `Float64`
* `EV`: `Float64`
* `HardH%`: `Float64`
* `LD%`: `Float64`
* `GB%`: `Float64`
* `FB%`: `Float64`
* `GB/FB`: `Float64`
* `Pull%`: `Float64`
* `Cent%`: `Float64`
* `Oppo%`: `Float64`
* `WPA`: `Float64`
* `cWPA`: `Float64`
* `RE24`: `Float64`
* `RS%`: `Float64`
* `SB%`: `Float64`
* `XBT%`: `Float64`
* `Game Type`: `string`
* `Player ID`: `string`
* `Team ID`: `string`
    * Missing on career totals, 162 game avg, and multi-team/league season summaries

</details>

### `Player.pitching` and `PlayerSet.pitching`

<details>
<summary>See sort order</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.pitching`)
2. `Game Type`: regular season -> postseason
3. Source order

</details>

<details>
<summary>See columns and dtypes</summary>

* `Season`: `string`
* `Age`: `string`
    * Missing on career totals and 162 game avg
* `Team`: `string`
* `League`: `string`
* `Pitching bWAR`: `Float64`
* `W`: `Int64`
* `L`: `Int64`
* `W-L%`: `Float64`
* `ERA`: `Float64`
* `G`: `Int64`
* `GS`: `Int64`
* `GF`: `Int64`
* `CG`: `Int64`
* `SHO`: `Int64`
* `SV`: `Int64`
* `IP`: `Float64`
* `H`: `Int64`
* `R`: `Int64`
* `ER`: `Int64`
* `HR`: `Int64`
* `BB`: `Int64`
* `IBB`: `Int64`
* `SO`: `Int64`
* `HBP`: `Int64`
* `BK`: `Int64`
* `WP`: `Int64`
* `BF`: `Int64`
* `ERA+`: `Int64`
* `FIP`: `Float64`
* `WHIP`: `Float64`
* `H9`: `Float64`
* `HR9`: `Float64`
* `BB9`: `Float64`
* `SO9`: `Float64`
* `SO/BB`: `Float64`
* `RA9`: `Float64`
* `RA9opp`: `Float64`
* `RA9def`: `Float64`
* `RA9role`: `Float64`
* `RA9extras`: `Float64`
* `PPFp`: `Int64`
* `RA9avg`: `Float64`
* `RAA`: `Int64`
* `WAA`: `Float64`
* `gmLI`: `Float64`
* `WAAadj`: `Float64`
* `RAR`: `Int64`
* `waaWL%`: `Float64`
* `162WL%`: `Float64`
* `BA`: `Float64`
* `OBP`: `Float64`
* `SLG`: `Float64`
* `OPS`: `Float64`
* `BAbip`: `Float64`
* `HR%`: `Float64`
* `K%`: `Float64`
* `BB%`: `Float64`
* `EV`: `Float64`
* `HardH%`: `Float64`
* `LD%`: `Float64`
* `GB%`: `Float64`
* `FB%`: `Float64`
* `GB/FB`: `Float64`
* `WPA`: `Float64`
* `cWPA`: `Float64`
* `RE24`: `Float64`
* `NH`: `Int64`
    * i.e., No-Hitters
    * Missing unless `add_no_hitters` is used
    * Missing on league career totals and 162 game avg
* `PG`: `Int64`
    * i.e., Perfect Games
    * Missing unless `add_no_hitters` is used
    * Missing on league career totals and 162 game avg
* `CNH`: `Int64`
    * i.e., Combined No-Hitters
    * Missing unless `add_no_hitters` is used
    * Missing on league career totals and 162 game avg
* `Game Type`: `string`
* `Player ID`: `string`
* `Team ID`: `string`
    * Missing on career totals, 162 game avg, and multi-team/league season summaries

</details>

### `Player.fielding` and `PlayerSet.fielding`

<details>
<summary>See sort order</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.fielding`)
2. `Game Type`: regular season -> postseason
3. Source order

</details>

<details>
<summary>See columns and dtypes</summary>

* `Season`: `string`
* `Age`: `string`
    * Missing on career totals and 162 game avg
* `Team`: `string`
* `League`: `string`
* `Position`: `string`
* `G`: `Int64`
* `GS`: `Int64`
* `CG`: `Int64`
* `Inn`: `Float64`
* `Ch`: `Int64`
* `PO`: `Int64`
* `A`: `Int64`
* `E`: `Int64`
* `DP`: `Int64`
* `Fld%`: `Float64`
* `lgFld%`: `Float64`
* `Rtot`: `Int64`
* `Rtot/yr`: `Float64`
* `Rdrs`: `Int64`
* `Rdrs/yr`: `Float64`
* `RF/9`: `Float64`
* `lgRF9`: `Float64`
* `RF/G`: `Float64`
* `lgRFG`: `Float64`
* `PB`: `Int64`
* `WP`: `Int64`
* `SB`: `Int64`
* `CS`: `Int64`
* `CS%`: `Float64`
* `lgCS%`: `Float64`
* `Pick`: `Int64`
* `Game Type`: `string`
* `Player ID`: `string`
* `Team ID`: `string`
    * Missing on career totals, 162 game avg, and multi-team/league season summaries

</details>

### `Player.salaries` and `PlayerSet.salaries`

<details>
<summary>See sort order</summary>

1. Input order in `PlayerSet()` (only for `PlayerSet.salaries`)
2. Source order

</details>

<details>
<summary>See columns and dtypes</summary>

* `Year`: `string`
* `Age`: `string`
* `Team`: `string`
* `Salary`: `Int64`
* `Option Year`: `boolean`
* `Service Time`: `Float64`
* `Sources`: `string`
* `Notes/Other Sources`: `string`
* `Player ID`: `string`

</details>

### `Team.info` and `TeamSet.info`

<details>
<summary>See sort order</summary>

1. Input order in `TeamSet()` (only for `TeamSet.info`)

</details>

<details>
<summary>See columns and dtypes</summary>

* `Team ID`: `string`
* `Team`: `string`
* `Season`: `Int64`
* `Wins`: `Int64`
* `Losses`: `Int64`
* `Ties`: `Int64`
* `W-L%`: `Float64`
* `Division Finish`: `Int64`
* `Division`: `string`
* `Postseason Finish`: `string`
* `Managers`: `string`
    * Semicolon-delimited list
* `President`: `string`
* `General Manager`: `string`
* `Farm Director`: `string`
* `Scouting Director`: `string`
* `Venues`: `string`
    * Semicolon-delimited list
* `Attendance`: `Int64`
* `Attendance Rank`: `string`
* `Multi-Year Batting Park Factor`: `Int64`
* `Multi-Year Pitching Park Factor`: `Int64`
* `One-Year Batting Park Factor`: `Int64`
* `One-Year Pitching Park Factor`: `Int64`
* `Pythagorean Wins`: `Int64`
* `Pythagorean Losses`: `Int64`
* `Pythagorean W-L%`: `Float64`
* `Runs`: `Int64`
* `Runs Allowed`: `Int64`
* `Number of Players`: `Int64`
* `Number of Pitchers`: `Int64`
* `Overall Wins`: `Int64`
    * Only available for Negro League teams,
      includes [non-league games](https://www.baseball-reference.com/about/negro-leagues-data.shtml#nlb-game-types)
* `Overall Losses`: `Int64`
    * Only available for Negro League teams,
      includes [non-league games](https://www.baseball-reference.com/about/negro-leagues-data.shtml#nlb-game-types)
* `Overall Ties`: `Int64`
    * Only available for Negro League teams,
      includes [non-league games](https://www.baseball-reference.com/about/negro-leagues-data.shtml#nlb-game-types)
* `Overall W-L%`: `Float64`
    * Only available for Negro League teams,
      includes [non-league games](https://www.baseball-reference.com/about/negro-leagues-data.shtml#nlb-game-types)

</details>

### `Team.bling` and `TeamSet.bling`

<details>
<summary>See sort order</summary>

1. Input order in `TeamSet()` (only for `TeamSet.bling`)
2. `Player`: players -> team totals
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `AS`: `Int64`
* `GG`: `Int64`
* `SS`: `Int64`
* `MVP`: `Int64`
* `MVP Finish`: `Int64`
    * Team totals contain the number of vote getters on the team
* `CYA`: `Int64`
* `CYA Finish`: `Int64`
    * Team totals contain the number of vote getters on the team
* `ROY`: `Int64`
* `ROY Finish`: `Int64`
    * Team totals contain the number of vote getters on the team
* `WS MVP`: `Int64`
* `LCS MVP`: `Int64`
* `Team Gold Glove`: `Int64`
    * Only available as team totals
* `Pennant`: `Int64`
    * Only available as team totals
* `World Series`: `Int64`
    * Only available as team totals
* `Team ID`: `string`
* `Player ID`: `string`

</details>

### `Team.batting` and `TeamSet.batting`

<details>
<summary>See sort order</summary>

1. Input order in `TeamSet()` (only for `TeamSet.batting`)
2. `Game Type`: regular season -> postseason
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Age`: `string`
* `Position`: `string`
* `Batting bWAR`: `Float64`
* `G`: `Int64`
* `PA`: `Int64`
* `AB`: `Int64`
* `R`: `Int64`
* `H`: `Int64`
* `2B`: `Int64`
* `3B`: `Int64`
* `HR`: `Int64`
* `RBI`: `Int64`
* `SB`: `Int64`
* `CS`: `Int64`
* `BB`: `Int64`
* `SO`: `Int64`
* `BA`: `Float64`
* `OBP`: `Float64`
* `SLG`: `Float64`
* `OPS`: `Float64`
* `OPS+`: `Int64`
* `rOBA`: `Float64`
* `Rbat+`: `Int64`
* `TB`: `Int64`
* `GIDP`: `Int64`
* `HBP`: `Int64`
* `SH`: `Int64`
* `SF`: `Int64`
* `IBB`: `Int64`
* `Pos`: `string`
* `Rbat`: `Int64`
* `Rbaser`: `Int64`
* `Rdp`: `Int64`
* `Rfield`: `Int64`
* `Rpos`: `Int64`
* `RAA`: `Int64`
* `WAA`: `Float64`
* `Rrep`: `Int64`
* `RAR`: `Int64`
* `waaWL%`: `Float64`
* `162WL%`: `Float64`
* `oWAR`: `Float64`
* `dWAR`: `Float64`
* `oRAR`: `Int64`
* `Game Type`: `string`
* `Team ID`: `string`
* `Player ID`: `string`

</details>

### `Team.pitching` and `TeamSet.pitching`

<details>
<summary>See sort order</summary>

1. Input order in `TeamSet()` (only for `TeamSet.pitching`)
2. `Game Type`: regular season -> postseason
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Age`: `string`
* `Position`: `string`
* `Pitching bWAR`: `Float64`
* `W`: `Int64`
* `L`: `Int64`
* `W-L%`: `Float64`
* `ERA`: `Float64`
* `G`: `Int64`
* `GS`: `Int64`
* `GF`: `Int64`
* `CG`: `Int64`
* `SHO`: `Int64`
* `SV`: `Int64`
* `IP`: `Float64`
* `H`: `Int64`
* `R`: `Int64`
* `ER`: `Int64`
* `HR`: `Int64`
* `BB`: `Int64`
* `IBB`: `Int64`
* `SO`: `Int64`
* `HBP`: `Int64`
* `BK`: `Int64`
* `WP`: `Int64`
* `BF`: `Int64`
* `ERA+`: `Int64`
* `FIP`: `Float64`
* `WHIP`: `Float64`
* `H9`: `Float64`
* `HR9`: `Float64`
* `BB9`: `Float64`
* `SO9`: `Float64`
* `SO/BB`: `Float64`
* `RA9`: `Float64`
* `RA9opp`: `Float64`
* `RA9def`: `Float64`
* `RA9role`: `Float64`
* `RA9extras`: `Float64`
* `PPFp`: `Int64`
* `RA9avg`: `Float64`
* `RAA`: `Int64`
* `WAA`: `Float64`
* `gmLI`: `Float64`
* `WAAadj`: `Float64`
* `RAR`: `Int64`
* `waaWL%`: `Float64`
* `162WL%`: `Float64`
* `NH`: `Int64`
    * i.e., No-Hitters
    * Missing unless `add_no_hitters` is used
* `PG`: `Int64`
    * i.e., Perfect Games
    * Missing unless `add_no_hitters` is used
* `CNH`: `Int64`
    * i.e., Combined No-Hitters
    * Missing unless `add_no_hitters` is used
* `Game Type`: `string`
* `Team ID`: `string`
* `Player ID`: `string`

</details>

### `Team.fielding` and `TeamSet.fielding`

<details>
<summary>See sort order</summary>

1. Input order in `TeamSet()` (only for `TeamSet.fielding`)
2. `Game Type`: regular season -> postseason
3. `Player ID`: reverse alphabetical

</details>

<details>
<summary>See columns and dtypes</summary>

* `Player`: `string`
* `Age`: `string`
* `G`: `Int64`
* `GS`: `Int64`
* `CG`: `Int64`
* `Inn`: `Float64`
* `Ch`: `Int64`
* `PO`: `Int64`
* `A`: `Int64`
* `E`: `Int64`
* `DP`: `Int64`
* `Fld%`: `Float64`
* `Rtot`: `Int64`
* `Rtot/yr`: `Float64`
* `Rdrs`: `Int64`
* `Rdrs/yr`: `Float64`
* `RF/9`: `Float64`
* `lgRF9`: `Float64`
* `RF/G`: `Float64`
* `lgRFG`: `Float64`
* `PB`: `Int64`
* `WP`: `Int64`
* `SB`: `Int64`
* `CS`: `Int64`
* `CS%`: `Float64`
* `Pick`: `Int64`
* `Pos`: `string`
* `Game Type`: `string`
* `Team ID`: `string`
* `Player ID`: `string`

</details>
