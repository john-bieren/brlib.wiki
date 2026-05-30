Returns a list of All-Star Game IDs which can be an input to
[`get_games`](https://github.com/john-bieren/brlib/wiki/get_games).

## Parameters

* `seasons`: `str` or `list[str]`, default `"ALL"`

    A year, inclusive range of years (e.g., `"2017-2019"`), `"ALL"`, or a list of multiple such
    inputs which specify the seasons from which to find All-Star Games.

## Returns

`list[str]`

## Examples

Seasons which did not have All-Star Games are taken into account:

```
>>> br.find_asg("2019-2022")
['2019-allstar-game', '2021-allstar-game', '2022-allstar-game']
```

Seasons with two All-Star Games are also accounted for:

```
>>> br.find_asg("1962")
['1962-allstar-game-1', '1962-allstar-game-2']
```
