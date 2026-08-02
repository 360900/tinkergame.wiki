# [PrimeRun](https://github.com/360900/tinkergame/wiki/PrimeRun)

*(in [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu) and [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config))*
- `USEPRIMERUN`: set to 1 to enable PrimeRun support for a game.

When enabled the following variables are exported automatically:
- `__NV_PRIME_RENDER_OFFLOAD=1`
- `__VK_LAYER_NV_optimus=NVIDIA_only`
- `__GLX_VENDOR_LIBRARY_NAME=nvidia`

_(idea taken from [r/TinkerGame](https://www.reddit.com/r/TinkerGame/comments/up98nw/primerun/))_

Enabling PrimeRun is also possible by simply adding the game to the "PrimeRun" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections).
