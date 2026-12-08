# [Installation](https://github.com/360900/tinkergame/wiki/Installation)

Coming from SteamTinkerLaunch? TinkerGame does not read the old configuration. Read [MIGRATION.md](https://github.com/360900/tinkergame/blob/main/MIGRATION.md) first.

- [Dependencies](#dependencies)
  - [Hard Dependencies](#hard-dependencies)
  - [Optional Dependencies](#optional-dependencies)
- [Install](#install)
  - [Installer](#installer)
  - [ProtonPlus](#protonplus)
  - [Development Version](#development-version)
- [Steam Deck](#steam-deck)
- [Steam Flatpak](#steam-flatpak)
- [Uninstall](#uninstall)

## Dependencies
A native Steam installation is required.

### Hard Dependencies

| Package | Notes |
| ------- | ----- |
| `bash` | |
| `make` | Used by the installer. |
| `yad` | Version 7.2 or newer. See [Yad](https://github.com/360900/tinkergame/wiki/Yad) if your distribution ships an older one. |
| `git` | |
| `wget` | |
| `tar`, `unzip` | |
| `jq` | |
| `xxd` | Part of `vim` on some distributions. |
| `xprop`, `xrandr`, `xwininfo` | `x11-utils` and `x11-xserver-utils` on Debian/Ubuntu. |
| `switcheroo-control` | Finds the [dedicated GPU](https://github.com/360900/tinkergame/wiki/Dedicated-GPU). On PCs with more than one GPU, the installer and TinkerGame offer to install it and enable its service. cardwire, which replaces it on Bazzite, works too. |

Arch:
```sh
sudo pacman -S bash make yad git wget tar unzip jq xxd xorg-xprop xorg-xrandr xorg-xwininfo switcheroo-control
```

Fedora:
```sh
sudo dnf install bash make yad git wget tar unzip jq xxd xprop xrandr xwininfo switcheroo-control
```

Debian/Ubuntu:
```sh
sudo apt install bash make git wget tar unzip jq xxd x11-xserver-utils x11-utils switcheroo-control
```

openSUSE:
```sh
sudo zypper install bash make git wget tar unzip jq xxd xprop xrandr xwininfo switcheroo-control
```

Debian, Ubuntu and openSUSE do not ship Yad 7.2 or newer. After installing TinkerGame, run `tinkergame config yad ai` to download a Yad AppImage, see [Yad](https://github.com/360900/tinkergame/wiki/Yad). The AppImage needs FUSE 2: `libfuse2t64` on Debian 13 and Ubuntu 24.04 or newer, `libfuse2` elsewhere.

### Optional Dependencies
Only needed for the features that use them. They can be installed at any time.

| Package/Program | Used for | Wiki Page |
| --------------- | -------- | --------- |
| [7-Zip](https://www.7-zip.org/) or `bsdtar` (libarchive) | Extracting [Mod Organizer 2](https://github.com/360900/tinkergame/wiki/Mod-Organizer-2) and [SpecialK](https://github.com/360900/tinkergame/wiki/SpecialK) archives. | |
| [Boxtron](https://github.com/dreamer/boxtron) | Running DOSBox games natively. | [Boxtron](https://github.com/360900/tinkergame/wiki/Boxtron) |
| [GameMode](https://github.com/FeralInteractive/gamemode) | Feral's game optimizations. | [GameMode](https://github.com/360900/tinkergame/wiki/GameMode) |
| [Gamescope](https://github.com/ValveSoftware/gamescope) | Running games in an isolated Xwayland instance. | [GameScope](https://github.com/360900/tinkergame/wiki/GameScope) |
| [GDB](https://www.gnu.org/software/gdb/) | Debugging games. | [Gdb](https://github.com/360900/tinkergame/wiki/Gdb-Support) |
| [ImageMagick](https://imagemagick.org/) | [Game Icons](https://github.com/360900/tinkergame/wiki/Game-Icons) for [Game Desktop Files](https://github.com/360900/tinkergame/wiki/Game-Desktop-Files). | |
| [libnotify](https://gitlab.gnome.org/GNOME/libnotify) | Desktop notifications. | [Notifier](https://github.com/360900/tinkergame/wiki/Notifier) |
| [MangoHud](https://github.com/flightlessmango/MangoHud) | Performance overlay. | [MangoHud](https://github.com/360900/tinkergame/wiki/MangoHud) |
| [net-tools](https://net-tools.sourceforge.io/) | Network monitoring. | [Network Monitoring](https://github.com/360900/tinkergame/wiki/Network-Monitoring) |
| [Nyrna](https://github.com/Merrit/nyrna) | Suspending games. | [Nyrna](https://github.com/360900/tinkergame/wiki/Nyrna) |
| [obs-vkcapture](https://github.com/nowrep/obs-vkcapture) | Capturing games in OBS Studio. | [obs-vkcapture](https://github.com/360900/tinkergame/wiki/obs-vkcapture) |
| [pev](https://pev.sourceforge.io/) | Analysing game executables. | [PEV](https://github.com/360900/tinkergame/wiki/PEV-PE32-file-analysis) |
| [ReplaySorcery](https://github.com/matanui159/ReplaySorcery) | Instant replays. | [ReplaySorcery](https://github.com/360900/tinkergame/wiki/ReplaySorcery) |
| [rsync](https://rsync.samba.org/) | Backing up the `steamuser` folder of a prefix. | [Backup Support](https://github.com/360900/tinkergame/wiki/Backup-Support) |
| [ScummVM](https://www.scummvm.org/) | Running ScummVM games natively via [Roberta](https://github.com/dreamer/roberta). | [Roberta](https://github.com/360900/tinkergame/wiki/Roberta) |
| [strace](https://strace.io/) | Tracing games. | [Strace](https://github.com/360900/tinkergame/wiki/Strace) |
| [usbutils](https://github.com/gregkh/usbutils) | Detecting a VR headset. | [Side-by-Side VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR) |
| [vkBasalt](https://github.com/DadSchoorse/vkBasalt) | Vulkan post-processing shaders. | [vkBasalt](https://github.com/360900/tinkergame/wiki/vkBasalt) |
| [vr-video-player](https://git.dec05eba.com/vr-video-player) | Playing games in VR. | [Side-by-Side VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR) |
| [Wine](https://winehq.org/) | Running games with system Wine. | [Wine](https://github.com/360900/tinkergame/wiki/Wine) |
| [Winetricks](https://github.com/Winetricks/winetricks) | Installing Winetricks verbs into prefixes. | [Winetricks](https://github.com/360900/tinkergame/wiki/Winetricks) |
| [xdg-utils](https://www.freedesktop.org/wiki/Software/xdg-utils/) | Opening URLs, folders and files. | |
| [xdotool](https://github.com/jordansissel/xdotool) | Toggling, picking and pausing game windows on X11, used by IGCS, the UUU patch and side-by-side VR. | |

## Install

### Installer
Download the [latest release](https://github.com/360900/tinkergame/releases/latest), extract it, and run the installer from the extracted folder:

```sh
./install.sh
```

It asks whether to install for the current user (recommended, no root rights) or system-wide. Pass `--user` or `--system` to skip the question. For a user install, make sure `~/.local/bin` is in `PATH`.

The installer registers TinkerGame as a [Steam Compatibility Tool](https://github.com/360900/tinkergame/wiki/Steam-Compatibility-Tool). Restart Steam, then select TinkerGame in a game's compatibility settings. If the registration is missing, restore it with `tinkergame compat add`. For native Linux games, see [Steam Launch Option](https://github.com/360900/tinkergame/wiki/Steam-Launch-Option).

### ProtonPlus
[ProtonPlus](https://github.com/Vysp3r/ProtonPlus) 0.6.9 or newer can install and update TinkerGame for native Steam outside SteamOS. The hard dependencies must still be installed.

ProtonUp-Qt installs upstream SteamTinkerLaunch, not TinkerGame.

### Development Version
To try unreleased changes, clone the repository and run `./install.sh` from it:

```sh
git clone https://github.com/360900/tinkergame.git
cd tinkergame
./install.sh
```

## Steam Deck
In Desktop Mode, download TinkerGame, open a terminal in its folder, and run `./tinkergame`. It installs itself to `~/tg`, downloads its own dependencies, and registers as a compatibility tool.

Steam Deck support gets little testing. See [Steam Deck](https://github.com/360900/tinkergame/wiki/Steam-Deck).

## Steam Flatpak
TinkerGame does not support Flatpak Steam. See [Steam Flatpak](https://github.com/360900/tinkergame/wiki/Steam-Flatpak).

## Uninstall
Run `./uninstall.sh` from the downloaded folder. It removes every TinkerGame installation it finds and the Steam compatibility tool, and keeps your settings and downloads unless you add `--purge`.

Installations managed by ProtonPlus can also be removed from ProtonPlus.
