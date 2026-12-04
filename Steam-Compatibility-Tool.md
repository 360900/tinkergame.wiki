# [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool)

## Overview
To use TinkerGame as a Steam Compatibility Tool, register it from the command line *(see `tinkergame help`)*. If TinkerGame is not on your PATH, you can run the script by its full path. Once added, Steam will need to be restarted for TinkerGame to become available, as with any other third-party compatibility tool. 

When TinkerGame is selected as the compatibility tool for a game, Steam will **always** download the **Windows** release. The Proton version to use with a game can be selected from the Game Menu within TinkerGame.

If you want to use TinkerGame with a native Linux game, use the [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option) instead.

## Command-Line Usage
TinkerGame can be configured as a Steam Compatibility Tool with the built-in [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) options *(see `tinkergame help`)*. They can:
- add TinkerGame to the Steam `compatibilitytools.d` folder
- remove TinkerGame from the Steam `compatibilitytools.d` folder
- check whether TinkerGame is installed as a Compatibility Tool and where its symlink points

Adding it creates a TinkerGame directory inside Steam's `compatibilitytools.d` folder and:
- symlinks the `tinkergame` script into it (from wherever it was installed, such as `/usr/bin/tinkergame`, `~/.local/bin/tinkergame` or `~/tg/prefix/tinkergame`)
- writes a `toolmanifest.vdf` containing the commandline Steam needs to launch TinkerGame
- writes a `compatibilitytool.vdf` describing the tool to Steam, including the internal name `Proton-tg` (used for Non-Steam shortcut assignments too)

The `Generic` menu entry `Steam-Tools`/`add as Steam Compatibility Tool` does the same thing from inside the GUI.

## Global Usage
It is possible to use TinkerGame globally as the default compatibility tool if you want, though users in the past have reported that this may not work ([#278 (comment)](https://github.com/sonic2kk/steamtinkerlaunch/issues/278#issuecomment-932826852)), likely due to a Steam client bug.

If you run into this issue, you can fix it manually by opening the `/path/to/steam/config/config.vdf` file, and updating the `name` field for the `0` entry under `CompatToolMapping`. This block of the config file defines which AppIDs use which compatibility tools (determined by the `name` field). In this case, `0` refers to the default compatibility tool, and the `name` field should be updated to `Proton-tg`, which is the internal name defined in the `compatibilitytool.vdf` that TinkerGame writes when it is added as a compatibility tool:
```
"CompatToolMapping"
{
	"0"
	{
		"name"		"Proton-tg"
		"config"		""
		"Priority"		"75"
	}
}
```
