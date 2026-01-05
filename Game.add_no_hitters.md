Populates the no-hitter columns in the `Game.pitching` DataFrame, which are empty by default (may require an additional request). You can change this behavior with [`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None.

## Returns

`None`

## Example

```
>>> g = br.Game("TOR", "20180508", "0")
>>> g.pitching[["Player", "Team", "NH", "PG", "CNH"]]
           Player               Team  NH  PG  CNH
0    James Paxton   Seattle Mariners NaN NaN  NaN
1     Team Totals   Seattle Mariners NaN NaN  NaN
2  Marcus Stroman  Toronto Blue Jays NaN NaN  NaN
3       Tim Mayza  Toronto Blue Jays NaN NaN  NaN
4   Jake Petricka  Toronto Blue Jays NaN NaN  NaN
5      Aaron Loup  Toronto Blue Jays NaN NaN  NaN
6     John Axford  Toronto Blue Jays NaN NaN  NaN
7     Team Totals  Toronto Blue Jays NaN NaN  NaN
>>> g.add_no_hitters()
>>> g.pitching[["Player", "Team", "NH", "PG", "CNH"]]
           Player               Team   NH   PG  CNH
0    James Paxton   Seattle Mariners  1.0  0.0  0.0
1     Team Totals   Seattle Mariners  1.0  0.0  0.0
2  Marcus Stroman  Toronto Blue Jays  0.0  0.0  0.0
3       Tim Mayza  Toronto Blue Jays  0.0  0.0  0.0
4   Jake Petricka  Toronto Blue Jays  0.0  0.0  0.0
5      Aaron Loup  Toronto Blue Jays  0.0  0.0  0.0
6     John Axford  Toronto Blue Jays  0.0  0.0  0.0
7     Team Totals  Toronto Blue Jays  0.0  0.0  0.0
```
