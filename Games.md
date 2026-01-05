Aggregation of multiple `Game` objects.

## Parameters

* `games`: `list[Game]`

    The list of the games to aggregate.

## Attributes

* `info`: `pandas.DataFrame`

    Contains information about the games and their circumstances.

* `batting`: `pandas.DataFrame`

    Contains batting and baserunning stats from the batting tables and the information beneath them.

* `pitching`: `pandas.DataFrame`

    Contains pitching stats from the pitching tables and the information beneath them.

* `fielding`: `pandas.DataFrame`

    Contains fielding stats from the batting tables and the information beneath them.

* `team_info`: `pandas.DataFrame`

    Contains information about the teams involved in the games.

* `ump_info`: `pandas.DataFrame`

    Contains the names and positions of the games' umpires.

* `records`: `pandas.DataFrame`

    Contains team records in the games by franchise.

* `players`: `list[str]`

    A list of the players who appeared in the games. Can be an input to `get_players`.

* `teams`: `list[tuple[str, str]]`

    A list of the teams involved in the games. Can be an input to `get_teams`.

## Examples

Aggregate a list of `Game` objects:

```
>>> g1 = br.Game("SEA", "20180930", "0")                                          
>>> g2 = br.Game("SEA", "20190929", "0")
>>> br.Games([g1, g2])                
Games(Game('SEA', '20180930', '0'), Game('SEA', '20190929', '0'))
```

Directly pass `get_games` results:

```
>>> gl = br.get_games([("SEA", "20180930", "0"), ("SEA", "20190929", "0")])              
>>> br.Games(gl)
Games(Game('SEA', '20180930', '0'), Game('SEA', '20190929', '0'))
```

## Methods

* [`Games.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Games.add_no_hitters)
* [`Games.update_team_names`](https://github.com/john-bieren/brlib/wiki/Games.update_team_names)
* [`Games.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Games.update_venue_names)
