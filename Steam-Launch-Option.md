# [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option)

## Overview
Steam gives users the option of entering some custom options to prepend or append to a game's launch. This can be set under the game properties in the "Launch Options" section. Usually this field is used to add [Game Command Line Arguments](https://github.com/360900/tinkergame/wiki/Game-Command-Line-Arguments) to a game's launch, and these vary between games, game engines and so on.

In our case, this is used to launch **native Linux games** with TinkerGame.

For using TinkerGame with Windows/Proton games, you should use the [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool) option.

## Usage
TinkerGame can be set as a launch option, meaning you do not have to force TinkerGame as a compatibility tool or add it as a compatibility tool. Using TinkerGame as a launch option is intended for use **only with native Linux games**. Though it may work with Proton games, this is not advised or supported. TinkerGame offers the launch option for native Linux games because forcing TinkerGame as a compatibility tool will download the Windows release of a game, and so offering a launch option means you can leverage TinkerGame with native Linux games.

To use TinkerGame as a launch option, simply add `tinkergame %command%` to your native Linux game's launch options.

![TinkerGame launch option](https://user-images.githubusercontent.com/7917345/197295796-0d62b5d3-b1ec-4891-8a57-6c9a379910f3.png)

If you are using multiple launch options, you can instead set these within TinkerGame by setting [Game Command Line Arguments](https://github.com/360900/tinkergame/wiki/Game-Command-Line-Arguments) from the [Game Menu](https://github.com/360900/tinkergame/wiki/Game-Menu).

If you installed via **[ProtonUp-Qt](https://github.com/360900/tinkergame/wiki/ProtonUp-Qt)**, you may have to add the launch option with the path to its installation. The following should work: `$HOME/tg/prefix/tinkergame %command%`.

On [Steam Deck](https://github.com/360900/tinkergame/wiki/Steam-Deck) in Game Mode there may be issues using TinkerGame as a launch option ([#630](https://github.com/sonic2kk/steamtinkerlaunch/issues/630)). It should work fine in Desktop Mode however.

### Note on Steam Linux Runtime
By default, TinkerGame enables the Steam Linux Runtime if it is installed and available for all games **including** native Linux games, which is not the default behaviour when running without TinkerGame.

For Windows games, Proton 5.13 and up are intended to be used with the Steam Linux Runtime. It checks the required version defined in its `toolmanifest.vdf` under `require_app_id`. On Steam Deck, Deck Verified Native Linux games **will** use the Steam Linux Runtime by default, but this is **not** the case on the Linux Desktop, where the default behaviour is to just launch the executable.

Using the Steam Linux Runtime by default is _usually_ fine and can actually fix compatibility with a significant number of native Linux games. But if you don't want to use the Steam Linux Runtime, or if it breaks compatibility with a specific game, you can disable it under the Game Menu.

## Why Only Native Linux Games?
The way newer versions of the Steam client append their internal launch options to games (specifically Steam Linux Runtime options) means you are very likely to run into issues using the launch option for Proton games. You *may* be able to get around this by disabling the Steam Linux Runtime from the TinkerGame Game Menu, but this is not guaranteed and you should use the compatibility tool option for Proton games.

The functionality between the Steam Launch Option and Compatibility Tool should be identical, so use the one that best fits your game.