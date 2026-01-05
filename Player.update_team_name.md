Standardizes team name in `Player.info["Draft Team"]` such that teams are identified by one name, excluding relocations.

## Parameters

None.

## Returns

`None`

## Example

```
>>> p = br.Player("beckejo02")
>>> p.info["Draft Team"]
0    Florida Marlins
Name: Draft Team, dtype: object
>>> p.update_team_name()
>>> p.info["Draft Team"]
0    Miami Marlins
Name: Draft Team, dtype: object
```
