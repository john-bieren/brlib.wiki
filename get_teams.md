Returns a list of `Team` objects corresponding to the team IDs in `team_list`. By default, a
progress bar will appear in the terminal. You can change this behavior with
[`options.pb_disable`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

* `team_list`: `list[str]`

    A list of team IDs.

* `add_no_hitters`: `bool` or `None`, default `None`

    Whether to populate the no-hitter columns in the `Team.pitching` DataFrames, which are empty
    by default (may require an additional request). If no value is passed, the value of
    `options.add_no_hitters` is used.

* `update_team_names`: `bool` or `None`, default `None`

    Whether to standardize team names such that teams are identified by one name, excluding
    relocations. If no value is passed, the value of `options.update_team_names` is used.

* `update_venue_names`: `bool` or `None`, default `None`

    Whether to standardize venue names such that venues are identified by one name. If no value
    is passed, the value of `options.update_venue_names` is used.

* `ignore_errors`: `bool`, default `True`

    Whether to suppress any raised exceptions. If `True`, teams that raise an exception will be
    omitted from the returned list. If the exception is caused by the [rate
    limit](https://www.sports-reference.com/429.html) being exceeded, the list is returned
    as-is.

* `validate_ids`: `bool` or `None`, default `None`

    Whether to validate the team ids in `team_list`. If no value is passed, the value of
    `options.validate_ids` is used.

## Returns

`list[Team]`

## Examples

Gather some teams of interest:

```
>>> br.get_teams(["HOU2019", "SEA2021", "WSN2022"])
[Team('HOU2019'), Team('SEA2021'), Team('WSN2022')]
```

Directly pass `find_teams` results or `teams` attributes:

```
>>> ft = br.find_teams(["SEA", "TBR"], ["2008", "2010"])
>>> br.get_teams(ft)
[Team('SEA2008'), Team('TBR2008'), Team('SEA2010'), Team('TBR2010')]
```
