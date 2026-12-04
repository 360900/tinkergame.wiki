# [Shader-Management](https://github.com/360900/tinkergame/wiki/Shader-Management)

**tinkergame** has a built in shader management with the following features:
- [Shader Repos](https://github.com/360900/tinkergame/wiki/Shader-Repositories): Global list of shader repos to use

- Game Shader Selection Menu (controls what shaders are installed per game)
  - all checked shader repos will be installed into the current game directory using symlinks
  - all unchecked shader repos will be removed from the current game directory using symlinks
  - all installed shader repos which belong to a blocked repo *(see [Shader Repos](https://github.com/360900/tinkergame/wiki/Shader-Repositories))* are removed automatically
  - The Shader Selection Menu can be started
    - via [Command Line](https://github.com/360900/tinkergame/wiki/Command-Line) _(with any directory as destination path)_
    - directly from the "ReShade shaders for this game" row in the Look tab of the [Main Menu](https://github.com/360900/tinkergame/wiki/Main-Menu)
    - automatically before game start
    - via [Tray-Icon](https://github.com/360900/tinkergame#Tray-Icon) _(so Shaders could be installed while the game is already running)_
- for games with launchers not being in the same path as the actual game exe the destination path can be overridden _(used for both Shaders and [ReShade](https://github.com/360900/tinkergame/wiki/ReShade))_
- added ShaderMenu Steam Collection which installs [ReShade](https://github.com/360900/tinkergame/wiki/ReShade) into the game directory and opens the Shader Selection Menu
- additional files required by installed Shaders (f.e. textures) are automatically installed as well into the game directory

![shader dialog](https://github.com/frostworx/repo-assets/blob/master/pics/shader-dialog.jpg)

The following _(slightly modified)_ test by @Bananaman _([via](https://github.com/sonic2kk/steamtinkerlaunch/issues/383#issuecomment-1012444942))_ might help to understand better how **tinkergame** integrates ReShade and the Shaders: 

## Enable "ReShade install":

The DLLs are installed with `d3d9.dll_off` `d3dcompiler_47.dll_off` `dxgi.dll_off` `ReShade.txt_off`.

ReShade.txt_off contains:

```
d3d9.dll
d3dcompiler_47.dll
dxgi.dll
```

There is no reshade.ini and no shader folder.

So it properly installed itself in a disabled state.

## Enable "ReShade install" and "ReShade enable":

- All files above are renamed, removing the `_off` suffix.
- `ReShade.ini` is created with this content:

```
[GENERAL]
EffectSearchPaths=.\reshade-shaders\Shaders
TextureSearchPaths=.\reshade-shaders\Textures
PreprocessorDefinitions=RESHADE_DEPTH_LINEARIZATION_FAR_PLANE=1000.0,RESHADE_DEPTH_INPUT_IS_UPSIDE_DOWN=0,RESHADE_DEPTH_INPUT_IS_REVERSED=1,RESHADE_DEPTH_INPUT_IS_LOGARITHMIC=0
```

## Opening "ReShade shaders for this game" in the Look tab of the Main Menu:

- It first downloads all shaders. (Trying this later on a different game was instant, no need to download the shaders again for the next game, nice.)
- The new GUI for selecting shaders is perfect, with entire collections enabled/disabled at once.
- There is a subfolder `reshade-shaders/enabled` which contains files that tell you which shader collections are enabled.
- All files in the Shaders and Textures directories are symlinks to a universal location. Awesome!

## Deleting some "Game Shaders" via TinkerGame:

- It lists the ones I had enabled previously.
- Disabling some of them removes those symlinks from the game's shader directory. Great.

## Unchecking "Reshade enable" again:

- All files are now marked `_off`, `d3d9.dll_off` `d3dcompiler_47.dll_off` `dxgi.dll_off` `ReShade.ini_off` `ReShade.txt_off`
- `ReShade.txt_off` contains:

```
d3d9.dll
d3dcompiler_47.dll
dxgi.dll
```

## Unchecking "Reshade install" again:

- All of the files remain: `d3d9.dll_off` `d3dcompiler_47.dll_off` `dxgi.dll_off` `ReShade.ini_off` `ReShade.txt_off` `reshade-shaders (directory)`
- I guess the install isn't meant to be reversible. That's okay. Disabling is good enough.

## Everything is great. 
