Just a list of somewhat useful parameters I've found while digging through VFXs

### VFX Scale (Binder)
Makes it so a VFX grows/shrinks with the size of the actor it's attached to. This might get funky with scale inheritance (see Emitters), but seems to be pretty reliable. "VFX Scale Bias" changes how the effect scales with the actor.

### Binder Rotation Type > `BillBoardAxisY` (Binder)
If you want a VFX to always face the camera, only along the vertical axis, this is the easiest way to do that. Used to great effect for a greenscreen VFX I made.

### Properties > Bind Point Type > Target (Binder)
Pretty self-explanatory, makes it so a Binder is based on the current target.