# [Proton Versions](https://github.com/360900/tinkergame/wiki/Proton-Versions)

**switch between Proton-Versions, automatically download custom Proton builds...**

A specific Proton version can be easily selected per game by simply choosing one from an auto-generated dropdown menu in
the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu).
**The selected Proton version is only used when tinkergame is started as a [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool)
and ignored when tinkergame is used as a [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option).**

The list of available Proton versions is generated on the first **tinkergame** launch *(in `/dev/shm`)* and recreated whenever a new Proton version is added on the fly.

**tinkergame** searches the following sources for Proton versions to generate the list:
- user installed compatibility tools *(~/.steam/steam/compatibilitytools.d/)*
- system-wide compatibility tools *(/usr/share/steam/compatibilitytools.d)*
- official proton versions installed via Steam in default SteamLibrary *(~/.steam/steam/steamapps/common/)*
- official proton versions installed via Steam in additional SteamLibrary Paths *(the additional paths are extracted from ~/.steam/steam/config/config.vdf)*
- a [custom Proton List](#custom-proton-list)

##### Custom Proton List
The optional custom Proton List `CUSTOMPROTONLIST` in [`STLCFGDIR`](https://github.com/360900/tinkergame/wiki/Configuration-Files#User-Configuration)
is used as an additional source for custom Proton versions for inclusion in the auto-generated Proton version (dropdown) list.

###### Adding Entries to the Custom Proton List

There are several methods to add new entries to the list
*(besides editing it manually / via [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu))*:

###### Adding local Custom Proton
a locally installed Custom Proton can be added
- via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) *(see the PROTON section of `tinkergame help`)*
  *(accepting an absolute path to a proton executable as optional argument)*

A `proton` file can be selected via a file-requester
and an optional "proton version name" can be entered in a separate field.

###### [Download Custom Proton](https://github.com/360900/tinkergame/wiki/Download-Custom-Proton)

###### Missing Proton version
If the Proton version set with `USEPROTON` in a game config or tweak isn't installed, **tinkergame** uses the newest installed version of the same series *(for GE builds, the newest installed GE build)* and saves it to the game config.
If there is none, it uses the newest official Proton when `AUTOLASTPROTON` is enabled, or asks which version to use.
A missing Proton Experimental is replaced by the installed one.

###### Switching the Proton version for all games using **tinkergame**
This can be simply done via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line), by setting the `USEPROTON` option for all games at once *(see `tinkergame help`)*.
