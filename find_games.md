Returns a list of game IDs, which can be an input to
[`get_games`](https://github.com/john-bieren/brlib/wiki/get_games).

## Parameters

* `teams`: `str` or `list[str]`, default `"ALL"`

    A team abbreviation (e.g., `"SEA"`), `"ALL"`, or a list of team abbreviations to specify
    which teams' games should be found. Abbreviations are subject to era adjustment, and aliases
    are not accepted. [Read more about team abbreviation
    handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling).

* `seasons`: `str` or `list[str]`, default `"ALL"`

    A year, inclusive range of years (e.g., `"2017-2019"`), `"ALL"`, or a list of multiple such
    inputs which specify the seasons from which to find games.

* `opponents`: `str` or `list[str]`, default `"ALL"`

    A valid `teams` input specifying the opponents which `teams` must be facing in returned
    games.

* `dates`: `str` or `list[str]`, default `"ALL"`

    A string representing a date in MMDD format as a number (e.g., `"1005"` or `"704"`), an
    inclusive range of such numbers (e.g., `"927-1002"`), `"ALL"`, or a list of multiple such
    inputs which specify the dates from which games should be found.

* `home_away`: `str`, default `"ALL"`

    `"HOME"`, `"AWAY"`, or `"ALL"` to specify the role which `teams` should have in returned
    games.

* `game_type`: `str`, default `"ALL"`

    `"REG"`, `"POST"`, or `"ALL"` to specify whether to find regular season and/or postseason
    games.

## Returns

`list[str]`

## Examples

Find all games from a team's season:

```
>>> br.find_games("SEA", "2020")
['HOU202007240', 'HOU202007250', ...]
```

Find matchups between teams:

```
>>> br.find_games("SEA", "2019", "STL")
['SEA201907020', 'SEA201907030', 'SEA201907040']
```

Abbreviations can match multiple teams due to [era
adjustment](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling):

```
>>> br.find_games(teams="BAL", seasons="1915", dates="825", home_away="home")
['BAL191508251', 'BAL191508252', 'SLB191508250']
```
