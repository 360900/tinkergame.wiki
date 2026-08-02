# [Compatdata Delete](https://github.com/360900/tinkergame/wiki/Compatdata-Delete)

**WARNING: Please be careful, as this includes save data for the game, and deleting the compatdata folder will cause Steam to sync an empty game save to Steam Cloud. However, by default, tinkergame will create a backup in ```~/.config/tinkergame/backup/```** See [Backup-Support](https://github.com/360900/tinkergame/wiki/Backup-Support) for more info
Sometimes Steam/[Proton](https://github.com/360900/tinkergame/wiki/Proton) requires that a [compatdata](https://github.com/360900/tinkergame/wiki/Compatdata)
dir of a game be manually removed after a Proton update.

The **tinkergame** function [Recreate Proton compatdata](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup#re-create-compatdata-and-wineprefix)
technically does this as well, but is too bloated for a simple deletion.

To make things easier, the option `Delete pfx` _(`DELPFX`)_ can be used *(via [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu))*

to automatically remove everything in the [compatdata](https://github.com/360900/tinkergame/wiki/Compatdata) of the game
_(so usually the whole [pfx](https://github.com/360900/tinkergame/wiki/Wineprefix) and its corresponding proton config files)_
directly before the game is started. **Steam will create a fresh one automatically then.**

It is always a good idea to have [Backup Support](https://github.com/360900/tinkergame/wiki/Backup-Support) enabled, but when `DELPFX` is enabled, **tinkergame** also creates a backup of the current [steamuser](https://github.com/360900/tinkergame/wiki/SteamUser) directory, if no backup was found.

This function is also available as [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)
