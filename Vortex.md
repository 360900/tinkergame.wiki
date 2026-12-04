# [Vortex](https://github.com/360900/tinkergame/wiki/Vortex)

- [github Project Page](https://github.com/Nexus-Mods/Vortex)
- [Nexusmods Page](https://www.nexusmods.com/about/vortex)

Vortex Mod Manager _(Vortex)_ is a mod manager for multiple games on [Nexus Mods](https://wiki.nexusmods.com).

**Side note**: **tinkergame** also has built-in support for [Mod-Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2), which does not support as many games but may work more reliably on Linux.

The current minimum recommended Proton version for Vortex is GE-Proton8-2. Make sure you follow Vortex's instructions to install .NET 6, and once installation completes, restart Vortex.

If .NET 6 fails to install, try uninstalling Vortex, enabling "Install Vortex with the Steam Linux Runtime" on the Global Menu, and re-installing Vortex.

Notes for Steam Deck users:
- **Do not** attempt to install Vortex from Steam Deck Game Mode, ever.
- Use TinkerGame-git for the most up-to-date Vortex fixes.

Note for Flatpak users: If you're using Steam Flatpak, you may need to use the `S` drive when choosing the staging folder path. See [#821 (comment)](https://github.com/sonic2kk/steamtinkerlaunch/issues/821#issuecomment-1581352783) for more details.

**Aside**: The information on this wiki page is probably mostly up to date, but it is due for a complete rewrite and reformat.

## Support
Support for Vortex is extremely limited to begin with (I do not use Vortex), and on Steam Deck support is essentially non-existent. If you need to mod, do it on your Linux PC and avoid modding with Vortex on Steam Deck. Use ModOrganizer 2 if possible, or manually mod (will probably work more reliably than Vortex).

If you are technically inclined, please feel free to step up and contribute some fixes for Vortex.

Opening issues related to problems when using Vortex will likely only be supported in a limited capacity and may be closed very quickly, unless they are quite specific on what the issue is and how to work around it, in which case the fix may be implemented in TinkerGame. In general, if you encounter an issue, it is recommended that you try to fix it yourself first, and then report how to implement that fix so that it can either be "automated" by TinkerGame, or simply documented.

## Features
Vortex is Windows only, but **tinkergame** tries to close this gap as best as possible
by seamlessly integrating it using [Wine](https://github.com/360900/tinkergame/wiki/Wine)/[Proton](https://github.com/360900/tinkergame/wiki/Proton) without any configuration required.

Vortex 1.8.0 and above require .NET 6, but Vortex can install it itself. On first run, if missing, Vortex will prompt you to install .NET 6. This unfortunately cannot be automated by TinkerGame currently, as there is not yet a way for TinkerGame to run Winetricks inside of the Steam Linux Runtime. It is required to install various Winetricks while running inside of the Steam Linux Runtime at least on SteamOS (see [#806](https://github.com/sonic2kk/steamtinkerlaunch/issues/806) for background).

- download of the latest stable version - Can configure using latest Pre-Release (or "Beta") from the Global Menu
- option on Global Menu to disable automatic updates by setting release channel to "No automatic updates"
    - This checkbox is **not** enabled by default
    - By default, Vortex will use either "Stable" or "Beta" depending on whether you installed the Stable or Beta version
    - If this checkbox is enabled and then disabled, Vortex will be set to "Stable" by default or "Beta" if Vortex Pre-Release is enabled
- installation into its own [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)/[Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata)
- automatically install the required .NET 6 - Requires an up-to-date Winetricks - Make sure you update Winetricks!
- the [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)/[Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) path can be configured in [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu)
- find all supported installed games from Steam
  - by autogenerating an own `libraryfolders.vdf` pointing to all real Steam Library Paths
  - by creating registry entries pointing to game dirs _(if required - most Bethesda games)_
- create and update symlinks for all found game config directories of all found games in the [SteamUser](https://github.com/360900/tinkergame/wiki/SteamUser) directory
- automatically add all found games into the Vortex settings and apply their download and staging folders
- create and update the nxm-protocol mime type for opening nxm directly with Vortex _(renaming it from [Mod-Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2) when found)_

## Installation

![Install Vortex GUI](https://github.com/frostworx/repo-assets/blob/master/pics/InstallVortexGui.jpg)

### Latest Stable
Vortex can be installed *(without starting it)* via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) _(see the MODS section of `tinkergame help`)_.

### Pre-Release
You can install the latest Vortex Pre-Release version by enabling the "Vortex Pre-Release" checkbox from the Global Menu. Be aware that, as always, **compatibility is not guaranteed**, but using Pre-Release versions may allow you to troubleshoot issues with upcoming Vortex versions under Wine. Feel free to open an issue with a warning/resolution steps if an upcoming Vortex version will not work under Wine, and document the reason why (something along the lines of [#792](https://github.com/sonic2kk/steamtinkerlaunch/issues/792)).

### Disabling Automatic Updates
TinkerGame has an option on the Global Menu to stop Vortex from automatically updating, by setting the release channel to "No Automatic Updates" **on each startup**. This means it will always override whatever version you select within Vortex; the TinkerGame option will always take priority. When this option is disabled, TinkerGame will fall back to using either the Stable or Beta channel, depending on whether you have the "Vortex Pre-Release" option enabled or not.

By default, Vortex will put you on a release channel for automatic updates. If you installed a stable release, it will default you to the "Stable" channel. If you installed a pre-release version, it will default you to the "Beta" channel. This means Vortex may, without warning, update you to the latest version. Vortex does this as older releases have an eventual cut-off from connecting to Vortex and may stop functioning. However, Vortex does offer the ability to opt out of automatic updates, by selecting the "No Automatic Updates" option, which is what the mentioned TinkerGame checkbox enforces.

When this option is selected, Vortex still gives you the option to manually search for updates, and then gives you the choice of explicitly installing that update. You can choose to ignore new versions.

**Note**: This option is a good choice for preserving compatibility, but keep in mind that **Vortex may cut this version off from support at any time**. It is recommended to try and update as soon as compatibility with Wine is confirmed.

### Custom Version
It is also possible to specify a Vortex version. You can do this by enabling the option on the Global Menu under Vortex Options, and then selecting/entering your desired version.

You can install a custom version from the commandline as well by passing a GitHub version tag when downloading, installing or starting Vortex _(see the MODS section of `tinkergame help`)_. You can see a list of Vortex versions on the [Vortex GitHub project page](https://github.com/Nexus-Mods/Vortex/tags). This will allow you to install an older version of Vortex, such as v1.7.X, but beware that installing older versions of Vortex may mean you have to manage the dependencies for this version yourself.

Custom versions will still follow Vortex's default of choosing either Stable or Beta release channels, so if you don't want Vortex to update your current version, be sure to **disable automatic Vortex updates**.

## Usage
When [starting Vortex](https://github.com/360900/tinkergame/wiki/Vortex#Starting-Vortex) via either available option and it is not installed yet, 
it is installed automatically and all automations mentioned above are applied automatically before it is started.

The Vortex version installed is the latest stable by default, but alternatively the `USEVORTEXPRERELEASE` flag
can be set in the [Global Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Global-Config) to use the latest pre-release instead.

Vortex is installed into its own [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) and required game directories are symlinked into it from the corresponding game [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)

The nxm-protocol mime type is automatically configured and updated for directly opening nxm with Vortex _(renaming that from [Mod-Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2) when found)_

## Quick Start
- Drag a supported game into a _(self-created)_ "Vortex" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections) and start the game _(using **tinkergame**, of course)_ 
- [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line): start Vortex directly _(see the MODS section of `tinkergame help`)_

### Vortex Configuration Options
Most of the Vortex options can either be configured via the "Launch Vortex mod manager" row in the Mods tab of the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu)
or from the Vortex [Category Menu](https://github.com/360900/tinkergame/wiki/Category-Menus).
This category menu supports [GUI-Columns](https://github.com/360900/tinkergame/wiki/Gui-Columns)!

![Vortex Category](https://github.com/frostworx/repo-assets/blob/master/pics/VortexCategory.jpg)

![Vortex Options](https://github.com/frostworx/repo-assets/blob/master/pics/VortexOptions.jpg)

##### Starting Vortex
Vortex can be used without any **tinkergame** configuration and will work out of the box with zero configuration. Should you encounter issues, it is recommended to check for Wine compatibility issues and to use the most recent version of GE-Proton that you can.

There are multiple different ways to start Vortex:

### Start Vortex using Steam Collection
Just create a "Vortex" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections) and add your *(Vortex compatible)* game to it, then start the game normally.
Vortex will start, with the selected game preconfigured and ready to mod.
When you exit Vortex the selected game will start normally *(with your mods)*.

### Start Vortex using commandline:
see [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line)

### Enable Vortex in the config:
Enable `USEVORTEX` in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) or directly in the [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config)

### Vortex Game GUI
A Vortex GUI, where one can enable/disable Vortex for all supported and installed games, can be opened
from the [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) _(see the MODS section of `tinkergame help`)_.

![vortex-list-GUI](https://github.com/frostworx/repo-assets/blob/master/pics/vortex-list-gui.jpg)

It is not possible from here to disable Vortex for Games which have it enabled via [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections).
In that case simply remove it regularly from the Steam Collection using the Steam Client.

##### Vortex in the Mods tab of the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu)

##### Vortex [Tray-Icon](https://github.com/360900/tinkergame/wiki/Tray-Icon)

### tinkergame Vortex gif
![tinkergame Vortex in action](https://github.com/frostworx/repo-assets/blob/master/gifs/stl-vortex.gif)

### Vortex Stages

Vortex uses 2 main [Deployment_Methods](https://wiki.nexusmods.com/index.php/Deployment_Methods) to enable Mods for the managed games.
"Hardlink Deployment" and "Symlink Deployment". Symlink Deployment doesn't work under Wine, so Hardlink is required (and is automatically set for every game by **tinkergame**, although it is the default anyway)
Those "Hardlinks" only work if the "Staging directory" is on the same partition as the game (yes, the same physical partition, not the same "Windows drive" in Wine).
As Steam Library directories can be on multiple partitions a "Staging directory" is required for every one of them.

#### Automated (zeroconf) `VORTEXSTAGELIST` configuration
When you start a game **tinkergame** will parse on which mount point it actually lies.
Then it tests whether it can create/write a "Vortex" directory in the root directory of the partition.
If it fails to create a directory in the previous step, it tests next whether it can create/write a "Vortex" directory
directly in the "Steam Library" directory of the started game next to the "steamapps" directory.

The first directory that succeeds will be added automatically to the `VORTEXSTAGELIST` list
and will from then on be used automatically as the "Staging directory" for all games lying on the same partition.
So after you have started one "Vortex" game from each of your "Steam Library" partitions, the `VORTEXSTAGELIST` variable is ready for all of your games.
The only exception is the partition where Steam itself is installed ("/" or "/home" if you have a separate /home partition).
Here the default "Vortex Staging directory" is `STLVORTEXDIR/staging` instead.

Other additional paths can be added easily, just make a suggestion.
If you don't want that automation, just set `DISABLE_AUTOSTAGES` to 1 and set them manually instead (the Vortex staging command is listed under MODS in `tinkergame help`).

### Script Extender
Several games *(Skyrim, Fallout flavours)* have many mods which depends on a special "Script Extender" program ("SE").
Unfortunately, those "SE" programs don't [work with default proton since some time](https://github.com/ValveSoftware/Proton/issues/170).
When **tinkergame** detects one of those "SE exe" files in the game dir, a requester will pop up with the following options:
- start the regular game exe
- start the regular game exe and save the decision (so don't ask again)
- start the found "SE exe"
- start the found "SE exe" and save the decision (so don't ask again)

When choosing "SE exe", make sure the [selected Proton Version](https://github.com/360900/tinkergame/wiki/Proton) can actually run the exe!

*(The "don't ask again" option `SELAUNCH` cannot be set in the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu)
and must be removed manually from the [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config), e.g. via the [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu))*

### Troubleshooting
Vortex doesn't start? This can always happen _(see #Additional-Vortex-Notes below)_.

For troubleshooting/reporting a bug you might want to do the following clean test:

1) rename `~/.config/tinkergame` # to make sure no changed configuration conflict
2) delete `/dev/shm/tinkergame` recursively # to make sure temp files do not conflict
3) start Vortex from the command line _(see the MODS section of `tinkergame help`)_
4) wait, many things happen under the hood, so be patient. The more moddable games are installed, the longer it takes. Watch the status windows. You might also want to read the tinkergame wiki for Vortex in the meantime _(again)_.

### Additional Vortex Notes
- If you are having issues starting Vortex, it is likely an issue with Wine and not TinkerGame. For example, Vortex 1.8.0 and above requires a build of Wine which includes `DiscardVirtualMemory`, such as a build of Proton-tkg (Vanilla Wine, not Valve Wine, which doesn't include this patch) based on Wine 8.4 and above. GE-Proton8-2 should also include this patch.
- An initial Vortex installation from scratch can take some time, but from a clean installation without any tinkergame configuration, the Vortex GUI showing up should be below 2 minutes
- tinkergame doesn't currently have a status requester, so be patient and take care of the notifier popping up!
- I tested around 25 games and they worked out of the box, feel free to open an issue for a game which is not working *(automatically)* if you think this is a **tinkergame** bug. *(Nehrim doesn't seem to work (yet))*
- Vortex can stop working under Linux/Wine anytime after an update *(as it already did before)*.
  Don't complain and rant when it doesn't work as expected *(anymore)*, and remember other Linux Vortex solutions had the same problems before; instead, try to help fix the issue *(no offense, but IMHO Linux has already seen better times regarding this!)* **!**
- Older versions of Vortex depend on dotnet48 [see DotNet](https://github.com/360900/tinkergame/wiki/DotNet).
  Unlike [Mod-Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2), Vortex does not work with Mono,
  so Vortex is always used inside its own [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)/[Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata)
- Vortex 1.8.0 and above use .NET6 (`dotnetdesktop6`), but this dependency may change at any time. TinkerGame does not automatically install this, as this would cause installation to hang on SteamOS/other distros which rely on the Steam Linux Runtime. Vortex will prompt you when you open it to install .NET 6.
- To simplify finding installed, Vortex-compatible games, **tinkergame** ships a game list _(`/usr/share/tinkergame/misc/vortexgames.txt` on most systems)_. This list naturally needs to be updated for all games added in the future. Feel free to open a PR to add new games.