# [OpenVR-FSR](https://github.com/360900/tinkergame/wiki/OpenVR-FSR)

[openvr_fs](https://github.com/fholger/openvr_fsr) implements the [FidelityFX SuperResolution (FSR)](https://github.com/360900/tinkergame/wiki/FSR)
in OpenVR.

If enabling the config option `USEOPENVRFSR`, **tinkergame** automates the [openvr_fsr installation-instructions](https://github.com/fholger/openvr_fsr#installation-instructions)
in case it finds an `openvr_api.dll` somewhere in the game dir.

The source files 
- `openvr_api.dll`
- `openvr_mod.cfg`
are expected in the `~/.config/tinkergame/downloads/openvr_fsr/` directory.

If **tinkergame** doesn't find them there, it downloads the latest release from the project page and extracts it automatically.

If the installation succeeded, the `openvr_mod.cfg` file will be added automatically to the [Editor Menu](https://github.com/360900/tinkergame/wiki/Editor-Menu)
for further [configuration](https://github.com/fholger/openvr_fsr#configuration).
**tinkergame** also creates an `openvr_fsr-tinkergame-enabled.txt` in the game directory, which will be used to revert the openvr_fsr installation and recover the original `openvr_api.dll`.

OpenVR-FSR can also be enabled simply by dragging the corresponding game into the `OpenVR-FSR` [Steam Collection](https://github.com/360900/tinkergame/wiki/Steam-Collections)
