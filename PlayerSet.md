The aggregated contents of multiple `Player` objects.

## Parameters

* `players`: `list[Player]`

    The non-empty list of the Players to aggregate.

## Attributes

* `info`: `pandas.DataFrame`

    Contains biographical information about the players. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerinfo-and-playersetinfo)

* `bling`: `pandas.DataFrame`

    Contains the players' career accolades as displayed by the banners in the upper right-hand
    corner of their pages. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerbling-and-playersetbling)

* `batting`: `pandas.DataFrame`

    Contains the players' batting and baserunning stats. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerbatting-and-playersetbatting)

* `pitching`: `pandas.DataFrame`

    Contains the players' pitching stats. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerpitching-and-playersetpitching)

* `fielding`: `pandas.DataFrame`

    Contains the players' fielding stats. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerfielding-and-playersetfielding)

* `salaries`: `pandas.DataFrame`

    Contains the players' salary information. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playersalaries-and-playersetsalaries)

* `teams`: `list[tuple[str, str]]`

    A list of the teams on which the players appeared. Can be an input to
    [`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams).

## Examples

Aggregate a list of `Player` objects:

```
>>> p1 = br.Player("lewisky01")
>>> p2 = br.Player("sanchsi01")
>>> br.PlayerSet([p1, p2])
PlayerSet(Player("lewisky01"), Player("sanchsi01"))
```

Directly pass [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players) results:

```
>>> pl = br.get_players(["lewisky01", "sanchsi01"])
>>> br.PlayerSet(pl)
PlayerSet(Player("lewisky01"), Player("sanchsi01"))
```

## Methods

* [`PlayerSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/PlayerSet.add_no_hitters)
* [`PlayerSet.update_team_names`](https://github.com/john-bieren/brlib/wiki/PlayerSet.update_team_names)
