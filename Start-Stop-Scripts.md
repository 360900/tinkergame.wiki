# [Custom User Start/Stop scripts](https://github.com/360900/tinkergame/wiki/Start-Stop-Scripts)

If commands are defined in `USERSTART` and `USERSTOP`, they will be executed when a game starts/ends.
*(in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) and [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config))*

Of course the user is responsible for what is executed here and needs to take care that it both works and exits correctly!

Both scripts make use of the following command line arguments:

- `1` for the start script and `0` for the stop script as **argument 1**, so the same script can be used for the start and stop command
- SteamAppID as **argument 2**
- the absolute path to the game exe as **argument 3**
- and the [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) of the game as **argument 4**

See also [Custom Command](https://github.com/360900/tinkergame/wiki/Custom-Command) and [One Time Run](https://github.com/360900/tinkergame/wiki/One-Time-Run).
