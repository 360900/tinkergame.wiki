# [Proton Kill-Switch](https://github.com/360900/tinkergame/wiki/Proton-KillSwitch)

When starting a [Proton](https://github.com/360900/tinkergame/wiki/Proton) game **tinkergame**
automatically generates a Kill-Switch script *(under `/dev/shm/tinkergame/KillSwitch`)*
which stops the started Proton game immediately by stopping its `wineserver`.
This works very well and closes all game processes reliably.

The script can be called from anywhere *(for example, I have it on my Steam Deck)*,
but it is also available as `Kill Proton Game` menu entry in the [Tray-Icon](https://github.com/360900/tinkergame/wiki/Tray-Icon).


