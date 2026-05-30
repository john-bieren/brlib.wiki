Statistics and information from a player. Can be initialized with a `player_id` argument, or
with a `page` argument. If neither of these arguments is given, an exception is raised.

## Parameters

* `player_id`: `str`, default `""`

    The unique identifier found in the URL of the player's page. It consists of the
    first 5 letters of the player's last name followed by the first two letters of their first
    name and two digits to distinguish between otherwise identical IDs (e.g., `"brownse01"`).

* `page`: `curl_cffi.requests.Response`, default `curl_cffi.requests.Response()`

    A previously loaded player page.

* `add_no_hitters`: `bool` or `None`, default `None`

    Whether to populate the no-hitter columns in the `Player.pitching` DataFrame, which are
    empty by default (may require an additional request). If no value is passed, the value of
    `options.add_no_hitters` is used.

* `update_team_names`: `bool` or `None`, default `None`

    Whether to standardize the team name in `Player.info["Draft Team"]` such that teams are
    identified by one name, excluding relocations. If no value is passed, the value of
    `options.update_team_names` is used. `Player.salaries["Team"]` is not updated.

## Attributes

* `id`: `str`

    The unique identifier for the player used in the URL (e.g., `"vogelda01"`).

* `name`: `str`

    The player's name (e.g., `"Daniel Vogelbach"`).

* `info`: `pandas.DataFrame`

    Contains biographical information about the player. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerinfo-and-playersetinfo)

* `bling`: `pandas.DataFrame`

    Contains the player's career accolades as displayed by the banners in the upper right-hand
    corner of their page. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerbling-and-playersetbling)

* `batting`: `pandas.DataFrame`

    Contains the player's batting and baserunning stats from the three batting tables. [See
    DataFrame info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerbatting-and-playersetbatting)

* `pitching`: `pandas.DataFrame`

    Contains the player's pitching stats from the three pitching tables. [See
    DataFrame info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerpitching-and-playersetpitching)

* `fielding`: `pandas.DataFrame`

    Contains the player's fielding stats from the standard fielding table. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playerfielding-and-playersetfielding)

* `salaries`: `pandas.DataFrame`

    Contains the player's salary information from the salaries table. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#playersalaries-and-playersetsalaries)

* `relatives`: `dict[str: list[str]]`

    The player's relationships with other major-leaguers. The keys are relationships, and
    the values list the relatives' player IDs. These values can be inputs to
    [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players).

* `teams`: `list[str]`

    A list of the IDs of the teams on which the player appeared. Can be an input to
    [`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams).

## Example

Load a player:

```
>>> br.Player("whiteev01").name
'Evan White'
```

## Methods

* [`Player.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Player.add_no_hitters)
* [`Player.update_team_names`](https://github.com/john-bieren/brlib/wiki/Player.update_team_names)
