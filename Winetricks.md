# [Winetricks](https://github.com/360900/tinkergame/wiki/Winetricks)

*(Project Page: [Winetricks](https://wiki.winehq.org/Winetricks))*

*(in [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) and [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config))*
GUI:
Set `RUN_WINETRICKS` to 1 to start the winetricks GUI before game launch.

Silent winetricks installation:
- `WINETRICKSPAKS`: install all packages in WINETRICKSPAKS silently with winetricks

Set `DLWINETRICKS` to 1 to download and automatically update winetricks instead of using/depending on the system-wide installation.

## Protontricks
The "Install Windows components" row in the Fix problems tab of the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu) opens the [Protontricks](https://github.com/Matoking/protontricks) GUI for the game's prefix, using the Proton version selected for the game. Without Protontricks installed, the TinkerGame Winetricks GUI below opens instead.
From the command line: `tinkergame wine components <appid>`.

For dotnet installation problems see [DotNet](https://github.com/360900/tinkergame/wiki/DotNet)

## Category and Proton selection
A nice winetricks configuration GUI, where packages and the Proton version can be selected, can also be opened directly from the main settings menu:

![winetricks configuration GUI](https://github.com/frostworx/repo-assets/blob/master/pics/winetricks-gui1.jpg)

Following options are available:
By default, the [Proton](https://github.com/360900/tinkergame/wiki/Proton)/[Wine](https://github.com/360900/tinkergame/wiki/Wine) used for installing packages into the [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) is the same one the game currently uses.
The GUI offers the option to override the "winetricks" version via a dropdown menu.
If the optional "Save winetricks proton" box is checked, the selected override will be used automatically by default _(in this GUI)_ to `INSTALL` additional packages later
_(so the user doesn't have to remember which version was used before and doesn't have to set it again)_.

Choose from the "Winetricks category" dropdown menu which _(winetricks internal category)_ packages should be opened in the [Package selection](#Package-selection) by clicking the `SELECT` button.
All packages selected for Installation will be listed under "Currently selected packages".

The menu can be exited by using the `DONE` button. If any selected packages were not installed yet, they will be installed before the next game launch.
Using the `INSTALL` button, it is possible to install all selected packages at once, so they will not be installed before the next game launch but rather right away.

## Package selection
The package selection GUI looks more or less like the original winetricks counterpart.

![winetricks configuration GUI](https://github.com/frostworx/repo-assets/blob/master/pics/winetricks-gui2.jpg)

