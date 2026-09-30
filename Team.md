Statistics and information from a team. Can be initialized with a `team_id` argument, or
with a `page` argument. If neither of these arguments is given, an exception is raised.

## Parameters

* `team_id`: `str`, default `""`

    The unique identifier found in the URL of the team's page. It consists of the team's
    abbreviation and the year in YYYY format (e.g., `"SEA2022"`). Era adjustment
    is not used, and aliases are not accepted. [Read more about team abbreviation
    handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling).

* `page`: `curl_cffi.requests.Response`, default `curl_cffi.requests.Response()`

    A previously loaded team page.

* `add_no_hitters`: `bool` or `None`, default `None`

    Whether to populate the no-hitter columns in the `Team.pitching` DataFrame, which are empty
    by default (may require an additional request). If no value is passed, the value of
    `options.add_no_hitters` is used.

* `update_team_names`: `bool` or `None`, default `None`

    Whether to standardize team names such that teams are identified by one name, excluding
    relocations. If no value is passed, the value of `options.update_team_names` is used.

* `update_venue_names`: `bool` or `None`, default `None`

    Whether to standardize the venue name such that venues are identified by one name. If no
    value is passed, the value of `options.update_venue_names` is used.

* `validate_ids`: `bool` or `None`, default `None`

    Whether to validate the `team_id` input, if applicable. If no value is passed, the value of
    `options.validate_ids` is used.

## Attributes

* `id`: `str`

    The unique identifier for the team made up of its abbreviation and season (e.g.,
    `"SEA2017"`).

* `name`: `str`

    The team's name (e.g., `"2017 Seattle Mariners"`).

* `info`: `pandas.DataFrame`

    Contains information about the team, its results, and its personnel. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teaminfo-and-teamsetinfo)

* `bling`: `pandas.DataFrame`

    Contains the team's accolades and those of its players. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teambling-and-teamsetbling)

* `batting`: `pandas.DataFrame`

    Contains the team's batting and baserunning stats from the two batting tables. [See
    DataFrame info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teambatting-and-teamsetbatting)

* `pitching`: `pandas.DataFrame`

    Contains the team's pitching stats from the two pitching tables. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teampitching-and-teamsetpitching)

* `fielding`: `pandas.DataFrame`

    Contains the team's fielding stats from the standard fielding table. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#teamfielding-and-teamsetfielding)

* `players`: `list[str]`

    A list of the players who played for the team. Can be an input to
    [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players).

## Example

Load a team:

```
>>> br.Team("SDP2022").name
'2022 San Diego Padres'
```

## Methods

* [`Team.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Team.add_no_hitters)
* [`Team.update_team_names`](https://github.com/john-bieren/brlib/wiki/Team.update_team_names)
* [`Team.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Team.update_venue_names)
