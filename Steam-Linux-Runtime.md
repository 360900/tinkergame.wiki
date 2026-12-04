# [Steam Linux Runtime](https://github.com/360900/tinkergame/wiki/Steam-Linux-Runtime)

Introduced with proton 5.13-1, the Steam Linux Runtime is autostarted and added to the game command line parameters.

When **tinkergame** is used as a [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option)
both the Steam Linux Runtime and the [Proton](https://github.com/360900/tinkergame/wiki/Proton) version show up in the Steam Game launch command, where they can be read by **tinkergame**.
In that case, the [Steam Linux Runtime](https://github.com/360900/tinkergame/wiki/Steam-Linux-Runtime) and the [Steam Reaper](https://github.com/360900/tinkergame/wiki/Steam-Reaper) can be disabled per game in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu).

When starting **tinkergame** as a [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool) there are no Steam Linux Runtime parameters in the Steam Game launch command, so they cannot be disabled.
*(this is comparable to the [Proton](https://github.com/360900/tinkergame/wiki/Proton) version, which likewise doesn't show up as a command line parameter and is used 'under the hood')*.

See also [here](https://github.com/sonic2kk/steamtinkerlaunch/issues/324) for the following chapter:

`tinkergame` uses an old "v1" `toolmanifest.vdf` when used as a Steam Compatibility Tool.
With this old `toolmanifest.vdf`, the Steam Linux Runtime is not started at all, and `tinkergame` works as long as game requirements/dependencies are covered by globally installed packages _(I'm looking at you, gstreamer)_.

When using `tinkergame` as a [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option), the Steam Linux Runtime is loaded directly on game launch (it comes from the game launch parameters in this case),
which in turn also triggers the currently in-Steam-selected Proton _(before `tinkergame` is even touched)_.
Then the game starts regularly _(the game likely doesn't actually use SLR here; SLR just closes after its Proton launch attempt exits and tinkergame starts the game afterwards, but that is just a guess)_

With an updated v2 `toolmanifest.vdf` _(back in Steam Compatibility Tool mode)_, SLR autostarts as well, but any access to system files is rejected inside the SLR container, so `tinkergame` can't be used _(not only `/usr/share/tinkergame/ is inaccessible, but also all _(optional)_ 3rd party tools)_.
Files in `$HOME` are accessible in theory, but copying _(or symlinking if even possible)_ all `/usr/share/tinkergame/` and 3rd party tools f.e. to `~/.config/tinkergame/global/` is no sane option, because it can be restricted anytime as well.

By using the per-game option `FORCESLR` it is possible to forcefully start the game with the SLR, although it was not provided as game command line parameter, by reusing the last used SLR command `LASTSLR`, which is always automatically updated in the [Global Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Global-Config)

Both the v1 `toolmanifest.vdf` and the Steam Launch Option can be closed down upstream at any time _(assuming this is a goal when using a container)_,
which _(probably)_ would kill TinkerGame _(and of course every other tool that works similarly)_ forever.
I hope this won't happen, but IMHO it is not that unlikely.
