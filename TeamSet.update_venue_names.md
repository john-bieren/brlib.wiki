Standardizes venue names such that venues are identified by one name.

## Parameters

None

## Returns

`None`

## Example

```
>>> t1 = br.Team("PHA", "1954")
>>> t2 = br.Team("SFG", "2017")
>>> ts = br.TeamSet([t1, t2])
>>> ts.info["Venue"]
0    Connie Mack Stadium
1              AT&T Park
Name: Venue, dtype: object
>>> ts.update_venue_names()
>>> ts.info["Venue"]
0     Shibe Park
1    Oracle Park
Name: Venue, dtype: object
```
