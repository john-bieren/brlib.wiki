## What are the Correct Abbreviations?

You can see each team's abbreviation on Baseball Reference
[here](https://www.baseball-reference.com/about/team_IDs.shtml).

## Era Adjustment

Era adjustment allows abbreviations which are associated with a franchise for part of its history to
refer to the franchise at any point during its history. This means that if you use `"KCA"` (for the
Kansas City Athletics) to refer to a team in 1950, when the Athletics were in Philadelphia under the
abbreviation `"PHA"`, your input will be interpreted as if it were `"PHA"`.

```
>>> br.find_teams("KCA", "1950")
['PHA1950']
```

This allows for one abbreviation to be given when referring to ranges of years in which multiple
abbreviations were used.

```
>>> br.find_teams("TBR", "2006-2009")
['TBD2006', 'TBD2007', 'TBR2008', 'TBR2009']
```

In rare cases, this behavior can result in one abbreviation referring to multiple teams. One such
case is `"BAL"` in 1914 and 1915, when the Federal League's Baltimore Terrapins have the
abbreviation `"BAL"`, but the St. Louis Browns, under the abbreviation `"SLB"`, are also active and
are part of the same franchise as the Baltimore Orioles, whose abbreviation is `"BAL"`. In these
cases, results are returned for both teams. For this reason, era adjustment is not used when inputs
must resolve to a single team.

```
>>> br.find_teams("BAL", "1915")
['SLB1915', 'BAL1915']
```

## Aliases

Some teams have different abbreviations in box score URLs than they do across the rest of the site.
These aliases are accepted as valid inputs by the `Game` constructor and `get_games`. This means
that the abbreviation which appears in a box score's URL will always work with these functions.
However, the rest of the library does not recognize aliases.

```
>>> br.Game("NYA201708270").name
'August 27, 2017, Seattle Mariners vs New York Yankees'
```

## All-Star Teams

All-Star teams have abbreviations (`"ALS"` and `"NLS"`) that appear in their team IDs in `Game`
attributes. These abbreviations are not accepted as valid in any other context, since All-Star teams
do not have pages to be represented by `Team` objects, and All-Star Games are found through
`find_asg`, which does not take abbreviations.
