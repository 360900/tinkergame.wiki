# [X64dbg](https://github.com/360900/tinkergame/wiki/X64dbg-Support)

A selected game can automatically be started within the debugger [x64dbg](https://github.com/x64dbg/x64dbg)
either by enabling "x64dbg Debug mode" in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)/[Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config) or by simply putting the game into the "x64dbg" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections).

If the debugger is not found *(in the [Downloads](https://github.com/360900/tinkergame/wiki/Downloads) directory)*, the latest snapshot will be automatically downloaded and extracted first.
Depending on the game exe architecture, the corresponding debugger version *(x32 or x64)* will be used to open the game exe.
A required [registry](https://github.com/360900/tinkergame/wiki/Registry) entry will be applied automatically before the debugger actually starts.

Be aware that the debugger can have problems with [custom Proton builds](https://github.com/360900/tinkergame/wiki/Proton)
*(at least it hung when testing with Proton-GE)*!
