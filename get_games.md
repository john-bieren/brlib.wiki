Returns a list of `Game` objects corresponding to the tuples in `game_list`, which mimic the `Game` initialization parameters. By default, a progress bar will appear in the terminal. You can change this behavior with [`options.pb_disable`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

* `game_list`: `list[tuple[str, str, str]]`

    A list of tuples containing `home_team`, `date`, and `doubleheader` arguments like those for a [`Game`](https://github.com/john-bieren/brlib/wiki/Game) object.

## Returns

`list[Game]`

## Examples

Gather some games of interest:

```
>>> br.get_games([("SEA", "20110624", "0"), ("SEA", "20230522", "0")])
[Game('SEA', '20110624', '0'), Game('SEA', '20230522', '0')]
```

Directly pass `find_games` results:

```
>>> fg = br.find_games("SEA", "2025", dates="1015-1031", home_away="HOME", game_type="POST")
>>> br.get_games(fg)
[Game('SEA', '20251015', '0'), Game('SEA', '20251016', '0'), Game('SEA', '20251017', '0')]
```
