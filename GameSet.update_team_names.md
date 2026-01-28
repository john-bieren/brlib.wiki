Standardizes team names such that teams are identified by one name, excluding relocations.

## Parameters

None

## Returns

`None`

## Example

```
>>> g1 = br.Game("KC1", "19550824", "0")
>>> g2 = br.Game("TBA", "20050828", "0")
>>> gs = br.GameSet([g1, g2])
>>> gs.info[["Away Team", "Home Team"]]
                       Away Team              Home Team
0           Washington Nationals  Kansas City Athletics
1  Los Angeles Angels of Anaheim   Tampa Bay Devil Rays
>>> gs.update_team_names()
>>> gs.info[["Away Team", "Home Team"]]
                          Away Team              Home Team
0  Washington Nationals (1901-1960)  Kansas City Athletics
1                Los Angeles Angels         Tampa Bay Rays
```
