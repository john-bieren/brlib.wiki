Populates the no-hitter columns in the `Teams.pitching` DataFrame, which are empty by default (may require an additional request). You can change this behavior with [`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None.

## Returns

`None`

## Example

```
>>> t = br.Team("BOS", "1904")
>>> t.pitching[["Player", "NH", "PG", "CNH"]]
            Player  NH  PG  CNH
0         Cy Young NaN NaN  NaN
1    George Winter NaN NaN  NaN
2  Jesse Tannehill NaN NaN  NaN
3   Norwood Gibson NaN NaN  NaN
4     Bill Dinneen NaN NaN  NaN
5      Team Totals NaN NaN  NaN
>>> t.add_no_hitters()
>>> t.pitching[["Player", "NH", "PG", "CNH"]]
            Player   NH   PG  CNH
0         Cy Young  1.0  1.0  0.0
1    George Winter  0.0  0.0  0.0
2  Jesse Tannehill  1.0  0.0  0.0
3   Norwood Gibson  0.0  0.0  0.0
4     Bill Dinneen  0.0  0.0  0.0
5      Team Totals  2.0  1.0  0.0
```
