# [CrashGuess](https://github.com/360900/tinkergame/wiki/Crash-Guess)

Optionally, a requester opens when the game possibly crashed, to retry with different settings, and optionally to open a [Help-Url](https://github.com/360900/tinkergame/wiki/Help-Url)

If the per-game config `CRASHGUESS` is bigger than `0` and the Playtime after the game has exited is below `CRASHGUESS`,
a Crash-Guess requester opens, where one has the option to directly retry starting the game with different settings *(the Settings menu will (re)open)*
before the launch process exits back to Steam.
The GUI also offers the option to permanently skip that requester for the running game *(which simply sets `CRASHGUESS` to `0`)*
or simply to exit for now.

## Crash-Guess Help-Url
The same requester also has a dropdown menu, from which a [Help-Url](https://github.com/360900/tinkergame/wiki/Help-Url) can be selected to open in the browser automatically when "retry" is chosen.

![crash-guess](https://github.com/frostworx/repo-assets/blob/master/pics/crash-guess.jpg)
