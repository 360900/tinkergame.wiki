# [Frame Generation](https://github.com/360900/tinkergame/wiki/Frame-Generation)

*(Project Page: [MAKO](https://github.com/eugeniosegala/MAKO))*

TinkerGame adds generated frames and upscaling to any Vulkan game, including DirectX games through Proton, with the MAKO Renderer Vulkan layer. It works like Lossless Scaling on Windows.

## Enabling
*(in the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu) and [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config))*

Turn on **Frame generation (MAKO)** (`USEMAKO`) in the Play tab, or in the **Frame generation and upscaling** menu of the Look tab. From the command line: `tinkergame game mako <SteamAppID>`.

The first game started with it installs MAKO Renderer into `~/.local`. An installed `mako-render` package or MAKO Decky is used instead. MAKO Renderer is x86_64 only.

## Frame generation
- **Mode** (`MAKOFG`): `fixed` shows **Multiplier** (`MAKOMULT`, 2-5) frames per real frame. `adaptive` generates as many frames as needed to reach **Adaptive target FPS** (`MAKOTARGET`, `auto` is the refresh rate), at most **Adaptive max multiplier** (`MAKOMAXMULT`). `off` keeps only upscaling.
- **Real FPS cap** (`MAKOFPSCAP`): caps the game's own frame rate. `auto` caps a fixed multiplier at refresh rate / multiplier, e.g. 72 FPS at 2x on 144 Hz, which keeps generated frames evenly paced. `0` turns it off.
- **Model** (`MAKOMODEL`): `mako-fg` is MAKO's own model. `lsfg` and `lsfg-performance` use the Lossless Scaling models and need Lossless Scaling installed through Steam.
- **MAKO FG quality** (`MAKOQUALITY`) and **Flow scale** (`MAKOFLOW`): trade image quality for GPU time. **Ultra performance** (`MAKOULTRA`) is the lightest preset, for handhelds.

## Upscaling
- **Upscaler** (`MAKOSCALE`): `mako` (MAKO Scaler), `native` (linear), `ls1` and `ls1-performance` (Lossless Scaling LS1) or `none`.
- **Scale factor** (`MAKOSCALEFACTOR`): output size per rendered size, e.g. 1.5 renders 1440p for a 4K screen.
- **Sharpness** (`MAKOSHARP`) and **Supersampling** (`MAKOSUPERSAMPLE`).

## Extras and compatibility
- **Performance overlay** (`MAKOOVERLAY`), **Anti-Lag** (`MAKOANTILAG`) and **GPU headroom** (`MAKOHEADROOM`).
- **HDR** (`MAKOHDR`) and **Keep the Steam overlay** (`MAKOSTEAMOVERLAY`): MAKO hides both by default.
- **Frame rate changes** (`MAKOCADENCE`), **Swapchain compatibility** (`MAKOSWAPCOMPAT`) and **Mailbox presentation** (`MAKOMAILBOX`): only for games that stutter, fail to start or hang with frame generation.

Most changes in the menu apply at once to a running game.

TinkerGame writes the settings to `~/.config/tinkergame/mako/<SteamAppID>.toml` and leaves MAKO's own configuration untouched.

## MangoHud
With frame generation, MAKO adds [MangoHud](https://github.com/360900/tinkergame/wiki/MangoHud) itself. MAKO can't run MangoHud together with [vkBasalt](https://github.com/360900/tinkergame/wiki/vkBasalt), so TinkerGame turns MangoHud off for games that use both.

## Updates
TinkerGame checks for a new MAKO Renderer at most once a day when a game starts with it, and updates the copy it installed. Turn this off with **Keep MAKO Renderer up to date** (`MAKOAUTOUPDATE`) in the Global Config. `tinkergame update mako` installs the newest release.
