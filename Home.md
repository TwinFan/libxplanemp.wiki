`libxplanemp` has a long history and many many thanks go to people like Ben Supnik, Chris Serio, Christopher Collins, Roland Winklmeier, Matthew Sutcliffe (as per Copyright), and its current maintainer kuroneko.

These pages list and partly document changes I have done in this fork. While I _try_ to maintain backward compatibility with applications basing on the [kuroneko fork](https://github.com/kuroneko/libxplanemp) I would, if need be, probably decide a bit more progressively as I am in the end not officially maintaining a public API but [LiveTraffic](https://github.com/TwinFan/LiveTraffic), for which I add features as are beneficial to this specific plugin.

## Changes to Multiplayer/AI/TCAS handling
The code regarding multiplayer handling has been refactored. Nearly all is now included in the `XPMPMultiplayerHandling`.
* **AI Priorities** replace previous hard-coded limits (horizontal and vertical distance) what to show as multiplayer planes. There are at maximum 19 slots. The lib has to make a selection, previously based on distance only.
    * Priorities are assigned per plane by the calling application via `XPMPPlanePosition_t::aiPrio`. `0` is the default. _Lower_ number means _more likely_ to be considered for multiplayer slots.
    * `aiPrio` is simply multiplied with `kAIPrioMultiplierMeters`(which is set to 10nm) and added to the actual distance. The resulting value is used for prioritising multiplayer slots.
    * For example, LiveTraffic uses this to give planes in front higher prio than to the side than in the back; and ground traffic even less priority if the user's plane is airborne.
* **Slotting**:
    * If a plane is shown as AI plane, then the lib tries to keep the plane in the same multiplayer slot as long as shown. I.e. if a plane has been shown as `sim/multiplayer/position/plane5...` once then it will be kept in slot 5. Previously, slots had been assigned based on distance to camera and kept changing as planes move. With fixed slots it is easier for other plugins to following one specific plane. E.g., the standard X-Plane map now shows the flown path.
    * The downside is, that a slot can be "empty" if the plane in it has disappeared and no replacement is yet available. The lib sets local coordinates `x=y=z=9999999.9` in this case, not `0`! `0` is a totally valid location. `9999999.9` is in outer space. So if you need to check for an empty slot check for `x/y/z >= 9000000`.
    * The lib sets the number of used AI aircraft to the highest slot index used. As an extreme case, it could report `19` while only one active plane sits in slot 19.
* Coordinates reported on the multiplayer dataRefs are now one drawing frame _ahead_ of what is used to position rendered planes. This is effectively achieved by _delaying_ the position used for rendering (see `XPMPGetPlaneData`) While this might sound weird, it supports camera plugins, which base on the multiplayer coordinates to position a camera relative to a multiplayer plane.
    * For rendering, the camera position must be known _first_, so camera plugins are asks early in the drawing cycle where the camera sits.
    * They use what they have at this point in time to position the camera, which are multiplayer locations calculated in the _previous_ cycle.
    * _During_ the cycle, the lib asks the application for new coordinates. Usually, the application provides _updated_ coordinates for moving planes. This new coordinates don't exactly match the camera location.
    * This would not be a big issue if every drawing frame would be of exactly equal length...but they aren't. And as each frame has a tiny bit different length the camera is off by _varying_ distances. And these variations are visible as jittering planes when viewed closely with such camera plugins.
    * Now the _next_ position is reported in the multiplayer dataRefs, the camera plugins picks up the _next_ location, calculates its camera position based on it, and the multiplayer planes are positioned right there. No jitter.
* All `sim/multiplayer/position/plane...` dataRefs are now filled, including the `v_x/y/z` dataRefs for cartesian velocity, which some plugins use to determine speed.
* `XPMPMultiplayerDisable` possible now in mid-flight to release control of AI planes. It is important now (but was not enforced earlier) to match each call to
    * `XPMPMultiplayerInit`with a call to `XPMPMultiplayerCleanup`, and
    * `XPMPMultiplayerEnable` with a call to `XPMPMultiplayerDisable`.

## CSL dataRef Features
* **A few more CSL dataRefs** are now available to OBJ8 CSL models, especially for engine/prop rotation, reversers, and the touch down event. As far as possible I tried to align with the [PilotEdge definitions](https://www.pilotedge.net/pages/csl-authoring). More details on a separate page.
* **CSL dataRef root string**, the part which used to be `libxplanemp/`, as a workaround for **parallel usage of several `libxplanemp`-based plugins** until a smarter way is available or the concept becomes obsolete with instancing:
    * The lib now registers all CSL dataRefs with `XPMP_CLIENT_NAME` as the leading root string instead of `libxplanemp`. E.g., in LiveTraffic the gear ratio CSL dataRef is registered as `LT/controls/gear_ratio`.
    * Optionally (but enabled by default), the lib _additionally_ registers the dataRefs as before. So if you don't do anything to your app nothing should change.
    * The reason is to provide a workaround for parallel usage of several plugins based on `libxplanemp`. If all plugins try to register the CSL dataRefs as `libxplanemp/...` then only the first plugin can actually control its planes. All others cannot register the dataRefs. With the above change it is now possible to run a plugin _only_ with the app-specific dataRef names and hence get not into conflict with other plugins.
    * This certainly means, that also the CSL objects, specifcially the `.obj` files need to be changed to reference the app-specific dataRef. See the [CSL2XSB script](https://github.com/TwinFan/CSL2XSB) as an example how this can be achieved.

## Additional Features
* Functions `XPMPGetPlaneModelName`, `XPMPHasControlOfAIAircraft`
* Docker-based build environment for Linux build (thanks to sparker!)

## Fixes
* Matching by `Doc8643` aircraft type in `CSL_MatchPlane`
* SSAA scaling hack only if HDR is on (`XPMPDefaultPlaneRenderer`)
* `xsb_aircraft.txt` parameter interpretations and warnings (`Parse...` functions) corrected including `valid/got LIGHTS` (TwinFan/LiveTraffic#131). Repeated warnings suppressed.