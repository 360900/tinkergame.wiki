# [Game Screen Resolution](https://github.com/360900/tinkergame/wiki/Game-Screen-Resolution)

Automatically change the screen resolution before a game starts and switch back to the previous resolution when it ends.

By choosing `Game Screen Resolution` in the dropdown menu in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu),
TinkerGame automatically changes the resolution to that size before the game starts and switches it back to the previous resolution afterwards.
If the value is none, the function is skipped.
The available resolutions are determined using xrandr, and the resolution switch itself is also done with xrandr.
This function is especially useful for games that do not work with [GameScope](https://github.com/360900/tinkergame/wiki/GameScope).
