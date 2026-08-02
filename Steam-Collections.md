# [Steam Collections](https://github.com/360900/tinkergame/wiki/Steam-Collections)

**simply enable different features by dragging the game into the corresponding Steam Collection**

**tinkergame** parses the Steam collections of the started game and examines if an associated **tinkergame** configuration file exists
under the same name (case-sensitive, but written uppercase in Steam **!**)

If a configuration file is found, it is initialized as an additional config file.

This makes it easy to create "Configuration collections" by
- simply creating a Steam Collection
- creating a collections configfile under the same name and defining settings in it
- adding a game to the collection to use those settings automatically

Collection Configuration Files are searched in the [User Configurations](https://github.com/360900/tinkergame/wiki/Configuration-Files#User-Configuration) `STLCOLLECTIONDIR` *(`STLCFGDIR`/collections)*
or in the [system-wide](https://github.com/360900/tinkergame/wiki/Configuration-Files#Systemwide-Configuration) dir `GLOBALCOLLECTIONDIR` *(`SYSTEMSTLCFGDIR/collections)`*

where some collection files are already preconfigured *(list might not always be up to date)*:

- **Backup** The [SteamUser](https://github.com/360900/tinkergame/wiki/SteamUser) files are automatically stored in the [Backup](https://github.com/360900/tinkergame/wiki/Backup-Support)
- **BlockInternet** game is started with access to the internet blocked. [Block Internet](https://github.com/360900/tinkergame/wiki/Block Internet)
- **Conty** [Conty](https://github.com/360900/tinkergame/wiki/Conty) container is used to start a 32bit game
- **DLSS** [DLSS](https://github.com/360900/tinkergame/wiki/DLSS) enable all options required for DLSS
- **DelCompat** [delete compatdata](https://github.com/360900/tinkergame/wiki/Compatdata-Delete) before game launch
- **Dependencies** game is automatically started with the debugging tool [Dependencies-Program](https://github.com/360900/tinkergame/wiki/Dependencies-Program)
- **DOSBox** game is started automatically with linux native dosbox provided by [Boxtron](https://github.com/360900/tinkergame/wiki/Boxtron)
- **FSR** the game is started with enabled FidelityFX SuperResolution support ([Wine FSR](https://github.com/360900/tinkergame/wiki/Wine-FSR))
- **FWS** the game is started automatically with [FlawlessWidescreen](https://github.com/360900/tinkergame/wiki/FlawlessWidescreen) support
- **GDB** game is started automatically with the debugger [Gdb](https://github.com/360900/tinkergame/wiki/Gdb-Support)
- **Geo11** the game is automatically started using [Geo11](https://github.com/360900/tinkergame/wiki/Geo11)
- **Geo11-VR** the game is automatically started in [Side by Side VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR) using [Geo11](https://github.com/360900/tinkergame/wiki/Geo11)
- **Luxtorpeda** game is started automatically with linux native binary provided by [Luxtorpeda](https://github.com/360900/tinkergame/wiki/Luxtorpeda)
- **MangoHud** enable [MangoHud](https://github.com/360900/tinkergame/wiki/MangoHud) for the game
- **MangoHudCfg** enable [MangoHud](https://github.com/360900/tinkergame/wiki/MangoHud) for the game and use the **tinkergame** internal MangoHud config
- **MangoApp** enable [MangoApp](https://github.com/360900/tinkergame/wiki/MangoApp) for the game
- **MO2** start [Mod-Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2) before starting the _(supported)_ game
- **OpenVR-FSR** enable automatically [OpenVR-FSR](https://github.com/360900/tinkergame/wiki/OpenVR-FSR) for the game. *(apparently without effect, if the game doesn't use openvr)*
- **PEV** use all supported [PEV - PE32 file analysis](https://github.com/360900/tinkergame/wiki/PEV-PE32-file-analysis) tools on the game exe
- **Raytracing** enable automatically all options required for [Raytracing](https://github.com/360900/tinkergame/wiki/Raytracing)
- **Regedit** the [Registry](https://github.com/360900/tinkergame/wiki/Registry) can be edited on game start easily
- **ReShade** game is started automatically using [ReShade](https://github.com/360900/tinkergame/wiki/ReShade)
- **ReShadeVR** game is started automatically in [SBS-VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR) mode using [ReShade](https://github.com/360900/tinkergame/wiki/ReShade)
- **SBS-VR** game is started automatically in [SBS-VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR) mode without Shader (for games with built-in Stereoscopic3D support)
- **ScummVM** game is started automatically with linux native scummvm provided by [Roberta](https://github.com/360900/tinkergame/wiki/Roberta)
- **SortGameArgs** [unlock Game-Command-Line-Arguments](https://github.com/360900/tinkergame/wiki/Game-Command-Line-Arguments)
- **SpecialK** game is started automatically using [SpecialK](https://github.com/360900/tinkergame/wiki/SpecialK) if available/downloadable
- **Vortex** game is started automatically with the [Vortex](https://github.com/360900/tinkergame/wiki/Vortex) Mod Manager
- **Wine** game is started using [Wine](https://github.com/360900/tinkergame/wiki/Wine-Support) instead of Proton
- **Wineconsole** a [Wineconsole](https://github.com/360900/tinkergame/wiki/Wineconsole) is opened instead of the game
- **x64dbg** game is started automatically with the debugger [X64dbg](https://github.com/360900/tinkergame/wiki/X64dbg-Support)
- **Zink** OpenGL game is started automatically using Zink [Zink](https://github.com/360900/tinkergame/wiki/Zink)

Multiple Collection Configuration Files are possible. They are loaded one after another, with the last one overriding settings also found in the previous files.
All settings which are also configured in `$STLGAMECFG` are overridden *(but not overwritten)*.

The function can be disabled per game with the option `CHECKCOLLECTIONS` in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)

The same function also checks if a script with the same name *(".sh" suffix expected)* as the Steam collection is in the global `GLOBALTWEAKCMDDIR` and in the user `TWEAKCMDDIR`.
When found, it is executed before the game with the following 3 command line parameters
 1) SteamAppID
 2) Game directory
 3) Game [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)
 
*(of course the script should not block the actual game start, and it is up to the user what is actually executed in the script)*
