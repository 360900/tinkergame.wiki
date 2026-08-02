# [Game-Launch-Speed](https://github.com/360900/tinkergame/wiki/Game-Launch-Speed)

**TinkerGame** has quite a lot to check at startup, but once everything is configured, several option checks can be disabled *(per game)*
to speed up the actual game start process.
Here are some examples that notably improve start times *(all settings can be configured in the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu))*
- set `WAITEDITOR` to `0` [Wait requester](https://github.com/360900/tinkergame/wiki/Wait-Requester)
- set `CHECKCOLLECTIONS` to `0` if the game has no [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections) tweaks anyway
- set `SAVESETSIZE` to `0` when all windows have their optimal [GUI Window Size](https://github.com/360900/tinkergame/wiki/Gui-Window-Size)
- *(IMHO)* games start much faster when **TinkerGame** is configured as [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool) instead of [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option).
  The reason is simply that the [Steam Linux Runtime](https://github.com/360900/tinkergame/wiki/Steam-Linux-Runtime) isn't loaded when using a [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool).
