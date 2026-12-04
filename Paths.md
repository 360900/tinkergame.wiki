# [Paths](https://github.com/360900/tinkergame/wiki/Paths)

## Overview
Paths is one of the available categories in the [Category Menus](https://github.com/360900/tinkergame/wiki/Category-Menus)
which simply exists to make finding and changing **tinkergame** system paths easy.
This category menu supports [GUI-Columns](https://github.com/360900/tinkergame/wiki/Gui-Columns)!

**NOTE**: Paths which contain some special characters may not work (spaces are fine) due to how they are saved to the config file. Some examples of special characters are:
- `~/Games/Gaben's Games/Half-Life 3.exe` (apostrophe)
- `~/"Games"/SmileyCentralStudio/scs.exe` (double quotes)

A PR would be welcome to address these, otherwise try to avoid using these kinds of characters in your paths. See [#776](https://github.com/sonic2kk/steamtinkerlaunch/issues/776) for some discussion and background on the apparent first reported instance of the issue.

## Common Paths
### Install folder
The install folder holds the files shipped with TinkerGame (`SYSTEMSTLCFGDIR`). It depends on how TinkerGame was installed:
- User install (`./install.sh --user`): `~/.local/share/tinkergame`, with the `tinkergame` script in `~/.local/bin`.
- System-wide install (`./install.sh --system`): `/usr/share/tinkergame`, with the script in `/usr/bin`.
- Steam Deck: `~/tg/prefix`, holding the script as well.
- ProtonPlus: `compatibilitytools.d/TinkerGame` in your Steam folder.

### Config Folder
The config folder (`STLCFGDIR`) is `~/.config/tinkergame`, or `$XDG_CONFIG_HOME/tinkergame` if `XDG_CONFIG_HOME` is set.
It holds nearly all of TinkerGame's files: configs, downloads, logs and prefixes.

### Per-Game Configs
Per-Game config files are stored at `STLCFGDIR/gamecfgs`. From here, the "real" file per-game is stored in the `id`, where each file is named after the game AppID, i.e. `22320.conf`. A symlink for each config with the game name is created in the `STLCFGDIR/gamecfgs/title` directory, i.e. `Morrowind.conf`.

### Global Config
The TinkerGame Global config file is stored at `STLCFGDIR/global.conf`. This contains settings that are not specific to games, for example Vortex or ModOrganizer 2 Wine/Proton versions.

### URLs config
TinkerGame stores URLs in a separate configuration file. These URLs point to things like project GitHub pages and so on. This is stored at `STLCFGDIR/url.conf`.

## All Paths
Below is a table that aims to document all of the default paths that TinkerGame uses. This list may be missing some entries or become outdated quickly, so feel free to open an issue to keep the paths up-to-date.
  
When you see `STLCFGDIR` or `SYSTEMSTLCFGDIR`, replace it with the TinkerGame config folder or install folder. 

### Downloads paths
| Config File Variable | Default Path | Description |
| -------------------- | ------------ | ----------- |
| `CUSTPROTDLDIR` | `STLCFGDIR/downloads/proton/custom` | Download directory for custom Proton archives. |
| `CUSTPROTEXTDIR` | `STLCFGDIR/proton/custom` | Extraction directory for downloaded custom Proton archives. |
| `WINEDLDIR` | `STLCFGDIR/downloads/wine` | Download directory for Wine archives. |
| `WINEEXTDIR` | `STLCFGDIR/wine` | Extract directory for downloaded Wine archives. | 
| `VORTEXDOWNLOADPATH` | `STLCFGDIR/vortex/downloads` | Directory where Vortex installation components are downloaded. |
| `HMMDLDIR` | `STLCFGDIR/downloads/hedgemodmanager` | Directory where Hedge Mod Manager executable and other components are stored. |
| `RESHADESRCDIR` | `STLCFGDIR/downloads/reshade` | ReShade components directory. |
| `STLSHADDIR` | `STLCFGDIR/downloads/shaders` | Directory where shaders are stored. |
| `SPEKDLDIR` | `STLCFGDIR/downloads/specialk` | Directory where SpecialK versions are stored. |
| `YADAIDLDIR` | `STLCFGDIR/downloads/yadappimage` | Directory where the Yad AppImage is downloaded. This is **only** for Steam Deck. |

### Log paths
**NOTE:** Some logs (i.e. Proton logs) will not be generated unless this option is enabled.

| Config File Variable | Default Path | Description |
| -------------------- | ------------ | ----------- |
| `LOGDIR` | `STLCFGDIR/logs/tinkergame` | General logging directory. |
| `STRACEDIR` | `STLCFGDIR/logs/tinkergame` | strace log directory. |
| `NETMONDIR` | `STLCFGDIR/logs/tinkergame` | Network Monitor log directory. |
| `STLPROTONLOGDIR` | `STLCFGDIR/logs/proton` | Proton log directory. |
| `STLDXVKLOGDIR` | `STLCFGDIR/logs/dxvk` | DXVK log directory. |
| `STLWINELOGDIR` | `STLCFGDIR/logs/wine` | Wine log directory. |
| `STLVKD3DLOGDIR` | `STLCFGDIR/logs/vkd3d` | VKD3D/VKD3D-Proton log directory. |
| `STLGLLOGDIR` | `STLCFGDIR/logs/gamelaunch` | Log directory for Steam game launches. |
| `PLAYTIMELOGDIR` | `STLCFGDIR/logs/playtime` | Log directory to store game playtime for each session with TinkerGame. |
| `MAHULOGDIR` | `STLCFGDIR/logs/mangohud` | MangoHud log directory. |

### Tweaks paths
| Config File Variable | Default Path | Description |
| -------------------- | ------------ | ----------- |
| `GLOBALSBSTWEAKS` | `SYSTEMSTLCFGDIR/misc/sbstweaks` | Path where global Side-by-Side tweak files are stored. |
| `GLOBALTWEAKS` | `SYSTEMSTLCFGDIR/tweaks` | Path where global tweak files are stored. |
| `MAHUCFGDIR` | `STLCFGDIR/mangohud` | Path where custom per-game MangoHud config files are stored. |
| `STLDXVKDIR` | `STLCFGDIR/dxvk` | Path where custom per-game DXVK config files are stored. |

### Internal Config Paths
**NOTE:** In most instances, the contents of these files do not need to be touched. Only modify these files if you know what you're doing!
| Config File Variable | Default Path | Description |
| -------------------- | ------------ | ----------- |
| `GLOBALCOLLECTIONDIR` | `SYSTEMSTLCFGDIR/collections` | Path where default collection categories are stored. |
| `GLOBALMISCDIR` | `SYSTEMSTLCFGDIR/misc` | Path where global misc files are stored, e.g. ModOrganizer 2 supported games list. |
| `GLOBALEVALDIR` | `SYSTEMSTLCFGDIR/eval` | Path where global evaluatorscripts are stored, e.g. for installing Steamworks files such as `vcrun`. |
| `GLOBALSTLLANGDIR` | `SYSTEMSTLCFGDIR/lang` | Path where global language files are stored. |
| `GLOBALSTLGUIDIR` | `SYSTEMSTLCFGDIR/guicfgs` | Path where global resolution templates are stored. |

### Game Information Paths
| Config File Variable | Default Path | Description |
| -------------------- | ------------ | ----------- |
| `PDBDLDIR` | `STLCFGDIR/downloads/proton/rating` | Per-Game ProtonDB rating files. |
| `STLGDECKCOMPAT` | `STLCFGDIR/games/deckinfo` | Per-Game Steam Deck compatibility information files, fetched from Steam. |
| `STLAPPINFOIDDIR` | `STLCFGDIR/games/appinfo` | Binary game information file. |
| `STLGICONS` | `STLCFGDIR/games/icons` | Game icon files. |
| `STLGHEADD` | `STLCFGDIR/games/header` | Game header/banner/hero artwork files, displayed on the TinkerGame UI. |
| `STLIDFD` | `STLCFGDIR/games/desktopfiles` | Per-Game `.desktop` file entries. |
| `METADIR` | `STLCFGDIR/meta` | Path where TinkerGame stores per-game meta files. |

### Compatdata/Prefix Paths
| Config File Variable | Default Path | Description |
| -------------------- | ------------ | ----------- |
| `VORTEXCOMPDATA` | `STLCFGDIR/vortex/compatdata` | Compatdata/prefix where Vortex Mod Manager is installed. |
| `DPRSCOMPDATA` | `STLCFGDIR/depressurizer/compatdata` | The compatdata/prefix for Depressurizer. |
| `MO2COMPDATA` | `STLCFGDIR/mo2/compatdata` | Compatdata/prefix for the Mod Organizer 2 installation. |
| `HMMCOMPDATA` | `STLCFGDIR/hedgemodmanager/compatdata` | Compatdata/prefix directory for HedgeModManager. |
| `STLCOMPDAT` | `STLCFGDIR/compatdata` | Stores symlinks to Steam game compatdata directories. |