# [Steamworks-Shared](https://github.com/360900/tinkergame/wiki/Steamworks-Shared)

Steam uses the Steamworks Common Redistributables (228980) *(aka `Steamworks Shared` or `CommonRedist`)* package to
collect several packages which are often dependencies for games, and install them automatically when needed.
These include, for example, multiple dotnet, vcredist or physx versions _(see [here](https://steamdb.info/app/228980/depots/))_
The automatic installation is normally done via the [Steam First Time Setup](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup), which is triggered on every game launch.

**tinkergame** offers the option to manually trigger and modify the [Steam First Time Setup](https://github.com/360900/tinkergame/wiki/Steam-First-Time-Setup),
and can also install the Steamworks Shared packages easily into any
[Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) using any [Wine](https://github.com/360900/tinkergame/wiki/Wine) version via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line).

**tinkergame steamworksshared l** _(or short tinkergame sws l)_
lists all available packages _(shipped as a static list in /usr/share/tinkergame/misc/steamworks-shared.txt`)_

**tinkergame steamworksshared i** _(or short tinkergame sws i)_
installs a package using the following additional parameters:
- <packagename> _(a valid packagename from `tinkergame sws l`)_
- <SteamAppID or pfx>x _(either a [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID) of an installed game
                       or any absolute path to a writable directory to be used as[Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) )_
- optional <wine> _(optionally an absolute path to any wine binary to be used for the installation)_


If a [SteamAppID](https://github.com/360900/tinkergame/wiki/SteamAppID) was used as parameter **tinkergame** tries to autodetect both
the [Wineprefix](https://github.com/360900/tinkergame/wiki/Wineprefix) 
and the configured [Proton](https://github.com/360900/tinkergame/wiki/Proton) -> [Wine](https://github.com/360900/tinkergame/wiki/Wine)
version and uses them.

If the wine version was not provided as optional argument and could not be determined as well,
the currently set default from the [Game Default Template Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Default-Config) is used.

_example:_
`tinkergame sws i openal /tmp/blah`
will install openal into the _(empty)_ directory `/tmp/blah` using the default [Proton](https://github.com/360900/tinkergame/wiki/Proton) -> [Wine](https://github.com/360900/tinkergame/wiki/Wine)
