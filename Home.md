# [Home](https://github.com/360900/tinkergame/wiki/Home)

**TinkerGame** is a Linux wrapper for the Steam client that lets you customize how games launch, right from the point where Steam hands a game over to Proton. That means you can drop in per-game settings for tools like GameScope, MangoHud, winetricks, mod managers, FSR, and a lot more without touching a single Steam launch option by hand.

The configuration system is built around a central config directory and per-game override files, so it is easy to set up once, and flexible enough to bend around whatever your games need. Every game can have its own saved GUI, target Proton build, environment variables, launch commands, and post-launch tools.

For general information and the full command reference, see the [Readme](https://github.com/360900/tinkergame/blob/master/README.md), and start with the [Installation wiki](https://github.com/360900/tinkergame/wiki/Installation) page to get TinkerGame running first.

TinkerGame is a fork of [SteamTinkerLaunch](https://github.com/sonic2kk/steamtinkerlaunch), which was originally created by [Frostworx](https://github.com/frostworx) and is currently maintained by [sonic2kk](https://github.com/sonic2kk).

## Features

Everything below is organized by category, matching the menus you will find inside TinkerGame itself. Most categories also exist as a TinkerGame internal [Category](https://github.com/360900/tinkergame/wiki/Category-Menus), so the structure here mirrors the GUI you use day to day.

Not every option has its own wiki page, but the ones that do are linked from the relevant category below. A few options are used in two places at once, because they fit (partly) into more than one category; they are simply listed in each place they apply.

All pages are available from the sidebar, and almost every TinkerGame window opens the matching wiki page when you press the [F1-Hotkey](https://github.com/360900/tinkergame/wiki/F1-Hotkey).

Corrections and additions to the wiki are welcome, by opening an issue.

### [GUI](https://github.com/360900/tinkergame/wiki/Gui)
  *(all directly or indirectly GUI related settings can be found here)*
  
* [Language](https://github.com/360900/tinkergame/wiki/Multi-Language-Support)
* [Start Menu](https://github.com/360900/tinkergame/wiki/Start-Menu)
* [Wait-Requester](https://github.com/360900/tinkergame/wiki/Wait-Requester)
* [Toggle Open Windows](https://github.com/360900/tinkergame/wiki/Toggle-Open-Windows)
* [Tray-Icon](https://github.com/360900/tinkergame/wiki/Tray-Icon)
* [Notifier](https://github.com/360900/tinkergame/wiki/Notifier)
* [Game Data](https://github.com/360900/tinkergame/wiki/Game-Data)
* [Game Pictures](https://github.com/360900/tinkergame/wiki/Game-Pictures)
* [Game Icons](https://github.com/360900/tinkergame/wiki/Game-Icons)
* [Game-Desktop-Files](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files)
* [Game Launcher](https://github.com/360900/tinkergame/wiki/Game-Launcher)
* [GUI Options Menu](https://github.com/360900/tinkergame/wiki/Gui-Options-Menu)
* [GUI Sort Order](https://github.com/360900/tinkergame/wiki/Gui-Sort-Order)
* [GUI Window Size](https://github.com/360900/tinkergame/wiki/Gui-Window-Size)
* [GUI-Hide-Categories](https://github.com/360900/tinkergame/wiki/Gui-Hide-Categories)
* [GUI-Columns](https://github.com/360900/tinkergame/wiki/Gui-Columns)
* [F1-Hotkey](https://github.com/360900/tinkergame/wiki/F1-Hotkey)
* [Yad](https://github.com/360900/tinkergame/wiki/Yad)

### [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu)
* Quick settings and tools grouped in tabs: Fix problems, Look, Mods and Extras
* [Category Menus](https://github.com/360900/tinkergame/wiki/Category-Menus)
* [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)
* [Default Menu](https://github.com/360900/tinkergame/wiki/Default-Menu)
* [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu)
* [Favorites Menu](https://github.com/360900/tinkergame/wiki/Favorites-Menu)
* [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu)

### [Misc](https://github.com/360900/tinkergame/wiki/Misc)
  *(all configuration options which can't be put into a generic category usually can be found here)*

* [Custom Command](https://github.com/360900/tinkergame/wiki/Custom-Command): launch custom programs before or instead of the game itself *(also windows exes)*
* [Custom User Start/Stop scripts](https://github.com/360900/tinkergame/wiki/Start-Stop-Scripts): optional start custom scripts when game starts/ends
* [Game Screen Resolution](https://github.com/360900/tinkergame/wiki/Game-Screen-Resolution)
* [CrashGuess](https://github.com/360900/tinkergame/wiki/Crash-Guess): configure crash guess seconds
* [PlayTime](https://github.com/360900/tinkergame/wiki/Playtime): optional logging of the netto PlayTime in seconds.
* [Help-Url](https://github.com/360900/tinkergame/wiki/Help-Url): open a Help Url from various places
* [Pause-Unpause](https://github.com/360900/tinkergame/wiki/Pause-Unpause): option to Pause/Unpause specific processes on game start/stop
* [One Time Run](https://github.com/360900/tinkergame/wiki/One-Time-Run): quickly start a custom exe inside the games [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)
* [Native Games](https://github.com/360900/tinkergame/wiki/Native-Games): support native Linux games
* [Game-Launch-Speed](https://github.com/360900/tinkergame/wiki/Game-Launch-Speed): a few hints how a game launch could be faster
* [Metadata Support](https://github.com/360900/tinkergame/wiki/Metadata-Support): Collect as much as possible gamedata locally to make further automations easier and faster
* [Downloads](https://github.com/360900/tinkergame/wiki/Downloads)
* [ENV Variables](https://github.com/360900/tinkergame/wiki/ENV-Variables): can be easily set for every single game (e.g. `PROTON`* , `DXVK`* , `MANGOHUD`, `RADV_PERFTEST`, `WINE`...)
* [Command-Line](https://github.com/360900/tinkergame/wiki/Command-Line): multiple command line options
* [Tweaks](https://github.com/360900/tinkergame/wiki/Tweaks): short Tweaks description
* [Configuration-Files](https://github.com/360900/tinkergame/wiki/Configuration-Files): small overview over most config files
* [Configuration Options](https://github.com/360900/tinkergame/wiki/Configuration-Options): every config option with its default and description
* [Configuration Difference](https://github.com/360900/tinkergame/wiki/Configuration-Difference): menu showing differences between current game and default config
* [Appinfo](https://github.com/360900/tinkergame/wiki/Appinfo): extract information from appinfo.vdf
* [Game-Command-Line-Arguments](https://github.com/360900/tinkergame/wiki/Game-Command-Line-Arguments): fully customizable game command line options
* [Game Files](https://github.com/360900/tinkergame/wiki/Game-Files): xdg-open game files easily
* [SpecialK](https://github.com/360900/tinkergame/wiki/SpecialK): _(partial)_ SpecialK support
* [FlawlessWidescreen](https://github.com/360900/tinkergame/wiki/FlawlessWidescreen): FlawlessWidescreen support
* [Standalone-Launcher](https://github.com/360900/tinkergame/wiki/Standalone-Launcher): easily start any linux or windows exe with its own **TinkerGame** configs automatically 
* [Steam Flatpak](https://github.com/360900/tinkergame/wiki/Steam-Flatpak): Flatpak support


### [Paths](https://github.com/360900/tinkergame/wiki/Paths)
  *(one central place for all system paths used in TinkerGame)*

### [Proton](https://github.com/360900/tinkergame/wiki/Proton)
  *(a broad range on Proton customization options)*

* [Backup Support](https://github.com/360900/tinkergame/wiki/Backup-Support): optionally automatic backup/restore the [SteamUser](https://github.com/360900/tinkergame/wiki/SteamUser) directory per Proton game *(also via [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections))*
* [Proton Autoupdate](https://github.com/360900/tinkergame/wiki/Proton-Autoupdate): optionally Download/Install/Enable version bumps of custom and/or regular Proton version per game
* [Download Custom Proton](https://github.com/360900/tinkergame/wiki/Download-Custom-Proton): download/extract/install custom proton packages via GUI
* [Dxvk Hud Options](https://github.com/360900/tinkergame/wiki/Dxvk-Hud-Options): easily set Dxvk Hud options with a GUI
* [Proton Versions](https://github.com/360900/tinkergame/wiki/Proton-Versions): switch between Proton-Versions, automatically download custom Proton builds...
* [ProtonDB-Rating](https://github.com/360900/tinkergame/wiki/ProtonDB-Rating): ProtonDB status Rating
* [(Re-)Create Proton compatdata and WINEPREFIX](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup#re-create-compatdata-and-wineprefix): easily (re-)create a Proton [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) and [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)
* [Steam First Time Setup packages](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup): install [Regular](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup#Regular-First-Time-Setup) or [Custom](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup#Custom-First-Time-Setup) First-Time-Setups on the fly
* [Standalone-Proton](https://github.com/360900/tinkergame/wiki/Standalone-Proton): easily start any exe using a custom proton in its own [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) and [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) without steam
* [Compatdata Redirect](https://github.com/360900/tinkergame/wiki/Compatdata-Redirect): easily map [Proton Versions](https://github.com/360900/tinkergame/wiki/Proton-Versions) to [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) per game or globally
* [Symlink SteamUser](https://github.com/360900/tinkergame/wiki/SteamUser) directory per game or globally
* [Symlinks](https://github.com/360900/tinkergame/wiki/Symlinks): fix and/or unsymlink symlinks 
* [Proton KillSwitch](https://github.com/360900/tinkergame/wiki/Proton-KillSwitch): easily stop gracefully any proton game
* [Compatdata Delete](https://github.com/360900/tinkergame/wiki/Compatdata-Delete): easily delete the compatdata on game launch, so Steam recreates an updated fresh one
* [DLSS](https://github.com/360900/tinkergame/wiki/DLSS): easily enable all options required for DLSS at once or separately
* [Raytracing](https://github.com/360900/tinkergame/wiki/Raytracing): easily enable all options required for Raytracing at once or separately

### [Vkd3d](https://github.com/360900/tinkergame/wiki/Vkd3d)

### [Shader](https://github.com/360900/tinkergame/wiki/Shader)
  *(multiple configuration options for downloading/installing/updating/managing shaders)*

* [ReShade](https://github.com/360900/tinkergame/wiki/ReShade): automatic installation and configuration
* [Depth3D](https://github.com/360900/tinkergame/wiki/Depth3D): automatic shader installation
* [Shader Management](https://github.com/360900/tinkergame/wiki/Shader-Management): Download/Update/Install/Enable/Disable Shaders with support for [ReShade](https://github.com/360900/tinkergame/wiki/ReShade) and [Depth3D](https://github.com/360900/tinkergame/wiki/Depth3D)
* [Shader Repos](https://github.com/360900/tinkergame/wiki/Shader-Repositories): (De-)select Shader repositories
* [vkBasalt](https://github.com/360900/tinkergame/wiki/vkBasalt)

### [Steam](https://github.com/360900/tinkergame/wiki/Steam)
  *(all settings which are directly related to Steam can be found here)*
* [Steam Deck](https://github.com/360900/tinkergame/wiki/Steam-Deck): Multiple settings optimized for the Steam Deck
* [SteamGridDB Support](https://github.com/360900/tinkergame/wiki/SteamGridDB): Add custom grids from SteamGridDB manually or automatically for one or all installed games
* [Add Non Steam Game](https://github.com/360900/tinkergame/wiki/Add-Non-Steam-Game): Add Non-Steam games either via command line or via GUI
* [One Time Run](https://github.com/360900/tinkergame/wiki/One-Time-Run): quickly start a custom exe inside the games [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)
* [Steam First Time Setup](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup): advanced support for 'Steam First Time Setup'
* [Steam Collections](https://github.com/360900/tinkergame/wiki/Steam-Collections) simply enable different features by simply dragging the game into the corresponding Steam Collection
* [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool): using  **TinkerGame** as Compatibility Tool
* [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option): using **TinkerGame** as Steam Launch Option
* [Steam Linux Runtime](https://github.com/360900/tinkergame/wiki/Steam-Linux-Runtime): the Steam Linux Runtime can be disabled optionally
* [Steam Reaper](https://github.com/360900/tinkergame/wiki/Steam-Reaper): the Steam Reaper can be disabled optionally
* [Help-Url](https://github.com/360900/tinkergame/wiki/Help-Url): choose from a list of helpful urls, to open automatically as Help-Url when opening the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu), the editor from the [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu) or when choosing retry in the [CrashGuess](https://github.com/360900/tinkergame/wiki/Crash-Guess)
* [SteamAppID.txt](https://github.com/360900/tinkergame/wiki/SteamAppID.txt)
* [SteamUserID](https://github.com/360900/tinkergame/wiki/SteamUserID)
* [Depressurizer](https://github.com/360900/tinkergame/wiki/Depressurizer): support for the Steam library categorizing tool

### [Tools](https://github.com/360900/tinkergame/wiki/Tools)
  *(all external 3rd party programs which can be enabled for game launch can be found here, including their corresponding options)*

* [Boxtron](https://github.com/360900/tinkergame/wiki/Boxtron): support via `DOSBox` [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)
* [Conty](https://github.com/360900/tinkergame/wiki/Conty): automatically start 32bit Games using the container Conty *(also via [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections))*
* [Discord IPC Bridge (WDIB)](https://github.com/360900/tinkergame/wiki/Discord-IPC-Bridge-(WDIB)): enables a game to send its own Rich Presence data to a Linux Discord client.
* [GameMode](https://github.com/360900/tinkergame/wiki/GameMode): start/stop gamemode per game
* [GameScope](https://github.com/360900/tinkergame/wiki/GameScope): start/stop gamescope per game
* [Gdb](https://github.com/360900/tinkergame/wiki/Gdb-Support): start a game directly with the gdb debugger
* [Luxtorpeda](https://github.com/360900/tinkergame/wiki/Luxtorpeda): support via `Luxtorpeda` [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)
* [MangoHud](https://github.com/360900/tinkergame/wiki/MangoHud)
* [MangoApp](https://github.com/360900/tinkergame/wiki/MangoApp)
* [Block Internet](https://github.com/360900/tinkergame/wiki/Block-Internet): block internet access per game
* [Network-Monitoring](https://github.com/360900/tinkergame/wiki/Network-Monitoring): basic network monitoring
* [Nyrna](https://github.com/360900/tinkergame/wiki/Nyrna): start/stop Nyrna per game
* [obs-vkcapture](https://github.com/360900/tinkergame/wiki/obs-vkcapture): Enable easy capture of game window in OBS Studio
* [PEV - PE32 file analysis](https://github.com/360900/tinkergame/wiki/PEV-PE32-file-analysis): analyse PE32 files _(windows exe)_ automatically using multiple pev tools
* [ReplaySorcery](https://github.com/360900/tinkergame/wiki/ReplaySorcery): start/stop ReplaySorcery per game
* [Roberta](https://github.com/360900/tinkergame/wiki/Roberta): support via `ScummVM` [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)
* [Strace](https://github.com/360900/tinkergame/wiki/Strace): for easily debugging a game
* [X64dbg](https://github.com/360900/tinkergame/wiki/X64dbg-Support): optionally start the selected game automatically with the *(auto-installed)* debugger x64dbg *(also via [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections))*
* [IGCSInjector](https://github.com/360900/tinkergame/wiki/IGCSInjector): inject a dll into a running game exe
* [UniversalUE4Unlocker](https://github.com/360900/tinkergame/wiki/UniversalUE4Unlocker): inject UniversalUE4Unlocker into a running UE4 game exe
* [Dependencies-Program](https://github.com/360900/tinkergame/wiki/Dependencies-Program): optionally start the selected game automatically with the *(auto-installed)* debugger Dependencies *(also via [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections))*

### [Urls](https://github.com/360900/tinkergame/wiki/Urls)
  *(one central place to view or edit all urls used in TinkerGame)*

### [VR](https://github.com/360900/tinkergame/wiki/VR)
  *(multiple automations and configuration options for VR)*
* [Flat2VR](https://github.com/360900/tinkergame/wiki/Flat2VR): inject VR mode into several regular UE4 games
* [Side by Side VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR): play regular flat games in Stereoscopic3D in VR
* [OpenVR-FSR](https://github.com/360900/tinkergame/wiki/OpenVR-FSR): automatic support for openvr_fsr
* [Geo11](https://github.com/360900/tinkergame/wiki/Geo11): automatic support for geo-11 optionally directly opening in [Side by Side VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR)

### [Modding](https://github.com/360900/tinkergame/wiki/Modding)
* [Vortex](https://github.com/360900/tinkergame/wiki/Vortex) *(automatic download, install, tons of automations and configuration options for the Vortex Mod Manager)*
* [Mod-Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2) *(automatic download, install, autoconfigure and seamlessly integrate Mod Organizer 2)*
* [Hedge Mod Manager](https://github.com/360900/tinkergame/wiki/Hedge-Mod-Manager) *(install a single global Hedge Mod Manager instance and `dotnet48` for 64bit game mod compatibility - May require Proton 5.0)*
  
### [Wine](https://github.com/360900/tinkergame/wiki/Wine)
   *(multiple wine related options)*

* [Wine Support](https://github.com/360900/tinkergame/wiki/Wine-Support): use custom Wine archives instead of Proton
* [Download Custom Wine](https://github.com/360900/tinkergame/wiki/Download-Custom-Wine): download custom wine archives
* [Winetricks](https://github.com/360900/tinkergame/wiki/Winetricks): start winetricks before game launch *(GUI or silent)*
* [Winecfg](https://github.com/360900/tinkergame/wiki/Winecfg): start winecfg before game launch
* [Wineconsole](https://github.com/360900/tinkergame/wiki/Wineconsole): start a wineconsole in the gamedir instead of the game itself
* [Wine Debug](https://github.com/360900/tinkergame/wiki/Wine-Debug): configure wine debug settings via GUI
* [Registry](https://github.com/360900/tinkergame/wiki/Registry): auto apply registry files
* [Wine FSR](https://github.com/360900/tinkergame/wiki/Wine-FSR): FidelityFX SuperResolution (FSR) support
* [DotNet](https://github.com/360900/tinkergame/wiki/DotNet): Install dotnet48 easily
* [Wine-Virtual-Desktop](https://github.com/360900/tinkergame/wiki/Wine-Virtual-Desktop): configure a virtual desktop easily
