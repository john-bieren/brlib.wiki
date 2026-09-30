Statistics and information from a game. Can be initialized with a `game_id` argument, or
with a `page` argument. If neither of these arguments is given, an exception is raised.

## Parameters

* `game_id`: `str`, default `""`

    The unique identifier found in the URL of the game's page (e.g.,
    `"SEA201704160"` or `"2001-allstar-game"`). [Read more about game ID
    structure](https://github.com/john-bieren/brlib/wiki/Game-ID-Structure).

* `page`: `curl_cffi.requests.Response`, default `curl_cffi.requests.Response()`

    A previously loaded box score page.

* `add_no_hitters`: `bool` or `None`, default `None`

    Whether to populate the no-hitter columns in the `Game.pitching` DataFrame, which are empty
    by default (may require an additional request). If no value is passed, the value of
    `options.add_no_hitters` is used.

* `update_team_names`: `bool` or `None`, default `None`

    Whether to standardize team names such that teams are identified by one name, excluding
    relocations. If no value is passed, the value of `options.update_team_names` is used.

* `update_venue_names`: `bool` or `None`, default `None`

    Whether to standardize the venue name such that venues are identified by one name. If no
    value is passed, the value of `options.update_venue_names` is used.

* `validate_ids`: `bool` or `None`, default `None`

    Whether to validate the `game_id` input, if applicable. If no value is passed, the value of
    `options.validate_ids` is used.

## Attributes

* `id`: `str`

    The unique identifier for the game used in the URL (e.g., "SEA201805020").

* `name`: `str`

    The unique, pretty name of the game (e.g., "May 2, 2018, Oakland Athletics vs Seattle
    Mariners").

* `info`: `pandas.DataFrame`

    Contains information about the game and its circumstances. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gameinfo-and-gamesetinfo)

* `batting`: `pandas.DataFrame`

    Contains batting and baserunning stats from the batting tables and the information beneath
    them. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gamebatting-and-gamesetbatting)

* `pitching`: `pandas.DataFrame`

    Contains pitching stats from the pitching tables and the information beneath them. [See
    DataFrame info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gamepitching-and-gamesetpitching)

* `fielding`: `pandas.DataFrame`

    Contains fielding stats from the batting tables and the information beneath them. [See
    DataFrame info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gamefielding-and-gamesetfielding)

* `team_info`: `pandas.DataFrame`

    Contains information about the teams involved in the game. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gameteam_info-and-gamesetteam_info)

* `ump_info`: `pandas.DataFrame`

    Contains the names and positions of the game's umpires. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gameump_info-and-gamesetump_info)

* `linescore`: `pandas.DataFrame`

    Contains the game's linescore, a box score fixture that displays the teams' run totals by
    inning, as well as their total runs, hits, and errors. [See DataFrame
    info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#gamelinescore)

* `players`: `list[str]`

    A list of the IDs of the players who appeared in the game. Can be an input to
    [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players).

* `teams`: `list[str]`

    A list of the IDs of the teams involved in the game. Can be an input to
    [`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams).

## Examples

Load a game:

```
>>> br.Game("SEA201909260").name
'September 26, 2019, Oakland Athletics vs Seattle Mariners'
```

Load an All-Star Game:

```
>>> br.Game("2024-allstar-game").name
'2024 All-Star Game, July 16'
```

## Methods

* [`Game.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Game.add_no_hitters)
* [`Game.update_team_names`](https://github.com/john-bieren/brlib/wiki/Game.update_team_names)
* [`Game.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Game.update_venue_names)
