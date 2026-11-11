# [Standalone-Launcher](https://github.com/360900/tinkergame/wiki/Standalone-Launcher)

**barely tested**

**tinkergame** can be used to start any linux or windows program completely standalone without using Steam at all.
Every game uses its own configuration files and has all features available like a regular Steam game.
As usual the [Wait Requester](https://github.com/360900/tinkergame/wiki/Wait-Requester) opens before the actual program launch.

The "unique" AppID used always has 12 digits, where start and stop are always '99'
and the remaining 8 digits in the middle are generated from the filename of the executable used
_(appending '1' when the name is too short)_


Launching any program through **tinkergame** is easy
and can be done via [command line](#command-line) or via [GUI](#GUI)

## command line
To trigger the standalone launch of any program simply start
**tinkergame** with the standalone launch command _(see `tinkergame help`)_ followed by one of:
- an absolute path to a windows or linux program
- the title of a previously started program _(by default the exename)_
- the AppID of a previously used program

The exe used for an already existing installation can be changed by simply appending the absolute path to the new executable
to either the title or AppID.
 _(the new exe will be stored as default exe, so no need to do that a second time)_

## GUI
When starting the standalone launcher in GUI mode _(see `tinkergame help`)_,
a menu opens where any previously added standalone game can be easily picked and started with one click.

## editor
When starting the standalone launcher in editor mode, optionally with an AppID or title _(see `tinkergame help`)_,
a menu opens where the following parameters can be changed for an already installed game:

- Game executable
- Game name
- Keep game name
- Compatdata dir
- Game Icon

See also [Standalone-Proton](https://github.com/360900/tinkergame/wiki/Standalone-Proton)
for a similar solution.
