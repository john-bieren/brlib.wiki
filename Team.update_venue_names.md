Standardizes the venue name such that venues are identified by one name.

## Parameters

None

## Returns

`None`

## Example

```
>>> t = br.Team("OAK2021")
>>> t.info["Venues"]
0    RingCentral Coliseum
Name: Venues, dtype: string
>>> t.update_venue_names()
>>> t.info["Venues"]
0    Oakland-Alameda County Coliseum
Name: Venues, dtype: string
```
