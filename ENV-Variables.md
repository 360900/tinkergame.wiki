# [ENV Variables](https://github.com/360900/tinkergame/wiki/ENV-Variables)

Any user defined custom variable can be easily added either [per-game](#per-game) or [globally](#global) for every game.

## per-game

The variable simply needs to be added to the corresponding config file in `~/.config/tinkergame/gamecfgs/customvars/${SteamAppid}.conf`
The config is automatically created on game launch and is immediately available for configuration in the [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu)
The config is automatically sourced before the actual game launch _(in fact already before a possible [Custom Program](https://github.com/360900/tinkergame/wiki/Custom-Program) launch)_

## global

The variable simply needs to be added to the corresponding config file in `~/.config/tinkergame/gamecfgs/customvars/global-custom-vars.conf`
The config is automatically created on game launch and is immediately available for configuration in the [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu)
The config is automatically sourced before the actual game launch _(in fact already before a possible [Custom Program](https://github.com/360900/tinkergame/wiki/Custom-Program) launch)_
The [per-game](#per-game) config is loaded after the global one, allowing global variables to be overridden per game.
