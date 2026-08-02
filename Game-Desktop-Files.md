# [Game-Desktop-Files](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files)

**TinkerGame** creates/uses two different desktop files:

## Game Launcher Desktop Files:

The [Game Launcher](https://github.com/360900/tinkergame/wiki/Game-Launcher) *(yad)* takes a directory containing desktop files as an argument and lists all of them.
Those desktop files are [auto-generated Game Data](https://github.com/360900/tinkergame/wiki/Game-Data) using the *(big)* [Game Pictures](https://github.com/360900/tinkergame/wiki/Game-Pictures) in the `STLCFGDIR` and are therefore of little use for generic purposes.

## real Desktop Files:

**TinkerGame** searches the game icon hashname *(in [Appinfo](https://github.com/360900/tinkergame/wiki/Appinfo))*,
extracts/converts the corresponding [game icon](https://github.com/360900/tinkergame/wiki/Game-Icons) and creates an internally *(functional, but unused)* desktop file
in `STLIDFD` *(`~/.config/tinkergame/games/desktopfiles/` as [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID).desktop)*
- when starting a game
- via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line)

The desktop file can be created as
* internal, functional, but unused (see above) desktop file *(0)*
* Desktop file *(1)*
* Application Menu Item *(2)*
* 1+2 at once *(3)*

by
- setting `CREATEDESKTOPICON` in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) to the corresponding value
- appending the corresponding value to the createdesktopicon|cdi [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) option
  Example:
  `tinkergame cdi 780280 3`
  creates an internal desktop file, if not available and then creates a Desktop file and an Application Menu for "Summer Funland" (780280).
  If the [Metadata Support](https://github.com/360900/tinkergame/wiki/Metadata-Support) for a game exists and has a valid `GAMENAME`,
  the correct game title can be used instead of the [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID) as well.
  
  Alternatively `all` can be used instead of the [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID),
  which will create the corresponding [game icon](https://github.com/360900/tinkergame/wiki/Game-Icons) and desktopfile for every [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID) found`
  with the mode provided as the second argument *(not recommended as it is slow!)*
