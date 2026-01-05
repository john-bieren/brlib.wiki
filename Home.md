> [!IMPORTANT]
> brlib is in beta, breaking changes are possible until the release of version 1.

## Directory

### Data Classes

Collections of statistics and information about their subject.

* [`Game`](https://github.com/john-bieren/brlib/wiki/Game)
    * [`Game.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Game.add_no_hitters)
    * [`Game.update_team_names`](https://github.com/john-bieren/brlib/wiki/Game.update_team_names)
    * [`Game.update_venue_name`](https://github.com/john-bieren/brlib/wiki/Game.update_venue_name)
* [`Player`](https://github.com/john-bieren/brlib/wiki/Player)
    * [`Player.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Player.add_no_hitters)
    * [`Player.update_team_name`](https://github.com/john-bieren/brlib/wiki/Player.update_team_name)
* [`Team`](https://github.com/john-bieren/brlib/wiki/Team)
    * [`Team.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Team.add_no_hitters)

### `get` Functions

Convert a list of inputs to the constructors of the above classes into a list of instances of the classes.

* [`get_games`](https://github.com/john-bieren/brlib/wiki/get_games)
* [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players)
* [`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams)

### `find` Functions

Find inputs to the `get` functions based on search parameters.

* [`find_asg`](https://github.com/john-bieren/brlib/wiki/find_asg)
* [`find_games`](https://github.com/john-bieren/brlib/wiki/find_games)
* [`find_teams`](https://github.com/john-bieren/brlib/wiki/find_teams)
* In most cases, the best way to find players of interest is to use the `players` attribute of a `Game` or `Team`. The `all_major_leaguers` function can also be used, but you must handle filtering of the results and conversion into a valid `get_players` input.

### Aggregated Classes

Aggregate data from multiple data class objects into a single object.

* [`Games`](https://github.com/john-bieren/brlib/wiki/Games)
    * [`Games.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Games.add_no_hitters)
    * [`Games.update_team_names`](https://github.com/john-bieren/brlib/wiki/Games.update_team_names)
    * [`Games.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Games.update_venue_names)
* [`Players`](https://github.com/john-bieren/brlib/wiki/Players)
    * [`Players.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Players.add_no_hitters)
    * [`Players.update_team_names`](https://github.com/john-bieren/brlib/wiki/Players.update_team_names)
* [`Teams`](https://github.com/john-bieren/brlib/wiki/Teams)
    * [`Teams.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Teams.add_no_hitters)

### Other Functions

* [`all_major_leaguers`](https://github.com/john-bieren/brlib/wiki/all_major_leaguers)

### [`options`](https://github.com/john-bieren/brlib/wiki/options)

* [`options.clear_cache`](https://github.com/john-bieren/brlib/wiki/options.clear_cache)
* [`options.clear_preferences`](https://github.com/john-bieren/brlib/wiki/options.clear_preferences)
* [`options.set_preference`](https://github.com/john-bieren/brlib/wiki/options.set_preference)

### Other

* [Team Abbreviation Handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling)

## Notes

* Between major versions, new DataFrame columns may be added between existing ones, so locating columns by index is risky.
* Unless otherwise noted, string arguments are case insensitive.
