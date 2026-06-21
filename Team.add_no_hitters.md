Populates the no-hitter columns in the `Team.pitching` DataFrame, which are empty by default
(may require an additional request). You can change this behavior with
[`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None

## Returns

`None`

## Example

```
>>> t = br.Team("BOS1904")
>>> t.pitching[["Player", "NH", "PG", "CNH"]]
            Player    NH    PG   CNH
0         Cy Young  <NA>  <NA>  <NA>
1    George Winter  <NA>  <NA>  <NA>
2  Jesse Tannehill  <NA>  <NA>  <NA>
3   Norwood Gibson  <NA>  <NA>  <NA>
4     Bill Dinneen  <NA>  <NA>  <NA>
5      Team Totals  <NA>  <NA>  <NA>
>>> t.add_no_hitters()
>>> t.pitching[["Player", "NH", "PG", "CNH"]]
            Player  NH  PG  CNH
0         Cy Young   1   1    0
1    George Winter   0   0    0
2  Jesse Tannehill   1   0    0
3   Norwood Gibson   0   0    0
4     Bill Dinneen   0   0    0
5      Team Totals   2   1    0
```
