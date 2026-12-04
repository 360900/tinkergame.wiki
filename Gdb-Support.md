# [Gdb](https://github.com/360900/tinkergame/wiki/Gdb-Support)

**The current gdb implementation is mainly untested and might even be incomplete.
Basically it seems to work correctly, but no idea how stable using gdb with wine/proton should be generally.
During basic testing I got access violations e.g. with specific games.
I can't tell if this could be fixed from the TinkerGame side; it might just as well be a problem with a specific Proton version, which also happens with [X64dbg](https://github.com/360900/tinkergame/wiki/X64dbg-Support)
Any contributions are welcome as usual _(I should stop mentioning this everywhere)_**

# Configuration
The terminal used for gdb _(`USETERM`)_ and its default command line option to directly start a command _(`TERMARGS`)_
need to be set by the user in the [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu)/[Global Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Global-Config)

The default values are 
- USETERM="xterm" _(likely the terminal emulator which is available on most systems)_
- TERMARGS="-e" _(should be valid for most terminal emulators)_


# Usage

A game can automatically be started using the debugger gdb [gdb](https://www.sourceware.org/gdb/)
either by enabling "Debug with gdb" in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)/[Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config) or by simply putting the game into the "GDB" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections).

# Functions
When enabled, gdb is activated like this:
- Required files, including a start script _(`/dev/shm/tinkergame/gdbgamerun.sh`)_ for the selected game are created/prepared
- a loop waits for the game pid while the game is started via the start script above, and a minimal gdb launch script _(`/dev/shm/tinkergame/gdbrun.sh`)_ using that PID is created and started when ready

If everything goes well, gdb opens in the selected terminal and attaches to the running game process.
When something goes wrong, it might be worth checking whether the game can be started correctly with the auto-created start script `/dev/shm/tinkergame/gdbgamerun.sh` manually
_(to find out if the problem lies in the gdb hook or in launching the game directly)_


## Special thanks
The [initial feature request](https://github.com/sonic2kk/steamtinkerlaunch/issues/378) was support for [protongdb](https://github.com/Joshua-Ashton/protongdb) by [Joshua-Ashton](https://github.com/Joshua-Ashton).
I [decided](https://github.com/sonic2kk/steamtinkerlaunch/issues/378#issuecomment-995914993) to not use it directly, but it helped a lot to get all bits and pieces together.
The [helper function](https://gist.githubusercontent.com/rbernon/cdbdc1b0e892f91e7449fcf3dda80bb7/raw/d8cf549bf751d99ed0fe515e36f99ff5c01b7287/WineReload.py) by [rbernon](https://github.com/rbernon)
that is used in protongdb is used in **TinkerGame** as well, so thanks to both authors here!

