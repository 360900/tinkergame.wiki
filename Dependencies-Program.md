# [Dependencies-Program](https://github.com/360900/tinkergame/wiki/Dependencies-Program)

[Dependencies](https://github.com/lucasg/Dependencies) is a rewrite of the old legacy software "depends.exe" in C# for Windows devs to troubleshoot DLL load dependency issues

A selected game can automatically be started within [Dependencies](https://github.com/360900/tinkergame/wiki/Dependencies-Program)
either by enabling "Dependencies dll debug" in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)/[Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config) or by simply putting the game into the "Dependencies" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections).

If the program is not found *(in the [Downloads](https://github.com/360900/tinkergame/wiki/Downloads) directory)*, the latest release will be automatically downloaded and extracted first.
Depending on the game exe architecture, the corresponding debugger version *(x32 or x64)* will be used to open the game exe.

With `DEPSAUTOUP` enabled _(in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu))_, **tinkergame** always checks for online program updates and installs them automatically if available.


