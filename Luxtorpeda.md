# [Luxtorpeda](https://github.com/360900/tinkergame/wiki/Luxtorpeda)

*(Project Page: [Luxtorpeda-dev](https://github.com/luxtorpeda-dev/luxtorpeda) or untested the [main branch](https://github.com/dreamer/luxtorpeda))*

The global configs `LUXTORPEDACMD` and `LUXTORPEDAARGS` in the [Global Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Global-Config) *(f.e. via [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu))*  need to be set correctly initially.
It should not be necessary to change the default `LUXTORPEDAARGS`.

Defaults are:

- `LUXTORPEDACMD=$HOME/.local/share/Steam/compatibilitytools.d/luxtorpeda/luxtorpeda.sh`
    - Older versions of Luxtorpeda used `luxtorpeda` without an extension, but this has since changed with `v14.0.20241003-1` ([#1179](https://github.com/sonic2kk/steamtinkerlaunch/pull/1179)).
- `LUXTORPEDAARGS=wait-before-run`

which is at least valid if you installed luxtorpeda manually.

To start a game with Luxtorpeda, either set `USELUXTORPEDA` in the [Game Config](https://github.com/360900/tinkergame/wiki/Configuration-Files#Game-Config)  *(f.e. via [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu))* or put the game into the [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections) **"Luxtorpeda"**
Alternatively, duplicate the file to a different name which you want to use as collection name, ideally into `STLCOLLECTIONDIR` *(see [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections))*.
The luxtorpeda-dev team was kind enough to add a manual-download option in v20, so missing native game files are now downloaded before the actual game launch.
Therefore it is recommended to use the latest luxtorpeda-dev version.

If `USESLR` _(see [Steam Linux Runtime](https://github.com/360900/tinkergame/wiki/Steam-Linux-Runtime))_ is enabled, **tinkergame** automatically uses the `Runtime` version of Luxtorpeda.
With disabled `USESLR` the original _(EOL)_ version is used.
