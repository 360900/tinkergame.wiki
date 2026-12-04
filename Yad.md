# [Yad](https://github.com/360900/tinkergame/wiki/Yad)

*(Yad Project Page: [Yad](https://github.com/v1cont/yad))*

All GUI elements in tinkergame use yad _(>=7.2)_.

Several distributions don't have an up-to-date yad package and/or a yad package maintainer *(f.e. debian/ubuntu/mint flavours)*.
If this applies to your distribution you have the following options to fix this:
- _(find or be a maintainer for yad for your distribution)_
- [compile](#Compile-Yad) from source
- use a [custom Yad](#Custom-Yad)
- use [exodus](https://github.com/intoli/exodus) to generate a "portable" yad bundle from another distro which has yad

_(for further yad related information, [this old discussion](https://github.com/sonic2kk/steamtinkerlaunch/issues/98) might be interesting)_

# Compile Yad
Compiling yad from source is not that hard.
Simply follow the upstream instructions on the [yad project page](https://github.com/v1cont/yad#building-git-version)

# Custom Yad
**tinkergame** has an option to define a yad binary directly from the command line _(see the CONFIG section of `tinkergame help`)_,
which makes a global/system-wide yad installation no longer a hard dependency _(won't change the Arch `PKGBUILD` though)_

The yad binary can be set to:
- an absolute path to a custom binary
- [Conty](https://github.com/360900/tinkergame/wiki/Conty). If not found, the latest Conty release will be downloaded automatically and a yad symlink pointing to it will be defined as yad. **Huge download!**
- a yad AppImage (see [AppImage](#AppImage))

**The yad (10.90 (GTK+ 3.24.30)) AppImage was built on Arch Linux using https://github.com/kadogo/easy-builder _(the author initially contributed the first yad AppImage used in tinkergame)_.
The built yad has built-in support for WebKit, so the AppImage is pretty big.
I won't be able to support and/or maintain custom AppImages, so you're welcome to help here!**
  
## AppImage
The AppImage option optionally accepts either a local path or a download URL:

- nothing given → **current default AppImage is downloaded/used from [here](https://github.com/sonic2kk/steamtinkerlaunch-tweaks/tags)** (built using GitHub CI)
- absolute path to a local yad AppImage → **sets the absolute path as `yad` command**
- http/s URL → **multiple options:**
  - valid URL
    - the URL ends with AppImage → the filename will be used from the URL
    - the URL does not end with AppImage → the filename will be created from `Yad-$(date +%Y%m%d)-x86_64.AppImage`
  - invalid URL → **the failed download won't be accepted, leaving the currently set `yad` command untouched**
- absolute path to an unusable file → **ignored, leaving currently set `yad` command untouched**
- invalid absolute path → **skipped and current default AppImage is downloaded/used**


- the default destination directory for downloads is `~/config/tinkergame/downloads/yadappimage/`
- the default AppImage download is sha512sum-checked
