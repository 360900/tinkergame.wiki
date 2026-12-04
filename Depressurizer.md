# [Depressurizer](https://github.com/360900/tinkergame/wiki/Depressurizer)

## DEPRESSURIZER IS DEPRECATED AND MAY BE REMOVED IN FUTURE, SEE [#1030](https://github.com/sonic2kk/steamtinkerlaunch/issues/1030) FOR DETAILS

Depressurizer is a Windows "Steam library categorizing tool" *(see [Project Page](https://github.com/Depressurizer/Depressurizer) for details)*

**tinkergame** automates the whole *(download/install/configuration/start)* processes
required to use the program under Linux via [Proton](https://github.com/360900/tinkergame/wiki/Proton)/[Wine](https://github.com/360900/tinkergame/wiki/Wine)

A fully functional install requires [DotNet](https://github.com/360900/tinkergame/wiki/DotNet) to be installed.

Features/Options:

- auto-download the latest [release](https://github.com/Depressurizer/Depressurizer/releases/latest) if not found locally or if auto-update *(`DPRSPAUTOUP`)* is enabled in the [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu)
- the newest exe version found in the download dir *(`~/.config/tinkergame/downloads/depressurizer/`)* is always used automatically
- configurable *([Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu))* own [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) *(default in `~/.config/tinkergame/depressurizer`)*
- automatic installation of dotnet 4.8 via [Steam First Time Setup packages](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup) using its own *(bundled)* `iscriptevaluator` set
- individually configurable [Proton Version](https://github.com/360900/tinkergame/wiki/Proton-Versions) in the [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu)
- option to symlink all required vdfs from the linux steam installation into the Depressurizer [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) directory
  *(default is working with copies, in which case the original vdf files remain untouched - use symlinks at your own risk!)*
- can be started directly from [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line)
- an initial setup launch takes less than 30 seconds from scratch until the first program window appears


The Steam files copied/symlinked from the Steam installation are:

- appcache/appinfo.vdf
- appcache/packageinfo.vdf
- userdata/$STEAMUSERID/7/remote/sharedconfig.vdf
- userdata/$STEAMUSERID/760/screenshots.vdf
- userdata/$STEAMUSERID/config/localconfig.vdf
- userdata/$STEAMUSERID/config/shortcuts.vdf

