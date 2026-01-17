Populates the no-hitter columns in the `PlayerSet.pitching` DataFrame, which are empty by default (may require an additional request). You can change this behavior with [`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None.

## Returns

`None`

## Example

```
>>> p1 = br.Player("coleta01")
>>> p2 = br.Player("penafe01")
>>> ps = br.PlayerSet([p1, p2])
>>> mask = ps.pitching["Season"].str.len() == 4
>>> ps.pitching.loc[mask, ["Player", "Season", "NH", "PG", "CNH"]]
         Player Season  NH  PG  CNH
0   Taylor Cole   2017 NaN NaN  NaN
1   Taylor Cole   2018 NaN NaN  NaN
2   Taylor Cole   2019 NaN NaN  NaN
7    Félix Peña   2016 NaN NaN  NaN
8    Félix Peña   2017 NaN NaN  NaN
9    Félix Peña   2018 NaN NaN  NaN
10   Félix Peña   2019 NaN NaN  NaN
11   Félix Peña   2020 NaN NaN  NaN
12   Félix Peña   2021 NaN NaN  NaN
>>> ps.add_no_hitters()
>>> ps.pitching.loc[mask, ["Player", "Season", "NH", "PG", "CNH"]]
         Player Season   NH   PG  CNH
0   Taylor Cole   2017  0.0  0.0  0.0
1   Taylor Cole   2018  0.0  0.0  0.0
2   Taylor Cole   2019  0.0  0.0  1.0
7    Félix Peña   2016  0.0  0.0  0.0
8    Félix Peña   2017  0.0  0.0  0.0
9    Félix Peña   2018  0.0  0.0  0.0
10   Félix Peña   2019  0.0  0.0  1.0
11   Félix Peña   2020  0.0  0.0  0.0
12   Félix Peña   2021  0.0  0.0  0.0
```
