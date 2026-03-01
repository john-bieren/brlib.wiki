A game's ID is a unique identifier which can be found in the URL of the game's page (e.g.
[`"TOR202511010"`](https://www.baseball-reference.com/boxes/TOR/TOR202511010.shtml)). The form of
IDs is different for All-Star Games (e.g.
[`"2023-allstar-game"`](https://www.baseball-reference.com/allstar/2023-allstar-game.shtml)).

For non-All-Star Games, the ID consists of:

1. The home team's abbreviation (e.g. `"SEA"`). Era adjustment is not used, and aliases are
   accepted. [Read more about team abbreviation
   handling](https://github.com/john-bieren/brlib/wiki/Team-Abbreviation-Handling).

2. The date of the game in YYYYMMDD format (e.g. `"20230830"`).

3. The game's status as part of a doubleheader:
    * 0 if not part of a doubleheader.
    * 1 if first game of a doubleheader.
    * 2 if second game of a doubleheader.
    * 3 [if third game of a
      tripleheader](https://www.baseball-reference.com/boxes/PIT/PIT192010023.shtml).

For All-Star Games, the ID is `"YYYY-allstar-game"`, where "YYYY" is the year of the game. If there
were multiple All-Star Games held in a given year, then the ID is `"YYYY-allstar-game-#"`, where "#"
is 1 or 2.
