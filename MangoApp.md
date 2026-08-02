# [MangoApp](https://github.com/360900/tinkergame/wiki/MangoApp)

*(Project Page: [MangoHud](https://github.com/flightlessmango/MangoHud))*


MangoApp is an application that transparently renders over gamescope. This comes with a few advantages, such as greater compatibility with games as well as communicating with gamescope features such as fsr.
__________________________
Some neat things it can currently do that couldn't be done with MangoHud are
* Display the current gamescope upscale method (For now only FSR)
* Display the current gamescope sharpen level


There are a few undocumented parameters that you can use with MangoApp; here are some of them (taken from [here](https://github.com/flightlessmango/MangoHud/blob/32cd4855689b1e908186a93471f1ce8c2f023528/src/hud_elements.h#L36=))

* `fsr` to show fsr status and sharpness
* `hide_fsr_sharpness` to hide sharpness

__________________
**NOTE**:

tinkergame will automatically enable gamescope and disable MangoHud behind the scenes when this is toggled.

Also, some options that work on MangoHud may not work here, as it may no longer be possible or needed since MangoHud is no longer injected into the game 
