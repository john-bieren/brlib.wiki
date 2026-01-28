Standardizes team names such that teams are identified by one name, excluding relocations.

## Parameters

None

## Returns

`None`

## Example

```
>>> t = br.Team("LAA", "2015")
>>> t.info["Team"]
0    Los Angeles Angels of Anaheim
Name: Team, dtype: object
>>> t.update_team_names()
>>> t.info["Team"]
0    Los Angeles Angels
Name: Team, dtype: object
```
