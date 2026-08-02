# [FlawlessWidescreen](https://github.com/360900/tinkergame/wiki/FlawlessWidescreen)

**TinkerGame** has automatic support for [FlawlessWidescreen](https://www.flawlesswidescreen.org) _(fws)_, a tool 
"to craft fixes and patches to get games functioning correctly in UltraWide/Surround/Eyefinity gaming resolutions"

Support for `fws` can be enabled per game in the [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config)
or by adding the game into a `FWS` [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)

When enabled, **TinkerGame** will

- automatically download and extract `fws` _(into `~.config/tinkergame/downloads/flawlesswidescreen`)_
- automatically install vcrun2010 into the game `WINEPREFIX` _(required by `fws`)_
- determines the game architecture to launch the correct `fws` exe 
- start `fws` together with the game _(directly from the download directory above - no installation required)_

