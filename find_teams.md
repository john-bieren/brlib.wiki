Returns a list of team IDs, which can be an input to
[`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams).

## Parameters

* `teams`: `str` or `list[str]`, default `"ALL"`

    A team abbreviation (e.g., `"SEA"`), segregation-era league identifier (i.e. `"BML"` for
    Black major league teams or `"WML"` for White major league teams), `"ALL"`, or a list of
    multiple such inputs to specify which teams should be found. Abbreviations are
    subject to era adjustment, and aliases are not accepted. [Read more about team abbreviation
    handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling).

* `seasons`: `str` or `list[str]`, default `"ALL"`

    A year, inclusive range of years (e.g., `"2017-2019"`), `"ALL"`, or a list of multiple such
    inputs which specify the years from which to find teams.

## Returns

`list[str]`

## Examples

Find teams from a range of seasons without worrying about abbreviation changes:

```
>>> br.find_teams("OAK", "2022-2025")
['OAK2022', 'OAK2023', 'OAK2024', 'ATH2025']
```

Survey entire seasons:

```
>>> br.find_teams("BML", "1948")
['BBB1948', 'BEG1948', 'CAG1948', 'CBE1948', ...]
```

Abbreviations can match multiple teams due to [era
adjustment](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling):

```
>>> br.find_teams("BAL", "1914")
['SLB1914', 'BAL1914']
```
