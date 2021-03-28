This is a basic guide to some common modifications you can make with VFXEditor. If you have any problems or questions, please open an [Issue](https://github.com/0ceal0t/Dalamud-VFXEditor/issues). Thank you!

## Finding a VFX
There are many ways to find a specific VFX, and it depends on its origin. For most, you will be able to find them in the VFXselection menu under one of the tabs.

```
TODO: image
```

Otherwise, you can use the live overlay, which will display a live view of active VFXs. **NOTE: you may have to reload the zone you are in for them to show up in the overlay**

```
TODO: image
```

If all else fails, you can enable "Log All Files" and comb through `dalamud.txt` directly (located in `%appdata%\XIVLauncher\addon\`)

```
TODO: image
```

## Replacing one VFX with Another
In order to have VFX **A** appear instead of VFX **B**, select **A** as "Data Source" and **B** as "Preview On," Then Click "UPDATE."

```
TODO: image
```

Note that this is only temporary, and if you want the change to be permanent, you will need to export it as a TexTools or Penumbra mod.

```
TODO: image
```

### Help, it's not showing up!
Certain VFXs are "static," meaning that they show up at a fixed position and don't move (like floor AOEs), while others are "actor" VFXs, meaning that they follow around a mob or player and are attached to them (like a weapon VFX).

If you replace an "actor" VFX with a "static" one, it will not show up, since the game is expecting an "actor" VFX. You can fix this by adding a new binder

```
TODO: image
```

Then setting the timeline to the new binder

```
TODO: image
```

If you replace an "static" VFX with an "actor" one, you may need to set the `Binder` parameter in the timelines and emitters to `[NONE]`

```
TODO: image
```

## Hiding a VFX
The best solution is to replace it with a VFX which is completely or nearly invisible. `vfx/common/eff/cmma_shoot1c.avfx` is usually a good choice, or you can just create a "NEW" VFX which will be completely empty.

```
TODO: image
```

## Removing Part of a VFX
In order to remove a part of a VFX, you will either need to stop an emitter or particle from being spawned. Emitters are created from timelines and other emitters, while particles are only created from emitters. This will likely be a lot of trial-and-error.

```
TODO: image
```

## Changing a VFX Texture
This currently isn't supported in VFXEditor, and you will need to use something like TexTools.

```
TODO: image
```

## Changing a VFX Model
VFXEditor uses the `GLTF` format, which you can import and export using your preferred program (Blender, Maya, etc.).

```
TODO: image
```