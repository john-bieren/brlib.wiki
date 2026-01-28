The aggregated contents of multiple `Team` objects.

## Parameters

* `teams`: `list[Team]`

    The list of the teams to aggregate.

## Attributes

* `info`: `pandas.DataFrame`

    Contains information about the teams, their results, and their personnel.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Team.info-and-TeamSet.info)

* `batting`: `pandas.DataFrame`

    Contains the teams' batting and baserunning stats.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Team.batting-and-TeamSet.batting)

* `pitching`: `pandas.DataFrame`

    Contains the teams' pitching stats.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Team.pitching-and-TeamSet.pitching)

* `fielding`: `pandas.DataFrame`

    Contains the teams' fielding stats.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#Team.fielding-and-TeamSet.fielding)

* `records`: `pandas.DataFrame`

    Contains the teams' regular season records by franchise.
    [See columns](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#GameSet.records-and-TeamSet.records)

* `players`: `list[str]`

    A list of the players who played for the teams. Can be an input to `get_players`.

## Examples

Aggregate a list of `Team` objects:

```
>>> t1 = br.Team("SEP", "1969")
>>> t2 = br.Team("MLA", "1901")
>>> br.TeamSet([t1, t2])
TeamSet(Team('SEP', '1969'), Team('MLA', '1901'))
```

Directly pass `get_teams` results:

```
>>> tl = br.get_teams([("SEP", "1969"), ("MLA", "1901")])
>>> br.TeamSet(tl)
TeamSet(Team('SEP', '1969'), Team('MLA', '1901'))
```

## Methods

* [`TeamSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/TeamSet.add_no_hitters)
