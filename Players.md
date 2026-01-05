Aggregation of multiple `Player` objects.

## Parameters

* `players`: `list[Player]`

    The list of the players to aggregate.

## Attributes

* `info`: `pandas.DataFrame`

    Contains biographical information about the players.

* `bling`: `pandas.DataFrame`

    Contains the players' career accolades as displayed by the banners in the upper right-hand corner of their pages.

* `batting`: `pandas.DataFrame`

    Contains the players' batting and baserunning stats.

* `pitching`: `pandas.DataFrame`

    Contains the players' pitching stats.

* `fielding`: `pandas.DataFrame`

    Contains the players' fielding stats.

* `teams`: `list[tuple[str, str]]`

    A list of the teams on which the players appeared. Can be an input to `get_teams`.

## Examples

Aggregate a list of `Player` objects:

```
>>> p1 = br.Player("lewisky01")
>>> p2 = br.Player("sanchsi01")
>>> br.Players([p1, p2])
Players(Player(lewisky01), Player(sanchsi01))
```

Directly pass `get_players` results:

```
>>> pl = br.get_players(["lewisky01", "sanchsi01"])
>>> br.Players(pl)      
Players(Player(lewisky01), Player(sanchsi01))
```

## Methods

* [`Players.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Players.add_no_hitters)
* [`Players.update_team_names`](https://github.com/john-bieren/brlib/wiki/Players.update_team_names)
