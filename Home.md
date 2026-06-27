A library for collecting baseball statistics from [Baseball
Reference](https://www.baseball-reference.com).

## API Reference

### Core Classes

Objects representing individual games, players, and teams, with attributes containing statistics and
metadata.

* [`Game`](https://github.com/john-bieren/brlib/wiki/Game)
    * [`Game.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Game.add_no_hitters)
    * [`Game.update_team_names`](https://github.com/john-bieren/brlib/wiki/Game.update_team_names)
    * [`Game.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Game.update_venue_names)
* [`Player`](https://github.com/john-bieren/brlib/wiki/Player)
    * [`Player.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Player.add_no_hitters)
    * [`Player.update_team_names`](https://github.com/john-bieren/brlib/wiki/Player.update_team_names)
* [`Team`](https://github.com/john-bieren/brlib/wiki/Team)
    * [`Team.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/Team.add_no_hitters)
    * [`Team.update_team_names`](https://github.com/john-bieren/brlib/wiki/Team.update_team_names)
    * [`Team.update_venue_names`](https://github.com/john-bieren/brlib/wiki/Team.update_venue_names)

### `find` Functions

Search helpers that return IDs matching your criteria, which can then be passed to `get` functions
to load class instances.

* [`find_asg`](https://github.com/john-bieren/brlib/wiki/find_asg)
* [`find_games`](https://github.com/john-bieren/brlib/wiki/find_games)
* [`find_teams`](https://github.com/john-bieren/brlib/wiki/find_teams)
* In most cases, the best way to find players of interest is to use the `players` attribute of a
  `Game` or `Team`. The `all_players` function can also be used, though it does not handle filtering
  of the results or conversion into a valid `get_players` input.

### `get` Functions

Utilities for converting lists of IDs into class instances.

* [`get_games`](https://github.com/john-bieren/brlib/wiki/get_games)
* [`get_players`](https://github.com/john-bieren/brlib/wiki/get_players)
* [`get_teams`](https://github.com/john-bieren/brlib/wiki/get_teams)

### Collection Classes

Container objects for combining many class instances into one interface, simplifying analysis across
larger samples.

* [`GameSet`](https://github.com/john-bieren/brlib/wiki/GameSet)
    * [`GameSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/GameSet.add_no_hitters)
    * [`GameSet.update_team_names`](https://github.com/john-bieren/brlib/wiki/GameSet.update_team_names)
    * [`GameSet.update_venue_names`](https://github.com/john-bieren/brlib/wiki/GameSet.update_venue_names)
* [`PlayerSet`](https://github.com/john-bieren/brlib/wiki/PlayerSet)
    * [`PlayerSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/PlayerSet.add_no_hitters)
    * [`PlayerSet.update_team_names`](https://github.com/john-bieren/brlib/wiki/PlayerSet.update_team_names)
* [`TeamSet`](https://github.com/john-bieren/brlib/wiki/TeamSet)
    * [`TeamSet.add_no_hitters`](https://github.com/john-bieren/brlib/wiki/TeamSet.add_no_hitters)
    * [`TeamSet.update_team_names`](https://github.com/john-bieren/brlib/wiki/TeamSet.update_team_names)
    * [`TeamSet.update_venue_names`](https://github.com/john-bieren/brlib/wiki/TeamSet.update_venue_names)

### Other Functions

* [`all_players`](https://github.com/john-bieren/brlib/wiki/all_players)

### [`options`](https://github.com/john-bieren/brlib/wiki/options)

* [`options.clear_cache`](https://github.com/john-bieren/brlib/wiki/options.clear_cache)
* [`options.clear_preferences`](https://github.com/john-bieren/brlib/wiki/options.clear_preferences)
* [`options.set_preference`](https://github.com/john-bieren/brlib/wiki/options.set_preference)

### More Info

* [DataFrames Info](https://github.com/john-bieren/brlib/wiki/DataFrames-Info)
* [Game ID Structure](https://github.com/john-bieren/brlib/wiki/Game-ID-Structure)
* [Known Baseball Reference Issues](https://github.com/john-bieren/brlib/wiki/Known-Baseball-Reference-Issues)
* [Team Abbreviation Handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling)
