Populates the no-hitter columns in the `GameSet.pitching` DataFrame, which are empty by
default (may require an additional request). You can change this behavior with
[`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None

## Returns

`None`

## Example

```
>>> g1 = br.Game("SEA201208150")
>>> g2 = br.Game("SEA201206080")
>>> gs = br.GameSet([g1, g2])
>>> gs.pitching[["Player", "Team ID", "NH", "PG", "CNH"]]
               Player  Team ID    NH    PG   CNH
0   Jeremy Hellickson  TBR2012  <NA>  <NA>  <NA>
1     Kyle Farnsworth  TBR2012  <NA>  <NA>  <NA>
2         Team Totals  TBR2012  <NA>  <NA>  <NA>
3     Félix Hernández  SEA2012  <NA>  <NA>  <NA>
4         Team Totals  SEA2012  <NA>  <NA>  <NA>
...               ...      ...   ...   ...   ...
11      Stephen Pryor  SEA2012  <NA>  <NA>  <NA>
12       Lucas Luetge  SEA2012  <NA>  <NA>  <NA>
13     Brandon League  SEA2012  <NA>  <NA>  <NA>
14     Tom Wilhelmsen  SEA2012  <NA>  <NA>  <NA>
15        Team Totals  SEA2012  <NA>  <NA>  <NA>
>>> gs.add_no_hitters()
>>> gs.pitching[["Player", "Team ID", "NH", "PG", "CNH"]]
               Player  Team ID  NH  PG  CNH
0   Jeremy Hellickson  TBR2012   0   0    0
1     Kyle Farnsworth  TBR2012   0   0    0
2         Team Totals  TBR2012   0   0    0
3     Félix Hernández  SEA2012   1   1    0
4         Team Totals  SEA2012   1   1    0
...               ...      ... ... ...  ...
11      Stephen Pryor  SEA2012   0   0    1
12       Lucas Luetge  SEA2012   0   0    1
13     Brandon League  SEA2012   0   0    1
14     Tom Wilhelmsen  SEA2012   0   0    1
15        Team Totals  SEA2012   0   0    1
```
