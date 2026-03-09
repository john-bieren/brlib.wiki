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
               Player  Team ID  NH  PG  CNH
0   Jeremy Hellickson  TBR2012 NaN NaN  NaN
1     Kyle Farnsworth  TBR2012 NaN NaN  NaN
2         Team Totals  TBR2012 NaN NaN  NaN
3     Félix Hernández  SEA2012 NaN NaN  NaN
4         Team Totals  SEA2012 NaN NaN  NaN
...               ...      ... ... ...  ...
11      Stephen Pryor  SEA2012 NaN NaN  NaN
12       Lucas Luetge  SEA2012 NaN NaN  NaN
13     Brandon League  SEA2012 NaN NaN  NaN
14     Tom Wilhelmsen  SEA2012 NaN NaN  NaN
15        Team Totals  SEA2012 NaN NaN  NaN
>>> gs.add_no_hitters()
>>> gs.pitching[["Player", "Team ID", "NH", "PG", "CNH"]]
               Player  Team ID   NH   PG  CNH
0   Jeremy Hellickson  TBR2012  0.0  0.0  0.0
1     Kyle Farnsworth  TBR2012  0.0  0.0  0.0
2         Team Totals  TBR2012  0.0  0.0  0.0
3     Félix Hernández  SEA2012  1.0  1.0  0.0
4         Team Totals  SEA2012  1.0  1.0  0.0
...               ...      ...  ...  ...  ...
11      Stephen Pryor  SEA2012  0.0  0.0  1.0
12       Lucas Luetge  SEA2012  0.0  0.0  1.0
13     Brandon League  SEA2012  0.0  0.0  1.0
14     Tom Wilhelmsen  SEA2012  0.0  0.0  1.0
15        Team Totals  SEA2012  0.0  0.0  1.0
```
