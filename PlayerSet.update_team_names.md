Standardizes team names in `PlayerSet.info["Draft Team"]` such that teams are identified by one name, excluding relocations.

## Parameters

None.

## Returns

`None`

## Example

```
>>> pl = br.get_players(["longoev01", "shielja02", "uptonbj01"])
>>> ps = br.PlayerSet(pl)
>>> ps.info["Draft Team"]
0    Tampa Bay Devil Rays
1    Tampa Bay Devil Rays
2    Tampa Bay Devil Rays
Name: Draft Team, dtype: object
>>> ps.update_team_names()
>>> ps.info["Draft Team"]
0    Tampa Bay Rays
1    Tampa Bay Rays
2    Tampa Bay Rays
Name: Draft Team, dtype: object
```
