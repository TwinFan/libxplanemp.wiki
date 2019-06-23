CSL models use dataRefs for animations, lights, and other information they need from the plugin controlling the object/plane. E.g., to learn in which position the gear is to be drawn, the dataRef `libxplanemp/controls/gear_ratio` is queried. The lib registers this dataRef and, while a plane is being drawn, provides the current gear deploy ration in the dataRef callback. You can easily find these dataRefs when opening the `.obj` files of CSL models in a text editor, like this (Bluebell `A320_AAF.obj`):

```
ANIM_trans -3.692170 -0.274020 0.279030 -3.692170 -0.274020 0.279030 0.000000 0.000000 none
ANIM_rotate 0.000000 0.000000 1.000000 0.000000 -80.000000 0.000000 1.000000 libxplanemp/controls/gear_ratio
ANIM_trans 3.692170 0.274020 -0.279030 3.692170 0.274020 -0.279030 0.000000 0.000000 none
```

kuroneko has [documentation about the classic dataRefs](https://github.com/kuroneko/libxplanemp/wiki/OBJ8-CSL#animations). This fork introduces some more dataRefs, trying to stick to a [standard defined by PilotEdge](https://www.pilotedge.net/pages/csl-authoring). The following table lists the additional dataRefs, the member variable of `XPMPPlaneSurfaces_t`, via which applications provide the actual value to `libxplanemp` and a short description.

dataRef | `XPMPPlaneSurfaces_t` | Description
------- | -------------------- | -----------
`libxplanemp/engines/` `engine_rotation_angle_deg` | `engRotDegree` | Engine rotation angle, in degrees 0..360
...|to be|continued

`<root>` refers to the beginning of the dataRef. Classically, this is `libxplanemp`. But also [see](https://github.com/TwinFan/libxplanemp/wiki) the new feature of providing an app-specific root to avoid conflicts with other multiplayer plugins running in parallel.