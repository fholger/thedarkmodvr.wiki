# Known issues

* some full-screen effects do not render to the eyes, but instead only to the UI overlay in front of you (e.g. when entering the spirit world in the FM "A House of Locked Secrets")
* the spyglass does not work in VR
* shadow maps are currently broken in VR (stick to hard stencil shadows)
* the OpenXR backend performs poorly with SteamVR at the moment. You can remedy this by setting `r_useBindlessTextures` to 0 (see [Advanced settings](https://github.com/fholger/thedarkmodvr/wiki/Advanced-settings)) and restarting the game.