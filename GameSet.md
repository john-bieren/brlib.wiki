The aggregated contents of multiple `Game` objects.

## Parameters

* `games`: `list[Game]`

    The list of the games to aggregate.

## Attributes

* `info`: `pandas.DataFrame`

    Contains information about the games and their circumstances.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Game.info-and-GameSet.info)

* `batting`: `pandas.DataFrame`

    Contains batting and baserunning stats from the batting tables and the information beneath them.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Game.batting-and-GameSet.batting)

* `pitching`: `pandas.DataFrame`

    Contains pitching stats from the pitching tables and the information beneath them.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Game.pitching-and-GameSet.pitching)

* `fielding`: `pandas.DataFrame`

    Contains fielding stats from the batting tables and the information beneath them.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Game.fielding-and-GameSet.fielding)

* `team_info`: `pandas.DataFrame`

    Contains information about the teams involved in the games.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Game.team_info-and-GameSet.team_info)

* `ump_info`: `pandas.DataFrame`

    Contains the names and positions of the games' umpires.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Game.ump_info-and-GameSet.ump_info)

* `records`: `pandas.DataFrame`

    Contains team records in the games by franchise.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#GameSet.records-and-TeamSet.records)

* `players`: `list[str]`

    A list of the players who appeared in the games. Can be an input to `get_players`.

* `teams`: `list[tuple[str, str]]`

    A list of the teams involved in the games. Can be an input to `get_teams`.

## Examples

Aggregate a list of `Game` objects:

```
>>> g1 = br.Game("SEA", "20180930", "0")                                          
>>> g2 = br.Game("SEA", "20190929", "0")
>>> br.GameSet([g1, g2])                
GameSet(Game('SEA', '20180930', '0'), Game('SEA', '20190929', '0'))
```

Directly pass `get_games` results:

```
>>> gl = br.get_games([("SEA", "20180930", "0"), ("SEA", "20190929", "0")])              
>>> br.GameSet(gl)
GameSet(Game('SEA', '20180930', '0'), Game('SEA', '20190929', '0'))
```

## Methods

* [`GameSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/GameSet.add_no_hitters)
* [`GameSet.update_team_names`](https://github.com/john-bieren/brlib/wiki/GameSet.update_team_names)
* [`GameSet.update_venue_names`](https://github.com/john-bieren/brlib/wiki/GameSet.update_venue_names)
