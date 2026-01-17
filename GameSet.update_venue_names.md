Standardizes venue names such that venues are identified by one name.

## Parameters

None.

## Returns

`None`

## Example

```
>>> g1 = br.Game("SEA", "20180401", "0")
>>> g2 = br.Game("TBA", "20050828", "0")
>>> gs = br.GameSet([g1, g2])
>>> gs.info["Venue"]
0       Safeco Field
1    Tropicana Field
Name: Venue, dtype: object
>>> gs.update_venue_names()
>>> gs.info["Venue"]
0      T-Mobile Park
1    Tropicana Field
Name: Venue, dtype: object
```
