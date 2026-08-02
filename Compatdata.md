# [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata)

A compatdata directory is a directory that is used by [Proton](https://github.com/360900/tinkergame/wiki/Proton)
to store the [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) and some other proton-related files for a game.
It can be found in the "compatdata" directory in the steam library, besides the "common/game-directory."

Proton uses the variable `STEAM_COMPAT_DATA_PATH` for this directory.

Possible breakage of a compatdata directory can be circumvented by using the [Compatdata Redirect](https://github.com/360900/tinkergame/wiki/Compatdata-Redirect) option.
With a second [Compatdata Redirect](https://github.com/360900/tinkergame/wiki/Compatdata-Redirect) option, it is also possible to use one compatdata directory for multiple games.

**tinkergame** also offers an easy option to [Recreate Proton compatdata](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup#re-create-compatdata-and-wineprefix)
**WARNING: Please be careful, as this includes save data for the game, and deleting the compatdata folder will cause Steam to sync an empty game save to Steam Cloud. However, by default, tinkergame will create a backup in ```~/.config/tinkergame/backup/```** See [Backup-Support](https://github.com/360900/tinkergame/wiki/Backup-Support) for more info

or simply [delete it](https://github.com/360900/tinkergame/wiki/Compatdata-Delete)

