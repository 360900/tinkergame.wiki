# [Proton Autoupdate](https://github.com/360900/tinkergame/wiki/Proton-Autoupdate)

Both regular and custom (GE-Proton, CachyOS Proton) Proton versions can be automatically updated if the corresponding option is set:

# GE-Proton and CachyOS Proton

`AUTOBUMPGE` _(="Keep custom Proton up to date")_ in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) is enabled by default.
When the game uses a GE-Proton or CachyOS Proton build, **tinkergame**
- checks upstream for a newer build of the same family once a day at most, and downloads it into `compatibilitytools.d` (older builds are kept)
- switches the current game to the newest installed build of that family

Rolling builds such as "Proton-GE Latest" and Valve's own Proton builds are left alone. Steam updates Valve's builds itself.

# regular Proton

Optionally enable version bumps of regular Proton versions per game by enabling `AUTOBUMPPROTON` _(="Auto last Proton")_ in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)
When enabled **tinkergame**
- updates the Proton version used for the current game automatically to the latest official/regular Proton version if the currently used Proton is an official one

