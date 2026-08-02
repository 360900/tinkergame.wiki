# [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID)

The `SteamAppId` is the unique ID Steam uses to represent a specific game.
[Proton](https://github.com/360900/tinkergame/wiki/Proton) uses the variable `$SteamAppId` for this.
**tinkergame** uses `$AID` instead.

When **tinkergame** is started from Steam *(by starting a game via **tinkergame**)*, `$SteamAppId` is always set.

When **tinkergame** is started from the [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) though,
it tries to
- get it from the last played game
- from [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) arguments
