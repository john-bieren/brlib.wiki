Populates the no-hitter columns in the `Game.pitching` DataFrame, which are empty by default
(may require an additional request). You can change this behavior with
[`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None

## Returns

`None`

## Example

```
>>> g = br.Game("TOR201805080")
>>> g.pitching[["Player", "Team ID", "NH", "PG", "CNH"]]
           Player  Team ID    NH    PG   CNH
0    James Paxton  SEA2018  <NA>  <NA>  <NA>
1     Team Totals  SEA2018  <NA>  <NA>  <NA>
2  Marcus Stroman  TOR2018  <NA>  <NA>  <NA>
3       Tim Mayza  TOR2018  <NA>  <NA>  <NA>
4   Jake Petricka  TOR2018  <NA>  <NA>  <NA>
5      Aaron Loup  TOR2018  <NA>  <NA>  <NA>
6     John Axford  TOR2018  <NA>  <NA>  <NA>
7     Team Totals  TOR2018  <NA>  <NA>  <NA>
>>> g.add_no_hitters()
>>> g.pitching[["Player", "Team ID", "NH", "PG", "CNH"]]
           Player  Team ID  NH  PG  CNH
0    James Paxton  SEA2018   1   0    0
1     Team Totals  SEA2018   1   0    0
2  Marcus Stroman  TOR2018   0   0    0
3       Tim Mayza  TOR2018   0   0    0
4   Jake Petricka  TOR2018   0   0    0
5      Aaron Loup  TOR2018   0   0    0
6     John Axford  TOR2018   0   0    0
7     Team Totals  TOR2018   0   0    0
```
