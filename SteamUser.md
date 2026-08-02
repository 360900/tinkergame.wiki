# [SteamUser](https://github.com/360900/tinkergame/wiki/SteamUser)

In regular [Wine](https://github.com/360900/tinkergame/wiki/Wine), the "default windows user" in a [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix)
has the same name as the Linux user.

[Proton](https://github.com/360900/tinkergame/wiki/Proton) uses a more generic approach and always uses the "windows user" `steamuser`
in the [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) / [Compatdata](https://github.com/360900/tinkergame/wiki/Compatdata)

Like in real Windows, most game configurations are stored in the user directory *(in rare cases also directly in the game directory)*.

# backup

By using the [Backup Support](https://github.com/360900/tinkergame/wiki/Backup-Support) option it is possible to both backup and restore this directory,
where the restore trigger is customizable.

# symlink

**tinkergame** also gives the option in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) to symlink the `steamuser` directory into a central location - either
- per game *(`~/.config/tinkergame/proton/steamuser/$SteamAppID` [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID) - `USESUSYM`)*
- or globally *(`~/.config/tinkergame/proton/steamuser/global -`USEGLOBSUSYM` - requires `USESUSYM` to be set as well)*

Using the latter option it is possible to use one single `steamuser` directory for all [Proton](https://github.com/360900/tinkergame/wiki/Proton) games together

Both [Compatdata Redirect](https://github.com/360900/tinkergame/wiki/Compatdata-Redirect) modes have a specific `REDIRSTEAMUSER` option, which can be either set to
[symlink](#symlink) or [restore-backup](#restore-backup) - see [SteamUser-Redirect](https://github.com/360900/tinkergame/wiki/Compatdata-Redirect#SteamUser-Redirect)

For other Symlink Options see [Symlinks](https://github.com/360900/tinkergame/wiki/Symlinks).
