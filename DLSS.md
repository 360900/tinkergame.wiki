# [DLSS](https://github.com/360900/tinkergame/wiki/DLSS)

By enabling `USEDLSS` in the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu)/[Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config)
or by simply putting the game into the "DLSS" [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)
all options required for DLSS are enabled automatically.

- the bundled `/usr/share/tinkergame/misc/dxvk-no-nvapiHack.conf`, which sets `dxgi.nvapiHack = False`
  is loaded automatically by DXVK, by pointing the `DXVK_CONFIG_FILE` to it
- sets `PROTON_ENABLE_NVAPI=1`
- sets `PROTON_HIDE_NVIDIA_GPU=0`

Also check [Raytracing](https://github.com/360900/tinkergame/wiki/Raytracing) _(works on Nvidia and AMD)_

Test result by @Bananaman _([via](https://github.com/sonic2kk/steamtinkerlaunch/issues/384#issuecomment-1012284661))_

- Without setting anything in TinkerGame: I do not see DLSS in game.
- Enabled the "Use DLSS" checkbox (I didn't enable "Use NVAPI"): DLSS is visible in the game and I can use it. I confirm that it works. When I set it to lowest quality, I got a very blurry image, and when I set it to max quality, I got a sharp image.
