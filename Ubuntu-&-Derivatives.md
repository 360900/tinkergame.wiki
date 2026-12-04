# [Ubuntu & Derivatives](https://github.com/360900/tinkergame/wiki/Ubuntu-&-Derivatives)

This also applies to Ubuntu-based distributions such as Pop!_OS and Linux Mint.

Install the dependencies:

```sh
sudo apt install bash make git wget tar unzip jq xxd x11-xserver-utils x11-utils switcheroo-control
```

Then install TinkerGame as described on [Installation](https://github.com/360900/tinkergame/wiki/Installation#install).

Ubuntu does not ship [Yad](https://github.com/360900/tinkergame/wiki/Yad) 7.2 or newer. Run `tinkergame config yad ai` to download a Yad AppImage. The AppImage needs FUSE 2: `libfuse2t64` on Ubuntu 24.04 or newer, `libfuse2` on older releases.
