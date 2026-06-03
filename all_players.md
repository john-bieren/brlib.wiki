Returns a DataFrame of basic information about all players in major league history. [See
DataFrame info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info#all_players)

## Parameters

None

## Returns

`pandas.DataFrame`

## Examples

The output (as of 2025-26 offseason):

```
>>> br.all_players()
       Player ID           Player  Career Start  Career End  Active
0      aardsda01    David Aardsma          2004        2015   False
1      aaronha01      Henry Aaron          1954        1976   False
2      aaronto01     Tommie Aaron          1962        1971   False
3       aasedo01         Don Aase          1977        1990   False
4       abadan01        Andy Abad          2001        2006   False
...          ...              ...           ...         ...     ...
23610   zupofr01       Frank Zupo          1957        1961   False
23611  zuvelpa01     Paul Zuvella          1982        1991   False
23612  zuverge01  George Zuverink          1951        1959   False
23613  zwilldu01   Dutch Zwilling          1910        1916   False
23614   zychto01        Tony Zych          2015        2017   False

[23615 rows x 5 columns]
```

You can filter results and convert them into a
[`get_players`](https://github.com/john-bieren/brlib/wiki/get_players) input:

```
>>> ap = br.all_players()
>>> mask = ap["Player ID"].str.startswith("q")
>>> ap = ap.loc[mask]
>>> ap["Player ID"].values.tolist()
['quackke01', 'quallch01', 'quallji01', ...]
```
