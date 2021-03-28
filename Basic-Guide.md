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
Certain VFXs are "static," meaning that they show up at a fixed position and don't move (thing floor AOEs), while others are "actor" VFXs, meaning that they follow around a mob or player and are attached to them (think a weapon VFX).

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
Unfortunately, this isn't really possible. The best solution is to replace it with a VFX which is nearly invisible. `` is usually a good choice.

## Removing Part of a VFX

## Changing a VFX Texture

## Changing a VFX Model