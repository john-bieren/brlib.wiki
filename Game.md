Statistics and information from a game. Can be initialized by specifying `home_team`, `date`,
and `doubleheader`, and the associated page will be loaded automatically. Can also be
initialized with a previously loaded box score page. If neither of these sets of parameters are
given, an exception is raised.

## Parameters

* `home_team`: `str`, default `""`

    The home team's abbreviation (e.g. `"sea"`), or, if the game is an All-Star Game,
    `"allstar"`. Era adjustment is not used, and aliases are accepted. [Read more about team
    abbreviation handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling).

* `date`: `str`, default `""`

    The date of the game in YYYYMMDD format (e.g. `"20230830"`). Or, if the game is an All-Star
    Game, the year in YYYY format.

* `doubleheader`: `str`, default `""`

    The game's status as part of a doubleheader:
    * `"0"` if not part of a doubleheader.
    * `"1"` if first game of a doubleheader.
    * `"2"` if second game of a doubleheader.
    * `"3"` if third game of a tripleheader (i.e.
    [PIT192010023](https://www.baseball-reference.com/boxes/PIT/PIT192010023.shtml)).

    Or, if the game is an All-Star Game:
    * `"0"` if only ASG of the year.
    * `"1"` if first ASG of the year.
    * `"2"` if second ASG of the year.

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

    Whether to standardize venue name such that venues are identified by one name. If no value
    is passed, the value of `options.update_venue_names` is used.

## Attributes

* `id`: `str`

    The unique identifier for the game used in the URL (e.g. "SEA201805020").

* `name`: `str`

    The unique, pretty name of the game (e.g. "May 2, 2018, Oakland Athletics vs Seattle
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

    Contains the game's linescore, a box score fixture which displays the teams' run totals by
    inning, as well as their total runs, hits, and errors.

* `players`: `list[str]`

    A list of the players who appeared in the game. Can be an input to `get_players`.

* `teams`: `list[tuple[str, str]]`

    A list of the teams involved in the game. Can be an input to `get_teams`.

## Examples

Load a game:

```
>>> br.Game("SEA", "20190926", "0").name
'September 26, 2019, Oakland Athletics vs Seattle Mariners'
```

Load an All-Star Game:

```
>>> br.Game("allstar", "2024", "0").name
'2024 All-Star Game, July 16'
```

## Methods

* [`Game.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Game.add_no_hitters)
* [`Game.update_team_names`](https://github.com/john-bieren/brlib/wiki/Game.update_team_names)
* [`Game.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Game.update_venue_names)
