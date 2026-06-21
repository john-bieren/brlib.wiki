Populates the no-hitter columns in the `Player.pitching` DataFrame, which are empty by
default (may require an additional request). You can change this behavior with
[`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None

## Returns

`None`

## Example

```
>>> p = br.Player("gilbety01")
>>> p.pitching[["Team", "Season", "NH", "PG", "CNH"]]
   Team         Season    NH    PG   CNH
0   ARI           2021  <NA>  <NA>  <NA>
1   ARI           2022  <NA>  <NA>  <NA>
2   ARI           2023  <NA>  <NA>  <NA>
3   PHI           2024  <NA>  <NA>  <NA>
4   CHW           2025  <NA>  <NA>  <NA>
5   CHW           2026  <NA>  <NA>  <NA>
6   NaN  Career Totals  <NA>  <NA>  <NA>
7   NaN   162 Game Avg  <NA>  <NA>  <NA>
8   ARI  Career Totals  <NA>  <NA>  <NA>
9   CHW  Career Totals  <NA>  <NA>  <NA>
10  PHI  Career Totals  <NA>  <NA>  <NA>
11  NaN  Career Totals  <NA>  <NA>  <NA>
12  NaN  Career Totals  <NA>  <NA>  <NA>
>>> p.add_no_hitters()
>>> p.pitching[["Team", "Season", "NH", "PG", "CNH"]]
   Team         Season    NH    PG   CNH
0   ARI           2021     1     0     0
1   ARI           2022     0     0     0
2   ARI           2023     0     0     0
3   PHI           2024     0     0     0
4   CHW           2025     0     0     0
5   CHW           2026     0     0     0
6   NaN  Career Totals     1     0     0
7   NaN   162 Game Avg  <NA>  <NA>  <NA>
8   ARI  Career Totals     1     0     0
9   CHW  Career Totals     0     0     0
10  PHI  Career Totals     0     0     0
11  NaN  Career Totals  <NA>  <NA>  <NA>
12  NaN  Career Totals  <NA>  <NA>  <NA>
```
