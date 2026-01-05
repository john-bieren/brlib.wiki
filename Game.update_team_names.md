Standardizes team names such that teams are identified by one name, excluding relocations.

## Parameters

None.

## Returns

`None`

## Example

```
>>> g = br.Game("FLO", "19940729", "0")
>>> g.info[["Away Team", "Home Team"]]
        Away Team        Home Team
0  Montreal Expos  Florida Marlins
>>> g.update_team_names()
>>> g.info[["Away Team", "Home Team"]]
        Away Team      Home Team
0  Montreal Expos  Miami Marlins
```
