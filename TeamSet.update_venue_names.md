Standardizes venue names such that venues are identified by one name.

## Parameters

None

## Returns

`None`

## Example

```
>>> t1 = br.Team("PHA1954")
>>> t2 = br.Team("SFG2017")
>>> ts = br.TeamSet([t1, t2])
>>> ts.info["Venues"]
0    Connie Mack Stadium
1              AT&T Park
Name: Venues, dtype: object
>>> ts.update_venue_names()
>>> ts.info["Venues"]
0     Shibe Park
1    Oracle Park
Name: Venues, dtype: object
```
