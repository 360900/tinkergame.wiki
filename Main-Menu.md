# [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu)

The Main Menu is the central menu of TinkerGame. It opens before a game starts (see [Start Menu](https://github.com/360900/tinkergame/wiki/Start-Menu)) and shows the game artwork, name, App ID, last playtime, [ProtonDB rating](https://github.com/360900/tinkergame/wiki/ProtonDB-Rating), Steam Deck compatibility and the TinkerGame version.

![Main-Menu](https://raw.githubusercontent.com/360900/tinkergame/main/docs/img/tinkergame-main-gui.png)

The menu is split into tabs by goal. Every tool is also available via the [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line).

## Quick settings

The settings most games need, saved for the current game:

- **Proton version** - The Proton version this game starts with. Lists every installed Proton, including Valve's builds, Proton Experimental, GE-Proton and CachyOS Proton.
- **Launch options** - Extra options passed to the game when it starts (see [Game Command Line Arguments](https://github.com/360900/tinkergame/wiki/Game-Command-Line-Arguments)).
- **FPS limit** - Caps how many frames per second the game draws.
- **FPS counter** - Shows the frame rate and system load in game with [MangoHud](https://github.com/360900/tinkergame/wiki/MangoHud).
- **GameMode** - Lets Feral [GameMode](https://github.com/360900/tinkergame/wiki/GameMode) tune your system while the game runs.
- **Use dedicated GPU** - Runs the game on the dedicated GPU (see [Dedicated GPU](https://github.com/360900/tinkergame/wiki/Dedicated-GPU)). Only shown on systems with a dedicated GPU.
- **Frame generation (MAKO)** - Adds generated frames for smoother motion and can upscale the game (see [Frame Generation](https://github.com/360900/tinkergame/wiki/Frame-Generation)).
- **ReShade** - Adds [ReShade](https://github.com/360900/tinkergame/wiki/ReShade) effects to the game. Press Home in game to open ReShade.
- **Gamescope** - Runs the game inside [GameScope](https://github.com/360900/tinkergame/wiki/GameScope).

The settings are saved when you press **Play**, **Settings** or **Exit**, or open a tool from another tab. Closing the window saves nothing.

## Fix problems

- **Reset Wine prefix (fixes broken games)** - Starts the game with a fresh Wine prefix and keeps the old one as a backup (see [Re-Create Compatdata and Wineprefix](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup#re-create-compatdata-and-wineprefix)).
- **Install Windows components** - Install Windows libraries like Visual C++ or .NET that the game needs (see [Winetricks](https://github.com/360900/tinkergame/wiki/Winetricks)).
- **Game help** - Open guides and fixes for this game, like ProtonDB and PCGamingWiki (see [Help-Url](https://github.com/360900/tinkergame/wiki/Help-Url)).
- **Browse local files** - Open the game, save and config folders (see [Game Files](https://github.com/360900/tinkergame/wiki/Game-Files)).

## Look

- **DXVK performance overlay** - Pick what the DXVK overlay shows in game (see [Dxvk Hud Options](https://github.com/360900/tinkergame/wiki/Dxvk-Hud-Options)).
- **ReShade shaders for this game** - Pick which downloaded ReShade shaders this game uses (see [Shader Management](https://github.com/360900/tinkergame/wiki/Shader-Management)).
- **ReShade shader sources** - Choose which online collections shaders are downloaded from (see [Shader Repositories](https://github.com/360900/tinkergame/wiki/Shader-Repositories)).
- **Frame generation and upscaling** - Multiplier, target FPS, model and upscaler for this game (see [Frame Generation](https://github.com/360900/tinkergame/wiki/Frame-Generation)).
- **Gamescope settings** - Set the Gamescope resolution, upscaling and frame limit for this game (see [GameScope](https://github.com/360900/tinkergame/wiki/GameScope)).

## Mods

- **Launch Vortex mod manager** - see [Vortex](https://github.com/360900/tinkergame/wiki/Vortex).
- **Launch Mod Organizer 2** - see [Mod Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2).

## Extras

- **Install new Proton version** - Download GE-Proton or CachyOS Proton (see [Download Custom Proton](https://github.com/360900/tinkergame/wiki/Download-Custom-Proton)).
- **Steam first run setup** - Pick which redistributables Steam installs before the first start (see [Steam First Time Setup](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup)).
- **One time run** - Run any Windows program once inside this game's prefix (see [One Time Run](https://github.com/360900/tinkergame/wiki/One-Time-Run)).
- **Install Steam Linux Runtime** - Ask Steam to install the Steam Linux Runtime the selected Proton needs. TinkerGame also does this automatically at launch.
- **Wine debug channels** - Choose what Wine writes to the log (see [Wine Debug](https://github.com/360900/tinkergame/wiki/Wine-Debug)).
- **Download custom Wine** - see [Download Custom Wine](https://github.com/360900/tinkergame/wiki/Download-Custom-Wine).
- **Add non-Steam game** - see [Add Non-Steam Game](https://github.com/360900/tinkergame/wiki/Add-Non-Steam-Game).
- **Set favorites** - Choose which settings appear in the [Favorites Menu](https://github.com/360900/tinkergame/wiki/Favorites-Menu).
- **Hide category** - see [GUI Hide Categories](https://github.com/360900/tinkergame/wiki/Gui-Hide-Categories).
- **Category sort order** - see [GUI Sort Order](https://github.com/360900/tinkergame/wiki/Gui-Sort-Order).
- **Search** - Find any setting by name.
- **All game settings** - Opens the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) with every setting for this game.
- **Default settings** - Opens the [Default Menu](https://github.com/360900/tinkergame/wiki/Default-Menu) with the settings new games start with.
- **Settings by category** - Opens the [Category Menus](https://github.com/360900/tinkergame/wiki/Category-Menus).
- **Favorites** - Opens the [Favorites Menu](https://github.com/360900/tinkergame/wiki/Favorites-Menu).
- **Edit config files** - Opens the [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu).

Double-click a row or select it and press Enter to run it. The Main Menu opens again when the tool is closed.

## Buttons

- **Exit** - Exit TinkerGame. If started from Steam, the game launch is canceled as well.
- **Settings** - Opens the [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu) with settings for all games.
- **Play** - Starts the game.

## Without tabs

The tabs need yad with notebook support and an X11 or XWayland display. Without them, or with the tabbed menus disabled (`USETABBEDMENU=0`), the Main Menu shows the Quick settings with one button per tab, which opens that tab's tools in a list.
