# [Game Icons](https://github.com/360900/tinkergame/wiki/Game-Icons)

**TinkerGame** tries to get the game icon hash from the [Appinfo](https://github.com/360900/tinkergame/wiki/Appinfo)
*(e.g. on game start or when creating a [Game-Desktop-File](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files))*
and stores the found file *(Steam stores them in `~/.steam/steam/steam/games/`)* under `~/.config/tinkergame/games/icons/`,
either in the `ico` or `zip` subdirectory.
Depending on the source, the biggest icon in the *(multipart)* `ico` is identified and converted to a png *(into the `png` subdirectory)* using the ImageMagick tools `identify` and `convert`,
or directly extracted from the `zip`.
The destination filename is [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID).png

Those generated png files are used with an absolute path in the [Game-Desktop-File](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files).

Notes:
- not every game seems to have the corresponding file available.
- some "zip" files are in fact "icos" - filtering/redirecting those is not implemented
