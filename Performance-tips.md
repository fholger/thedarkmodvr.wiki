# Performance tips

## General recommendations

Please understand that TDM is built on a rather old engine that was designed for different hardware and also for a different kind of levels than some fan missions feature. As such, it does not offer the same performance-to-visual-fidelity you may be used to from more modern games. In fact, depending on the missions you play and the scenes in them, the game may reproject even on the most powerful GPU.

Therefore:

* start with conservative settings and disable any supersampling or anti-aliasing in your runtime (e.g. SteamVR) and in-game. You can cautiously increase those if you feel that you have some headroom in the missions you play.
* choose stencil shadows (shadow mapping is currently broken in VR) and *do not* enable soft shadows, as they tank performance!
* *do not* enable Ambient Occlusion, as it tanks performance! The effect isn't nearly as important in VR as it is in the flat game, anyway.
* you can choose 64 bit color precision and enable Bloom if you like, the overhead is negligible. Only if you really need that last bit of headroom to avoid reprojection you can try to disable Bloom.
* if you are in a tight spot performance-wise, consider under-sampling and reducing the FBO resolution in the menu.