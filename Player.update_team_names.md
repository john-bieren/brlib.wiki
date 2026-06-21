Standardizes the team name in `Player.info["Draft Team"]` such that teams are identified by
one name, excluding relocations. `Player.salaries["Team"]` is not updated.

## Parameters

None

## Returns

`None`

## Example

```
>>> p = br.Player("beckejo02")
>>> p.info["Draft Team"]
0    Florida Marlins
Name: Draft Team, dtype: string
>>> p.update_team_names()
>>> p.info["Draft Team"]
0    Miami Marlins
Name: Draft Team, dtype: string
```
