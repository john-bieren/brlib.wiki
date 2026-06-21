Populates the no-hitter columns in the `TeamSet.pitching` DataFrame, which are empty by
default (may require an additional request). You can change this behavior with
[`options.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/options).

## Parameters

None

## Returns

`None`

## Example

```
>>> t1 = br.Team("BOS1917")
>>> t2 = br.Team("PRO1883")
>>> ts = br.TeamSet([t1, t2])
>>> ts.pitching[["Player", "NH", "PG", "CNH"]]
               Player    NH    PG   CNH
0      Weldon Wyckoff  <NA>  <NA>  <NA>
1         Ernie Shore  <NA>  <NA>  <NA>
2           Babe Ruth  <NA>  <NA>  <NA>
3        Herb Pennock  <NA>  <NA>  <NA>
4           Carl Mays  <NA>  <NA>  <NA>
5       Dutch Leonard  <NA>  <NA>  <NA>
6       Sad Sam Jones  <NA>  <NA>  <NA>
7         Rube Foster  <NA>  <NA>  <NA>
8          Lore Bader  <NA>  <NA>  <NA>
9         Team Totals  <NA>  <NA>  <NA>
10    Charlie Sweeney  <NA>  <NA>  <NA>
11       Lee Richmond  <NA>  <NA>  <NA>
12  Old Hoss Radbourn  <NA>  <NA>  <NA>
13        Team Totals  <NA>  <NA>  <NA>
>>> ts.add_no_hitters()
>>> ts.pitching[["Player", "NH", "PG", "CNH"]]
               Player  NH  PG  CNH
0      Weldon Wyckoff   0   0    0
1         Ernie Shore   0   0    1
2           Babe Ruth   0   0    1
3        Herb Pennock   0   0    0
4           Carl Mays   0   0    0
5       Dutch Leonard   0   0    0
6       Sad Sam Jones   0   0    0
7         Rube Foster   0   0    0
8          Lore Bader   0   0    0
9         Team Totals   0   0    1
10    Charlie Sweeney   0   0    0
11       Lee Richmond   0   0    0
12  Old Hoss Radbourn   1   0    0
13        Team Totals   1   0    0
```
