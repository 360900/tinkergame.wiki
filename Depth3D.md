# [Depth3D](https://github.com/360900/tinkergame/wiki/Depth3D)

*(Project Page: [Depth3D](https://github.com/BlueSkyDefender/Depth3D))*

Mostly useful in combination with [SBS-VR](https://github.com/360900/tinkergame/wiki/Side-by-Side-VR).
Set `RESHADE_DEPTH3D` to 1 to install [ReShade](https://github.com/360900/tinkergame/wiki/ReShade) Depth3D Shader into the game directory.
If `CLONE_DEPTH3D` is set to 1, the git repository will be automatically cloned/pulled (only when `RESHADE_DEPTH3D=1`) to `DEPTH3DSRCDIR` in [Downloads](https://github.com/360900/tinkergame/wiki/Downloads)

With `RESHADE_DEPTH3D` enabled, the `Overwatch.fxh`, `SuperDepth3D.fx`, and `SuperDepth3D_VR+.fx` files from Depth3D are copied to the game directory.
When the game has started, just create an initial profile by selecting the autodetected `SuperDepth3D_VR+.fx`.
The Depth3D Shader is automatically deactivated if an HMD wasn't detected or if VR mode was stopped, and re-enabled on success.

See also [Shader Management](https://github.com/360900/tinkergame/wiki/Shader-Management)
