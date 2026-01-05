Standardizes venue name such that venues are identified by one name.

## Parameters

None.

## Returns

`None`

## Example

```
>>> g = br.Game("FLO", "19940729", "0")
>>> g.info["Venue"]
0    Joe Robbie Stadium
Name: Venue, dtype: object
>>> g.update_venue_name()
>>> g.info["Venue"]
0    Hard Rock Stadium
Name: Venue, dtype: object
```
