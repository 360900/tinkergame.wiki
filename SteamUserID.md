# [SteamUserID](https://github.com/360900/tinkergame/wiki/SteamUserID)

Every Steam account has a unique SteamUserID.
In the Steam installation, the 32-bit ID is usually the only directory with numbers *(!=0)* in `~/.steam/root/userdata/`.
If there are multiple directories you likely use multiple Steam users with your computer account.

By default, **tinkergame** uses the first directory found, which works for most users, because most only have one Steam user.
This default can be overridden by simply adding *(manually)*
STEAMUSERID="YOURID" *(replace `YOURID` with your ID here :))*
to the [Global Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Global-Config)

*(the 64-bit ID can be easily calculated from the 32-bit one, but it is not used by **tinkergame**)*
