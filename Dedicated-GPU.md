# [Dedicated GPU](https://github.com/360900/tinkergame/wiki/Dedicated-GPU)

*(in the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu) Quick settings, the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) and the [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config))*
- `USEPRIMERUN`: set to 1 to run the game on the dedicated GPU in multi-GPU systems (AMD, Intel or NVIDIA).

TinkerGame asks [switcheroo-control](https://gitlab.freedesktop.org/hadess/switcheroo-control) which GPU is the dedicated one and exports the environment variables it lists for that GPU.
The `switcheroo-control` service has to be running: `sudo systemctl enable --now switcheroo-control`.

The "Use dedicated GPU" switch is only shown when a dedicated GPU is found.
If it is enabled for a game but no dedicated GPU is found at launch, the game runs on the default GPU.

Enabling it is also possible by adding the game to the "DedicatedGPU" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections). The old "PrimeRun" collection still works.
