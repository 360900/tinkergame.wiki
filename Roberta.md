# [Roberta](https://github.com/360900/tinkergame/wiki/Roberta)

*(Project Page: [Roberta](https://github.com/dreamer/roberta))*

**Steam Play compatibility tool to run adventure games using native Linux ScummVM**

The global configs `ROBERTACMD` and `ROBERTAARGS` in the [Global Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Global-Config) *(for example via [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu))* need to be set correctly initially.
It should not be necessary to change the default `ROBERTAARGS`.
Defaults are:
**
ROBERTACMD=$HOME/.local/share/Steam/compatibilitytools.d/roberta/run-vm
ROBERTAARGS=--wait-before-run
**
which is valid at least if you installed roberta manually.

To start a game with roberta either set `USEROBERTA` in the [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#game-config) *(f.e. via [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu))* or put the game into the [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections) "ScummVM".
Alternatively duplicate the file to a different name which you want to use as collection name, ideally into `STLCOLLECTIONDIR` *(see [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections))*.
