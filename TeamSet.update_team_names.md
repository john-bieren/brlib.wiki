Standardizes team names such that teams are identified by one name, excluding relocations.

## Parameters

None

## Returns

`None`

## Example

```
>>> t1 = br.Team("BRO", "1920")
>>> t2 = br.Team("NYY", "1920")
>>> ts = br.TeamSet([t1, t2])
>>> ts.info["Team"]
0     Brooklyn Robins
1    New York Yankees
Name: Team, dtype: object
>>> ts.update_team_names()
>>> ts.info["Team"]
0    Brooklyn Dodgers
1    New York Yankees
Name: Team, dtype: object
```
