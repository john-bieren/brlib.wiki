Standardizes team names such that teams are identified by one name, excluding relocations.

## Parameters

None.

## Returns

`None`

## Example

```
>>> g1 = br.Game("SEA", "20180401", "0")
>>> g2 = br.Game("TBA", "20050828", "0")
>>> gs = br.GameSet([g1, g2])
>>> gs.info[["Away Team", "Home Team"]]
                       Away Team             Home Team
0              Cleveland Indians      Seattle Mariners
1  Los Angeles Angels of Anaheim  Tampa Bay Devil Rays
>>> gs.update_team_names()
>>> gs.info[["Away Team", "Home Team"]]
             Away Team         Home Team
0  Cleveland Guardians  Seattle Mariners
1   Los Angeles Angels    Tampa Bay Rays
```
