# Known issues

* some full-screen effects do not render to the eyes, but instead only to the UI overlay in front of you (e.g. when entering the spirit world in the FM "A House of Locked Secrets")
* the spyglass does not work in VR
* shadow maps are currently broken in VR (stick to hard stencil shadows)
* the OpenXR backend performs poorly with SteamVR at the moment. You can remedy this by setting `r_useBindlessTextures` to 0 (see [Advanced settings](https://github.com/fholger/thedarkmodvr/wiki/Advanced-settings)) and restarting the game.
* if the UI overlay is nowhere to be seen or your head is stuck in a wall / ceiling: please reset your seated position (SteamVR options: 'reset seated position', Oculus: recenter view), as the game requests the seated position from your runtime and uses it as the origin.