Populates the no-hitter columns in the `Players.pitching` DataFrame, which are empty by default (may require an additional request). You can change this behavior with [`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None.

## Returns

`None`

## Example

```
>>> p = br.Player("gilbety01")
>>> p.pitching[["Team", "Season", "NH", "PG", "CNH"]]
    Team         Season  NH  PG  CNH
0    ARI           2021 NaN NaN  NaN
1    ARI           2022 NaN NaN  NaN
2    ARI           2023 NaN NaN  NaN
3    PHI           2024 NaN NaN  NaN
4    CHW           2025 NaN NaN  NaN
5   None  Career Totals NaN NaN  NaN
6   None   162 Game Avg NaN NaN  NaN
7    ARI  Career Totals NaN NaN  NaN
8    CHW  Career Totals NaN NaN  NaN
9    PHI  Career Totals NaN NaN  NaN
10  None  Career Totals NaN NaN  NaN
11  None  Career Totals NaN NaN  NaN
>>> p.add_no_hitters()
>>> p.pitching[["Team", "Season", "NH", "PG", "CNH"]]
    Team         Season   NH   PG  CNH
0    ARI           2021  1.0  0.0  0.0
1    ARI           2022  0.0  0.0  0.0
2    ARI           2023  0.0  0.0  0.0
3    PHI           2024  0.0  0.0  0.0
4    CHW           2025  0.0  0.0  0.0
5   None  Career Totals  1.0  0.0  0.0
6   None   162 Game Avg  NaN  NaN  NaN
7    ARI  Career Totals  1.0  0.0  0.0
8    CHW  Career Totals  0.0  0.0  0.0
9    PHI  Career Totals  0.0  0.0  0.0
10  None  Career Totals  NaN  NaN  NaN
11  None  Career Totals  NaN  NaN  NaN
```
