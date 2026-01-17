Populates the no-hitter columns in the `GameSet.pitching` DataFrame, which are empty by default (may require an additional request). You can change this behavior with [`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None.

## Returns

`None`

## Example

```
>>> g1 = br.Game("SEA", "20120815", "0")
>>> g2 = br.Game("SEA", "20120608", "0")
>>> gs = br.GameSet([g1, g2])
>>> gs.pitching[["Player", "Team", "NH", "PG", "CNH"]]
               Player                 Team  NH  PG  CNH
0   Jeremy Hellickson       Tampa Bay Rays NaN NaN  NaN
1     Kyle Farnsworth       Tampa Bay Rays NaN NaN  NaN
2         Team Totals       Tampa Bay Rays NaN NaN  NaN
3     Félix Hernández     Seattle Mariners NaN NaN  NaN
4         Team Totals     Seattle Mariners NaN NaN  NaN
...               ...                  ... ... ...  ...
11      Stephen Pryor     Seattle Mariners NaN NaN  NaN
12       Lucas Luetge     Seattle Mariners NaN NaN  NaN
13     Brandon League     Seattle Mariners NaN NaN  NaN
14     Tom Wilhelmsen     Seattle Mariners NaN NaN  NaN
15        Team Totals     Seattle Mariners NaN NaN  NaN
>>> gs.add_no_hitters()
>>> gs.pitching[["Player", "Team", "NH", "PG", "CNH"]]
               Player                 Team   NH   PG  CNH
0   Jeremy Hellickson       Tampa Bay Rays  0.0  0.0  0.0
1     Kyle Farnsworth       Tampa Bay Rays  0.0  0.0  0.0
2         Team Totals       Tampa Bay Rays  0.0  0.0  0.0
3     Félix Hernández     Seattle Mariners  1.0  1.0  0.0
4         Team Totals     Seattle Mariners  1.0  1.0  0.0
...               ...                  ...  ...  ...  ...
11      Stephen Pryor     Seattle Mariners  0.0  0.0  1.0
12       Lucas Luetge     Seattle Mariners  0.0  0.0  1.0
13     Brandon League     Seattle Mariners  0.0  0.0  1.0
14     Tom Wilhelmsen     Seattle Mariners  0.0  0.0  1.0
15        Team Totals     Seattle Mariners  0.0  0.0  1.0
```
