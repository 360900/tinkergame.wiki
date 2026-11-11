# [Game Launcher](https://github.com/360900/tinkergame/wiki/Game-Launcher)

**TinkerGame** comes with a small Game Launcher that starts selected games using Steam's `-applaunch` parameter.
The Launcher has several modes, which can be selected via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) *(see the GAME section of `tinkergame help`)*:
- Without additional command line parameters, the Game Launcher starts with all installed games
- Optionally, the launcher can:

 - show only the installed games in a given Steam Collection
 - open a small menu with all available Steam Collections
 - open the last played game as 'menu'
 - automatically create/download required data for all installed games before opening the launcher with all installed games
 - recreate the already auto-generated category menus *(can be combined with the automatic mode)*
 - list all found valid Steam Collections *(when given any invalid parameter)*

The contents of the corresponding categories are auto-generated on the fly *(in `/dev/shm/`)* using [Game Pictures](https://github.com/360900/tinkergame/wiki/Game-Pictures) and [Game-Desktop-Files](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files).
With the automatic mode above, both [Game Pictures](https://github.com/360900/tinkergame/wiki/Game-Pictures) and [Game-Desktop-Files](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files) are auto-generated or downloaded if missing.

![tinkergame Game Launcher](https://github.com/frostworx/repo-assets/blob/master/pics/stl-gamelauncher.jpg)
