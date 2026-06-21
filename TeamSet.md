The aggregated contents of multiple `Team` objects.

## Parameters

* `teams`: `list[Team]`

    The non-empty list of the Teams to aggregate.

## Attributes

* `info`: `pandas.DataFrame`

    Contains information about the teams, their results, and their personnel. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teaminfo-and-teamsetinfo)

* `bling`: `pandas.DataFrame`

    Contains the teams' accolades and those of their players. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teambling-and-teamsetbling)

* `batting`: `pandas.DataFrame`

    Contains the teams' batting and baserunning stats. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teambatting-and-teamsetbatting)

* `pitching`: `pandas.DataFrame`

    Contains the teams' pitching stats. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teampitching-and-teamsetpitching)

* `fielding`: `pandas.DataFrame`

    Contains the teams' fielding stats. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teamfielding-and-teamsetfielding)

* `records`: `pandas.DataFrame`

    Contains the teams' cumulative regular season records by franchise. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gamesetrecords-and-teamsetrecords)

* `players`: `list[str]`

    A list of the players who played for the teams. Can be an input to
    [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players).

## Examples

Aggregate a list of `Team` objects:

```
>>> t1 = br.Team("SEP1969")
>>> t2 = br.Team("MLA1901")
>>> br.TeamSet([t1, t2])
TeamSet(Team('SEP1969'), Team('MLA1901'))
```

Directly pass [`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams) results:

```
>>> tl = br.get_teams(["SEP1969", "MLA1901"])
>>> br.TeamSet(tl)
TeamSet(Team('SEP1969'), Team('MLA1901'))
```

## Methods

* [`TeamSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/TeamSet.add_no_hitters)
* [`TeamSet.update_team_names`](https://github.com/john-bieren/brlib/wiki/TeamSet.update_team_names)
* [`TeamSet.update_venue_names`](https://github.com/john-bieren/brlib/wiki/TeamSet.update_venue_names)
